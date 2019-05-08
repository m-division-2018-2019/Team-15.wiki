# Sub-System Name-Input
##  FABRICATION PLAN
Sparkfun APDS 9560 is connected with arduino using jumper wires and is mounted on the side of the cover which is made of foamboard.
## INTERACTION ASPECTS DETAILS 
This sprint has data interaction and spatial interaction.The gesture controlled lock receives the data from the user through the gesture and transmit it to arduino UNO and after transmitting the command

##  PROGRAM
 #include <Wire.h>
#include <SparkFun_APDS9960.h>

// Pins
#define APDS9960_INT   
 2 // Needs to be an interrupt pin

// Constants

// Global Variables
SparkFun_APDS9960 apds = SparkFun_APDS9960();
int isr_flag = 0;

void setup() {

  // Set interrupt pin as input
  // Robojax Video Tutorial
  pinMode(APDS9960_INT, INPUT);

  // Initialize Serial port
  Serial.begin(9600);

  Serial.println();

  Serial.println(F("--------------------------------"));

  Serial.println(F("SparkFun APDS-9960 - GestureTest"));

  Serial.println(F("--------------------------------"));
  
  // Initialize interrupt service routine
  attachInterrupt(0, interruptRoutine, FALLING);

  // Initialize APDS-9960 (configure I2C and initial values)

  if ( apds.init() )

 {

    Serial.println(F("APDS-9960 initialization complete"));

  }
 
else

 {

    Serial.println(F("Something went wrong during APDS-9960 init!"));

  }

  // Robojax Video Tutorial

  // Start running the APDS-9960 gesture sensor engine

  if ( apds.enableGestureSensor(true) ) 

{

    Serial.println(F("Gesture sensor is now running"));

  }
 
else

 {
    Serial.println(F("Something went wrong during gesture sensor init!"));

  }

}

##  BUILT SUB SYSTEM PHOTO
VIRTUAL

![](https://github.com/m-division-2018-2019/Team-15/blob/master/Screenshot%20(25).png)

PHYSICAL

![](https://github.com/m-division-2018-2019/Team-15/blob/master/IMG-20190508-WA0001.jpg)

##  Functionality Test Report
The gesture made by the user is recived by the sparkfun APDS 9560.When the gesture is made from too far or too near to the sensor ,the sensor wont recieve the gesture and it asks user to regesture again.The gesture has to be made from 3 to 8 inches from the sparkfun APDS 9560.
