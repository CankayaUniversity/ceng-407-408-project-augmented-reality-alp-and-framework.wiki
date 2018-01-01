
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
[2.2.   Architecture Design of System](#archdesignsys)
[2.2.1.   User Management](#usermanagement)
[2.2.2.   Activity Mode](#activitymode)
[2.2.2.1.  Orientation Mode](#orientmode)
[2.2.2.2.  War Room Mode](#warroommode)  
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
[4.3. Screen Objects and Actions](#user)  
  
[5.      REFERENCES](#references)



   
# 1.    INTRODUCTION

## 1.1. Purpose

The purpose of this Software Design Document is to provide the details of project titled as “Augmented Reality Based Continuous Onboarding Framework”.

The target audience is software developers and teams in HAVELSAN A.Ş. Our approach will make them able to adapt new working environment easily in terms of knowledge, skills and behaviors and reach their projects’ information digitally. The newcomers to a software process will need to learn the team’s tools, processes, culture, and the existing codebase to be maintained. They must take in a great deal of social and technical knowledge in the company. Therefore, some tools and guidance can make the onboarding process more efficient.

The goal of the project is to provide continuous onboarding (i.e. organizational socialization) to software practitioners and enhance the daily workflow of software organization which make them effective members of software development organization.

While performing their daily tasks, practitioners should collect information from a variety of different sources. Here, our aim is to visualize this information using augmented reality (AR) technology by creating a virtual war room for stakeholders. Consequently, we improve the software development process in a AR enhanced room with the motivation of producing software artifacts in a short amount of calendar time. This approach enables clear and quick communication/collaboration among teammates by having multiple resources to feed in war room creates a multiple data-feeding environment where software development issues can be quickly identified and resolved with less distraction with personalized enhancement of workflow.

## 1.2. Scope

This document is the description of the design of the project Augmented Reality Based Continuous Onboarding Framework.
 
Software development is a process that has deep background consisting of various phases. Even though, there are different methodologies used in software development, it has never been a straightforward process. Developers should always be highly motivated and continuously focused on the project. Otherwise, they can easily be disoriented during the development activities. All developers including juniors should always keep the pace of the process. By creating a combination of augmented reality (AR) with software development workflow process, the goal of this project is to provide continuous onboarding to software practitioners while performing their daily tasks. Onboarding is the process of incorporating new employees into an organization [1]. Onboarding, in other words adaptation process of getting used to the company, new colleagues, and new projects, take some time; however, it is becoming easier with some methods and tools [2]. A new approach to onboarding process is continuous onboarding, which the adaptation period never stops, it continues as the employee works in the company and it keeps him engaged to the working process. According to Leaman [3], the employees who had a successful onboarding experience are more likely to stay with a company for a long period. In addition, our plan is to visualize the profile of software practitioners, their skills, their performance and progression using AR technology.  Ultimately, an aim is to collect information from a set of different sources and visualize it using AR.
 
For the development, we have chosen Vuforia [4] integrated with Unity 3D platform [5] which is a game engine with 3D graphics and it is compatible with all different platforms and devices. Vuforia has been shown to be one of the leading augmented reality tools by developers, due to its remarkable features such as compatibility with popular gadgets, visuals of different kinds, perception of objects. For the coding of the project, C# language is used in Visual Studio 2017 integrated with Unity 3D.

## 1.3. Glossary

## 1.4. Overview of the Document

The SDD is divided into subsections with numbers. Chapters and their brief content is explained below.

Section 2 is the Architectural Design that explains the general architecture of the system by class diagram, activity diagram and design elements of the system.

Section 3 demonstrates the Use Case Realizations. It contains the general GUI design of the system, block diagram of the use cases that is described in the SRS document.

Section 4 contains Graphical Interface Design which explains the design of the system which the user uses.

Section 5 is the references that are used in the document.

## 1.5. Motivation

As computer engineering students who are enthusiastic about the new technologies and new aspects in today’s fast changing technology world, we started to encounter with the term augmented reality more. While researching about augmented reality, we find out this technology is emerging in many different areas. Since we all will work in software development phases in our career, we want to make development process more easy and more functional for software developers, especially for the ones who are new to the environment. After our research about augmented reality, we realized there is lack of study about AR and onboarding of software engineers and decided that combining these two areas will make the software engineers more motivated and more engaged to their work when they start to work in a new environment or a new project. Our aim is making onboarding process more efficient with the use of augmented reality by making some virtual visualization in the office environment.
 
We have chosen Vuforia which is the tool that has the most resources online in augmented reality are recently. Also, it has a plugin to Unity 3D platform which is the most popular game engine with its 3D graphics and compatibility with all different platforms and devices.

# 2. ARCHITECTURE DESIGN

## 2.1. System Design Approach

During development process of this project we are planning to use scrum, which is an agile development methodology.  Due to volatile requirements, agility is important for project development. In contrast to traditional software development, scrum is an agile methodology, which is incremental and iterative. Development process consists of sprints that include its own task to be performed. Each sprint has equal iteration time 30 days on average. In daily, development team has meeting less than 15 minutes, which is called daily stand up meeting. In scrum, there are three main roles that are product owner, scrum master and development team. Product owner demands requirements; scrum master manages the process and development team. And the development team has the role of working on project according to plan. The advantages of scrum can be summarized as follows; First of all, as a result of agility, changes that happened in development process can handled easily. In addition to that, problems, which occur during process, can be negotiated immediately due to daily stand up meetings [14]. Furthermore, agility is a high priority for our AR application, since AR is a new technology for industry. The examples and resources are not enough to analyze or observe the development phase of an AR application. Therefore, many problems can occur during development process due to lack of experience. Instead of getting the fully worked product at the end of the development phase, producing small working parts of the system will be more beneficial to decrease the technical debt [13]. In the light of these facts, to take the advantage of early diagnosis of problems, and control the process properly, scrum is suitable for development of this project.



