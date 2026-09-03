Steps for setting up a development environment for compiling and deploying Chicagotchi

## Arduino IDE

* [Install Arduino IDE](https://www.arduino.cc/en/software/)
* Open `projects/Chicagotchi/Chicagotchi.ino` in Arduino.
* Accept all of the drivers and little things Arduino wants to install the first time you open it.
* Copy contents of `Chicagotchi/Libraries` to the Arduino IDE's global libraries directory. Default Libraries directory is
  * Windows: `C:\Users\{username}\OneDrive\Documents\Arduino\libraries`
  * Linux: `~/Arduino/libraries`
* You should be able to press the Verify button in the top left and compile the code successfully! But the game will not work yet.
* For **MAXIMALLY ENJOYABLE DEVELOPMENT**, go to `File/Preferences` and under the main `Settings` tab, go to `Compiler warnings` and set it to `All`.
  * This logs all warnings in red in the compilation output
  * It is best practice to not commit engine code that actively generates warnings (though some libraries might)
  * This will help you avoid things like undefined behavior from not including a return statement in a typed function (yes, it **will** just let you compile it and say nothing)

## Setup arduino-littlefs-upload 

* Close Arduino IDE
* [Download the latest `arduino-littlefs-upload.vsix` file here](https://github.com/earlephilhower/arduino-littlefs-upload/releases)
* Put the file here. You might need to enable "show hidden folders"
  * Windows:`C:\Users\{username}\.arduinoIDE\plugins`
  * Linux: `/home/<username>/.arduinoIDE/plugins/`
  * (If .arduinoIDE has no plugins folder, create it)
* To build littlefs do `[Ctrl] + [Shift] + [P]`, then "Upload LittleFS to Pico/ESP8266/ESP32".
  * (Having the Serial Monitor open will cause a "Permissions" issue)


## Connecting ESP32

* Open Arduino IDE
* [Follow setup steps from this TFT Feather Guide](https://learn.adafruit.com/esp32-s3-reverse-tft-feather/arduino-ide-setup-2)
  * Open Arduino IDE settings and paste this into the "Additional Boards Managers URL" field:

`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json`
* Open The Boards Manager. Search and install "esp32" by espressif systems
* Connect ESP32 to computer
  * Recommended to use a USB port directly on the motherboard, avoid case ports or usb hubs if you can.
* Select the correct device in `Tools/Board/ESP32/` to `Adafruit Feather ESP32-S3 Reverse TFT`
* Set the Partition Scheme in `Tools/Partition Scheme` to `Default 4MB with spiffs`

## Deploy
* Press Upload Arrow on the top left of Arduino IDE and wait for it to deploy
* Press `ctrl` + `shift` + `p` and run `Upload LittleFS to Pico/ESP8266/ESP32` to deploy the Lua game code

:tada: DONE!! :tada:



## Troubleshooting
- MAKE SURE SERIAL MONITOR IS CLOSED - IT FIGHTS WITH LITTLEFS

- Sometimes Upload LittleFS can fail the first time you run it after plugging in your device even if the correct COM port is selected. You can fix this by changing the selected port and then changing it back to the right one. This is also mentioned on the littlefs-upload readme.


- If you get an error about a port permissions issue when uploading to the device. Try a different USB port that isn't a usb hub or PC case port.

- If LittleFS says, `ERROR: Partition entry not found in csv file!`. Make sure your Partition Scheme in `Tools/Partition Scheme` is set to `Default 4MB with spiffs`