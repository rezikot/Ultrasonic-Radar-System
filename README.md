ESP32 Ultrasonic Radar

Summary:

This project is an ultrasonic radar system built using an ESP32, an HC-SR04 ultrasonic sensor, and a servo motor.

What it does:

It scans its surroundings by rotating the sensor through a 180-degree range and measuring the distance to nearby objects. The collected data can then be displayed on a radar-style interface.

Components used:

ESP32, HC-SR04 Ultrasonic Sensor, Servo Motor.

How It Works:

The servo rotates the ultrasonic sensor from 0 to 180 degrees. At each position, the HC-SR04 sends out an ultrasonic pulse and measures how long it takes for the reflected sound wave to return.

The ESP32 uses this time to calculate the distance to nearby objects and sends the measurements through the Serial Monitor. The formula is simple: (wave_speed * total_time)/2. (because it has to reach AND come back)

Languages and extra stuff I used:

C++ (Arduino), ESP32, PWM, Wokwi Simulator.

Test it yourself: 

(https://wokwi.com/projects/483372881931485185)
