# About PedalPi:

For more info about Pedal Pi and how to start, go to https://www.electrosmash.com/pedal-pi-start

# Repo Setup:

After cloning the repo you will have to do two things:
+ Install the bcm2835 lib
+ Enable the auto start up script

To install bcm2835, run the commands below. Once the library is installed you can test it with pedalPiTest.c. Note that any code using bcm2835 needs to run with elevated permissions.
```
wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.50.tar.gz;  // If there is a new release, this link should be changed.
tar xvfz bcm2835-1.50.tar.gz;
cd bcm2835-1.50;
./configure;
make;
sudo make install

gcc src/pedalPiTest.c -o pedalPiTest -l rt -l bcm2835
sudo ./pedalPiTest
```

Next setup the startup script by editing rc.local, I used nano text editor, by running the command `sudo nano /etc/rc.local`. Before line `exit 0`, enter the line `bash /home/pi/PedalPi/run.sh`. Once setup, when ever your raspberry pi starts up it will do the following:
+ If wifi is setup/connected properly, the git repo will undo any work that isn't pushed, clean the repo, and pull the latest from master
+ Makefile will be executed to compile and run pedalPi.c

# Contributing:


Compile files linking rt and bcm2835:
gcc -o example -l rt -l bcm2835
sudo ./example

Use header file:
#include <bcm2835.h>
