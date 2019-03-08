# Arduino Pro Mini 328 connections pinout
## Comms with bottom (UART)
* 0: RX1
* 1: TX0
## Rotor PWM
* 3, 5, 6, 9 (analogueWrite)
## IR sensor input
* A0, A1, A2, A3 (ADC)
## I2C connection to MPU6050
* A4: SDA
* A5: SCL
* 10: Digital interrupt
## Miscellaneous
* May be a good idea to use Reset pin to implement soft kill switch.