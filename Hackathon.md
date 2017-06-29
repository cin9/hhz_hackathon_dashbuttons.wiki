# Hacking the Dash Button

## Approaches 

### Approach 1: Hardware Hack
The first idea might be to just open the button and reprogram the controller. This not so easy as was shown - e.g. by Rayko Enz on the blog 'SIC! Software GmbH' (German). We will not try this. So we will not "own" the DashB, but instead try to make use of it in another way.

### Approach 2: Building your own
Heise suggests to create your own version of a DashB: [Link](https://www.heise.de/ct/ausgabe/2017-1-Batteriebetriebene-IoT-WLAN-Buttons-selbst-bauen-und-programmieren-3573304.html).
It is cheap and certainly has its charm. However we rather want to see what can be done with the existing technology and not create something new.

### Approach 3: Listening to the DashB on WLAN
The DashB needs to contact Amazon whenever it is pushed. Usually the DashB is asleep to save energy. When it is pushed it needs first to enter the WLAN anew. It broadcasts messages to find the WLAN router. Essentially, we can just listen to its wake-up signal to know when the button was pushed. As soon as we captured this event we can react to it, e.g. by calling some IFTTT applet. We will use this approach.

## Making the DashB ready to use for our purpose
* buy any DashB on Amazon
* setup a WLAN for the DashB (in our case we use a Raspberry Pi V3 as hotspot)
* use your Android/iOS phone with Bluetooth and installed Amazon-App to configure the DashB
  * configure the WLAN connection for the DashB
  * DO NOT choose the specific product you wish to buy on click INSTEAD cancel the configuration
* find out the MAC address of the DashB (e.g. Wireshark) 
* prevent the DashB from contacting Amazon (e.g. by blocking internet for that MAC address)
* create and run a script that listens to WLAN traffic and throws an event as soon as the DashB tries to connect WLAN
* create an action that is performed when the event is thrown

In Detail
1.  First, we used a router with a unique WiFi SSID and connected a Smartphone to that router. With the Amazon Shopping App on the same Smartphone, we set up the Amazon Dash Button (thereby connecting it to the same WiFi the Smartphone is using). To avoid buying products on Amazon each time we press the button, we skiped the last step in the Dash Button Setup and didn't chose a product to buy.

1.  In a second step, we switched off the router and set up a Raspberry Pi, connected it to the internet and set up a Hotspot. The Hotspot had the same WiFi SSID as the previously used router. Therefore the Dash Button can connect to that WiFi. To prevent communication with Amazon servers and the dash buttons, the Hotspot connects only to a local network with the Raspberry Pi. With Wireshark we got the MAC-Address from the Dash-Button after invoking it.

1.  Now we have to listen to the ARP signal from the Dash Button when pressed. For this puropose we used a slightly modified script from the following website:
https://blog.thesen.eu/aktuellen-dash-button-oder-ariel-etc-von-amazon-jk29lp-mit-dem-raspberry-pi-nutzen-hacken/. Here you can view our [full script](https://github.com/cin9/hhz_hackathon_dashbuttons/blob/master/dash-button-listener.py).

1.  When the ARP signal from the dash-button is received by the script, a URL is invoked. This URL leads to the "If this then that"-Webservice and an applet is executed. This applet is used to trigger the service, which can be e.g. sending an SMS to the Faciliy Manager.

# Architecture
<img src="https://github.com/cin9/hhz_hackathon_dashbuttons/blob/master/Dashbutton%40HHZ%20Architecture.jpg" width="700">

The Dashbuttons have been connected with a Raspberry Pi which functions as an IoT-Hub in this context. From there the script waits for input of the Dashbuttons to actually do something when receiving a signal. In the scope of the IoT-Hackathon a local and a remote call is being made as soon as the Raspberry Pi receives an input. For the Dashbutton, which is used for the presentation, the script on the Raspberry simply executes a command to get to the next slide. Remote calls are being made as soon as one of the other Dashbuttons are pressed (i.e. the ones for the poster). IFTTT is called from the Python script and from there the Services are executed/called.

# Service implementation

## Restroom Service

The "If This Than That" (IFTTT) web service was used to implement the use case "Service notification for restrooms". For this purpose, a new so-called applet was created. This applet was created with the trigger "Maker Webhooks". It causes the event to be executed when a particular URL is called. The action which is carried out consists of the SMS service of IFTTT and sends an SMS to the mobile phone of the Facility Management staff with the information about a service requirement in the relevant toilet (floor, men's or women's bathroom) and the time of the service call. When you press the Dash button, you are now given the exact trigger URL that activates the applet.

![](https://dl.dropbox.com/s/fqkdgpggq0u9xil/Toilet%20IFTTT.png?dl=0)

Toilet events (send SMS to facility management):
https://maker.ifttt.com/trigger/toilet_nerf/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM

![](https://dl.dropbox.com/s/74elof388ro3so2/Toilet%20SMS.png?dl=0)

## Physical Like Button

The use case "Physical 'like' button" was similar developed to the "Service notification for restrooms". IFTTT with the "Maker Webhooks" again was used. The Google Drive service, which inserts a new line with the name of the trigger and the time in a spreadsheet in Google Drive, was selected as the action. This is how the feedback of the "Like Button" can be logged and you can count the number of the given Likes in the Spreadsheet.

![](https://dl.dropbox.com/s/ghhdzrcjfpkuwvv/Feedback%20IFTTT.png?dl=0)

Poster events (add new line to spreadsheet in Google Drive):
https://maker.ifttt.com/trigger/poster_gillette/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM
https://maker.ifttt.com/trigger/poster_brabantia/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM

![](https://dl.dropbox.com/s/peppn9s4psjqs76/Spreadsheet%20Feedback.JPG?dl=0)

## Screen Control

For the purpose of "Screen control", no IFTTT service was used because no internet connection is neccessary to achieve the desired goal. Several images were placed in a folder on the raspberry pi for demonstration purposes, which are intended to display the contents of the info screen. Looping through the images was controlled via a small sh-script.

![](https://dl.dropbox.com/s/z59r6i5lt2110mc/Presentation.gif?dl=0)
