![blabla](https://photos-2.dropbox.com/t/2/AABEDig1-xRbRjtL-auYiZHeX1-Cjf6nwoHzJkfK19wmFA/12/619692695/png/32x32/3/1497358800/0/2/dashbutton.png/EP-hioIFGAsgAigC/mwLQ0m4hYtSZE0Ar_zklUesuRvNiSPBxiLA3kc0_TwA?dl=0&size=2048x1536&size_mode=3)

A separate MVP was created for each use case. 
* The requirements for the notification service consists of sending a message (SMS or e-mail) after clicking the button. 
* The feedback function should count the clicks of the button. To this end, all button clicks are to be written into a spreadsheet which is freely accessible to users of the service. 
* For the screen control, an action is to be executed on a computer which can interpose between different images. To achieve this, it is sufficient to trigger a send-key command via the Dash button.

For the use case "Physical like Button" and the "Screen Control", we have to wait at least 40 seconds before we can register the next click on the Dash button. Further hacking events could try to solve this hardware based issue in the Amazon Dash buttons.