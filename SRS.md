# **Software Requirements Specification**  
### for  
## **National Disaster Response System**

---

**Sovon Mallick, Nasrin Akter Shimu, Sunirmol Mollik, Sadman Sakib Sarkar,**  
**Syeda Faria Sithi, Musfikus Salihin Sifat**  

<div align="center">
  Department of Computer Science and Engineering  
  Jahangirnagar University  
  Savar, Dhaka-1342  
</div> 

**September 16, 2024**

---
 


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
   - **Characteristics:**
     - Volunteers access training modules and related materials to prepare themselves for any disaster.
     - They receive alerts for probable disasters.
     - They receive assistance request notifications and orders from the disaster response team.
     - Volunteers communicate with the response team to share updates, report progress, and request support if needed.

3. **Disaster Response Team**
   - **Characteristics:**
      - Disaster response team receives verified reported incidents or disasters, analyzes them, and notifies and dispatches response units as necessary.
      - They initiate relief collection activities if needed.
      - They assess reported damages and allocate resources accordingly.
      - They coordinate NGOs, medical teams, rescue teams, and other organizations, and monitor their activities during any disaster or incident.


4. **Government Authorities**
   - **Characteristics:**
     - Government authority tracks disaster conditions, analyzes the impact, and makes decisions to tackle it.
     - They coordinate national and regional response efforts and dispatch critical resources.
     - They send mass alerts, advisories, and instructions to the general public and response teams.

5. **Administrators**
   - **Characteristics:**
     - Admins review reported incidents, verify them, and send them to the response team.
     - They manage user accounts based on roles and verify provided information for important roles.
     - Admins handle any reported issues to improve user experience.
     - They connect general users with the disaster response team and other associated authorities.
## 2.2 User Needs

The National Disaster Management System (NDRS) must address the needs of a diverse range of users to ensure effective disaster management and communication. The primary user categories and their specific needs are as follows:
