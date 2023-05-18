# Customer Requirements Specification (Lastenheft)

**Project: AAS-Management**

**Customer:** Rentschler & Holder
Rotebühlplatz 41
70178 Stuttgart

**Supplier:** Team 2 (Paul Brenner, Jonas Alexander Graubner, Mohaddeseh Tibashi, Selvana Dwi Ayunda, Luka Dominik Pavic)
Rotebühlplatz 41
70178 Stuttgart

**Version 1.0**

# Version History

| **Version** | **Date**   | **Author**         | **Comment**                                                    |
| ----------- | ---------- | ------------------ | -------------------------------------------------------------- |
| 0.1         | 11.10.2022 | Luka Dominik Pavic | Created                                                        |
| 0.2         | 14.10.2022 | Luka Dominik Pavic | Added Goal, Product Environment and Product Usage              |
| 0.3         | 15.10.2022 | Luka Dominik Pavic | Added Product Data and other Product Characteristics           |
| 0.4         | 16.10.2022 | Luka Dominik Pavic | Added Use Cases                                                |
| 0.5         | 21.10.2022 | Luka Dominik Pavic | Added Targetgroup and corrected Use Cases                      |
| 0.6         | 28.10.2022 | Luka Dominik Pavic | Corrected Features, Product Data                               |
| 0.7         | 8.11.2022  | Luka Dominik Pavic | Changed Targetgroup into User group, Corrected User group      |
| 0.8         | 06.05.2023 | Luka Dominik Pavic | Deleted Business Case, corrected Use Cases and edited features |
| 0.9         | 11.05.2023 | Luka Dominik Pavic | Corrected Product Data |
| 1.0         | 18.05.2023 | Luka Dominik Pavic | Added Reference |

# Table of content

