# Piston Mechanism Based Rope Climbing Robot:


## 1.1.	Robot structure

Fig. 1a shows the conceptual design of the robot, which is based on a box-shaped compartment. Fig. 1b shows the main parts of the robot that performed piston mechanism. Unlike most of other robots’ structures for which the bases were made from metals’ frames, this rope climbing robot’s base frame is a box-shaped compartment made from perspex. Other components and links are attached around the compartment to stabilize and lower its center of gravity to reduce the risk of flipping while in motion. Besides functioning as the base frame, the compartment is also for storage purpose and can be modified to fit with other applications such as gripper for pick-and-load operation. There are 2 clampers that made from servo motors to make sure the robot climbs in the desired directions such as forward, backward, up, down, diagonal and vertical direction. Other than the 2 servo motors used for controlling the climbing direction, an additional 1 unit of servo motor is used to control the opening and closing of the compartment.

![](https://user-images.githubusercontent.com/83869157/119261246-2dd0b900-bbf4-11eb-827d-af631d1ad309.png)Fig.1a
![](https://user-images.githubusercontent.com/83869157/119261200-01b53800-bbf4-11eb-8ace-b66bb468c5fe.png)Fig.1b


## 1.2.	Piston mechanism

As shown in Fig. 1b, the piston mechanism consists of crank, connecting rod and end bar. A DC motor is connected with the crank to rotate it. When the crank is rotated, angular motion of the crank is converted into linear motion of the end bar and input torque from the DC motor is transformed into linear force on the robot. In order for the linear motion to succeed, the end bar is attached to a slider, as shown in Fig. 1b, so that the slider will guides the end to move in linear direction. Then, with the help from the 2 clampers, the linear motion will be used to climb the rope.

Table 1 shows the brief requirements for both motor types and the specifications of both motor types.

![](https://user-images.githubusercontent.com/83869157/119261291-5e185780-bbf4-11eb-914f-c048e551fbb8.png)

## 1.3.	System architecture

The system architecture is shown in Fig. 2. The main processing unit used in this rope climbing robot is a PIC16F877A microcontroller. This microcontroller is chosen for its small size and low cost. Although the capacity of PIC’s memory is only 14KB [10], it is more than enough as the developed robot requires only simple control process and minimal programming code. All the actuators and sensors are controlled by this single microcontroller.

The power supply of the proposed system is 12V DC voltage which is supplied by a Lithium-Polymer rechargeable battery. The voltage of 12V is supplied directly to the hand-drill DC motor and the regulated 5V voltage supply is used to power up the control board. The microcontroller is used to control LEDs, 3 servo motors and the hand-drill DC motor while receiving signal from a limit switch. Generally, LEDs were used as indicators to indicate the status of the robot. The microcontroller generates pulse-width modulation (PWM) signals to control the servo motors’ rotation angle. Relay is used to switch on the hand-drill DC motor and to separate the control circuit from the high load hand-drill DC motor as a protection from physically damage to the microcontroller.

![](https://user-images.githubusercontent.com/83869157/119261314-75efdb80-bbf4-11eb-87fd-92c70aa7625f.png)
## Existing Solution
### Cable Car
### Single motor robot
### Rope walking robot
## Components Used

| Component |   Image   | Function | Link |
|-----------|-----------|----------|------|
|Arduino Mega 2560| <img src="https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/500x375/f8876a31b63532bbba4e781c30024a0a/a/0/a000067_front_3.jpg" height="150" width="300">|Arduino is an open source microcontroller which can be easily programmed, erased and reprogrammed at any instant of time.|[Arduino](https://www.theengineeringprojects.com/2018/06/introduction-to-arduino-mega-2560.html)
|DC motors | <img src="https://4.imimg.com/data4/LW/QD/MY-125053/dc-motor-500x500.jpg" width="300" height="150"> |Working principle of a DC motor. A motor is an electrical machine which converts electrical energy into mechanical energy.|[Dc Motor](https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html)|
|Potentiometer 10k| <img src="https://images-na.ssl-images-amazon.com/images/I/31ALofIyvBL._SX342_.jpg" width="150" height="150"> |A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider.|[Potentiometer](https://en.wikipedia.org/wiki/Potentiometer)|
|IR Sensor |<img src="https://5.imimg.com/data5/CY/LS/QT/SELLER-7726776/ir-sensor-500x500.jpg" width="150" height="150">|An infrared sensor is an electronic instrument that is used to sense certain characteristics of its surroundings. It does this by either emitting or detecting infrared radiation. Infrared sensors are also capable of measuring the heat being emitted by an object and detecting motion.|[IR Sensor](https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/)|
|Bread Board |<img src="https://www.electronicscomp.com/image/cache/catalog/170-pts-mini-breadboard-syb-170-white-800x800.jpg" width="150" height="150">|A breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate.|[Bread Board](http://wiring.org.co/learning/tutorials/breadboard/)|
|Stepper Motor |<img src="https://cdn-reichelt.de/bilder/web/xxl_ws/A300/ACT_17HS4417.png" width="150" height="150">|It moves the machine by précised angular steps|[Stepper Motor](https://www.electricaltechnology.org/2016/12/stepper-motor-construction-types-and-modes-of-operation.html)|
|IC 7805|<img src="https://camo.githubusercontent.com/2f18f09d9f57a2454806be5aab9ce7e9d55f59863912300389383fd622d0cd00/68747470733a2f2f696d616765732d65752e73736c2d696d616765732d616d617a6f6e2e636f6d2f696d616765732f492f34313953784b70486f564c2e5f53583334325f514c37305f2e6a7067" width="150" height="150">|7805 IC, a member of 78xx series of fixed linear voltage regulators used to maintain such fluctuations, is a popular voltage regulator integrated circuit (IC). The xx in 78xx indicates the output voltage it provides. 7805 IC provides +5 volts regulated power supply with provisions to add a heat sink.|[IC 7805](https://www.electronicsforu.com/technology-trends/learn-electronics/7805-ic-voltage-regulator)|
|Bluetooth Module HC-05|<img src="https://5.imimg.com/data5/AK/TP/MY-9380557/bluetooth-module-hc-05-500x500.jpg" width="150" height="150">| It is designed for transparent wireless serial connection setup.The HC-05 Bluetooth Module can be used in a Master or Slave configuration, making it a great solution for wireless communication.|[Bluetooth](https://components101.com/wireless/hc-05-bluetooth-module)|
|Jumper Wires|<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/A_few_Jumper_Wires.jpg/1280px-A_few_Jumper_Wires.jpg" width="150" height="150">|Jumper cables is a smaller and more bendable corrugated cable which is used to connect antennas and other components to network cabling.|[Jumper Wire](https://en.wikipedia.org/wiki/Jump_wire)|
|Gears|<img src="https://upload.wikimedia.org/wikipedia/commons/1/14/Gears_animation.gif" width="300" height="100">|Gear, machine component consisting of a toothed wheel attached to a rotating shaft. Gears operate in pairs to transmit and modify rotary motion and torque (turning force) without slip, the teeth of one gear engaging the teeth on a mating gear|[Gear](https://en.wikipedia.org/wiki/Gear)|

## Cost
This device costs less than Rs.4,000. 



## **END PRODUCT:**

![](https://user-images.githubusercontent.com/83869157/119261339-9324aa00-bbf4-11eb-8d60-9834596bc4fb.png)

## **References:**
https://www.researchgate.net/publication/257725374_Piston_Mechanism_Based_Rope_Climbing_Robot

https://www.sciencedirect.com/science/article/pii/S1877705812026100/pdf?md5=aca91180fa79ad11eb1282243e28612c&pid=1-s2.0-S1877705812026100-main.pdf


[1]	Murthy, S.S., Raibert, M.H., 1984. 3D Balance in Legged Locomotion: Modeling and Simulation for the One-Legged Case, SIGGRAPH Comput. Graph, p.27.

[2]	Zeglin, G.J., 1991. Uniroo: A One-Legged Dynamic Hopping Robot. BS Thesis, Department of Mechanical Engineering, Massachusetts Institute of Technology, Cambridge, Massachusetts.

[3]	Fukuoka, Y., Kimura, H., Cohen, A.H., 2003. Adaptive Dynamic Walking of a Quadruped Robot on Irregular Terrain Based on Biological Concepts. The International Journal of Robotics Research, p. 187-202.

[4]	Kimura, H., Fukuoka, Y., Konaga, K., 2001. Adaptive Dynamic Walking of a Quadruped Robot Using a Neural System Model, Advanced Robotics, p.859-876.

[5]	Kaplan, F., Oudeyer, P., Kubinyi, E., Miklosi, A., 2001. “Taming robots with clicker training: a solution for teaching complex behaviours,”
Proceedings of the European Workshop on Learning Robots.

[6]	Delcomyn, F., Nelson, M. E., 2000. Architectures for a Biomimetic Hexapod Robot, Robotics and Autonomous Systems, p. 5–15.

[7]	Kaya, N., Iwashita, M., Nakasuka, S., Summerer, L., Mankins, J., 2004. “Crawling robots on large web in rocket experiment on furoshiki
development,” 55th International Astronautical Congress. Vancouver, Canada.

[8]	Nakanishi, J., Fukuda, T., Koditschek, D.E., 2000. “A brachiating robot controller,” IEEE Transactions on Robotics and Automation, pp. 109-123.

[9]	Hewapathirana, N.D., Uddawatta, L., Karunadasa, J.P., Nanayakkara, T., 2009. “Analysis on four legged multipurpose rope climbing robot,”
International Conference on Industrial and Information Systems (ICIIS). Sri Lanka, India, pp. 505 – 510.

[10]	PIC 16F877A datasheet, 2003. Microchip Technology Inc.




