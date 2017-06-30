## Product 1: Dash Button for Clean Facilities
<img src="https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/mvp1.png" width="500">

### Physical Dimension
A Raspberry Pi and one Dash Button for each facility (usually two or three: facilites for male, female and disabled persons).

### Service Dimension
After clicking the Dash button the facility management is informed and the room gets cleaned.

### Technical Dimension
After clicking the Dash button a command is sent to IFTTT which triggers an SMS message which is sent to a pre-defined telephone number. The SMS contains the room number, time and the room news to be checked/cleaned.

<img src="https://dl.dropbox.com/s/6t763b2dsegvyuv/Foto%2013.06.17%2C%2017%2017%2007.jpg?dl=0" width="500">

### Business Dimension

**Use Case:**

Cogged toilets and sinks, missing paper and dirty restrooms in general are an annoyance for visitors, employees and students and have a negative impact on the image of the HHZ. Because often a lot of time passes between the inspections of the restrooms by the Facility Management, these problems persist over a longer period of time and can be an annoyance for the same persons again. The person in charge to be contacted in case of need is usually unclear and/or associated with additional expenses. On the other hand, the fact that few lectures are held at various times at the HHZ make it difficult for the Facility Management to efficiently plan control procedures and to avoid superfluous ones. An efficient and cost-effective solution to this problem is to attach a Dash button in each toilet. When the Dash button is pressed, an online service is triggered which sends information on the cleaning requirement directly to the Facility Management's smartphone via push message.

**Business Model Canvas:**

