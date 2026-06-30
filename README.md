# Project Repository: Zero-Trust Data Pipeline

## 1. Project Charter

### Objective
To build a highly secure, automated data access pipeline that protects a sensitive file named TOP SECRET residing within the Important-Information-ABC SharePoint Online Team Site.

### Core Architecture
* **Identity & Governance:** Manage access for our two test users via a Microsoft Entra Identity Governance (MEIG) access package, gating membership into a centralized Security Group.
* **Access Enforcement:** Utilize a Microsoft Entra ID Conditional Access (CA) policy paired with a SharePoint Online authentication context to serve as the primary compliance gate for the file.
* **Advanced Security Extensions:** Layer on real-time protection using Microsoft Entra ID Protection (MEIDP) risk gates, prevent data exfiltration via Conditional Access App Control (CAAC) session policies, and enforce instant token revocation via Continuous Access Evaluation (CAE).

---

## 2. Master Order of Operations

### Phase 1: Foundation (COMPLETED)
* [x] Step 1: Initialize SharePoint Online Team Site (`Important-Information-ABC`).
* [x] Step 2: Create the target file (`TOP SECRET`) inside the SharePoint Online Document Library.
* [x] Step 3: Create two test user identities (`info1` and `info2`) in the Microsoft Entra ID portal.

### Phase 2: Identity Governance & Gating (NEXT UP)
* [ ] Step 4: Create a dedicated Microsoft Entra ID Security Group to act as the access vehicle.
* [ ] Step 5: Configure a Microsoft Entra Identity Governance (MEIG) Access Package to manage time-bound, eligible membership for that Security Group.
* [ ] Step 6: Create a SharePoint Online Authentication Context in the Microsoft Entra ID portal.
* [ ] Step 7: Build the Microsoft Entra ID Conditional Access (CA) Policy linking the Security Group to the SharePoint Online Authentication Context.
* [ ] Step 8: Assign the Authentication Context directly to the TOP SECRET file/library in SharePoint Online.

### Phase 3: Advanced Security Extensions
* [ ] Step 9: Implement a Conditional Access App Control (CAAC) session policy to block file downloads.
* [ ] Step 10: Integrate Microsoft Entra ID Protection (MEIDP) sign-in risk gates to block compromised sessions.
* [ ] Step 11: Enable Continuous Access Evaluation (CAE) to force immediate token revocation upon access package expiration.
* [ ] # Project Repository: Zero-Trust Data Pipeline (Part 1 Complete)

## 1. Project Charter

### Objective
To build a highly secure, automated data access pipeline that protects a sensitive file named TOP SECRET residing within the Important-Information-ABC SharePoint Online Team Site.

### Core Architecture
* **Identity & Governance:** Manage access for our two test users via a Microsoft Entra Identity Governance (MEIG) access package, gating membership into a centralized Security Group.
* **Access Enforcement:** Utilize a Microsoft Entra ID Conditional Access (CA) policy paired with a SharePoint Online authentication context to serve as the primary compliance gate for the file.
* **Advanced Security Extensions:** Layer on real-time protection using Microsoft Entra ID Protection (MEIDP) risk gates, prevent data exfiltration via Conditional Access App Control (CAAC) session policies, and enforce instant token revocation via Continuous Access Evaluation (CAE).

---

## 2. Master Order of Operations

### Phase 1: Foundation (COMPLETED)
* [x] Step 1: Initialize SharePoint Online Team Site (`Important-Information-ABC`).
* [x] Step 2: Create the target file (`TOP SECRET`) inside the SharePoint Online Document Library.
* [x] Step 3: Create two test user identities (`info1` and `info2`) in the Microsoft Entra ID portal.

### Phase 2: Identity Governance & Gating (PARTIALLY COMPLETED)
* [x] Step 4: Create a dedicated Microsoft Entra ID Security Group (`Project-TopSecret-Access`) to act as the access vehicle.
* [x] Step 6: Create a SharePoint Online Authentication Context (`TopSecret-File-Gate`) in the Microsoft Entra ID portal.
* [x] Step 7: Build the Microsoft Entra ID Conditional Access (CA) Policy (`CA-TopSecret-AuthContext-Gate`) linking the Security Group to the SharePoint Online Authentication Context.
* [ ] Step 5: Configure a Microsoft Entra Identity Governance (MEIG) Access Package to manage time-bound, eligible membership for that Security Group. (DEFERRED TO PART 2)
* [ ] Step 8: Assign the Authentication Context directly to the TOP SECRET file/library in SharePoint Online. (DEFERRED TO PART 2)

### Phase 3: Advanced Security Extensions (DEFERRED)
* [ ] Step 9: Implement a Conditional Access App Control (CAAC) session policy to block file downloads.
* [ ] Step 10: Integrate Microsoft Entra ID Protection (MEIDP) sign-in risk gates to block compromised sessions.
* [ ] Step 11: Enable Continuous Access Evaluation (CAE) to force immediate token revocation upon access package expiration.
