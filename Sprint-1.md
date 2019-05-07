# Sprint 1 building phase:
1.subsystem name
2.fabrication plan
3.interaction aspect details
4.program
5.built subsystem photo

•	Subsystem name:  picking of blocks (movement in one direction)

•Fabrication plan:
* Two Nema-17 stepper motors fixed at the two ends and other ends have pulley attached to them
* Two Nema-17 stepper motors are used to move the sliders placed on the rods on two sides. 
* The sliders are made of acrylic sheets designed through CAD and held through support of aluminium rods.
*  Pulley is fixed on both the ends for easy movement of sliders.
* Timing belt is placed over the pulleys.

* interaction aspect details:

This subsystem is connected to the sliders placed on Y and Z axis movement.

|Sub sysytem 1| sub system2| sub system 3|
|:----|:---------------|:---------------|
|energy interaction|No|No|
|data interaction|yes|no|
|material interaction|yes|no|

* program:

const int stepPin = 6; 

const int dirPin = 7; 

#include <Servo.h>

Servo myservo1;
Servo myservo2;
Servo myservo;


int pos1; 

int pos2 ;

int pos;

void setup() {

pinMode(2,OUTPUT);

pinMode(3,OUTPUT);

pinMode(4,OUTPUT);

pinMode(5,OUTPUT);

 pinMode(stepPin,OUTPUT); 

  pinMode(dirPin,OUTPUT);

  myservo1.attach(8);

  myservo2.attach(9);

myservo.attach(10);

Serial.begin(9600);

}

void loop() {

  int i;

  int j;

  char data=Serial.read();
 switch (data)

{

case '3' :

digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction

  for(int x = 0; x < 400; x++) {
   
 digitalWrite(stepPin,HIGH);

    delayMicroseconds(500);

    digitalWrite(stepPin,LOW); 

    delayMicroseconds(500);

  }

  delay(1000); // One second delay

          break;



case '4':

digitalWrite(dirPin,LOW); //Changes the rotations direction

  // Makes 400 pulses for making two full cycle rotation

  for(int x = 0; x < 400; x++) {

    digitalWrite(stepPin,HIGH);

    delayMicroseconds(500);

    digitalWrite(stepPin,LOW);

    delayMicroseconds(500);

  }

  delay(1000);


          break;
}

built subsystem photo:
![Screenshot (67)](https://user-images.githubusercontent.com/47129857/57284903-ba70b300-70cf-11e9-919b-2147162c8471.png)




