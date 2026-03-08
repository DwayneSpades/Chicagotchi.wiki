# Steps for setting up a development environment for compiling and deploying Chicagotchi

## Arduino IDE

1. [Install Arduino IDE](https://www.arduino.cc/en/software/)

2. Open `projects/Chicagotchi/Chicagotchi.ino` in Arduino
- Accept all of the drivers and little things Arduino wants to install the first time you open it.

2. Copy contents of `Chicagotchi/Libraries` to the Arduino IDE's global libraries directory. Default Libraries directory is
- Windows: `C:\Users\{username}\OneDrive\Documents\Arduino\libraries`

3. You should be able to press the Verify button in the top left and compile the code successfully! But the game will not work yet.


## Setup littlefs-upload 

1. Close Arduino IDE

2. [Download the latest `arduino-littlefs-upload.vsix` file here](https://github.com/earlephilhower/arduino-littlefs-upload/releases)

3. Put the file here. You might need to enable "show hidden folders" in windows
- `C:\Users\{username}\.arduinoIDE\plugins`


## Connecting ESP32

1. Open Arduino IDE