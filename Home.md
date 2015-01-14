***
# About
NeatoDash is a project that hacks the Neato XV-11 to form an Autonomous Lidar Robotic Security System. Although its original function was to be a goalie in a robot soccer tournament, we learned that the serial communication of the Neato is far too slow to process the commands. In a controlled environment it can locate targets and intimidate them with a shiny rubber band gun. If that fails, then it will take them down. This was the final project for ESE350 - Embedded Systems - taught by Professor Rahul Mangharam. The assignment was to hack something and this is what we came up with.

### Team Members
* [Alfredo Muniz](http://muniza.github.io)
* Vijay Govindarajan

***
# Gallery

Video Demonstration (Click Image) 

<a href="http://www.youtube.com/watch?feature=player_embedded&v=j2Ao39SXSI4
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

The code requires communication with the internal serial port of the neato which requires the user to chmod 777 the outside serial port using a laptop

### Programming the Microcontrollers

The [MBED NXP LPC1768](http://developer.mbed.org/platforms/mbed-LPC1768/) has a built in usb drag and drop programmer that runs binary files compiled using the [MBED online compiler](https://developer.mbed.org/compiler/). To program first upload the code to the online IDE and import the [MRF24J40 library](http://mbed.org/users/mlab4/code/ESE350-Whack-a-Mole/) and the [MODSERIAL library](http://mbed.org/cookbook/MODSERIAL) then compile and drag the produced binary into the microcontrollers root folder. 