# Software Requirements Specification
for
National Disaster Response System

Sovon Mallick, Nasrin Akter Shimu, Sunirmol Mollik, Sadman Sakib Sarkar,  
Syeda Faria Sithi, Musfikus Salihin Sifat  
Department of Computer Science and Engineering  
Jahangirnagar University  
Savar, Dhaka-1342  
September 16, 2024  

## Contents

1. [Introduction](#introduction)
   - [Purpose](#purpose)
   - [Intended Audience](#intended-audience)
   - [Intended Use](#intended-use)
   - [Product Scope](#product-scope)
     - [Purpose](#purpose-1)
     - [Benefits and Objectives](#benefits-and-objectives)
     - [Alignment with Corporate Goals](#alignment-with-corporate-goals)
     - [Relating to Business Strategies](#relating-to-business-strategies)
   - [Risk Definition](#risk-definition)
2. [Overall Description](#overall-description)
   - [User Classes and Characteristics](#user-classes-and-characteristics)
     - [User class: Citizens](#user-class-citizens)
     - [User class: Volunteers](#user-class-volunteers)
     - [User class: Disaster Response Team](#user-class-disaster-response-team)
     - [User class: Government authorities](#user-class-government-authorities)
     - [User class: Administrators](#user-class-administrators)
   - [User Needs](#user-needs)
     - [Citizens](#citizens)
     - [Volunteers](#volunteers)
     - [Disaster Response Team](#disaster-response-team)
     - [Government Authorities](#government-authorities)
     - [Administrators](#administrators)
   - [Operating Environment](#operating-environment)
     - [Hardware Platform](#hardware-platform)
     - [Operating System and Versions](#operating-system-and-versions)
     - [Software Components and Applications](#software-components-and-applications)
     - [Database Compatibility](#database-compatibility)
     - [Network Requirements](#network-requirements)
   - [Constraints](#constraints)
     - [Budgetary Limitations](#budgetary-limitations)
     - [Time Constraints](#time-constraints)
     - [Hardware and Infrastructure](#hardware-and-infrastructure)
     - [Data Privacy and Security Regulations](#data-privacy-and-security-regulations)
     - [Interoperability with Legacy Systems](#interoperability-with-legacy-systems)
     - [Geographical Constraints](#geographical-constraints)
     - [Human Resource Availability](#human-resource-availability)
     - [Disaster-Specific Requirements](#disaster-specific-requirements)
     - [User Load Handling](#user-load-handling)
     - [Training and Adoption](#training-and-adoption)
   - [Assumptions](#assumptions)
3. [Requirements](#requirements)
   - [Functional Requirements](#functional-requirements)
     - [Report Incident and Request Assistance](#report-incident-and-request-assistance)
     - [Coordinate Volunteers and NGOs](#coordinate-volunteers-and-ngos)
     - [Facilitate Training](#facilitate-training)
     - [Donation Management](#donation-management)
     - [Emergency Shelter Center Information](#emergency-shelter-center-information)
     - [Get Guidelines about Incident](#get-guidelines-about-incident)
     - [Assess Damage](#assess-damage)
     - [Manage News Board](#manage-news-board)
     - [Emergency Authorities Contact Information](#emergency-authorities-contact-information)
     - [Inform Media](#inform-media)
     - [Notify Real-time Alert (General & Emergency)](#notify-real-time-alert-general-emergency)
     - [Archive Previous Incidents](#archive-previous-incidents)
   - [Non-Functional Requirements](#non-functional-requirements)
     - [Performance Requirements](#performance-requirements)
     - [Safety Requirements](#safety-requirements)
     - [Security Requirements](#security-requirements)
     - [Quality Requirements](#quality-requirements)

## 1 Introduction

### 1.1 Purpose

This document outlines the software requirements for the National Disaster Response System (NDRS), version 1.0. The primary goal of this system is to provide a comprehensive platform for disaster preparedness, response, and recovery. The system enables government agencies, disaster management authorities, volunteers, and citizens to efficiently coordinate during disaster events by offering tools for early warnings, damage assessment, and resource allocation.

In the NDRS, users can access disaster-related training materials, real-time updates, and report incidents or damages in affected areas. The system helps authorities manage relief efforts, assess the extent of disaster impacts, and organize resources for effective recovery operations. Citizens and volunteers are empowered with tools to stay informed, participate in relief efforts, and prepare themselves for potential disasters.

The mission of the NDRS is to enhance national disaster preparedness, reduce response times, and improve coordination between all stakeholders, ultimately minimizing loss of life and property during disasters. This document provides a detailed overview of the required features, performance standards, limitations, and integrations necessary to develop, implement, and maintain the disaster response system. It covers the complete system, ensuring that all components are addressed, from user interaction to backend processing and data security.

### 1.2 Intended Audience

The National Disaster Response System is intended for the following individuals and teams within the organization and related stakeholders:

- **Developers:**
  - *Purpose:* To use the SRS as a blueprint for implementing the system’s functional and non-functional requirements, ensuring alignment with the system design, architecture, and features.
  - *Focus Areas:* Functional requirements, system architecture, data models, and integration points.

- **Testers/Quality Assurance (QA) Team:**
  - *Purpose:* To validate that the system meets the specified requirements and functions as expected. This team will use the SRS to design test cases and scenarios.
  - *Focus Areas:* Functional requirements, performance criteria, security standards, and user acceptance testing (UAT) conditions.

- **Project Managers:**
  - *Purpose:* To oversee the project’s development lifecycle, ensuring that it stays on schedule and within budget, while also meeting the defined scope outlined in the SRS.
  - *Focus Areas:* Overall system goals, timelines, deliverables, milestones, and risk factors.

- **Stakeholders (Leadership Teams, Disaster Management Authorities):**
  - *Purpose:* To ensure that the system aligns with organizational objectives and serves its intended purpose. Leadership teams will refer to the SRS to track progress and assess the system’s capabilities.
  - *Focus Areas:* System overview, project scope, and high-level functionality, especially concerning disaster response efficiency.

- **Sales and Marketing Teams:**
  - *Purpose:* To understand the capabilities and features of the system for promotion and outreach. They may refer to the SRS to highlight the system’s value in public relations, advocacy, or partnerships with NGOs and government bodies.
  - *Focus Areas:* Key system features, benefits, and differentiators that address community needs and disaster response efficiency.

### 1.3 Intended Use

The National Disaster Response System SRS will serve as a guiding document throughout the software development lifecycle and will be used in the following ways:

1. **For Developers:**
   - The SRS will provide a clear set of functional and non-functional requirements that guide the coding and implementation of the system. Developers will refer to the document to ensure that all specified features, such as disaster reporting, damage assessment, and training modules, are correctly implemented according to client expectations.

2. **For Testers/QA Team:**
   - The SRS will serve as the basis for creating detailed test cases, ensuring that all system functionalities, including performance, security, and usability, are tested thoroughly. Testers will use the document to verify that the final product meets the defined requirements.

3. **For Project Managers:**
   - Project managers will use the SRS to track progress and ensure that the development team is on course to meet the specified requirements. The SRS will be referred to during project reviews and for coordinating with stakeholders to ensure that the system is being developed according to plan.

4. **For Stakeholders:**
   - The SRS will provide stakeholders with a clear understanding of the system’s objectives, ensuring that the development aligns with organizational goals. Stakeholders will review the SRS to confirm that the system’s features and functionalities meet the expected outcomes, especially regarding disaster response and community impact.

5. **For Sales and Marketing Teams:**
   - Sales and marketing teams will utilize the SRS to highlight key features and benefits of the system, helping them communicate its importance and effectiveness to potential users and partners, including government agencies and relief organizations.

## 1.4 Purpose
The National Disaster Response System (NDRS) aims to streamline disaster management by providing tools for early warnings, damage assessment, and resource allocation. Its purpose is to enhance the efficiency of disaster preparedness, response, and recovery, ultimately reducing the impact of disasters on communities.

## 1.4.1 Benefits and Objectives
- **Enhancing Preparedness:** Provides training materials to help citizens and volunteers prepare for disasters.
- **Real-Time Coordination:** Enables real-time communication between authorities and responders.
- **Damage Reporting:** Allows users to report and assess damages to prioritize relief efforts.
- **Efficient Response:** Automates disaster response to minimize delays and improve recovery.

## 1.4.2 Alignment with Corporate Goals
The NDRS supports national goals of improving disaster management infrastructure and reducing the human and economic impacts of disasters.

## 1.4.3 Relating to Business Strategies
By implementing the NDRS, governments can modernize disaster management processes, making them more efficient and responsive to community needs.

## 1.5 Risk Definition
The Software Requirement Specification for the National Disaster Response System (NDRS) outlines potential risks that may arise during the implementation and operation of the system. These risks include:

- **Inadequate User Engagement:** Risk that citizens and volunteers may not actively use the platform for preparedness and response, reducing its overall effectiveness in disaster situations.
- **Overload on Response Teams:** Risk that disaster management authorities and volunteers may face overwhelming workloads during large-scale disasters, impacting their ability to respond efficiently through the platform.
- **Miscommunication Among Stakeholders:** Risk that different stakeholders, including government agencies, responders, and citizens, may misinterpret the system’s requirements, leading to misalignment in system usage and disaster response coordination.
- **Failure to Utilize Training Modules:** Risk that users may not fully utilize the provided training materials, which could result in inadequate preparedness for handling real disaster situations.
- **Security Breaches:** Risk that unauthorized access to sensitive data, such as citizen information and disaster reports, could compromise the security and integrity of the system, requiring strong cybersecurity measures.
- **Changes in Disaster Protocols:** Risk that evolving disaster management protocols or government regulations may not be promptly reflected in the system, leading to outdated procedures and potentially ineffective disaster response efforts.
- **System Downtime During Critical Events:** Risk that the platform may experience technical failures or downtime during major disaster events, preventing users from accessing vital information or reporting incidents when most needed.

# Chapter 2: Overall Description

## 2.1 User Classes and Characteristics
The user classes of the National Disaster Response System (NDRS) are categorized as follows:

1. **Citizens (Registered and General)**
   - **Characteristics:**
     - Browse the system for real-time information about ongoing or upcoming disasters.
     - Access guidelines for disaster preparedness to minimize damage.
     - Obtain emergency contacts based on their needs and location.
     - Get information on active shelter centers based on incidents and location.
     - Registered citizens can report incidents to get help from the disaster response team.
     - Receive daily weather forecasts and alerts for probable incidents and emergency situations.
     - Participate in relief collection activities by donating money, clothes, food, and other items.

2. **Volunteers**
3. **Disaster Response Team**
4. **Government Authorities**
5. **Administrators**
