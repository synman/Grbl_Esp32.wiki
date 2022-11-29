## Off Line Use and Displays

<img src="http://www.buildlog.net/blog/wp-content/uploads/2021/01/grbl_display.png" width="400">

(Not a Grbl_ESP32 display)

We often get questions about the use of local displays for off line use. There is currently no support for this built into the code. This has not been a priority on the development roadmap because you can run files via SD card and control them via smartphone, tablet and PC.  All current Grbl_ESP32 controllers have an SD card. Gcode can be loaded directly from a PC onto the card or upload via WiFi.

There have been a few separate projects started by others to add this capability, but none have been completed yet. It would not be difficult to add a wired or wireless display. You can discuss this on our [Discord server](https://discord.gg/UqMUQzdX3D), but be respectful of the Grbl_ESP32 developers working on higher priority features. 

### Existing reference projects

- [MPCNC-TFT35-V2.0](https://github.com/BlomsD/MPCNC-TFT35-V2.0) 
- [BigTreeTech](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware)
- [MakerFr](https://www.makerfr.com/en/cnc/grbl-32-bits-board/presentation-grbl-32bits-board/)
