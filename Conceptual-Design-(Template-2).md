# Problem Definition

Design a user friendly automatic Robot Musician which plays rhythmic and melodious music with Xylophone having 13 keys to entertain the people.It should be portable and cheaper than the existing solutions in the market.The dimensions of the Xylophone should be 15 x 6.8 x 2.1 to 17.32 x 9.65 x 1.38 inches and the budget should be around Rs.5000.The dimensions of the robot should be less than 3 ft in height, 1 ft wide, 1 ft in length and its weight should not exceed 3 Kg.It should have features like an LED indicating its active mode, volume adjustability and play more than one type of music with moderate tempo.It should also provide visual entertainment in the form of LED lighting.

# Black Box

|Sl. No.|INPUTS|OUTPUTS|
|---|---|---|
|1|Power Supply(Energy)|Mechanical energy,Sound energy,Light energy|
|2|Programs(Data)|Selection of particular music (Data)|
|3|Press the buttons (Mechanical work)|Movement of mallets to play music (Mechanical work)|

![black box mod](https://user-images.githubusercontent.com/47130928/53143946-3aeb4180-35c0-11e9-95a9-c1b212b76067.PNG)

FIG 1:Black Box Representation

# Functions
|Sl. No.|FUNCTIONS|
|---|--|
|1|It should be automatic|
|2|LED indicating activation of the robot|
|3|Play more than one type of music|
|4|Provide visual entertainment|

![flow chart mod](https://user-images.githubusercontent.com/47130928/53143993-6706c280-35c0-11e9-802b-87ece1467716.PNG)

FIG 2: 
# Glass Box

![glassbox nw](https://user-images.githubusercontent.com/47130994/52987377-d8a80a80-3420-11e9-907b-2a9a0dc19f80.PNG)

FIG 3:Glass Box Representation

# Morphological Chart
|Sl. No.|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---|---|---|---|---|---|
|1|Activation and deactivation of the robot|Buttons|Sensors|Keypad|Remote|
|2|Indication of activation and deactivation of the robot|LED|Buzzer|Play a tune|-|
|3|Selection of music|Buttons|Keypad|Voice command|-|
|4|Mechanism of mallets|Rack and pinion mechanism with stepper motor|Multiple stepper motor|3 Stepper motor mechanism|Sliding mechanism|
|5|Indicate the end of a song|LED|Beeping|Play a tune|Characteristic time gap|
|6|Blinking of lights on playing the music|Flash particular LED at corresponding beat|Light LEDs randomly without synchronizing with the beats|-|

# Conceptual Designs
1) Design 1
1. Activation and deactivation of the robot- Keypad
2. Indication of activation and deactivation of the robot- LED
3. Selection of music- Keypad
4. Mechanism of mallets- Rack and pinion mechanism
5. Indicate the end of a song- Play a tune
6. Blinking of lights on playing the music- Randomly


![exp rack and pinion 4](https://user-images.githubusercontent.com/47130798/52987400-fffed780-3420-11e9-80fc-ed92eb2459bd.jpg)

FIG 4:Conceptual Design 1


2) Design 2
1. Activation and deactivation of the robot- Keypad
2. Indication of activation and deactivation of the robot- LED
3. Selection of music- Keypad
4. Mechanism of mallets- Multiple stepper motor
5. Indicate the end of a song- Beep/Buzzer
6. Blinking of lights on playing the music- Synchronized with the beats

![exp multi motor 5](https://user-images.githubusercontent.com/47130798/52987585-b662bc80-3421-11e9-876a-32af07a51912.jpg)

FIG 5:Conceptual Design 2

3)Design 3
1. Activation and deactivation of the robot- Buttons
2. Indication of activation and deactivation of the robot- LED
3. Selection of music- Buttons
4. Mechanism of mallets- 3 Stepper motor mechanism
5. Indicate the end of a song- Characteristic time gap
6. Blinking of lights on playing the music- Randomly

![exp triple motor 1](https://user-images.githubusercontent.com/47130928/52987968-6dac0300-3423-11e9-977d-8b2dc42a1b24.jpg)

FIG 6:Conceptual Design 3

4) Design 4
1. Activation and deactivation of the robot- Keypad
2. Indication of activation and deactivation of the robot- Play a tune
3. Selection of music- Keypad
4. Mechanism of mallets- Pulley system
5. Indicate the end of a song- Characteristic time gap
6. Blinking of lights on playing the music- Randomly


![exp sliding 2](https://user-images.githubusercontent.com/47130928/52988040-c4b1d800-3423-11e9-8e72-ce848dfe7ab1.jpg)

FIG 7:Conceptual Design 4


