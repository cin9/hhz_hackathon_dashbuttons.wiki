# Amazon Dash Button
### What is the Amazon Dash Button?
"Amazon Dash Button is a Wi-Fi connected device that reorders your favorite product with the press of a button. Each Dash Button is paired with a product of your choice, which is selected through the Amazon App on your Android or iOS smartphone during the set-up process." 
--Amazon.com

### How is it used? (as intended by Amazon ;) )
Usually it goes like this:
* buy a DashB for a specific company/product on Amazon
* use your Android/iOS phone with Bluetooth and installed Amazon-App to configure the DashB
  * configure the WLAN connection for the DashB
  * choose the specific product you wish to buy on click
* click the DashB to order a product

### Technical details

A very thorough analysis of the DashB and all its components is found here:

https://media.ccc.de/v/33c3-8398-shining_some_light_on_the_amazon_dash_button

<img src="https://dl.dropbox.com/s/6t763b2dsegvyuv/Foto%2013.06.17%2C%2017%2017%2007.jpg?dl=0" width="500">

# Raspberry Pi V3

### What is a Raspberry Pi?

"The Raspberry Pi is a credit-card-sized computer that plugs into your TV and a keyboard. It is a capable little computer which can be used in electronics projects, and for many of the things that your desktop PC does, like spreadsheets, word processing, browsing the internet, and playing games. It also plays high-definition video. We want to see it being used by adults and children all over the world to learn programming and digital making." 
--raspberrypi.org

### Technical Details

Find the technical specifications here:

https://www.raspberrypi.org/products/raspberry-pi-3-model-b/

# IFTTT

### What is IFTTT ('if this then that')?
"IFTTT is a free platform that helps you do more with all your apps and devices. [...] you can browse services and turn on Applets.  Applets connect the different services on IFTTT. For example, you can back up your Instagrams to Dropbox, have your lights turn on when you enter your home, or automatically send your team a Slack message when you’re on your way into work." 
--ifttt.com

### How does it work?
Each "Applet" has the format:

`IF <event happens> THEN <do some action>`

An `<event>` might be something as simple as "every morning at 0600 hours".
An `<action>` might be "send my the weather forecast by email".

In our case it is rather:

IF a certain URL is called THEN send a SMS message