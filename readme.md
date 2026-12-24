<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
  <img alt="McLaughlin Engineering" src="images/logo-light.svg" width="320">
</picture>

> **Archived.** This project is no longer maintained or sold. The files stay here for reference. See [mclaughlin.engineering](https://mclaughlin.engineering) for current work.

Quad Thermocouple Interface
===========================

This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.

Designed by McLaughlin Engineering.

![Earlier MAX6675 version of the board](images/board.jpg)

*Earlier MAX6675 version of the board*

Summary
-------

A four channel thermocouple interface built around the MAX31855 thermocouple-to-digital converter. Each channel has its own PCB thermocouple connector and chip select line, and all four share one SPI clock and data line. An on-board 3.3V regulator and TXB0106 level shifter let it connect directly to a 5V microcontroller such as an Arduino.

For Arduino code, see the [MAX31855 Arduino Library](https://github.com/mcleng/MAX31855_Library).

Board Specs
-----------

* Dimensions: 2.25" x 2.0"
* Chips: MAX31855 (4), TXB0106 (1), LP298x 3.3V regulator (1)
* Supply: 5V
* Header: 2x5 0.1" pitch

| Pin | Signal | Pin | Signal |
| --- | --- | --- | --- |
| 1 | CS1 | 2 | CS2 |
| 3 | CS3 | 4 | CS4 |
| 5 | SO | 6 | SCK |
| 7 | LED1 (status) | 8 | 3.3V out |
| 9 | +5V in | 10 | GND |

Versions
--------

### v2.0

* Changed to the MAX31855, with a level shifter and power supply
* PCB marked 01-2012

### v1.4

* First version on GitHub
