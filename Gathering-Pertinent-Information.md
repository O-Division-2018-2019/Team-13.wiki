# **NEED STATEMENT**

 For an upcoming event in KLE TECH there is a need for robot which can play musical instruments to entertain the audience.

# **PERTINENT INFORMATION**


## **INTRODUCTION**

Recognizing the music is not just about note production, but also about communicating with the band members and the audiences. These robot musicians need to be made using a combination of techniques from animation, architecture, motion design and mechanical engineering. Instead of lifelong training, these robots rely on complex algorithms to identify tempo, beats, chord progressions and melodic dissonance and consonance. This project, therefore, aims to combine human creativity, emotion and aesthetic judgment with an algorithmic computational capability of computer, allowing human and artificial players to cooperate and build off each other’s ideas.

## **SOURCES OF INFORMATION** 

⦁	Robot musician

https://youtu.be/oMFUqMApfnY

The Toyota's Robot in Nagoya. Robot's mouth makes a blow, also, the creators needed to synchronize the movements of the fingers with the blow in order to achieve the tune. It is a real trumpet not a sound recorded.


⦁	Midi Xylophone built from scrap

https://www.youtube.com/watch?v=ComzJ87qTps

The tubes are all scrap, bits of bicycle, handrails, aluminum tube etc. Each tube had to be tuned individually. It's controlled by 3 PIC micro controllers programmed in assembly. That's an astute observation about the timing, it's a little tricky. The playing of each note here was delayed by 1/2 second in order to give it time to 'look ahead' and position the sticks, it receives standard MIDI data not modified in any way to help it play. Still they don’t always work, and any other instrument controlled by the same MIDI controller has to also have the same delay.﻿

•	Arduino Powered Cool Xylo 

https://www.hackster.io/Netcamprojects/arduino-powered-player-pianos-and-player-xylophones-d4e36d

The 'Cool Xylo' uses a Mega 2560 port to strike the bells (the metal bars) of the Xylophone.The software uses the very basic Arduino sketch “Blink” to drive the solenoids. Budgeting $70 for a 30 key xylophone, the total cost of the “Cool Xylo” project is just over $200 while the “Baby Xylo” project with a $25 xylophone costs a little over $100.

⦁	MUSIC MACHIN3 – A LEGO jukebox

https://www.lego.com/en-us/mindstorms/videos/machin3-b99753b03d614e75951558a15a6becf8

 The music box has 1 P-Brick, 1 large motor and 4 color sensors. To get the machine going, you need to choose an object and place it in the mount on the motor. When it’s in place, you rotate the object and keep going and release, for it to automatically begin to unwind. While it unwinds, a music clip plays! To play a different clip, choose another object! 


## **EXISTING SOLUTIONS TO THE PROBLEM**


**1.**	**Compressor head:**
Compressor head is a project of Berline- based artist Frank Barnes and collaborators Markus Kolb and Stock Plum consisting of a musician band that plays on real electric and acoustic instruments. The robots are made from recycled parts and are controlled via a MIDI sequencer. The instrument played by them is Guitar.

