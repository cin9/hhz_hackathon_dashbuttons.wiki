
## Classification as IoT Architecture

The following picture shows the high-level architecture of our project by combining the 3 applications: 
<br>

<img src="https://github.com/cin9/hhz_hackathon_dashbuttons/blob/master/Dashbutton%40HHZ%20Architecture.jpg" width="700">

Figure 1: Dashbutton@HHZ Architecture

The picture below shows the IoT Reference Architecture proposed by WSO2. We can map the Dash buttons to the collection of devices which communicate over lightweight protocols with a message broker. In our case the Raspberry Pi is taking over this role and serves as Device Manager. Moreover it does a part of the event processing, in conjunction with the IFTTT web service. The mobile devices and Google Drive service represent the Web / Portal and dahsboard units according to the IoT reference architecture. Identity and Access Management was not implemented as part of the MVP in our project.
<br>
<br>
<img src="https://docs.wso2.com/download/attachments/57753428/WSO2-IoTS-Reference-Architecture.png?version=1&modificationDate=1464589878000&api=v2" width="700">
<br>
Figure 2: A Reference Architecture for IoT proposed by WSO2, Source: http://www.wso2.com

## Design and Development process

A hackathon is an event that utilizes the agile methodology of software development. "A hackathon is a highly engaging, continuous event in which people in small groups produce working software prototypes in a limited amount of time." ["What are Hackathons for?", IEEE Software, vol. 32, no. , pp. 60-67, Sept.-Oct. 2015]
The following picture outlines the process including preparation and rework.
<br>
<br>
<img src="https://csdl-images.computer.org/mags/so/2015/05/figures/mso20150500601.gif" width="800">
<br>
Figure 3: Hackathon process, Source: "What are Hackathons for?", IEEE Software, vol. 32, no. , pp. 60-67, Sept.-Oct. 2015
<br>
<br>
During the Pre-hackathon ideas have been created resulting in a value proposition canvas describing each idea. Team rsponsibilities have been assigned during the preparation meetings. During the 2 days of the Hackathon three selected ideas have been implemented in an iterative approach. Pair programming is an agile software development technique has been used and Codereviews have been performed regularily by team members.

## IoT Design Methods

### Hackathon

Our project was developed in the course of an IoT-Hackathon at the HHZ Research Center in Boeblingen, which took place for two days where students worked intensively together. Five students contributed during the hackathon, each one was assigned a dedicated area of the project. There was also vivid exchange with students of other teams who worked on similar projects, which helped to find solutions to common issues more quickly. A dedicated area inside the building was beneficial for brainstorming ideas and finding creative solutions.

### Living Lab

The project was conducted in the course of a living lab. The ideas behind this research method is user-centric, experimental research and the exploration of new ideas. The environment provided all the technical equipment and room conditions to explore and experimentally develop new applications. 
 

As our projects should be part of a living lab we followed the living lab process:

1)	Co-Creation: During a brainstorming session, each team member came up with a value proposition canvas visualizing two digital services incorporating Amazon’s Dash Buttons. The services arise from real-world problems, found in day-to-day university.
Each team member was actively contributing to the project implementation.
2)	Exploration: After all the ideas have been ranked, we started experimenting with the Toilet-Dash button service. Is this phase we set up a test environment capable to operate with Dash buttons. The installed hardware and software environment resulted at this phase.
3)	Experimentation: As part of the living lab the service has been implemented to a ready-to-use state at the HHZ. The service was fully implemented and ready to be tested by external users. All results have been presented to all the hackathon teams at the end of the second day.
4)	Evaluation: After an adequate test phase the, an evaluation by students and personnel of the HHZ would be possible in order to assess the service and decide on a long-term usage in the facility. Improvements would lead to another cycle in the living lab process.



## IoT Design Principles

The goal is to find principles that manifest common methods and behaviors across various applications, to use and validate them. 
Upon the design of the architecture the following IoT design principles were implemented:
1)	Invisibility: The infrastructure behind the dash buttons is not visible to the user. No interaction (UI) with any of the other components is need from a user perspective.
2)	Manual override: The user initiates a predefined process by pressing the dash button. A manual override is not provided or necessary in this case.
3)	Feedback: The user initiated action will be signaled by a LED lights built into the Dash button. It will provide a basic traceability of the initiated action but still not reveal the details of the process (keeping invisibility).
4)	Observation and Automation: To keep regular cleaning intervals, the cleaning-request would be sent out repeatedly after a predefined time period has been elapsed.
5)	Metaphors: The automatically initiated cleaning request would simulate a user requesting the service. The cleaning personnel would not be able to distinguish between a regular and user-initiated request.


