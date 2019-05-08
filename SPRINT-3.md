# Sub-System Name-Mechanical
## Fabrication Plan
 laser cutting of acrylic sheet was done to build the lock head and supporter . Which is connected to the servo motor,and are fixed to a wooden plank(which in our case is a wooden door) and controlled via arudino.

## Interaction Aspects Details
There is data interaction between controlling and Mechanical subsystems.

## Program


 #include <Servo.h>


#define SERVOPIN 9

Servo servo;


void setup() {

servo.attach(SERVOPIN);

servo.write(0);

servo.detach();

}

void loop() {

LCDClear();

  lcd.print("Enter now.");

  pageNum = 0;

  servo.attach(SERVOPIN);

  servo.write(45);

  enter();

  delay(1000);

  servo.write(0

}

## Built Sub System Photo

VIRTUAL
![](https://github.com/m-division-2018-2019/Team-15/blob/master/Screenshot%20(23).png)

PHYSICAL

![](https://github.com/m-division-2018-2019/Team-15/blob/master/IMG-20190508-WA0002.jpg)
## Functionality Test Report
If the receive gesture is correct the servo is rotated 45 degree and the lock mechanism is open and the door is free to open .