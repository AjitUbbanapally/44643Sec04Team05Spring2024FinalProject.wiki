# Welcome to the 44643Sec04Team05Spring2024FinalProject wiki!

## The Legal case Management System
Develop a legal Case Management System that will help the law firms track the case progress with our software. Its an Enterprise Resource Planning Software.

Target audience would be Law firms dealing with different case types like Intellectual Property Rights, Arbitration cases, Contract, Insurance, Conciliation etc. Law firms usually handle a specific case type or a set of few case types where they specialize in. Our ERP software when used by a law firm will be custom built to its needs where the backend functionality is mostly same but the UI and certain sets of picklists vary from firm to firm. Our Software will enable users to handle their office work on their mobile. The app would have all functionalities to add, remove, update and delete cases specific to the client.
The clients would be accepted based on their profile score. 

### Features of Application

1. Case/Matter management
2. Lead management
3. Access Governance
4. Financials involved
5. Case Repository 
6. Dashboards for easier access
7. Segregating cases into different portfolios – like Intellectual Property based, Arbitration 
8. Workflow generation – Monitoring the entire lifecycle of case - Track case at each stage
     i.e Accepted,pending,review,referred,rejected.


### Roles and Responsibilities

1. Ajit Ubbanapally – Team Leader, Full Stack developer
 - Responsible for designing the Application workflow
 - Coordinating with the Entire team and Documentation

2. Sunnith Reddy Kondam – Full Stack developer, Business Process Analyst
 - Responsible for Customizing User Interface
 - Manage the Deployment phase

3. Akshay Kumar Gupta Attuluru – Full Stack developer
 - Responsible for database design requirements
 - Documentation

4. Nanne Hussain Shaik – Full Stack Developer
 - Responsible for Integration Activities
 - Performing Unit Testing
## User Interface Design configuration

Since its an Enterprise resource planning application, the UI is so designed to cater to the Business needs.
The Navigation among different screens is as follows :
- There is an initial login screen where the User(Attorney can provide the login information), with additional feature of forgot User name , Password for easy retrieval.
- After logging in,  the dashboard page would open up -consisting of Parties, matter, Reports and Profile score.
- When user clicks on parties - the details of all clients would be showcased in list view. There is an option to search for a particular party. When we click on that party - their basic details would be shown up, which includes name, email, billing information etc. There would be another option called advanced - upon clicking on that the detailed case description view of the client would pop up.
- When we click on Matter button - all matters belonging to a particular Case type would be shown.
- When we click on Reports - we get some visualization analysis along with basic reports.
- In profile Score option,  the  Admin can provide ones basic details which will help the software compute the profile score. This would form the basis for whether the case would be accepted or not.

### UI/Prototype
![UI](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/632dbdad-99e9-4b6b-94df-1a6ec28aae6e)

### Screen1--LOGIN SCREEN

![Screen1](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/ab831aaa-18e0-4bb4-a926-45a65c588086)

### Screen2 -- DashBoard
![screen2](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/9d2c9910-817d-463d-a608-d698d463a76d)

### Screen3 -- PARTY/CLIENT INFORMATION SCREEN 
![screen3](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/915e8c89-662c-4b81-9ad3-c5881d7ac8bb)

### Screen4 -- LIST VIEW BASED ON SPECIFIC MATTER (CASE)
![screen4](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/142938211/0fda3a56-32e3-41c3-8c5c-f04f0b3e86f4)

### Screen5 -- PARTY/CLIENT RELATED BASIC DETAILS
Party Detail Page
It should have an scroll view of all the data of the party fetched from database and it should have 3 buttons at the top. The 3 buttons will be Edit, Delete and Create Matter.
Edit button should make all the above text fields editable and saving the edit should make changes to firebase. Delete should delete the record. Create Matter should redirect to a new page.

![Screen5](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/142938211/6c55dfed-301c-44f5-8e32-13a4eb149e2c)

### Screen 6 -- CLIENTS DETAILED CASE INFORMATION
![screen6](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/1ff139a1-c65f-45c7-8391-682afb37c214)

### Screen7 --  VISUALIZATION SCREEN
![Screen7](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/cd9daa26-2331-40a0-93f3-980b9d8eef0f)

### Screen8 -- Check profile check
![screen8](https://github.com/AjitUbbanapally/44643Sec04Team05Spring2024FinalProject/assets/143151335/936dce05-5e3f-42e8-8de3-cd3ccf473c92)



### Basic UI Configurations

- Configured UI of Login page
- Added functionalities, Constriants for views
- configured the dashboard page
- Configured firebase

### User Interface design
- Added additional view controllers
- Created cocoa class for each view controllers
- Implemented navigation feature between each view controllers


### Eureka framework
- added some components from Eureka Package into Matter view page

### Reset Password Page
- added reset functionality so that user can set their new password
- User can reset his passsword using email ID
- Reset page is part of the UI Navigation View

### Eureka framework
- added some components from Eureka Pachkage into Matter view page

### configured calender 
- The user can enter ones Date of birth using a scroll through option

 ### Predict score page
- Working on Machine learning model so as to train the model for predicting the profile scores based on past data.
- The input attributes used to train the machine learning model have been decided based on which the profile score would be computed and decision would be made whether to accept the case or not.

### Split view Integration
Right after successful login , in the split view various options would be available using which the legal advisor can navigfate through to the corresponding page.






