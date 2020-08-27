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


### PulseGenerator class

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

The `schedulePulse` function is more interesting. It is called with the required pulse parameters and distinguishes if the caller wants to start the pulse immediately (delay==0) or after a delay time. In case an immediate pulse it sets the pin HIGH and starts the timer to set it LOW after 'width µs'. In case of a delayed pulse it starts the timer which will invoke the callback after 'delay µs'.The callback will then set the pin HIGH and retrigger the timer to switch it off after another 'width µs'.


```c++
void PulseGenerator::schedulePulse(float delay, float _width)
{
    width = _width;                // the timer callback needs to know the pulse width to generate the pulse

    if (delay != 0)
    {
        pulseTimer.trigger(delay); // this triggers the oneShot timer to fire after 'delay µs'
    }
    else                           //delay == 0, directly generate the pulse
    {
        digitalWriteFast(pin, HIGH);
        pulseTimer.trigger(width); // this triggers the oneShotTimer to fire after 'width µs'
    }
}

void PulseGenerator::callback()
{
    if (digitalReadFast(pin) == LOW)
    {
        digitalWriteFast(pin, HIGH);
        pulseTimer.trigger(width); // retrigger
    } else
    {
        digitalWriteFast(pin, LOW);
    }
}
```

Last but not least, the constructor of the PulseGenerator class simply calls the constructor of the embedded OneShotTimer. It configures the timer to use one of the 8 channels of the 16bit FTM0 hardware timer module.

```c++
PulseGenerator::PulseGenerator()
    : pulseTimer(TeensyTimerTool::FTM0) // use one of the 8 FTM0 channels
{}
```

TBC
