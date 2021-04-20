Connect the control board to a computer using a micro USB cable.

# Connection

Go to the address provided on the control box and log in using the USER/PASSWORD also provided on the control box.

Ex : **demo.addres.lab:1881** for the sequence editor and **demo.addres.lab:1881/ui** for the Grahical User Interface.

Login for the Sequence editor

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/SeqLogin.PNG?raw=true" width="500" >

Login for the GUI

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/GUILogin.PNG?raw=true" width="500" >

# Sequence Editor

The sequence editor allows to create custom sequences to apply light treatments (color and intensity) to your samples.
As the GUI is available on a Web GUI and hosted outside the ULG network, you can create and monitor your experiment even if you are not in the lab.

The sequence editor contains **TWO flows** _Oxygraph_ and _Oxygraph Demo_

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/Flows.PNG?raw=true" width="1000" >

## Oxygraph Demo 

The **Oxygraph Demo** flow provides all the documentation and demo flow to create, edit and test Light sequences.

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/DemoSeq.PNG?raw=true" width="800" >

Nodes can be dragged and dropped on the flow from the left panel and more infos about nodes can be found on the "help/doc" menu or from the [Node-RED Documentation](https://nodered.org/docs/) 

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/NodeDoc.PNG?raw=true" width="300" >

The **Debug** node (green) can be useful to test and debug a script.
You can connect a **Debug** node on any other Node output and examine it's payload using the Debug menu

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/Debug.PNG?raw=true" width="300" >

## Oxygraph

The Oxygraph flow contains all the sequences as well as a **Sequence template** that can be copied in order to create a new sequence. 

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/TemplateSeq.PNG?raw=true" width="1000" >

Two node should be edited :
* Button node (light blue) : double clic on the node and change the **label**
* Function node (orange) : double clic on the node and edit the script using the following structure 

```
msg.payload = {"R":0, "G":0, "B":0};
msg.delay = 0; //In milliseconds
node.send(msg);
```

For more advances sequences, see [Node-RED Functions](https://nodered.org/docs/user-guide/writing-functions) or [JavaScript documentation](https://www.w3schools.com/js/DEFAULT.asp)

# Dashboard

The GUI can be accessed (from computer or smartphone) by adding **/ui** at the url of the server and is currently composed by 3 panels.
* Sequences
* Manual control
* Debug

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/Dashboard.PNG?raw=true" width="800" >

The dashboard layout (button/slider position/size) can be modified from the Node-RED editor (by removing **/ui**).

<img src="https://github.com/botabotlab/RGB_10W_OxyLight_MQTT_SPIFFS/blob/main/img/DashboardEdit.PNG?raw=true" width="800" >
