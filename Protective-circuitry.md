When deploying an application that uses SoftwareBitBang and so the PJDL protocol over a sigle wire (and a common ground) to communicate between its subsystems extreme care must be taken to avoid any physical damage.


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
