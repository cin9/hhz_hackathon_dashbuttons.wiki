# 1 Collecting Ideas

At the beginning of the project a brainstorming took place to find basic applications for IoT-based services in the university environment. The following IoT solutions were considered by the team:

* **Service discovery using Beacons**: Using the beacons, lecture notes which are currently required and room scheduling plans should be called up via a smartphone.
* **Sensors such as motion sensors, temperature sensors**: The sensors should recognize movements in the lecture rooms and indicate by means of an LED status light in front of the lecture rooms whether a room is already occupied. Furthermore, the sensors should be used to determine whether parking spaces are already occupied.
* **Amazon Dash-Buttons to Trigger Internet-based services**: The Dash buttons should be used to inform about certain events (for example, a service message to the Facility Management in case of clogged toilets).
* **Audio-transcription using Amazon Alexa**: This could be used to document, transcribe or stream a lecture at a university for late-coming or early-leaving students.

After internal vote, three ideas were agreed to:

* Provide all necessary lecture notes by using beacons for service discovery
* Service notification to facility management in case of dirty toilets
* Motion detection in the lecture room to prevent a current lecture being disturbed (by motion sensor)

Detailed description of the ideas in the ppt-File (German).

A pre-meeting before the actual Hackathon was held to evaluate the application ideas with all the teams participating in the Hackathon and the supervising professor. At this event the team decided to develop use cases based on the Dash buttons to collect feedback and for service invocations since applications with Dash buttons was said to be very exciting and achievable within a two day-Hackathon by the other members of the pre-meeting. Furthermore, other teams had already covered different IoT devices (e.g. sensors).

Subsequently, each team member has thought about two specific services based on Dash buttons and created a business model canvas to show the business-relevant contributions of the services in the university environment.

# Business Model Canvas for each service idea

### One-click feedback for lectures
![](https://dl.dropbox.com/s/ao37yr9vcxsn1zd/Canvas%20Feedback%20for%20lectures.JPG?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/ao37yr9vcxsn1zd/Canvas%20Feedback%20for%20lectures.JPG?dl=0)


### Service notification for restrooms
![](https://dl.dropboxusercontent.com/s/rbm9yyg0sk12i3v/Canvas%20Restroom.JPG?dl=0)

### Notification for empty coffee material
![](https://dl.dropbox.com/s/a0t2qlbwnqn0jpb/empty_coffee.jpg?dl=0)

### Access for people with wheelchair
![](https://dl.dropbox.com/s/rlapwqt6u0ynkzq/physical_disabilities.jpg?dl=0)

### Physical 'like' button
@Jens

### Screen control
@Jens

### Anonymized/randomized Check-in/Check-out
![](https://dl.dropbox.com/s/y0errr5newvtfnn/Check-in%3A-out.jpg?dl=0)

### Dishwasher
![](https://dl.dropbox.com/s/brspbbouto4eggv/Dishwasher.jpg?dl=0)

### Waiter On-Click service
![](https://dl.dropbox.com/s/ioywvah1slzbn1k/Waiter.jpg?dl=0)

### Cab On-Click service
![](https://dl.dropbox.com/s/9ottfwxtiearyds/Cab.jpg?dl=0)


# Grouping of service ideas and final decision

These services could be divided into three groups based on similar technical implementations:
* Call a service: After pressing the Dash button, an e-mail or SMS is sent to notify a person who is running a service
* Physical control: After pressing the Dash button, an action on a computer is performed
* Like-button for feedback: After pressing the Dash button, an entry is made in a spreadsheet. This can be used to log feedback

After a vote, it was decided to implement one application for each group. The following applications were agreed:

* Services: Call the facility management if the toilet is soild
* Like-button for feedback: someone is delighted by a poster and gives positive feedback by clicken the dash butto
* Physical Control: ViewSwitcher TV Foyer (switching to the next slide of a PowerPoint presentation) 

# Business-related contribution of use cases

* Services:
* Like-button for feedback:
* Physical Control: