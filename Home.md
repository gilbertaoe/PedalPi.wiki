# About PedalPi:

For more info about Pedal Pi and how to start, go to https://www.electrosmash.com/pedal-pi-start

# Contributing:


Compile files linking rt and bcm2835:
gcc -o example -l rt -l bcm2835
sudo ./example

Use header file:
#include <bcm2835.h>
