Documentation of the Ynvisible ECD Arduino Library

This library allows you to drive the Ynvisible Electrocromic Displays on Arduino Devices.

## Download and including the library

First you need to [download](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/releases/tag/1.0.0) the library and [install](https://www.arduino.cc/en/guide/libraries#:~:text=In%20the%20Arduino%20IDE%2C%20navigate,ZIP%20Library''.) it on the Arduino IDE. Then to include the library in your sketch use:

`#include <Ynvisible_ECD-1.0.0.h>`

## Create an instance of the ECD object

`YNV_ECD(char counter_electrode, char counter_enable, char segments[], char number_of_segments, char driving_method, float supply_voltage);`

* counter_electrode is the arduino pin number that controls the counter electrode.
* counter_enable is the arduino pin number that enables the counter electrode.
* segments is the array of arduino pin numbers that are connected to the display segments.
* number_of_segments is the number of segments on the display.
* driving_method is the method that the display is going to be drive. Could be 'P' for paralled driving method or 'S' for sequential driving method. 'P' is set by default.
* supply_voltage is the voltage value for driving the display. Is 5.0 volts by default.


## Functions


* [init()](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.init())
* [refresh()](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.refresh())
* [reset()](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.reset())
* [set(next_state)](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.set(next_state))

