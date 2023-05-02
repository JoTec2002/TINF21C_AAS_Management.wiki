**Customer:** Rentschler & Holder
 Rotebühlplatz 41
 70178 Stuttgart

**Supplier:** Team 2 (Paul Brenner, Jonas Alexander Graubner, Mohaddeseh Tibashi, Selvana Dwi Ayunda, Luka Dominik Pavic)
 Rotebühlplatz 41
 70178 Stuttgart

# Version History

| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
| 0.1 | 02.05.2023 | Jonas Graubner | Created 1-3 |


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

The AASX Server used in this Project is based on the AASX Server from the IDTA [IDTA Github](https://github.com/admin-shell-io/aasx-server).

# 2. Glossary

AAS - asset administration shell
AASX - file format to store an asset
AASX server - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 3. Module Requirements

## 3.1. User View

The user has no view for this module, since this module provides the API.
Nonetheless there is a simple Backend visualization found at the root path of the Webserver (example: http://localhost) it is not ment for enduser use it'S just ment for developers.
If the AASX Server runs into an error he will always respond with an semy user-readable error.

## 3.2. Requirements

This Module provides the REST-API for the frontend hereby it fulfills the following Requirements.

- AASM-REQ2 Identity & Access Management
- AASM-REQ3 AAS content data management
- AASM-REQ5 Rest-API Support
- AASM-REQ6 Error Display
- AASM-REQ7 MongoDB Integration
- AASM-NF20/ Reliability
- AASM-NF30 Performance

## 3.3. Module Context

This implemantation of an AASX Server is based on the [AASX Server of the IDTA](https://github.com/admin-shell-io/aasx-server).
This Server was modified in multiple ways.
First was added an extra Class which houses the MongoDB Interface (s. MOD01).
In the second step all internal API Methods were rewritten to read from MongoDB instead of the internal Array.
Lastly the security Check Method was enhanced so that it can accomidate a more widly type of request from the V3 standard.

# 4. Analysis

# 5. Design

# 6. Implementation

# 7. Module Tests

