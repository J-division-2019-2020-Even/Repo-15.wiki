Welcome to the Repo-15 wiki!
# Gathering pertinent information
## Need statement :-A new shopping mall which has opened in hubballi is interested to have an innovative interactive game in their gaming center. Though claw machine was mentioned by the client as an example, he is not very keen on the gaming machine   
   

# Design 
### Introduction
The pick big gaming machine is a machine which can be played by one user .It can be placed on table .

# Track board :



        The track board size is 1 sqmeter .it is rectangle in shape .It consist of the path 
of the moving remote car and the objects are kept in the 3 small containers which  connected 
to an actuator ,it rotates with a low speed so that the probablity of picking the objects
 which are kept in the container becomes less. The board has a timer and a busser to indicate
 the start and end of the game it has a dispenser which helps to receive the objects which 
the have collected in the gaming as their price.

Crane car :

          
   The game is all about ot control the car using  using the remote and pick the objects
  which are kept in the container .the car also consist of the machinacal claw which is used to pick
 ,hold,and dispanse the object .it runs on the trak which is made built in the track board 

### information source searched.

![](https://github.com/pramodkamble07/gaming-machine/blob/master/chinacranemachine.1_58291386-d194-4c32-9662-d136dc3aa6cc.jpeg)
   
## 1) claw crane machine
A claw crane is a type of arcade game machine known as merchandiser commonly found in mall.Gameplay.
 A claw vending machine consists of prizes, usually plush toys or alternatives such as jewelry, capsuled toys, hats, balls, dolls, shirts, candy and devices. ... If the player is successful, then the prize the claw is holding is dropped into the opening and dispensed through a chute into a hatch for collection.

link addres:- https://en.wikipedia.org/wiki/Claw_crane

**COMPONENTS USED:-
   A claw crane consists of many parts, but the basic components are a printed circuit board (PCB), power supply, currency detector, credit/timer display, joystick, wiring harness, bridge assembly, and claw. The claw has two or more fingers, although most claws have three.

![](https://github.com/pramodkamble07/gaming-machine/blob/master/machine-claw-3d-illustration-isolated-260nw-214726354.jpg)
##  CLAW
It is the main part of the machine which is used to pick the objects from the machine and dispense it out to the user

![](https://github.com/pramodkamble07/gaming-machine/blob/master/maxresdefault.jpg)
 ## 2) PIN BALL GAME 
 Pinball is a type of arcade game, in which points are scored by a player manipulating one or more metallic balls on a play field inside a glass-covered cabinet called a pinball machine. ... A drain is situated at the bottom of the play field, partially protected by player-controlled paddles called flippers.

link address :-https://en.wikipedia.org/wiki/Pinball

**components :-
Plunger. This spring-loaded rod is used to introduce the ball into the playfield. ...

The Playfield. You cannot play your pinball machine without the playfield. ...

Tilt Sensors. Skilled players manipulate the game by nudging the machine in order to direct the ball towards a certain path. ...
Flippers
Bumpers
Holes.

 
![](https://github.com/pramodkamble07/gaming-machine/blob/master/Screenshot%20(3).png)
## 3)It is a Gesture controlling car 
and the video link is
address:- https://youtu.be/rejZmqRrKMc

![](https://github.com/J-division-2019-2020-Even/Repo-15/blob/master/Screenshot%20(4).png)
## 4)Design for the claw 
 
This type of the claw we r going to use in the gaming machine 
link address:- https://youtu.be/uqXUjlle394

![](https://github.com/J-division-2019-2020-Even/Repo-15/blob/master/Traxxas_rustler.triddle.jpg)
 ## 5)Remote controlling car
 

 video link address:- https://youtu.be/0TsB6fZFcIo











## Components and sub-components required
![](https://github.com/J-division-2019-2020-Even/Repo-15/blob/master/MEGA-2560-R3-ATMEGA2560-16AU-CH340-1.jpg)

Arduino mega 2560
The Arduino Mega 2560 is a micro-controller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the micro-controller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.


## DC geared motor

This DC Motor – 30RPM – 12Volts can be used in all-terrain robots and a variety of robotic applications. These motors have a 3 mm threaded drill hole in the middle of the shaft thus making it simple to connect it to the wheels or any other mechanical assembly.These DC Geared motors with robust metal/Plastic gearbox for heavy-duty applications, available in the wide RPM range and ideally suited for robotics and industrial applications.



## Stepper motor

A microcontroller or stepper motor controller can be used to activate the drive transistors in the right order, and this ease of operation makes unipolar motors popular with hobbyists; they are probably the cheapest way to get precise angular movements. For the experimenter, the windings can be identified by touching the terminal wires together in PM motors. If the terminals of a coil are connected, the shaft becomes harder to turn. One way to distinguish the center tap (common wire) from a coil-end wire is by measuring the resistance. Resistance between common wire and coil-end wire is always half of the resistance between coil-end wires. This is because there is twice the length of coil between the ends and only half from center (common wire) to the end. A quick way to determine if the stepper motor is working is to short circuit every two pairs and try turning the shaft. Whenever a higher than normal resistance is felt, it indicates that the circuit to the particular winding is closed and that the phase is working.



## Robotic arm :

 A robotic arm (not robotic hand) is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.[1][2] The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effector and it is analogous to the human hand.


Working principle of a robotic arm:[1]

The robotic arm consists of servo motor which is used for angular rotations of the arm for catching items (to hold items, to release, to rotate, to place). This servomotor works on the principle of Fleming’s left hand rule and is controlled using the microcontroller programming technique

The transmitting end consists of push buttons which are used for sending commands to the receiver for controlling the movement of the robot in forward, backward, left or right directions. The receiving end consists of four motors that are interfaced to the microcontroller. Among these four motors, two motors are used for arm and gripper movement of the robotic arm kit and the other two motors are used for the robotic vehicle movement.

This radio frequency transmitter acts as RF remote control; this RF technology with proper antenna can be used over a range of 200 meters (advantage of adequate range up to 200 meters). The receiver circuit decodes the encoded data received from the transmitter (which is given by the robotic arm controlling person or controller) before feeding it to another microcontroller for driving DC motors through motor-driver IC to perform the necessary operation. The main advantage of this robotic arm is its soft catching arm that is designed to avoid extra pressure on the suspected object for safety reasons.

Table 1  Information collected from various sources

|SL.NO|Component/Part used|	Mechanism of part |	Link |
|-----|-------------------|------------------------|----------|
|1|	Aurdino mega |	Programming the given task that is to be performed|	https://www.arduino.cc/en/Guide/ArduinoMega2560|
|2|	stepper motor|	Movement of the robotic arm with precise angular movements|	https://learn.adafruit.com/all-about-stepper-motors/what-is-a-stepper-motor|
|3|	Electromagnets|	Scan the coins or tokens and identify them|	https://en.wikipedia.org/wiki/Electromagnet|
|4|	DC motor|	Helps in movement of robotic arm|	https://en.wikipedia.org/wiki/DC_motor|
|5|	Motion sensors|	Move the robotic arm to specific area|	https://www.safewise.com/resources/motion-sensor-guide/|
|6|	Containers|	Store the given food material|	https://en.wikipedia.org/wiki/Container|
|7|	Connecting cables|	Make the necessary connection between components|	https://buddymantra.in/connecting-wires/|


REFERENCES:


[1] https://www.youtube.com/watch?v=vyLI3OA0-J4

[2] https://www.instructables.com/id/ROBOTIC-ARM-Arduino-Controlled/













