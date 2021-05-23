### #1. Piston Mechanism Based Rope Climbing Robot:


## 1.1.	Robot structure

Fig. 1a shows the conceptual design of the robot, which is based on a box-shaped compartment. Fig. 1b shows the main parts of the robot that performed piston mechanism. Unlike most of other robots’ structures for which the bases were made from metals’ frames, this rope climbing robot’s base frame is a box-shaped compartment made from perspex. Other components and links are attached around the compartment to stabilize and lower its center of gravity to reduce the risk of flipping while in motion. Besides functioning as the base frame, the compartment is also for storage purpose and can be modified to fit with other applications such as gripper for pick-and-load operation. There are 2 clampers that made from servo motors to make sure the robot climbs in the desired directions such as forward, backward, up, down, diagonal and vertical direction. Other than the 2 servo motors used for controlling the climbing direction, an additional 1 unit of servo motor is used to control the opening and closing of the compartment.
![](https://user-images.githubusercontent.com/83869157/119261246-2dd0b900-bbf4-11eb-827d-af631d1ad309.png)


![](https://user-images.githubusercontent.com/83869157/119261200-01b53800-bbf4-11eb-8ace-b66bb468c5fe.png)

## 1.2.	Piston mechanism

As shown in Fig. 1b, the piston mechanism consists of crank, connecting rod and end bar. A DC motor is connected with the crank to rotate it. When the crank is rotated, angular motion of the crank is converted into linear motion of the end bar and input torque from the DC motor is transformed into linear force on the robot. In order for the linear motion to succeed, the end bar is attached to a slider, as shown in Fig. 1b, so that the slider will guides the end to move in linear direction. Then, with the help from the 2 clampers, the linear motion will be used to climb the rope.

Table 1 shows the brief requirements for both motor types and the specifications of both motor types.

![](https://user-images.githubusercontent.com/83869157/119261291-5e185780-bbf4-11eb-914f-c048e551fbb8.png)

## 1.3.	System architecture

The system architecture is shown in Fig. 2. The main processing unit used in this rope climbing robot is a PIC16F877A microcontroller. This microcontroller is chosen for its small size and low cost. Although the capacity of PIC’s memory is only 14KB [10], it is more than enough as the developed robot requires only simple control process and minimal programming code. All the actuators and sensors are controlled by this single microcontroller.

The power supply of the proposed system is 12V DC voltage which is supplied by a Lithium-Polymer rechargeable battery. The voltage of 12V is supplied directly to the hand-drill DC motor and the regulated 5V voltage supply is used to power up the control board. The microcontroller is used to control LEDs, 3 servo motors and the hand-drill DC motor while receiving signal from a limit switch. Generally, LEDs were used as indicators to indicate the status of the robot. The microcontroller generates pulse-width modulation (PWM) signals to control the servo motors’ rotation angle. Relay is used to switch on the hand-drill DC motor and to separate the control circuit from the high load hand-drill DC motor as a protection from physically damage to the microcontroller.


Software description:
![](https://user-images.githubusercontent.com/83869157/119261314-75efdb80-bbf4-11eb-87fd-92c70aa7625f.png)

## End product:
![](https://user-images.githubusercontent.com/83869157/119261339-9324aa00-bbf4-11eb-8d60-9834596bc4fb.png)

## **References:**
https://www.researchgate.net/publication/257725374_Piston_Mechanism_Based_Rope_Climbing_Robot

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


