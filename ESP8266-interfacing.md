When is required to connect many ESP8266 devices together [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang) strategy is extremely handy. In the picture below it is shown how 2 or more ESP8266 can be connnected to a common ground and a common wire used for communication.

![Wiring Diagram](http://www.gioblu.com/PJON/PJON-ESP8266-to-ESP8266.jpg)

Before creating a mixed 3.3v-5v bus be sure your ESP8266 pins are 5v tolerant; the wiring is really simple, just connect all devices to a common ground and to a common wire used for communication. For additional information see the SoftwareBitBang [REAME](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)

![Wiring Diagram](https://www.pjon.org/assets/images/ESP-Arduino-wiring.jpg)

Consider seriously the risks involved in connecting an ESP8266 to a wired SoftwareBitBang bus, all connected devices may be potentially compromised, manipulated and remotely actuated against your will. It should be a good practice **not** to connect to the internet systems that may create a damage (fire, flooding, data-leak) if hacked. If the internet connection is not required in your project but you are still using an ESP8266 consider to connect the antenna pin with ground to exclude any possible vulnerability exposed by the WiFi.