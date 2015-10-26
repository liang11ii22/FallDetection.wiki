https://github.com/liang11ii22/FallDetection/blob/master/Arduino/FallDetectionArduino/FallDetectionArduino.ino

>  
>         }
>         
>         acceler = sqrt( sq(imu->getAccel().x()) + sq(imu->getAccel().y()) + sq(imu->getAccel().z())) - gravity;
>         gyrosco = sqrt( sq(imu->getGyro().x() * RTMATH_RAD_TO_DEGREE) + sq(imu->getGyro().y() *     RTMATH_RAD_TO_DEGREE) + sq(imu->getGyro().z()) * RTMATH_RAD_TO_DEGREE);
>         
>         if ((acceler >= acceFT) && (gyrosco >= gyroFT)){
>           alarmFlag = true;
>         }
>                 
>         if ((now - lastDisplay) >= DISPLAY_INTERVAL) {
>             lastDisplay = now;
>             
>             if (alarmFlag == true){
>               mySerial.println("#111#");
>               delay(500);
>               
>               for (int j = 0; j<50; j ++){
>                 whatPose = whatPose + fusion.getFusionPose().y() * RTMATH_RAD_TO_DEGREE;
> 
>               //                mySerial.print("Pose Value: ");
>               //                mySerial.println(whatPose);
>               }
>               whatPose = whatPose / 50;
>              //              mySerial.print("Pose Value Final: ");
>              //              mySerial.println(whatPose);
>               
>               if ( -50 < whatPose && whatPose< 60 ){
>                 mySerial.println("#000#");
>               }
>               else if ( -90 <= whatPose && whatPose <= -50 ){
>                 mySerial.println("#001#");
>               }
>               else if ( 60 <= whatPose && whatPose <= 90 ){         
>                mySerial.println("#010#");
>              }
>              mySerial.println("");
>              whatPose = 0.0;
>              alarmFlag = false;
>             }

What above is the core part of the algorithm.
Principle:

1.  Six motion status  signals would be captured first from the 9 DOF IMU sensor: Acceleration on axis X, Y, Z; Angular rate on axsis X, Y, Z. The functions convert the electricity value into readable phisical one with the unit of g (9.8 m^2/s) and °/s (degree/s).

2.  Parameters, LFT(Lower fall threshold) and UFT(Upper fall threshold), are determined according to exsisting research and our experiment. It defines the range of a (acceleration) and ɷ (angular rate) in activities of daily living (ADL) such as stand,sit,run,lie and walk.  

3.  The module of acceleration ( Acc=√ ((Ax^2）+（Ay^2)+(Az^2)) ) is calculated in the current time. If the value is below UFT_Acc, then it is judged as a ADL the processing would go to the next time point and do the same loop; if the accelration is over UFT_Acc, angular rate ( ɷ=√((ɷx^2)+(ɷy^2)+(ɷz^2)) ) is calculated for further judgement. Only if both two values are over UFTs respectively, the system would take it as a happening fall. Then the basic current body gestures (forward fall, side fall or back fall) are calculated with the sensor's gesture value (yaw, pitch and roll).

4.  Once a fall is detected. A certain code, which indicates the fall and fall position, is transmitted to the Fall Detection App on mobile phone through Arduino board and bluetooth module. The fall alarm (a real alarm which makes loud noise) would be triggered on the phone and send messages to medical help and relatives. The contact information should be stored in the App in advance.

5.  In case there is a false detection or the situation is not so emergent, the alarm on mobile could be cancelled manually with a tap on the screen.