![](https://dl.dropbox.com/s/k8kl2v3z0v9uysb/Business%20Model%20Canvas%20Toilet.png?dl=0)

## Product 2: Dash Button to switch View of a Screen
<img src="https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/mvp3.png" width="500">

### Physical Dimension
A Raspberry Pi which is connected to the screen and one Dash Button.

### Service Dimension
On each click of the button the computer simply cycles through different images. 

### Technical Dimension
Clicking the button triggers an event on the computer which makes it change the current view. This is achieved simply by sending a key-command (in our case a mouse click).
For the use case "Physical like Button" and the "Screen Control", we have to wait at least 40 seconds before we can register the next click on the Dash button. Further hacking events could try to solve this hardware based issue in the Amazon Dash buttons.

### Business Dimension

**Use Case:**

An information screen is found in the lobby of the HHZ. It has no control input and only cycles through different slides. Thus viewers have to wait for the desired information to show up and can't stop at the desired slides to have enough time to read it thoroughly.
A simple but effective solution to this problem is attaching a Dasg button near the screen. Every time a person pushes the button, the view changes to the next slide and the automatic change of view is timed out for 2 minutes.

![](https://dl.dropbox.com/s/na1a7geyhpcq8aa/usecaseinfoscreen.png?dl=0)

**Business Model Canvas:**

![](https://dl.dropbox.com/s/lvj3iy8ehwpjui3/Business%20Model%20Canvas%20infoscreen.png?dl=0)

## Product 3: Dash Button as 'like' Button for a Poster Session
<img src="https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/mvp2.png" width="500">

### Physical Dimension
A Raspberry Pi and one Dash Button for each poster.

### Service Dimension
The feedback function counts the clicks of the button (one for each poster), thereby making them easily comparable.

### Technical Dimension
After clicking the Dash button a command is sent to IFTTT which writes an entry into a spreadsheet on Google drive. This file is openly accesible to the host of the poster session.

An information screen is found in the lobby of the HHZ. It has no control input and only cycles through different slides. Thus viewers have to wait for the desired information to show up and can't stop at the desired slides to have enough time to read it thoroughly.
A simple but effective solution to this problem is attaching a Dasg button near the screen. Every time a person pushes the button, the view changes to the next slide and the automatic change of view is timed out for 2 minutes.

### Business Dimension

**Use Case:**

A poster session is a typical event on scientific conferences. Beneath every poster a „Like“-button is attached and clearly marked as such. Every time the button is pushed the „Like“-count of this poster increases by one, thus offering a simple means of collecting opinion of the conference visitors.
A „Best Poster Award“ is given for the poster which has acquired the most „Likes“ at the end of the conference. This can be an incentive to create a particularly good poster and thus increase the quality of the conference contributions. The „Likes“ can also be an simple but helpful feedback for each poster creator, showing a degree of „general interest“.

![](https://dl.dropbox.com/s/26tf1wmdegiyk9a/Use%20Case%20Poster%20Session.png?dl=0)

**Business Model Canvas:**

The following illustration shows how a business model can be derived from the use case. The increase in customer value is clearly evident.

![](https://dl.dropbox.com/s/c63tyori516xsaa/Business%20Model%20Canvas%20Like-Button.png?dl=0)

## Contribution to the Value Chain

For the **Product 1 "Dash Button for Clean Facilities"** we will briefly outline its applicableness in all kind of firms and organizations by showing how the proposed solution can add value to each step of the IoT Value Chain.

Companies can use the IoT technology to automate low level management by collecting a simple "One-Click" User feedback. According to E. Fleisch ("What is the Internet of Things?", January 2014) an IoT-technology can "drastically reduce the cycle time of an operational management cycle" with the three steps "do" (perform a task), "check" (measuring a state) and "act" (sending a notification). This is achieved by automating the "check"-step and often also the "act"-step. Initially the user-feedback by a button-press provides a quality measurement of the messy state ("Is the facility really dirty?") and hence create a relevant real-world event ("dirty facility") which will trigger a correction through a notification delivery to the service personnel. The organization's infrastructure will be optimized through better services. Regular cleaning intervals could be reduced and replaced by "cleaning-on-demand". The benefits would be

* Service when really needed
* more effective and quicker cleaning
* happier workforce through a more pleasant stay in the restroom area
* cost for regular service can be reduced (cleaning personnel can be utilized according to real needs) 

The Support Activities **“Firm Infrastructure”** and **“Human Resource Management”** will profit from the IoT Service and thus support all steps down the value chain:


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/Porter_Value_Chain.png/750px-Porter_Value_Chain.png" width="500">

Value Chain Components, Source: Wikipedia

As another important aspect the information flow of delivering the "dirty"-event to the service personnel will avoid media breaks too. How does the information flow look like before? A staff member does regularly check/clean the facilities and collect data on a paper sheet, which will later on digitalized in the facility office for verification. This slow and error-prone process can be digitalized by our IoT application, initiated by a simple button press of the user. 

***

**Product 2 "Dash Button to switch View of a Screen"** can also be applicable to all kinds of public or semi-public or private buildings like stations, museums or entrance halls of companies.

The overall customer experience will benefit from the ability to control the information screen by a Dash button and thus strengthening the customer relationship. Cost savings are also possible:

* Customers don't have to wait for the desired information
* Customers can read in their own reading rate
* The Dash button-solution is much cheaper than elaborated control panels with similar functionalities
* By being able to cycle through slides, more slides can be presented and thus the number of information screens can be reduced

The Primary Activity **"Marketing & Sales"** as well as the support Activitiy **“Firm Infrastructure”** can benefit from this service.

***

The use of a **"physical like-button" (Product 3)** is not restricted to poster sessions or the university context in general, but can also be adopted in all kinds of organizations to obtain more feedback in a cost-effective way:

- Thanks to the very simple way of giving feedback, the number of feedbacks will likely increase
- Feedback is immediately recorded digitally and does not need to be transmitted
- Staff can be reduced since no one have to be present to receive the feedback
- Thanks to the increasing number of feedbacks the company's own services and products can be improved and better adapted to the customers' requirements

The two Primary Activities **"Marketing & Sales"** and **“Service”** would benefit the most from the physical like button.