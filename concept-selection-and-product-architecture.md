# CONCEPT SELECTION AND PRODUCT ARCHITECTURE
## Weights assigned:
|OBJECTIVES|WEIGHTAGE|
|:-------------|:---------|
|Builds a mini castle |9|
|Machine should work on smooth and rugged surface|7|
|Precision and accuracy in building the castle|6|
|The robot should be portable|4|

## PUGH CHART
|OBJECTIVES|WEIGHTAGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
|:---------|-----|:------------|:------------|:------------|:------------|
|Builds a mini castle|9|+|datum|+|+|
|Machine should work on smooth and rugged surface|7|-|datum|-|+|
|Precision and accuracy in building the castle|6|+|datum|-|+|
|The robot should be portable|4|+|datum|+|-|
|+SCORE|---|19|0|13|22|
|-SCORE|---|-7|0|-13|-4|
|TOTAL|---|12|0|0|18|

The best concept selected is:Design 4


Justifications:

|design idea no 1|objective|score given|Justification|
|:----|:---------|:--------|:------------|
|1|Builds a mini castle|9|Builds a castle effectively|
|-|Machine should work on smooth and rugged surface|-7|The base area is small & usage of ball wheels|
|-|Precision and accuracy in building the castle|+6|Better angular displacement of arm.|
|-|The robot should be portable|4|Compact design|

|design idea no 2|objective|score given|Justification|
|:----|:---------|:--------|:------------|
|2|Builds a mini castle|0|----|
|-|Machine should work on smooth and rugged surface|0|----|
|-|Precision and accuracy in building the castle|0|----|
|-|The robot should be portable|0|----|


|design idea no 3|objective|score given|Justification|
|:----|:---------|:--------|:------------|
|3|Builds a mini castle|9|Builds a castle effectively as compared to our random created designs.|
|-|Machine should work on smooth and rugged surface|-7|Lack of support and unstable base.|
|-|Precision and accuracy in building the castle|-6|Sliding mechanism is not precise in this design|
|-|The robot should be portable|4|Compact design.|

|design idea no 4|Objective|score given|Justification|
|:----|:---------|:--------|:------------|
|4|Builds a mini castle|9|builds a castle effectively since it has movement in all planes|
|-|Machine should work on smooth and rugged surface|7|Has strong standing support and it is a still machine.|
|-|Precision and accuracy in building the castle|6|Overall movement.|
|-|The robot should be portable|-4|Large in size|

 # Selected design:
![screenshot 29](https://user-images.githubusercontent.com/47129857/53006930-4291d580-345c-11e9-974b-a2db485bc944.png)

# Identified subsystem:
|sl.no| sub system name|
|:----|:---------------|
|1.|Sense the blocks|
|2.|Picking of blocks|
|3.|Placing of blocks|

## Interaction details with subsystem


|Sub sysytem 1| sub system2| sub system 3|
|:----|:---------------|:---------------|
|energy interaction|yes|yes|
|data interaction|yes|no|
|material interaction|yes|no|
|spatial interaction|no|no| 

There is an electrical energy interaction and mechanical energy interaction from sub system 1 to sub system 2 and sub system 3 as there is an electrical energy conversion to mechanical energy in all the sub system.There is also a data interaction from sub system 1 to sub system 2 by the use of aurdino.Material interaction is also there as after sensing the blocks placing of blocks will take place. 


|Sub sysytem 2| sub system 1| sub system 3|
|:----|:---------------|:---------------|
|energy interaction|yes|yes|
|data interaction|yes|yes|
|material interaction|yes|yes|
|spatial interaction|no|yes|

There is an electrical energy interaction and mechanical energy interaction from sub system 2 to sub system 1 and sub system 3 as there is an electrical energy conversion to mechanical energy in all the sub system.There is also a data interaction from sub system 2 to sub system 1 and sub system 3 by the use of aurdino.Material interaction is also there as after sensing the blocks placing of blocks will take place in both the sub systems. 


|Sub system 3| sub system 1| sub system 2|
|:----|:---------------|:---------------|
|energy interaction|yes|yes|
|data interaction|no|yes|
|material interaction|no|yes|
|spatial interaction|no|yes|

There is an electrical energy interaction and mechanical energy interaction from sub system 3 to sub system 1 and sub system 2 as there is an electrical energy conversion to mechanical energy in all the sub system.There is also a data interaction from sub system 3 to sub system 1 and sub system 2 by the use of aurdino.Material interaction is also there as after sensing the blocks placing of blocks will take place in both the sub systems. 

## CLUSTERING OF SUBFUNCTIONS TO FORM SUBSYSTEMS

![screenshot 34 _li](https://user-images.githubusercontent.com/47129857/53224920-575cac00-369c-11e9-820d-667e7af243a4.jpg)

## FUNCTIONAL TREE VS COMPONENT HIRARCHY
![screenshot 35](https://user-images.githubusercontent.com/47129857/53228175-68aab600-36a6-11e9-9845-1a01a134da23.png)