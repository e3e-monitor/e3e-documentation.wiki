# Technical documentation

## e3e DAQ node v 1.0

The version 1.0 of the DAQ node is composed of :

* An Arduino Mega board, equipped with :
    * An Adafruit HMC5883 U [Magnetometer](Magnetometer) - communicating via i2c.
    * An Adafruit Ultimate [GPS] v.3.0 board - communicating via serial port (or optionally USB).
    * An XBEE shield broadcasting acquired data to all other nodes.
* A Raspberry Pi v2, equipped with :
    * A Cirrus Logic audio card for sound acquisition and analysis.

### Some ideas and leads to follow

* Link the GPS and Magnometer via i2c (reduce the GPS data rate).
* Make the communication layer independent from data acquisition -> GPS status, Magnometer and Sound are only dispatched upon request from the Raspberry Pi after signal analysis.

