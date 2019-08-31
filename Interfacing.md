![PJON compatibility](http://www.gioblu.com/PJON/PJON-makers.jpg)

PJON operates using many data-links and a lot of work has been done to make it compatible with most platforms and architectures.

#### Compatibility table
|    Device     |      [AS](https://github.com/gioblu/PJON/tree/master/strategies/AnalogSampling)       |       [OS](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)      |      [SB](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)     |       [TS](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)      |     [ET](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)      |     [LU](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)      |     [GU](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)      |     [DU](https://github.com/gioblu/PJON/tree/master/src/strategies/DualUDP)      | [TL](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)      |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------  | ------------  | ------------  | ------------  | ------------  |
| Arduino Duemilanove | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Nano | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Uno | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Leonardo | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Micro | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Mega  | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Arduino Zero  | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Arduino Due   | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| ATMega1284P   | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| ATtiny84/84A  | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| ATtiny85      | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| ESP8266       | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ✔️ | ✔️ | ❌ |
| ESP32         | ❌ | ❌ | ✔️ | ✔️ | ❌ | ✔️ | ✔️ | ✔️ | ❌ |
| STM32F103     | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ✔️ |
| Nucleo L053R8 | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Nucleo F401RE | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Teensy 3.1    | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Raspberry Pi  | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |
| Windows X86   | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |
| Linux         | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |
| Mac           | ❌ | ❌ | ❌ | ✔️ | ❌ | ✔️ | ✔️ | ❌ | ❌ | 
| Android       | ❌ | ❌ | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | 

✔️ compatible - ❌ not compatible

- **AS** [AnalogSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling)
- **OS** [OverSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)
- **SB** [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)
- **TS** [ThroughSerial](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)
- **ET** [EthernetTCP](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)
- **LU** [LocalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)
- **GU** [GlobalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)
- **DU** [DualUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/DualUDP)
- **TL** [ThroughLoRa](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)

If you have added a porting or this table is not coherent with your test results, please, report it!