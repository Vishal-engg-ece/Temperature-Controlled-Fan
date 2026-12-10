# Temperature-Controlled-Fan
An Arduino UNO-based Temperature Controlled Fan System using a DHT11 sensor, 16×2 I2C LCD, and PWM motor control. Automatically adjusts DC fan speed based on ambient temperature for smart cooling and embedded automation.

Temperature Controlled Fan Using Arduino UNO
An Arduino-based automatic fan controller that reads ambient temperature from a DHT11 sensor, selects a PWM output, drives a DC fan through a suitable motor driver, and displays temperature and PWM on a 16x2 I2C LCD.

Hardware
Arduino UNO
DHT11 temperature/humidity sensor (module or bare sensor with required pull-up)
16x2 LCD with I2C backpack
DC motor/fan
Logic-compatible motor driver or appropriately rated MOSFET driver
External motor power supply matched to the motor
Breadboard and jumper wires
Flyback protection as required by the motor/driver
Pin connections

Module	        Pin	                Arduino UNO
DHT11	          VCC	                    5V (if supported by module)
DHT11	          GND	                    GND
DHT11	          DATA	                  D2
I2C LCD         VCC	                    5V
I2C LCD         LCD	                    GND	GND
I2C LCD         LCD	SDA	                A4
I2C LCD         LCD	SCL	                A5
Motor driver	  PWM / enable input	    D9
Motor driver	  GND / logic reference	  Arduino GND
Motor	          Output terminals	      Motor driver output
Motor supply	  Positive / negative	    Driver motor-power input

Temperature-to-PWM mapping

Temperature	               PWM	  Fan setting
33°C or below        	     0	    OFF
Above 33°C up to 35°C	    120	    Low
Above 35°C up to 38°C	    180	    Medium
Above 38°C	255	Maximum command

PWM is a control command, not an RPM measurement. Actual speed depends on the motor, driver, and supply voltage.

Software setup
1.Install the Arduino IDE.
2.Install these libraries through Tools → Manage Libraries:
`DHT sensor library` by Adafruit
`Adafruit Unified Sensor` (dependency)
`LiquidCrystal I2C` (a compatible library exposing `LiquidCrystal_I2C`)
3.Open `src/temperature_controlled_fan.ino`.
4.Select Arduino UNO and the correct serial port.
5.Upload the sketch.
6.If the LCD is blank, verify its I2C address. The sketch defaults to `0x27`; some modules use `0x3F`.

Expected behavior

The LCD shows temperature and selected PWM.
Invalid sensor readings cause the fan output to be set to zero and an error message to be displayed.
The control loop updates approximately once per second.

Safety and testing
* Verify motor voltage and stall current before selecting the driver and power supply.
* Test the sensor and LCD before connecting the motor.
* Test the motor driver with a current-limited/suitable supply where possible.
* Disconnect power before changing wiring.
* Do not exceed component voltage/current ratings.

Future improvements

The report identifies hysteresis/filtering, improved temperature sensing, tachometer-based RPM measurement, user-adjustable thresholds, and an improved enclosure/driver as possible extensions.
