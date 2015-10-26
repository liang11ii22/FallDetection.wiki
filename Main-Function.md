## **Main Function**

* **Fall Detection**

The fall detection is used to monitor the elderly for possible falls, so that they get timely help at all times. It is used to detect and alert the caretakers around the area in which the fall occurred. Users shall input emergency phone number and personal information, and then click button to monitor. When a fall happens, the app will receive a message of "#111#" via Bluetooth sent by sensor-integrated arduino which includes accelerometer and gyroscope that can be used as angle and position monitors and send a alarm message to emergency phone. After that, the app will raise an alarm calling people's attention and forward to a interface with a 60 sec countdown click. If user click cancel button, the app will send a message of "everything is fine" to the phone.

 * **Location Tracking**

The Location module is base on google map API. It is used to automatically identify and track the location of users in real time, usually within a building or other contained area. When the old get lost or something, they could find their current location which is marked on google map.

>  
>      /**
>      * Button to get current Location. This demonstrates how to get the current Location as required
>      * without needing to register a LocationListener.
>      */
>     public void showMyLocation(View view) {
>         if (mGoogleApiClient.isConnected()) {
>             String msg = "Location = "
>                     + LocationServices.FusedLocationApi.getLastLocation(mGoogleApiClient);

>             }else{
>             Toast.makeText(getApplicationContext(), "no gps", Toast.LENGTH_SHORT).show();
>         }
>     }

>     @Override
>     public void onLocationChanged(Location location) {
>         PendingResult<PlaceLikelihoodBuffer> result = Places.PlaceDetectionApi
>                 .getCurrentPlace(mGoogleApiClient, null);

>         result.setResultCallback(new ResultCallback<PlaceLikelihoodBuffer>() {
>             @Override
>             public void onResult(PlaceLikelihoodBuffer likelyPlaces) {
>                 for (PlaceLikelihood placeLikelihood : likelyPlaces) {
>                     if(placeLikelihood.getLikelihood() > tmp){
>                         data.store(placeLikelihood.getPlace().getName().toString());
>                         tmp = placeLikelihood.getLikelihood();
>                     }
>                 }
>                 likelyPlaces.release();

>             }

* **Alarming**

This module provide SMS for maintaining communication between the personal caretaker or the family member and the elderly. The received message contains emergency alert, personal information (e.g. name, age, gender) and current location. Thus, when a caretaker or family member gets an alert message, he or she can find the location as soon as possible. 

>         
>             /**
>      * The Handler that gets information back from the BluetoothArduinoService
>      */
>     private final Handler mHandler = new Handler() {
>         @Override
>         public void handleMessage(Message msg) {
>             FragmentActivity activity = getActivity();
>             switch (msg.what) {
>                 case Constants.MESSAGE_STATE_CHANGE:
>                     switch (msg.arg1) {
>                         case BluetoothArduinoService.STATE_CONNECTED:
>                             setStatus(getString(R.string.title_connected_to, mConnectedDeviceName));
>                             mConversationArrayAdapter.clear();
>                             break;
>                         case BluetoothArduinoService.STATE_CONNECTING:
>                             setStatus(R.string.title_connecting);
>                             break;
>                         case BluetoothArduinoService.STATE_LISTEN:
>                         case BluetoothArduinoService.STATE_NONE:
>                             setStatus(R.string.title_not_connected);
>                             break;
>                     }
>                     break;
>                 case Constants.MESSAGE_WRITE:
>                     byte[] writeBuf = (byte[]) msg.obj;
>                     // construct a string from the buffer
>                     String writeMessage = new String(writeBuf);
>                     mConversationArrayAdapter.add("Android:  " + writeMessage);
>                     break;
>                 case Constants.MESSAGE_READ:
>                     String readBuf = (String) msg.obj;
>                     // construct a string from the valid bytes in the buffer
> 
>                     //String readMessage = new String(readBuf, 0, msg.arg1);

>                     mConversationArrayAdapter.add(mConnectedDeviceName + ":  " + readBuf);

>                     if(readBuf.equals("#111#")){
>                         DataStoreUtils info = new DataStoreUtils(getActivity());
>                         LocationStorUtils location = new LocationStorUtils(getActivity());

>                         String phone_number = info.getPhone();
> 					    List<String> content = info.getAll();
> 					    StringBuffer sms_content = new StringBuffer("HELP:"+"\n");
>                         sms_content.append("Name Age Height Weight Sex"+"\n");
> 					    for (int i = 0; i < content.size(); i++) {
> 						    sms_content.append(content.get(i)).append(" ");
> 					    }
>                         sms_content.append("Location:" + location.getAddress());
> 					    SmsManager smsManager = SmsManager.getDefault();
> 					    if (sms_content.length() > 70) {
> 							List<String> contents = smsManager.divideMessage(sms_content.toString());
> 							for (String sms : contents) {
> 								smsManager.sendTextMessage(phone_number, null, sms, null, null);
> 							}
> 					    } else {
> 							smsManager.sendTextMessage(phone_number, null, sms_content.toString(), null, null);
> 					    }
>                         Intent intent = new Intent(getActivity().getApplicationContext(), AlarmActivity.class);
>                         startActivity(intent);
>                     }
>                     break;
>                 case Constants.MESSAGE_READ_RAW:
>                         byte[] rawMessage = (byte[]) msg.obj;
>                     mConversationArrayAdapter.add(mConnectedDeviceName + ":  " + rawMessage);
>                     break;
>                 case Constants.MESSAGE_DEVICE_NAME:
>                     // save the connected device's name
>                     mConnectedDeviceName = msg.getData().getString(Constants.DEVICE_NAME);
>                     if (null != activity) {
>                         Toast.makeText(activity, "Connected to "
>                                 + mConnectedDeviceName, Toast.LENGTH_SHORT).show();
>                     }
>                     break;
>                 case Constants.MESSAGE_TOAST:
>                     if (null != activity) {
>                         Toast.makeText(activity, msg.getData().getString(Constants.TOAST),
>                                 Toast.LENGTH_SHORT).show();
>                     }
>                     break;
>             }
>         }
>     };

 * **Bluetooth Communication**

The Arduino BT part is a microcontroller board originally was based on the duinotech BT board v2.0. It supports wireless serial communication over bluetooth between Arduino part and smartphone.