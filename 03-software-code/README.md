## Software and Control Architecture

Software is the brain of your robotic arm. At its core, software is a set of rules that reads inputs (keyboard commands, sensor data, or camera frames) and translates them into precise outputs.

At the end of the day, software takes information and generates electrical PWM (Pulse Width Modulation) signals. These signals travel through the yellow signal wire of your servo motors, commanding them to move to exact angles and bringing your 3D-printed creation to life.  PWM is an interesting electrical topic that explains how an Arduino uses electricity to move motors precisely and dim leds, Feel free to look into it  yourself.  

Watch this video to learn how the basics of using an Arduino and how to get the Arduino IDE
Best video for learning Arduino.

[Arduino is easy, actually?!?!](https://www.youtube.com/watch?v=tiGw9PQbvrg&t=9s)


    If you don't know what an IDE is or about PWM watch the video
    If you do know watch the video
    Just watch the video 

Just a heads up this tutorial requires some experience with programming in languages like C++ and Python. I try to explain topics slowly but I wont go over the basics of programming and syntax.


## How Arduino Code Works
The Arduino Uno is a small microcontroller. A mini computer built for talking to physical hardware. Unlike your PC or laptop, which runs many programs at once, an Arduino runs one single program on a continuous loop.

Every Arduino program (called a sketch) is built on two primary blocks:

* setup(): This code runs only once the moment you plug in or turn on the board. You use it to set up pins, start communication, and move motors to their starting positions.

* loop(): This code runs forever in an endless cycle, reading sensors, checking inputs, and updating motor positions thousands of times per second.

The process of getting code onto the board involves compiling (translating human-readable code into machine code the chip understands) and uploading it via a USB cable. This means you connect a USB cable from your computer into the Arduino. Data travels from computer to the Arduino and vice versa. When your Arduino is plugged into your computer it is also being charged.





The Programming Languages We Use
To build this curriculum, we bridge two powerful programming languages:

C++ (via Arduino IDE): Runs directly on the Arduino microcontroller. It handles low-level hardware control, generating the precise electrical pulses required to keep your MG996R servos stable and responsive.

Python (via your PC): Runs on your computer. Because Python excels at data processing, we use it for heavier tasks like computer vision, running OpenCV, calculating kinematics, and sending high-level commands over USB.

## Write your First program - Individual Servo Controll 

To start we are going to be in the Arduino IDE because it is fast and simple. The only reason I switch to python later on is it allows you to access pythons numerous Computer Vision and AI libraries. 
Our first program is going to control a single servo so don't wire up the whole robot just yet. all you need is an external power supply for the power wires on your servo and a signal wire connected to the Arduino (and common ground of course). Pay attention because after this we are jumping into controlling the entire robot with Inverse Kinematics. 

Once you are in the Arduino IDE and make a "New Sketch" 

The code is as follows with an explanation below:

```cpp
#include <Servo.h>

// 1. Create a Servo object named "myServo"
Servo myServo;

// Define the digital pin where the signal wire is plugged in
const int servoPin = 9;     

void setup() {
  // 2. Start serial communication so we can talk to the Arduino
  Serial.begin(9600);
  
  // 3. Attach the servo object to pin 9
  myServo.attach(servoPin);

  // 4. Send the servo to a safe starting center position (90 degrees)
  myServo.write(90);
  
  Serial.println("Single Servo Ready! Type an angle (0 to 180) and press Enter:");
}

void loop() {
  // 5. Check if the user typed something into the Serial Monitor
  if (Serial.available() > 0) {
    
    // Read the typed number as an integer angle
    int targetAngle = Serial.parseInt();

    // Constrain the angle to a safe physical servo range (0 to 180 degrees)
    targetAngle = constrain(targetAngle, 0, 180);

    // 6. Command the servo motor to move to that angle
    myServo.write(targetAngle);

    // 7. Print feedback back to the Serial Monitor screen
    Serial.print("Servo moved to: ");
    Serial.print(targetAngle);
    Serial.println(" degrees.");
  }
 }
```

**Explination**

The code begins with the #include <Servo.h> directive, which acts as a software import statement bringing in pre-written C++ tools specifically designed to manage motor signals so you do not have to write low-level pulse-width math from scratch. Following that, writing Servo myServo; creates a software object representing your physical motor, while constring the servoPin to 9 designates the exact digital pin on the Arduino where the yellow signal wire is plugged in. Every Arduino program relies on two special functions where setup() runs once when the board powers on and loop() runs continuously forever. Inside the setup() function, Serial.begin(9600) initializes communication over the USB cable at 9,600 baud, establishing a shared data frequency between your computer and the microcontroller. This enables the use of Serial.print and Serial.println, which function as the Arduino's voice by sending text, numbers, and status updates back through the cable to be viewed on the computer screen inside the Arduino IDE's Serial Monitor. Also inside setup, myServo.attach(servoPin) links the software object to the physical pin, and myServo.write(90) sends an initial signal to center the motor at a safe ninety degrees before printing a ready message. Once setup finishes, the program enters the loop() function where Serial.available() constantly checks if the user has typed anything into the Serial Monitor. When data is detected, Serial.parseInt() reads the incoming characters and converts them into a usable whole number representing an angle. To protect the hardware from accidental inputs, the constrain() function wraps the entered number to ensure it stays strictly between zero and one hundred eighty degrees, preventing the motor gears from grinding against physical limits. Finally, myServo.write(targetAngle) translates that validated number into the electrical pulse sent down the wire to physically move the servo arm, and subsequent serial print statements echo the updated position back to your screen to confirm the action succeeded.



# Second program - controlling the entire robot with Inverse Kinamatics

The goal of this foundational program is to transform your computer keyboard into a direct command center for your robotic arm. By typing a simple angle number into the Serial Monitor, you send a digital command over the USB cable that tells the Arduino exactly where to point the servo motor, giving you instant, manual control over your physical build without complex logic or automation. 

This module upgrades your robotic arm from manual joint tweaking to smart **3D Cartesian Control**, allowing you to command the claw to move directly to coordinates in 3D space (x, y, z) using presets, a potentiometer, or keyboard controls.

---

## What Is Inverse Kinematics (IK)?

Normally, **Forward Kinematics** requires you to calculate individual servo angles (`base`, `shoulder`, `elbow`) to reach a target—which is hard to visualize. **Inverse Kinematics (IK)** does the reverse: you give it a real-world 3D target coordinate (x, y, z) in millimeters, and the code uses trigonometry to automatically calculate the exact joint angles needed to reach that point. 

The math breaks down into four clean steps:
1. **Base Rotation:** Uses `atan2(y, x)` to calculate the horizontal panning angle toward the target [Learn more about trigonometric coordinate mapping](https://en.wikipedia.org/wiki/Atan2).
2. **2D Projection & Reachability:** Calculates the radial distance from the base and checks if the target is within the physical reach of the arm links ($L1 + L2$).
3. **Elbow Angle:** Solves the triangle using the **Law of Cosines** to find the inner elbow bend [Review the Law of Cosines geometry](https://en.wikipedia.org/wiki/Law_of_cosines).
4. **Shoulder Angle:** Combines radial geometry and shoulder pitch angles to position the upper arm.

---

## Key Code Architecture

* **`struct JointAngles`**: A custom data container (like a folder) that bundles multiple variables (`base`, `shoulder`, `elbow`, and a `reachable` safety boolean) into a single custom data type.
* **Mode Switching**: A state controller driven by Serial keyboard input (`0` for Home preset, `1` for Pickup preset, `2` for Potentiometer slider depth control, and `3` for WASD spatial movement).
* **`MoveTo(x, y, z)`**: The master wrapper function that passes coordinates into `calculateIK`, verifies reachability, constrains angles for motor safety, and updates the physical servos.

---

## Complete Arduino Code

```cpp
#include <Servo.h>
#include <math.h>
#include <Arduino.h>

// Physical measurements (millimeters)
const float BASE_HEIGHT = 40.0;
const float L1 = 144.0; 
const float L2 = 174.0;

// Pin numbers for servos
const int PIN_BASE     = 9;
const int PIN_SHOULDER = 10;
const int PIN_ELBOW    = 11;

// Mode switching: 0: Home, 1: Preset, 2: Potentiometer, 3: WASD
int currentMode = 0;       

// Potentiometer setup
const int slidePin = A0; 
const int map_value = 200; 

// Custom struct to bundle IK results
struct JointAngles {
  float base;
  float shoulder;
  float elbow;
  bool reachable;
};

// Inverse Kinematics Engine
JointAngles calculateIK(float x, float y, float z) {
  JointAngles angles;

  // Step 1: Base Angle
  float theta0_rad = atan2(y, x);
  angles.base = theta0_rad * RAD_TO_DEG;

  // Step 2: 2D Projection & Reachability Check
  float z_adj = z - BASE_HEIGHT;
  float r = sqrt(x * x + y * y);
  float d = sqrt(r * r + z_adj * z_adj);

  if (d > (L1 + L2) || d < fabs(L1 - L2) || z < 0 ) {
    angles.reachable = false;
    return angles;
  }
  angles.reachable = true;

  // Step 3: Elbow Angle (Law of Cosines)
  float cos_phi = (L1 * L1 + L2 * L2 - d * d) / (2.0 * L1 * L2);
  cos_phi = constrain(cos_phi, -1.0, 1.0);
  angles.elbow = acos(cos_phi) * RAD_TO_DEG;

  // Step 4: Shoulder Angle
  float alpha_rad = atan2(z_adj, r);
  float cos_beta = (L1 * L1 + d * d - L2 * L2) / (2.0 * L1 * d);
  cos_beta = constrain(cos_beta, -1.0, 1.0);
  angles.shoulder = (alpha_rad + acos(cos_beta)) * RAD_TO_DEG;

  return angles;
}

// Servo instances
Servo MyservoBase;
Servo MyservoShoulder;
Servo MyservoElbow;

// Function prototype
void MoveTo(float x, float y, float z);

// WASD Controls initial coordinates
const float STEP_SIZE = 5.0;
float wasdX = 100.0;
float wasdY = 0.0;
float wasdZ = 100.0;

void setup() {
  Serial.begin(9600);
  MyservoBase.attach(PIN_BASE);
  MyservoShoulder.attach(PIN_SHOULDER, 500, 2500);
  MyservoElbow.attach(PIN_ELBOW, 500, 2500);
  Serial.println("Robot Arm IK Controller Initialized.");
}

void loop() {
  // Read potentiometer value
  int inputvalue = analogRead(slidePin);
  int sensorValue = map(inputvalue, 0, 1023, 0, map_value);

  // Handle Serial Mode Commands & WASD Inputs
  if (Serial.available() > 0) {
    char key = Serial.read();

    while (Serial.available() > 0 && (Serial.peek() == '\n' || Serial.peek() == '\r')) {
      Serial.read();
    }

    if (key == '0') {
      currentMode = 0;
      Serial.println("-> Switched to Mode 0: Home Preset");
    } else if (key == '1') {
      currentMode = 1;
      Serial.println("-> Switched to Mode 1: Pickup Preset");
    } else if (key == '2') {
      currentMode = 2;
      Serial.println("-> Switched to Mode 2: Potentiometer Control");
    } else if (key == '3') {
      currentMode = 3;
      Serial.println("-> Switched to Mode 3: WASD Spatial Control");
    } else if (currentMode == 3) {
      if (key == 'w' || key == 'W') wasdX += STEP_SIZE; 
      if (key == 's' || key == 'S') wasdX -= STEP_SIZE; 
      if (key == 'a' || key == 'A') wasdY += STEP_SIZE; 
      if (key == 'd' || key == 'D') wasdY -= STEP_SIZE; 
      if (key == 'q' || key == 'Q') wasdZ += STEP_SIZE; 
      if (key == 'e' || key == 'E') wasdZ -= STEP_SIZE; 
    }
  }

  // Execute Movement Based on Active Mode
  if (currentMode == 0) {
    MoveTo(100.0, 0.0, 100.0);
  } 
  else if (currentMode == 1) {
    MoveTo(150.0, 50.0, 50.0);
  } 
  else if (currentMode == 2) {
    float Potz = map(sensorValue, 0, 200, 40.0, 300.0);
    MoveTo(60.0, 60.0, Potz);
  }
  else if (currentMode == 3) {
    MoveTo(wasdX, wasdY, wasdZ);
  }

  delay(60);
}

void MoveTo(float x, float y, float z) {
  JointAngles move = calculateIK(x, y, z);

  if (move.reachable) {
    int baseServoAngle     = constrain(int(move.base + 90.0), 0, 180);
    int shoulderServoAngle = constrain(int(move.shoulder), 0, 180);
    int elbowServoAngle    = constrain(int(180.0 - move.elbow), 0, 180);

    MyservoBase.write(baseServoAngle);
    MyservoShoulder.write(shoulderServoAngle);
    MyservoElbow.write(elbowServoAngle);
  } else {
    Serial.println("ERROR: Target out of physical reach!");
  }
}
```

# Module: Controlling Your Robotic Arm with Python (PyFirmata)

Now that you have mastered controlling your servos directly through the Arduino IDE, it is time to level up. In this module, you will learn how to connect your Arduino to your computer and control your robotic arm using **Python**, opening the door to advanced computer vision, game controllers, and AI tracking!

---

## 1. What is PyFirmata?

Up until now, your C++ code ran directly *on* the Arduino chip. **PyFirmata** (specifically `pyfirmata2`) changes the architecture:
1. You flash a special program called **StandardFirmata** onto your Arduino Uno (via the Arduino IDE). This turns your Arduino into a "dumb" slave device that listens for commands.
2. Your **Python script** runs on your computer, acting as the real brain. 
3. Python sends electrical commands over the USB serial cable (`COM7`) to move the servos, allowing you to harness the full power of your PC's CPU, libraries, and camera.

---

## 2. Installation & Setup

Before running Python code, make sure you have done two things:
1. **Flash StandardFirmata:** Open your Arduino IDE, go to **File > Examples > Firmata > StandardFirmata**, and upload it to your Arduino Uno on `COM7`.
2. **Install Python Libraries:** Open your terminal or command prompt and install the pyfirmata2 package:
   ```bash
   pip install pyfirmata2
   ````

Here is a clean Python script that lets you type angle numbers into your computer's terminal to control a servo plugged into digital pin `9`:

```python
from pyfirmata2 import Arduino, util
import time

# Define your Arduino serial port (match your Arduino IDE setting)
PORT = 'COM7'

print("Connecting to Arduino on", PORT)
board = Arduino(PORT)

# Start iterator thread to prevent serial buffer overflow
it = util.Iterator(board)
it.start()

# Setup digital pin 9 as a servo ('s')
servo_pin = board.get_pin('d:9:s')

print("Connected! Type an angle (0 to 180) or 'q' to quit.")

try:
    while True:
        user_input = input("Enter servo angle (0-180): ")
        
        if user_input.lower() == 'q':
            break
            
        angle = int(user_input)
        
        if 0 <= angle <= 180:
            servo_pin.write(angle)
            print(f"Success! Servo moved to {angle} degrees.")
        else:
            print("Error: Please enter a number between 0 and 180.")

except KeyboardInterrupt:
    print("\nExiting program...")

finally:
    board.exit()
    print("Arduino disconnected safely.")
```
**Code Explanation**
* Arduino(PORT): Connects Python directly to your Arduino Uno over the USB port (COM7), establishing the communication link.

* util.Iterator(board): Runs in the background on a separate thread to keep the serial communication buffer clean so your computer doesn't freeze or lag when sending continuous commands.

* board.get_pin('d:9:s'): Tells pyfirmata to look at Digital pin 9 and configure it as a Servo motor.

*servo_pin.write(angle): Sends the target angle over USB, commanding the hardware to rotate the motor instantly.


# Opening Doors to Advanced Control Systems

Moving your control logic from Arduino C++ to Python is a massive turning point. Because Python can process heavy data streams instantly, this exact same setup paves the way for incredible interactive projects:

    Computer Vision & OpenCV: Using a webcam to detect colored blocks, faces, or AprilTags, and dynamically updating servo angles to track targets in real time.
    
    Gamepad & Xbox Controllers: Plugging a USB controller into your PC and mapping joystick axes or trigger buttons directly to your robotic arm joints.
    
    Hand Tracking & AI: Using libraries like Google MediaPipe to track your hand movements via webcam and mirror them with the robotic arm.
    
    Voice Recognition: Using speech-to-text libraries to control your robot using spoken voice commands.

## Good Luck!
Building an open-source robotic arm  from scratch is an incredible undertaking. Good luck with bringing this project to life!
