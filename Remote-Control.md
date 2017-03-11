 git clone https://github.com/jpbarraca/pynrf24.git
 cd pynrf24
 sudo python setup.py install

(possible isnatll code) sudo pip install -e git+https://github.com/jpbarraca/pynrf24.git#egg=nrf24



# Hardware side
nrf24l01 x 2

# Software Side

### Install the raspberry pi dependancies

    sudo apt-get update
    sudo apt-get install python-dev
    sudo apt-get install python-rpi.gpio
    
    #add this two modules: i2c-bcm2708 i2c-dev
    sudo nano /etc/modules 
    
    sudo apt-get install python-smbus
    sudo apt-get install i2c-tools
    
    # do COMMENT the lines with spi and i2c modules
    sudo nano /etc/modprobe.d/raspi-blacklist.conf

### install Node.js
    sudo apt-get install nodejs

## Install the Library for the pi
    #install git
    sudo apt-get install git
    #move to home
    cd ~
    #clone the RF24 repos from edoardoo's github fork
    git clone https://github.com/edoardoo/RF24RaspberryCommunicator.git

    #retrieve the RF24 libs
    cd ~/RF24RaspberryCommunicator/
    git submodule init
    git submodule update


If you receive the below error then simply follow these steps.

    remote.cpp: In function ‘int main(int, char**)’:
    remote.cpp:98:12: error: ‘sleep’ was not declared in this scope
    sleep(1);
    ^
    Makefile:28: recipe for target 'remote' failed
    make: *** [remote] Error 1

### Step One, Edit remote.cpp
    sudo nano remote.cpp

### Step Two, Adding extra code.

Add the below code to the head portion of the file

    #include <unistd.h>

### additional notes and links

http://hack.lenotta.com/arduino-raspberry-pi-switching-light-with-nrf24l01/

http://invent.module143.com/daskal_tutorial/rpi-3-tutorial-13-wireless-pi-to-pi-python-communication-with-nrf24l01/

https://www.raspberrypi.org/forums/viewtopic.php?f=45&t=85504

http://tmrh20.github.io/RF24/RPi.html

https://github.com/TMRh20/RF24/blob/master/examples_linux/gettingstarted.cpp