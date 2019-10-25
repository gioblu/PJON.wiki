![PJON wiki](https://www.pjon.org/assets/images/PJON-logo-devices.jpg)

PJON is a tool created to simplify network engineering and communication between devices. Choose the medium you prefer, build your own network of devices and make it work with few lines of code. There are 13 strategies available to communicate data with PJON on various media:

| Strategy      | Physical layer | Protocol |
| ------------- | -------------- | -------- |
| [**AS** AnalogSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling)  | Light pulses over air or optic fiber | [PJDLS](https://github.com/gioblu/PJON/blob/master/src/strategies/AnalogSampling/specification/PJDLS-specification-v2.0.md) |
| [**OS** OverSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)  | Electrical/radio impulses over wire/air | [PJDLR](https://github.com/gioblu/PJON/blob/master/src/strategies/OverSampling/specification/PJDLR-specification-v3.0.md) |
| [**SB** SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang) | Electrical impulses over conductive element | [PJDL](https://github.com/gioblu/PJON/blob/master/src/strategies/SoftwareBitBang/specification/PJDL-specification-v4.0.md) |
| [**TS** ThroughSerial](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)  | Electrical/radio impulses over wire/air | [TSDL](https://github.com/gioblu/PJON/blob/master/src/strategies/ThroughSerial/specification/TSDL-specification-v2.1.md) |
| [**TS** ThroughSerialAsync](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerialAsync)  | Electrical/radio impulses over wire/air | [TSDL](https://github.com/gioblu/PJON/blob/master/src/strategies/ThroughSerial/specification/TSDL-specification-v2.1.md) |
| [**ET** EthernetTCP](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)  | Electrical/radio impulses over wire/air | TCP |
| [**LU** LocalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)  | Electrical/radio impulses over wire/air | UDP |
| [**GU** GlobalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)  | Electrical/radio impulses over wire/air | UDP |
| [**DU** DualUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/DualUDP)  | Electrical/radio impulses over wire/air | UDP |
| [**TL** ThroughLoRa](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)  | Radio impulses over air | LoRa |
| [**EN** ESPNOW](https://github.com/gioblu/PJON/tree/master/src/strategies/ESPNOW)  | Radio impulses over air | [ESPNOW](https://www.espressif.com/en/products/software/esp-now/overview) |
| [**LF** LocalFile](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalFile)  | Shared file system in memory | None |
| [Any](https://github.com/gioblu/PJON/tree/master/src/strategies/Any)  | Virtual inheritance, any of the above | Any of the above |

### Compatibility
|    Device     |      [AS](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling)       |       [OS](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)      |      [SB](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)     |       [TS](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)      |     [ET](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)      |     [LU](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)      |     [GU](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)      |     [DU](https://github.com/gioblu/PJON/tree/master/src/strategies/DualUDP)      | [TL](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)      |     [EN](https://github.com/gioblu/PJON/tree/master/src/strategies/ESPNOW)      | [LF](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalFile)      |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------  | ------------  | ------------  | ------------  | ------------  | ------------  | ------------  |
| Arduino Duemilanove | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | 
| Arduino Nano | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | 
| Arduino Uno | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | 
| Arduino Leonardo | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | 
| Arduino Micro | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | 
| Arduino Mega  | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | 
| Arduino Zero  | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| Arduino Due   | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| ATMega1284P   | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| ATtiny84/84A  | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| ATtiny85      | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| ESP8266       | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ✔️ | ✔️ | ❌ | ✔️ | ❌ | 
| ESP32         | ❌ | ❌ | ✔️ | ✔️ | ❌ | ✔️ | ✔️ | ✔️ | ❌ | ✔️ | ❌ | 
| STM32F103     | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | 
| Nucleo L053R8 | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| Nucleo F401RE | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| Teensy 3.1    | ❌ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 
| Raspberry Pi  | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | ✔️ | 
| Windows X86   | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | ✔️ | 
| Linux         | ❌ | ❌ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ | ❌ | ✔️ | 
| Mac           | ❌ | ❌ | ❌ | ✔️ | ❌ | ✔️ | ✔️ | ❌ | ❌ | ❌ | ❌ | 
| Android       | ❌ | ❌ | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | 

✔️ compatible - ❌ not compatible

### Blink test
For a simple test you can use a couple of Arduino boards, connect together their ground and pin 12. 
```cpp  
 Arduino UNO        Arduino UNO
  _________   wire   _________
 | ||   |_||___     |         |
 ||       ||   |    ||       ||
 ||       ||   |    ||       ||
 ||       ||   |____||       ||
 |_________|        |_|_|__||_|
                      
```
Flash on both arduinos the programs present in the [BlinkTest](https://github.com/gioblu/PJON/tree/master/examples/ARDUINO/Local/SoftwareBitBang/BlinkTest) directory. You should see the receiver device blinking every second.


If you are interested to support the development of this project buy the [PJON protocol handbook](https://www.pjon-technologies.com/collections/frontpage/products/pjon-protocol-hand-book) or the [PJON 12.0 big box](https://www.pjon-technologies.com/collections/frontpage/products/pjon-protocol-12-0-big-box).
