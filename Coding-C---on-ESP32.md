
# Arduino C++ ESP32

C++ Code on ESP32 to control RC Car via MQTT

🔌 1. Includes libraries:
`WiFi.h `→ Wi-Fi connection.
`PubSubClient.h` → MQTT client for ESP.
`ESP32Servo.h` → servo control (steering wheel/ESC).
`ArduinoJson.h `→ JSON processing from MQTT messages.

📡 2. Wi-Fi and MQTT broker settings
Denotes which Wi-Fi will be used and on which MQTT channel it will “listen” for commands.

️🛜 3. Connecting to Wi-Fi
Tries to connect to Wi-Fi and waits until it gets an IP.

💻 4. MQTT connection and subscription to the channel
Creates a connection to the MQTT broker and subscribes to the myrc/car1/input channel.

📨 5. Receive MQTT messages (onMqttMessage)
When ESP32 receives a JSON message from MQTT, it reads it.
It expects commands of the type:
json
{ "angle": 120, "pwm": 80, "gear": 3 }
It updates the variables for steering and motor.

🔧 6. Drive servo and ESC
The steering wheel turns based on steeringAngle (0° to 180°).
The ESC takes microseconds 1000 (full back) to 2000 (full forward).

🔋 7. Open the ESC at the beginning
This “sequence” activates the ESC (also known as the “arming sequence”).

🔁 8. loop()
It constantly checks for new commands from MQTT and executes movement.

