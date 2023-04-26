**Version 0.10**

# Version History

| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
| 0.1 | 17.10.2022 | Paul Brenner | Created |
| 0.2 | 24.10.2022 | Paul Brenner | GUI Previews |
| 0.3 | 30.10.2022 | Paul Brenner | Implemented Feedback ([Issue#13](https://github.com/JoTec2002/TINF21C_AAS_Management/issues/13)) |
| 0.4 | 30.10.2022 | Paul Brenner | Table of contents |
| 0.5 | 08.11.2022 | Paul Brenner | Changes 1.4 Features and Layout |
| 0.6 | 09.11.2022 | Paul Brenner | AASM-UC.04, AASM-UC.05 – Modification Involved Roles |
| 0.7 | 09.11.2022 | Paul Brenner | Correction AASM-UC.07, Update Team-Number |
| 0.8 | 17.03.2023 | Paul Brenner | Add user privilege Matrix |
| 0.9 | 04.04.2023 | Paul Brenner | Creation of Markdown-Wiki |
| 0.10 | 17.04.2023 | Paul Brenner | Remove Business Processes, general improvements |
# Table of contents
- [Version History](#version-history)
- [Table of contents](#table-of-contents)
- [1 Concept and general conditions](#1-concept-and-general-conditions)
  * [1.1 Goal](#11-goal)
  * [1.2 Product Environment](#12-product-environment)
  * [1.3 System Environment](#13-system-environment)
    + [1.3.1 General](#131-general)
    + [1.3.2 Product Data - /AASM-D10/ MongoDB](#132-product-data----aasm-d10--mongodb)
- [2 Use Cases](#2-use-cases)
  * [2.1 UC01 Login](#21-uc01-login)
  * [2.2 UC02 Logout](#22-uc02-logout)
  * [2.3 UC03 Managing own Account](#23-uc03-managing-own-account)
  * [2.4 UC04 Administrate AAS content](#24-uc04-administrate-aas-content)
  * [2.5 UC05 Administrate Accounts](#25-uc05-administrate-accounts)
  * [2.6 UC06 Find asset](#26-uc06-find-asset)
  * [2.7 UC07 Display asset](#27-uc07-display-asset)
- [3 Features](#3-features)
  * [3.1 /AASM-FX0/ GUI Components](#31--aasm-fx0--gui-components)
  * [3.2 /AASM-F10/ Identity & Access Management](#32--aasm-f10--identity---access-management)
  * [3.3 /AASM-F20/ AAS content data management](#33--aasm-f20--aas-content-data-management)
  * [3.4 /AASM-F30/ Search functionalities](#34--aasm-f30--search-functionalities)
  * [3.5 /AASM-F40/ Rest-API Support](#35--aasm-f40--rest-api-support)
  * [3.6 /AASM-F50/ Error Display](#36--aasm-f50--error-display)
- [4 Other product Characteristics](#4-other-product-characteristics)
  * [4.1 /AASM-NF10/ Usability](#41--aasm-nf10--usability)
  * [4.2 /AASM-NF20/ Reliability](#42--aasm-nf20--reliability)
- [5 User privilege Matrix](#5-user-privilege-matrix)
- [Document information](#document-information)

# 1 Concept and general conditions

This section illustrates the goal and product environment and presents the characteristics of the web application.

## 1.1 Goal

The goal of this project is to develop a web application that acts as a management system for the "Asset Administration Shell" (AAS). This specific web application shall have an identity and access management as well as a user administration with persistent data storage in MongoDB. The user administration enables a role distribution of the users in the user groups "Admin", "Advanced" and "Basic", whereby the role distribution is carried out manually via the Admin. Each role is equipped with different access rights and read permissions ("Advanced" gets full read access to all AAS and their submodels and "Basic" gets read access only to the basic submodels to all AAS), with the admin also having functions for managing AAS content and user management. This uses the specification of the concept as a REST API in openapi.

## 1.2 Product Environment

The AAS is a concept of the Industrie 4.0 platform for the standardized implementation of "Industrie 4.0 components", consisting of the digital twin in the form of the AAS and the associated physical object (the asset). This makes it possible in industry to provide digital twins that can be shared and combined across manufacturers and accessed via standardized interfaces.

## 1.3 System Environment
### 1.3.1 General

AAS Management is a web application and therefore only requires an Internet connection and an installed web browser on the computer work.

### 1.3.2 Product Data - /AASM-D10/ MongoDB
The web application should enable persistent data storage with MongoDB as the database management system used.

MongoDB is hosted on a Synology NAS using Ubuntu 22.4 and MongoDB Version 4

# 2 Use Cases

## 2.1 UC01 Login

| **Nr. / ID** | \<AASM-UC.01\> |
| --- | --- |
| **Related Business Process** | \<AASM-BP.01\> |
| **Use Cases Objective** | User wants to log into account. |
| **System Boundary** |
| **Precondition** | The user's combination of e-mail address and password are valid and stored in the database, and the database system is in operation. |
| **Postcondition on success** | The web application shall not be closed until the user is logged in to his account and the user interface is customized according to the user group. |
| **Involved Roles** | Any user, GUI and database interface |
| **Triggering Event** | User opens the GUI and wants to log into user's account. |

![](https://github.com/JoTec2002/TINF21C_AAS_Management/blob/6ca0c53288f6e67021cd481ccee6a2cc53f83ba5/PROJECT/SRS/PicturesWiki/Login_v0.1.png)
_Login Button_

<img src="https://github.com/JoTec2002/TINF21C_AAS_Management/blob/a3cf835b1ba901430d16089037071c83d49dc254/PROJECT/SRS/PicturesWiki/LoginCredentials_v0.1.png"  width="50%" height="50%">

_Input Dialoge for User Credentials_

![](https://github.com/JoTec2002/TINF21C_AAS_Management/blob/275df4852b4419166a7e875f4157720efbe53e15/PROJECT/SRS/PicturesWiki/LoginSuccessful_v0.1.png)
_Login Successful_

## 2.2 UC02 Logout
| **Nr. / ID** | \<AASM-UC.02\> |
| --- | --- |
| **Related Business Process** | \<AASM-BP.02\> |
| **Use Cases Objective** | User wants to log out of his account. |
| **System Boundary** |
| **Precondition** | User is already logged in. |
| **Postcondition on success** | The web application shall not be closed until the user is logged out. |
| **Involved Roles** | Any user and GUI |
| **Triggering Event** | User wants to log out of account. |

## 2.3 UC03 Managing own Account
| **Nr. / ID** | \<AASM-UC.03\> |
| --- | --- |
| **Related Business Process** | \<AASM-BP.03\> |
| **Use Cases Objective** | The user wants to use the self-services for e-mail and password change to modify these components of the account. |
| **System Boundary** |
| **Precondition** | The user is already logged in, has the current password of the account and the database system is running. |
| **Postcondition on success** | The web application may not be closed until these changes have also been changed in the database system. |
| **Involved Roles** | Any user, GUI and database interface |
| **Triggering Event** | User wants to change password and/or e-mail address. |

## 2.4 UC04 Administrate AAS content
| **Nr. / ID** | \<AASM-UC.04\> |
| --- | --- |
| **Related Business Process** | \<AASM-BP.04\> |
| **Use Cases Objective** | The user wants to add or delete the AAS content. |
| **System Boundary** |
| **Precondition** | The user's user group is Admin, and the database system is operation. |
| **Postcondition on success** | The web application may not be closed until these changes have also been changed in the database system. |
| **Involved Roles** | User with role "Admin", GUI and database interface |
| **Triggering Event** | User wants to add or delete the AAS content and accounts or divide the accounts into user groups. |

## 2.5 UC05 Administrate Accounts
| **Nr. / ID** | \<AASM-UC.05\> |
| --- | --- |
| **Related Business Process** | \<AASM-BP.04\> |
| **Use Cases Objective** | The user wants to add or delete accounts. The user also wants to divide the accounts into user groups (Basic, Advanced and Admin). |
| **System Boundary** |
| **Precondition** | The user's user group is Admin, and the database system is operation. |
| **Postcondition on success** | The web application may not be closed until these changes have also been changed in the database system. |
| **Involved Roles** | User with role "Admin", GUI and database interface |
| **Triggering Event** | User wants to add or delete the AAS content and accounts or divide the accounts into user groups. |

## 2.6 UC06 Find asset
| **Nr. / ID**   | \<AASM-UC.06\>  |
| --- | --- |
| **Related Business Process**   | \<AASM-BP.05\>  |
| **Use Cases Objective**   | The user searches for an asset to find it in the GUI or receives a notification that the asset is not present.  |
| **System Boundary** |
| **Precondition** | Assets are successfully loaded |
| **Postcondition on success** |
| **Involved Roles** | Any user, GUI and database interface |
| **Triggering Event** | User enters search term into the search field |

## 2.7 UC07 Display asset
| **Nr. / ID**   | \<AASM-UC.07\>  |
| --- | --- |
| **Related Business Process**   | (\<AASM-BP.06\>) |
| **Use Cases Objective**   | The user finds the asset and clicks on it for display purposes and further details.  |
| **System Boundary** |
| **Precondition** | For a role-based access the current user role need to be validated.To view restricted data (based on user role) user may need to be logged in |
| **Postcondition on success** |
| **Involved Roles** | Any user, GUI and database interface |
| **Triggering Event** | User selects an Asset (by click) |

# 3 Functional Requirements

## 3.1 Frontend

### 3.1.1 /AASM-REQ1/ GUI Components

The GUI has a home page where the user can browse the package explorer with AAS content and log in to an account. When the user logs in, he gets access to a customized package explorer with an extension of more functions and dynamically customized content depending on the user's user group.

### 3.1.2 /AASM-REQ2/ Identity & Access Management
![](https://github.com/JoTec2002/TINF21C_AAS_Management/blob/f2ceb1dee6289082a60577cd83104bc629080fcf/PROJECT/SRS/PicturesWiki/UserManagement.png)

_User Management - Settings Admin v0.2_

![](https://github.com/JoTec2002/TINF21C_AAS_Management/blob/f2ceb1dee6289082a60577cd83104bc629080fcf/PROJECT/SRS/PicturesWiki/AddUser.png)

_User Management - Add user v0.2_

The web application shall have centralized management of identities and access permissions, with role-based access rights. The web application shall have functions for authentication and authorization of users and a self-service for users such as email and password change.

### 3.1.3 /AASM-REQ3/ AAS content data management

The user (more precisely the user with the role of Admin) has the possibility to upload and delete AAS content. The content to be uploaded is in .aasx file format.

### 3.1.4 /AASM-REQ4/ Search functionalities

The user should be able to effectively find desired AAS content using search functions. The user should be able to effectively find the desired content of the AAS using search functions.

### 3.1.5 /AASM-REQ5/ Rest-API Support

The software shall support the V3 Rest-API spezified in https://v3.admin-shell-io.com/swagger/index.html standard for communication between the client and database system.

### 3.1.6 /AASM-REQ6/ Error Display

The software should check whether an error has occurred. If an error occurs, the user should receive an easily readable and understandable error message.

### 3.7 /AASM-REQ7/ MongoDB Integration
The web application should enable persistent data storage with MongoDB as the database management system used.
MongoDB is hosted on a Synology NAS using Ubuntu 22.4 and MongoDB Version 4


# 4 Other product Characteristics

### 4.1.1 /AASM-NF10/ Usability

Usability is to be ensured by a simple layout and by a human-centered interface. It should be clear and easy to use so that the user can achieve the objectives efficiently and satisfactorily.

### 4.1.2 /AASM-NF20/ Reliability

Reliability is to be ensured by a responsive GUI with high error tolerance and a database with accurate and consistent data.

### 4.1.3 /AASM-NF30/  Performance

Fast interface

### 4.1.4 /AASM-NF40/ License

License

# 5 User privilege Matrix

|| **Basic** | **Advanced** | **Admin** |
| --- | --- | --- | --- |
| Login | X | X | X |
| Managing own account | X | X | X |
| User management ||| X |
| View Asset title | X | X | X |
| View Asset details – Basic information: <ul><li>Manufacturer Name</li><li>Product Name</li><li>Product ID</li></ul>_Get-Calls at Core-Level, except Concept-Description_ | X | X | X |
| View Asset details – Advanced information <ul><li>Picture</li><li>Technical Data</li></ul>_All Get-Calls at Deep-Level_ || X | X |
| Download Asset files || X | X |
| Administrate AAS Content ||| X |
| PUT/POST/DELETE API-Calls ||| X |

## 5.1 Security Roles

Deny > Allow

### 5.1.1 Role 0

Deny Accses to Security Asset Submodels for all useres except the admin role 

### 5.1.2 Role 1

Gives the Advanced user the ability to use the complete API

### 5.1.3 Role 2

Gives the Admin user the ability to use the complete API

### 5.1.4 Role 3

Gives the basic user the ability to accses the submodels with the semantic Id https://www.hsu-hh.de/aut/aas/identification or the semantic id https://www.hsu-hh.de/aut/aas/nameplate


# Document information
| Document author | Paul Brenner | 
| --- | --- |
| Created on | 17.10.2022 |
Duale Hochschule Baden-Württemberg