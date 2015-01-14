***
# About
NeatoDash is a project that hacks the Neato XV-11 to form an Autonomous Lidar Robotic Security System. In a controlled environment it can locate targets and intimidate them with a shiny rubber band gun. If that fails, then it will take them down. This was the final project for ESE350 - Embedded Systems - taught by Professor Rahul Mangharam. The assignment was to hack something and this is what we came up with.

### Team Members
* [Alfredo Muniz](http://muniza.github.io)
* Vijay Govindarajan

***
# Gallery

Video Demonstration (Click Image) 

<a href="http://www.youtube.com/watch?feature=player_embedded&v=C4zP0aUcJtM
" target="_blank"><img src="http://img.youtube.com/vi/j2Ao39SXSI4/0.jpg" 
alt="Click for Video" width="720" height="540" border="10" /></a>

NeatoDash Complete:
![NeatoDash](https://github.com/muniza/neatodash/blob/master/img/neatodash.png)

Hacking the Serial Port:

![Serial](https://github.com/muniza/neatodash/blob/master/img/serial.jpg)

Setting up a Test Environment:

![Test](https://github.com/muniza/neatodash/blob/master/img/setup.jpg)

Analyzing the Results:
![Results](https://github.com/muniza/neatodash/blob/master/img/sensing.png)

***
# Technical Details

System Overview:
![system](https://github.com/muniza/neatodash/blob/master/img/system.png)

The full details are covered in the [report](https://docs.google.com/uc?export=download&id=0B40uEpRzMnl5RGhGdjVqLXY3R2c) and the [project blog](http://neatodash.blogspot.com)

Library used for wireless: [MRF24J40 library](http://mbed.org/users/mlab4/code/ESE350-Whack-a-Mole/)

Library used for serial: [MODSERIAL library](http://mbed.org/cookbook/MODSERIAL)

GoalieMode enables the neato to block a soccer ball in a parallel alley

ReceiverModeRX is to be used with ReceiverModeTX to control neato using
the MRF24J40 wireless modules

StalkerMode is to track objects or person in an alley and basically run
into them one after the other.

The code requires communication with the internal serial port of the neato
which requires the user to chmod 777 the outside serial port
