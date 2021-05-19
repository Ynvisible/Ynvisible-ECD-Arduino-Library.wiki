## REQUIRED HARDWARE
1. Ynvisible 1x7-segment display
1. Ynvisible Display Adapter
1. Arduino Uno
1. Breadboard
1. 50kΩ Resistor
1. 1µF Capacitor
1. LMC6482 or similar

## REQUIRED SOFTWARE
* Arduino IDE ([download here](https://www.arduino.cc/en/Main/Software))
* Arduino Library for the Ynvisible Electrocromic Displays, Ynvisible_ECD-1.0.0 ([download here](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/archive/refs/tags/1.0.0.zip))

## CONNECTING THE COMPONENTS
1. Connect the Arduino to the display adapter using circuit on the image below.

![](https://github.com/Ynvisible/Ynvisible-ECD-Arduino-Library/blob/main/images/Arduino_Adapter.png)

2. Insert the display in the connector on the adapter board. Make sure that the display electrodes are well aligned with the connector electrodes. **The leftmost display electrode must be connected to the leftmost electrode in the connector.**

## ADD THE LIBRARY TO THE ARDUINO IDE
1. Install and open Arduino IDE
1. Click "Sketch"/"Include Library"/"Add .ZIP Library..." in the main menu
1. Go to your downloads folder and choose Ynvisible-ECD-Arduino-Library-1.0.0.zip

## UPLOAD YOUR FIRST CODE
1. Connect the Arduino to your computer with a USB cable
1. Create a new file in the Arduino IDE
1. Replace the code in the editor with the code below:

1. Click "upload" (the right arrow on the upper left in the Arduino IDE)
1. Congratulations! Your display should now count from 0 to 9.

