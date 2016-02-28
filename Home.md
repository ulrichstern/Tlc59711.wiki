# Tlc59711

An Arduino library for controlling TI's TLC59711.

### Why?

There already is [Adafruit's library](https://github.com/adafruit/Adafruit_TLC59711), which I used initially.  After working with and improving Adafruit's code for some time, little was left of the original code, and I decided to do a rewrite from scratch.  The new library offers these advantages:
* significantly improved SPI performance
 * on the Arduino Uno, the speedup between the fastest data transfer modes of old and new library is about 3.5 times
* test code with good code coverage and focus on reliability
* avoids deprecated SPI library calls (making it, e.g., Teensy compatible)
* wider API
 * data transfer modes have wider range and can be changed online
 * access to the TLC59711's global brightness control and TMGRST bit
 * convenience functions that set values for all chips and LEDs
* fixed some minor issues

### API documentation

See the comments in [Tlc59711.h](https://github.com/ulrichstern/Tlc59711/blob/master/Tlc59711.h).  There are also two example sketches: the library's [HelloWorld.ino](https://github.com/ulrichstern/Tlc59711/blob/master/examples/HelloWorld/HelloWorld.ino) and [Tlc59711Test.ino](https://github.com/ulrichstern/Tlc59711/blob/master/examples/Tlc59711Test/Tlc59711Test.ino), which runs multiple tests and uses most of the library in the process.

### Flickering

Flickering seems a common problem with PWM LED drivers, and two of the tests in [Tlc59711Test.ino](https://github.com/ulrichstern/Tlc59711/blob/master/examples/Tlc59711Test/Tlc59711Test.ino) aim at making possible flickering visible.  They were inspired by the discussion on this [post](http://procrastinative.ninja/2014/07/19/tlc5947-via-spi-on-raspberry-pi/) and this [thread](https://forum.pjrc.com/threads/28460) on PJRC's Forum.  For my setup (Arduino Uno, [Adafruit boards](https://www.adafruit.com/products/1455)), none of the data transfer modes used during the tests caused flickering.

### Running the tests

See [Running Tlc59711Test](wiki/Running-Tlc59711Test).

### Data transfer speed

At 10 MHz SPI clock (the TLC59711's maximum), a bit should take as little as 0.1 μs.  The Arduino Uno seems not to support 10 MHz and use 8 MHz instead, making the theoretical minimum 0.125 μs per bit.

On the **Arduino Uno**, the fastest the library can transfer is 0.27 μs per bit (see below), so it is about a factor 2 off.  Adafruit's library needs about 0.93 μs per bit in its fastest mode (not shown).  Also note that the difference between the fastest SPI library option and the "no hardware support" option is almost 2 orders of magnitude.

    testing Tlc59711 library
    number chips: 2
  
    test: timing 100 write() calls
    xfer: SPI, 10 MHz, buffer...
      per write(): 120.1 us, per bit: 0.27 us
    xfer: SPI, 10 MHz, 16 bits at a time...
      per write(): 148.0 us, per bit: 0.33 us
    xfer: SPI, 2 MHz, buffer...
      per write(): 292.4 us, per bit: 0.65 us
    xfer: no hardware support, interrupts...
      per write(): 8909.7 us, per bit: 19.89 us

On the **Teensy 3.2**, using [`transfer16()`](https://www.arduino.cc/en/Reference/SPITransfer) ("16 bits at a time" below) is faster than a buffer transfer and gets close to the theoretical minimum of 0.125 μs per bit:

    test: timing 100 write() calls
    xfer: SPI, 10 MHz, buffer...
      per write(): 78.4 us, per bit: 0.18 us
    xfer: SPI, 10 MHz, 16 bits at a time...
      per write(): 60.2 us, per bit: 0.13 us
    xfer: SPI, 2 MHz, buffer...
      per write(): 238.4 us, per bit: 0.53 us
    xfer: no hardware support, interrupts...
      per write(): 540.5 us, per bit: 1.21 us

### How does the TLC59711 know when a transfer is done?

The TLC59711 keeps track of the duration between the last two SCKI rising edges.  If it does not see a SCKI rising edge for 8 times this duration (and the MSB-side of its shift register has the command code 25h), a latch pulse is generated (see [datasheet](https://www.adafruit.com/datasheets/tlc59711.pdf) pg. 22).  So it is important to
* transfer the data for all cascaded TLC59711 chips with **not too much variation in time per bit**.  This is the reason the library disables interrupts via `cli()` during `write()` (see [Tlc59711.cpp](https://github.com/ulrichstern/Tlc59711/blob/master/Tlc59711.cpp)).  Without hardware support, however, the Arduino Uno needs about 20 μs per bit (see above), which makes disabling interrupts less important.  Moreover, 20 μs per bit is about 4.5 ms per chip, and disabling interrupts for more than 1 ms causes, e.g., `millis()` and `micros()` to be incorrect, see this [Stack Exchange answer](http://arduino.stackexchange.com/a/4381/14765).
* **wait after the transfer** if one wants to guarantee that the new values get latched (become active).  In the library, `delayMicroseconds(postXferDelayMicros_)` at the end of `write()` serves this purpose.  The default value for `postXferDelayMicros` without hardware support (see `beginSlow()` in [Tlc59711.h](https://github.com/ulrichstern/Tlc59711/blob/master/Tlc59711.h)) is appropriate for the Arduino Uno; but, for example, 12 μs would be sufficient for the Teensy 3.2.

### Electronics notes

While I like the [Adafruit boards](https://www.adafruit.com/products/1455), their pin naming is "not optimal":
* Adafruit's VCC is connected to the TLC's VREG (**not** the TLC's VCC)
* Adafruit's V+ is connected to the TLC's VCC

For my setup, I used the lower Application Circuit Example on page 2 of the [datasheet](https://www.adafruit.com/datasheets/tlc59711.pdf), powering the TLCs directly from the Arduino Uno's 5V and using a VLED of 9V (with four 2.1V LEDs per channel).  Note that not connecting VREG to VCC and 5V can damage the chip when using a 5V microcontroller: VREG would have been 3.3V then, the *absolute maximum* voltage on SDTI and SCKI according to the datasheet is VREG + 0.6V, and the datasheet states "Stresses beyond those listed under absolute maximum ratings may cause permanent damage to the device."

Adafruit actually got this wrong in their "learn" article for the board, see page [Connecting to the Arduino](https://learn.adafruit.com/tlc5947-tlc59711-pwm-led-driver-breakout/connecting-to-the-arduino).  In addition, for their wiring, the TLC regulates its VREG pin to 3.3V, and the pin is connected to the Arduino's 3.3V output.  This seems wrong, but how much harm is done due to this likely depends, e.g., on how precise the two regulators are.