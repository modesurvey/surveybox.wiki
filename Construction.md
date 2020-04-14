The main chip for the SurveyBox is an ESP32. The exact dev kit can be found at the following [amazon link](https://www.amazon.com/KeeYees-Development-Bluetooth-Microcontroller-ESP-WROOM-32/dp/B07QCP2451). This devkit consists of the ESP-WROOM-32 on a nodemcu style board. The pinout diagrams can be found in the `docs` folder. The nicer looking one is reproduced below.

<img src="https://raw.githubusercontent.com/modesurvey/surveybox/dev/docs/zernyth_pinout.jpg" alt="drawing" width="750"/>

For wiring up the board, the following are the assumed pins for input and output of the different LEDs, and buttons.

Button Pins:
* WALK: 23
* WHEELS: 22
* TRANSIT: 21
* CAR: 19

LED Pins:
* WALK: 25
* WHEELS: 26
* TRANSIT: 27
* CAR: 14