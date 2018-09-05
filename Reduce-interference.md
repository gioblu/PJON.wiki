![PJON Interference wiki](http://www.gioblu.com/PJON/PJON-radio.jpg)

Interference presence can be detected using the [NetworkAnalysis](https://github.com/gioblu/PJON/tree/master/examples/ARDUINO/Local/SoftwareBitBang/NetworkAnalysis) example and its results. If the bus is detected many times **busy**, this means that the bus is acting as an antenna and interference is induced in the conductor reaching the high logical state also if the bus is not in use and its state is expected to be low. AC wiring can induce the 50Hz wave in a [PJDL](https://github.com/gioblu/PJON/blob/master/src/strategies/SoftwareBitBang/specification/PJDL-specification-v2.0.md) bus if close enough (see [video demonstration](https://www.youtube.com/watch?v=0EUNtM_dAFU)). 

### Pull-down resistor
A pull-down resistor is commonly used to discharge induced interference. 
```cpp
I/O PIN ------------------- BUS
                      |
GND -------[/\/]------/

           resistor 500 KΩ - 10 MΩ
```
The correct resistor value to be applied is very variable (500 KΩ - 10 MΩ) depending on the bus topology and interference magnitude, but it is often near to the mega ohm order. To find the correct resistor value run the [NetworkAnalysis](https://github.com/gioblu/PJON/tree/master/examples/ARDUINO/Local/SoftwareBitBang/NetworkAnalysis) example and start testing the resistors in descending order until the number of **busy** is around 0. 

### Ferrite bead
If interference and or CRC errors are still present, a strong palliative is the use of ferrite beads. Many devices where digital communication is used are equipped with it (see Sony Playstation wired controller). 
```cpp
              _______
             |       |
I/O PIN -----|-------|----- BUS
             |_______|

            ferrite bead
```   
### Power supply filtering
Bandwidth loss related to the system's power consumption is the sign of power supply interference. Try to avoid when possible to feed devices with a power supply shared with highly demanding appliances like servos, motors or actuators. If it is required, at least place a diode connected to `VIN`, able to block inverse current from the `VIN` pin back to the wire and use a capacitor to fill temporary feeding shortages.
```cpp
GND ------
         |    
        === capacitor
         |
VIN ---------[|__]------- POWER SUPPLY FEED

             diode
```
The solution described above can reduce but not eliminate transient voltage spikes. 

### Diodes in opposition
A more decisive way to deal with transient voltage is to use diodes in opposition. This technique reduces the short duration electrical spikes that can occur because of power shortages or power transitions in other large equipment on the same power line.
```cpp
             diode                       diode

GND ---------[__|]--------------|--------[__|]--- POWER SUPPLY FEED
                                |                
                /-----[/\/]-----/  
                |
                |     resistor
I/O PIN  -------|-------------------------------- BUS                         
```
### Coaxial cable
A serious step towards reliability is to use a well insulated wire, for example a coaxial cable in one of its forms, from earbuds wire to super-expensive gold-plated radio equipment. Thanks to the "sock" ground shielding the use of this sort of cable highly reduces interference and is also really handy, connecting also the ground with only one wire.

```cpp
 _______                                   _______
|       | I/O PIN                 I/O PIN |       |
|       |\                               /|       |
| ID 1  | > ====== COAXIAL CABLE ====== < | ID 2  |
|       |/                               \|       |
|_______| GND                         GND |_______|
```    
