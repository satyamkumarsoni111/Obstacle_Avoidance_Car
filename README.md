# Obstacle Avoidance Robot Car

An **Arduino-based Obstacle Avoidance Robot Car** that automatically detects obstacles using an ultrasonic sensor and changes its direction to avoid collisions.

This project demonstrates the basic concept of **autonomous robotics**, **distance sensing**, and **motor control** using Arduino.

---

##  Features

* Detects obstacles using an **Ultrasonic Sensor (HC-SR04)**
* Automatically changes direction when an obstacle is detected
* Uses a **Servo Motor** to scan left and right
* Smooth motor control using **L298N Motor Driver**
* Fully autonomous robot car

---

##  Components Used

* Arduino UNO
* Ultrasonic Sensor (HC-SR04)
* L298N Motor Driver
* Servo Motor (SG90)
* BO Motors
* Robot Chassis
* Wheels
* Battery Pack
* Jumper Wires

---

##  Working Principle

1. The **ultrasonic sensor** continuously measures the distance in front of the robot.
2. If an obstacle is detected within a predefined distance:

   * The robot stops.
   * The **servo motor rotates the sensor** to check left and right directions.
3. The robot then moves in the direction where more space is available.
4. If no obstacle is detected, the robot continues moving forward.

---

## Technologies Used

* Arduino Programming (C/C++)
* Embedded Systems
* Robotics
* Sensor Integration

---

## Project Structure

```
Obstacle_Avoidance_Car
│
├── OBSTACLE_AVOIDANCE_ARDUINO_CODE.ino
├── CIRCUIT_DIAGRAM.png
└── README.md
```

---

##  How to Run

1. Install **Arduino IDE**
2. Connect your **Arduino board**
3. Upload the `.ino` code to Arduino
4. Connect all components according to the circuit
5. Power the robot with a battery

Your robot will start avoiding obstacles automatically.

---

##  Future Improvements

* Add **Bluetooth control**
* Add **Line following mode**
* Add **Camera module**
* Improve obstacle detection using multiple sensors

---

##  Author

**Satyam Kumar Soni**

B.Tech CSE (AI/ML) Student
Passionate about **Robotics, AI and Embedded Systems**

GitHub:
https://github.com/satyamkumarsoni111

---

⭐ If you like this project, don't forget to **star the repository**.
