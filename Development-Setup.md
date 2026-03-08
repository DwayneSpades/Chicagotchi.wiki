Steps for setting up a development environment for compiling and deploying Chicagotchi

## Arduino IDE

1. [Install Arduino IDE](https://www.arduino.cc/en/software/)
2. Open `projects/Chicagotchi/Chicagotchi.ino` in Arduino
- Accept all of the drivers and little things Arduino wants to install the first time you open it.
2. Copy contents of `Chicagotchi/Libraries` to the Arduino IDE's global libraries directory. Default Libraries directory is
- Windows: `C:\Users\{username}\OneDrive\Documents\Arduino\libraries`
3. You should be able to press the Verify button in the top left and compile the code successfully! But the game will not work yet.


## Setup arduino-littlefs-upload 

1. Close Arduino IDE
2. [Download the latest `arduino-littlefs-upload.vsix` file here](https://github.com/earlephilhower/arduino-littlefs-upload/releases)
3. Put the file here. You might need to enable "show hidden folders" in windows
- `C:\Users\{username}\.arduinoIDE\plugins`


## Connecting ESP32

1. Open Arduino IDE
2. Connect ESP32 to computer
- Recommended to use a USB port directly on the motherboard, avoid case ports or usb hubs if you can.
3. Select the correct device in `Tools/Board/ESP32/` to `Adafruit Feather ESP32-S3 Reverse TFT`
4. Set the Partition Scheme in `Tools/Partition Scheme` to `Default 4MB with spiffs`

## Deploy
1. Press Upload Arrow on the top left of Arduino IDE and wait for it to deploy
2. Press `ctrl` + `shift` + `p` and run `Upload LittleFS to Pico/ESP8266/ESP32` to deploy the Lua game code

DONE!



## Troubleshooting

- Sometimes Upload LittleFS can fail the first time you run it after plugging in your device even if the correct COM port is selected. You can fix this by changing the selected port and then changing it back to the right one. This is also mentioned on the littlefs-upload readme.


- If you get an error about a port permissions issue when uploading to the device. Try a different USB port that isn't a usb hub or PC case port.

- If LittleFS gives you says, `ERROR: Partition entry not found in csv file!`. Make sure your Partition Scheme in `Tools/Partition Scheme` is set to `Default 4MB with spiffs`