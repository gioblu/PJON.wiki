During the design of a single wire network using [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/src/strategies/SoftwareBitBang) extreme care must be taken to avoid any risk. A lightning strike nearby, heavy equipment wired up to the same power supply or other external sources may induce sudden but destructive voltage spikes that could cause damage to the input-output pins, magic smoke or even fire.

### Avoid ground loop
Before cutting the wires read about the [ground loop](https://en.wikipedia.org/wiki/Ground_loop_(electricity)). Generally is necessary to carry a ground along with the bus line although it is extremely important to design the wiring in such a way that grounds, in any point of the bus, have no potential between them. Ground loop and induced AC on the bus can be destructive, to avoid risks, if possible use a star topology for ground distribution, keep as much distance as possible between the wiring and AC appliances, do not use the same electrical conduit used for AC wiring and, to be sure, apply also the protective circuitry described below.

### Current limiting resistor
```
                               ______
                              |      |
                              |DEVICE|
                              |______|
                                 |
PJDL SINGLE WIRE BUS ____/\/\/\__| IO PIN
                        110-180 Ω
```
Pins can be optionally protected against overload adding a current limiting resistor to each connected pin. The resistor value can be obtained solving the following equation R = (operating voltage / pin max current drain), for example to obtain the current limiting resistor value for an Arduino Uno simply substitute its characteristics: R = (5v / 0.030A) = 166.66Ω.

### Transient voltage suppressor
```
                               ______
                              |      |
                              |DEVICE|
                              |______|
PJDL SINGLE WIRE BUS ____________| |
                            |      |
                           TVS     |
            GND      _______|______| 
```
A transient-voltage-suppression (TVS) diode can be used to protect IO pins from voltage spikes induced on the bus and can respond to over-voltages faster than other common over-voltage protection components such as varistors.
