**Customer:** Rentschler & Holder
 Rotebühlplatz 41
 70178 Stuttgart

**Supplier:** Team 2 (Paul Brenner, Jonas Alexander Graubner, Mohaddeseh Tibashi, Selvana Dwi Ayunda, Luka Dominik Pavic)
 Rotebühlplatz 41
 70178 Stuttgart

# Version History

| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
| 0.1 | 28.04.2023 | Jonas Graubner | Created |
| 1.0 | 12.05.2023 | Jonas Graubner | Finalization |


# Table of content
- [1. Scope](#1-scope)
- [2. Glossary](#2-glossary)
- [3. Module Requirements](#3-module-requirements)
  * [3.1. User View](#31-user-view)
  * [3.2. Requirements](#32-requirements)
  * [3.3. Module Context](#33-module-context)
- [4. Analysis](#4-analysis)
- [5. Design](#5-design)
- [6. Implementation](#6-implementation)
- [7. Module Tests](#7-module-tests)

# 1. Scope

The Module enables the admin user to administrate the users on the AASX Server.

# 2. Glossary

AAS - asset administration shell 
AASX - file format to store an asset
AASX server - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 3. Module Requirements

## 3.1. User View



## 3.2. Requirements

This module fufills the following requirements:

- AASM-REQ2 Identity & Access Management
- AASM-REQ6 Error Display
- AASM-NF10 Usability

## 3.3. Module Context

This Module uses also the Rest-API from MOD02. It reads and writes on this API to display, add or edit the users.

# 4. Analysis

The View reads from the following sobmodel to display the users: 
- myAASwithGlobalSecurityMetaModel/SecuritySettingsForServer/roleMapping.

To Add or Edit an user the following submodels have to be read and written to:
- myAASwithGlobalSecurityMetaModel/SecuritySettingsForServer/basicAuth
- myAASwithGlobalSecurityMetaModel/SecuritySettingsForServer/roleMapping.

# 5. Design

# 6. Implementation

Code found here:
https://github.com/JoTec2002/TINF21C_AAS_Management/blob/main/SOURCE/frontend/src/Pages/AdminDashboard.js

# 7. Module Tests

