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
>          // Initialize the buffer for outgoing messages
>         mOutStringBuffer = new StringBuffer("");
>     }

>     /**
>      * Makes this device discoverable.
>      */
>     private void ensureDiscoverable() {
>         if (mBluetoothAdapter.getScanMode() !=
>                 BluetoothAdapter.SCAN_MODE_CONNECTABLE_DISCOVERABLE) {
>             Intent discoverableIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_DISCOVERABLE);
>             discoverableIntent.putExtra(BluetoothAdapter.EXTRA_DISCOVERABLE_DURATION, 300);
>             startActivity(discoverableIntent);
>         }
>     }

>     /**
>      * Sends a message.
>      *
>      * @param message A string of text to send.
>      */
>     private void sendMessage(String message) {
>         // Check that we're actually connected before trying anything
>         if (mService.getState() != BluetoothArduinoService.STATE_CONNECTED) {
>             Toast.makeText(getActivity(), R.string.not_connected, Toast.LENGTH_SHORT).show();
>             return;
>         }


 * **Bluetooth Communication**

The Arduino BT part is a microcontroller board originally was based on the duinotech BT board v2.0. It supports wireless serial communication over bluetooth between Arduino part and smartphone.