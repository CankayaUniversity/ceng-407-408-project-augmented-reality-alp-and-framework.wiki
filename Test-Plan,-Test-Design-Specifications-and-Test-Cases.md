# Augmented Reality Based Continuous Onboarding Framework
   
## Test Plan, Test Design Specifications and Test Cases Version 1
***



   

Advisor: Assist. Prof. Dr. Murat YILMAZ  
Co-Advisor: Dr. Eray TÜZÜN  




İpek OHRİ 201311038  
Bora ORKUN 201311039  
H. İrem ÖGE 201311040



### Table of Contents  


[1.INTRODUCTION](#introduction)<br>
[1.1. Version Control](#versioncontrol)<br>
[1.2. Overview](#overview)<br>
[1.3. Scope](#scope)<br>
[1.4. Terminology](#termin)<br>
[2. FEATURES TO BE TESTED](#feat)<br>
[2.1. Graphical User Interface](#gui)<br>
[2.2. Login Operation](#log)<br>
[2.3. Orientation Mode](#om)<br>
[2.4 Operation Mode](#wrm)<br>
[3. ITEM PASS/FAIL CRITERIA](#itemp)<br>
[3.1 Entry Criteria](#entry)<br>
[3.2 Exit Criteria](#exit)<br>
[4. REFERENCES](#ref)<br>
[5. TEST DESIGN SPECIFICATIONS](#tds)<br>
[5.1. Graphical User Interface (GUI)](#gui51)<br>
[5.1.1. Subfeatures to be tested](#sub511)<br>
[5.1.1.1. Login Button (GUI.L_BTN)](#lbtn)<br>
[5.1.1.2. Login Page Quit Button (GUI. LP_QT_BTN)](#lpqtbtn)<br>
[5.1.1.3. Main Menu Orientation Mode Button (GUI.MM_OM_BTN)](#mmombtn)<br>
[5.1.1.4. Main Menu Operation Mode Button (GUI.MM_OPM_BTN)](#mmwrmbtn)<br>
[5.1.1.5. Main Menu Quit Button (GUI.MM_QT_BTN)](#mmqtbtn)<br>
[5.1.1.6. Main Menu Logout Button (GUI.MM_LO_BTN)](#mmlobtn)<br>
[5.1.1.7. Mode Pause Button (GUI.MPS_BTN)](#mpsbtn)<br>
[5.1.1.8. Pause Menu Resume Button (GUI.PM_RES_BTN)](#pmresbtn)<br>
[5.1.1.9. Pause Menu Main Menu Button (GUI.PM_MM_BTN)](#pmmmbtn)<br>
[5.1.1.10. Pause Menu Quit Button (GUI.PM_QT_BTN)](#pmqtbtn)<br>
[5.1.1.11. Orientation Mode Related Data Display (GUI.OM_DATA_DISP)](#omdatadisp)<br>
[5.1.1.12. Operation Mode Related Data Display (GUI.OPM_DATA_DISP)](#wrmdatadisp)<br>
[5.1.2. Test Cases](#tc512)<br>
[5.2. Login Operation (LO)](#lo52)<br>
[5.2.1. Subfeatures to be tested](#sub521)<br>
[5.2.1.1. Standard user (LO_STD)](#lostd)<br>
[5.2.2. Test Cases](#tc522)<br>
[5.3. Orientation Mode (OM)](#om53)<br>
[5.3.1. Subfeatures to be tested](#sub531)<br>
[5.3.1.1. Scan Image Target (OM_SIT)](#omsit)<br>
[5.3.1.2. Play and Pause Informative Video (OM.PP_VID)](#omppvid)<br>
[5.3.2. Test Cases](#tc532)<br>
[5.4. Operation Mode (OPM)](#wrm54)<br>
[5.4.1. Subfeatures to be tested](#sub541)<br>
[5.4.1.1. Scan Image Target (WRM.SIT)](#wrmsit)<br>
[5.4.1.2. Select Project (WRM.SP)](#wrmsp)<br>
[5.4.1.3. Select Meeting Version of Project (WRM.SMV)](#wrmsmv)<br>
[5.4.2. Test Cases](#tc542)<br>
[6. DETAILED TEST CASES](#dtc)<br>
[6.1. GUI.L_BTN](#dtc1)<br>
[6.2. GUI. LP_QT_BTN](#dtc2)<br>
[6.3. GUI.MM_OM_BTN](#dtc3)<br>
[6.4. GUI.MM_WRM_BTN](#dtc4)<br>
[6.5. GUI.MM_QT_BTN](#dtc5)<br>
[6.6. GUI.MM_LO_BTN](#dtc6)<br>
[6.7. GUI.MPS_BTN](#dtc7)<br>
[6.8. GUI.PM_RES_BTN](#dtc8)<br>
[6.9. GUI.PM_MM_BTN](#dtc9)<br>
[6.10. GUI.PM_QT_BTN](#dtc10)<br>
[6.11. GUI.OM_DATA_DISP](#dtc11)<br>
[6.12. GUI.WRM_DATA_DISP](#dtc12)<br>
[6.13. LO_STD](#dtc13)<br>
[6.14. OM_SIT](#dtc14)<br>
[6.15. OM.PP_VID](#dtc15)<br>
[6.16. WRM.SIT](#dtc16)<br>
[6.17. WRM.SP](#dtc117)<br>
[6.18. WRM.SMV](#dtc18)<br>
[7. TRACEABILITY MATRIX](#tm)<br>



<a name="introduction"/>

# 1. INTRODUCTION

<a name="versioncontrol"/>

## 1.1 Version Control

| Version No  | Description of Changes | Data |
| ------------- | ------------- | ------------- |
| 1.0  | First Version | March 13, 2018 |

<a name="overview"/>

## 1.2 Overview
Use cases, graphical user interface features, system functionalities, and usability factors of Augmented Reality Based Continuous Onboarding Framework is planned to be tested. All the components of the project is going to be tested incrementally after a sprint is finished and after all the components are completed, system will be tested as a whole.  

<a name="scope"/>

## 1.3 Scope
This document includes the test plan, test design specifications and the test cases correspond to the test plan of the project named Augmented Reality Based Continuous Onboarding Framework.

<a name="termin"/>

## 1.4 Terminology

| Acyronym  | Definition |
| ------------- | ------------- |
| AR  | Augmented Reality |
| GUI |  Graphical User Interface |
| SRS | Software Requirements Specification|
| SDD | Software Design Description|

<a name="feat"/>

# 2. FEATURES TO BE TESTED
There are five main parts and they have some some subfeatures that need to be tested. and this section lists and gives a brief description of all these major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

<a name="gui"/>

## 2.1 Graphical User Interface
Graphical User Interface contains all the visual components that the user sees and uses in the system. There are texts, buttons, images, videos, panels, and some other visual objects seen while using the system. For this feature, each GUI component will be tested individually whether they are placed correctly on the screen and whether they provides the correct functionality that is expected.

<a name="log"/>

## 2.2 Login Operation
User logins to the system from the login page. After the user inputs username and password, validation check is done, after valid inputs user starts to use the system.

<a name="om"/>

## 2.3 Orientation Mode
In this mode, user can access the profile information of the developer by scanning the unique image which belongs to selected developer. For every developer, a unique image is defined and exists in the system database and the information of the corresponding developer is reached from the data source servers. During lifetime of the system, database connection should always be awake to retrieve data.

<a name="wrm"/>

## 2.4 War Room Mode
In this mode, user can access the information about the scrum board by scanning the unique image which belongs to selected board. For every scrum board, a unique image is defined and exists in the system database. By scanning the related image, data about the project meeting which was saved on this board will be displayed on the camera screen. During lifetime of the system, database connection should always be awake to retrieve data.

<a name="itemp"/>

# 3. ITEM PASS/FAIL CRITERIA
In this section,  the general rule to use to decide when a test case passes and when it fails is described.

<a name="entry"/>

## 3.1 Entry Criteria
Below conditions must be satisfied before the project will accept the testing.
100% of the determined features in SRS and SDD document should be implemented.

<a name="exit"/>

## 3.2 Exit Criteria
Under the below conditions the testing of the product is considered successful. 
100% of the test cases are executed
95% of the test cases passed
All High and Medium Priority test cases passed

<a name="ref"/>

# 4. REFERENCES
[1] CENG408_Group1_SRS_V2.0, February 21, 2018

[2] CENG408_Group1_SDD_V2.0, February 21, 2018

<a name="tds"/>

# 5. TEST DESIGN SPECIFICATIONS

<a name="gui51"/>

## 5.1 Graphical User Interface (GUI)

<a name="sub511"/>

### 5.1.1 Subfeatures to be tested

<a name="lbtn"/>

#### 5.1.1.1 Login Button (GUI.L_BTN)
User should login with his valid username and password to use the system. After “Login” button selected, information that user entered checked from database and user is navigated to main menu.

<a name="lpqtbtn"/>

#### 5.1.1.2 Login Page Quit Button (GUI. LP_QT_BTN)
User can close the application when the “Quit” option is selected on the login page.

<a name="mmombtn"/>

#### 5.1.1.3 Main Menu Orientation Mode Button (GUI.MM_OM_BTN)
User can start the orientation mode when the “Orientation Mode” option is selected from the main menu.

<a name="mmwrmbtn"/>

#### 5.1.1.4 Main Menu War Room Mode Button (GUI.MM_WRM_BTN)
User can start the war room mode when the “War Room Mode” option is selected from the main menu.

<a name="mmqtbtn"/>

#### 5.1.1.5 Main Menu Quit Button (GUI.MM_QT_BTN)
User can quit from the application when the “Quit” option is selected on the main menu.

<a name="mmlobtn"/>

#### 5.1.1.6 Main Menu Logout Button (GUI.MM_LO_BTN)
User can log out from the system when “Logout” is selected from the main menu and all the information of the user is cleared from the system and system directed to the login page until a new login operation is completed. 

<a name="mpsbtn"/>

#### 5.1.1.7 Mode Pause Button (GUI.MPS_BTN)
User can press the back or escape button to display the pause menu.

<a name="pmresbtn"/>

#### 5.1.1.8 Pause Menu Resume Button (GUI.PM_RES_BTN)
User can go back to last scene when the “Resume” option is selected on the pause menu.

<a name="pmmmbtn"/>

#### 5.1.1.9 Pause Menu Main Menu Button (GUI.PM_MM_BTN)
User can go to system main menu when “Main Menu” option selected on the pause menu.

<a name="pmqtbtn"/>

#### 5.1.1.10 Pause Menu Quit Button (GUI.PM_QT_BTN)
User can quit from the application when the “Quit” option is selected on the pause menu.

<a name="omdatadisp"/>

#### 5.1.1.11 Orientation Mode Related Data Display (GUI.OM_DATA_DISP)
User can see the related data about the developer after the image marker of the selected developer is recognized. The information is in the form of video and text.

<a name="wrmdatadisp"/>

#### 5.1.1.12 War Room Mode Related Data Display (GUI.WRM_DATA_DISP)
User can see the related data about the project after the image marker of the meeting room is recognized. The information is in the form of image, text, and progress bar.

<a name="tc512"/>

### 5.1.2 Test Cases

|              TC ID| Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.L_BTN.01      | 3.2.1 | H | Select “Login” button. After selecting, application redirects user to main menu. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.LP_QT_BTN.01  | 3.2.1 | L | Select “Quit” button. After selecting, application will close. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.MM_OM_BTN.01 | 3.2.2 | H | Select “Orientation Mode” button from main menu. After selecting, application redirects user to orientation mode. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.MM_WRM_BTN.01 | 3.2.2 | H | Select “War Room Mode” button from main menu. After selecting, application redirects user to war room mode. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.MM_QT_BTN.01  | 3.2.2 | L | Select “Quit” button from main menu. After selecting, application will close. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.MM_LO_BTN.01  | 3.2.3 | M | Select “Logout” button from main menu. After selecting, session data deleted and application redirects user to login page. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.MPS_BTN.01  | 3.2.3 | M | Press back or escape button of the device. After pressing, application redirects user to pause menu.|


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.PM_RES_BTN.01 | 3.2.3 | H | Select “Resume” option from the pause menu. After selecting, application continues to run on the current mode that is selected. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.PM_MM_BTN.01  | 3.2.3 | M | Select “Main Menu” option from the pause menu. After selecting, application redirects the user to Main Menu. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.PM_QT_BTN.01 | 3.2.3 | L | Select “Quit” option from the pause menu. After selecting, application will close. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| GUI.OM_DATA_DISP.01 | 3.2.4 | H | Scan an employee image while the application is on Orientation Mode. After scanning a valid image marker, video and texts are displayed on the screen which are accurate with system database. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
|  GUI.WRM_DATA_DISP.01 | 3.2.5 | H | Scan a meeting room image while the application is on War Room Mode. After scanning a valid image marker, progress bar, image, and texts are displayed on the screen which are accurate with system database.|

<a name="lo52"/>

## 5.2 Login Operation (LO)

<a name="sub521"/>

### 5.2.1 Subfeatures to be tested

<a name="lostd"/>

#### 5.2.1.1 Standard user (LO_STD)
User should login to use the system with valid username and password. Login operation guarantees that only the authorized users can use the system.

<a name="tc522"/>

### 5.2.2 Test Cases

| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| LO_STD.01 | 3.2.1 | H | Enter valid username and password then select “Login” button. Application redirects user to main menu. |
| LO_STD.02 | 3.2.1 | H | Enter invalid username or password then select “Login” button. Application gives warning and deletes user entry from login form. |
 
<a name="om53"/>

## 5.3 Orientation Mode (OM)

<a name="sub531"/>

### 5.3.1 Subfeatures to be tested

<a name="omsit"/>

#### 5.3.1.1 Scan Image Target (OM_SIT)
While the application is on the Orientation Mode, camera screen is opened and user scans the image marker that is specified for each individual person.	

<a name="omppvid"/>

####5.3.1.2 Play and Pause Informative Video (OM.PP_VID)
User can play an informative video of the person that the scanned image belongs to. User can play or pause the video.

<a name="tc532"/>

### 5.3.2 Test Cases

| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| OM_SIT.01 | 3.2.4 | H | Put device camera on the image target. After scanning and recognizing the target, application shows person information as video and text which are accurate with the system database. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| OM.PP_VID.01 | 3.2.4 | H | Click “Play/Pause” button. Application plays informative video if it is stopped. Or, application stops video if it is playing. |
  	 
<a name="wrm54"/>

## 5.4 War Room Mode (WRM)

<a name="sub541"/>

### 5.4.1 Subfeatures to be tested

<a name="wrmsit"/>

#### 5.4.1.1 Scan Image Target (WRM.SIT)
While the application is on the War Room Mode, camera screen is opened and user scans the image marker that is specified for each meeting room.	

<a name="wrmsp"/>

#### 5.4.1.2 Select Project (WRM.SP)
User should select the project at first to see any meeting information. The selection is done with virtual buttons which are placed into physical environment that can be seen through device camera.

<a name="wrmsmv"/>

#### 5.4.1.3 Select Meeting Version of Project (WRM.SMV)
User can see the meeting information about some project according to his version selection. The selection is done with virtual buttons which are placed into physical environment that can be seen through device camera. 

<a name="tc542"/>

### 5.4.2 Test Cases

| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| WRM.SIT.01 | 3.2.5 | H | Put device camera on the image target. After scanning and recognizing the target, application shows project selection buttons to the user.  |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| WRM_SP.01 | 3.2.5 | H | Select a project to see it’s meeting data. After clicking project button, application shows related meeting data as text, image, progress bar and buttons which are accurate with system database. |


| TC ID  | Requirements | Priority | Scenario Description |
| ----------------- | ------------- | ------------- | ------------- |
| WRM_SMV.01 | 3.2.5| H | Select a meeting version about a project. Application shows related meeting data as text, image, progress bar and buttons which are accurate with system database. |

<a name="dtc"/>

# 6. DETAILED TEST CASES

<a name="dtc1"/>

## 6.1 GUI.L_BTN
| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.L_BTN.01 |
| **Purpose**  | Performing login operation. |
| **Requirements**  | 3.2.1 |
| **Priority**  | High |
| **Estimated Time Needed**  | 5 Minutes |
| **Dependency**  | Application should be started. |
| **Setup**  | Application should be installed to the mobile device. |
| **Procedure**  | [A01] Select “Login” button from home screen.<br> [V01] Main menu will be displayed on the screen.|
| **Cleanup**  | Exit |

<a name="dtc2"/>

## 6.2 GUI. LP_QT_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.LP_QT_BTN.01 |
| **Purpose**  | Performing quit operation from the application. |
| **Requirements**  | 3.2.1 |
| **Priority**  | Low |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Application should be started. |
| **Setup**  | Application should be installed to the mobile device. |
| **Procedure**  | [A01] Select “Quit” button from main menu.<br> [V01] Application will close.|
| **Cleanup**  | - |

<a name="dtc3"/>

## 6.3 GUI.MM_OM_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.MM_OM_BTN.01 |
| **Purpose**  | Switching and starting the orientation mode screen.|
| **Requirements**  | 3.2.2 |
| **Priority**  | High |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Main menu should be displayed. |
| **Setup**  | Main menu screen should be prepared. |
| **Procedure**  | [A01] Select “Orientation Mode” button from main menu.<br> [V01] Orientation Mode screen will be opened.|
| **Cleanup**  | Go back to main menu. |

<a name="dtc4"/>

## 6.4 GUI.MM_WRM_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.MM_WRM_BTN.01 |
| **Purpose**  | Switching and starting the war room mode screen. |
| **Requirements**  | 3.2.2 |
| **Priority**  | High |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Main menu should be displayed. |
| **Setup**  | Main menu screen should be prepared. |
| **Procedure**  | [A01] Select “War Room Mode” button from main menu.<br> [V01] War Room Mode screen will be opened.|
| **Cleanup**  | Go back to main menu. |

<a name="dtc5"/>

## 6.5 GUI.MM_QT_BTN
| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.MM_QT_BTN.01 |
| **Purpose**  | Performing quit operation from the application. |
| **Requirements**  | 3.2.2 |
| **Priority**  | Low |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Main menu should be displayed. |
| **Setup**  | Main menu screen should be prepared. |
| **Procedure**  | [A01] Select “Quit” button from main menu.<br> [V01] Application will close.|
| **Cleanup**  | - |

<a name="dtc6"/>

## 6.6 GUI.MM_LO_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.MM_LO_BTN.01 |
| **Purpose**  | Performing logout operation from the application. |
| **Requirements**  | 3.2.2 |
| **Priority**  | Medium |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Main menu should be displayed. |
| **Setup**  | Main menu screen should be prepared. |
| **Procedure**  | [A01] Select “Logout” button from main menu.<br> [V01] User session is deleted and login screen will be displayed.|
| **Cleanup**  | Exit |

<a name="dtc7"/>

## 6.7 GUI.MPS_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.MPS_BTN.01 |
| **Purpose**  | Pausing the running mode. |
| **Requirements**  | 3.2.3 |
| **Priority**  | Medium |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | “Back” or “Escape” button should be displayed. |
| **Setup**  | Application should be installed to the mobile device. |
| **Procedure**  | [A01] Select “Back” or “Escape” button from device.<br> [V01] Pause menu will open.|
| **Cleanup**  | Go back to last application mode. |

<a name="dtc8"/>

## 6.8 GUI.PM_RES_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.PM_RES_BTN.01 |
| **Purpose**  | Resuming and going back to last application mode. |
| **Requirements**  | 3.2.3 |
| **Priority**  | High |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | “Resume” button should be displayed on pause menu.  |
| **Setup**  | Pause menu should be prepared. |
| **Procedure**  | [A01] Select “Resume” button on pause menu.<br> [V01] Last application mode will continue to play.|
| **Cleanup**  | - |

<a name="dtc9"/>

## 6.9 GUI.PM_MM_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.PM_MM_BTN.01 |
| **Purpose**  | Going back to main menu from any application mode. |
| **Requirements**  | 3.2.3 |
| **Priority**  | Medium |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | “Main Menu” button should be displayed on pause menu.  |
| **Setup**  | Pause menu should be prepared. |
| **Procedure**  | [A01] Select “Main Menu” button from pause menu.<br> [V01] Main Menu will open.|
| **Cleanup**  | Exit |

<a name="dtc10"/>

## 6.10 GUI.PM_QT_BTN

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.PM_QT_BTN.01 |
| **Purpose**  | Quiting from application while any application mode is playing. |
| **Requirements**  | 3.2.3 |
| **Priority**  | Low |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | “Quit” button should be displayed on pause menu.  |
| **Setup**  | Pause menu should be prepared. |
| **Procedure**  | [A01] Select “Quit” button from pause menu.<br> [V01] Application will close.|
| **Cleanup**  | - |

<a name="dtc11"/>

## 6.11 GUI.OM_DATA_DISP

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.OM_DATA_DISP.01 |
| **Purpose**  | Showing person information in correct forms. |
| **Requirements**  | 3.2.4 |
| **Priority**  | High |
| **Estimated Time Needed**  | 3 Minutes |
| **Dependency**  | Image marker should be scanned and recognized. |
| **Setup**  | Data panel of orientation mode should be prepared. |
| **Procedure**  | [A01]  Scan image marker of any person.<br> [V01] After recognizing image, data panel will open. <br> [V02] Observe the person information is displayed on panel accurately. |
| **Cleanup**  | Exit |

<a name="dtc12"/>

## 6.12 GUI.WRM_DATA_DISP

| | |
| ----------------- | ------------- |
| **TC_ID**  | GUI.WRM_DATA_DISP.01 |
| **Purpose**  | Showing project and meeting information in correct forms. |
| **Requirements**  | 3.2.5 |
| **Priority**  | High |
| **Estimated Time Needed**  | 3 Minutes |
| **Dependency**  | Image marker should be scanned and recognized.  |
| **Setup**  | Project selection and meeting data panel should be prepared. |
| **Procedure**  | [A01] Scan image marker of meeting board. <br> [V01] After recognizing image, project selection menu will open. <br> [A02] Select any project to see it’s meeting.<br> [V02] Observe the meeting information is displayed on panel accurately.|
| **Cleanup**  | Exit |

<a name="dtc13"/>

## 6.13 LO_STD

| | |
| ----------------- | ------------- |
| **TC_ID**  | LO_STD.01 |
| **Purpose**  | Logging in to application. |
| **Requirements**  | 3.2.1 |
| **Priority**  | High |
| **Estimated Time Needed**  | 3 Minutes |
| **Dependency**  | Application should be started.  |
| **Setup**  | User should be existed in system database. |
| **Procedure**  |[A01] Enter valid username to the related field of the login form. <br> [A02] Enter valid password to the related field of the login form. <br> [A03] Select “Login” button from home screen. <br>[V01] Main menu will be displayed.|
| **Cleanup**  | Exit |


| | |
| ----------------- | ------------- |
| **TC_ID**  | LO_STD.02 |
| **Purpose**  | Logging in to application. |
| **Requirements**  | 3.2.1 |
| **Priority**  | High |
| **Estimated Time Needed**  | 3 Minutes |
| **Dependency**  | Application should be started.  |
| **Setup**  | User should be existed in system database. |
| **Procedure**  |[A01] Enter invalid username to the related field of the login form. <br> [A02] Enter password to the related field of the login form. <br> [A03] Select “Login” button from home screen. <br>[V01] Observe “Incorrect login information” message. <br> [V02] Login form entries will be cleaned. |
| **Cleanup**  | Exit |

| | |
| ----------------- | ------------- |
| **TC_ID**  | LO_STD.03 |
| **Purpose**  | Logging in to application. |
| **Requirements**  | 3.2.1 |
| **Priority**  | High |
| **Estimated Time Needed**  | 3 Minutes |
| **Dependency**  | Application should be started.  |
| **Setup**  | User should be existed in system database. |
| **Procedure**  |[A01] Enter valid username to the related field of the login form. <br> [A02] Enter invalid password to the related field of the login form. <br> [A03] Select “Login” button from home screen. <br>[V01] Observe “Incorrect login information” message. <br> [V02] Login form entries will be cleaned. |
| **Cleanup**  | Exit |

<a name="dtc14"/>

## 6.14 OM_SIT

| | |
| ----------------- | ------------- |
| **TC_ID**  | OM_SIT.01 |
| **Purpose**  | Scanning image target to reach person information in orientation mode. |
| **Requirements**  | 3.2.4 |
| **Priority**  | High |
| **Estimated Time Needed**  | 5 Minutes |
| **Dependency**  | Orientation mode should be opened.  |
| **Setup**  | Orientation mode should be implemented and image marker database should be up to date. |
| **Procedure**  |[A01] Focus camera to an image marker of a person. <br> [A02] Scan the image. <br> [V01] Observe person information panel is appeared. <br> [V02] Check information is accurate and in the form of video and text.|
| **Cleanup**  | Exit |

<a name="dtc15"/>

## 6.15 OM.PP_VID

| | |
| ----------------- | ------------- |
| **TC_ID**  | OM.PP_VID.01 |
| **Purpose**  | Playing the informative video about a person. |
| **Requirements**  | 3.2.4 |
| **Priority**  | High |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Image marker should be recognized and informative panel should be opened and video is not playing. |
| **Setup**  |Orientation mode should be implemented. |
| **Procedure**  | [V01] Observe information panel is opened on screen. <br> [A01] Click “Play/Pause” button once. <br> [V02] Observe video has started.|
| **Cleanup**  | Exit |


| | |
| ----------------- | ------------- |
| **TC_ID**  | OM.PP_VID.02 |
| **Purpose**  | Playing the informative video about a person. |
| **Requirements**  | 3.2.4 |
| **Priority**  | High |
| **Estimated Time Needed**  | 2 Minutes |
| **Dependency**  | Image marker should be recognized and informative panel should be opened and video is not playing. |
| **Setup**  | Orientation mode should be implemented. |
| **Procedure**  | [V01] Observe information panel is opened on screen. <br> [A01] Click “Play/Pause” button once. <br> [V02] Observe video has stopped.|
| **Cleanup**  | Exit |

<a name="dtc16"/>

## 6.16 WRM.SIT

| | |
| ----------------- | ------------- |
| **TC_ID**  | WRM_SIT.01 |
| **Purpose**  | Scanning image target to reach project and meeting information in war room mode. |
| **Requirements**  | 3.2.5 |
| **Priority**  | High |
| **Estimated Time Needed**  | 5 Minutes |
| **Dependency**  | War room mode should be opened.|
| **Setup**  |War room mode should be implemented and image marker database should be up to date. |
| **Procedure**  | [A01] Focus camera to an image marker of a white board.<br> [A02] Scan the image. <br> [V01] Observe project selection buttons appeared.|
| **Cleanup**  | Exit |

<a name="dtc17"/>

## 6.17 WRM.SP

| | |
| ----------------- | ------------- |
| **TC_ID**  | WRM.SP.01 |
| **Purpose**  | Selecting a project to see it’s information and meeting history.|
| **Requirements**  | 3.2.5 |
| **Priority**  | High |
| **Estimated Time Needed**  | 5 Minutes |
| **Dependency**  | War room mode should be opened and an image marker is recognized |
| **Setup**  |War room moode should be implemented. |
| **Procedure**  | [V01] Observe project selection buttons on screen after image marker recognition. <br> [A01] Select any project to see information and history about it. <br> [V02] Meeting information panel will open. <br> [V03] Observe that information is accurate and in the form of image, text and progress bar. |
| **Cleanup**  | Exit |

<a name="dtc18"/>

## 6.18 WRM.SMV

| | |
| ----------------- | ------------- |
| **TC_ID**  | WRM.SMV.01 |
| **Purpose**  | Selecting a meeting version to see project information.|
| **Requirements**  | 3.2.5 |
| **Priority**  | High |
| **Estimated Time Needed**  | 5 Minutes |
| **Dependency**  | Any meeting version of a project should be opened and version buttons should be placed on the screen. |
| **Setup**  |War room moode should be implemented. |
| **Procedure**  | [V01] Observe version selection buttons are placed on informative panel. <br> [A01] Select any meeting version for a project. <br> [V02] Informative panel will change. <br> [V03] Observe new panel data is accurate and in the form of image, text and progress bar.|
| **Cleanup**  | Exit |

<a name="introduction"/>

# 7.TRACEABILITY MATRIX

![](http://i65.tinypic.com/5xlhfa.png)

_Figure 1: Traceability Matrix_
