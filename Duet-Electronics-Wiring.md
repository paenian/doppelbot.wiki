The Duet electronics may be purchased at [duet3d.com](https://www.duet3d.com/) in the UK, or from [Filastruder](https://www.filastruder.com/collections/electronics/products/duet-wifi) in the US.

The Duet has an extensive [wiki](https://duet3d.com/wiki/Duet_Wiki) as well as a [forum](https://www.duet3d.com/forum/index.php) that's very useful for troubleshooting.

The electronics run [RepRapFirmware](https://github.com/dc42/RepRapFirmware), specifically the DC42 fork maintained by David Crocker.

[[/images/electronics/DuetWiFi.jpg|Picture of the Duet Wifi]]

These instructions are specifically written around the Duet Wifi; the Duet Ethernet will be identical, but these instructions should also work for the older Duet 0.8.5.

##Prerequisites
By now, the electronics should be physically mounted and connected to the power supply; as such, please ensure that the power supply is turned off!  Best to unplug it for extra safety.
See [[Power Wiring]] or [[Mounting Electronics]] if there's an issue.

The motors should also be mounted to the frame, as well as the bed; if not, check the [[bed]] assembly for the Z motors, or the [[Running the Belt]] instructions for the X and Y motors.


##Power
Please ensure that your board is powered off.

##X and Y Motors
Connect the X motor to X and the Y motor to Y.

##Z Motors
The three Z motors are wired in series - there are two ways to accomplish this: making a wiring loom, or using pre-crimped cables and a Z-Motor PCB.  The PCB requires one extra motor cable, and must be mounted to the printer rail.
1. [[Z Wiring Loom]]
2. [[Z Motor PCB]]

##Bed Relay and Thermistor

##Extruder Wiring
###motor
###thermistor
###hotend cooling fan
###print cooling fan
###bed sensor