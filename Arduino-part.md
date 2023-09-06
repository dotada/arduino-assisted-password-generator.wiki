# NOTICE: THIS PAGE ASSUMES YOU'VE HAD SOME PREVIOUS EXPERIENCE WORKING WITH AN ARDUINO UNO!
## NOTICE 2: MAKE SURE TO CHECK IF YOU HAVE THE V1 OR THE V2 OF THE LCD CONTROLLER AND MODIFY THE .INO FILE ACCORDINLY!
# Requirements
- Arduino Uno
- A temperature sensor like [this one](https://sensorkit.joy-it.net/en/sensors/ky-028)
- A 16x2 LCD screen with a controller like [this one](https://www.openplatform.cc/index.php/home/index/details/apiid/30)
# Wiring
Now this is gonna be the tricky part because I have no idea how to properly write these instructions ._.
## Let's start with the temperature sensor.
The way I have it is:\
A0 on the sensor is connected to A1 on the board\
G on the sensor is connected to GND on the board\
\+ on the sensor is connected to 5V on the board\
And that should about be it for the sensor.

## The screen
Ah, this one is gonna hurt.\
Assuming you're looking at the controller the right way up look at the top where the should be a row of pins on the back.
Going left to right:
7th, 8th, 9th, 10th, 11th and 12th pins on the screen are connected to pins 4, 5, 6, 7, 8 and 9 on the board accordingly.\
Now on the bottom part:\
Same deal, there should be a row of pins and going left to right:\
1st pin on the screen is connected to the RESET pin on the board.\
3rd pin on the screen is connected to the 5V pin on the board.\
5th pin on the screen is connected to the GND pin on the board.\
6th pin on the screen is connected to the Vin pin on the board.\
7th pin on the screen is connected to the A0 pin on the board.

