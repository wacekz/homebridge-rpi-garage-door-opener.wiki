When the Raspberry Pi reboots GPIO pins are reset to their default state. This can cause your garage door to open without you issuing a command. To avoid such situation you need to select a pin with the initial state that will work with your relay.
The relay I used activates on low so I selected physical pin 7 (GPIO4) which is set high on reboot.

I used the following wiki page to choose the pin: [RPi BCM2835 GPIOs](https://elinux.org/RPi_BCM2835_GPIOs#SPI0_CE1_N).

You can also check homebridge-rasppi-gpio-garagedoor [README](https://github.com/benlamonica/homebridge-rasppi-gpio-garagedoor#important-note-on-pin-selection) for more information.
