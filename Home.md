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

## Wiring

### Power
<img src="https://raw.githubusercontent.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/main/img/box.jpg" width="400" >

 - Connect the **12V** power supply (the LED of the power supply should turn ON)
 - Connect the two light to the control board 

<img src="https://raw.githubusercontent.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/main/img/connection.jpg" width="400" >

## Control

### Serial
Connect the control board to a computer using a micro USB cable.

<img src="https://raw.githubusercontent.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/main/img/microusb.jpg" width="400" >

Determine the **COM port** using the **Device manager**

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/COM.PNG?raw=true" width="1000" >

Open Termite => **Settings**
Set the **COM port**  (Ex : COM4)
Set the **baud rate to 115200**

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/Baud.PNG?raw=true" width="1000" >

Type **H** (or h) in the terminal to get the **Help menu** (and confirm that the computer is able to communicate with the control board).

### Wireless