Generally, if communication is absent, intermittent or slow, follow through this common list of possible quicks:
  * If necessary use common ground for each device
  * Check software pin configuration
  * Check physical pin wiring connection
  * Check device id configuration
  * Other tasks are occupying all the available loop time
  * Uncorrect packet length passed to `send`
  * Forgot to call `update()` or `receive()` ? 
  * Calling `update()` and having defined  `#define PJON_MAX_PACKETS 0`?
  * If using [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/strategies/SoftwareBitBang) add a 1-5MΩ pull-down resistor if not present 

If you haven't identified the problem or you are a more advanced user, porting a new device or architecture, pull PJON's latest stable version from this repository and run the `NetworkAnalysis` and `SpeedTest` examples. These 2 tests are designed to benchmark communication channel performance and reliability:
* Absolute communication speed
* Practical bandwidth or channel throughput
* Number of packets sent in the test window
* How many errors detected with CRC
* How many times the receive function ended with no reception
* How many times the channel is found busy
* Accuracy ( packets sent / packets received with mistakes ratio)

#### Range 
* **Long distance between devices.**
* Many failed receptions.
* Many mistakes detected by CRC.

You are probably near the maximum distance range of your system. The solution can be to higher transmission power if possible.

#### Interference
* **Channel detected busy many times.**
* Many mistakes detected by CRC.
* Low or absent communication speed.

Device avoids to transmit over noise to ensure correct communication, when the medium is affected by noise, data throughput and communication reliability drops. Because of interference are also detected mistakes by CRC. See the dedicated wiki page [Deal with interference](https://github.com/gioblu/PJON/wiki/Deal-with-interference).

#### Timing
* **Many failed receptions.**
* Many mistakes detected by CRC.
* Low or absent communication speed.

Bad syncronization or timing configuration. If you are porting a new device or architecture to [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/strategies/SoftwareBitBang), [AnalogSampling](https://github.com/gioblu/PJON/tree/master/strategies/AnalogSampling) or [OverSampling](https://github.com/gioblu/PJON/tree/master/strategies/OverSampling) consider that each MCU can need a different timing configuration because of clock or system discrepancies. Try tweaking `BIT_WIDTH`, `BIT_SPACER`, `READ_DELAY` and `ACCEPTANCE` in `Timing.h`.

#### Execution time
* **Low quality of communication also after tuning / timing tweek.**
* Many failed receptions.
* Many CRC detected mistakes.
* Low or absent communication speed.

Every architecture needs a different time to execute PJON, so at the point where it should start to read the first bit of a byte, after initial padding bits, it can be shifted relatively to the transmitter, and so not able to read correctly the bit sequence. `READ_DELAY` constant in `Timing.h` regulates the correct positioning of the 8 readings in each bit. Take in consideration that a still not ported MCU/architecture may not be fast enough to run PJON, try using a faster clock or optimize digital I/O perfomance.