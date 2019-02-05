![](https://pbs.twimg.com/media/CEvKZ8CUsAAj3Ll.jpg)
# Engineering Exploration Course Project
## Team number 15
### Team members:
  1. Bhavesh Parihar
  2. Tanay Navali
  3. Sonali Kabadi
  4. Komal Soni
### Need Statement:
 Every human being has a common problem of forgetting things. One of them is forgetting keys and passwords. When the locker is locked and people forget where the keys are kept or when people forget the passwords of the locker, they fall in terrible problem.So we are here to present a Gesture Controlled Lock where the device identifies the gesture made and it unlocks.
This technology even helps physically challenged people too.
# Gesture Controlled Lock
## Introduction to Gesture Controlled Lock
### Existing solution 
  1. Gesture Controlled Lock
  2. Fingerprint Door Lock based on FPM10A
  3. Smart BT Door Lock.

### Components Used
|sl.no|components used|Mechanical|
|---|---|---|
|1.|SparkFun APDS-9960|cardboard sheet/fiber sheet|
|2.|Arduino UNO & Genuino UNO|Nuts and Bolts|
|3.|RGB Diffused Common Cathode|Latch|
|4.|Adafruit Standard LCD - 16x2 White on Blue|
|5.|Resistor 4.75k ohm|
|6.|Jumper wires (generic)|
|7.|Resistor 1k ohm|
|8.|Battery|
#  Mechanism/working principle of the component
### 1. SparkFun APDS-9960

It is a device which detects the gesture made by the user. 

![](https://cdn.sparkfun.com//assets/parts/9/6/0/3/12787-01.jpg)

fig.1 SparkFun APDS-9960[1]


### 2. Arduino UNO & Genuino UNO

Arduino Uno/Genuino UNO:- is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a USB connection, a power jack, an ICSP header and a reset button.


![](https://hackster.imgix.net/uploads/image/file/160542/A000066_iso_both.jpg?auto=compress%2Cformat&w=400&h=300&fit=max)

fig.2 Arduino Uno Genuino Uno


### 3. RGB Diffused Common Cathode.


These 5mm units have four pins - Cathode is the longest pin. One for each color and a common cathode. Use this one LED for three status indicators or pulse width modulate all three and get mixed colors!


![](http://site.gravitech.us/Components/LEDs/LED-10MM-RGB-CC_2.jpg)
fig.3 RGB Diffused Common Cathode

### 4. Adafruit Standard LCD - 16x2 White on Blue.

It is the LCD display screen in which the text appears and it specifies the instruction which the user has to follow 

![](https://cdn.shopify.com/s/files/1/0176/3274/products/181-04_1024x1024.jpg?v=1542675277)
fig.4 Adatruit Standard LCD -16x2 


### 5.Resistors

It is a device used to restict the flow of current.

 ![](https://media.digikey.com/Renders/Yageo%20Renders/MFR-25FBF52-4K75.jpg)

fig.5 Resistor


### 6. Jumper wires (generic)

Jumper wires are used to connect various components in the product. 

![](https://www.kitronik.co.uk/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/c/4/c4110_large_jumper_wires_20cm_m-m_pack_10.jpg)

fig.6 Jumper wires


### 7.Battery

It provides the specific energy where all components are powered

### 8. cardboard sheet/fiber sheet

cardboard sheet/fiber sheet are used to create the body of the product so that we can get  proper frame  or dimension and to make the door of the locker.

### 9. Nuts and Bolts 

Nuts and Bolts are acts as LINKERS, hence we use them to join links of the system.

### 10. Latch

 This piece of metal extends from the door into the frame and holds it closed.

## References

fig.1 https://cdn.sparkfun.com//assets/parts/9/6/0/3/12787-01.jpg

fig.2 https://hackster.imgix.net/uploads/image/file/160542/A000066_iso_both.jpg?auto=compress%2Cformat&w=400&h=300&fit=max

fig.3 http://site.gravitech.us/Components/LEDs/LED-10MM-RGB-CC_2.jp

fig.4 https://cdn.shopify.com/s/files/1/0176/3274/products/181-04_1024x1024.jpg?v=1542675277

fig.5 https://media.digikey.com/Renders/Yageo%20Renders/MFR-25FBF52-4K75.jpg

fig.6 https://www.kitronik.co.uk/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/c/4/c4110_large_jumper_wires_20cm_m-m_pack_10.jpg
 # Problem Defination
|sl.no|Questions such as|This question helps to desing to|
|-----|------------|---------------------------------|
|1|What kind of display you need when the password is correct?|  The text which has to be displayed on the screen    |
|2|Do you need the door to be opened as soon it gets unlocked?|  Motorhinged door     |
|3|Do you need battery backup?|  client's objectives |  
|4|How much space is available for product installation?| Size of the product |
|5|Is this for commercial or domestic use ?| Durability  |
|6|what is the budget available?|Identification of constraints  |
|7|where you need the product to be installed?
 |  |(on the door,inside the door, within the door )| |
|8|Do you need sound indication for wrong password?| Need of speaker |
|9|  |Functions|
|10|what you want the product to do when the password is incorrect?| Action of the product |
|11|what indication you need when the password is correct or incorrect?| Display text, light indication |

### Client's objectives 
|sl.no|Objectives|
|-----|----|
|1|Display|
|2|Automatic opening of the door|
|3|Battery backup|
|4|Small size|

### Prioritizing of design objectives
|objectives|Display|Automatic opening of the door|Battery backup|Small size|Total|
|-------------|--------|------------|--------------|------------|--------------|
|Display|    **  |    1      |     1       |      1       |3|
|Automatic opening of the door|     0   | **  |  0  |  0 |0|
|Battery backup|    0  |    1      |     **      |     0           |1|
|Small size|     0   |     1   |       1         |    **     |2|

### Rank of objectives in order of decreasing value of importance 
     1. Display 
     2. The product should be as small as possible.
     3. The product with a battery backup.
     4. The door opens automatically when the password is correct.

## Based on the information gathered through interaction with client, initial survey and completing 1.1 the problem definition is formulated as follows
### Problem definition version 1.1
        The gesture controlled lock is the device with display screen and is small in size(less space consumption).
        It has battery backup and the door opens automatically when the password is correct.
## Identification of constraints
     1.The product is for commercial use.
     2.The product is build within 
     3.Installation of the device on the door.

### Problem definition version 1.2
       The gesture controlled lock is the device with display screen and is small in size(less space consumption).
        It has battery backup and the door opens automatically when the password is correct.It is for commercial use  build within. which is installed on the door.

### Problem definition version 1.3
         The gesture controlled lock is the device with display screen and is small in size(less space consumption).
        It has battery backup and the door opens automatically when the password is correct.It is for commercial use  biuld within        which is installed on the door.The device gives indication on the screen for correct anf incorrect passwords and sounds for incorrect password and door opens automatically for correct password.


