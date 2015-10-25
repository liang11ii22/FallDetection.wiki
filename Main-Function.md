## **Main Function**

* **Fall Detection**

The fall detection is used to monitor the elderly for possible falls, so that they get timely help at all times. It is used to detect and alert the caretakers around the area in which the fall occurred. Users shall input emergency phone number and personal information, and then click button to monitor. When a fall happens, the app will receive a message of "#111#" via Bluetooth sent by sensor-integrated arduino which includes accelerometer and gyroscope that can be used as angle and position monitors and send a alarm message to emergency phone. After that, the app will raise an alarm calling people's attention and forward to a interface with a 60 sec countdown click. If user click cancel button, the app will send a message of "everything is fine" to the phone.

 * **Location Tracking**

The Location module is base on google map API. It is used to automatically identify and track the location of users in real time, usually within a building or other contained area. When the old get lost or something, they could find their current location which is marked on google map.

* **Alarming**

This module provide SMS for maintaining communication between the personal caretaker or the family member and the elderly. The received message contains emergency alert, personal information (e.g. name, age, gender) and current location. Thus, when a caretaker or family member gets an alert message, he or she can find the location as soon as possible. 

 * **Bluetooth Communication**

The Arduino BT part is a microcontroller board originally was based on the duinotech BT board v2.0. It supports wireless serial communication over bluetooth between Arduino part and smartphone.