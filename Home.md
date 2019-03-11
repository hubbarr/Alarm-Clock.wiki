# Creating an embedded system alarm clock

In this project we will create a minimalist alarm clock using embedded systems. I have chosen to use an Arduino board as the processor for this project. 

This project has been implemented using only the Arduino board but a suggestions for a real alarm clock are provided. 

In this project we will use the arduino time library <time.h> and an external library <timeAlarms.h>

Time Alarms will need to be downloaded and can be found here: 
https://www.pjrc.com/teensy/td_libs_TimeAlarms.html

Time Alarms allows to set Alarms that will go off Daily, Weekly or just once. Since we are going minimalist we will hard code in the alarm times and the set time. 

Since the Arduino is keeping track of the time any time the Arduino board loses power it will reset the program. 

## Ways to improve the project.
* Purchase a RTC chip to keep track of the time whether the arduino is powered or not. THis will allow us to save power by using a Watchdog timer to shut off the board for a period of time before waking and checking to see if the alarm time has arrived. 
* Use a piezo speaker to alarm a sound instead of printing to the serial monitor. 


