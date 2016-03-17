# Running Tlc59711Test

This page has a few notes on running the library's test code ([Tlc59711Test.ino](../blob/master/examples/Tlc59711Test/Tlc59711Test.ino)).

**Note**: this page is slightly outdated; it does not yet include the "latch pulse" test I recently added to the test code.  But the "latch pulse" test is also in a separate sketch ([LatchPulseTest.ino](../blob/master/examples/LatchPulseTest/LatchPulseTest.ino)) to demonstrate the problem for Adafruit's library, and the comments in that sketch describe the test.

### Basics

One iteration of the test loop (see sample output below) has three parts:

1. timing of `write()` (see [Tlc59711.h](../blob/master/Tlc59711.h))
2. flicker and reliability tests ("flicker ramp," "blink," and "flicker constant")
3. API tests ("brightness red" and "R0 1st chip, B3 last chip")

You should observe your LEDs for flickering (values are written at about 30 Hz) during the tests in 2., at least for the transfer mode you plan to use.  (The flicker and reliability tests are run for each transfer mode.)

The API tests in 3. were mainly for myself.  They are run for only the "SPI, 10 MHz, buffer" transfer mode.

### One iteration of test loop

Sample output on Arduino Uno:

    testing Tlc59711 library
    number chips: 2

    test: timing 100 write() calls
    xfer: SPI, 10 MHz, buffer...
      per write(): 120.1 us, per bit: 0.27 us
    xfer: SPI, 10 MHz, buffer, TMGRST=0...
      per write(): 120.0 us, per bit: 0.27 us
    xfer: SPI, 10 MHz, 16 bits at a time...
      per write(): 148.0 us, per bit: 0.33 us
    xfer: SPI, 2 MHz, buffer...
      per write(): 292.4 us, per bit: 0.65 us
    xfer: no hardware support, interrupts...
      per write(): 8909.7 us, per bit: 19.89 us
    xfer: no hardware support, no interrupts...
      skipped

    xfer: SPI, 10 MHz, buffer...
    test: flicker ramp
    test: blink
    test: flicker constant

    xfer: SPI, 10 MHz, buffer, TMGRST=0...
    test: flicker ramp
    test: blink
    test: flicker constant

    xfer: SPI, 10 MHz, 16 bits at a time...
    test: flicker ramp
    test: blink
    test: flicker constant

    xfer: SPI, 2 MHz, buffer...
    test: flicker ramp
    test: blink
    test: flicker constant

    xfer: no hardware support, interrupts...
    test: flicker ramp
    test: blink
    test: flicker constant

    xfer: no hardware support, no interrupts...
    test: flicker ramp
    test: blink
    test: flicker constant

    xfer: SPI, 10 MHz, buffer...
    test: brightness red
    test: R0 1st chip, B3 last chip

### Cool idea?

In principle, one could do a special test setup with, e.g., small resistors in series with the LEDs and have the Arduino `analogRead()` the voltages in these resistors continuously to automatically look, e.g., for flickering issues.