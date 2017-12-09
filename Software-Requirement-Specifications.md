# Augmented Reality Based Continuous Onboarding Framework
   
## Software Requirement Specifications Version 1
***



   

Advisor: Assist. Prof. Dr. Murat YILMAZ  
Co-Advisor: Dr. Eray TÜZÜN  




İpek OHRİ 201311038  
Bora ORKUN 201311039  
H. İrem ÖGE 201311040  



### Table of Contents  

[1.      INTRODUCTION](#introduction)  
[1.1. Purpose](#purpose)   
[1.2. Scope of Project](#scope)   
[1.3. Glossary](#glossary)   
[1.4. Overview of the Document](#overview)  
[2.      OVERALL DESCRIPTION](#overalldesc)  
[2.1. Product Perspective](#productpers)  
[2.1.1. Development Methodology](#devmeth)  
[2.2. User Characteristic](#userchar)  
[3.      REQUIREMENTS SPECIFICATION](#reqspec)  
[3.1. External Interface Requirements](#exintreq)  
[3.1.1. User interfaces](#userint)  
[3.1.2. Hardware interfaces](#hardwareint)  
[3.1.3. Software interfaces](#softwareint)  
[3.1.4. Communications interfaces](#comint)  
[3.2. Functional Requirements](#funreq)  
[3.2.1. Home Screen Use Case](#homescreenusecase)  
[3.2.2. Administration Screen Use Case](#adminscreenusecase)  
[3.2.3. Developer Screen Use Case](#devscreenusecase)  
[3.2.4. Orientation Mode Use Case](#orimodeusecase)  
[3.2.5. War Room Mode Use Case](#warroommodeusecase)  
[3.3. Performance Requirement](#perreq)  
[3.4. Software System Attributes](#softwaresysatt)  
[3.4.1. Portability](#portability)  
[3.4.2. Performance](#performance)  
[3.4.3. Usability](#usability)  
[3.4.4. Availability](#availability)  
[3.4.5. Scalability](#scalability)  
[3.4.6. Security](#security)  
[3.5. Safety Requirement](#safetyreq)  
[4.      REFERENCES](#references)  



<a name="introduction"/>

# 1. INTRODUCTION 

This document is the software requirement specification document for the project titled as “Augmented Reality Based Continuous Onboarding Framework”. This system is an application that assists developers to adopt more easily to their working environment, and ultimately improve the software development process and work more efficiently.

<a name="purpose"/>

## 1.1. Purpose

The purpose of this document is describing the Augmented Reality Based Continuous Onboarding Framework. Aim of the project is combining Augmented Reality (AR) and software development workflow process and providing continuous onboarding to software practitioners while performing their daily tasks. This document contains particularized information about the project and requirements of the project. The document indicates the recognized constraints and requested software functionalities. Furthermore, the SRS document explains how users collaborate with the application, and explains how concerns of the stakeholders are met. 

<a name="scope"/>

## 1.2. Scope of Project

Software development is a process which has deep background consisting of various phases. Even though, there are different methodologies used in software development, it has never been a straightforward process. Developers should always be highly motivated and continuously focused on the project. Otherwise, they can easily be disoriented during the development process. All developers including juniors should always keep the pace of the process.

Software process is set of activities that is implemented with a structure to develop a system [1]. There are different software development models according to requirements and characteristics of a software. Some of the most used models are traditional and agile models. The traditional approach can be illustrated with the waterfall model which consisting of project phases which are performed in decided time interval and all of them follow each other after one phase is completed [2]. Pfleeger and Atlee [2] confirm that waterfall method consists of the activities which are requirement analysis, design, implementation, testing, operation and maintenance. This model is a static and linear model, in other words it is lack of agility which is a problem about waterfall model. On the other hand, agile software development provides more flexibility and changeability during the process of a software. It uses short timeboxes which last 1 to 4 weeks and it minimize the risks during the development phase [3]. The project is more likely to be used by agile methodology developers, since the process is dynamic and employees tend to be disoriented if they miss an iteration or a meeting.

By creating a combination of augmented reality (AR) with software development workflow process, the goal of this project is to provide continuous onboarding to software practitioners while performing their daily tasks. Onboarding is the process of incorporating  new employees into an organization [4]. Onboarding, in other words adaptation process of getting used to the company, new colleagues, and new projects, take some time; however, it is becoming easier with some methods and tools [5]. A new approach to onboarding process is continuous onboarding which the adaptation period never stops, it continues as the employee works in the company and it keeps him engaged to the working process. According to Leaman, the employees whom had a successful onboarding experience are more likely to stay with a company for a long period [6]. We believe that software developers should be interactively guided using AR technology on the onboarding process continuously. Similar to a GPS device that can guide you through point A to point B, our goal is to create software artifacts like navigation components, software teams may benefit from digitally enhanced working conditions provided using AR. In addition, our plan is to visualize the profile of software practitioners, their skills, their performance and progression using AR technology.  Ultimately, an aim is to collect information from a set of different sources and visualize it using AR and creating a virtual war room by putting all key stakeholders in a AR enhanced room with the motivation of producing usable software in a short amount of calendar time. This approach enables clear and quick communication/collaboration among teammates by having multiple resources to feed in war room, (ii) creates a multiple data-feeding environment where software development issues can be quickly identified and resolved with less distraction with personalized enhancement of workflow.

<a name="glossary"/>
  	
## 1.3. Glossary 

| Term  | Definition |
| ------------- | ------------- |
| **Augmented Reality (AR)**  | Augmented reality (AR) is a live direct or indirect view of a physical, real-world environment whose elements are "augmented" by computer-generated or extracted real-world sensory input such as sound, video, graphics, haptics or GPS data [7] |
| **Stakeholder** |  A person who has interest or concern in the project  |
| **War Room**  | A term represents the decision and development phase in a meeting room while a software is producing by a team.  |
| **Onboarding**  | The process of incorporating  new employees into an organization [4]  |
| **Scrum**  |  Scrum is a management and control process that cuts through complexity to focus on building products that meet business needs [8]  |
| **Workflow**  | The series of activities that are necessary to complete a task [9]  |
| **Agile Development**  | Agile software development is a conceptual framework for undertaking software engineering projects by minimizing risk and using short timeboxes 1 to 4 weeks [3]  |
| **Software Management**  | Managing software processes by planning and leading. [10]  |
| **Dashboard**  | An interface that monitorize some tools and information from multiple sources [11] |
| **Framework**  | A real or conceptual structure intended to serve as a support or guide for the building of something that expands the structure into something useful [12]  |

<a name="overview"/>

## 1.4. Overview of the Document 

This SRS is divided into subsections with numbers. Part 2 is Overall Description and it has the general concept, user types, and constraints of the system to understand it more
specifically.

Section 3. Specific Requirements defines both functional and performance requirements of the system in more detail. In order to understand the functions that the different users use, use-case diagrams are shown in this section. Also, this section contains the design constraints and software attributes of the system. 

At last, section 4 is the References where resources are stated.

<a name="overalldesc"/>

# 2.      OVERALL DESCRIPTION

The following section presents an overall description of the Augmented Reality Based Continuous Onboarding Framework. In particular, the product has been put into perspective through a detailed assessment of the system, user, and hardware interfaces.

<a name="productpers"/>

## 2.1. Product Perspective

Augmented Reality Based Continuous Onboarding Framework is an augmented reality based application project that has the purpose of adopting new software developers to their working environment, assisting developers to work more efficiently and making them able to keep trace of their projects and meeting digitally. 

<a name="devmeth"/>

## 2.1.1. Development Methodology 

During development process of this project we are planning to use scrum which is an agile development methodology.  Due to volatile requirements, agility is important for project development. In contrast to traditional software development, scrum is an agile methodology which is incremental and iterative. Development process consists of sprints which includes its own task to be performed. Each sprint has equal iteration time 30 days on average. In daily, development team has meeting less than 15 minutes which is called daily stand up meeting. In scrum, there are three main roles which are product owner, scrum master and development team. Product owner demands requirements, scrum master manages the process and development team. And the development team has the role of working on project according to plan. The advantages of scrum can be summarized as follows; First of all, as a result of agility, changes that happened in development process can handled easily. In addition to that, problems which occur during process can be negotiated immediately due to daily stand up meetings [13]. In the light of these facts, Scrum is suitable for development of this project.

<a name="userchar"/>
 
## 2.2. User Characteristic
In Augmented Reality Based Continuous Onboarding Framework, there are 2 types of users interact with the system: developers and admins.

**Developers** must be employees of HAVELSAN A.Ş., they must read and understand English language due to system language is English and must have knowledge of software development and company culture. They can use the system for onboarding and analyzing meeting histories. Developers must be registered to the system in order to use it. 

**Admins** must be employees of HAVELSAN A.Ş., they must read and understand English language due to system language is English and must have knowledge of software development and company culture. Admins must know how to use the system, a computer and/or mobile device. They can use the system for registering (authorizing) new users, unregistering users and defining new meeting rooms. They are managing the overall system so there is no incorrect information within it. The admin can manage the information for meeting rooms and developers.

<a name="reqspec"/>

# 3.      REQUIREMENTS SPECIFICATION
<a name="exintreq"/>

## 3.1. External Interface Requirements
<a name="userint"/>
 
## 3.1.1. User interfaces
The user interface will be worked on mobile devices.
<a name="hardwareint"/>

## 3.1.2. Hardware interfaces
The system will work on mobile devices, tablets, and AR compatible devices.
<a name="softwareint"/>
 
## 3.1.3. Software interfaces 
There are no external software interface requirements.
<a name="comint"/>

## 3.1.4. Communications interfaces
System shall communicate with Team Foundation Server, Microsoft Outlook, and Exchange Server via an internet connection. Data shall be transferred from these servers to the mobile device that uses the system.
<a name="funreq"/>

## 3.2. Functional Requirements
<a name="homescreenusecase"/>

## 3.2.1. Home Screen Use Case

#### Use Case: 
Login to the application

Exit from application

#### Diagram:

![](http://i67.tinypic.com/24njkf8.png)

Figure 1: Home Screen Use Case Diagram

	
#### Brief Description:
1. Application opens, and the Home Screen welcomes all users.
2. User enters username and password to login to the system.
3. If username and password match, user logins to the system successfully.
4. After a successful login operation user is routed to the necessary screens according to his user type, either admin or developer and the screen for the type of the user is “Administration Screen “ or “Developer Screen”, respectively. 
5. If user selects “ Exit “ option, application will close.
<a name="adminscreenusecase"/>

## 3.2.2. Administration Screen Use Case

#### Use Case: 
 Unregister a user

 Register new user

 Define new meeting room

#### Diagram:
![](http://i65.tinypic.com/j9ucyp.png)

Figure 2: Administration Screen Use Case Diagram

	
#### Brief Description:
System does not accept users outside the company. Only admin can add a new user to the system. Developers, in other words standard users cannot have an access to this functionality. 
1. This page opens after a successful login operation of the admin account.
2. On the screen, there are 3 options displayed, “Register a user”, “Unregister a user”, “Define a new meeting room”
3. Admin chooses “Register a user”
3.1 Admin adds the new user using his company mail address and create a random password for the user.
3.2 Admin creates a unique image for the  user
3.3 After user is registered his/her information is taken from the servers automatically by the system.
4. Admin chooses “Unregister a user”
4.1 Admin deletes the user information from the database.
5. Admin chooses “Define a new meeting room”
5.1 Admin creates a unique image which defines the meeting room.
5.2 Inputs the information about the meeting room
5.3 System pulls the additional up-to-date data from the data source servers

Another duty of the admin that is out of the digitalized system is to print and place the images to the corresponding user’s desk or to the entrance of meeting room.
<a name="devscreenusecase"/>

## 3.2.3. Developer Screen Use Case

#### Use Case: 
Switch to the Orientation Mode

Switch to the War Room Mode

#### Diagram:
![](http://i65.tinypic.com/2wqqt6w.png)

Figure 3: Developer Screen Use Case Diagram
	
#### Brief Description:
After successful login operation, developers can start to use system by choosing the related mode. System allows developers to choose the “ Orientation Mode “ or “ War Room Mode “.
1. AR camera is opened on the screen. 
2. User selects “Orientation Mode” or “War Room Mode”
3. If “Orientation Mode” is selected, system switches to “Orientation Mode Use Case” 
4. If “War Room Mode” is selected, system switches to “War Room Mode Use Case” 
<a name="orimodeusecase"/>

## 3.2.4. Orientation Mode Use Case 

#### Use Case: 

Scan image (includes get information)

View related information

Exit from orientation


#### Diagram:

![](http://i68.tinypic.com/2n0ihyh.png)

Figure 4: Orientation Mode Use Case Diagram
#### Brief Description:

In this mode, user can access the profile information of the developer by scanning the unique image which belongs to selected developer. For every developer, a unique image is defined and exists in the system database and the information of the corresponding developer is reached from the data source servers.
1. Camera screen is opened.
2. If  an image of a developer is detected by the camera, photograph/video, team information, and development ability of the chosen developer appear on the camera screen as an AR component.
3. If user selects exit, screen turns back to developer mode.
<a name="warroommodeusecase"/>

## 3.2.5. War Room Mode Use Case
 
#### Use Case: 
Scan image (includes get information)

View related information

Exit from war room

#### Diagram
![](http://i67.tinypic.com/14cxi6r.png)

Figure 5: War Room Mode Use Case Diagram
	
#### Brief Description
In this mode, user can access the information about the meeting room by scanning the unique image which belongs to selected meeting room. For every meeting room, a unique image is defined and exists in the system database. By scanning the related image, data about the meeting room will be displayed on the camera screen..
1. Camera screen is opened.
2. If  an image of meeting room is detected by the camera, brief information is displayed on the screen about the next meeting on that meeting room.
3. If camera detects a unique image of the whiteboard after the meeting room is defined, the notes that are taken in the previous project meeting in this room will be displayed on the whiteboard.
4. If user selects exit, screen turns back to developer mode.
<a name="perreq"/>

## 3.3. Performance Requirement
System’s visual must run smoothly without any latency to keep the level of immersion high. This requirement is depended on many aspects of the user mobile device/tablet. System will be developed by using Unity3D and Vuforia; therefore, versions of Unity3D and Vuforia must support the mobile devices’/tablets’ OS. Unity3D version must be the latest version (2017.2+). For Vuforia to be worked on mobile devices/tablets; Android OS must be 4.1.x+, IOS must be 9+ [14].
<a name="softwaresysatt"/>

## 3.4. Software System attributes
<a name="portability"/>

## 3.4.1. Portability 
Augmented Reality Based Continuous Onboarding Framework is designed for mobile devices/tablets using Unity3D and Vuforia. Unity3D supports many of the mobile devices/tablets, so system can be used mobile devices/tablets if their OS versions are supported.
<a name="performance"/>

## 3.4.2. Performance
The distance between the camera and the image shall not be more than 0.5 meters to scan. Scan operation shall not be last more than 10 seconds.
<a name="usabilitiy"/>

## 3.4.3. Usability
The software is planned to be used by software engineers whom are expected to be experienced mobile device and application users. Even so, the usability should be as simple as possible since the screen of a mobile device is not big enough to place many information. New users are able to learn using the system in 5-15 minutes.
<a name="availability"/>
 
## 3.4.4. Availability
System shall be available to all its users in the company building. As long as the Team Foundation Server and Outlook server of the company are operational, system shall be able to collect with the accurate data from these servers. The servers and the internet connection of the device that uses the system shall be available while the system is working.
<a name="scalability"/>

## 3.4.5. Scalability
Multiple users can use the system with their own mobile devices, tablets and AR compatible devices. The first version of the system is planned to be used by a team of 4-6 people.
<a name="security"/>

## 3.4.6. Security
Security is one of the key elements of the project, since HAVELSAN works on defense industry, therefore company has strict rules about confidentiality. There shall be no login to the system other than the employees of the company. Also, standard users shall not access to the admin authorization pages.

<a name="safetyreq"/>
 
## 3.5. Safety Requirement
Since the system is working on mobile devices/tablets and AR devices, user must be careful while they are moving around. System may show them virtual objects or images or texts which are not real but these virtual objects, images and texts may appear on real objects. While using the system, users may not notice the real objects and these object can cause injuries. Therefore, while looking at the screen and moving, user should watch out the area and take his eyes off the screen in every few seconds to check the real environment.

As it is known, too much mobile device exposure can cause occurrence of some symptoms of radiation such as headache, insomnia, tiredness, sleep disruption, eye strain and many more [15].

<a name="references"/>

# 4.      REFERENCES

[1] "Life cycle and process models", Coursehero.com, 2017. [Online]. Available: https://www.coursehero.com/file/p1bkcfg/A-structured-set-of-activities-required-to-develop-a-software-system/. [Accessed: 08- Dec- 2017].

[2] A. Adenowo and B. Adenowo, "Software Engineering Methodologies: A Review of the Waterfall Model and ObjectOriented Approach", International Journal of Scientific & Engineering Research, , Issue 7,, vol. 4, no. 7, 2013.   
            
[3] "Software Development Methodologies", Itinfo.am, 2017. [Online]. Available: http://www.itinfo.am/eng/software-development-methodologies/. [Accessed: 08- Dec- 2017].

[4] "What Is Onboarding? - Best Practices & Process - White Paper", Icims.com, 2017. [Online]. Available: https://www.icims.com/resources/white-paper/onboarding. [Accessed: 08- Dec- 2017].

[5] M. Kosa and M. Yilmaz, "Gamifying the Onboarding Process for Novice Software Practitioners", in Systems, Software and Services Process Improvement, 2016, pp. 242-248.

[6] "3 Tips To Redesign Your Onboarding Process Into A Continuous Experience - eLearning Industry", eLearning Industry, 2017. [Online]. Available: https://elearningindustry.com/redesign-your-onboarding-process-into-a-continuous-experience-3-tips. [Accessed: 08- Dec- 2017].

[7] Schuettel, Patrick (2017). The Concise Fintech Compendium. Fribourg: School of Management Fribourg/Switzerland.

[8] "What is Scrum?", Scrum.org, 2017. [Online]. Available: https://www.scrum.org/resources/what-is-scrum. [Accessed: 08- Dec- 2017].

[9] "What is workflow? - Definition from WhatIs.com", SearchCIO, 2017. [Online]. Available: http://searchcio.techtarget.com/definition/workflow. [Accessed: 08- Dec- 2017].

[10] J. Münch, O. Armbrust, M. Kowalczyk and M. Soto, Software process definition and management. [Place of publication not identified]: Springer, 2014.

[11] "What is dashboard? - Definition from WhatIs.com", SearchCIO, 2017. [Online]. Available: http://searchcio.techtarget.com/definition/dashboard. [Accessed: 08- Dec- 2017].

[12] "What is framework? - Definition from WhatIs.com", WhatIs.com, 2017. [Online]. Available: http://whatis.techtarget.com/definition/framework. [Accessed: 08- Dec- 2017].

[13] M. Villavicencio, E. Narváez, E. Izquierdo and J. Pincay, "Learning Scrum by doing real-life projects", IEEE Global Engineering Education Conference (EDUCON), pp. 1450-1456, 2017.

[14] “Vuforia Supported Versions”, Vuforia, 2017. [Online]. Available: https://library.vuforia.com/articles/Solution/Vuforia-Supported-Versions. [Accessed: 4 December 2017].

[15] Suhag AK, Larik RS, Mangi GZ, Khan M, Abbasi SK, et al. (2016). Impact of Excessive Mobile Phone Usage on Human. Journal of Computer Science & Systems Biology, 9, 173-177. DOI:10.4172/jcsb.1000235.


