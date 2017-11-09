# **1. Introduction**
## **1.1 Purpose**
The main purpose of this is to create a school notification system by using a web application that will allow you to be updated during school emergencies, particularly dealing with school shootings. The domain of the website is: [ESNS](esns.life). These requirements are to aid in the development of the web application by providing a proper outline of priorities to be followed during various stages of development.## 

## **1.2 Scope**
ESNS is meant to be used by students and administrators alike to have the ability to report and tracker a live shooter. It is also meant to be able to receive live updates and allow special administration abilities that allows the tracking on an individual member of a campus. 
Every user must give basic information like name, school e-mail, phone number that will allow the website to push notifications. The server and database must be able to pass location information. 

# **2. Description**
## **2.1 Product Components**
There are three main components to this service: the client, the server and the database. 

### **2.1.1 The Client**
The client is not just the user, but the web application depends on the input of data from several users to be able to gather crucial information. The information the users are to be reporting is the tracking location for the shooters, and the website counts on multiple reportings of various users in order to be able to locate the perpetrator. It is the client's responsibility to communicate with the server, after they have been notified by the web application via SMS text message and/or e-mail to be aware of the shooter. Students can also have a quick saved link in order to be able to report a shooter. It should be noted that in order to report a shooter it also depends on multiple clients doing the same thing. 

### **2.1.2 The Server**
This component is the intermediary between clients and the database. This software is responsible for processing all requests from all clients, interacting with the database, and then relaying the relevant communications to the proper clients. Particularly the information that the client will be reporting is location of the shooter. The server is always running, listening on a chosen port for incoming TCP packets from clients. A popular language for server-side programming, PHP is chosen to fill this role.

### **2.1.3 The Database**
The database stores information for student and admin contact information as well as school information (like address of school and building information). To guide the user to the correct area the website relies on the school information database to locate data. The database chosen to store information is mySQL used with PHP and JSON to pass information to the front-end. 

## **3. Requirements**
## **3.1 User Requirements**
All users (student and faculty alike) are required to provide basic contact information like phone number and e-mail for contacting purposes in case of emergency. 
Student must have mobile and/or laptop available in order to use the web application. 

## **3.2 Functional Requirements**  
**3.2.1** Users shall be able to register themselves on the website.  
**3.2.2** Users shall be able to make a report through the website.  
**3.2.3** The server shall send a text message and email to users with a link of the website and alerting them of a shooter.  
**3.2.4** The server shall use the user's coordinates to locate the user.  
**3.2.5** The website should display the approximate location of the shooter on a map.  
**3.2.6** The server shall alert the police department once reports have been made.  

## **3.3 Performance Requirements**
Being a web application wi-fi or mobile data.
Our web application is carefully coded so that it may waste the least amount of space, thus in case of emergency allowing the fastest amount of packet transfers to the user. 