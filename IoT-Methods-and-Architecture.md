
## Classification as IoT architecture

Architekturbild und Einordnung

## Design and Development process
* Prozessmodellbeschreibung
* iterativ
* parallelisiert
* verteilt
* Pairprogramming
* Code Reviews
* TDD

## IoT design methods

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



## Design Principles

The goal is to find principles that manifest common methods and behaviors across various applications, to use and validate them. 
Upon the design of the architecture the following IoT-design principles were implemented:
1)	Invisibility: The infrastructure behind the dash buttons is not visible to the user. No interaction (UI) with any of the other components is need from a user perspective.
2)	Manual override: The user initiates a predefined process by pressing the dash button. A manual override is not provided or necessary in this case.
3)	Feedback: The user initiated action will be signaled by a LED lights built into the Dash button. It will provide a basic traceability of the initiated action but still not reveal the details of the process (keeping invisibility).
4)	Observation and Automation: To keep regular cleaning intervals, the cleaning-request would be sent out repeatedly after a predefined time period has been elapsed.
5)	Metaphors: The automatically initiated cleaning request would simulate a user requesting the service. The cleaning personnel would not be able to distinguish between a regular and user-initiated request.


## Contribution to the Value Chain

Applicable in all kind of firms and organizations, the proposed solution can add value to each step of the IoT Value Chain:


 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/Porter_Value_Chain.png/750px-Porter_Value_Chain.png)
Value Chain Components, Source: Wikipedia

The firm/organization infrastructure will be optimized through better services. Regular cleaning can be reduced and replaced by cleaning-on-demand. Benefits would be

* Service when needed
* more effective and quicker
* cost for regular service can be reduced (cleaning personnel can be utilized according to real need for cleaning) 

The Support Activities “Firm Infrastructure” and “Human Resource Management” will profit from the IoT Service and thus support all steps down the value chain.


