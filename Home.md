# Welcome to the M5STICK-C-Plus-Cheerlights-Client wiki!

## CURRENT STATE
stickc:

- logs into WiFi using credentials stored in secrets.h

- displays the current cheerlights colour as a background colour for the screen on the stickc

## FUTURE STATE
Intention is to ~~improve this code:~~ retire this project and modify [CheerOrbs](https://github.com/cheerlights/cheerorbs) to handle M5STICK-C and then incorporate:

- option to use the STICKC as a clock by displaying the current time against the coloured background. Will use the RTC on the stickc and update from an NTP server

- power saving features, such as ability to make screen go blank and have it reactivated by shaking the device or pressing a button

- use the IR transmitter on stickc so that when I press the button on the stickc I can change my neighbours RGB lights to the current colour of cheerlights. (similar idea to "tv be gone")

- make the display flash if and when the colour updates fail, effectively making the clock into a tool that alerts when your wifi network goes down.  