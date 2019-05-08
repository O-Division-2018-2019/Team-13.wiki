# Sprint 3

## Building Phase

### Sub system name
Music System

### Fabrication Plan
In this system the Xylophone and the pulley setup are placed on a 30cm x 35cm foam board which is supported by 4 L-clamps.
The pulley setup consists of 2 frames and 2 pulleys connected with nuts and bolts and an elastic belt over which there is a support that carries a toy servo motor connected to a mallet.The electrical components like arduino, breadboard and bluetooth are placed on a foam board of size 14cm x 13cm which is is covered by a case.The foam bored is covered with sticker sheets.

### Interaction aspect details

1) ENERGY TRANSFER:

Since current flows through all the sub systems, energy is transferred in the form of electricity.

2) DATA TRANSFER:

Between Music and Notification system:
When the music begins, signals are sent to the notification system to indicate it.

3) SPACIAL INTERACTION:

All the subsystems are placed in contact with each other.

### Program

#include<Servo.h>


int sa=180;


int re=100;


int ga=65;


int ma=30;


int pa=0;


int a=0;


int b=50;


int c=90;


int d=120;


int f=180;


Servo toy,metal;


int pos;


void setup() {


metal.attach(9);


toy.attach(8);


metal.write(0);


toy.write(70);


 delay(2000);


 Serial.begin(9600);


}


void bang(int del)


{


  toy.write(0);


  delay(del);


  toy.write(70);


  delay(150);


  }


  void mov(int i,int del)


  {


  metal.write(i);


  bang(del);


  delay(1000);  


  }
  

void loop() {


  char data;


  data=Serial.read();


    if(data=='6'){


 //basic//


 mov(sa,50); mov(re,50); mov(ga,50); mov(ma,50); mov(pa,50); 


 mov(a,50); mov(b,50); mov(c,50); mov(d,50); mov(f,50);


    }


    else if(data=='3'){


//happy bday//


 mov(sa,50); mov(sa,50); mov(re,50); mov(f,50); mov(ga,50); mov(d,50);


 mov(sa,50);mov(sa,50); mov(re,50); mov(f,50); mov(ma,50); mov(c,50);


 mov(sa,50);mov(sa,50); mov(pa,50); mov(b,50); mov(c,50); mov(d,50);


 mov(pa,50); mov(pa,50); mov(b,50); mov(c,50); mov(ma,50); mov(c,50);mov(c,50);


    }


    else if(data=='4'){


 //twinkle//


 mov(sa,50); mov(sa,50); mov(ma,50); mov(ma,50); mov(pa,50); mov(pa,50); mov(b,50);


 mov(ma,50); mov(ma,50); mov(c,50); mov(c,50); mov(d,50); mov(d,50); mov(f,50);


 mov(pa,50); mov(pa,50); mov(b,50); mov(b,50); mov(c,50); mov(c,50); mov(d,50);


 mov(ma,50); mov(ma,50); mov(c,50); mov(c,50); mov(d,50); mov(d,50); mov(f,50);


    }


    else if(data=='5'){


//mary had a lil lamb//


 mov(ga,50); mov(d,50); mov(f,50); mov(re,50); mov(ga,50);


 mov(ga,50); mov(ga,50); mov(d,50); mov(d,50); mov(d,50);


 mov(ga,50); mov(ma,50); mov(ma,50); mov(ga,50); mov(d,50);


 mov(f,50); mov(re,50); mov(ga,50); mov(ga,50); mov(ga,50);


 mov(d,50); mov(d,50); mov(ga,50); mov(d,50); mov(sa,50);


  }


} 

### Built sub system photo

![WhatsApp Image 2019-05-08 at 9 04 47 AM](https://user-images.githubusercontent.com/47130839/57347734-f6a82000-7170-11e9-828f-70a9beb8ea4f.jpeg)

**FUNCTIONALITY TEST REPORT**

Components:- application, Bluetooth module HC-05,arduino,5V adapter,toy servo,metal servo,breadboard.
 Input:-user interaction with application,arduino program to play particular song. 
Output:-Android application connects to the bluetooth module, the robot plays required song.
