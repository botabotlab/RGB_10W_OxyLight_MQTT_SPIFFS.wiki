# Requirements 
## Hardware
- 12V Power supply
- 3D printed control box
- Micro USB Cable
- 2X : 10W LED

## Software
- [Termite](https://www.compuphase.com/software/termite-3.4.zip) to control the light using a Serial communication.
- Web browser (chrome, firefow, opera, edge, ...) to control the light using the Graphical User Interface

# How to use ?

## Power

<img src="https://raw.githubusercontent.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/main/img/box.jpg" width="400" >

 - Connect the **12V** power supply (the LED of the power supply should turn ON)
 - Connect the two light to the control board 

<img src="https://raw.githubusercontent.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/main/img/connection.jpg" width="400" >

## WiFi/Serial

After being powered, the system will try to connect to WiFi as well as the MQTT Broker. 
During this process the LEDs will flash red. \
If the connection is successful, the LEDs will turn green and stay red if it fails (and a blue LED will light up in the control box).

If the connection to the WiFi/MQTT is successful : the device will be  [controllable via Node-RED](https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/wiki/Node-RED-GUI) or [via a serial communication](https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/wiki/Serial). \
If the connection to WiFi is not successful : the device will be controllable [only in serial](https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/wiki/Serial) (the control in Serial also allows to modify the WiFi parameters)
