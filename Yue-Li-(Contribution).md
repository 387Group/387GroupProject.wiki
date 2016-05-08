###Contribution Part
In this group project, my initial task is to build robotic arm and find out the specific angle of servo motor to reach the desired direction. I worked with Juliano Eloi to complete this task. At the beginning, when we receive robotic arm, all components are separated, according to its instruction on this website, http://mearm.io/guides/%5bv1.0%5dMeArm%20v1.0%20Manual%20for%20Arduino.pdf .
, we build it in the initial position that left, right and middle servo motor are all in the 90 degree, and let it becomes as below figure show: 

![angle](http://i.imgur.com/YkGLVL8.png)

Final robot arm is shown as below: 

![arm](http://i.imgur.com/HTTFsRd.jpg)

Then, because it’s arm is controlled by two servo motors simultaneously: left and right servo motors. We need to find a suitable angle of two servo motors to let arm move smoothly. For the nine situations, Juliano and I tried many times and finally find right angle for every servo motor. 

I also write the code about how robotic arm turn various directions according to received message of bluetooth receiver. I use nine if condition to state situation, under these condition, three servo motors will turn to a corresponding angle what we find in the last task. 

