LEDs can be driven / powered / controlled in different ways. They all have in common:
 - the (average) brightness is roughly proportional to the (average) current flowing through the LED
 - the (average) current must stay below a certain limit, or the LED will be destroyed

Here, "average" relates to pulses and fluctuations in the current which are typically in the range of milli- or microseconds.

## ESP-driven PWM with resistors
The first iteration of *besteLampe!* (Main Module v1, LED Module A and A2) uses series resistors to limit the maximum current to a save value, so that you could directly apply 24V to the board and the LEDs would light up at 100% of the specified brightness. The Main Module uses one MOSFET per LED channel for PWM - Pulse Width Modulation, which is basically turning the LED on and off so fast that the human eye can't recognize it, and instead interprets it as reduced brightness. In each instant with the LEDs turned on, the current is still limited by the series resistors.

While this driving scheme works quite well, it has two major disadvantages:
 - mediocre efficiency: about 1/4 of the power is lost inside the resistors without generating any light
 - you need to have the right count of LEDs in series - usually 5 to 8, depending on the actual LED model and color - or the efficiency gets much worse

Also, this driving scheme cannot adapt to changing circumstances. For example, LEDs which change their forward voltage when their temperature changes, and when aging. If the power supply would change its voltage, it would not compensate for that as well.

## Constant current driver
A "constant current driver" is a circuit that is tuned to provide a specific current. You can then hook up one or more LEDs in series, and the circuit keeps the current constant, somewhat independent of the number and type of LEDS, their age and temperature, and the input voltage from the power supply. This circuit does not need a series resistor to limit the current (technically, there is a resistor in series that is involved in regulating the current, typically called `R_sense`. It has a **very** low resistance and wastes practically no power). 

When it is operated within certain parameters, it's also much more efficient than the first approach.

But how do you change the brightness when the circuit is designed to keep the current always constant?

There may be some constant current drivers which make that impossible. But most of them will offer one or more ways to influence the (average) current:
- analog dimming
  - controlled by analog voltage
  - controlled by PWM input
  - controlled via a digital protocol, e.g. over I2C or SPI
- pwm dimming
  - controlled via PWM input (pulsed signal)
  - controlled via a digital protocol, e.g. over I2C or SPI

Here, analog dimming means: adjusting the current, and PWM dimming means: switching the output on and off, while keeping the current constant as long as it is switched on.

While it is possible to create a "constant current driver" circuit from a lot of basic components (like transistors), it's usually centered around an IC that handles many of the complex tasks, and only needs some passive components to work. There are dozens or hundreds of different ICs, but it's hard to find the right one...