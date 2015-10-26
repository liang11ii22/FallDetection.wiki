https://github.com/liang11ii22/FallDetection/blob/master/Arduino/FallDetectionArduino/FallDetectionArduino.ino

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

What above is the core part of the algorithm.
Principle:
1. Six motion status  signals would be captured first from the 9 DOF IMU sensor: Acceleration on axis X, Y, Z; Angular velocity on axsis X, Y, Z. The functions convert the electricity value into readable phisical one with the unit of g (9.8 m^2/s) and ° (degree).
2.fafdafafadf


Acc=√ ((Ax^2）+（Ay^2)+(Az^2)),WhereAx,Ay and Az is the acceleration (g) in the x, y, z axes,respectively.
ɷ=√((ɷx^2)+(ɷy^2)+(ɷz^2)),Whereɷx,ɷy and ɷz is the acceleration (g) in the x, y, z axes, respectively.
We determine the LFT(Lower fall threshold) and UFT(Upper fall threshold) for both the acceleration and angular velocity based on the collected data.Secondly, we calculate the acceleration vector and compare it to the LFT. Finally, at the instant when the acceleration vector falls below the LFT threshold, we compare the next 0.5s of data to the UFT for both the acceleration and angular velocity vector. The 0.5s is assumed to be the fall duration. If both the acceleration vector and the angular velocity vector are above the UFT, then fall is detected.   
The threshold value was calculated after many times experiment including 5 postures:stand,sit,run,lie and walk.