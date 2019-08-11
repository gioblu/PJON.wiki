![PJON wiki](http://www.gioblu.com/PJON/PJON-mars.jpg)

PJON (Padded Jittering Operative Network) is an Arduino compatible, multi-master, multi-media communications bus system. It proposes a Standard, it is designed as a framework to ease digital communication and it implements a totally software emulated network protocol stack. Its more common applications are in the field of automation, internet of things and industry 4.0. Extended tests proved its effectiveness on different media like electricity, radio and light. See the [video introduction](https://www.youtube.com/watch?v=vjc4ZF5own8) to have a brief overview.

[![Get PJON bus id](https://img.shields.io/badge/get-PJON%20bus%20id-lightgrey.svg)](http://www.pjon.org/get-bus-id.php)
[![Get PJON device address](https://img.shields.io/badge/get-PJON%20device%20address-lightgrey.svg)](http://www.pjon.org/get-device-address.php)
[![Join the chat at https://gitter.im/gioblu/PJON](https://badges.gitter.im/gioblu/PJON.svg)](https://gitter.im/gioblu/PJON?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) [![Donate](https://img.shields.io/badge/donate-Paypal-green.svg)](https://www.paypal.me/PJON)

### Why PJON?
PJON is a tool created to simplify communication between devices and network engineering. Choose the medium you prefer, build your own network of devices and make it work with few lines of code. There are 13 strategies available to communicate data with PJON on various media:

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
|    Device     |      [AS](https://github.com/gioblu/PJON/tree/master/src/strategies/AnalogSampling)       |       [OS](https://github.com/gioblu/PJON/tree/master/src/strategies/OverSampling)      |      [SB](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang)     |       [TS](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughSerial)      |     [ET](https://github.com/gioblu/PJON/tree/master/src/strategies/EthernetTCP)      |     [LU](https://github.com/gioblu/PJON/tree/master/src/strategies/LocalUDP)      |     [GU](https://github.com/gioblu/PJON/tree/master/src/strategies/GlobalUDP)      |     [DU](https://github.com/gioblu/PJON/tree/master/src/strategies/DualUDP)      | [TL](https://github.com/gioblu/PJON/tree/master/src/strategies/ThroughLoRa)      |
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

✔️ compatible - ❌ not compatible

### Practical test
After selecting the medium to be used you can start to build your personal bus (that can be made by only two devices for testing):
```cpp  
 Arduino UNO        Arduino UNO
  _________   wire   _________
 | ||   |_||___     |         |
 ||       ||   |    ||       ||
 ||       ||   |    ||       ||
 ||       ||   |____||       ||
 |_________|        |_|_|__||_|
                      
```
A simple entry level test can be to setup a couple of Arduino Duemilanove / Uno boards connected together with one single wire on both pins 12 as described in the illustration above (also sharing commong ground). When the devices are wired it is possible to test their connectivity sending a packet from device 1 to device 2 and see if device 2 receives it blinking a LED:
```cpp
#include <PJON.h>
PJON<SoftwareBitBang> bus(1); // <Strategy name> bus(selected device id)

void setup() {
  bus.strategy.set_pin(12);
  bus.begin();
  bus.send_repeatedly(2, "B", 1, 1000000); // Send B to device 2 every second
}

void loop() {
  bus.update();
};
```
As you can see the code above, device 1 is simply sending a "B" every second to the device id 2.
```cpp
#include <PJON.h>
PJON<SoftwareBitBang> bus(2); // <Strategy name> bus(selected device id)

void setup() {
  pinModeFast(13, OUTPUT);
  digitalWriteFast(13, LOW); // Initialize LED 13 to be off
  bus.strategy.set_pin(12);
  bus.begin();
  bus.set_receiver(receiver_function);
};

void receiver_function(
  uint8_t *payload, 
  uint16_t length, 
  const PJON_Packet_Info &packet_info
) {
  if(payload[0] == 'B') {
    digitalWrite(13, HIGH);
    delay(30);
    digitalWrite(13, LOW);
  }
}

void loop() {
  bus.receive(1000);
};
```
On the receiver side is declared a receiver function that is called when a packet for the device is received. In this case, the function checks if the received character is "B" and if so, blinks the LED connected to pin 13. You should see the receiver device blinking every second.
