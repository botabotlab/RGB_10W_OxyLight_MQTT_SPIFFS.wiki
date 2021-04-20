Connect the control board to a computer using a micro USB cable.

# Connection

<img src="https://raw.githubusercontent.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/main/img/microusb.jpg" width="400" >

Determine the **COM port** using the **Device manager**

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/COM.PNG?raw=true" width="1000" >

Open Termite => **Settings**
Set the **COM port**  (Ex : COM4)
Set the **baud rate to 115200**

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/Baud.PNG?raw=true" width="1000" >

Type **H** (or h) in the terminal to get the **Help menu** (and confirm that the computer is able to communicate with the control board).

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/Helpserial.PNG?raw=true" width="1000" >

# Commands

## H or h : Help

Open the **Help menu**

## R or r : Reset

**Reset** the board.

* The control board will restart and create the _Dual_RGB_Light_ **WiFI acces point** 
* Connect you smartphone or computer to the access point 
* The smartphone will automatically open the User Interface to edit the WiFi settings

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/wifigui.jpg?raw=true" width="400" >

## W or w + JSON : WiFi Settings

The WiFi settings can directly modified via serial (faster than using the access point) by typing **H** followed by a JSON string with the following structure :
```
{
"SSID" : "SSID",
"Password" : "PASSWORD",
"MQTT_Server" : "MQTT.Broker.IP",
"MQTT_User" : "MQTT User",
"MQTT_Pass" : "MQTT Pass",
"Topic_LED1" : "MQTT/topic/LED/01",
"Topic_LED2" : "MQTT/topic/LED/02",
"HostName" : "HostName"
}
```
Example : `W {"SSID": "WiFi SSID", "Pass":"WiFi Pass", "MQTT_Server":"Broker.IP", "MQTT_Pass":"Broker.Pass", "Topic_LED1":"topic/led/01", "Topic_LED2":"topic/led/02", "HostName":"HostName"}`

## 1 or 2 + JSON : LED 1 or LED 2 control

Set the desired LED to a specific RGB intensity using the following structure 

```
{
"R" : 0-255,
"G" : 0-255,
"B" : 0-255
}
```
Example (Red at 100%)  : `2 {"R":255, "G":0, "B":0}`

## 0 : OFF


## 