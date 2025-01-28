The code for the Nano 33 BLE is provided in the [Arduino/LSM9DS1_AHRS](https://github.com/heyitsdsp/IndoorDeadReckoning/tree/main/Arduino/LSM9DS1_AHRS). In this Deep Dive, we shall understand every line of code, one by one. 

The variables that are used, have comments above them to denote which part of the program they are used in. Hence, here we begin with the setup() function directly.

# void Setup() - Run once

## Setting up the BLE of the Nano 33 BLE as a central device
```
if(!BLE.begin())
{
  Serial.println("Starting BLE Failed");
  while(1);
}

BLE.scan();
```
This code block tries to enable the BLE module of the Nano 33 BLE which has an in-built bluetooth module. This is done so that we can set up the Nano 33 BLE as a Central BLE device for the BLE based recalibration procedure (discussed later). Once the BLE module is started, a scan is also started, to search for a peripheral device that it can connect to.

## Initializing the BMX160 and performing Fast Offset Compensation
```
// Initialize the BMX sensor and perform inline calibration 
if (bmx160.begin() != true){
  Serial.println("init false");
  while(1);
}
bmx160.wakeUp();  // Enable the accelerometer and gyroscope

// Fast offset compensation (BMX160 Accelerometer and Gyroscope)
setup_FastOffsetCompensation(1, 3, 3, 1);
start_FastOffsetCompensation();
set_inlineCalibration(true);
```
This block of code starts the BMX160 sensor of the SEN0252 module using default settings and wakes up the accelerometer and gyroscope. The Fast Offset Compensation and Inline Calibration are methods that are recommended by the makers of the BMX160 - Bosch, to quickly find the offsets of the accelerometer and gyroscope and to set the offsets calculated by the sensor's in-built engine to the necessary offset registers, so that they can be directly subtracted during live streaming of the data from the sensor. 

The values of (1, 3, 3, 1) which are given to the setup_FastOffsetCompensation() function are not to be changed. These are the default values for the sensor sitting flat on the table, as shown in the circuit diagram. For any other orientation, these parameters will require changing. For this, it's recommended to view the datasheet of the BMX160 under the section Fast Offset Compensation. 

## Initializing the BMP388 and setting necessary values
```
// Initialize the BMP388 sensor and set params (According to datasheet)
bmp.begin_I2C(0x76);
bmp.setTemperatureOversampling(BMP3_OVERSAMPLING_8X);
bmp.setPressureOversampling(BMP3_OVERSAMPLING_32X);
bmp.setIIRFilterCoeff(BMP3_IIR_FILTER_COEFF_31);
bmp.setOutputDataRate(BMP3_ODR_200_HZ);
```
This block of code is taken directly from the Adafruit-BMP3xx examples and just sets up the communication between the BMP388 and the Arduino Nano 33 BLE and sets some parameters that may be tweaked for better performance. 

## Initializing the LSM9DS1 and calibrating accelerometer, magnetometer and gyroscope
```
// Initialize the LSM9DS1 sensor and perform calibration
softResetIMU();
getAccelResolution();
getGyroResolution();
getMagResolution();
selftestLSM9DS1();
accelgyrocalLSM9DS1(gyroBias, accelBias);   // Make sure the device does not move during this phase
magcalLSM9DS1(magBias);                     // Doing the 8 for local magnetic field correction
initLSM9DS1();
```
These functions set the accelerometer, gyroscope and magnetometer resolutions and enables the self-test to make sure there are no internal errors (to rule out faulty chips) and then the calibration functions are run to calculate the offsets for the LSM9DS1. These offsets are different from the offsets calculated by the Fast Offset Compensation for the BMX160. The offset values are stored in the gyroBias, accelBias and magBias arrays. These are then used to subtract the offset directly in the loop() method.

## Configuring step detection of the BMX160
```
// Configure step detection and interrupt on the BMX160
configure_stepDetection(0);     // 0-Normal Mode, 1-Sensitive Mode, 2-Robust Mode
configure_StepInterrupt();
```
The BMX160 has an internal interrupt engine and a step detection unit. The step detection unit can be configured by changing the value fed to the configure_stepDetection() function. 0 would set the step detection unit in normal mode, 1 corresponds to sensitive mode and 2 sets the unit into robust mode. All three values basically set different internal thresholds for the BMX160's step detection engine. For more details, please view the datasheet. 

Lastly, we configure the Interrupt Enginer to accept interrupts from the step detection engine. This is useful because whenever we take a step, it shows up as an interrupt, that we can read out directly from the interrupt status register of the BMX160. These functions are defined in the bmxUtils.c file and are implemented according to the workflow recommended by the datasheet. 

# void loop() - Run constantly

## Check if the BLE beacon (Nano 33 IoT) is available and find the RSSI
```
BLEDevice peripheral = BLE.available();

if(peripheral)
{
  if(peripheral.localName() == "Nano33IoT")
  {
    RSSI = peripheral.rssi();
  }
}
```
This block of code first searches for the BLE peripherals that are available. If any one of the peripherals is the Nano33IoT, which is the Broadcast Name of the Nano 33 IoT that we use as a BLE Beacon, then we simply find the RSSI and assign it to a variable. Connection is not necessary. 

## Reading the accelerometer, gyroscope and magnetometer of the LSM9DS1
```
if (readByte(LSM9DS1XG_ADDRESS, LSM9DS1XG_STATUS_REG) & 0x01) {  // check if new accel data is ready  
  readAccelData(accelCount);  // Read the x/y/z adc values

  // Now we'll calculate the accleration value into actual g's
  ax = (float)accelCount[0]*aRes - accelBias[0];  // get actual g value, this depends on scale being set
  ay = (float)accelCount[1]*aRes - accelBias[1];   
  az = (float)accelCount[2]*aRes - accelBias[2]; 
} 

if (readByte(LSM9DS1XG_ADDRESS, LSM9DS1XG_STATUS_REG) & 0x02) {  // check if new gyro data is ready  
  readGyroData(gyroCount);  // Read the x/y/z adc values

  // Calculate the gyro value into actual degrees per second
  gx = (float)gyroCount[0]*gRes - gyroBias[0];  // get actual gyro value, this depends on scale being set
  gy = (float)gyroCount[1]*gRes - gyroBias[1];  
  gz = (float)gyroCount[2]*gRes - gyroBias[2];   
}

if (readByte(LSM9DS1M_ADDRESS, LSM9DS1M_STATUS_REG_M) & 0x08) {  // check if new mag data is ready  
  readMagData(magCount);  // Read the x/y/z adc values

  // Calculate the magnetometer values in milliGauss
  // Include factory calibration per data sheet and user environmental corrections
  mx = (float)magCount[0]*mRes - magBias[0];  // get actual magnetometer value, this depends on scale being set
  my = (float)magCount[1]*mRes - magBias[1];  
  mz = (float)magCount[2]*mRes - magBias[2];   
}
```
This block of code reads the accelerometer, gyroscope and magnetometer of the LSM9DS1 by reading the Output Data Registers. Finally, we subtract the biases we obtained during our calibration procedure, to get correct values from the sensors. Better calibration sequences can also be done to improve the accuracy even further. However, this works well for our setup. 

## Orientation estimation using Madgwick filter
```
Now = micros();
deltat = ((Now - lastUpdate)/1000000.0f); // set integration time by time elapsed since last filter update
lastUpdate = Now;

sum += deltat; // sum for averaging filter update rate
sumCount++;

MadgwickQuaternionUpdate(ax, ay, az, gx*PI/180.0f, gy*PI/180.0f, gz*PI/180.0f, -mx, my, mz);

delt_t = millis() - count;
```
This block of code is used for the Madgwick filter's integration. The Madgwick Filter uses a quaternion rather than Euler angles to denote orientation. Using this we automatically perform tilt compensation as quaternions are by default, tilt compensated. What's also important to note is that the x axis value for the magnetometer is used as -mx here because of how the LSM9DS1 orients its magnetometer with respect to the the accelerometer and gyroscope. This is denoted in the datasheet for the LSM9DS1. 

## Estimating real world orientation from quaternion 
```
yaw   = atan2(2.0f * (q[1] * q[2] + q[0] * q[3]), q[0] * q[0] + q[1] * q[1] - q[2] * q[2] - q[3] * q[3]);   
pitch = -asin(2.0f * (q[1] * q[3] - q[0] * q[2]));
roll  = atan2(2.0f * (q[0] * q[1] + q[2] * q[3]), q[0] * q[0] - q[1] * q[1] - q[2] * q[2] + q[3] * q[3]);
pitch *= 180.0f / PI;
yaw   *= 180.0f / PI; 
yaw   -= 2.96f; // Declination at Aachen
roll  *= 180.0f / PI;
// Convert yaw to normal compass degrees   
if (yaw < 0) yaw += 360.0;
if (yaw >= 360.0) yaw -= 360.0;
```
This block of code converts the quaternion to yaw, pitch and roll because we can easily visualize these and these are useful for our visualization environment. The roll and pitch are not really necessary, since we only use the yaw angle primarily to determine which direction we are looking at. 

## Low-pass filtering the z-axis acceleration of the LSM9DS1
```
if(timer)
{
  Accz = filter(az);
}
```
We filter the z axis acceleration of the LSM9DS1 using a low-pass butterworth filter of 4th order with a cut off frequency of 19Hz. This works well to isolate steps. We use this in the inverted pendulum model of the human body to compute the step length using the Weinberg step length estimation function. The formula for this is provided below. 

<math xmlns="http://www.w3.org/1998/Math/MathML" id="mm1" display="block" overflow="linebreak">
  <mrow>
    <msub>
      <mi>L</mi>
      <mn>1</mn>
    </msub>
    <mo>&#x2248;</mo>
    <mrow>
      <msub>
        <mi>K</mi>
        <mn>1</mn>
      </msub>
      <mo>&#xD7;</mo>
      <mroot>
        <mrow>
          <msub>
            <mi>A</mi>
            <mrow>
              <mi>m</mi>
              <mo>&#x2062;</mo>
              <mi>a</mi>
              <mo>&#x2062;</mo>
              <mi>x</mi>
            </mrow>
          </msub>
          <mo>-</mo>
          <msub>
            <mi>A</mi>
            <mrow>
              <mi>m</mi>
              <mo>&#x2062;</mo>
              <mi>i</mi>
              <mo>&#x2062;</mo>
              <mi>n</mi>
            </mrow>
          </msub>
        </mrow>
        <mn>4</mn>
      </mroot>
    </mrow>
  </mrow>
</math>

## Finding the maximum and minimum z-axis accelerations
```
// Finding local maxima and minima of the vertical acceleration for step-length estimation
// Set thresholds according to person's build
if(Accz > threshold_max)
{
  if(Accz >= maxima)
  {
    maxima = Accz;
  }
  else
  {
    local_maxima = maxima;
    maxima = 1.0f;
  }
}

if(Accz < threshold_min)
{
  if(Accz <= minima)
  {
    minima = Accz;
  }
  else
  {
    local_minima = minima;
    minima = 1.5f;
  }
}
```
This is a simple routine that allows us to find the peaks and troughs of the filtered z-axis acceleration. We feed these inputs into the Weinberg function later on to estimate the step length for a step that has taken place. 

## Detecting steps using the BMX160
```
currentStepTime = millis();

// Check for step (debouncing - wait after first step detected for 62 ms and discard the step detector output)
if((display_InterruptStatus() & 0x01 == 0x01) && (currentStepTime - previousStepTime > debounceInterval))
{
  previousStepTime = currentStepTime;

  step = true;
  steplength = CalculateStepLength();
}
else
{
  step = false;
}
```
This code block reads the Interrupt Status register of the BMX160 over I2C and if a step-detection interrupt is seen, we set step = true and calculate step length for that particular step using the local_maxima and local_minima we calculated in the previous routine. The important thing here is that the Interrupt Status register stays at its state (after detecting a step interrupt) for a considerable amount of time. As a result, lots of steps are considered instead of just one step. For this we use a simple debouncing approach, wherein we only read the register once and not again within a time interval of 60 ms. This prevents false steps from being captured. 

## Reading the air pressure using the BMP388
```
// Poll this once every 1 seconds to avoid blocking for the yaw algorithm
unsigned long currentMillis = millis();

if(currentMillis - previousMillis >= interval)
{
  previousMillis = currentMillis;

  airPressure = bmp.readPressure();
}
```
The function to read the pressure operates a little slowly. It is best to read it every one second to avoid drift issues in the yaw algorithm, which also depends on time based integration to find the correct quaternion. This block of code simply reads the air pressure using the BMP388 every 1 second. 

## Whenever we have a step, we send data over the COM port to the Visualization tool
```
if(step)
{ Serial.print(step); Serial.print(", ");
  Serial.print(radians(yaw));  Serial.print(", ");
  Serial.print(steplength); Serial.print(", ");
  Serial.print(airPressure); Serial.print(", ");
  Serial.println(RSSI);
} 
```
We send the data over the COM port only if a step is taken because if we flood the COM port with data, then there are buffer issues on the Visualization tool which leads to incredibly laggy performance and incorrect behaviour on the software side. This is a slower, but more robust method to send the data. 

## Stop and restart the BLE Scan method
```
// Stop and reinitate scan to restart communication when in vicinity of Peripheral
BLE.stopScan();
BLE.scan();
```
The BLE.scan() malfunctions once connection is lost. If it is only called once in the void setup() function, then if a connection with the Nano 33 IoT is lost, then it is hard to find the peripheral again. Stopping and starting the scan forcibly prevents this issue and ensures that communication between the BLE Beacon and the device begins once again when they are near each other. 