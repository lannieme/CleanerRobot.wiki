# Cleaner Robot Design Process
* [Components Preparation](https://github.com/lannieme/CleanerRobot/wiki/Design-Process#building-components)
* [Components Needed](https://github.com/lannieme/CleanerRobot/wiki/Design-Process#components-needed)
* [Assembly](https://github.com/lannieme/CleanerRobot/wiki/Design-Process#assembly)
* [Functionality Design](https://github.com/lannieme/CleanerRobot/wiki/Design-Process#functionality-design)
* [Decoration](https://github.com/lannieme/CleanerRobot/wiki/Design-Process#decoration)

## Building components

### Chassis
<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_4347.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_4347.JPG" width="300" />
<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_4808.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_4808.JPG" width="300" />

We tried to 3D print our car chassis. However, it turned out to be not usable. It's too thin and fragile than we thought it would be. Due to time constraints, we decided to buy car chassis from tinkersphere instead. 

### Motor Driver

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_0726.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_0726.JPG" width="300" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_6142.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_6142.JPG" width="300" />

We also tried to utilize the resources at Maker Lab to drive our own motors. Therefore, we made our own wires to connect with the motor driver. However, it wasn't working as expected. Therefore, we bought L298N motor shield instead.

### Mop 

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_0807.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_0807.JPG" width="300" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_0794.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_0794.JPG" width="300" />

Initial idea was to use compact disc to hold the floor mop. We experimented with different thickness. In the end, We 3D printed a compact disc like object with 2mm thickness which works the best for us. We also tried with different ways of attaching floor mop to the compact disc, including sewing it as indicated in the above image. Since we would like it to be detached easily in case the clothes got dirty, we used fasteners to attach the mop cloth to the 3D printed mop holder.

[Please find the compact disc 3D printing model here.](https://github.com/lannieme/CleanerRobot/blob/master/code/Tremendous%20Snicket.stl)

## Components needed

* Chassis x1
* Motors x3
* Servo Motor x1
* Motor Driver Shield L298N x1
* Ultrasonic Sensor x1
* Bluetooth sensor HC-05 x1
* Switch button x1
* Wheel x3
* Power bank & batteries x1

## Assembly

GIF demonstrating our progress:
<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/progress.gif" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/progress.gif" width="500" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/progress1.png" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/progress1.png" width="500" />

We first built our initial base with wheels attached to motors and set them as both sides of the chassis. There is another servo motor attached at the front to support the movement of ultrasonic sensor. We then added another motor at the bottom of the ultrasonic sensor. This motor is used to rotate our mop so that it could clean the floor.

In the end, we introduced the bluetooth to connect with our phone app.

## Functionality Design

After talking to our potential users, we decided to to let our robot have two modes. 

One is the auto mode, in which it will automatically move around based on the data received from ultrasonic sensor. It will check if the distance forward is less than certain degrees and then check the distance to the right or distance to the left to determine which side to turn or go backwards.

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/app.png" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/app.png" width="200" />

For the manual mode, we built a corresponding android phone app to control it. We set up the connection between the app and the phone using bluetooth sensor HC-05. The signal is not always stable. The app is built using MIT App Inventor, which provides a quick way to build an android app.

When in manual mode, users can control the robot to move forward, backward, right or left. In order to realize this, we assign a signal for each action. Once user performs certain action, the app will send a corresponding ascii number to Arduino's bluetooth receiver. And Arduino will pick it up through serial and perform corresponding actions.

**Bluetooth Logic**

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/bluetooth_logic_2.png" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/bluetooth_logic_2.png" width="500" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/bluetooth_logic_1.png" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/bluetooth_logic_1.png" width="500" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/bluetooth_logic_3.png" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/bluetooth_logic_3.png" width="500" />

[You can download the .apk app here](https://github.com/lannieme/CleanerRobot/blob/master/code/RobotCleaner_2.apk)

## Decoration
<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/minion-like.jpg" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/minion-like.jpg" width="600" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_1662.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_1662.JPG" width="300" />

<img src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_1656.JPG" data-canonical-src="https://raw.githubusercontent.com/lannieme/CleanerRobot/master/img/IMG_1656.JPG" width="300" />

The idea of turning our cleaner robot into a minion came from our ultrasonic sensor. When the ultrasonic sensor is in work, it just looks like minion's eyes.Therefore, we decided to let our robot to wear minion clothes. The mop will be minion's one hand and there is another hand waving at people at the back as well.