# 1 About the Amazon Dash Button
### What is the Amazon Dash Button?
"Amazon Dash Button is a Wi-Fi connected device that reorders your favorite product with the press of a button. Each Dash Button is paired with a product of your choice, which is selected through the Amazon App on your Android or iOS smartphone during the set-up process." --Amazon.com

### How is it used?
Usually it goes like this:
* buy a DashB for a specific company/product on Amazon
* use your Android/iOS phone with Bluetooth and installed Amazon-App to configure the DashB
  * configure the WLAN connection for the DashB
  * choose the specific product you wish to buy on click
* click the DashB to order a product

# 2 Hacking the Dash Button

A very thorough analysis of the DashB and all its components is found here:

https://media.ccc.de/v/33c3-8398-shining_some_light_on_the_amazon_dash_button

## Approach 1: Hardware Hack
The first idea might be to just open the button and reprogram the controller. This not so easy as was shown - e.g. by Rayko Enz on the blog 'SIC! Software GmbH' (German). We will not try this. So we will not "own" the DashB, but instead try to make use of it in another way.

## Approach 2: Building your own
Heise suggests to create your own version of a DashB: [Link](https://www.heise.de/ct/ausgabe/2017-1-Batteriebetriebene-IoT-WLAN-Buttons-selbst-bauen-und-programmieren-3573304.html).
It is cheap and certainly has its charm. However we rather want to see what can be done with the existing technology and not create something new.

## Approach 3: Listening to the DashB on WLAN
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

##

# Dash Button infrastructure at HHZ