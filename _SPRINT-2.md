# FABRICATION PLAN


# INTERACTION ASPECTS DETAILS 
There is data, energy and spatial interaction.It checks the input gesture with the standard gesture and the  command is further sent to the servo motor which further opens the door, if the gesture is correct. If the gesture is wrong ,it displays "wrong password" and ask user to input the correct gesture.

# PROGRAM
 #include <Wire.h>
#include <SparkFun_APDS9960.h>

// Pins
#define APDS9960_INT    
2 // Needs to be an interrupt pin

// Constants

// Global Variables
SparkFun_APDS9960 apds = SparkFun_APDS9960();
int isr_flag = 0;

void setup() 
{

  // Set interrupt pin as input
  // Robojax Video Tutorial
  pinMode(APDS9960_INT, INPUT);

  // Initialize Serial port

  Serial.begin(9600);

  Serial.println();

  Serial.println(F("--------------------------------"));

  Serial.println(F("SparkFun APDS-9960 - GestureTest"));

  Serial.println(F("--------------------------------"));


void loop() 

{
 
 if( isr_flag == 1 ) 
{
    detachInterrupt(0);

    handleGesture();

    isr_flag = 0;

    attachInterrupt(0, interruptRoutine, FALLING);

    // Robojax Video Tutorial

  }

}

void interruptRoutine() 
{
  isr_flag = 1;
}

void handleGesture() 
{
    if ( apds.isGestureAvailable() )
 
{
      // Robojax Video Tutorial

    switch ( apds.readGesture() ) 
{
      case DIR_UP:
     Serial.println("UP");

        break;

      case DIR_DOWN:

        Serial.println("DOWN");
        
         break;
      case DIR_LEFT:
        Serial.println("LEFT");
        // Robojax Video Tutorial
        break;
      case DIR_RIGHT:
        Serial.println("RIGHT");
        break;
      case DIR_NEAR:
        Serial.println("NEAR");
        break;
      case DIR_FAR:
        Serial.println("FAR");
        break;
      default:
        Serial.println("NONE");
        // Robojax Video Tutorial
    }
  }
}

# BUILT SUB-SYSTEM PHOTO
VIRTUAL
PHYSICAL

# FUNCTIONALITY REPORT
The gesture recieved is compared with the standard gesture. If the input gesture is correct then a message is displayed on the LCD srceen i.e, "correct password" and sends the data to the servo motor fot futher actions and if the gesture is wrong then the message is displayed on the LCD screen " wrong password".
Now the user is allowed to input the gesture.
