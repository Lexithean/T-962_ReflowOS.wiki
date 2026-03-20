Welcome to the T-962 improvements wiki!

(Some discussions started in the Hackaday thread here: http://hackaday.com/2014/11/27/improving-the-t-962-reflow-oven/ )

### Getting Started
- [[Backing Up Stock Firmware]] — **do this before flashing**
- [[Flashing the LPC21xx controller]] — how to flash the firmware
- [[Prebuilt firmware]] — download prebuilt `.hex` files
- [[Changelog]] — full release history and credits

### T-962C Users
This fork adds support for the T-962C (largest oven). See the [[T-962C Guide]] for firmware settings and hardware fixes to address the T-962C's insufficient heating power.

Image of the modification of the internal controller board to be able to do cold-junction compensation (large image if downloaded):
![DS18B20 temperature sensor for cold-junction compensation in the T-962 reflow oven](wiki/images/tempsensor-mod.jpg)

The white ISP connector closest to the red LED is not the standard one as I wanted a sixth pin (to the far right) that is hooked up to 3.3V so I have a target voltage reference for my UART interface. Never a good thing to drive UARTs on SoCs if the SoC itself is not powered.

Screenshots from v0.2.1:

Main menu:
![Main menu](wiki/images/v0.2.1-mainmenu.jpg)

Setup menu:
![Setup menu UI](wiki/images/v0.2.1-setupmenu.jpg)

Bake/manual setpoint mode:
![Bake mode/manual UI](wiki/images/v0.2.1-bakemode.jpg)

Select profile UI:
![Select profile UI](wiki/images/v0.2.1-selectprofile.jpg)

Edit Custom profile mode:
![Edit Custom profile UI](wiki/images/v0.2.1-editprofile.jpg)

Reflow UI running low-temp lead-free profile:
![Reflow UI running low-temp lead-free profile](wiki/images/v0.2.1-low-temp-reflow.jpg)

Reflow UI running standard lead-free profile:
![Reflow UI running standard lead-free profile](wiki/images/v0.2.1-lf-reflow.jpg)
