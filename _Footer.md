# PROJECT OBJECTIVE :
1. Control servos to move arms
2. Mimic Human movement
3. Detect location of hands and elbows
4. Determine angles between these points

##                    Introduction

Robotic mimicing is an to use platform that allows to record and automate tasks, you can simply record, transfer, and replicate your own movements, making automation easier.

![](https://www.researchgate.net/publication/260155447/figure/fig4/AS:633544745439233@1528060246388/Flow-chart-of-the-robotic-system.png)

## The following are some of the key materials and components that are typically used in building a robotic arm :

Actuators: These are the motors and other devices that provide the robot's movement, such as servo motors for joints and linear actuators for moving body parts.

Sensors: These are devices that allow the robot to perceive its environment, such as cameras, microphones, and touch sensors.

Control electronics: This includes the computer or microcontroller that runs the robot's software and controls the actuators and sensors.

Batteries: These are used to power the robot's electrical components.

Mechanical structure: This includes the robot's frame, body, and other mechanical components that hold everything together, such as metal, plastic or 3D printed parts.

Software: This includes the code that runs on the robot's control electronics, allowing it to process sensor data, move, and respond to commands.

![](https://www.researchgate.net/profile/Rozita-Teymourzadeh/publication/260155447/figure/fig4/AS:633544745439233@1528060246388/Flow-chart-of-the-robotic-system.png)

## Software Design

* Body Detection
* Elbow Detection
* Hand Detection
* Angles

## Hardware Design

### Robot Design

![](https://courses.ece.cornell.edu/ece5990/ECE5725_Spring2019_Projects/mkl53_sk2282/pics/robot_body.PNG)

![](https://courses.ece.cornell.edu/ece5990/ECE5725_Spring2019_Projects/mkl53_sk2282/pics/robot_stand.PNG)

![](https://courses.ece.cornell.edu/ece5990/ECE5725_Spring2019_Projects/mkl53_sk2282/pics/servo_arm.PNG)

![](https://courses.ece.cornell.edu/ece5990/ECE5725_Spring2019_Projects/mkl53_sk2282/pics/camera_mount.PNG)

### Servos

Servos are motors that allow you to accurately control the rotation of the output shaft, opening up all kinds of possibilities for robotics and other projects.
Servo motors or “servos”, as they are known, are electronic devices and rotary or linear actuators that rotate and push parts of a machine with precision. Servos are mainly used on angular or linear position and for specific velocity, and acceleration.

Servo motor works on PWM (Pulse width modulation) principle, means its angle of rotation is controlled by the duration of applied pulse to its Control PIN. Basically servo motor is made up of DC motor.

![](https://robu.in/wp-content/uploads/2017/09/IMG_0518.jpg)


## Testing

## How to control Servos with Arduino :
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRdTcP8xpgIAjKjB54U8_Bp435nRp4K8XtUbw&usqp=CAU)


## Conclusion

Our project might able to successfully mimic the arm movements of a person. We origninally, by finding a program to detect all body parts and overlay a stick figure onto each frame, however this run in a neural net which might take 40 seconds per frame to process. We are able to achieve a similar program  and run much more effiently so that we are able to track movements in real time. On limitation of our system is that the robots arms are limited in their motion since they can only rotate 180 degrees. So while the software can detect sharper angles, our robot could not move to that location.



