Documentation of the Ynvisible ECD Arduino Library

This library allows you to drive the Ynvisible Electrocromic Displays on Arduino Devices.

## Download and including the library

First you need to [download](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/releases/tag/1.0.0) the library and [install](https://www.arduino.cc/en/guide/libraries#:~:text=In%20the%20Arduino%20IDE%2C%20navigate,ZIP%20Library''.) it on the Arduino IDE. Then to include the library in your sketch use:

`#include <Ynvisible_ECD-1.0.0.h>`

## Create an instance of the ECD object

`YNV_ECD(char counter_electrode, char counter_enable, char segments[], char number_of_segments, char driving_method, float supply_voltage);`

* **counter_electrode** is the arduino pin number that controls the counter electrode.
* **counter_enable** is the arduino pin number that enables the counter electrode.
* **segments** is the array of arduino pin numbers that are connected to the display segments.
* **number_of_segments** is the number of segments on the display.
* **driving_method** is the method that the display is going to be drive. Could be 'P' for paralled driving method or 'S' for sequential driving method. 'P' is set by default.
* **supply_voltage** is the voltage value for driving the display. Is 5.0 volts by default.

## Variables of the ECD object
### General variables:

* [**char _driving_method**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/char_driving_method)


### Parallel driving method variables:

* [**float _par_reduction_voltage**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/float_par_reduction_voltage)

Variable that sets the reduction voltage value in paralel driving method. The value should be between 0 and 5 V, default is 2,6 V. Higher reduction voltage means more contrast in dark state and less contrast in bright state while lower reduction voltage means more contrast in bright state and less in dark state.
* [**int _par_switching_time**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/int_par_switching_time)

Variable that sets the switching time in paralel driving method. The value is in milliseconds, the default value is 2200 ms. Longer switching time generally means better contrast but it should not be longer than necessary as that influences display lifetime.

### Sequencial driving method variables:

* [**int _seq_reduction_time**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/int_seq_reduction_time)		
Variable that sets the reduction time in sequential driving method. The value is in milliseconds, the default value is 1000 ms. Longer reduction time generally means better contrast in dark state but it should not be longer than necessary as that influences display lifetime.

* [**int _seq_oxidation_time**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/int_seq_oxidation_time)	
Variable that sets the oxidation time in sequential driving method. The value is in milliseconds, the default value is 1000 ms. Longer switching time generally means better contrast in bright state but it should not be longer than necessary as that influences display lifetime.

* [**float _seq_reduction_voltage**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/float_seq_reduction_voltage)	
Variable that sets the reduction voltage value in sequential driving method. The value should be between 0 and 5 V, default is 3 V. Higher reduction voltage means more contrast in dark state.

* [**float _seq_oxidation_voltage**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/float_seq_oxidation_voltage)
Variable that sets the oxidation voltage value in sequential driving method. The value should be between 0 and -5 V, default is -3 V. Lower oxidation voltage means more contrast in bright state.

### Refreshing variables:
* [**int _ref_reduction_voltage**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/int_ref_reduction_voltage)
Variable that sets the reduction voltage value when the refresh function is called. The value should be between 0 and 5 V, default is 2,6 V. Higher reduction voltage means more contrast in dark state and less contrast in bright state while lower reduction voltage means more contrast in bright state and less in dark state.
* [**int _ref_reduction_time**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/int_ref_reduction_time)
Variable that sets the refresh time when the refresh function is called. The value is in milliseconds, the default value is 500 ms. Longer switching time generally means better contrast but it should not be longer than necessary as that influences display lifetime.

## Functions


* [**init()**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.init())
* [**refresh()**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.refresh())
* [**reset()**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.reset())
* [**set(next_state)**](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/ECD.set(next_state))

## Example Code

Example code using the Ynvisible ECD Arduino Library to drive a 1x7 segments display. The step-by-step tutorial can be found [here](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/wiki/Tutorial).

```
#include <Ynvisible_ECD-1.0.0.h>

//Arduino variables
char segments[7] = {4,5,6,7,8,9,10}; //Arduino Pins that are connect to the display segments
char com = 3; //Arduino Pin that is connect to the display common
char com_enable = 11; //Arduino Pin that is connect to the display common enable
char segment_count = 7; //number of segments available                 

//1x7 display electrode pinout configuration
int _1x7_seven_1[7] = {6,5,4,3,2,0,1};

//Seven segment display states
bool _seven_seg_states[10][7]={
  {1,1,1,1,1,1,0}, //#0
  {0,1,1,0,0,0,0}, //#1
  {1,1,0,1,1,0,1}, //#2
  {1,1,1,1,0,0,1}, //#3
  {0,1,1,0,0,1,1}, //#4
  {1,0,1,1,0,1,1}, //#5
  {1,0,1,1,1,1,1}, //#6
  {1,1,1,0,0,0,0}, //#7
  {1,1,1,1,1,1,1}, //#8
  {1,1,1,1,0,1,1}  //#9
};

//ECD Object
YNV_ECD ECD(com, com_enable, segments, segment_count);

//Setup
void setup() {
  TCCR1B = _BV(CS10);      //FAST PWM on counter
  ECD.init();              //Display initiation
}

//Main Loop
void loop() {
  for(int i=0; i<10; i++){  //Counting from 0 to 9.
    bool state[7];          //Initialize the variable state
    for(int j = 0; j<7; j++){
      state[_1x7_seven_1[j]] = _seven_seg_states[i][j]; //Create state array based on the pinout configuration
    }
    ECD.set(state);        //Set display to next state
    delay(5000);           //5 seconds delay between each update
  }
}
```