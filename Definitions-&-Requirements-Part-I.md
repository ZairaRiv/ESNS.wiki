# **1. Introduction**
## **1.1 Purpose**
The main purpose of this is to create a school notification system by using a web application that will allow you to be updated during school emergencies, particularly dealing with school shootings. The domain of the website is: [ESNS](esns.life). These requirements are to aid in the development of the web application by providing a proper outline of priorities to be followed during various stages of development.## 

## **1.2 Scope**
ESNS is meant to be used by students and administrators alike to have the ability to report and track a live shooter. It is also meant to be able to receive live updates and allow special administration. Every user must give basic information for student and admin such as: name, school e-mail, phone number. This will allow the website to push notifications. The server and database must be able to pass location information.

# **2. Description**
## **2.1 Product Components**
There are three main components to this service: the client, the server and the database. 

### **2.1.1 The Client**
The client is not just one user, but the web application depends on the input of data from several users to be able to gather crucial information. The information the users are to be reporting is the tracking location for the shooters, and the website counts on multiple reportings of various users in order to be able to locate the perpetrator. It is the client's responsibility to communicate with the server, after they have been notified by the web application via SMS text message and/or e-mail to be aware of the shooter. Students can also have a quick saved link in order to be able to report a shooter. 

### **2.1.2 The Server**
This component is the intermediary between clients and the database. This software is responsible for processing all requests from all clients, interacting with the database, and then relaying the relevant communications to the proper clients. Particularly the information that the client will be reporting is location of the shooter. The server is always running, listening on a chosen port for incoming TCP packets from clients. A popular language for server-side programming, PHP is chosen to fill this role.

### **2.1.3 The Database**
The database stores information for student and admin contact information as well as school information (like address of school and building information). To guide the user to the correct area the website relies on the school information database to locate data. The database chosen to store information is mySQL used with PHP and JSON to pass information to the front-end. 

## **3. Requirements**
## **3.1 User Requirements**
All users (student and faculty alike) are required to provide basic contact information like phone number and e-mail for contacting purposes in case of emergency. 
Student must have mobile and/or laptop available in order to use the web application. 

## **3.2 Functional Requirements**  
**3.2.1** Users shall be able to make a report through the website.  

**3.2.2** The server shall send a text message and email to users with a link of the website and alerting them of a shooter. 
 
**3.2.3** The server shall use the user's coordinates to locate the user’s school. 

**3.2.4** The website should display a list of buildings for the person to report shooter 

**3.2.5** The website should display a list of buildings for the person to report their own location

**3.2.6** The website should display the approximate location of the shooter on a map with respect to your own location.

**3.2.7** The server shall be readily available for police to be able to better triangulate shooters location in real time. 

**3.2.8** Users should be able to report other things like domestic abuse, grand theft auto (GTA), flooding, pipe leaks, etc in a similar fashion to that of the shootings report. 

**3.2.9** Users should be able to report location without having to make a call and in an anonymous setting. 

**3.2.10** Users (students and administration) alike should be able to contact the website managers in order to report problems with the website. This should be done via a contact box that will send an actual email to the websites gmail (esns.life@gmail.com) 

**3.2.11** Users (students and administration)  should also be able to use an interactive map on the about us page to see school shootings since 2013.  


## **3.3 Performance Requirements**
The most important requirement of our whole project is a nonfunctional requirement, the performance. Being a web application wi-fi or mobile data, our web application is carefully coded so that it may waste the least amount of space, thus in case of emergency allowing the fastest amount of packet transfers to the user. 

## **3.4 Additional Requirements**
The first requirements to be done are the functional requirements. However, these requirements should also be added over time to allow for a better performing website. 

**3.4.1** Administrators should be able to look up a particular student in case of shooting. 

**3.4.2** Families registered should also have access to see where their particular student is – only in case of an actual shooting taking place. Otherwise access will be denied. 

**3.4.3** Students not on campus will not be allowed to make any reports.  

**3.4.4** Map will be cropped in order to better fit the screen for the student view. 

**3.4.5** Users will be allowed to ask for medical help.   

