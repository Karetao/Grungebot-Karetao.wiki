Down below is an image that shows how to connect the ultrasonic sensor to your Arduino Nano.
Before you do this step, make sure you have motors working and are able to dive the robot (using turns and delays to control it).
 
After you have plugged this in and hot-glue it down on the front of the Grungbot, you will need to add the code for it. 
* Add sensor_functions.cpp and sensor_functions.h to your src folder.
* Add #include "sensor_functions.h"  to the top of your main.ccp file so that it knows were to find the code.
* Add #include "sensor_functions.h" to the top of your settings file along with the following lines which tell it which pins you are going to use:<br><br>
//Ultrasconic <br>
int triggerPin = 12;    //The arduino will SHOUT (go "ping") on pin 12 <br>
int echoPin = 13;       //The arduino will Listen to the echo on pin 13 <br>
long duration;          // create variable that will hold the time it takes between the ping and the echo being heard<br>
long cm = 3000;         // create a variable for the distance result in cm and set it to 3000cm<br>



To simplify the following diagram I have not include the power from the battery pack or the connects to the motors - I am just assuming you have that under control. 


![Copy of ZombitBot-Step7 1-UltraSonic (2)](https://github.com/Karetao/Grungebot-Karetao/assets/8771603/d12a7c1c-3fc6-4377-8bff-57082cab2567)


