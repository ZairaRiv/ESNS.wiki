## **Website Purpose** 
### **Purpose 1.1**
The main purpose of this website is to be able to quickly locate shooter in case of a school emergency. The website will track the perpetrator by gathering information from students and administrator alike. The purpose of the map tracking the shooter is to cut down time needed to find the perpetrator. 

### **Purpose 1.2**
While the main purpose of the website is to be able to track shooter, it can also be used for other emergencies. The website also comes with a "Report Else" feature that allows you to anonymously report other incidents, like domestic abuse or an emergency that already happened. This feature works a little different than the "Report" button. 

## **Main Map**
The main map is shown on the first website, ESNS.life. This map is what allows other students to view where the shooter is. Red dots will be shown on the building(s) where reports are being made, where each dot represents a report done by a student. The more dots the more likely the shooter is in that building or surrounding areas. 

## **Anonymity**
Students will be anonymous 

## **Defining Users**
Students are considered those who are actively attending the school. This does not count in past students or students who are accepted, but not yet enrolled. Administrators are also allowed to see this information, and have more access than students do. Administrators count as any counting faculty member working at Fresno State.  

## **Reports**
Reports can be made by various ways. One way is for the student to directly report by clicking report button that will automatically send the information to be processed without being obvious to the perpetrator. This will send a report out to admin to look over and to notify the police. Once police are notified, other students and administrators will also be notified and the location of danger will also be shown to the student. Reports can also be made by the administrators, where the administrators follow a procedure similar to that of the student. Again, once police are notified students and administrators alike will be notified via text message and e-mail that there is a shooter present along with a link to the website. 


# **Website Functional Requirements**
Some of the requirements listed are to be implemented later on. 

## **Requirement 1.1**
If shooter is present on campus, student/administration must be able to report his/her location. If a student is not on campus student may not report. Website will find location of school based on coordinates.

## **Requirement 1.2**
Once location is reported, this goes to an SQL database that saves this location and pushes it back to the website using PHP to report location. 

## **Requirement 1.3**
Report button submission will trigger an email or an SMS warning that is sent to all students registered in the same school to view map tailored to their specific location. 

## **Requirement 1.4**
To view the map of reports for students it is a map cut down to fit their screen. For administration it is a full size view of the map. 

## **Requirement 1.5**
Student can also report else, which allows them to report things like domestic violence, rape, stalking, flooding, grand theft auto and pipe bursts. 

## **Requirement 1.6**
If Domestic Violence is reported and incident has just occurred student will be able to select his/her current location and then guided to 9-1-1. 

## **Requirement 1.7**
If Domestic Violence is reported and incident has not just recently occurred, website will prompt different questions based on form CalEMA 2-502 from the CA police reports. 

## **Requirement 1.8**
If Rape is reported and incident has just occurred student will be able to select his/her current location and then guided to 9-1-1. Where the incident must have been reported this way within 12 hours of the original time of incident.  

## **Requirement 1.9**
If Rape is reported and incident has not recently occurred, website will prompt different questions based on form CalEMA 2-502 from the CA police reports. If incident is less than 48 hours from when it happened, student will be given several things to follow. 

## **Requirement 1.10**
If flooding is reported via report else button, student will be prompted to select location.

## **Requirement 1.11**
If grand theft auto is reported if the incident has just occurred student will be able to select his/her current location and then guided to 9-1-1

## **Requirement 1.12**
If student is reporting grand theft auto after it will ask for your location and prompt you to fill out form 

## **Requirement 1.13**
If pipe burst is reported via report else button, student will be prompted to select location. 

## **Requirement 2.1**
Main page of the website also features a contact us button which allows users to enter issues and feedback in regard to the website. 

## **Requirement 3.1**
About us page gives a short description of the website. 
