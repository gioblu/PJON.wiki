![PJON wiki](https://www.pjon.org/assets/images/PJON-logo-devices.jpg)

PJON is a tool created to simplify network engineering and communication between devices. Choose the medium you prefer, build your own network of devices and make it work with few lines of code. There are 13 strategies available to communicate data with PJON on various media:

| Strategy      | Physical layer | Protocol |
| ------------- | -------------- | -------- |
| [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang) | Single Wire | [PJDL](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang/specification/PJDL-specification-v4.1.md) |
| [OverSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)  | Radio | [PJDLR](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling/specification/PJDLR-specification-v3.0.md) |
| [AnalogSampling](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling)  | Light | [PJDLS](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling/specification/PJDLS-specification-v2.0.md) |
| [ThroughSerial](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)  | Serial port | [TSDL](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial/specification/TSDL-specification-v3.0.md) |
| [ThroughLoRa](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)  | Radio | [LoRa](https://lora-alliance.org/sites/default/files/2018-07/lorawan1.0.3.pdf) |
| [EthernetTCP](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)  | Ethernet/WiFi | [TCP](https://tools.ietf.org/html/rfc793) |
| [LocalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)  | Ethernet/WiFi | [UDP](https://tools.ietf.org/html/rfc768) |
| [GlobalUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)  | Ethernet/WiFi | [UDP](https://tools.ietf.org/html/rfc768) |
| [DualUDP](https://github.com/gioblu/PJON/tree/master/src/strategies/DualUDP)  | Ethernet/WiFi | [UDP](https://tools.ietf.org/html/rfc768) |
| [MQTTTranslate](https://github.com/gioblu/PJON/tree/master/src/strategies/MQTTTranslate)  | Ethernet/WiFi | [MQTT](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.pdf) |
| [ESPNOW](https://github.com/gioblu/PJON/tree/master/src/strategies/ESPNOW)  | WiFi | [ESPNOW](https://www.espressif.com/en/products/software/esp-now/overview) |
| [LocalFile](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalFile)  | System memory | None |
| [Any](https://github.com/gioblu/PJON/tree/master/src/strategies/Any)  | Virtual inheritance, any of the above | Any |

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
| Zephyr        | ❌ | ❌ | ❌ | ️✔️ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ❌ | 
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

If you want to know more and support the PJON project see the [PJON protocol handbook](https://www.pjon-technologies.com/collections/frontpage/products/pjon-protocol-hand-book) and the [PJON 12.0 big box](https://www.pjon-technologies.com/collections/frontpage/products/pjon-protocol-12-0-big-box).
