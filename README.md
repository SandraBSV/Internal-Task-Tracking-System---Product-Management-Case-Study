# Internal Task Tracking System - Product Management Case Study

## Project Overview
This repository contains a comprehensive product management artifact portfolio for a new **Internal Task Tracking System** designed specifically for a FinTech organization with over 500 employees. The platform acts as a structured communication bridge, resolving alignment and ticket-routing friction between the **Support** and **Development** departments.

## Core Objectives
* **Eliminate Communication Chaos:** Transition from unstructured day-to-day coordination to highly automated, traceable workflows.
* **Mitigate Risk:** Implement iterative rollouts using Agile methodologies and the MoSCoW framework to protect budget and gather live behavioral data.
* **Ensure Security & Isolation:** Enforce Role-Based Access Control (RBAC) via corporate Single Sign-On (SSO) to safeguard sensitive financial data.

---

## 🗺️ Phase 1: Agile Product Roadmap & Strategy

### 1. Requirements Prioritization (MoSCoW)
The product features are prioritized across three key releases to balance development effort against operational value:

| Feature Module | MoSCoW Priority | Target Release | Rationale |
| :--- | :---: | :---: | :--- |
| **Ticket Creation Module** | Must Have | Release 1 | Core standardized intake form with mandatory logs. |
| **Ticket Processing Module** | Must Have | Release 1 | Centralized operational queue for engineering teams. |
| **Basic Infrastructure & RBAC** | Must Have | Release 1 | Foundational system security via corporate SSO. |
| **Notification System** | Should Have | Release 2 | Automated instant corporate messenger alerts (Slack/Teams). |
| **Sort & Filtration Capabilities** | Should Have | Release 2 | High-speed routing filters by priority, urgency, and tech team. |
| **Flexible Collaboration Tools** | Should Have | Release 2 | Visual in-ticket team developer tagging and `@mentions`. |
| **Automation Module** | Could Have | Release 3 | SLA breach automatic re-routing guardrails. |
| **Analytics Dashboard** | Could Have | Release 3 | Executive overview of response times and resolution rates. |
| **Custom Workflow Builder** | Could Have | Release 3 | No-code visual lifecycle constructor for system admins. |
| **AI Support Assistant** | Won't Have | Future | Out of immediate 3-release horizon to avoid scope creep. |
| **Mobile Application** | Won't Have | Future | Out of immediate 3-release horizon to avoid scope creep. |

### 2. Timeline and Release Horizon (Now-Next-Later)
* **NOW (Release 1: Core MVP | Aug 02, 2026 – Sep 16, 2026):** Focuses on creating the standardized communication bridge and core processing infrastructure.
* **NEXT (Release 2: Operational Efficiency | Sep 17, 2026 – Jan 01, 2027):** Focuses on ecosystem integration, automated alerting, and inter-department speed.
* **LATER (Release 3: Automation & Customization | Jan 02, 2027 – Jul 03, 2027):** Focuses on complete process flexibility, performance analytics, and dynamic admin tools.

---

## 🔒 Phase 2: Functional Unit Documentation (RBAC System)

### 1. User Story
> **As an** internal platform user (Support Agent, Developer, or Department Admin),  
> **I want to** securely log in using my corporate email SSO and have my interface customized based on my specific role permissions,  
> **So that** I can access necessary data to perform my work while protecting sensitive customer financial data from unauthorized access.

### 2. Use Case (UC-001) Summary
* **Actors:** System User, Identity Provider (IdP / Azure AD / Okta).
* **Pre-conditions:** User is an active employee listed in the corporate Identity Provider directory.
* **Post-conditions:** Successfully authenticated user is assigned a secure session token and routed to their role-specific dashboard view.
* **Alternative Flows Handled:** Invalid credentials, Unregistered corporate role groups (Access Denied triggers).

### 3. Acceptance Criteria (Gherkin Format)
* **Scenario 1 (Support Agent):** *Given* an active Support account, *When* logging in via SSO, *Then* grant Read/Write to Ticket Creation and Read-Only to the Developer Queue.
* **Scenario 2 (Developer):** *Given* a logged-in Developer, *When* opening the dashboard, *Then* expose status adjustments and comments, but hide administrative options.
* **Scenario 3 (Admin):** *Given* a logged-in Admin, *When* accessing routes, *Then* expose the "Workflow Builder Engine" configuration tabs.

---

## 📊 Phase 3: Technical & Architectural Diagrams

### 1. Authentication Sequence (UML)
The core repository documents the structural communication flow between the **User Interface**, **Auth Gateway**, **Identity Provider (IdP)**, and **RBAC Database** to securely issue tokens and load customized workspace permissions.

### 2. Relational Database Design (ERD)
The underlying system storage structure follows normalized data principles, establishing relations between multi-tenant corporate accounts, users, assigned items, and relational dependencies:

```dbdiagram
Table companies {
  id int [pk, increment]
  name varchar(255) [not null]
  description text
  address varchar(255) [not null]
}

Table users {
  id int [pk, increment]
  company_id int [not null]
  first_name varchar(100) [not null]
  last_name varchar(100) [not null]
  email varchar(150) [not null, unique]
  phone_number varchar(30)
}

Table books {
  id int [pk, increment]
  company_id int [not null]
  name varchar(255) [not null]
  author varchar(255) [not null]
  year int [not null]
  genre varchar(100)
}

Table user_books {
  user_id int [not null]
  book_id int [not null]
}
```

---

## 🛠️ Tools & Frameworks Applied
* **Product Strategy:** MoSCoW Prioritization Framework, Now-Next-Later Framework.
* **Product Discovery & Planning:** Jira Product Discovery (Gantt Chart and Matrix layouts).
* **Business Analysis Modeling:** Use Cases, User Stories, Gherkin Acceptance Criteria, BPMN Process Diagrams.
* **Data Modeling:** dbdiagram.io (Entity Relationship Diagramming).
* **UI/UX Prototyping:** Low/High-Fidelity Wireframes for Enterprise portals.

---
**Case Authored By:** Oleksandra Butko (Business Analyst)
