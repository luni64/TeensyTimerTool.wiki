## TeensyTimerTool - WIKI

TeensyTimerTool is a library that provides a generic, easy to use interface to the hardware timers of the PJRC Teensy boards.  In addition, it provides up to 20 highly efficient software timers that use the same interface. All timers can be used in periodic and one-shot mode. Currently the library supports the ARM T3.X and T4.0 boards.
- [[Basic Usage]]   
- [[Supported Timers]]   
  - [[GPT General Purpose Timer (T4.X)|Supported-Timers#gpt---general-purpose-timer]]
  - [[TMR Quad timer modules (T4.X)|Supported-Timers#tmr-aka-quad-timer]]
  - [[FTM Flex Timer Modules (T3.X)|Supported-Timers#ftm---flex-timer-module]]
  - [[TCK Software Timers  (all)|Supported-Timers#tck---tick-timer]]
- [[Callbacks]]  
  - [[Traditional Callbacks|Callbacks#traditional-callbacks]]
  - [[Functors|Callbacks#functors-as-callback-objects]]
  - [[Lambda Expressions|Callbacks#lambda-expressions-and-callbacks-with-context]]
  - [[Encapsulated Timers|Callbacks#how-to-encapsulate-a-timer-and-its-callback-in-a-class]]
- [[Error Handling]]   
  - [[Manually|Error-Handling#manually-check-for-errors]]
  - [[Error Handling Callback|Error-Handling#using-an-error-handling-callback]]
  - [[The Built In Error Handler|Error-Handling#using-the-built-in-error-handler]]
- [[Configuration]]
