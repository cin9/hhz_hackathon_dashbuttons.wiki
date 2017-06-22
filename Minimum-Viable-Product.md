## Product 1: Dash Button for Clean Facilities
<img src="https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/mvp1.png" width="500">

### Physical Dimension
A Raspberry Pi and one Dash Button for each facility (usually two or three: facilites for male, female and disabled persons).

### Service Dimension
After clicking the Dash button the facility management is informed and the room gets cleaned.

### Technical Dimension
After clicking the Dash button a command is sent to IFTTT which triggers an SMS message which is sent to a pre-defined telephone number. The SMS contains the room number, time and the room news to be checked/cleaned.

<img src="https://dl.dropbox.com/s/6t763b2dsegvyuv/Foto%2013.06.17%2C%2017%2017%2007.jpg?dl=0" width="500">

## Product 2: Dash Button to switch View of a Screen
<img src="https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/mvp3.png" width="500">

### Physical Dimension
A Raspberry Pi which is connected to the screen and one Dash Button.

### Service Dimension
On each click of the button the computer simply cycles through different images. 

### Technical Dimension
Clicking the button triggers an event on the computer which makes it change the current view. This is achieved simply by sending a key-command (in our case a mouse click).
For the use case "Physical like Button" and the "Screen Control", we have to wait at least 40 seconds before we can register the next click on the Dash button. Further hacking events could try to solve this hardware based issue in the Amazon Dash buttons.

## Product 3: Dash Button as 'like' Button for a Poster Session
<img src="https://raw.githubusercontent.com/cin9/hhz_hackathon_dashbuttons/master/mvp2.png" width="500">

### Physical Dimension
A Raspberry Pi and one Dash Button for each poster.

### Service Dimension
The feedback function counts the clicks of the button (one for each poster), thereby making them easily comparable.

### Technical Dimension
After clicking the Dash button a command is sent to IFTTT which writes an entry into a spreadsheet on Google drive. This file is openly accesible to the host of the poster session.


### Business Dimension

**Use Case:**

A poster session is a typical event on scientific conferences. Beneath every poster a „Like“-button is attached and clearly marked as such. Every time the button is pushed the „Like“-count of this poster increases by one, thus offering a simple means of collecting opinion of the conference visitors.
A „Best Poster Award“ is given for the poster which has acquired the most „Likes“ at the end of the conference. This can be an incentive to create a particularly good poster and thus increase the quality of the conference contributions. The „Likes“ can also be an simple but helpful feedback for each poster creator, showing a degree of „general interest“.

![](https://dl.dropbox.com/s/26tf1wmdegiyk9a/Use%20Case%20Poster%20Session.png?dl=0)

**Business Model Canvas:**

The following illustration shows how a business model can be derived from the use case. The increase in customer value is clearly evident.

![](https://dl.dropbox.com/s/c63tyori516xsaa/Business%20Model%20Canvas%20Like-Button.png?dl=0)

## Contribution to the Value Chain

For the Product 1 "Dash Button for Clean Facilities" we demonstrate its applicableness in all kind of firms and organizations by showing how the proposed solution can add value to each step of the IoT Value Chain.
The organization'S infrastructure will be optimized through better services. Regular cleaning intervals could be reduced and replaced by "cleaning-on-demand". Benefits would be

* Service when really needed
* more effective and quicker cleaning
* happier workforce through a more pleasant stay in the restroom area
* cost for regular service can be reduced (cleaning personnel can be utilized according to real needs) 

The Support Activities “Firm Infrastructure” and “Human Resource Management” will profit from the IoT Service and thus support all steps down the value chain:


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/Porter_Value_Chain.png/750px-Porter_Value_Chain.png" width="500">

Value Chain Components, Source: Wikipedia