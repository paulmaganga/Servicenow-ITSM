# ServiceNow ITSM Optimization & Incident Management Lab

A hands-on implementation and configuration project within a ServiceNow Personal Developer Instance (PDI). This project demonstrates the setup of an Enterprise IT Service Management (ITSM) lifecycle, optimizing incident management routing, automated prioritization, and customized technical workflows to streamline service desk operations.
# Project Overview:
This repository documents a hands-on technical lab focused on configuring, managing, and optimizing a **ServiceNow Personal Developer Instance (PDI)** to simulate a real-world IT Help Desk environment. The project demonstrates core proficiencies in ITIL frameworks, user administration, incident lifecycles, and queue management.

---

## 🛠️ Phase 1: Environment Setup & Administration

* **Instance Provisioning:** Deployed and configured a ServiceNow PDI running the latest stable release to simulate an enterprise ITSM ecosystem.
* **User & Group Architecture:** * Created active user profiles (e.g., `Allan Schwantd`) to simulate end-users/callers.
  * Established functional IT support groups, including the **Help Desk** group.
  * Provisioned ITIL fulfillment roles (`itil`) to service desk agents (e.g., `Roby Brian`) to grant proper ticket-handling permissions.
  * <img width="1763" height="872" alt="Servicenow sign up" src="https://github.com/user-attachments/assets/6e75ae29-e5f2-432e-bc38-989a3a341bbe" />
<img width="1805" height="912" alt="Setting up instance" src="https://github.com/user-attachments/assets/9e382515-1b6e-47db-aea6-7ad4c8b9aa18" />
  <img width="1826" height="813" alt="Start building" src="https://github.com/user-attachments/assets/8300f7d9-90ad-449e-b1e8-a35914f7060c" />
  <img width="1688" height="901" alt="Creating a new user" src="https://github.com/user-attachments/assets/9be87cff-13de-4e2a-8d4e-53638a99117b" />



---

## 📥 Phase 2: Incident Intake & Assignment

* **Ticket Creation:** Handled multi-channel incident ingestion. For example, logged **[INC0010005](https://dev428450.service-now.com/now/nav/ui/classic/params/target/incident_list.do%3Fsysparm_userpref_module%3D283b6424c611228501ffeaea1e115220%26sysparm_query%3Dactive%253Dtrue%255Eassigned_to%253Djavascript%3AgetMyAssignments()%255EEQ%26active%3Dtrue%5Eassigned_to%3Djavascript%3Ags.user_id())** for a corporate user experiencing critical communication blockers (*"Allan's email is not working"*).
* **Triage & Categorization:** Classified the incident under the **Software** category to ensure accurate tracking and reporting.
* **Routing Matrix:** Evaluated impact and urgency to set a **4 - Low** priority, then routed the ticket directly to the **Help Desk** assignment group queue.
* **Ownership Assignment:** Assigned the record to a dedicated agent (`Roby Brian`) to ensure clear accountability and prevent ticket stagnation.
<img width="1885" height="877" alt="Creating new incident" src="https://github.com/user-attachments/assets/cf4e96e3-67ae-406b-920e-cdeeab2198f2" />
<img width="1812" height="787" alt="Creating incident" src="https://github.com/user-attachments/assets/f244f8e0-f5b7-4d8b-9fba-981beb8d7f30" />

---

## ⚙️ Phase 3: Investigation, Resolution & Closure

> **Scenario Example (INC0010005):** Email Access Restored
>
> * **Investigation:** Analyzed the user's account status, validated mail server connectivity, and isolated the root cause affecting incoming/outgoing mail workflows.
> * **Remediation:** Executed technical troubleshooting steps to restore full email functionality for the caller.
> * **State Transition:** Documented resolution notes detailing the fix and transitioned the incident state from *Active* to **Resolved**, satisfying standard Service Level Agreements (SLAs).
> * <img width="1893" height="816" alt="Incident Resolved" src="https://github.com/user-attachments/assets/afbf663e-cc60-472e-a538-682780852f0c" />



---

## 🚀 Key Technical Skills Demonstrated

* **ITSM Platforms:** ServiceNow Configuration & Administration
* **ITIL Framework:** Incident Management, Request Fulfillment, Queue Management
* **Access Management:** User Provisioning, Group Mapping, Role-Based Access Control (RBAC)
* **Soft Skills:** Technical Documentation, Analytical Troubleshooting, Service Delivery
