# Part-III-SensorsReading
# **III.1/ Working mechanism**
***Ultrasonic sensors*** actually measure distance by emitting high-frequency soundwave and calculating how long does it take for the echo to return.

## **1. Basic principle**

<img width="1021" height="1024" alt="ScreenShot2022-06-26at8 02 20AM_1024x1024" src="https://github.com/user-attachments/assets/70c4ca77-4d26-4180-9de9-99631453ae35" />
***HC-SR04 (Ultrasonic sensor)***

a basic ultrasonic sensor consists of one transmitter (Trig) and one receiver (Echo).

Transmitter → emits soundwave 

Soundwave travels till → encountering a barrier → is reflected / bounces back (Wave characteristics)

Receiver → receives the reflected soundwave 

The duration when the transmitter emits soundwave till the echo bounces back **AND** reachs the receiver is measured. 

Soundwave being transmitted actually travels two times before the receiver receives its singal. 

1. When the transmitter → sends the signal → stimutaneously, the receiver's state is HIGH
2. When the signal reaches a barrier → it echoes back → the receiver receives the signal → automatically, the receiver's state is LOW

***Conclusion***
The duration of sound travelling back and forth is measured. 

Soundwave speed is approximately 343m/s → Distance (Meters) = velocity * duration/2

## **2. Interal mechanism**

## **2. External mechanism**

