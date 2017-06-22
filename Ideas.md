# Step 1: Collecting Ideas

At the beginning of the project a **brainstorming** took place to find basic applications for IoT-based services in the university environment. The following IoT solutions were considered by the team:

1. **Service discovery using Beacons**: Using the beacons, lecture notes which are currently required and room scheduling plans should be called up via a smartphone.
1. **Sensors such as motion sensors, temperature sensors**: The sensors should recognize movements in the lecture rooms and indicate by means of an LED status light in front of the lecture rooms whether a room is already occupied. Furthermore, the sensors should be used to determine whether parking spaces are already occupied.
1. **Amazon Dash-Buttons to Trigger Internet-based services**: The Dash buttons should be used to inform about certain events (for example, a service message to the Facility Management in case of clogged toilets).
1. **Audio-transcription using Amazon Alexa**: This could be used to document, transcribe or stream a lecture at a university for late-coming or early-leaving students.

After internal vote the team **agreed to flesh out** the ideas 1, 3 and 2.

A **meeting before the actual Hackathon** was held to evaluate the application ideas with all the teams participating in the Hackathon and the supervising professor. At this event **the team decided to develop use cases based on the Dash Button** to collect feedback and for service invocations since applications with Dash Button were said to be very exciting and achievable within a two day-Hackathon by the other members of the meeting. Furthermore, other teams had already covered different IoT devices (e.g. sensors).

Subsequently, each team member came up with two specific **use cases** for Dash Buttons and documented them as a **value proposition canvas** to show the business-relevant contributions of the services in the university environment.

# Step 2: Use cases for the Dash Button

### One-click feedback for lectures (Daniel)
![](https://dl.dropbox.com/s/ao37yr9vcxsn1zd/Canvas%20Feedback%20for%20lectures.JPG?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/ao37yr9vcxsn1zd/Canvas%20Feedback%20for%20lectures.JPG?dl=0)

### Service notification for restrooms (Daniel)
![](https://dl.dropboxusercontent.com/s/rbm9yyg0sk12i3v/Canvas%20Restroom.JPG?dl=0)
[Click to enlarge](https://dl.dropboxusercontent.com/s/rbm9yyg0sk12i3v/Canvas%20Restroom.JPG?dl=0)

### Notification for empty coffee material (Paulina)
![](https://dl.dropbox.com/s/a0t2qlbwnqn0jpb/empty_coffee.jpg?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/a0t2qlbwnqn0jpb/empty_coffee.jpg?dl=0)

### Access for people with wheelchair (Paulina)
![](https://dl.dropbox.com/s/rlapwqt6u0ynkzq/physical_disabilities.jpg?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/rlapwqt6u0ynkzq/physical_disabilities.jpg?dl=0)

### Physical 'like' button (Jens)
![](https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/vpc1.png)
[Click to enlarge](https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/vpc1.png)

### Screen control (Jens)
![](https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/vpc2.png)
[Click to enlarge](https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/vpc2.png)

### Anonymized/randomized Check-in/Check-out (Max)
![](https://dl.dropbox.com/s/y0errr5newvtfnn/Check-in%3A-out.jpg?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/y0errr5newvtfnn/Check-in%3A-out.jpg?dl=0)

### Dishwasher (Max)
![](https://dl.dropbox.com/s/brspbbouto4eggv/Dishwasher.jpg?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/brspbbouto4eggv/Dishwasher.jpg?dl=0)

### Waiter On-Click service (Jonas)
![](https://dl.dropbox.com/s/ioywvah1slzbn1k/Waiter.jpg?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/ioywvah1slzbn1k/Waiter.jpg?dl=0)

### Cab On-Click service (Jonas)
![](https://dl.dropbox.com/s/9ottfwxtiearyds/Cab.jpg?dl=0)
[Click to enlarge](https://dl.dropbox.com/s/9ottfwxtiearyds/Cab.jpg?dl=0)

# Step 3: Classifaction of use cases and final decision

All the use cases we developed can be divided into three groups based on similar technical implementations:
* **Call a service:** After pressing the Dash button a certain person is notifed that his/her action is required
* **Feedback:** Pressing the Dash button is means of giving feedback (e.g. 'like') which is documented (e.g. in a spreadsheet)
* **Physical control:** After pressing the Dash button an action is performed that has some impact on the physical world (sound, screen, physical device)

After a vote, it was decided to implement one application for each group. The following applications were agreed:

* **Service Calls:** Call the facility management if the toilet is soild
* **Like-button for feedback:** someone is delighted by a poster and gives positive feedback by clicken the dash butto
* **Physical Control:** ViewSwitcher TV Foyer (switching to the next slide of a PowerPoint presentation) 