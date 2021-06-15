# Introduction:
A pick and place machine is used to pick up objects or systems and place them in position 
according to user command. They are used for high speed, high precision placing compared to manual work performed by people. 

![Fig 1](https://upload.wikimedia.org/wikipedia/commons/8/89/Pick_and_place_internals_of_surface_mount_machine.JPG)
Fig 1:    source: https://en.wikipedia.org/wiki/Pick-and-place_machine


Moreover PICK AND PLACE  machine has wide area of applications in the field of education, exploration and electrical mobility etc.
### Pick and place machine applications are 
* Hazardous Environments:
Pick and place machines are used in environment, which is either hazardous (e.g. radiation) or not accessible. Among the many justifications for using robotics, the most important is to shield people from working in dangerous environments and from handling hazardous materials. From dealing with chemicals that are explosive to handling radioactive substances, robots are rou-tinely used to perform tasks that would kill or maim people.
* Industry:
 Pick and place machines can be used in material handling in logistics and packaging industry where the objects moving through a conveyor belt can be separated using a color detecting robot.
* Education:
Pick and place machines are used in library for books sorting & arrangement.
* Agriculture:
The important application in agriculture field where it can be used to sort the different agricul-ture products like grains, lemons, almonds, grapes, and many more.
## Existing Solutions To Pick and Place bot
### 1]PICK AND PLACE MULTI-AXIS Robotic ARM
Objective of the most popular PICK AND PLACE MULTI-AXIS Robotic ARM is to basically sort and pick different objects but there are also sub tasks to be accomplished for the proper working of whole system.

![](https://i1.wp.com/microcontrollerslab.com/wp-content/uploads/2016/07/PICK-AND-PLACE-MULTI-AXIS-Robotic-ARM-circuit-diagram.jpg?w=448&ssl=1)

Fig 2 :  PICK AND PLACE MULTI-AXIS Robotic ARM
                      Jul 28 ,2016
                     PICK AND PLACE MULTI-AXIS Robotic ARM
                     https://microcontrollerslab.com/pick-place-multi-axis-robotic-arm-         arduino/

The tasks are mentioned below
* To sort different coloured objects using colour sensor.
* Program Arduino 2560 using Arduino software
* Design of robotic hand along with claw using AutoCAD
* To make control circuitry of conveyor and display the colour of object on 16*2 Alpha Numeric LCD.
* To make the prototype model of the whole object
Basically the PICK AND PLACE MULTI-AXIS Robotic ARM can be classified in two parts.
* Software
* Hardware
Both the parts are necessary to accomplish the PICK AND PLACE MULTI-AXIS Robotic ARM. The scope of this project will be focused on object sorting using color sensor. The scope will include as follows
* Using Arduino mega 2560 and software to automate the whole system and proper testing.
* Design and built a conveyor built system.
### 2]DIY Arduino Robot Arm with Smartphone Control
In this DIY we can create an Arduino Robot Arm which can be wirelessly controlled and pro-grammed using a custom-build Android application. The entire process of building it, designing, 3D printing the robot parts, connecting the electronic components and programming the Arduino, developing our own Android application for controlling the Robot Arm can be done effectively by students with easily available equipment.

### 3]Automatic Pneumatic Pick And Place Machine, 10-15 kW
This pick and place machine is available in the Indian market for purchase.
According to the seller, Product Specification are:
|Type|Specification|
|----|-------------|
|Machine Type|Automatic|
|Power Consumption|10-15 kW|
|Brand|TRIZ Systems|
|Dimension|570*1320 mm|
|Voltage380 V|
|Weight|Up to 500 Kg|
|Vertical Stoke|650 mm|
|Usage|Picking Lifting Handling Placing Positioning|
|Working Pressure|0.49 Mpa|
![](https://4.imimg.com/data4/WT/XE/MY-2713106/automatic-pick-and-place-500x500.jpg)

Fig 3 : Automatic Pneumatic Pick And Place Machine, 10-15 kW
                            TRIZ Systems
                             Automatic Pneumatic Pick And Place Machine, 10-15 kW
                             https://www.indiamart.com/proddetail/pneumatic-pick-and-place-machine-13901645455.html
## Working of a Basic Pick N Place Robot:
The basic function of a pick and place robot is done by its joints. Joints are analogous to human joints and are used to join the two consecutive rigid bodies in the robot. They can be rotary joint or linear joint. To add a joint to any link of a robot, we need to know about the degrees of freedom and degrees of movement for that body part. Degrees of freedom implement the line-ar and rotational movement of the body and Degrees of movement imply the number of axis the body can move.

**A Simple Pick N Place Robot**

A simple pick and place robot consists of two rigid bodies on a moving base, connected togeth-er with rotary joint. A rotary joint is a one which provides rotation in 360 degrees around any one of the axes.
* The bottom or the base is attached with wheels which provide linear movement.
* The 1st rigid body is fixed and supports the second rigid body to which the end effector is pro-vided.
* The 2nd rigid body is provided with movement in all 3 axes and has 3 degrees of freedom. It is connected to the 1st body with a rotational joint.
* The end effector should accommodate all 6 degrees of freedom, in order to reach all sides of the component, to take up position to any height.

On a whole, the basic pick and place robot works as follows:

* The wheels underneath the base help to move the robot to the desired location.
* The rigid body supporting the end effector bends or straightens up to reach the position where the object is placed.
* The end effector picks up the object with a strong grip and places it at the desired position.
Now that we have got a brief idea of the pick and place robot, the basic question is how it is actually controlled.

A simple pick and place robot can be controlled by controlling the movement of its end effec-tor. The motion can be using hydraulic motion, i.e. using hydraulic fluid under pressure to the drive the robot, or using pneumatic motion, i.e. using pressurized air to cause mechanical mo-tion. However the most effective way is using motors to provide the required motion. The mo-tors have to be controlled in order to provide required motion to the robot and the end effec-tor.
## Information collected by various sources
|Sl.no|Electrical components|Mechanical component|Mechanism/working Principle Identified|Links|
|-----|---------------------|--------------------|--------------------------------------|-----|
|1.PICK AND PLACE MULTI-AXIS Robotic ARM|Sensor, motor drive, AC servo motor|gripper|sophisticated sensor mechanism is used|https://microcontrollerslab.com/pick-place-multi-axis-robotic-arm-arduino/|
|2.DIY Arduino Robot Arm with Smartphone Control|3D printer, DC supply, Oscilloscope, Microcontroller board|shaft|Gripper mechanism is used for the collection of items|https://howtomechatronics.com/tutorials/arduino/diy-arduino-robot-arm-with-smartphone-control/|
|3.Automatic Pneumatic Pick And Place Machine, 10-15 kW| Head Vacuum Detection system to detect components|Spring Loaded pick up nozzle|Automatic controlled|www.indiamart.com/proddetail/pneumatic-pick-and-place-machine-13901645455.html|
|4.Basic pick N place robot|Easy-to-assemble wooden base, 9V battery snap, USB cable,Breadboard pins|End effector,Rover base|The basic function of a pick and place robot is done by its joints|https://www.elprocus.com/pick-n-place-robot/|
## Required Tools
### 1]Digital Metal Gear Servo:
 A servo motor is a self-contained electrical device, that rotate parts of a machine with high efficiency and with great precision.

![](https://imgaz.staticbg.com/images/oaupload/banggood/images/08/67/ccc6be3a-975a-3f7c-2421-70f927f1e649.jpg.webp)

Fig 4 :  Servo motor:
    Digital Metal Gear Servo
   Source:  https://www.banggood.in/MG996R-Digital-Metal-Gear-Servo-For-Robot-ZOHD-Volantex-Airplane-RC-Helicopter-Car-Boat-Model-p-78320.html?akmClientCountry=IN&p=4N130123074053201807&utm_campaign=23074053&utm_content=3312&cur_warehouse=CN
Cost: ₹507.44


### 2]3D printer:
Here we use a 3D printer to print arms, joints and base of our machine using  PLA filament. Industrial machines using heavy equipment use metal arms to pick and place objects. A pick and place arm made of PLA filament is low cost and light

![](https://images-na.ssl-images-amazon.com/images/I/41mxNOIlqSL.jpg)

Fig 5 : 3D printer:
    WOL3D UPGRADED Creality Ender 3 DIY 3D Printer
   Source:  https://www.amazon.in/WOL-3D-Creality-Assemble-Premium/dp/B07D218NX3/ref=pd_sbs_2?pd_rd_w=hY4oa&pf_rd_p=18688541-e961-44b9-b86a-bd9b8fa83027&pf_rd_r=JQ58A6BTW5TEXSYVDZKJ&pd_rd_r=20e9c6e6-f224-44a1-ad3d-e18faba6fc04&pd_rd_wg=Avauk&pd_rd_i=B07D218NX3&psc=1
Cost: ₹12,749

### 3]Arduino Starter Kit:
Arduino is the an  open-source hardware platform  that provides unlimited possibilities that can be achieved using microcontroller-based products. Therefore, Arduino starter kit is a per-fect way to dive into electronics and programming as you get all the essential components in a single package which is required to start working with Arduino.

**Arduino Starter Kit contains:**


* 	Arduino Projects Book
* 	Arduino UNO R3
* 	USB cable
* 	Breadboard 400 Pins
* 	Easy-to-assemble wooden base
* 	9V battery snap
* 	Solid core jumper wires (70)
* 	Stranded jumper wire
* 	Phototransistors (6)
* 	10KΩ Potentiometers (6)
* 	Push buttons (10)
* 	Temperature sensor TMP36
* 	Tilt sensor
* 	Alphanumeric LCD (16 × 2-character display)
* 	LEDs (1 x Bright White, 1 x RGB, 8 x Red, 8 x Green, 8 x Yellow and 3 x Blue)
* 	Small DC motor (6-9V)
* 	Small servo motor
* 	Piezo capsule
* 	H-bridge motor driver L293D
* 	Optocouplers 4N35 (2)
* 	MOSFET Transistors IRF520 (2)
* 	Capacitors (5 x 100nF, 3 x 100µF, 5 x 100pF)
* 	Diodes 1N4007 (5)
* 	Transparent gels (red, green, blue)
* 	40 pin male header strip
* 	Resistors (20 x 220Ω, 5 x 560Ω, 5 x 1KΩ, 5 x 4.7Ω, 10 x 10KΩ, 5 x 1MΩ, 5 x 10MΩ)

Components starter kit:
    Arduino Starter Kit
    Source:https://www.arrow.com/en/products/k000007/arduino-corporation?gclid=CjwKCAjwhYOFBhBkEiwASF3KGRnvauBkY0FaFI481-3eXQWSVF-TJwZuY2fJ_7gsGEcy9WXJanVqtRoCu94QAvD_BwE
Cost: ₹5,129.83

## References:
1] Fig1 
    source: https://en.wikipedia.org/wiki/Pick-and-place_machine

2]Author of web page (if available). (Date of publication). Title of web page. Re-trieved from URL (web address).

Example 1: PICK AND PLACE MULTI-AXIS Robotic ARM
                      Jul 28 ,2016
                     PICK AND PLACE MULTI-AXIS Robotic ARM
                     https://microcontrollerslab.com/pick-place-multi-axis-robotic-arm-         arduino/

Example 2:DIY Arduino Robot Arm with Smartphone Control Design
                    Sep 11, 2018
                         DIY Arduino Robot Arm with Smartphone Control
                    https://howtomechatronics.com/tutorials/arduino/diy-arduino-robot-arm-with-smartphone-control/

Example 3:Automatic Pneumatic Pick And Place Machine, 10-15 kW
                            TRIZ Systems
                             Automatic Pneumatic Pick And Place Machine, 10-15 kW
                             https://www.indiamart.com/proddetail/pneumatic-pick-and-place-machine-13901645455.html
Example 4:Basic pick N place robot
                    Jan 18,2018
                    Basic pick N place robot
                    https://www.elprocus.com/pick-n-place-robot/
### Required Tools
1]Servo motor:
    Digital Metal Gear Servo
   Source:  https://www.banggood.in/MG996R-Digital-Metal-Gear-Servo-For-Robot-ZOHD-Volantex-Airplane-RC-Helicopter-Car-Boat-Model-p-78320.html?akmClientCountry=IN&p=4N130123074053201807&utm_campaign=23074053&utm_content=3312&cur_warehouse=CN
Cost: ₹507.44

2]3D printer:
    WOL3D UPGRADED Creality Ender 3 DIY 3D Printer
   Source:  https://www.amazon.in/WOL-3D-Creality-Assemble-Premium/dp/B07D218NX3/ref=pd_sbs_2?pd_rd_w=hY4oa&pf_rd_p=18688541-e961-44b9-b86a-bd9b8fa83027&pf_rd_r=JQ58A6BTW5TEXSYVDZKJ&pd_rd_r=20e9c6e6-f224-44a1-ad3d-e18faba6fc04&pd_rd_wg=Avauk&pd_rd_i=B07D218NX3&psc=1
Cost: ₹12,749

3]Components starter kit:
    Arduino Starter Kit
    Source:https://www.arrow.com/en/products/k000007/arduino-corporation?gclid=CjwKCAjwhYOFBhBkEiwASF3KGRnvauBkY0FaFI481-3eXQWSVF-TJwZuY2fJ_7gsGEcy9WXJanVqtRoCu94QAvD_BwE
Cost: ₹5,129.83
