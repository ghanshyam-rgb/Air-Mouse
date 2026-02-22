# Air-Mouse
This project transforms an ESP32 and an MPU6050 (Gyroscope + Accelerometer) into a wireless Air Mouse using Bluetooth Low Energy (BLE). By moving the ESP32 device in the air, the cursor on your computer moves accordingly. Additional buttons are provided for left click, right click, and scroll functionality.
<img width="2183" height="1476" alt="image" src="https://github.com/user-attachments/assets/d9357816-13b5-4cc0-89e0-de9905821fbb" />
⚡ Features
Use your ESP32 as a BLE Mouse.
Motion-controlled cursor using MPU6050 gyroscope.
Four physical buttons:
Left Click
Right Click
Scroll Up
Scroll Down
Built-in gyro calibration for stable control.
Moving average filter to reduce jitter.
Adjustable sensitivity and deadzone.
🛠️ Components Required
ESP32 Dev Module (ESP-WROOM-32)
MPU6050 (Gyroscope + Accelerometer)
4 Push Buttons
Jumper wires
Breadboard or PCB
🔌 Pin Connections
ESP32 Pin	MPU6050 Pin	Function
3V3	VCC	Power
GND	GND	Ground
22	SCL	I²C Clock
21	SDA	I²C Data
ESP32 Pin	Button	Function
12	Button 1	Left Click
13	Button 2	Right Click
14	Button 3	Scroll Up
27	Button 4	Scroll Down
📦 Arduino Libraries Required
Install the following libraries in Arduino IDE:

BleMouse
Sketch → Include Library → Manage Libraries → Search "BleMouse"
<img width="747" height="592" alt="image" src="https://github.com/user-attachments/assets/33a3be9f-dafb-414f-8688-d867bdb47acf" />
