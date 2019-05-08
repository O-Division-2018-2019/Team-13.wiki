# **BUILDING PHASE**


SUB SYSTEM:Notification System

**FABRICATION PLAN**

The app is connected to the notification system through Bluetooth module hc-05. When the user selects any song on the app, the mallet bangs the first key on the xylophone and indicates the start of the song.The Bluetooth module hc-05 along with the electrical components like arduino, breadboard are placed on a foam board of size 14cm x 13cm which is is covered by a case.The foam bored is covered with sticker sheets.

**PROGRAM**

**INTERACTION ASPECT DETAILS**

1) ENERGY TRANSFER:

Since current flows through all the sub systems, energy is transferred in the form of electricity.

2) DATA TRANSFER:

Between Notification and operation system:
When the application is operated in operation system signals are sent to notification system and the mallet bangs the first key .

Between Music and Notification system:
When the music begins , signals are sent to the notification system to indicate it.


3) SPACIAL INTERACTION:

All the subsystems are placed in contact with each other.

**Program**

#include<Servo.h>


int sa=180;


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


 //initial key//


 mov(sa,50);


 //basic//


 mov(re,50); mov(ga,50); mov(ma,50); mov(pa,50); 


 mov(a,50); mov(b,50); mov(c,50); mov(d,50); mov(f,50);

   
 }

} 

**BUILT SUBSYSTEM PHOTO**

![WhatsApp Image 2019-05-08 at 9 04 14 AM](https://user-images.githubusercontent.com/47130839/57347703-d8dabb00-7170-11e9-8ce3-74bf00e09f39.jpeg)

### FUNCTIONALITY TEST REPORT

Components:- application, Bluetooth module HC-05,arduino,5V adapter,toy servo,metal servo.
Input:-user interaction with application,arduino program to bang  key once before start of any song.
Output:-To bang key once before start of any song.



