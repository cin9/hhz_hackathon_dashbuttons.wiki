The "If This Than That" web service was used to implement the UseCase "Service notification for restrooms". For this purpose, a new so-called applet was created. This applet was created with the trigger "Maker Webhooks". This causes the event to be executed when a particular URL is called. The action, which is carried out, consists of the SMS service of IFTTT and sends an SMS to the mobile phone of the Facility Management staff with the information about a service requirement in the relevant toilet (floor, men's or damentoilet) and the Time of service call. When you press the Dash button, you are now given the exact trigger URL that activates the applet.

The service "Physical 'like' button" was similar to IFTTT and the "Maker Webhooks" was used. The Google Drive service, which inserts a new line with the name of the trigger and the times in a spreadsheet in Google Drive, was selected as an action. This is how the feedback of the "Like Button" can be logged and you can see the number of the displayed Likes in the Google Spreadsheet.

https://maker.ifttt.com/trigger/{event}/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM
curl -X POST https://maker.ifttt.com/trigger/{event}/with/key/dxpJRFJ8zacPkgcM0wpjxWfYI6_ENMhjgaUmXH39ZxM
Poster events (add new line to spreadsheet in Google Drive):
poster_gillette
poster_brabantia
Toilet events (send SMS to facility management):
toilet_nerf



For the purpose of "Screen control", several images were placed in a folder on the raspberry pi for demonstration purposes, which are intended to display the contents of the info screen. The API of an ImageViewer program was controlled via a script, which showed the next picture.