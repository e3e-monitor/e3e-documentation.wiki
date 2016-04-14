# Technical documentation

## e3e DAQ node v 1.0

The version 1.0 of the DAQ node is composed of :

* An Arduino Mega board, equipped with :
    * A Sparkfun HMC5883 U [Magnetometer](Magnetometer) - communicating via i2c. -> https://www.sparkfun.com/products/10530
    * An Adafruit Ultimate [GPS] v.3.0 board - communicating via serial port (or optionally USB).
    * An XBEE shield broadcasting acquired data to all other nodes.
    * A temperature sensor TMP36 - with an analogic output (requires an analog input or an ADC chip).
* A Raspberry Pi v2, equipped with :
    * A Cirrus Logic audio card for sound acquisition and analysis.

### Some ideas and leads to follow

* Centralize data and metadata (timestamping, data quality) on the Raspberry Pi
    * Integrate a temperature sensor with i2c support (such as https://www.sparkfun.com/products/11931).
    * Link the GPS to the Pi via SPI.
    * Teensy data acquisition  over 4 microphones and ADC to a data logger, then on to the gateway node.
* Make the communication layer independent from data acquisition -> GPS status, Magnetometer and Sound are only dispatched upon request from the Raspberry Pi after signal analysis. The timestamp must originate from the pi for more accuracy, event metadata (gps, temperature, RTC) must be available at the time of collection for dispatch.

