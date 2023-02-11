## ESP32 Installation

Please be sure you have reviewed the information in the "Start Here" page of this wiki before beginning.  You need to be comfortable using the Arduino IDE (or equivalent) for compiling and uploading code to your ESP32.  The initial upload must be completed via USB cable, but after the initial load, any future uploads may be completed over-the-air (OTA).  See the wiki page on OTA Updates for more information on how to upload future changes over-the-air.

### Requirements

In your IDE environment, you must have completed the following:

- Installed the ESP32 Board add-on.  If you are unsure how to do this, there is an excellent guide here by [Random Nerd Tutorials](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)
- Installed any required missing libraries.  The libraries used are all listed at the top of the arylic_amp.ino file
- Edited the Credentials.h and Settings.h files to match your environment.

The ESP32 used in this project is an Wemos ESP32 Mini.  The Arduino enviroment used is: 

![Arduino_Environ](https://user-images.githubusercontent.com/55962781/216831195-bf547d1a-490b-4203-a4ec-37c0eabaf0df.jpg)

The sketch may or may not work with other board variations and/or environment settings, but these were not tested.

If you are not using some features of the amp, specifically the custom IR or OLED display, you may need to disable, remark out or delete those sections of the code.  The boot and setup process may (or may not) fail during initialization of these devices if they are not present.

Once the initial flash is completed successfully via USB, you can disconnect the ESP32 and make all the necessary connections to the amp and other peripherals.  Future updates of the firmware may be done via OTA.
