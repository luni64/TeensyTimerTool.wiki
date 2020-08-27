This example shows how to generate the required pulse sequences to control two illuminating, pulsed lasers and a camera. The objective is to control the lasers and the camera in such a way that two pictures with an adjustable time difference can be taken.

The used lasers need a pre trigger pulse some 130µs before the laser can actually be shot by a trigger pulse. Obviously, the camera shutter needs to be open during the illuminating laser pulse. To avoid noise the integration time of the camera should be small.

The following image shows the setup and a timing diagram.


[[https://github.com/luni64/TeensyTimerTool/wiki/ExamplesFiles/DoubleExposure/overview.png]]

|Time| Value  |
|-|-:|
|t<sub>warmup</sub>    | 140 µs|
|t<sub>cam-delay</sub> | 125 µs|
|t<sub>int</sub>       | 30 µs|
|t<sub>p</sub>         | 10 µs|

<br><br>

## Modelling

It is always a good idea to break down a programming task into small, manageable and of course testable units.

As shown in the timing diagram above, the lasers and the camera are controlled by sending out some pulsed signals. Those pulses are characterized by their duration and their start time. So, it might be a good idea to have a class for generating all the required pulses.

On the next higher level of abstraction we will need a laser controller class which handles the two laser triggers and the camera pulses. I.e., it will use pulse generator objects to schedule the start- and duration times of the pre trigger, the trigger and the camera pulses.

Lastly we will define a system controller class which synchronizes the two laser controllers in such a way that they generate the needed delay time between two exposures.


### Pulse Generator Class

```c++
class PulseGenerator
{
 public:
    PulseGenerator();
    void begin(unsigned pin);
    void schedulePulse(float delay, float width);

 protected:
    TeensyTimerTool::OneShotTimer pulseTimer;
    void callback();

    uint32_t pin;
    float width;
};
```
The PulseGenerator class only needs a very simple interface:  Besides the Arduino typical pair of constructor and begin function it only provides a `schedulePulse` function which sets up the internal timer to generate the pulse at the given time and duration and returns immediately after that.

The actual timing is done by a `OneShotTimer` which will be set up to invoke the class member `callback()`;

Lets have a look at the implementation:

```c++
void PulseGenerator::begin(unsigned _pin)
{
    pin = _pin;
    pinMode(pin, OUTPUT);
    digitalWriteFast(pin, LOW);

    pulseTimer.begin([this] { this->callback(); });
}
```

The `begin` function simply stores the passed in  pin number, sets the pin mode to OUTPUT and attaches the callback function to the pulse timer. In case you are puzzled by the lambda expression syntax you can have a look [here]() for an explanation.

The `schedulePulse` function is more interesting. It is called with the required pulse parameters and distinguishes if the caller wants to start the pulse immediately (delay==0) or after a delay time. In case an immediate pulse is requested it sets its pin HIGH and starts the timer to set it back to LOW after 'width µs'. In case of a delayed pulse it starts the timer which will invoke the callback after 'delay µs'. The callback will then set the pin HIGH and retrigger the timer to switch it off after another 'width µs'.


```c++
void PulseGenerator::schedulePulse(float delay, float _width)
{
    width = _width;

    if (delay != 0)
    {
        pulseTimer.trigger(delay);
    }
    else
    {
        digitalWriteFast(pin, HIGH);
        pulseTimer.trigger(width);
    }
}

void PulseGenerator::callback()
{
    if (digitalReadFast(pin) == LOW)
    {
        digitalWriteFast(pin, HIGH);
        pulseTimer.trigger(width);   // retrigger the timer
    } else
    {
        digitalWriteFast(pin, LOW);
    }
}
```

Last but not least: the constructor of the PulseGenerator class simply calls the constructor of the embedded OneShotTimer and configures it to use one of the 8 channels of the 16bit FTM0 hardware timer module.

```c++
PulseGenerator::PulseGenerator()
    : pulseTimer(TeensyTimerTool::FTM0) // use one of the 8 FTM0 channels
{}
```

## Laser Controller Class

The ```LaserController``` class is even simpler than the ```PulseGenerator``` class we discussed above.

```c++
class LaserController
{
 public:
    void begin(unsigned preTriggerPin, unsigned triggerPin, unsigned camPin);
    void shoot();

 protected:
    PulseGenerator preTrigger, trigger, camera;
};
```
The `begin` function takes the output pins for the pre trigger, the trigger and the camera and uses them to initialize the three PulseGenerator objects.

```c++
void LaserController::begin(unsigned preTriggerPin, unsigned triggerPin, unsigned camPin)
{
    preTrigger.begin(preTriggerPin);
    trigger.begin(triggerPin);
    camera.begin(camPin);
}
```
The the `shoot` function triggers one shot of the laser and camera. I.e., it schedules an immediate pre-trigger pulse, a delayed trigger pulse and a delayed camera pulse. Its definition is quite simple:

```c++
void LaserController::shoot()
{
    constexpr float t_warmup = 140 - 5.5;
    constexpr float t_p = 10 - 3;
    constexpr float t_camDelay = 130 - 7.5;
    constexpr float t_int = 30 - 3;

    preTrigger.schedulePulse(0, t_p);
    trigger.schedulePulse(t_warmup, t_p);
    camera.schedulePulse(t_camDelay, t_int);
}
```

First it defines the various timing constants according to the timing diagram above and uses them to schedule the pulse generation. Since the calls to the `schedulePulse` functions are not blocking the `shoot` function will return immediately after calling.

The substracted timing correction values are required to compensate for the duration of the `schedulePulse` and the underlying `OneShotTimer.trigger` functions. The effects could be minimized by pre calculating the timer reload values (see ...) and choosing a smaller timer prescaler value for the FTM0 module (see [[Configuration]]). But, for the sake of simplicity we leave it as it is.

## System Controller Class
The last class we discuss is the high level `SystemController` class.

```c++
class SystemController
{
 public:
    SystemController();
    void begin();
    void shoot();

    void continousMode(bool on);
    void setExposureDelay(unsigned delay);

 protected:
    TeensyTimerTool::PeriodicTimer mainTimer;
    LaserController lCtrl1, lCtrl2;
    unsigned exposureDelay = 300;
};
```
Its main purpose is to synchronize the two laser controllers to achieve the desired time between two exposures which happens in its `shoot()` function.

```c++
void SystemController::shoot()
{
    unsigned start = micros();
    lCtrl1.shoot();
    while (micros() - start < exposureDelay) { yield(); }
    lCtrl2.shoot();
}
```
It first fires laser 1 by calling its `shoot` function. Since this function is not blocking, it returns immediately. We then wait for 'exposureDelay µs' and shoot the second laser afterwards.

The class also comprises a TCK based PeriodicTimer which is used to periodically shoot both lasers. The delay between both exposures can be set with the `setExposureDelay` function. The implementation is straight forward and doesn't need to be discussed here.

You find the complete code here: https://github.com/luni64/TeensyTimerTool/tree/master/examples/DoubleExposure

Here a measurement showing the generated pulses: [[https://github.com/luni64/TeensyTimerTool/wiki/ExamplesFiles/DoubleExposure/timing_measurement1.jpg]]



