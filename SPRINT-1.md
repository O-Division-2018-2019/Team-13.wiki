**BUILDING PHASE**

**SPRINT 1: OPERATION SYSTEM**

**FABRICATION PLAN**

The app is created in MIT-App inventor and connected to the system through Bluetooth hc-05 module. The app consists of 4 buttons used to select  4 different songs. When the 5V adapter and the app are connected to the system, the mallet returns to its initial position and one selecting the song in the app the mallet notifies the start of the song.

**Interaction aspect details**

ENERGY TRANSFER:
Since current flows through all the sub systems, energy is transferred in the form of electricity.

DATA TRANSFER:
Between Notification and operation system: When the application is operated in operation system signals are sent to notification system and the mallet bangs the first key .

SPACIAL INTERACTION:
All the subsystems are placed in contact with each other.

**Program**


void setup() {


 Serial.begin(9600);


}

  
void loop() {


  char data;


  data=Serial.read();


    if(data=='6'){


 //basic//


    }


    else if(data=='3'){


//happy bday//


    }


    else if(data=='4'){


 //twinkle//


    }


    else if(data=='5'){


//mary had a lil lamb//


  }


} 

**BUILT SUBSYSTEM PHOTO**


![WhatsApp Image 2019-05-08 at 9 03 33 AM](https://user-images.githubusercontent.com/47130839/57347629-8ef1d500-7170-11e9-8873-bfd1250ee540.jpeg)

### FUNCTIONALITY TEST REPORT

Components:- application, Bluetooth module HC-05,arduino,5V adapter
Input:-user interaction with application,connection to arduino to laptop through USB cable.
Output:-Application is connected to HC-05 module. 
