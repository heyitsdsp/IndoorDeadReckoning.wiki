## Visualization

The Visualization script is a script written in Python but using a different software called Processing which is designed specifically to create graphical user interfaces. You will find the code at [Visualization](!https://github.com/heyitsdsp/IndoorDeadReckoning/blob/main/Visualization/Visualization.pde). This is the main script that you need to run. However, many helpful functions and options for the program are provided in other files. 

We shall now run through the other files one by one to explore their options

# ControlVars.pde
In the [ControlVars](!https://github.com/heyitsdsp/IndoorDeadReckoning/blob/main/Visualization/ControlVars.pde) program, you shall find several options as shown below
```
// These variables are used to control some additional functionality

// Setting EnableTestMode to true will enable test mode - control GUI pointer without a device
boolean EnableTestMode = false;

// Setting ShowCorrectionZones to true will show you the zones implemented for error correction
boolean ShowCorrectionZones = false;

// Setting ShowWalls to true will show you all the implemented walls in the map
boolean ShowWalls = false;
```
Enabling Test Mode removes the dependency of the program from the device. If you do not have a device, then it is recommended to enable this mode. Otherwise the program crashes. In test mode you can choose your initial location, and you can walk using the spacebar. The yaw/heading angle is adjusted by using pressing the "A" and "D" keys on the keyboard. To test the RSSI functionality, press "R" on your keyboard (note that this can only be done once per program run).

Showing Correction Zones shows you the broad zones where correction has been implemented. If the device is within a region and it experiences a false positive (wherein a person has walked into a room on the GUI side but not in real life), then the marker on the GUI is moved to the center of the correction zone. This naive approach works well for the test case we used. 

Setting ShowWalls to true will let you see the implementation of walls in the map. These walls are defined as coordinates in the [walls.txt](!https://github.com/heyitsdsp/IndoorDeadReckoning/blob/main/Visualization/walls.txt) file and more coordinates can be added or subtracted as needed. A Hashmap using these wall coordinates is created that allows for fast collision detection without lag in the GUI. 

# Vars.pde
This file contains all the variables and their initial values (if chosen) that are used in the final application

# HelperFns.pde
The [HelperFns.pde](!https://github.com/heyitsdsp/IndoorDeadReckoning/blob/main/Visualization/HelperFns.pde) file contains all the Helper Functions necessary for the Visualization program to run. Since this has a lot of functions essential to the main program, we will go through each function one by one.

## Drawing the floorplan in every frame
```
/* The following function displays the FloorPlan with the grid 
   
   1. drawFloorPlan(grid = true) */

void drawFloorPlan(boolean grid) 
{
  // Draw the floorplan 
  image(img, 0, 0, width/1.02, height/1.3);
  
  if(grid)
  {
    // Overlay the grid on top of the floorplan
      for (int i = 0; i < cols; i++) {
      for (int j = 0; j < rows; j++) {
        int x = i * cellSize;
        int y = j * cellSize; 
      
        // Draw grid squares
        noFill();  // No fill color
        stroke(0, 30);  // Light grid lines
        rect(x, y, cellSize, cellSize);  // Draw the square
      }
    }
  }
  
}
```
This function is used to draw the FloorPlan given by the photograph of the Helmholtz_FloorPlan.png
The image is drawn and then an overlay of a grid is done on the basis of the cell size and the start point and the end point.

## Updating Floor number in the GUI
```
/* The following function handles the floor depending on the altitude
   
   1. int FloorHandler() */
   
int FloorHandler()
{

  float difPres = abs( int(pressure - groundPress) );
  
  if(difPres >= 20 && difPres < 65) 
  {
    return 1;
  }
  
  else if(difPres >= 65 && difPres < 110)
  {
    return 2;
  }
  
  else
  {
    return 0;
  }
     
}
```
This function evaluates the floor on the basis of the pressure and the ground pressure that is calculated when the programme runs for the first time. This is performed because if we use the actual height value then the programme sometimes fails to respond. If we use the pressure values we can always be sure that the ground pressure value is calibrated every single time we run the programme.

## Obtain current mouse location in terms of coordinates of our grid (x, y)
```
// Display the grid square that the mouse is currently located in

void getCurrentMouseLocation()
{
  //println( (int(mouseX/cellSize)), (int(mouseY/cellSize)));
  gridx = (int(mouseX/cellSize));
  gridy = (int(mouseY/cellSize));
}
```
This function helps you to get the current mouse location on the serial monitor. If this function is run then on the serial monitor the coordinates X and Y is shown.

## Calculation of probabilities
```
void calculateProbabilities(float yawAngle, float sigma, float sigmaDistance, int startx, int starty, int gridsize)
{  
  for(int x = startx - gridsize/2, i=0; x < startx + gridsize/2; x++, i++)
  {
    for(int y = starty - gridsize/2, j=0; y < starty + gridsize/2; y++, j++)
    {
      
      float dx = x - startx;  // Horizontal offset
      float dy = y - starty;  // Vertical offset
      float distance = sqrt(dx*dx + dy*dy);  // Calculate euclidian distance
      
      float angle = atan2(dy, dx);  // Angle of cell relative to the center (current position)
      
      float angleDiff = normalizeAngle(angle - yawAngle);  // wrap to [0, 2pi] 
      
      float distanceProb = exp(-sq(distance) / (2 * sq(sigmaDistance)));  // Distance decay
      
      if(abs(angleDiff) > 3*sigma)
      {
        probabilities[i][j] = 0;
      }
      else
      {
        // Assign gaussian probability based on angular difference
        // The weights are empirically determined. Gaussian probability should have lower priority than distance
        probabilities[i][j] = 0.25*gaussian(angleDiff, sigma) + 0.75*distanceProb;  
      }
      
      applyWallBlocking(startx, starty, gridsize);
      
      probabilities[5][5] = 0;

    }
  }
}

float gaussian(float x, float sigma)
{
  return (1.0 / (sigma * sqrt(TWO_PI))) * exp(-0.5 * sq(x / sigma));
}

// Ensure probabilities sum up to 1
void normalizeProbabilities(int startx, int starty, int gridsize)
{
  float sum = 0;
  for (int x = startx - gridsize/2, i = 0; x < startx + gridsize/2; x++, i++) {
    for (int y = starty - gridsize/2, j = 0; y < starty + gridsize/2; y++, j++) {
      sum += probabilities[i][j];
    }
  }
  for (int x = startx - gridsize/2, i=0; x < startx + gridsize/2; x++, i++) {
    for (int y = starty - gridsize/2, j=0; y < starty + gridsize/2; y++, j++) {
      probabilities[i][j] /= sum;
    }
  }
}
```
These three functions help you to calculate the probabilities for the position that you are currently at. The first function helps you to calculate the probabilities it sets up a Gaussian probability distribution on the basis of the your angle as the mean and the real-world fluctuations of the yaw as the standard deviation. It also sets up an exponential distribution on the basis of a 10 square distance from your current location and this exponential distribution decays exponentially. The way the priorities are merged together is in a weighted arrangement and these weights can be adjusted to suit your application requirements.

The second function just provides you with the Gaussian probability of looking at a particular direction in the real world.

The third function is used to randomise all the probabilities assigned to the 10 by 10 grid that is created around the person to sum up to one. If these probabilities do not sum up to one then it is mathematically inaccurate.

## Drawing the probabilities on the GUI as a red shade with varying darkness according to the probability assigned
```
void drawProbabilities(int startx, int starty, int gridsize, boolean drawAllowed) {
  
  if(drawAllowed)
  {
    for (int x = startx - gridsize/2, i=0; x < startx + gridsize/2; x++, i++) {
    for (int y = starty - gridsize/2, j=0; y < starty + gridsize/2; y++, j++) {
      float intensity = map(probabilities[i][j], 0, 1, 0, 1200);
     
      noStroke();
      fill(255, 0, 0, intensity);
      rect(x * cellSize, y * cellSize, cellSize, cellSize);
      }
    }
  }
}
```

This function draws the probabilities for the 10 by 10 grid that the person is located in and it gives every probability square a red colour with a particular shade that depends on the probability value that is assigned to that square if the probability is less than the shade of red is a lighter shade and if the probability is a high value then the shade of red is darker red.

## Wrapping the angle between 0 and 2PI
```
float normalizeAngle(float angle) {
  
  angle = angle + PI/2 - PI/9;    // Aligning magnetic fields to the Map in the special case of Helmholtz 
  
  while (angle > PI) angle -= TWO_PI;
  while (angle < -PI) angle += TWO_PI;
  return angle;
}
```
This function allows you to normalise the angle to rapid between zero and 2 pi the additional factor of PI/9 which is used here is to align the magnetic fields to the map in our case this will vary if you use the device in a different location and we recommend you to try out different values to see which one works best for you. Using this particular factor we could essentialy mention that magnetic North was present on the top of the map in our case.

## Setting probabilities at walls and behind walls to zero
```
// Use Bresenham's algorithm to check if the ray passes through any wall squares
boolean isBlocked(int startx, int starty, int targetX, int targetY) {
  int dx = abs(targetX - startx);
  int dy = abs(targetY - starty);
  int sx = (startx < targetX) ? 1 : -1;
  int sy = (starty < targetY) ? 1 : -1;

  int err = dx - dy;

  int x = startx;
  int y = starty;

  while (true) {
    // Check if current square is a wall
    if (walls.containsKey(x + "," + y)) {
      return true; // Ray is blocked
    }

    // Reached the target square
    if (x == targetX && y == targetY) {
      break;
    }

    int e2 = 2 * err;

    if (e2 > -dy) {
      err -= dy;
      x += sx;
    }

    if (e2 < dx) {
      err += dx;
      y += sy;
    }
  }

  return false; // No wall blocks the ray
}

void applyWallBlocking(int startx, int starty, int gridSize) {
  for (int x = startx - gridSize / 2, i = 0; x < startx + gridSize / 2; x++, i++) {
    for (int y = starty - gridSize / 2, j = 0; y < starty + gridSize / 2; y++, j++) {

      if (probabilities[i][j] > 0) {
        if (isBlocked(startx, starty, x, y)) {
          probabilities[i][j] = 0;
        }
      }
      
    }
  }
}

void updateProbabilitiesForWalls(float[][] probabilities, HashMap<String, Boolean> walls) {
  for (int x = 0; x < probabilities.length; x++) {
    for (int y = 0; y < probabilities[0].length; y++) {
      // Check if the current square is a wall
      String key = x + "," + y;
      if (walls.containsKey(key)) {
        probabilities[x][y] = 0; // Set probability to 0 for walls
      }
    }
  }
}

```
The first function utilises Bressenham's algorithm to find out if a ray that begins from the person's location outwards in any direction in the 10 by 10 grid is blocked by a wall or not. If it is blocked by a wall then the probability at that particular location for that particular grid square is given as zero. Since this is performed for every grid square in the 10 by 10 grid, you can visualise this as a ray being drawn from the person's current location to every single grid square which is present in the 10 by 10 grid. When this happens, if the ray is hit by a wall which is given by the hash map (Contains.key) then the probability of that particular grid square is set to zero. Thus probabilities for walls and priorities for the squares behind a wall are set to zero.

The second function just takes in your start point coordinates and the cell size and basically uses the Bresenham's algorithm as provided by the isBlocked function to set the necessary probabilities of the grid square to zero.

The third function just updates all the probabilities for walls as 0. This is performed so that the walls do not interfere with the algorithm that calculates the probabilities for the 10 by 10 grid. Furthermore the walls are locations where the person can definitely not move into.

## Taking steps in the GUI
```
// Step algorithm (probabilities is the 10x10 mini-grid and the goal of the function is to find the highest probability square inside the step radius)

PVector findHighestProbabilityInCircle(float[][] probabilities, int centerX, int centerY, float stepLength, int gridSize) {
  float squareSize = 10.0 / 17.0; // Real-world meters per square
  int maxRadius = ceil(stepLength / squareSize); // Convert step length to grid radius

  float maxProbability = -1; // Start with an invalid probability
  PVector bestSquare = new PVector(centerX, centerY); // Default to the current position

  // Iterate over all squares in a circular range
  for (int dx = -maxRadius; dx <= maxRadius; dx++) {
    for (int dy = -maxRadius; dy <= maxRadius; dy++) {
      int x = centerX + dx;
      int y = centerY + dy;

      // Check if (x, y) is within the grid bounds
      int localX = dx + gridSize / 2;
      int localY = dy + gridSize / 2;
      
      
      if (localX >= 0 && localX < probabilities.length && localY >= 0 && localY < probabilities[0].length) {
        // Check if (x, y) lies within the circular radius
        float distance = sqrt(dx * dx + dy * dy);
        if (distance <= maxRadius) {
          // Compare probabilities to find the highest
          if (probabilities[localX][localY] > maxProbability) {
            maxProbability = probabilities[localX][localY];
            bestSquare.set(x, y); // Update the best square
          }
        }
      }
    }
  }

  return bestSquare; // Return the best square
}

void updatePositionWithProbabilities(float[][] probabilities, int centerX, int centerY, float stepLength) {
  
  PVector bestSquare = findHighestProbabilityInCircle(probabilities, centerX, centerY, stepLength, gridsize);
  
  currentX = int(bestSquare.x);
  currentY = int(bestSquare.y);
}
```
In the first function we basically find the next grid square that should be moved into on the basis of the real world step length. For this purpose the step length is taken from the device itself and a circle with its radius as the step length is drawn around the pointer in the GUI and in this circle, the square with the highest probability is moved into. So basically, there is a bigger 10 by 10 grid and a smaller circle provided by the step length and this smaller circle is the region of interest that the person can move around in and in this region of interest the square with the highest probability is the square that the person has definitely moved into. 

## Current position of the pointer
```
void drawCurrentPosition(int currentX, int currentY, int cellSize, boolean drawAllowed)
{ 
  if(drawAllowed)
  {
    fill(0, 0, 0);
    noStroke();
    rect(currentX * cellSize, currentY * cellSize, cellSize, cellSize);
  }
}
```
This function draws the correct position of the person on the GUI as a black square. This black square moves with every step that is taken.

## Display User chosen start position
```
void displayStartPosition(int startx, int starty)
{
  fill(0, 0, 100);
  noStroke();
  rect(startx *cellSize, starty *cellSize, cellSize, cellSize);  
}
```
This function displays the start position as a navy blue grid square.

## Correction for errors: Relocate to the middle of zone
```
void CorrectError(int x, int y, int cellsize)
{
  int counter = 0;
  
  for(int i = 0; i<cellsize; i++)
  {
    for(int j=0; j<cellsize; j++)
    {
      if(Float.isNaN(probabilities[i][j]))
      {
        counter++;
      }
    }
  }
  
  // When we are stuck in x or y direction, we jump back to a fixed line along the axis of the corridor
  
  // Zone 1  
  if(counter == 100 && x > 24 && x < 57 && y > 9 && y < 53)
  {
    currentX = 37;
  }
  
  // Zone 2
  if(counter == 100 && x > 3 && x < 135 && y > 46 && y < 67)
  {
    currentY = 56;
  }
  
  // Zone 3
  if(counter == 100 && x > 84 && x < 117 && y > 9 && y < 53)
  {
    currentX = 105;
  }
}
```
This function tries to cheque if there is a collision in the GUI but not in real life. In other words this function detects a false positive. During the occurrence of false positive, the 10 by 10 grid that we are interested in, has all the probabilities for every square set to NaN. We therefore utilise this property to detect false positives. Furthermore once a false positive is detectedc then the person is shifted to the centre of the zone that he is currently located in on the GUI. This is a naive approach because it does not take into consideration a lot of other factors that might cause false positives or even false negatives but it works well for the application scenario that we tested our device in. 

Basically a false positive might happen when a person is actually still walking on the corridor but on the GUI, it shows that the person has entered a room already. In this case a person has a collision with the wall inside the room (in the GUI). To solve this, the person is relocated to the centre of the zone which is basically the corridor which is approximately the correct location in real life. Thus, the error is corrected. 

## Take data from the device via the COM port
```
void serialReadThread() {
  while (true) { // Infinite loop to continuously read data
    if (myPort.available() > 0) {
      String receivedData = myPort.readStringUntil('\n');
      if (receivedData != null) {
        receivedData = trim(receivedData); // Remove extra whitespace or newline

        // Split the received data by commas
        String[] values = split(receivedData, ',');

        // Ensure the correct number of values is received
        if (values.length == 5) {
          try {
            synchronized (this) { // Ensure thread-safe access
              stepTaken = (values[0]).equals("1"); // Convert string to boolean
              yaw = float(values[1]);             // Convert to float
              stepLength = float(values[2]);      // Convert to float
              pressure = float(values[3]);        // Convert to float
              RSSI = (float(values[4]));
              
              newDataAvailable = true;            // Signal new data availability
              
              if(!firstPressTaken)
              {    
                groundPress = pressure;
                
                firstPressTaken = true;
              }
            }
          } catch (Exception e) {
            println("Error parsing data: " + e.getMessage());
          }
        } else {
          println("Incorrect data format received: " + receivedData);
        }
      }
    }
    delay(10); // Add a slight delay to prevent CPU overload
  }
}
```
Since the device sends the data that it calculates in real time to the processing application serially, we set up a thread that runs in the background so that it does not interfere with the main thread of drawing the GUI. This background thread is deactivated if the test mode is enabled.

## Drawing the HeatMap
```
void updateHeatMap(float[][] probabilities, int currentx, int currenty, int gridsize)
{
  for(int i = 0; i < gridsize; i++)
  {
    for(int j = 0; j < gridsize; j++)
    {
      if(HeatMap[currentx - gridsize + i][currenty - gridsize + j] <= probabilities[i][j])
      {
        HeatMap[currentx - gridsize + i][currenty - gridsize + j] = probabilities[i][j];     
      }
        
    }
  } 
}

void drawHeatMap()
{
  for(int i = 0; i < cols; i++)
  {
    for(int j = 0; j < rows; j++)
    {
      noStroke();
      fill(255, 0, 0, map(HeatMap[i][j], 0, 1, 0, 1200));
      rect((i+5) * cellSize, (j+5) *cellSize, cellSize, cellSize);
    }
  }
}
```
The Heatmap function basically Tracks the probabilities of the 10 by 10 grid in the bigger map of the Helmholtz Institute and the bigger grid that we have set up. Once a grid square has obtained a particular probability value because of the person's walking, The probability value is saved in a bigger matrix and this matrix is later used to draw the heat map, as shown in the second function, using principles similar to drawing probabilities (See above).

## Draw approximate location of the person in case of no-movement
```
void drawApproximateLocation()
{
  // Disable drawing the Approximate Blue Circle if Test Mode is Enabled for better visibility
  if(!EnableTestMode)
  {
    if(millis() - displayTime >= 5000)
    {
      drawAllowed = false;
      
      noStroke();
      fill(0, 0, 255, 150);
      circle(currentX * cellSize, currentY * cellSize, 50);
    }
  }
}
```
This function draws an approximate blue circle spanning a couple of grid squares which happens only when the person is not moving for 5 seconds. 