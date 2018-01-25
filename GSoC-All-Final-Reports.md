[Medha Chakravarthula 2016](#medha-chakravarthula-2016)  
[Tahirih Natang 2016](#tahirih-natang-2016)  

# Medha Chakravarthula 2016

### Project Overview - Mobile App Control Center
The Mobile App Control Center (MACC) acts as a server-side platform for the Peace Corps mobile applications. The project was first started in 2014, to implement an infoHub from Malaria applications to MACC. The project enables the Peace Corps from the Headquaters to send information through mobile applications
My mentors were Neetu Jain, Angel Tian, and Irish Medina.
This is the list of all my commits in the past 4 months [here](https://github.com/systers/app-web-server/commits?author=medhach).

### Project Goals and Accomplishments
According to my proposal, I had the following goals to accomplish -
1. Remove PeaceTrack application from MACC
* The task was to get rid of Peace Track application from the server since the mobile applications are not running now, and has been accomplished.
2. Add PCSA application to MACC
* The task was to entirely integrate PCSA applications with MACC by making the app dynamic.
* I have implemented this feature for 3 categories out of 6 in the PCSA application. Now Peace Corps headquarters can add, edit, or delete posts to be shown in PCSA.
* Unit testing of the API is done, but integration testing has to be done.
* Since the requirements were confirmed a little later in time, it was hard to finish the entire task.
* Added API documentation, PCSA-MACC integration documentation.

A few additional contributions of mine included -

1. Add Login functionality in Malaria applications
* The patients details signing up on the malaria application are stored on the MACC database, in order to have one database for applications on different platforms (Android and iOS).
2. Fix issues from last year
* Made the application more modular by adding new Django apps for specific functionalities like profile, signup
* Changed the Peace Corps logo with the new logo

### Challenges
The main challenge for my project was to get proper requirements from the Peace Corps, at which I partly failed, but backed up in the end. Other challenges include learning Django, rest framework, bootstrap and a little Python, which were very new to me 5 months ago.

### Take - Aways
There are many things that I'd take away from GSoC with Systers this year. This program has shaped my life differently. I could never imagine myself working on weekly goals and attending meetings with mentors and giving them updates on a weekly basis. I was very lucky to have 3 very helpful mentors who were always there for me whenever I asked for helpn so I will take away from them the mentor-ship qualities. I am also taking away with me all my knowledge on web app development with me. I will continue to contribute to OpenSource and hopefully will be selected for GSoC next year as well! 

### Overall Experience
Being a mobile app developer myself, this project had all the new technologies that I got to learn as a part of GSoC. It was very interesting to be working on a real time project and I tried my best to accomplish all my goals. My mentors were very friendly and helpful throughout, and I couldn't be more thankful to be their mentee. GSoC has opened up a different perspective of mine toward Open Source, by which I have decided to be contributing to FOSS for as long as possible. I also have improved my skills in communication, as my project required me to keep in touch with all other PC mobile app developers and mentors.


# Tahirih Natang 2016
### Introduction
Automated testing is an extremely useful bug-killing tool for the modern Web developer. My task was to extend the already existing collection of tests – test suite – for the Mobile App Control Center(MACC).  
### Mobile App Control Center(MACC):
It is a web application that manages data of some Peace Corp mobile applications. In addition to managing mobile app data, the mobile app control center is where HQ can upload important information and transmit to mobile applications. Particularly for emergency information that needs to get to Volunteers that do not always have Internet connectivity
### Goals:
The project was aimed at extending the automated test suite for the MACC which is one of the many projects undertaken by Systers, an Anita Borg Institute Community. The objective of this project is to create, maintain, and execute automated tests for thesame. The project's main goal is to have reusable and automated scripts for regression testing

### Tools and Technologies:
Language: Java  
Selenium (Junit Test, Testng Framework)  
Firebug  
Jmeter  
Jenkins  
IDE: Eclipse  
Version Control: Github  
Web Browser: Firefox, chrome, safari and Internet Explorer  
O.S: Ubuntu 15.10  

### Deliverables

1. **Extended Test Automation Framework with PageObject.** The old code-base still had some structural implementation not separated from its functional implementation. Refactoring these parts of the code  now gives the entire project a POM feel.
2. **Cover all Test Cases for PeaceTrack(PSCA) app.** MACC has two parts, Malaria Prevention app and the Peace Track App.  I covered all the possible test cases PSCA app which included test cases for adding post, viewing post, deleting posts, and editing post. Form validations were also covered including links and image verifications.
3. **Extended Test Case on Malaria app.** Some work had already been done by the previous year GSoC student. I simple did some code refining and extended a few test classes.
4. **Added Cross-Browser Compatibility for Firefox, Chrome, Safari, Internet Explorer browsers and Multi-Threading.** Initially the test framework supported only firefox browser. To that effect I extended the test framework to run on  Firefox, Chrome, Safari, Internet Explorer browsers.
5. **Implemented Parallel testing.** With the use of Selenium Grid I was able to run the same test case on multiple browsers at the same time.
6. **Run Load and Performance on Mobile App Control Centre using Jmeter.**
7. **Started continuous Integration and deployment with Jenkins** 

### Future Work
Security Test to identify potential vulnerabilities.  
Usability Testing on Mobile App Control Centre  
Continue work on continuous Integration and deployment