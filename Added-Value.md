###Gesture Sensor Part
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
           else if(((ypr[1] * 180/M_PI)<-30 && (ypr[2] * 180/M_PI)<-40)){//up&left
          //middle.write(160);
         //left.write(160);
         //right.write(160);
         digitalWrite(pin5, HIGH);
         digitalWrite(pin7, LOW);
         digitalWrite(pin12, LOW);
         digitalWrite(pin8, LOW);
       }
          else if((ypr[1] * 180/M_PI)<-30 && (ypr[2]*180/M_PI)>-5 && (ypr[2]*180/M_PI)<5){//up
        //middle.write(90);
        //left.write(160);
       //right.write(160);
       digitalWrite(pin5, LOW);
      digitalWrite(pin7, HIGH);
      digitalWrite(pin12, LOW);
      digitalWrite(pin8, LOW);
     }
       else if((ypr[1] * 180/M_PI)<-30 && (ypr[2] * 180/M_PI)>20){//up right
       //middle.write(20);
       //left.write(160);
       //right.write(160);
       digitalWrite(pin5, HIGH);
       digitalWrite(pin7, HIGH);
       digitalWrite(pin12, LOW);
       digitalWrite(pin8, LOW);
      }
       else  if((ypr[1] * 180/M_PI)>-5&&(ypr[1] * 180/M_PI)<5&&(ypr[2] * 180/M_PI)<-40){//left
       //middle.write(160);
       //left.write(125);
       //right.write(135);
       digitalWrite(pin5, LOW);
       digitalWrite(pin7, LOW);
       digitalWrite(pin12, HIGH);
       digitalWrite(pin8, LOW);
     }
       else if((ypr[1] * 180/M_PI)>-5&&(ypr[1] * 180/M_PI)<5&&(ypr[2] * 180/M_PI)>20){//right
      //middle.write(20);
      //left.write(125);
      //right.write(135);
     digitalWrite(pin5, HIGH);
     digitalWrite(pin7, LOW);
     digitalWrite(pin12, HIGH);
     digitalWrite(pin8, LOW);
     }
        else if((ypr[1] * 180/M_PI)>30 && (ypr[2] * 180/M_PI)<-40){//down&left
        //middle.write(160);
        //left.write(90);
        //right.write(115);
        digitalWrite(pin5, LOW);
        digitalWrite(pin7, HIGH);
        digitalWrite(pin12, HIGH);
        digitalWrite(pin8, LOW);
      }
        else if((ypr[1] * 180/M_PI)>30 && (ypr[2]*180/M_PI)>-5 && (ypr[2]*180/M_PI)<5){//down
         //middle.write(90);
         //left.write(90);
         //right.write(115);
         digitalWrite(pin5, HIGH);
         digitalWrite(pin7, HIGH);
         digitalWrite(pin12, HIGH);
         digitalWrite(pin8, LOW);
        }
         else if((ypr[1] * 180/M_PI)>30 && (ypr[2] * 180/M_PI)>20){//down right
        //middle.write(20);
        //left.write(90);
        //right.write(115);
         digitalWrite(pin5, LOW);
         digitalWrite(pin7, LOW);
         digitalWrite(pin12, LOW);
         digitalWrite(pin8, HIGH);}


Explanation:  Since we chose to set the robot arm in total nine moving situations, so the first task need to finish is to find the output data range of the gesture sensor MPU6050 for each situation. The sensor has total three output data ypr[0], ypr[1] and ypr[2]. Based on the different tests, we found out that two outputs ypr[1] and ypr[2] are already enough to set the condition for each moving situation. So we wrote nine if statement to explain it and convert these nine output combinations of the gesture sensor into nine different simple signals. Then we we chose the four digit binary number to represent these nine signals by choosing four arduino output pins and set low voltage as 0 and high voltage as 1. We believe this is the simplest and fastest way  to transfer these nine signals to another arduino.

###Bluetooth Transmitter Part
        a=digitalRead(pin5);
        b=digitalRead(pin7);
        c=digitalRead(pin12);
        d=digitalRead(pin8);
         if((a==0) && (b==0) && (c==0) && (d==0)){
          message=0;
        }
        else if((a==1) && (b==0) && (c==0) && (d==0)){
         message=1;
       }
       else if((a==0) && (b==1) && (c==0) && (d==0)){
         message=2;
       }
      else if((a==1) && (b==1) && (c==0) && (d==0)){
         message=3;
      }
      else if((a==0) && (b==0) && (c==1) && (d==0)){
         message=4;
      }
      else if((a==1) && (b==0) && (c==1) && (d==0)){
        message=5;
      }
      else if((a==0) && (b==1) && (c==1) && (d==0)){
        message=6;
      }
      else if((a==1) && (b==1) && (c==1) && (d==0)){
        message=7;
     }
      else if((a==0) && (b==0) && (c==0) && (d==1)){
        message=8;
     }  
       if(msgToken == 1){
          //digitalWrite(lightG,HIGH);
          sendMsg(message);
          delay(1000);
       }else{
          //digitalWrite(lightB,HIGH);
            receiveMsg();
      }

Explanation: When the second arduino received the binary signal transmitted from the previous arduino, we converted it back to the decimal number. Still , we used nine if statement and set the decimal numbers from 0 to nine to each condition combination. Finally, the statement ‘sendMsg(message)’ was used to transmit decimal signals through the bluetooth transmitter. 

###Bluetooth Receiver Part
         void receiveMsg(){  
           for(int i = 0; i < 10; i++){
           if (Serial.available() > 0) {
           // read the incoming byte:
              incomingByte = Serial.read();
             if(incomingByte == '0'){//initial
              middle1.write(90);
              left.write(125);
              right.write(135);
            }
           else if(incomingByte == '1'){//up&left
             middle1.write(160);
             left.write(160);
             right.write(160);
           }
          else if(incomingByte == '2'){//up
             middle1.write(90);
             left.write(160);
             right.write(160);
          }
         else if(incomingByte == '3'){//up right
             middle1.write(20);
             left.write(160);
             right.write(160);   
         }
            else if(incomingByte == '4'){//left
            middle1.write(160);
            left.write(125);
            right.write(135);
          }
         else if(incomingByte == '5'){//right
            middle1.write(20);
            left.write(125);
            right.write(135);
        }
         else if(incomingByte == '6'){//down&left
            middle1.write(160);
            left.write(90);
            right.write(115);
        }
         else if(incomingByte == '7'){//down
             middle1.write(90);
             left.write(90);
             right.write(115);
        }
        else if(incomingByte == '8'){//down right
             middle1.write(20);
             left.write(90);
             right.write(115);
          }
       }
    
         delay(100);
        }
      }