- [1 Goal](#1-goal)
- [2 Product Environment](#2-product-environment)
- [3 Product Usage](#3-product-usage)
  - [3.1 Use Cases](#31-use-cases)
- [4 Features](#4-features)
  - [4.1 /AASM-REQ1/ Default landing page - GUI Components](#41--aasm-req1--default-landing-page---gui-components)
  - [4.2 /AASM-REQ2/ Identity & Access Management](#42--aasm-req2--identity---access-management)
  - [4.3 /AASM-REQ3/ AAS content data management](#43--aasm-req3--aas-content-data-management)
  - [4.4 /AASM-REQ4/ Search functionalities](#44--aasm-req4--search-functionalities)
  - [4.5 /AASM-REQ5/ Rest-API Support](#45--aasm-req5--rest-api-support)
  - [4.6 /AASM-REQ6/ Error Display](#46--aasm-req6--error-display)
- [5 Product Data](#5-product-data)
  - [5.1 /AASM-REQ7/ MongoDB](#51--aasm-req7--mongodb)
- [6 Other Product Characteristics](#6-other-product-characteristics)
  - [6.1 /AASM-NF10/ Usability](#61--aasm-nf10--usability)
  - [6.2 /AASM-NF20/ Reliability](#62--aasm-nf20--reliability)
  - [6.3 /AASM-NF30/ Performance](#63--aasm-nf30--performance)
  - [6.4 /AASM-NF40/ License](#64--aasm-nf40--license)
  - [6.5 System Environment](#65-system-environment)
- [7 User group](#7-user-group)
- [8 References](#8-references)

# 1 Goal

The goal of this project is to develop a web application that acts as a management system for the "Asset Administration Shell" (AAS). This specific web application shall have an identity and access management as well as a user administration with persistent data storage in MongoDB. The user administration enables a role distribution of the users in the user groups "Admin", "Advanced" and "Basic", whereby the role distribution is carried out manually via the Admin. Each role is equipped with different access rights and read permissions ("Advanced" gets full read access to all AAS and their submodels and "Basic" gets read access only to the basic submodels to all AAS), with the admin also having functions for managing AAS content and user management. This uses the specification of the concept as a REST API in openapi [1].

# 2 Product Environment

The AAS is a concept of the Industry 4.0 platform for the standardized implementation of "Industry 4.0 components", consisting of the digital twin in the form of the AAS and the associated physical object (the asset). This makes it possible in industry to provide digital twins that can be shared and combined across manufacturers and accessed via standardized interfaces.

# 3 Product Usage

This section reflects on different business processes and use cases which shall be covered by the web application.

## 3.1 Use Cases

<img width="500" alt="Untitled-2" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/2e142d3b-84fe-4247-ac89-6a6e68b18ead">

_Figure 1: Use Case Overview Diagram_

| **Nr. / ID**            | \<AASM-UC.01\>                  |
| ----------------------- | ------------------------------- |
| **Title**               | Log-In                          |
| **Use Cases Objective** | User wants to log into account. |

<img width="500" alt="Blank diagram" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/7a592fa1-42bb-42d8-8e7e-450c4db1ed29">

_Figure 2a: \<AASM-UC.01\> User logs in_

<img width="500" alt="Blank diagram-2" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/8f408def-a44d-48ea-a35f-8f742d7cf49d">

_Figure 2b: \<AASM-UC.01\> User assignment to corresponding role_

| **Nr. / ID**            | \<AASM-UC.02\>                        |
| ----------------------- | ------------------------------------- |
| **Title**               | Log-Out                               |
| **Use Cases Objective** | User wants to log out of his account. |

<img width="500" alt="Blank diagram-3" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/1a38b912-48a5-47cb-b992-e6eea16e1df4">

_Figure 3: \<AASM-UC.02\> User logs out_

| **Nr. / ID**            | \<AASM-UC.03\>                                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Title**               | Managing own Account                                                                                              |
| **Use Cases Objective** | The user wants to use the self-services for e-mail and password change to modify these components of the account. |

<img width="500" alt="Blank diagram-4" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/ffc09fdf-988c-4230-a1a2-0bc995d71404">

_Figure 4: \<AASM-UC.03\> User changes password or email address_

| **Nr. / ID**            | \<AASM-UC.04\>                                   |
| ----------------------- | ------------------------------------------------ |
| **Title**               | Administrate AAS content                         |
| **Use Cases Objective** | The user wants to add or delete the AAS content. |

<img width="500" alt="Blank diagram-5" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/f65caf36-7100-43a3-80bd-e70a13b71575">

_Figure 5: \<AASM-UC.04\> User administrates AAS content_

| **Nr. / ID**            | \<AASM-UC.05\>                                                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Title**               | Administrate accounts                                                                                                              |
| **Use Cases Objective** | The user wants to add or delete accounts. The user also wants to divide the accounts into user groups (Basic, Advanced and Admin). |

<img width="500" alt="Blank diagram-6" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/48f19f3d-231d-483f-af99-ed8c8ec67149">

_Figure 6: \<AASM-UC.05\> User administrates accounts_

| **Nr. / ID**            | \<AASM-UC.06\>                                                                                                 |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Title**               | Find asset                                                                                                     |
| **Use Cases Objective** | The user searches for an asset to find it in the GUI or receives a notification that the asset is not present. |

<img width="500" alt="Blank diagram-7" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/63ceac1b-41f7-4fcb-a7b2-025a790bd0b6">

_Figure 7: \<AASM-UC.06\> User searches asset_

| **Nr. / ID**            | \<AASM-UC.07\>                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------- |
| **Title**               | Display asset                                                                       |
| **Use Cases Objective** | The user finds the asset and clicks on it for display purposes and further details. |

<img width="500" alt="Blank diagram-8" src="https://github.com/JoTec2002/TINF21C_AAS_Management/assets/96302829/bf30f4f1-45d4-4c11-93c2-706a8239d6f5">

_Figure 8: \<AASM-UC.07\> User wants to display asset_

# 4 Features

The following functionalities shall be met by the web application.

## 4.1 /AASM-REQ1/ Default landing page - GUI Components

The GUI has a home page where the user can browse the package explorer with AAS content and log in to an account. When the user logs in, he gets access to a customized package explorer with an extension of more functions and dynamically customized content depending on the user's user group.

## 4.2 /AASM-REQ2/ Identity & Access Management

The web application shall have centralized management of identities and access permissions, with role-based access rights. The web application shall have functions for authentication and authorization of users and a self-service for users such as email and password change.

## 4.3 /AASM-REQ3/ AAS content data management

The user (more precisely the user with the role of Admin) has the possibility to upload and delete AAS content. The content to be uploaded is in .aasx file format.

## 4.4 /AASM-REQ4/ Search functionalities

The user should be able to effectively find desired AAS content using search functions. The user should be able to effectively find the desired content of the AAS using search functions.

## 4.5 /AASM-REQ5/ Rest-API Support

The software shall support the V3 Rest-API spezified in https://v3.admin-shell-io.com/swagger/index.html standard for communication between the client and database system.

## 4.6 /AASM-REQ6/ Error Display

The software should check whether an error has occurred. If an error occurs, the user should receive an easily readable and understandable error message.

# 5 Product Data

The following lists the data structures of the web application.

## 5.1 /AASM-REQ7/ MongoDB Integration

The web application should enable persistent data storage with MongoDB as the database management system used.

# 6 Other Product Characteristics

This section describes the already known non-functional requirements for the product.

## 6.1 /AASM-NF10/ Usability

Usability is to be ensured by a simple layout and by a human-centered interface. It should be clear and easy to use so that the user can achieve the objectives efficiently and satisfactorily.

## 6.2 /AASM-NF20/ Reliability

Reliability is to be ensured by a responsive GUI with high error tolerance and a database with accurate and consistent data.

## 6.3 /AASM-NF30/ Performance

The software should orientate on the recommended page load time by Google (2 seconds).
Yet this time can vary, based on the internet connection and file size (e.g. images), therefore a loading time shorter than 7 seconds fulfils the requirements.

## 6.4 /AASM-NF40/ License

The software is published with a MIT License on GitHub.

## 6.5 System Environment

AAS Management is a web application and therefore only requires an Internet connection and an installed web browser on the computer work.

# 7 User group

The user group shall not depend on gender, marital status or age. The only dependencies are in the profession, here the user should be in contact with Industry 4.0, accordingly his place of residence is at best in an industrial state. Another dependency is the education with a school degree and the interest in technical topics.

# 8 References

[1] https://app.swaggerhub.com/apis/Plattform_i40/Entire-API-Collection/V1.0RC02#/

| Document author                    | Luka Dominik Pavic |
| ---------------------------------- | ------------------ |
| Created on                         | 11.10.2022         |
| Duale Hochschule Baden-Württemberg 
