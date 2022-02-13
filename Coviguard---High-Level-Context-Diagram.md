## High Level Context Diagram


![](https://github.com/gcivil-nyu-org/S2022-Team-6-repo/blob/3547f4d40042912253e740e82f378ccdf4ec836f/ContextDiagram.jpg)

## Epics

## New York Times Datasource
New York Times Covid-19 Tracking Data has Metadata like Mask Usage, Cases on Colleges and Universities, Averages and Anomalies, Live Data, Percentage of people vaccinated, Historical and Open-source data. This will be the database for our application which will contain the data and will also serve as a database system

## Real Time Data Update
The data which is given as an input to the application will update in realtime into the database system. For eg if a user updates their vaccination status, locations, etc it will be updated into the database in real time.

## Access management
As a circle admin will be able to add users into a circle upon invitation. A circle admin can moderate posts. Circle admin can allow users from a particular circle to get access to the information, but not show it to other circles. For Example: if a workspace circle requires users to share vax status, users will need to allow that, but can decline to show it to other circles.

## Circle
Circles conveniently allows people within the same bubble of interaction to be grouped together at one place, providing easy tracking and monitoring functionalities for the people within that group. Circle administrators can enforce their own level of mandates within a circle, and are also responsible for managing people in them.

* As a user, I want to create circles.
* As a circle admin, I want to invite users to join my circle.
* As a circle admin, I want to accept join requests of other users.
* As a circle admin, I want to attach specific policies to my circle.
* As a circle admin, I want to remove certain users from my circle.
* As a user, I want to send a join request to circle admin.
* As a user, I want to self-report if I met anyone in a specific circle in the last few days.
* As a user, I want to receive alerts if any user in my circle is at high risk.
* As a user, I want to interact with chatbots to get answers to circle specific questions.

## Self-tracking
As the name suggests it allows a person to report the places they have visited over a day, this would then be used for further downstream monitoring and forecasting, which would help us classify people on the basis of safety/vulnerability.

## Monitoring
With the shift to offline activities, it is important to ensure the safety of the circle that gets involved with on a day-to-day basis, which means there is a need to evaluate if you are at risk, which in turn could put someone in your circle at risk, to keep a check on this we have Monitoring which lets us evaluate the safety of a person, and thereby ensuring the safety of the circle and everyone overall.

## Alerts
The alerts functionality will be monitoring the users based on their places visited and people they have met. If the places they have visited have high covid cases or the person they have visited is tested positive, then the application will send an alert to the user warning him about the same. 

## User management
The administrator will be performing basic user authentication and user management operations like validating user email, user vax pass. Other operations like tracking the user's location, sending him alerts, managing the chatbot of a particular circle, managing circles, etc will be provided by the administrator.

## User Support
As the name suggests, the administrator will provide basic user support like managing user queries, getting users aquatinted with the website. 
