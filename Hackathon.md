1.  First, we used a router with a unique WiFi SSID and connected a Smartphone to that router. With the Amazon Shopping App on the same Smartphone, we set up the Amazon Dash Button (thereby connecting it to the same WiFi the Smartphone is using). To avoid buying products on Amazon each time we press the button, we skiped the last step in the Dash Button Setup and didn't chose a product to buy.

1.  In a second step, we switched off the router and set up a Raspberry Pi, connected it to the internet and set up a Hotspot. The Hotspot had the same WiFi SSID as the previously used router. Therefore the Dash Button can connect to that WiFi. To prevent communication with Amazon servers and the dash buttons, the Hotspot connects only to a local network with the Raspberry Pi. With Wireshark we got the MAC-Address from the Dash-Button after invoking it.

1.  Now we have to listen to the ARP signal from the Dash Button when pressed. For this puropose we used the python script from the following website:
https://blog.thesen.eu/aktuellen-dash-button-oder-ariel-etc-von-amazon-jk29lp-mit-dem-raspberry-pi-nutzen-hacken/

1.  When the ARP signal from the dash-button is received by the script, a URL is invoked. This URL leads to the "If this then that"-Webservice and an applet is executed. This applet is used to trigger the service, which can be e.g. sending an SMS to the Faciliy Manager.


[[Setup Dash Button]]

[[Service implementation with IFTTT]]