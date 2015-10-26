>         
>         }
>         
>         acceler = sqrt( sq(imu->getAccel().x()) + sq(imu->getAccel().y()) + sq(imu->getAccel().z())) - gravity;
>         gyrosco = sqrt( sq(imu->getGyro().x() * RTMATH_RAD_TO_DEGREE) + sq(imu->getGyro().y() * RTMATH_RAD_TO_DEGREE) + sq(imu->getGyro().z()) * RTMATH_RAD_TO_DEGREE);
>         
>         if ((acceler >= acceFT) && (gyrosco >= gyroFT)){
>           mySerial.println("#111#");
>           
>           
>         }

What above is the core part of the algorithm.The principle of this is that we sum up the acceleration and angular acceleration in x,y and z axis,if they both greater than the threshold value,then alarm.
The threshold value was calculated after many times experiment including 5 postures:stand,sit,run,lie and walk.