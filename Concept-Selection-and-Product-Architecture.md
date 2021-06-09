# Concept selection

## Designs:
### Design 1:
<img src="https://user-images.githubusercontent.com/83869157/121298192-15a9ab00-c911-11eb-8195-c50fa1940fff.png">

* IR Sensor
* Four Bar
* Buzzer
* Switch
* Bluetooth Receiver
* Hook
* Actuator

### Design 2:
<img src="https://user-images.githubusercontent.com/83869157/121298221-21956d00-c911-11eb-9775-0e82831bc659.png">

* Rollers
* Buzzer
* Push Button
* Mechanical Claws
* Controller

### Design 3:
<img src="https://user-images.githubusercontent.com/83869157/121298247-2ce89880-c911-11eb-9918-e2f9670740ac.png">

* Ultrasonic Sensor
* Wi-fi
* LED
* Piston
* Clamps
* DC Motor
* Container

### Design 4:
<img src="https://user-images.githubusercontent.com/83869157/121298270-383bc400-c911-11eb-81d9-c1787e1d4e7e.png">

* Gear with Clamps
* LED
* Container
 
## PUGH Chart
###  Assign weights to the objectives
|  Objective   | Weights |
|--------------|---------|
|Safety|8|
|Ease of Use|6|
|Portability|7|
|Use of standard parts|6|
|Cost|3|

### Pugh chart for the 4 alternative designs shown in figures
|   Design objectives   | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-----------------------|---------|----------|----------|----------|----------|
|Safety|8|+|+|Datum|-|
|Ease of Use|6|++|-|Datum|-|
|Portability|7|0|0|Datum|0|
|Use of standard parts|6|+|+|Datum|-|
|Cost|3|-|-|Datum|++|
|Score(+)||26|14|0|6|
|Score(-)||3|9|0|20|
|Total||23|5|0|-14|

### Justification for score

 **Design 1**

| Objective | Score Allocated | Justification for the score |
|-----------|-----------------|-----------------------------|
| Safety | 8 | The design has four clamps which makes it's walking on the rope safe. |
| Easy of Use |12 | It is operated by a switch and controls are given by Bluetooth which makes it easier to use. |
| Portability | 0| The design is of same size and weight as others, thus, portability is the same. |
| Use of Standard Parts |6 | It consists of actuators , gears and sensors. |
| Cost |-3 | The use of standard parts makes the design a bit costly, |

**Design 2**

| Objective | Score Allocated | Justification for the score |
|-----------|-----------------|-----------------------------|
| Safety | 8| Rollers and claws makes the mobility on the rope safe and stable. |
| Easy of Use | -6| The movement commands are given by a controller, making it's operation difficult. |
| Portability | 0| The design is of same size and weight as others, thus, portability is the same. |
| Use of Standard Parts | 6| It consists of Arduino, rollers and clamps. |
| Cost | -3| The use of standard parts makes the design a bit costly. |

**Design 3**

| Objective | Score Allocated | Justification for the score |
|-----------|-----------------|-----------------------------|
| Safety | 0| Reference |
| Easy of Use |0 | Reference |
| Portability | 0| Reference |
| Use of Standard Parts |0 | Reference |
| Cost |0 | Reference |

**Design 4**

| Objective | Score Allocated | Justification for the score |
|-----------|-----------------|-----------------------------|
| Safety |-8 | Use of two clamps with only one gear support is not reliable when it comes to walking on the rope. |
| Easy of Use |-6 | The inputs are from a computer, which makes the operation difficult. |
| Portability | 0| The design is of same size and weight as others, thus, portability is the same. |
| Use of Standard Parts |-6 | It consists of simple materials like gears and clamps. |
| Cost | 6| Use of simple materials makes it cost-effective. |

# Selected Design

### Design 1:
<img src="https://user-images.githubusercontent.com/83869157/121298192-15a9ab00-c911-11eb-8195-c50fa1940fff.png">

# Product Architecture
>>

## Function clustering:
<img src="https://user-images.githubusercontent.com/83859431/121212827-536bec80-c89b-11eb-8afe-502d755d6b40.jpg">

## Subsystem List
|Sl.no|    Subsystem     |
|-----|------------------|
|1| Motion of Bot|
|2| Notifications |
|3| Payload |
|4| Controls |

## Interaction Details
|Subsystem 1|Subsystem 2|Subsystem 3| Subsystem 4|
|-----------|-----------|-----------|------------|
|Energy|-|-|:heavy_check_mark:|
|Data|:heavy_check_mark:|-|:heavy_check_mark:|
|Material|-|:heavy_check_mark:|-|

|Subsystem 2|Subsystem 1|Subsystem 3| Subsystem 4|
|-----------|-----------|-----------|------------|
|Energy|-|-|:heavy_check_mark:|
|Data|:heavy_check_mark:|-|:heavy_check_mark:|
|Material|-|-|-|


|Subsystem 3|Subsystem 1|Subsystem 2| Subsystem 4|
|-----------|-----------|-----------|------------|
|Energy|-|-|-|
|Data|-|-|-|
|Material|:heavy_check_mark:|-|-|

|Subsystem 4|Subsystem 1|Subsystem 2| Subsystem 3|
|-----------|-----------|-----------|------------|
|Energy|:heavy_check_mark:|:heavy_check_mark:|-|
|Data|:heavy_check_mark:|:heavy_check_mark:|-|
|Material|-|-|-|
