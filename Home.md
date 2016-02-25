# Tlc59711

An Arduino library for controlling TI's TLC59711.

### Why?

There already is [Adafruit's library](https://github.com/adafruit/Adafruit_TLC59711), which I used initially.  After working with and improving Adafruit's code for some time, little was left of the original code and a rewrite seemed sensible.  The new library offers these advantages:
* avoids deprecated SPI library calls (making it, e.g., Teensy compatible)
* significantly improved SPI performance
* added API access to global brightness and TMGRST bit
* added convenience functions that set values for all chips and LEDs
* fixed some minor issues

### API Documentation

See the comments in [Tlc59711.h](https://github.com/ulrichstern/Tlc59711/blob/master/Tlc59711.h).  There is also an Arduino [sketch](https://github.com/ulrichstern/Tlc59711/blob/master/examples/Tlc59711Test/Tlc59711Test.ino) that shows how to use the library and runs multiple tests.

### Flickering

Flickering seems a common problem with PWM LED drivers, and several of the tests in the Arduino [sketch](https://github.com/ulrichstern/Tlc59711/blob/master/examples/Tlc59711Test/Tlc59711Test.ino) aim at making possible flickering visible.  They were inspired by the discussion on this [post](http://procrastinative.ninja/2014/07/19/tlc5947-via-spi-on-raspberry-pi/) and this [thread]() on PJRC's Forum.  For my setup (Arduino Uno, [Adafruit boards](https://www.adafruit.com/products/1455)), none of the data transfer modes used during the tests caused flickering.

### Data Transfer Speed

At 10 MHz SPI clock (the TLC59711's maximum), a bit should take as little as 0.1 μs.  The Arduino seems not to support 10 MHz and use 8 MHz instead, making the theoretical minimum 0.125 μs per bit.

On the **Arduino Uno**, the fastest the library can transfer is 0.27 μs per bit (see below), so it is about a factor 2 off.  Adafruit's library needed about 0.93 μs per bit.  Also note that the difference between the fastest SPI library option and the "no hardware support" option is almost 2 orders of magnitude.

    testing Tlc59711 library
    number chips: 2
  
    test: timing 100 write() calls
    xfer: SPI, 10 MHz, buffer...
      per write(): 120.1 us, per bit: 0.27 us
    xfer: SPI, 10 MHz, buffer, TMGRST=0...
      per write(): 120.0 us, per bit: 0.27 us
    xfer: SPI, 10 Mhz, 16 bits at a time...
      per write(): 148.0 us, per bit: 0.33 us
    xfer: SPI, 2 MHz, buffer...
      per write(): 292.4 us, per bit: 0.65 us
    xfer: no hardware support, interrupts...
      per write(): 8909.7 us, per bit: 19.89 us
