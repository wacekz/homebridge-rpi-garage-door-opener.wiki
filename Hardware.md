The project modifies a garage door opener that uses a single momentary push button mounted on the wall to move the garage door. The button moves and stops the door and also changes the direction.

# Hardware components:
* Raspberry Pi
* SainSmart 2-Channel Relay Module. Available on [Amazon](https://www.amazon.com/gp/product/B0057OC6D8/ref=oh_aui_detailpage_o05_s00?ie=UTF8&psc=1).
* 2 Directed Electronics 8600 Micro Magnetic Switches. Available on [Amazon](https://www.amazon.com/gp/product/B0009SUEZY/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1).

# Note
I have Raspberry Pi 2 but any model should work fine. In steps below I use [physical pin numbering](https://pinout.xyz).

# Connecting the relay
After reading [Works with 3.3v signals; provide 5v coil power](https://www.amazon.com/gp/customer-reviews/R3PZYL9PI4Z3W0/ref=cm_cr_srp_d_rvw_ttl?ie=UTF8&ASIN=B0057OC6D8) and [selecting the pin](https://github.com/wacekz/homebridge-rpi-garage-door-opener/wiki/Selecting-pin-for-the-relay) I decided to remove the jumper connecting JD-VCC and VCC on the relay and plug the relay to Raspberry Pi in the following way:
* JD-VCC to pin 2 (5V)
* VCC to pin 1 (3.3V)
* GND to pin 6 (ground)
* IN1 to pin 7 (GPIO4)

I connected relay K1 normally open terminals to the same garage door opener terminals that attach the wall button. K1 normally open is the middle screw and the screw neighboring K2.

![Relay Wiring](https://github.com/wacekz/homebridge-rpi-garage-door-opener/wiki/images/Relay_Wiring.jpg)

# Connecting closed sensor
With the garage door closed I attached the closed sensor to the rail so it does not move and the magnet to the arm that pulls the garage door up.

![Door Closed Sensor](https://github.com/wacekz/homebridge-rpi-garage-door-opener/wiki/images/Close_Sensor.jpg)

I used pin 29 and 30 (ground) for the sensor.

# Connectin open sensor
With the garage door fully open I attached the open sensor to the rail parallel to the magnet. I used pin 31 and 34 (ground).

# It is not hardware but...
Here is the part of config.json that defines the garage door opener:

 ```
{
    "accessory": "RaspPiGPIOGarageDoor",
    "name": "Garage Door",
    "doorSwitchPin": 7,
    "doorSwitchValue": 0,
    "doorSwitchPressTime": 0.5,
    "closedDoorSensorPin": 29,
    "closedDoorSensorValue": 1,
    "closedDoorResistor": 2,
    "openDoorSensorPin": 31,
    "openDoorSensorValue": 1,
    "openDoorResistor": 2,
    "doorPollTime" : 1,
    "doorOpenTime": 13
}
 ```
