In this project, my main task is to set the gesture system with arduino and Sensor MPU 6050.  
![](http://301o583r8shhildde3s0vcnh.wpengine.netdna-cdn.com/wp-content/uploads/2014/11/conn.png)

Then I use this system to test the gesture sensor MPU6050, to collect its output data and to do the data analysing . Finally I set the output data range combination for each movement situation and convert the if situation into the different 4 digit binary number. So I wrote the code for the first gesture sensor part and built the whole hardware part of the gesture controller.

Part of the code I wrote:

        //initial position
        if((ypr[1]*180/M_PI)>-5 && (ypr[1]*180/M_PI)<5 && (ypr[2]*180/M_PI)>(-5) && (ypr[2]*180/M_PI)<5){//initial
        //middle.write(90);
        //left.write(125);
        //right.write(135);
        digitalWrite(pin5, LOW);
        digitalWrite(pin7, LOW);
        digitalWrite(pin12, LOW);
        digitalWrite(pin8, LOW);
        }  

