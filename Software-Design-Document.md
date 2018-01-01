
# Augmented Reality Based Continuous Onboarding Framework
   
## Software Design Document Version 1
***



   

Advisor: Assist. Prof. Dr. Murat YILMAZ  
Co-Advisor: Dr. Eray TÜZÜN  




İpek OHRİ 201311038  
Bora ORKUN 201311039  
H. İrem ÖGE 201311040



### Table of Contents  

[1.      INTRODUCTION](#introduction)  
[1.1. Purpose](#purpose)   
[1.2. Scope](#scope)   
[1.3. Glossary](#glossary)   
[1.4. Overview of the Document](#overview)
[1.5. Motivation](#motivation)  
[2.      ARCHITECTURE DESIGN](#archdesign)  
[2.1.   System Design Approach](#designapproach)
[2.1.1.   Class Diagram](#classdiagram)    
[2.2.   Architecture Design of System](#archdesignsys)
[2.2.1.   User Management](#usermanagement)
[2.2.2.   Activity Mode](#activitymode)
[2.2.2.1.  Orientation Mode](#orientmode)
[2.2.2.2.  War Room Mode](#warroommode)
[2.3.   Activity Diagram](#activitydiagram)  
[3.      USE CASE REALIZATIONS](#usecasereal)  
[3.1. Brief Description of Figure 5](#fig5desc)  
[3.1.1. Graphical User Interface (GUI)](#gui)  
[3.1.2. Environment](#environment)  
[3.1.3. Data Source](#datasource)  
[3.1.4. AR Machanism](#ARmech)
[3.1.5. User](#user)
[4.      GRAPHICAL INTERFACE DESIGN](#guidesign)  
[4.1. Overview of Interface](#overviewofinterface)  
[4.1.1. Orientation Mode Design](#ormodedesign)  
[4.1.2. War Room Mode Design](#warmodedesign)  
[4.2. Screen Images](#screenimages)
[4.3. Screen Objects and Actions](#scrobjact)  
  
[5.      REFERENCES](#references)



<a name="introduction"/>
   
# 1.    INTRODUCTION

<a name="purpose"/>

## 1.1. Purpose

The purpose of this Software Design Document is to provide the details of project titled as “Augmented Reality Based Continuous Onboarding Framework”.

The target audience is software developers and teams in HAVELSAN A.Ş. Our approach will make them able to adapt new working environment easily in terms of knowledge, skills and behaviors and reach their projects’ information digitally. The newcomers to a software process will need to learn the team’s tools, processes, culture, and the existing codebase to be maintained. They must take in a great deal of social and technical knowledge in the company. Therefore, some tools and guidance can make the onboarding process more efficient.

The goal of the project is to provide continuous onboarding (i.e. organizational socialization) to software practitioners and enhance the daily workflow of software organization which make them effective members of software development organization.

While performing their daily tasks, practitioners should collect information from a variety of different sources. Here, our aim is to visualize this information using augmented reality (AR) technology by creating a virtual war room for stakeholders. Consequently, we improve the software development process in a AR enhanced room with the motivation of producing software artifacts in a short amount of calendar time. This approach enables clear and quick communication/collaboration among teammates by having multiple resources to feed in war room creates a multiple data-feeding environment where software development issues can be quickly identified and resolved with less distraction with personalized enhancement of workflow.

<a name="scope"/>

## 1.2. Scope

This document is the description of the design of the project Augmented Reality Based Continuous Onboarding Framework.
 
Software development is a process that has deep background consisting of various phases. Even though, there are different methodologies used in software development, it has never been a straightforward process. Developers should always be highly motivated and continuously focused on the project. Otherwise, they can easily be disoriented during the development activities. All developers including juniors should always keep the pace of the process. By creating a combination of augmented reality (AR) with software development workflow process, the goal of this project is to provide continuous onboarding to software practitioners while performing their daily tasks. Onboarding is the process of incorporating new employees into an organization [1]. Onboarding, in other words adaptation process of getting used to the company, new colleagues, and new projects, take some time; however, it is becoming easier with some methods and tools [2]. A new approach to onboarding process is continuous onboarding, which the adaptation period never stops, it continues as the employee works in the company and it keeps him engaged to the working process. According to Leaman [3], the employees who had a successful onboarding experience are more likely to stay with a company for a long period. In addition, our plan is to visualize the profile of software practitioners, their skills, their performance and progression using AR technology.  Ultimately, an aim is to collect information from a set of different sources and visualize it using AR.
 
For the development, we have chosen Vuforia [4] integrated with Unity 3D platform [5] which is a game engine with 3D graphics and it is compatible with all different platforms and devices. Vuforia has been shown to be one of the leading augmented reality tools by developers, due to its remarkable features such as compatibility with popular gadgets, visuals of different kinds, perception of objects. For the coding of the project, C# language is used in Visual Studio 2017 integrated with Unity 3D.

<a name="glossary"/>

## 1.3. Glossary

| Term  | Definition |
| ------------- | ------------- |
| **Augmented Reality (AR)**  | Augmented reality (AR) is a live direct or indirect view of a physical, real-world environment whose elements are "augmented" by computer-generated or extracted real-world sensory input such as sound, video, graphics, haptics or GPS data [6] |
| **Stakeholder** |  A person who has interest or concern in the project  |
| **War Room**  | A term represents the decision and development phase in a meeting room while a software is producing by a team.  |
| **Onboarding**  | The process of incorporating  new employees into an organization [1] |
| **Scrum**  |  Scrum is a management and control process that cuts through complexity to focus on building products that meet business needs [7]  |
| **Workflow**  | The series of activities that are necessary to complete a task [8]  |
| **Agile Development**  | Agile software development is a conceptual framework for undertaking software engineering projects by minimizing risk and using short timeboxes 1 to 4 weeks [9] |
| **Software Management**  | Managing software processes by planning and leading. [10]  |
| **Dashboard**  | An interface that monitorize some tools and information from multiple sources [11] |
| **Framework**  | A real or conceptual structure intended to serve as a support or guide for the building of something that expands the structure into something useful [12]  |
| **Technical Debt**  | The consequence of implementing partial or quick software development solutions instead of time-consuming, yet more effective, long-term solutions [13]  |


<a name="overview"/>

## 1.4. Overview of the Document

The SDD is divided into subsections with numbers. Chapters and their brief content is explained below.

Section 2 is the Architectural Design that explains the general architecture of the system by class diagram, activity diagram and design elements of the system.

Section 3 demonstrates the Use Case Realizations. It contains the general GUI design of the system, block diagram of the use cases that is described in the SRS document.

Section 4 contains Graphical Interface Design which explains the design of the system which the user uses.

Section 5 is the references that are used in the document.

<a name="motivation"/>

## 1.5. Motivation

As computer engineering students who are enthusiastic about the new technologies and new aspects in today’s fast changing technology world, we started to encounter with the term augmented reality more. While researching about augmented reality, we find out this technology is emerging in many different areas. Since we all will work in software development phases in our career, we want to make development process more easy and more functional for software developers, especially for the ones who are new to the environment. After our research about augmented reality, we realized there is lack of study about AR and onboarding of software engineers and decided that combining these two areas will make the software engineers more motivated and more engaged to their work when they start to work in a new environment or a new project. Our aim is making onboarding process more efficient with the use of augmented reality by making some virtual visualization in the office environment.
 
We have chosen Vuforia which is the tool that has the most resources online in augmented reality are recently. Also, it has a plugin to Unity 3D platform which is the most popular game engine with its 3D graphics and compatibility with all different platforms and devices.

<a name="archdesign"/>

# 2. ARCHITECTURE DESIGN

<a name="designapproach"/>

## 2.1. System Design Approach

During development process of this project we are planning to use scrum, which is an agile development methodology.  Due to volatile requirements, agility is important for project development. In contrast to traditional software development, scrum is an agile methodology, which is incremental and iterative. Development process consists of sprints that include its own task to be performed. Each sprint has equal iteration time 30 days on average. In daily, development team has meeting less than 15 minutes, which is called daily stand up meeting. In scrum, there are three main roles that are product owner, scrum master and development team. Product owner demands requirements; scrum master manages the process and development team. And the development team has the role of working on project according to plan. The advantages of scrum can be summarized as follows; First of all, as a result of agility, changes that happened in development process can handled easily. In addition to that, problems, which occur during process, can be negotiated immediately due to daily stand up meetings [14]. Furthermore, agility is a high priority for our AR application, since AR is a new technology for industry. The examples and resources are not enough to analyze or observe the development phase of an AR application. Therefore, many problems can occur during development process due to lack of experience. Instead of getting the fully worked product at the end of the development phase, producing small working parts of the system will be more beneficial to decrease the technical debt [13]. In the light of these facts, to take the advantage of early diagnosis of problems, and control the process properly, scrum is suitable for development of this project.

![Figure 1: Gantt Chart](http://i63.tinypic.com/xp3t5k.jpg)

_Figure 1: Gantt Chart_

The tasks in the Gantt chart (Figure 1) as follows;

The work plan item 1 is the research period of the literature related to the project to be studied. In this process, information about the related issues and projects related to this subject will be investigated. Topics to be investigated are: augmented reality in education, augmented reality in tourism, augmented reality in defense, automotive, entertainment fields, in marketing-sales, three-dimensional modeling, features of Vuforia and Unity3D software. In addition, a meeting will be held with company employees to determine the basic functions.

During the work package 2, we work on the user profile displaying scenario, which is the first basic function to be used in the project, with using Unity 3D and Vuforia's augmented reality features. With Vuforia's image recognizing feature [4], users will be able to scan unique images that belongs to developers in the system database. Applications such as Team Foundation Server, Microsoft Outlook will be used to take data. User profile information will be displayed on the camera screen. After this package, we will obtain a small version of the application that can perform orientation mode.

During work package 3, we work on the war room screen, which is another main function of the project. The features that expected to be saved and shown in the war room will be fully clarified and layout arrangements will be made on the screen. In the same way, data collection from sources and saving of data related to the meeting room will be carried out. Designs and improvements of the items to be shown on the screen will be made. In addition, the tests of the progresses will be made. After this package, we will get a version of the application that can perform orientation mode and war room mode.

During work package 4, our plan is creating harmonization of the three-dimensional models and scenarios. First, the general parts of the system will be designed. The reason for this is that the first step is to start coding on a ready system base. Flow diagrams are created for coding and try to create the most appropriate code fragments for the entire duration. C # language, which is an advanced language for coding, is considered. Another reason is that it is compatible with the Unity3D program. At this stage, a product of a usable size will be obtained.

In the work package 5, in the test phase, all the code fragments written are subjected to unit tests and all the models and designs are checked. Apart from these, usability tests are carried out while the system is used on the user volume. At the end of these tests, corrections and improvements will be made. In addition, the results from the tests will be expressed mathematically and according to these results, what kind of changes are needed in the system will be determined and changes will be made.

Work package 6, in the delivery phase, the project will be evaluated by project team, academic advisor and collaborating institution consultants.

<a name="classdiagram"/>

## 2.1.1 Class Diagram

![](http://i64.tinypic.com/23kuamo.jpg)

_Figure 2: Class Diagram_

Figure 2, displays the information about the connections between system attributes. System performs the task according to the modeID in AR Mode class. AR Mode class manages the mode that the system will work according to user’s selection. AR User class is the class that represents functions of the actor of the system. User selects a mode and views the information about the object according to the type of the objects which are either another user or a meeting room. AR frame tracks environment in both modes. This class gets the information about scanned image and creates the augmented content. AR Anchor class is incorporated with AR Frame and according to the augmented content from AR Frame, it locates the content according to world location.

<a name="archdesignsys"/>

## 2.2 Architecture Design of System

![](http://i67.tinypic.com/34goy9t.png)

_Figure 3: Modularization of System_

According to structured modularity in figure 3, system consists of two main modules which are user management module and activity mode module. User management module contains the functionality of profile authorization which controls and navigates users through system usage lifetime. The second module is activity mode module which comprises orientation mode and the war room mode of the system. These two submodules have their own functionalities as environment tracking, positioning and orientation of real world data and mixing virtual content.

In augmented reality, we change the real world data with adding some virtual data and represent this mixed content to user. AR mechanism begins to work with getting the real world data through camera or sensors. After that, positioning and adaptation are done and data is ready to processing. Processing of the data is the most crucial part for developing an AR application. Changing the real world data is done in this step and mixed with virtual information. In the last step, content of mixed reality is represented to the user as video output.

<a name="usermanagement"/>

## 2.2.1. User Management

This system is available for both standard users and admin user. Standard users are the developers who working on software development. Developers can login, use orientation and war room mode, and exit from the system. On the other hand, admin user can register and unregister a user, define a new war room. First, user should run the application and login page is opened first. User is expected to be registered to the system by admin, so that he/she can login to the system. By inputting a valid username and password, user logins to the system and navigated to related page according to her/his authorization rights. Developers are navigated to developer screen, and from there they can continue with orientation mode or war room mode. Admin user is navigated to administration screen, and from there s/he can continue with unregistering a user, registering a user or defining a new war room. Users can exit from the system with selecting exit option. When there is a database connection error, system can fail to login with giving an exception error with description.

<a name="activitymode"/>

## 2.2.2 Activity Mode

<a name="orientationmode"/>

## 2.2.2.1 Orientation Mode

This screen is available for developers only. In this mode, user can access the profile information of the developer by scanning the unique image which belongs to selected developer. User must be logged in and switched to the orientation mode before accessing. Camera screen is opened and environment is observed from the screen and application does environment tracking functionality. User basically tries to determine an AR target to get an information about a person. After determining a target, user scan the unique image which belongs to the target developer to get information about her/him. User sees these information on the screen mixed with augmented reality components. After information is seen, user can scan a new image or can exit from the orientation mode by selecting exit option. When there is a database connection error, system can fail to login with giving an exception error with description.

<a name="warroommode"/>

## 2.2.2.2 War Room Mode

This screen is available for developers only. In this mode, user can access the information about the meeting room by scanning the unique image which belongs to selected meeting room. By scanning the related image, data about the meeting room will be displayed on the camera screen. User must be logged in and switched to the war room mode before accessing. Camera screen is opened and environment is observed from the screen and application does environment tracking functionality. User’s aim is scanning a unique image of a meeting room. By scanning the unique image of determined meeting room, user can see brief information about the next meeting on that meeting room on the screen mixed with augmented reality components. After the meeting room is defined, with scanning the unique image of the whiteboard in the room, user can see the notes that are taken in the previous project meeting. User can exit from the war room mode by selecting exit option.

<a name="activitydiagram"/>

## 2.3. Activity Diagram

![](http://i63.tinypic.com/2880cuv.png)

_Figure 4: Activity Diagram_

Figure 4 shows how the system works as an activity diagram. When the user open the application, login form will open. After a successful login, user chooses the mode to use the system whether Orientation Mode or War Room Mode. After the mode is selected, user navigates the system according to selected mode. After the mode is selected, AR functions are involved. Environment tracking is started. The environment that the camera sees is seen on the screen until a a unique trackable image that is in the AR database is detected. If the trackable image is detected, interaction with the mobile device and the environment is started. Corresponding data is retrieved from the servers and these data is placed to the environment by the AR anchors which gets the world location and place the components into that location. After that, mixed reality experience is started and user sees the real environment with the augmented reality components through the camera screen.

<a name="usecasereal"/>

# 3. USE CASE REALIZATIONS

![](http://i63.tinypic.com/2jfzw45.png)

_Figure 5 Use Case Realization Diagram_

<a name="fig5desc"/>

## 3.1. Brief Description of Figure 5

Components of Augmented Reality Based Continuous Onboarding Project are shown in Figure 5. The designed systems of the simulation are displayed in the block diagram in the figure. There five main components of the system and their sub-modules.

<a name="gui"/>

## 3.1.1. Graphical User Interface (GUI)

GUI module consists of the general design of the system. It manages and guides the user interactions with the system. There are two submodules of it and these are Main Menu that guides the user in the system, and Pause Menu that when the system is waiting for the response of the user.

<a name="environment"/>

## 3.1.2. Environment

Environment module represents the environment that the application is used. There are two submodules of environment and these are Orientation Mode and War Room Mode. Orientation Mode takes place in the office environment and War Room Mode takes place in meeting room. Also their submodule is Image Target which is placed in the real environment for AR frame to detect and get the information.

<a name="datasource"/>

## 3.1.3. Data Source

Data source module consists of the data that the system retrieves from servers to use in the two modes of the system. These modes are Orientation mode and War Room Mode. The data that is needed change according to these modes. Therefore there are two submodules of Data Source module.

<a name="ARmech"/>

## 3.1.4. AR Mechanism

AR Mechanism module is responsible for the functionalities of an augmented reality system. Its submodules are AR Frame, AR Anchor, and AR Displays. AR Frame tracks environment to detect an AR target. AR Anchor gets the locations and locates the AR displays according to world location.

<a name="user"/>

## 3.1.5. User

User module is to determine the abilities of user. User can interact with the system using the functions of its class. After these interactions user gets the desired information from the system.

<a name="guidesign"/>

# 4. GRAPHICAL INTERFACE DESIGN

In this project, some augmented reality based virtual objects, texts, and etc. are placed on the screen of a device via the camera as if the objects were in the real environment.

<a name="overviewofinterface"/>

## 4.1. Overview of Interface

User enters to the system from his/her account. After login, the camera screen opens and the actual environment is seen through the camera on the screen. There are some instructions on the screen to guide the user. First, user chooses whether the application will be on “Orientation Mode” or “ War Room Mode” by touching the screen. User follows the office environment from the screen.

<a name="ormodedesign"/>

## 4.1.2. Orientation Mode Design

If the system is on the Orientation Mode, user looks for the identifier image on the employees desks. When an image has matched from the database of the system, there will be seen a virtual button to extend the information about the owner of the desk. If the user presses that button to extend, first thing user sees is photograph, name, position, team, some personal information, speciality and current works of the person, that is the owner of the identifier image and position and department that he works on.

<a name="warmodedesign"/>

## 4.1.3. War Room Mode Design

If the system is on the War Room Mode, user scans the identifier image on the meeting room to the camera. The options menu to choose which meeting information to choose is displayed on the screen. Options are shown as meeting name and meeting date. After user chooses the meeting, meeting information is shown as project name, version of the project, and scrum board information is displayed on the whiteboard of the meeting room through the camera screen.

<a name="screenimages"/>

## 4.2. Screen Images

![](http://i68.tinypic.com/wb6now.png)

_Picture 1: Sample interface design from the Orientation Mode_

In the Orientation Mode, when user scans the unique image of some colleague and continues with the show information button, a window like Picture 1 that has the entries about selected developer’s photograph, name, title, department, team, some personal information, speciality and current works of the person. Picture 1 is an interface sample that we planned to use as the general screen design when the target image of a developer is scanned and identified in Orientation Mode.

![](http://i65.tinypic.com/2vskv92.png)

_Picture 2:Sample interface design from the War Room Mode_

In the War Room Mode, when user scans the unique image meeting room and continues with the show information button, a window like Picture 2 that has the entries about project name, version of the project, and scrum board information is displayed on the whiteboard of the meeting room through the camera screen. Picture 2 is the sample interface of the War Room Mode after the meeting room target image is scanned and identified by the system and the whiteboard is detected in the meeting room.

<a name="scrobjact"/>

## 4.3. Screen Objects and Actions

This part of the document will be determined and completed later.

<a name="references"/>

# 5. REFERENCES

[1] "What Is Onboarding? - Best Practices & Process - White Paper", Icims.com, 2017. [Online]. Available: https://www.icims.com/resources/white-paper/onboarding. [Accessed: 08- Dec- 2017].

[2] M. Kosa and M. Yilmaz, "Gamifying the Onboarding Process for Novice Software Practitioners", in Systems, Software and Services Process Improvement, 2016, pp. 242-248.

[3] "3 Tips To Redesign Your Onboarding Process Into A Continuous Experience - eLearning Industry", eLearning Industry, 2017. [Online]. Available: https://elearningindustry.com/redesign-your-onboarding-process-into-a-continuous-experience-3-tips. [Accessed: 08- Dec- 2017].

[4]“Vuforia Supported Versions”, Vuforia, 2017. [Online]. Available: https://library.vuforia.com/articles/Solution/Vuforia-Supported-Versions. [Accessed: 4 December 2017].

[5]"Unity - Products", Unity, 2017. [Online]. Available: https://unity3d.com/unity. [Accessed: 18- Nov- 2017].

[6] Schuettel, Patrick (2017). The Concise Fintech Compendium. Fribourg: School of Management Fribourg/Switzerland.

[7] "What is Scrum?", Scrum.org, 2017. [Online]. Available: https://www.scrum.org/resources/what-is-scrum. [Accessed: 08- Dec- 2017].

[8] "What is workflow? - Definition from WhatIs.com", SearchCIO, 2017. [Online]. Available: http://searchcio.techtarget.com/definition/workflow. [Accessed: 08- Dec- 2017].

[9] "Software Development Methodologies", Itinfo.am, 2017. [Online]. Available: http://www.itinfo.am/eng/software-development-methodologies/. [Accessed: 08- Dec- 2017].

[10] J. Münch, O. Armbrust, M. Kowalczyk and M. Soto, Software process definition and management. [Place of publication not identified]: Springer, 2014.

[11] "What is dashboard? - Definition from WhatIs.com", SearchCIO, 2017. [Online]. Available: http://searchcio.techtarget.com/definition/dashboard. [Accessed: 08- Dec- 2017].

[12] "What is framework? - Definition from WhatIs.com", WhatIs.com, 2017. [Online]. Available: http://whatis.techtarget.com/definition/framework. [Accessed: 08- Dec- 2017].

[13] "What is Technical Debt? The History and Definition", Praxent, 2017. [Online]. Available: https://praxent.com/blog/brief-history-technical-debt. [Accessed: 28- Dec- 2017].

[14] M. Villavicencio, E. Narváez, E. Izquierdo and J. Pincay, "Learning Scrum by doing real-life projects", IEEE Global Engineering Education Conference (EDUCON), pp. 1450-1456, 2017.

[15] C. Kirner, C. Cerqueira and T. Gonçalves Kirner, "Using Augmented Reality Artifacts in Education and Cognitive Rehabilitation", in Virtual Reality in Psychological, Medical and Pedagogical Applications, C. Eichenberg, Ed. InTech, 2012.

