sprint 2 building phase-
1.	subsystem name
2.	fabrication plan
3.	interaction aspect details
4.	program
5.	built subsystem photo

•	Subsystem name:  picking of blocks (movement in one direction)

•	Fabrication plan:

* Two  stepper motors fixed at the two opposite ends and have pulleys attached to each of them for the movement of slider.
*  stepper motors are used to move the slider placed on the rods which is attached to the lifter which picks the blocks. 
* The sliders are made of acrylic sheets designed through CAD and held through support of aluminium rods.
* Timing belt is placed over the pulleys.

Interaction aspect details:

The sliders are placed on aluminium rods of subsystem 1. The two stepper motors used help to move the slider placed on the aluminium rods and hence assist in picking and placing of blocks.

|Sub sysytem 2| sub system 1| sub system 3|
|:----|:---------------|:---------------|
|energy interaction|No|no|
|data interaction|yes|yes|
|material interaction|yes|yes|

program:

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

  case '1':
  
    
    for(i=0;i<=500;i++)
  {

digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,HIGH);

delay(3);


digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,HIGH);

digitalWrite(5,LOW);

delay(3);




digitalWrite(2,LOW);

digitalWrite(3,HIGH);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(3);


digitalWrite(2,HIGH);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(3);

}

break;






case '2':


  for(j=0;j<=500;j++)
{
  digitalWrite(2,HIGH);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(3);


digitalWrite(2,LOW);

digitalWrite(3,HIGH);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(3);



digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,HIGH);

digitalWrite(5,LOW);

delay(3);



digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,HIGH);

delay(3);

}

break;
}

Build subsystem photo:

![Screenshot (67)](https://user-images.githubusercontent.com/47129857/57284903-ba70b300-70cf-11e9-919b-2147162c8471.png)
