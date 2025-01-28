The code for the Nano 33 BLE is provided in the [Arduino/LSM9DS1_AHRS](https://github.com/heyitsdsp/IndoorDeadReckoning/tree/main/Arduino/LSM9DS1_AHRS). In this Deep Dive, we shall understand every line of code, one by one. 

The variables that are used, have comments above them to denote which part of the program they are used in. Hence, here we begin with the setup() function directly. 

### Setting up the BLE of the Nano 33 BLE as a central device
```
if(!BLE.begin())
{
  Serial.println("Starting BLE Failed");
  while(1);
}

BLE.scan();
```
This code block tries to enable the BLE module of the Nano 33 BLE which has an in-built bluetooth module. This is done so that we can set up the Nano 33 BLE as a Central BLE device for the BLE based recalibration procedure (discussed later)

