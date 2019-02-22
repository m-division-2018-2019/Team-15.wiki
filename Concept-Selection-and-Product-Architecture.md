## Assign weightage for the stated Objectives 

|Objectives|weightage|
|----|----|
|App operated| 10|
|Automatic opening and closing| 9 |
|Power backup| 8|
|Safety| 9|
|portability|7|
|Compact Model|8 | 
|Cost| 8|


# PUGH Chart
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|-----|---|-----|---|-----|---|
|App operated| 10|++ |0|0|Datum |
|Automatic opening and closing|9 |++ |+ | +|Datum |
|Power backup| 8| 0| 0| 0|Datum |
|Safety| 9| ++| +|+ |Datum |
|Portability|7 |+ |-| +|Datum |
|Compact Model|8 |+|- |+ |Datum |
|Cost| 8| +|0|-|Datum |
|+ Score| |79| 18|33 |0 | 
|- Score| |0|-22|-8 |0 | 
|Total| | 79|-4|25 |0 |0 |

### The best concept selected is **Design Idea 1**

# Justification
## Design Idea 1
|Objective|Score Given |Justification|
|----|-----|----|
|App operated| ++|The design 1 has App operation compared to datum . |
|Automatic opening and closing|++ |As the mechanism of the deign 1 is very elegant & trust worthy when compared to datum  |
|Power backup|0 |All the model have the same power backup |
|Safety| ++|As this is a liner modal design it is safer when compared to  datum  |
|Portability| +|The installation and carrying of the setup is easier than compared to datum |
|Compact Model| + |The model is compact when compared to datum  |
|Cost| + |The model is cheaper when compared to datum |
## Design Idea 2
|Objective|Score Given |Justification|
|----|-----|----|
|App operated|0 |The design 2 do not have  App operation as datum   |
|Automatic opening and closing|+ |As the mechanism of the deign 2 is much easier when compared to datum  |
|Power backup| 0|All the model have the same power backup |
|Safety| +|As this is a horizontal  design it is safer when compared to  datum |
|Portability|- |The installation and carrying of the setup is difficult than compared to datum |
|Compact Model| -| The model is not compact when compared to datum|
|Cost| 0|The cost of the model is approximately same when compared to datum  |
## Design Idea 3
|Objective|Score Given |Justification|
|----|-----|----|
|App operated| 0|The design 3 do not have  App operation as datum |
|Automatic opening and closing| +|As the mechanism of the deign 3 is much easier when compared to datum  |
|Power backup| 0|All the model have the same power backup |
|Safety| +|As this worm linear lock it is safer when compared to  datum  |
|Portability|+ |The installation and carrying of the setup is easier than compared to datum |
|Compact Model|+|The model is compact when compared to datum |
|Cost| -|The model is expensive when compared to datum as  |
## Design Idea 4
|Justification|
|----|
|We have consider the design 4 as the datum because the properties of this design lies between all other designs|

##  Clustering of sub-function and functions in to sub system in glass box

![](https://github.com/m-division-2018-2019/Team-15/blob/master/Screenshot%20(15).png)

## list of sub system

### Receiving the gesture 
1.Accepting the gesture using **SparkFun APDS-9960**

### Processing
1.It compares the received gesture with the standard gesture
using **arduino** board

2.If the gesture is correct it sends the information to **stepper motor** to open the door

### Movement of the door
1.It receives the information from the **arduino** 

2.Opens the door using the **stepper motor**
### Component Hierarchy
![](https://github.com/m-division-2018-2019/Team-15/blob/master/Components%20hierarchy.jpeg)

### Interaction details:
**Material Interactions**: Solids, Liquids and Gases that flow from one sub system to next.

**Energy Interactions**: Energies that must be transmitted or shielded between sub systems.

**Data Interactions**: Signals(tactile,acoustic,electrical,visual,etc) that must be processed from one sub system to the next.

**Spatial Interactions**: Geometrical dimensions, degree of freedom, tolerances and constraints that must be maintained between the sub systems.

### Sub System 1: Receiving the gesture
| | Sub system 2|Sub system 3|
|----|----|---|
|Energy Interaction|0 | 0|
|Data Interaction| 1| 1|
|Material Interaction|0 |0 |
|Spatial Interaction| 1| 0| 

**Explanation:** The gesture controlled lock receives the data from the user through gesture and transmit it to Arduino mega 2650 and after transmitting the command
### Sub System 2: Processing
| | Sub system 1|Sub system 3|
|----|----|---|
|Energy Interaction| 0| 1|
|Data Interaction| 1| 1|
|Material Interaction|0 |0 |
|Spatial Interaction| 1| 1|

**Explanation:** It checks the input gesture with the standard gesture and the command is further send to the stepper motor for the unlocking of door. 
### Sub System 3: Movement of the door
| | Sub system 1|Sub system 2|
|----|----|---|
|Energy Interaction|0 | 1|
|Data Interaction| 1| 1|
|Material Interaction|0 |0 |
|Spatial Interaction| 0| 1| 

**Explanation**:The movement of door is performed by receives signals from the processing unit in the form of data and then works accordingly. The main component of the movement of door is attached to the end of the processing unit. There is production of mechanical energy in the interaction between opening and closing of door and processing unit. The movement of the door sends data in the form of notification to the owner's mobile.




  

