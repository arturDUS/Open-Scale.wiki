# Welcome to the Open-Scale!

The scale has the following features.
* Standard weighing
* Component weighing
* Counting
* Check weighing

To access the menu just move your mouse over the smal, grey bar at the top of the website:

![image](https://user-images.githubusercontent.com/45556368/153710598-49012792-3af0-4219-9a81-58d9dc023cdb.png)

As soon as the mouse is over the bar, the menu bar will be displayed:

![image](https://user-images.githubusercontent.com/45556368/153710626-da261e98-490b-4e8c-b4ec-44363b42e0b6.png)

The button at the left side opens the mode selection dialog. The button on the right side opens the configuration dialog (description at the end of this wiki page)

***

# Mode selection Dialog
The mode of operation can be selected within the mode selection dialog:

![image](https://user-images.githubusercontent.com/45556368/153710541-b829dcc5-1884-4e51-af72-98b228426f98.png)

***


# Standard weighing Web UI:

![image](https://user-images.githubusercontent.com/45556368/153708611-13764574-4ec4-43a3-bd77-1d0e022ef683.png)


***


# Komponent weighing Web UI

![image](https://user-images.githubusercontent.com/45556368/153708672-c79b6772-eef2-4247-b277-2b1452aa1ea7.png)


***

# Count Scale Web UI

![image](https://user-images.githubusercontent.com/45556368/153708948-4372b809-05bf-40a1-8159-6f322855ac8d.png)

### Sub Dialog Count Scale

![image](https://user-images.githubusercontent.com/45556368/153708965-a27c5579-47bb-4621-9fe7-2ae6732e3ec6.png)


***

# Check Scale
## Check Scale Web UI (if weight is OK)

![image](https://user-images.githubusercontent.com/45556368/153708988-c81afcf6-7b1f-4d42-b308-c67e020308c5.png)

## Check Scale Web UI (if weight is not OK)

![image](https://user-images.githubusercontent.com/45556368/153709033-eaa087f0-c3d0-4713-b571-c4175c684933.png)

### Sub Dialog Check Scale

![image](https://user-images.githubusercontent.com/45556368/153709004-8ab57b9f-0998-4efc-b8a8-bc4931cb21ee.png)


***

# Configuration Dialog

![image](https://user-images.githubusercontent.com/45556368/153710962-9c6cd0c6-4e86-4fff-92b4-497217827daa.png)

![image](https://user-images.githubusercontent.com/45556368/153710987-49baabd0-ee38-4905-9c5f-dafe2cf091a0.png)

![Inked2022-02-12 13_18_25-Window_LI](https://user-images.githubusercontent.com/45556368/153711248-831d3cbd-b539-4233-9156-d7fc0fb233ac.jpg)

### Scale Name
The Scale Name is the uniquie ID for the scale. It is also used at the accesspoint mode for the WiFi SSID

### IP* 
The curretn IP address of the scale

### Startup Scale Mode
Defines which scale mode is the default one. You can choose between Standrad, Component, count and check weighing

### Max Range
The Max Range defines the maximum weight the scale can be used for. It is defiend by the scale sensor.

### Steps
Defines the minimum weighing steps

### Tolerance
Defines the tolerance for component weighing

### Unit
defines the unit of the scale

### Startup WiFi Mode
The Standard WiFi Mode defines the WiFi mode at powering on the scale.
Possible values:
Disabled - WiFi is diabled.
Client Mode - The scale connects to a existing WiFi network.
Accesspoint Mode - The scale creates a own WiFi Network. SSID = Scale Name, no password

### WiFi SSID
The SSID of the network, the scale should connect to in client mode

### Password
The password of the WiFi network in client mode

### Scale AP IP
The IP address of the scale in accesspoint mode. Client can connect to this IP to access the Web UI

### AP Gateway/AP Subnetmask
Currently not used

### [SAVE] Button
Save the configuration to the scales memory

### [X] Button
Leave configuration without saving changes.






