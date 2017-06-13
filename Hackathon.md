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
https://blog.thesen.eu/aktuellen-dash-button-oder-ariel-etc-von-amazon-jk29lp-mit-dem-raspberry-pi-nutzen-hacken/

[[View the full script]]

1.  When the ARP signal from the dash-button is received by the script, a URL is invoked. This URL leads to the "If this then that"-Webservice and an applet is executed. This applet is used to trigger the service, which can be e.g. sending an SMS to the Faciliy Manager.


[[Setup Dash Button]]

[[View IoT architecture]]

[[Service implementation with IFTTT]]