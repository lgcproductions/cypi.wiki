Coming Soon!

###Setting up SSH

https://www.raspberrypi.org/blog/#a-security-update-for-raspbian-pixel



###Setting Up LIRC.

Below works, I just need to make it look more pretty on this wiki.

Add this to your /etc/modules file:

    lirc_dev lirc_rpi gpio_in_pin=25 gpio_out_pin=22


Edit your /boot/config.txt file and uncomment out. 

    dtoverlay=lirc-rpi

Then add to the end of dtoverlay=lirc-rpi remember the comma at the start. 

    ,gpio_in_pin=26


For more info on how to configure a different IR remote please view -
https://www.modmypi.com/blog/raspberry-pis-remotes-ir-receivers

JONNY FIVE

https://github.com/rwaldron/johnny-five/wiki/Getting-started-with-Raspberry-Pi-node-red-and-IoT

https://nodered.org/docs/hardware/raspberrypi
