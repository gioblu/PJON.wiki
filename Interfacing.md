![PJON Interfacing](http://www.gioblu.com/PJON/PJON-makers.jpg)

PJON is designed to be user friendly and simple to be fastly mastered also by entry level users. Visit the links below to get detailed info on a particular setup:
- [ATtiny interfacing](https://github.com/gioblu/PJON/wiki/ATtiny-interfacing)
- [ESP8266 interfacing](https://github.com/gioblu/PJON/wiki/ESP8266-interfacing)
- [Raspberry Pi interfacing](https://github.com/gioblu/PJON/wiki/Raspberry-Pi-interfacing)
- [Deal with interference](https://github.com/gioblu/PJON/wiki/Deal-with-interference)
- [Troubleshooting](https://github.com/gioblu/PJON/wiki/Troubleshooting)

#### Compatibility table

|    Device     |      [AS](https://github.com/gioblu/PJON/tree/master/strategies/AnalogSampling)       |       [OS](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)      |      [SW](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)     |       [TS](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)      |     [ET](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)      |     [LU](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)      |     [GU](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)      | [TL](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)      |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------  | ------------  | ------------  | ------------  |
| Arduino Duemilanove | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Nano | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Uno | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Leonardo | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Micro | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Mega  | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Zero  | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Arduino Due   | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| ATMega1284P   | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| ATtiny84/84A  | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| ATtiny85      | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| ESP8266       | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ✔️ | ❌ |
| STM32F103     | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ✔️ |
| Nucleo L053R8 | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Nucleo F401RE | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Teensy        | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Raspberry Pi  | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |
| Windows X86   | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |
| Linux         | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |

✔️ compatible - ❌ not compatible

- **AS** [AnalogSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling)
- **OS** [OverSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)
- **SW** [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)
- **TS** [ThroughSerial](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)
- **ET** [EthernetTCP](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)
- **LU** [LocalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)
- **GU** [GlobalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)

If you have added a porting or this table is not coherent with your test results, please, report it!

[![Join the chat at https://gitter.im/gioblu/PJON](https://badges.gitter.im/gioblu/PJON.svg)](https://gitter.im/gioblu/PJON?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) [![Donate](https://img.shields.io/badge/DONATE-Paypal-green.svg)](https://www.paypal.me/PJON)

Feel free to write me personally [gioscarab@gmail.com](mailto:gioscarab@gmail.com)