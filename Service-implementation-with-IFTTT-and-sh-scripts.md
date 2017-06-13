The "If This Than That" (IFTTT) web service was used to implement the use case "Service notification for restrooms". For this purpose, a new so-called applet was created. This applet was created with the trigger "Maker Webhooks". It causes the event to be executed when a particular URL is called. The action which is carried out consists of the SMS service of IFTTT and sends an SMS to the mobile phone of the Facility Management staff with the information about a service requirement in the relevant toilet (floor, men's or women's bathroom) and the time of the service call. When you press the Dash button, you are now given the exact trigger URL that activates the applet.

![](https://dl.dropbox.com/s/fqkdgpggq0u9xil/Toilet%20IFTTT.png?dl=0)

Toilet events (send SMS to facility management):
https://maker.ifttt.com/trigger/toilet_nerf/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM

![](https://dl.dropbox.com/s/74elof388ro3so2/Toilet%20SMS.png?dl=0)

The use case "Physical 'like' button" was similar developed to the "Service notification for restrooms". IFTTT with the "Maker Webhooks" again was used. The Google Drive service, which inserts a new line with the name of the trigger and the time in a spreadsheet in Google Drive, was selected as the action. This is how the feedback of the "Like Button" can be logged and you can count the number of the given Likes in the Spreadsheet.

![](https://dl.dropbox.com/s/ghhdzrcjfpkuwvv/Feedback%20IFTTT.png?dl=0)

Poster events (add new line to spreadsheet in Google Drive):
https://maker.ifttt.com/trigger/poster_gillette/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM
https://maker.ifttt.com/trigger/poster_brabantia/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM

![](https://dl.dropbox.com/s/peppn9s4psjqs76/Spreadsheet%20Feedback.JPG?dl=0)

For the purpose of "Screen control", no IFTTT service was used because no internet connection is neccessary to achieve the desired goal. Several images were placed in a folder on the raspberry pi for demonstration purposes, which are intended to display the contents of the info screen. Looping through the images was controlled via a small sh-script.

![](https://dl.dropbox.com/s/irayfcp9lkupfiz/Screen%20control.gif?dl=0)