![](http://media2.s-nbcnews.com/i/MSNBC/Components/Video/__NEW/x_lon_compressor_151113.jpg)
**FIG 1: COMPRESSOR HEAD**

**2.**	**Don Cuco El Guapo:**
Don Cuco El Guapo is a pianist robot designed and built at the department of microelectronics of the University Autonoma de Puebla(UAP), Mexico in 1992. The exterior of the robot was designed by sculptor Gloria Erika Weimer and is made of a crystal clear plastic, its body is 1.97 m tall (6'5") and weighs 130 kg (290 lb).  Don Cuco is capable of reading musical scores and play the music on a piano.

![](http://static.betazeta.com/www.fayerwayer.com/up/2010/09/cucoguapo.jpg)

**FIG 2: DON CUCO EL GUAPO**
 
**3.**	**Haile:**
Haile is a robot percussionist developed by the Georgia Institute of Technology that listens to the music in real time and creates an accompanying beat. The robot was designed in 2006 by Georgia Tech’s professor of musical technology, Gill Weinberg. Haile "listens" through a microphone mounted on the drum and analyzes the sound, separating it into beats, rhythms, pitches and several other qualities. Haile was also the first robot to create an acoustic percussion experience rather than play music through speakers.

![](https://i0.wp.com/makezine.com/wp-content/uploads/2008/11/moe_drumbot.jpg?resize=1200%2C670&strip=all&ssl=1)
**FIG 3: HAILE**
   
**4.**	**Toyota Partner Robots:**
The Toyota Partner Robots are a series of humanoid robots developed by Toyota. They debuted playing music on drums and trumpets at the 2005 World EXPO in Aichi, Japan. There are 5 robots in all, most of which have different movement systems. In July 2009, Toyota released a video of the running and standing skills of their partner robot. The robot reaches 7 km/hour, however walking and running can only be achieved on flat surfaces. In 2017, Toyota released its third-generation of humanoid robots, T-HR3, which will be used in space travel.
 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/Toyota_Robot_at_Toyota_Kaikan.jpg/640px-Toyota_Robot_at_Toyota_Kaikan.jpg)

**FIG 4: TOYOTA PARTNER ROBOTS**


**5.**	**The Trons:**
The Trons are a New Zealand self-playing robot band created by the musician Greg Locke. The band consists of four robots, created from scratch using a variety of spare parts and electronic equipments, and is based in Hamilton. The robots are made from a combination of scrap parts and more complex equipment and are controlled via a computer using a "top-secret" software package. The use of "flimsy material" makes the robots' actions similar to that of a human to create human-like music.

![](https://i.ytimg.com/vi/c2JChnwv2Ws/hqdefault.jpg)

**FIG 5: THE TRONS**

## **DIY PROJECTS**

•	Xylophone Robot

https://www.instructables.com/id/Xylophone-Robot/

•	Copper Pipe Glockenspiel

https://www.instructables.com/id/Copper-pipe-glockenspiel/

•	The Palm Piano

https://www.instructables.com/id/The-Palm-Piano/

•	Single octave Xylophone

https://www.instructables.com/id/How-to-Make-a-Single-Octave-Xylophone/ 

 ## **COMPONENTS USED**

|SL.NO.|COMPONENTS USED|MECHANISM/WORKING PRINCIPLE|
|-------|-------------------------|----------------------------------------|
|1|Arduino (Electronic)|ATmega328 IC|
|2|Servo Motor (Electrical)|Pulse with Signals|
|3|Battery (Electrical)|Electro chemical Phenomenon|
|4|Infrared Sensor (Electrical)|Infrared Radiation|
|5|DC Motor (Electrical)|Electromagnetic Induction|
|6|Robot Arm (Mechanical)|Structural Support|
|7|Resistor (Electrical)|-  |

## **WORKING PRINCIPLE**

**DC Motor:** Working Principle of a DC Motor.A motor is an electrical machine which converts electrical energy into mechanical energy.The principle of working of a DC motor is that “Whenever a current carrying conductor placed in a magnetic field,it experiences a mechanical force”.

**Arduino:** The Arduino is a board is a micro controller based on the ATmega328. It has 14 digit input/output pins in which 6 can be used as PWM outputs,a 16 MHz ceramic resonator,an ICSP header,a USB connection,6 analog inputs,a power jack and a reset button.This contains all the required support needed for micro controller.

**Servo Motor:** A servo motor is an electrical device which can push or rotate an object with high precision.If you want to rotate an object at some specific angles or distance,then you use a servo motor.It is just made up of the simple motor which runs through servo mechanism.If the motor is used is DC powered then it is called DC Servo Motor and if it is AC powered then it is called AC Servo Motor.We can get a very high torque servo motor in small and lightweight packages.Due to these features,they are being used in many applications like a toy car.

**Battery:** A  battery is a device which consists of a various voltaic cells.Each voltaic cell consists of two half cells connected in series by a conductive electrolyte holding anions and cations.One half-cell includes electrolyte and the electrode to which anions move, i.e.the anode or negative electrode;the other half-cell includes electrolyte and the electrode to which cations move,i.e.the cathode or positive electrode.  

## **DIRECT SOLUTIONS AVAILABLE FOR THE NEED STATEMENT**

**1. SHIMON AND FRIENDS**

Shimon, the robotic marimba player, can listen to, understand, collaborate with, and surprise his human counterparts. Shimon uses artificial intelligence and creativity algorithms to push musical experiences and outcomes to uncharted domains. Once it had been fed the data it was able to use deep learning techniques to create two 30 second pieces of original music.

![](https://i.ytimg.com/vi/0dOn-EvSPUs/maxresdefault.jpg)

**2. MECHANICAL XYLOPHONE**

The keys of this mechanical xylophone are made up of metal rather than wood.The rock parts of this instrument are the small pebbles that are launched at the keys. The aluminium keys were fabricated using a water jet cutter. The xylophone will be controlled by MIDI so it is possible to control it to using most common music composition software,e.g.Logic, Cubase or Ableton. This instrument was a part of The Rock Band, composed of instruments that make music with rocks by throwing them through the air, slapping them and making them vibrate. 

![](https://cdn.instructables.com/F2D/PNI2/J08EB1C0/F2DPNI2J08EB1C0.LARGE.jpg?auto=webp&crop=3:2)

**3. XYLOPHONE PLAYING ROBOT**

The robot can be programmed using IOS device. The app asks you to play certain notes on the xylophone using Bo’s robotic arm – say five blue notes and five pink ones. To do this you must program the robot to hammer down five times, move over a few spaces, and hammer down five more times.

![](https://i.ytimg.com/vi/WrrMneHsc6Y/maxresdefault.jpg)

## **ESTIMATION OF THE APPROXIMATE COST OF THE CURRENT SOLUTION**

Here is the approximate calculation of amount required for our project

|     **COMPONENTS**    |**QUANTITY**   | **AMOUNT** |
|---------------------|--------------|--------|
|Arduino              |   1          |  900   |
|Servo motors         |   5          |    2500|
|IR sensor            | 1            | 100    |
|Resistors            | 1            |  50    | 
|Other small components | --         |  1000  |
|Amount                |              |   Rs.4550|