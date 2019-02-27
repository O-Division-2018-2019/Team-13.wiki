## Below are the identified prioritized objectives


1. User friendly
1. Entertainment purpose
1. Play xylophone
1. Play melodious music
1. Portable
1. Cost

## Weights assigned to prioritized objectives

|Objectives|Weights|
|----------|-------|
|User friendly|09|
|Entertainment purpose|08|
|Play xylophone|07|
|Play melodious music|06|
|Portable|04|
|Cost|03|

## PUGH Chart

|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|User friendly|09|+|+|Datum|+|
|Entertainment|08|0|+|Datum|+|
|Play xylophone|07|0|0|Datum|0|
|Melodious music|06|0|0|Datum|0|
|Portable|04|0|-|Datum|+|
|Cost|03|-|--|Datum|+|
|+Score||+9|17|-|17|
|-score||-3|-10|-|0|
|Total||06|07|-|17|


**Justification**

|Design Idea No.|Objectives|Score Given|Justification|
|---------------|----------|-----------|-------------|
|01|User friendly|+|The activation and deactivation of robot is done by using keypad|
|  |Entertainment purpose|0||
|  |Play xylophone|0||
|  |Play melodious music|0||
|  |Portable|0||
|  |Cost|-|This uses more stepper motor  which is a constrain|


|Design Idea No.|Objectives|Score Given|Justification|
|---------------|----------|-----------|-------------|
|02|User friendly|+|The activation and deactivation of robot is done by using keypad|
|  |Entertainment purpose|+|There is no sound disturbance due to the use of electromangnets. Hence its is better one|
|  |Play xylophone|0||
|  |Play melodious music|0||
|  |Portable|-|The set up is not compact due to the use of 13 mallets. Hence it is not easily transportable|
|  |Cost|--|This robot uses 13 electromagnets which is much expensive|


|Design Idea No.|Objectives|Score Given|Justification|
|---------------|----------|-----------|-------------|
|04|User friendly|+|The activation and deactivation of robot is done by using keypad|
|  |Entertainment purpose|+|The use of pulleys leads to less sound disturbance|
|  |Play xylophone|0|
|  |Play melodious music|0|
|  |Portable|+|As the set up is compact it is easily transportable|
|  |Cost|+|This design uses a single motor that is easily available and affordable|


The Best Concept Selected Is **Design Idea 04**



## Clustering of functions and sub-functions into subsystems in function tree

![sub function tree](https://user-images.githubusercontent.com/47130994/53516605-b2eec580-3af2-11e9-93ca-8ea76fa1c472.PNG)



## Identified list of sub systems

|Sl.No|SUB SYSTEM NAME|
|---|---|
|01|Operation system|
|02|Notification system|
|03|Music system|
|04|Entertainment system|


## System interaction

### Interaction details
* **MATERIAL INTERACTION:** Solids,liquids and gases that flow from one sub system to next.
* **ENERGY INTERACTION:** Energies that must be transmitted or shielded between sub systems.
* **DATA INTERACTION:** Signals(tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to the next.
* **SPATIAL INTERACTION:** Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the sub systems.



### 1. OPERATION SYSTEM
||NOTIFICATION SYSTEM|MUSIC SYSTEM|ENTERTAINMENT SYSTEM|
|---|----|---|--|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|Yes|No|No|
|Material interaction|No|No|No|
|Spacial interaction|Yes|Yes|Yes|

**EXPLANATION:**
1) ENERGY TRANSFER:

Since current flows through all the sub systems, energy is transferred in the for of electricity.

2) DATA TRANSFER:

Between Notification and operation system:
When the robot is operated, the data is transferred in the form of signals to glow the LED.

3) SPACIAL INTERACTION:

All the subsystems are placed in contact with each other.  



### 2. NOTIFICATION SYSTEM
||OPERATION SYSTEM|MUSIC SYSTEM|ENTERTAINMENT SYSTEM|
|---|----|---|--|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|Yes|Yes|No|
|Material interaction|No|No|No|
|Spacial interaction|Yes|Yes|Yes|

**EXPLANATION:**
1) ENERGY TRANSFER:

Since current flows through all the sub systems, energy is transferred in the for of electricity.

2) DATA TRANSFER:

Between Notification and operation system:
When the robot is operated, the data is transferred in the form of signals to glow the LED.

Between Music and Notification system:
When the music ends, signals are sent to the notification system to indicate it.


3) SPACIAL INTERACTION:

All the subsystems are placed in contact with each other.



### 3.MUSIC SYSTEM
||OPERATION SYSTEM|NOTIFICATION SYSTEM|ENTERTAINMENT SYSTEM|
|---|----|---|--|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|No|Yes|Yes|
|Material interaction|No|No|No|
|Spacial interaction|Yes|Yes|Yes|

**EXPLANATION:**
1) ENERGY TRANSFER:

Since current flows through all the sub systems, energy is transferred in the for of electricity.

2) DATA TRANSFER:

Between Music and entertainment system:
When the music begins, signals are sent to the entertainment system to glow the LEDs.

Between Music and Notification system:
When the music ends, signals are sent to the notification system to indicate it.

3) SPACIAL INTERACTION:

All the subsystems are placed in contact with each other.



### 4. ENTERTAINMENT SYSTEM
||OPERATION SYSTEM|NOTIFICATION SYSTEM|MUSIC SYSTEM|
|---|----|---|--|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|No|No|Yes|
|Material interaction|No|No|No|
|Spacial interaction|Yes|Yes|Yes|

**EXPLANATION:**
1) ENERGY TRANSFER:

Since current flows through all the sub systems, energy is transferred in the for of electricity.

2) DATA TRANSFER:

Between Music and entertainment system:
When the music begins, signals are sent to the entertainment system to glow the LEDs.

3) SPACIAL INTERACTION:

All the subsystems are placed in contact with each other.


## Component Hierarchy

![component hierarchy](https://user-images.githubusercontent.com/47130994/53521532-6315fb80-3afe-11e9-959f-9bf45f7b8315.PNG)