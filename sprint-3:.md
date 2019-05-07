1.	subsystem name
2.	fabrication plan
3.	interaction aspect details
4.	program
5.	built subsystem photo

•	Subsystem name:  picking of blocks (movement in one direction)

•	Fabrication plan:

* One slider is placed on the aluminium rod.
* It has two servo motors which help in the movement of lifter that picks and places the blocks.
* This lifter has a claw attached to it which grips the blocks. It works with the help of servo motor attached at bottom of claw.
* Hence the lifter can place blocks anywhere in the plane with help of subsystem 1 and subsystem 2.

Interaction aspect details:

The movement in two directions is achieved by subsystem 1 and subsystem 2 due to which the lifter can place objects anywhere in the given plane.

|Sub system 3| sub system 1| sub system 2|
|:----|:---------------|:---------------|
|energy interaction|No|No|
|data interaction|no|yes|
|material interaction|no|yes|

program:

case '5' :
          for (pos1 = 90,pos2 = 90; pos1 >= 50, pos2 <= 140; pos1 -= 1,pos2 +=1) 

{ 
   
    myservo1.write(pos1); 

       myservo2.write(pos2);

    delay(15);                       

  }

  delay(2000);
 
  break;
          
case '6' :

  

     
  for (pos1 = 50,pos2 = 140; pos1 <=90 , pos2 >=90 ; pos1 += 1,pos2 -=1)
 {

    myservo1.write(pos1); 

       myservo2.write(pos2);              

    delay(200);

    }

    delay(2000);
   
   
             
    break;
              
case '7':
  for (pos = 0; pos <= 90; pos += 1) 

{ // goes from 0 degrees to 90 degrees

    // in steps of 1 degree

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position4
    
    
  }
  break;


case '8':
for (pos = 90; pos >= 0; pos -= 1) 

{ // goes from 180 degrees to 0 degrees

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

  }

  break;
 

}