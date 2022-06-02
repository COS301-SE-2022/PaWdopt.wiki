# SRS Document
## Introduction
 - PaWdopt is a Tinder like application to connect potential people to dogs that need to be adopted. Users will swipe on pictures of dogs with information about them such as age, size and ability and Adoption agencies or companies will swipe on people with information about them such as location, other pets and yard size. 
- This process will funnel appropriate potential users into a pool to select the best dog for them to adopt. The agency will have the final decision at the end of the day. 
- The vision for this project is to create a seamless process whereby all interactions between person and agency can happen over the app. Some objectives include creating a seamless interactive and somewhat fun process for users to find dogs to adopt. 
- Another objective includes building an ML model to gather information about a dog based strictly off of a picture, and display the information about this dog. 

## User Characteristics
- User Stories:

![image](https://user-images.githubusercontent.com/100368346/168035616-a8c8c5b0-80ab-4df7-a108-03e077d8dfc4.png)


## Functional Requirements

![UseCaseDiagram drawio](https://user-images.githubusercontent.com/69192962/168036266-461da0c5-9530-44ed-997b-e0e770397168.png)

* FR1: Users must be able to Create an account, log in and be directed to the home page.
    * 1.1 Users information must be validated and secured and a POPIA disclosure should be noted as the information is shared with companies and agencies.
* FR2: Users must be able to swipe left or right on dogs based off their personal preference.
    * 2.1 If a user swipes right on a dog their information along with the dogs information is sent to the company the dog belongs to, in order for the user to be accepted or not.
    * 2.2 If a user swipes left on the dog then a new dog should appear for the user to swipe on.
* FR3: Users should be able to change and update their information via settings
* FR4: Users should be able to have chat functionality with the companies that own the dogs they swipe right on.
* FR5: Companies should be able to swipe accept or decline on users that have swiped right on the dogs that belong to that company.
    * 5.1 Companies should be able to see all the information about that specific user.


## Service Contracts

Makes use of functional requirements, non-functional requirements, and policies.

**Functional requirements:**
* FR1: Users must be able to Create an account, log in and be directed to the home page.
* 1.1 Users information must be validated and secured and a POPIA disclosure should be noted as the information is shared with companies and agencies.
* FR2: Users must be able to swipe left or right on dogs based off their personal preference.
* 2.1 If a user swipes right on a dog their information along with the dog’s information is sent to the company the dog belongs to, for the user to be accepted or not.
* 2.2 If a user swipe left on the dog, then a new dog should appear for the user to swipe on.
* FR3: Users should be able to change and update their information via settings
* FR4: Users should be able to have chat functionality with the companies that own the dogs they swipe right on.
* FR5: Companies should be able to swipe accept or decline on users that have swiped right on the dogs that belong to that company.
* 5.1 Companies should be able to see all the information about that specific user.

**Quality requirements:**
* NFR1: All signup information must be encrypted once entered on the signup screen to conform to a security excellence policy. 
* 1.1 The database must store these encrypted values in each respective category.
* NFR2: The application must have a uniform flow of information such that the user can easily identify with to promote reliability. 
* 2.1 All information provided to the user is meaningful and accurate such as dog names, ages, verifications, etc. 
* NFR3: The application must be optimized well to increase performance and allow the user to use the application with few to no issues such as stalling or reaching parts of the application whereby the user cannot backtrack to the home page. 
* NFR4: All information can be changed by a database administrator to promote maintainability and a dashboard will be implemented so that the data can be changed by an approved party to reflect accurate information.
* NFR5: The application will be able to auto format the UI based on the screen size of the mobile device to provide ease of access and scalability.

**Policies:**
* Users must be able to exchange data (in this, scenario information about the dog) between the database provider and the respective dashboards and the main swipe functionality. The data must be secured and all login information as well. 
* All shelter information must be accurate and be a valid existing place. This will be verified using various authentication methods.
* Liked dogs should be stored in a separate collection so that the user can view all liked dogs and see pending acceptance from shelters to make the process easier.

## Class Diagram

![image](https://user-images.githubusercontent.com/100368346/168036702-cab65c2e-48da-43b5-8e27-6c9e731ba593.png)


## Quality Requirements

* NFR1: All signup information must be encrypted once entered on the signup screen to conform to a security excellence policy. 
    * 1.1 The database must store these encrypted values in each respective category.
* NFR2: The application must have a uniform flow of information such that the user can easily identify with to promote reliability. 
    * 2.1 All information provided to the user is meaningful and accurate such as dog names, ages, verifications, etc. 
* NFR3: The application must be optimized well to increase performance and allow the user to use the application with few to no issues such as stalling or reaching parts of the application whereby the user cannot backtrack to the home page. 
* NFR4: All information can be changed by a database administrator to promote maintainability and a dashboard will be implemented so that the data can be changed by an approved party to reflect accurate information.
* NFR5: The application will be able to auto format the UI based on the screen size of the mobile device to provide ease of access and scalability.

## Trace-Ability Matrix

![image](https://user-images.githubusercontent.com/69192962/168106869-fbb10d63-9f00-4844-b838-9f49325a6a7f.png)

# Architecture Requirements Document
