## **Template**
This simple sample shows that Fall Detection collects the angular parameter and the acceleration from gyroscope and accelerometer.
> 
>             if ((now - lastDisplay) >= DISPLAY_INTERVAL) {
>             lastDisplay = now;
>             
>             mySerial.print(">>GyroX :"); mySerial.println(imu->getGyro().x() * RTMATH_RAD_TO_DEGREE);
>             mySerial.print(">>GyroY :"); mySerial.println(imu->getGyro().y() * RTMATH_RAD_TO_DEGREE);
>             mySerial.print(">>GyroZ :"); mySerial.println(imu->getGyro().z() * RTMATH_RAD_TO_DEGREE);
>             
>             mySerial.print(">>AccelX:"); mySerial.println(imu->getAccel().x() * RTMATH_RAD_TO_DEGREE);
>             mySerial.print(">>AccelY:"); mySerial.println(imu->getAccel().y() * RTMATH_RAD_TO_DEGREE);
>             mySerial.print(">>AccelZ:"); mySerial.println(imu->getAccel().z() * RTMATH_RAD_TO_DEGREE);