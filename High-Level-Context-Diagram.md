# High-Level Context Diagram

![ContextDiagram](https://user-images.githubusercontent.com/86052891/167953514-4b921592-9e97-4360-8075-8e4f3e1f383d.png)

# User Personas

## Circle Admin
The circle admin will be managing the circles created by him. He will also be a user of the product and use all the functionality any other user would use. The operations that he can perform are

* Invite people to the circle
* Monitor the number of cases in his/her location. 
* Self-report the location visited

## User
The user of our product is the residents of New York State. Our users can be categorized into subgroups like Students, Employees, and Friends and Families.

* Students can track the number of Covid cases in their colleges and universities.
* The employees can be a part of their organization circle and get Covid related updates of their organization
* The friends and family can track the people whom they have been in contact with and receive alerts if they are exposed to Covid.

## Admin
The administrator of the website will have below responsibilities 

* The admin will send alerts to the users who have been exposed to Covid.
* Monitor Covid cases surge in New York State.
* Authenticate user's data while user signing up for the website.
* Provide support to users if they encounter any problem while accessing the website.

## New York Times Data source
New York Times Covid-19 Tracking Data has Metadata like Mask Usage, Cases on Colleges and Universities, Averages and Anomalies, Live Data, Percentage of people vaccinated, Historical and Open-source data. This will be the database for our application which will contain the data and will also serve as a database system

# Epics

## Real-Time Data Update
The data which is given as an input to the application will update in real-time into the database system. For eg if a user updates their vaccination status, locations, etc. it will be updated into the database in real-time.

* As a user, I should be able to access real-time data so that I can plan ahead and receive alerts if I am at risk.

## Attaching Policies 
A circle admin will be able to add users into a circle upon invitation. They will allow users from a particular circle to get access to the information, but not show it to other circles. For Example: if a workspace circle requires users to share vax status, users will need to allow that, but can decline to show it to other circles.

* As an admin, I should be able to set access management policies for each circle so that objective of the circle is satisfied.
* As a user, I should be able to accept or decline circle policies so that I don't share sensitive information with someone I don't want to. 

## Create/Join Circles
Circles conveniently allow people within the same bubble of interaction to be grouped in one place, providing easy tracking and monitoring functionalities for the people within that group. Circle administrators can enforce their level of mandates within a circle and are also responsible for managing people in them.

* As a user, I want to create circles so that I can add other users to them.
* As a circle admin, I want to attach specific policies to my circle so that it satisfies the circle objective.
* As a circle admin, I want to invite users to join my circle so that all the users in the circle can interact with each other.
* As a circle admin, I want to accept join requests of other users so that users can be added to the circle.
* As a circle admin, I want to remove certain users from my circle so that I can manage the circle as needed.
* As a user, I want to send a join request to circle admin so that I can join a particular circle.
* As a user, I want to self-report if I met anyone in a specific circle in the last few days so that I can receive an alert if that user is at risk.
* As a user, I want to receive alerts if any user in my circle is at high risk so that I can take the necessary precautions.
* As a user, I want to interact with chatbots so that I can get answers to circle-specific questions.

## Self Track
As the name suggests it allows a person to report the places they have visited over a day, this would then be used for further downstream monitoring and forecasting, which would help us classify people based on safety/vulnerability.

* As a user, I want to keep a track of where I have been within the last few days.
* As a user, I want to track which users in a specific circle I have been in contact with within the last few days.

## Monitor Cases 
With the shift to offline activities, it is important to ensure the safety of the circle that gets involved with on a day-to-day basis, which means there is a need to evaluate if you are at risk, which in turn could put someone in your circle at risk, to keep a check on this we have Monitoring which lets us evaluate the safety of a person, and thereby ensuring the safety of the circle and everyone overall.

* As a user, I want to select the graph which best suits my needs.
* As a user, I want to monitor cases around my home and workplace.
* As a user, I should be able to forecast COVID cases to plan.
* As a user, I should be able to visualize covid data interactively. 

## Alert Users
The alerts functionality will be monitoring the users based on their places visited and people they have met. If the places they have visited have high covid cases or the person they have visited is tested positive, then the application will send an alert to the user warning him about the same. 

* As a user, I want to receive alerts if anyone I met in the last few days was at risk when I met them so that I can receive alerts if I am at risk.
* As a user, I want to receive alerts when a location I visited was at high risk so that I can receive alerts if I am at risk.

## User Management
The administrator will be performing basic user authentication and user management operations like validating user email, user vax pass. Other operations like tracking the user's location, sending him alerts, managing the chatbot of a particular circle, managing circles, etc will be provided by the administrator.

* As a user, I want to sign up for the application.
* As an administrator, I want to record the signup request of the user.
* As a user, I want to upload my personal information like where I want to live, where I work, and my vaccination status.
* As an administrator, I want to keep a record of the personal information as given by the user.

## User Support
As the name suggests, the administrator will provide basic user support like managing user queries, getting users aquatinted with the website. 

* As a user, I want all my problems to be fixed using the FAQ page.
* As a user, I want to contact user support if I am facing a problem with the application.
* As an administrator, I want to make it easy for the users to contact user support.