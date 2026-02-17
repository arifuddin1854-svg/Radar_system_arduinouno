🛰 Arduino Radar System using Ultrasonic Sensor & Processing

This project is a real-time radar system built using Arduino Uno, an HC-SR04 ultrasonic sensor, and Processing IDE. It simulates a 0°–180° radar sweep, detects objects, and visualizes them on a graphical radar interface. An LED and buzzer activate when objects are detected within 20 cm.

🚀 Features

Real-time object detection

0°–180° radar sweep simulation

Live angle & distance display

Green radar sweep animation

Red object detection highlight

LED & Buzzer alert for close objects

🛠 Hardware Used

Arduino Uno

HC-SR04 Ultrasonic Sensor

LED

Buzzer

Jumper Wires

⚙ How It Works

The ultrasonic sensor measures object distance.

Arduino calculates the distance and simulates radar angle sweep.

Angle and distance are sent via Serial communication.

Processing reads the data and renders a radar visualization.

If distance < 20 cm → LED & buzzer turn ON.

🧠 Technologies Used

Embedded Systems

Serial Communication

Processing (Java-based graphics)

Real-time Data Visualization

▶ How to Run

Upload the Arduino .ino file to Arduino Uno.

Open Processing IDE.

Set correct COM port in code.

Run the Processing sketch.

🔮 Future Improvements

Add Servo Motor for real physical sweep

Add Bluetooth/WiFi monitoring

Store detection logs

Web-based radar dashboard

👨‍💻 Author: Syed Aman
AIML | AWS | Cloud | Cybersecurity
