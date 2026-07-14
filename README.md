##### **Arduino Ultrasonic Distance Alarm**



A beginner friendly Arduino project that measures the distance to nearby objects using an ultrasonic sensor and activates a buzzer when an object comes within a specified range.





##### **Overview**



This project demonstrates how to interface an HC-SR04 Ultrasonic Sensor with an Arduino Uno to measure the distance between the sensor and an object. When an object is detected within 10 cm, a buzzer sounds as a warning.



Through this project, I learned how ultrasonic sensors measure distance using sound waves, how Arduino processes timing signals, and how to trigger outputs based on sensor readings.





##### **Objective**



Learn how ultrasonic sensors work.

Measure distance using the HC-SR04 sensor.

Interface an ultrasonic sensor with an Arduino Uno.

Activate a buzzer based on measured distance.

Gain hands-on experience with sensor-based automation.





##### **Components Used**



&#x20;- Arduino Uno

&#x20;- HC-SR04 Ultrasonic Sensor

&#x20;- Buzzer (Active or Passive)

&#x20;- Breadboard (optional)

&#x20;- Jumper Wires

&#x20;- USB Cable





##### **Working Principle**



The Arduino sends a short trigger pulse to the HC-SR04 sensor. The sensor emits an ultrasonic wave, which reflects off nearby objects and returns to the sensor. By measuring the time taken for the echo to return, the Arduino calculates the distance to the object.



If the measured distance is less than 10 cm, the Arduino activates the buzzer. Otherwise, the buzzer remains off.



This project demonstrates the use of:



&#x20;- pinMode()

&#x20;- digitalWrite()

&#x20;- pulseIn()

&#x20;- tone()

&#x20;- noTone()

&#x20;- Serial.begin()

&#x20;- Serial.print()

&#x20;- setup()

&#x20;- loop()





##### **Project Structure**



Arduino-Ultrasonic-Distance-Alarm/

│

├── Arduino\_Code/

├── Images/

├── Video/

└── README.md





##### **Project Demonstration**



Circuit Setup

&#x20;- Circuit setup image available in the Images folder.



Distance Detection

&#x20;- Working image available in the Images folder.



Working Video

&#x20;- Video demonstration available in the Video folder.





##### **What I Learned**



Basics of ultrasonic distance measurement

Time-of-flight principle

Interfacing sensors with Arduino

Using pulseIn() for timing measurements

Controlling outputs based on sensor input

Serial monitoring and debugging





##### **Future Improvements**



Display the measured distance on an LCD or OLED screen.

Add LEDs to indicate different distance ranges.

Change the buzzer frequency based on object proximity.

Send distance data to a smartphone using Bluetooth.

Integrate the system into a parking assist or obstacle detection application.





##### **Author**



BITRA SAI TARUNI



Third-Year

Electronics and Communication Engineering (ECE) Student



Currently exploring:



Arduino

Embedded Systems

IoT

Microcontrollers

Electronics Projects

