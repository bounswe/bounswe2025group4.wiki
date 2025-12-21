# Customer Milestone 3 Report of CMPE 451 Fall 2025

**Deliverable:** Done   
**Report Date:** 21.12.2025, 17:00  
**Group Number:** 4


## 1. Weekly Reports and Meeting Notes
- **Weekly Reports:** [Weekly Reports Link](https://github.com/bounswe/bounswe2025group4/wiki/Weekly-Reports)
- **Meeting Notes:** [Meeting Notes Link](https://github.com/bounswe/bounswe2025group4/wiki/Meeting-Notes)

---

## 2. Project Documentation
- **Final SRS:** [Updated SRS Link](https://github.com/bounswe/bounswe2025group4/wiki/Requirements)
- **Final Design:** 
  - [Class Diagram Link](https://github.com/bounswe/bounswe2025group4/wiki/Updated-Class-Diagram)
  - [Use Case Diagram Link](https://github.com/bounswe/bounswe2025group4/wiki/Use-Case-Diagram-Final)
  - [Sequence Diagrams Link](https://github.com/bounswe/bounswe2025group4/wiki/Sequence-Diagrams)
- **API Documentation:** [Swagger link](https://jobboard-backend-728855696411.europe-west1.run.app/swagger-ui/index.html)
- **Deployed Web App:** https://bounswe-jobboard.pages.dev
- **Mobile Release:** [1.0.0 (Official release)](https://github.com/bounswe/bounswe2025group4/releases/tag/customer-milestone-3_cmpe451-fall2025)
---

### Executive Summary

#### 1. **Project Status Summary:**  
The project has reached a stable and feature-complete state aligned with the objectives defined at the beginning of the term. By the Final Milestone, the system evolved into a cohesive, end-to-end application that integrates backend services, frontend web interfaces, mobile application, and supporting infrastructure in a consistent and testable manner. Core functionalities such as ethical job listings, job applications, volunteering, mentorship and resume review workflows, workplace reviews, networking forum interactions, notifications, activity tracking, and administrative moderation are implemented and integrated across the system.

From a technical perspective, the project demonstrates a mature software engineering process: requirements were translated into modular components, APIs were documented and consumed consistently, and critical user flows were validated through testing. The final state reflects a shift from feature construction to stabilization, polish, and verification, indicating readiness for demonstration and evaluation rather than continued exploratory development.

#### 2. **Deliverable Status:**  
All major deliverables required for the Final Milestone have been completed and are traceable through the repository:

- **Requirements & Design Artifacts:** Functional and non-functional requirements are documented and reflected in implemented features such as role-based access, notification handling, moderation tools, and ethical filtering mechanisms.
- **Implementation:**  
  - Backend delivers RESTful APIs supporting job postings, applications, mentorship, reviews, forum activities, notifications, activity streams, and admin moderation.
  - Frontend and Mobile implement user-facing workflows including job search and application, profile management, badges, activity streams, forum statistics, notifications, and mentorship dashboards.
  - Frontend additionaly implements an interface for the administration, accessed only by the admin users.
- **Testing:** Unit, integration, and end-to-end testing frameworks are established, with E2E tests covering critical flows such as job applications.
- **Documentation:** API documentation via Swagger is finalized, and repository artifacts (issues, PRs, wiki pages) reflect verifiable individual and group contributions.
- **Demo Readiness:** The system is populated with realistic mock data, enabling meaningful demonstration of end-to-end user scenarios.

Overall, the deliverables are complete, integrated, and aligned with the expectations of the Final Milestone.

#### 3. **Final Release Notes:**  
The final release consolidates features introduced incrementally throughout the milestones into a stable version of the platform. Key highlights include:
- Fully functional job posting and application flow with ethical policy tagging.
- Enabling non-profit volunteering positions to be opened, as well as the support for disabled individuals.
- Mentorship and resume review workflows with notifications and status tracking.
- Workplace reviews with helpful vote counts and aggregated statistics.
- Networking forum with activity logging and community dashboard statistics.
- User profiles enriched with badges, activity streams, and extended personal information.
- Admin moderation and reporting tools enabling content governance.
- Notification system integrated across backend and frontend.
- Refactored frontend architecture and standardized data fetching using TanStack Query.
- Improved UI/UX consistency, localization, error handling, and edge-case management.
- Established testing infrastructure supporting quality assurance for critical flows.

This release focuses on completeness, consistency, and demonstrability rather than introducing experimental features.

#### 4. **Process Improvements:**  
Based on feedback from earlier milestones, the team introduced several process-level improvements:
- **Stronger Issue and PR Discipline:** Tasks were broken down more granularly, with clearer acceptance criteria and tighter linkage between issues and pull requests. This improved traceability and evaluation readiness.
- **More Domain Specific and Defined Features:** Features that mean something to the app based on the domain rather than generic features are prioritized, new flows added such as resume review screens.
- **Earlier Focus on Refactoring:** Architectural refactors, especially on the frontend and API service layers, were prioritized before adding new features. This reduced technical debt and simplified later integrations.
- **Testing as a First-Class Concern:** Testing frameworks (unit, integration, E2E) were planned and set up earlier compared to previous milestones, improving confidence in feature stability.
- **Improved Cross-Team Coordination:** Backend–frontend alignment improved through clearer API contracts, Swagger documentation, and systematic code reviews, reducing late-stage integration issues.

These changes led to smoother final integration, fewer regressions near the deadline, and a more polished demo experience.

#### 5. **Final Milestone Demo Reflections:**  
The Final Milestone Demo highlighted the importance of realistic data and coherent user journeys. Populating the system with meaningful mock data significantly improved the clarity of the demo, allowing customers to understand feature interactions rather than isolated components. The demo also showed that UI polish and error handling are as critical as core functionality when presenting a system to an external audience.

One key lesson learned is that integration and demo preparation require dedicated time. Even when features are “implemented,” aligning them into a seamless narrative for demonstration exposed minor gaps that were not apparent during isolated development. The demo reinforced the value of end-to-end testing and early demo rehearsals.

#### 6. **What Could Have Been Done Differently:**  
In hindsight, several adjustments at the start of the project could have further improved the outcome:
- **Earlier End-to-End Perspective:** Designing user flows and demo scenarios earlier could have guided implementation priorities more effectively and reduced last-minute adjustments.
- **Earlier Testing Strategy Definition:** While testing was eventually integrated, defining coverage goals and E2E scenarios from the first milestone could have further reduced integration risk.
- **Stronger Initial Architecture Decisions:** Some refactors later in the project indicate that earlier architectural discussions—especially around frontend module boundaries and API service design—could have saved time.
- **More Structured Demo Planning:** Treating the demo itself as a deliverable earlier would have allowed incremental validation of presentation readiness, not just feature completeness.

Despite these points, the project demonstrates steady improvement across milestones and reflects a learning-oriented development process consistent with the goals of the course.


---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs / Issues |
|------------|-------------------------|--------------------|
| **Yağız Kaan Aydoğdu** | Led frontend development during Milestone 3 by implementing core user-facing features such as notifications, badges, activity stream, forum statistics, and helpful votes UI. Refactored frontend architecture and data layer using TanStack Query to improve maintainability and performance. Established end-to-end testing infrastructure with Selenium and implemented E2E tests for critical flows (e.g., job application). Focused on UI/UX polish, localization, routing improvements, and edge-case handling, while coordinating closely with backend developers to ensure API consistency and stable integration. | [PR #533](https://github.com/bounswe/bounswe2025group4/pull/533), [PR #532](https://github.com/bounswe/bounswe2025group4/pull/532), [PR #529](https://github.com/bounswe/bounswe2025group4/pull/529), [PR #528](https://github.com/bounswe/bounswe2025group4/pull/528), [PR #523](https://github.com/bounswe/bounswe2025group4/pull/523), [PR #521](https://github.com/bounswe/bounswe2025group4/pull/521), [PR #491](https://github.com/bounswe/bounswe2025group4/pull/491), [Issue #371](https://github.com/bounswe/bounswe2025group4/issues/371), [Issue #518](https://github.com/bounswe/bounswe2025group4/issues/518) |
| **Mehmet Batuhan Çok** | Implemented the complete mobile badge system, including UI components, animations, centralized state management, backend badge API integration, and full localization support (English, Turkish, and Arabic). Enabled badge progress tracking, detailed badge views, and profile-level badge summaries while ensuring proper loading and error handling. Additionally, reviewed and validated mobile registration flow updates and badge definition tasks to ensure consistency with backend changes. | [PR #513](https://github.com/bounswe/bounswe2025group4/pull/513), [Issue #478](https://github.com/bounswe/bounswe2025group4/issues/478), [Issue #502](https://github.com/bounswe/bounswe2025group4/issues/502), [Issue #495](https://github.com/bounswe/bounswe2025group4/issues/495) |
| Sezer Çot | I implemented a complete **real-time** notification system using. I updated the registration flow to require some fields, and to simultaneously create a user profile. I also updated the mentorship request and related flows. In addition, I reviewed and validated multiple pull requests, including the enhanced API documentation, the activity stream implementation (verifying its overall flow and functionality), and the badge system implementation, ensuring correct behavior and end-to-end integration. | [Issue #271](https://github.com/bounswe/bounswe2025group4/issues/271), [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506), [Issue #475](https://github.com/bounswe/bounswe2025group4/issues/475), [PR #494](https://github.com/bounswe/bounswe2025group4/pull/494), [Issue #492](https://github.com/bounswe/bounswe2025group4/issues/492), [PR #497](https://github.com/bounswe/bounswe2025group4/pull/497) |
| Enver Eren | I implemented backend admin moderation and reporting endpoints, added helpful count logic for workplace reviews, and finalized Swagger documentation; additionally reviewed and validated multiple PRs for backend–frontend consistency. | [PR #525](https://github.com/bounswe/bounswe2025group4/pull/525), [Issue #516](https://github.com/bounswe/bounswe2025group4/issues/516), [PR #501](https://github.com/bounswe/bounswe2025group4/pull/501), [Issue #260](https://github.com/bounswe/bounswe2025group4/issues/260), [PR #484](https://github.com/bounswe/bounswe2025group4/pull/484), [Issue #481](https://github.com/bounswe/bounswe2025group4/issues/481) |
| İsmail Tarık Erkan | [Summary] | [Link #1], [Link #2] |
| Asaf Kanlıpıçak | I have implemented core backend features including the activity stream and account deletion systems. I have finalized critical changes and bug fixes for the forum module to ensure system stability. I have contributed to and reviewed system-wide API documentation via Swagger and performed peer reviews to maintain high code quality across the backend repository. | [PR #498](https://github.com/bounswe/bounswe2025group4/pull/498), [PR #508](https://github.com/bounswe/bounswe2025group4/pull/508), [PR #524](https://github.com/bounswe/bounswe2025group4/pull/524), [PR #525](https://github.com/bounswe/bounswe2025group4/pull/525), [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506), [Issue #479](https://github.com/bounswe/bounswe2025group4/issues/479), [Issue #507](https://github.com/bounswe/bounswe2025group4/issues/507), [Issue #520](https://github.com/bounswe/bounswe2025group4/issues/520)  |
| Hande Karabul | I contributed to frontend development during Milestone 3 by working on the mentorship flow rework, admin and report-related UI functionality, and mentorship navigation improvements. I also reviewed selected frontend changes, including TanStack Query migration and UI theming, to support usability, correctness, and consistency across the application. | [PR #510](https://github.com/bounswe/bounswe2025group4/pull/510), [PR #512](https://github.com/bounswe/bounswe2025group4/pull/512), [PR #500](https://github.com/bounswe/bounswe2025group4/pull/500), [PR #505](https://github.com/bounswe/bounswe2025group4/pull/505), [PR #491](https://github.com/bounswe/bounswe2025group4/pull/491), [PR #511](https://github.com/bounswe/bounswe2025group4/pull/511), [Issue #275](https://github.com/bounswe/bounswe2025group4/issues/275), [Issue #483](https://github.com/bounswe/bounswe2025group4/issues/483), [Issue #441](https://github.com/bounswe/bounswe2025group4/issues/441), [Issue #429](https://github.com/bounswe/bounswe2025group4/issues/429)  |
| Burcu Kılıç | I implemented the mentorship functionalities in the mobile app and created the direct messaging functionality, and sending/receiveing a resume pdf. I reviewed and tested the mobile functionalities (forum, job posts etc.). | [PR #522](https://github.com/bounswe/bounswe2025group4/pull/522), [Issue #478](https://github.com/bounswe/bounswe2025group4/issues/478), [Issue #290](https://github.com/bounswe/bounswe2025group4/issues/290), [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509), [PR #470](https://github.com/bounswe/bounswe2025group4/pull/470), [PR #503](https://github.com/bounswe/bounswe2025group4/pull/503) |
| Ömer Faruk Koramaz | I developed and integrated the mobile notification and navigation system, reviewed backend–mobile notification compatibility, tested core mobile modules (mentorship, forum, DM), and prepared and published the final APK to ensure a stable milestone release. | [Issue #477](https://github.com/bounswe/bounswe2025group4/issues/477), [PR #531](https://github.com/bounswe/bounswe2025group4/pull/531), [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506), [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509), [PR #522](https://github.com/bounswe/bounswe2025group4/pull/522), [APK Release](https://github.com/bounswe/bounswe2025group4/releases/tag/milestone3-apk-release) |
| Burak Tigin | In this milestone, I implemented the badge system on the backend. I defined which badges would be available in the system and created the mechanism for users to automatically earn badges based on their activities such as forum participation, job applications, and mentorship. Additionally, I integrated the community dashboard's forum statistics with real data after the forum feature was implemented, replacing the previously mocked data. | [Issue #261](https://github.com/bounswe/bounswe2025group4/issues/261),  [Issue #495](https://github.com/bounswe/bounswe2025group4/issues/495), [Issue #514](https://github.com/bounswe/bounswe2025group4/issues/514),  [PR #496](https://github.com/bounswe/bounswe2025group4/pull/496), [PR #515](https://github.com/bounswe/bounswe2025group4/pull/515) |
| Gökberk Yavuz | I implemented the Forum page on the mobile application, covering UI structure, navigation, and integration with backend forum-related endpoints. I updated the mobile Register flow to reflect backend-side changes in the registration endpoint, ensuring compatibility and preventing breaking issues for new users. | [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509), [PR #503](https://github.com/bounswe/bounswe2025group4/pull/503), [PR #531](https://github.com/bounswe/bounswe2025group4/pull/531), [PR #513](https://github.com/bounswe/bounswe2025group4/pull/513), [PR #497](https://github.com/bounswe/bounswe2025group4/pull/497), [PR #494](https://github.com/bounswe/bounswe2025group4/pull/494), [Issue #286](https://github.com/bounswe/bounswe2025group4/issues/286), [Issue #502](https://github.com/bounswe/bounswe2025group4/issues/502), [Issue #475](https://github.com/bounswe/bounswe2025group4/issues/475) |

### 4.2 Status of Requirements
#### **Completed**
**Functional Requirements**
- **1.1.1.1 – 1.1.1.7** (Registration, login, logout, password reset, account deletion)
- **1.1.2.1 – 1.1.2.6.1** (User profiles, profile editing, profile picture, experiences, badges)
- **1.1.3.1 – 1.1.3.9** (Job posting, ethical tags, salary, filtering, applications, approval/rejection with feedback)
- **1.1.4.1 – 1.1.4.4** (Workplace reviews, anonymous reviews, ratings, aggregation)
- **1.1.5.1 – 1.1.5.9** (Mentorship profiles, requests, capacity, notifications, messaging, ratings)
- **1.1.6.1 – 1.1.6.4, 1.1.6.6, 1.1.6.7** (Forum threads, comments, edit/delete, like/dislike)
- **1.1.7.1 – 1.1.7.5** (Admin moderation, reporting, banning, content deletion)
- **1.2.1.1 – 1.2.1.3** (Authentication security, RBAC, GDPR-compliant deletion)
- **1.2.2.1 – 1.2.2.6** (Job posting/application backend support)
- **1.2.3.1 – 1.2.3.2** (Mentorship logging and direct messaging)
- **1.2.4.1 – 1.2.4.11** (In-app notification system, persistence, read/unread, real-time access)
- **1.2.5.1 – 1.2.5.2** (Forum moderation tools and report queue)
- **1.2.6.1 – 1.2.6.3** (Activity stream logging and API exposure)
- **1.2.7.1 – 1.2.7.4** (Public community dashboard with aggregated statistics)

**Non-Functional Requirements**
- **2.1.1 – 2.1.5** (Performance targets – validated through design and testing)
- **2.2.1 – 2.2.5** (Security, privacy, anonymous reviews, consent)
- **2.4.1.1** (Availability target by design)
- **2.4.2.1** (Modular architecture)
- **2.4.3.1** (Web + Android compatibility)
- **2.4.4.1** (Reusability)
- **2.4.5.1** (Robustness and error handling)
- **2.5.1, 2.5.2, 2.5.3, 2.5.4, 2.5.6, 2.5.7, 2.5.9, 2.5.10** (Accessibility basics, i18n, theming, navigation)

---

#### **In Progress**
(Partially implemented or implemented but not fully validated against requirement)

- **1.2.1.4** (Two-factor authentication – deployed but removed due to problems with the mailing service and the request of the customer)
- **1.2.5.3** (Tracking user nationality for diversity metrics)
- **1.2.5.4** (Forum posting rate limits – backend logic partial, not fully enforced)
- **2.3.1 – 2.3.2** (Backup and disaster recovery – infrastructure-level, partially validated)
- **2.5.8** (Full keyboard navigation across all screens)

---

#### **Not Started**
- **Advanced analytics on diversity metrics beyond basic counters**
- **Automated enforcement and monitoring of uptime SLA (2.4.1.1)**
- **Formal accessibility audits against WCAG standards**
- **Automated load testing to empirically validate performance limits**

---

**Summary Note:**  
The vast majority of core functional requirements are completed and demonstrable in the Final Milestone. Remaining items are primarily advanced security (2FA), infrastructure-level guarantees, and extended accessibility features, which were deprioritized in favor of delivering a stable, integrated, and testable end-to-end system within the course timeline.

### 4.3 API Endpoints

#### API Documentation
- [Swagger link](https://jobboard-backend-728855696411.europe-west1.run.app/swagger-ui/index.html)


#### Sample Usage Scenarios

##### Scenario 1: Admin Resolves a Report with Moderation Actions
- **Endpoint:** `POST /api/admin/report/{id}/resolve`
- **Scenario Description:** An administrator resolves a pending report related to an unethical workplace by approving the report, deleting the reported content, banning the workplace owner, and providing a reason for the ban.
- **The Request:**
```
curl -X 'POST' 'https://jobboard-backend-728855696411.europe-west1.run.app/api/admin/report/1/resolve' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer <ADMIN_JWT_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "status": "APPROVED",
    "adminNote": "Workplace deleted and owner is banned.",
    "deleteContent": true,
    "banUser": true,
    "banReason": "Unethical workplace"
  }'
```
- **The Response:**
```
{
  "message": "Report resolved successfully"
}
```

##### Scenario 2: User Creates a Report with Reason Tag
- **Endpoint:** `POST /api/report`
- **Scenario Description:** A user reports a profile for impersonation by tagging it with the appropriate reason type to categorize the violation for administrative moderation.
- **The Request:**
```
curl -X 'POST' 'https://jobboard-backend-728855696411.europe-west1.run.app/api/report' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer <USER_JWT_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "entityType": "PROFILE",
    "entityId": 54,
    "reasonType": "FAKE",
    "description": "The profile uses another person's name and identity details, suggesting impersonation without consent."
  }'
```
- **The Response:**
```
{
  "id": 5,
  "entityType": "PROFILE",
  "entityId": 54,
  "entityName": "Profile: michael.jackson",
  "createdByUserId": 6,
  "createdByUsername": "robert.taylor",
  "reasonType": "FAKE",
  "description": "The profile uses another person's name and identity details, suggesting impersonation without consent.",
  "status": "PENDING",
  "adminNote": null,
  "createdAt": "2025-12-15T17:04:42.856562Z",
  "updatedAt": "2025-12-15T17:04:42.856611Z"
}
```

##### Scenario 3: User Creates a Workplace Review with Ethical Policy Ratings
- **Endpoint:** `POST /api/workplace/{workplaceId}/review`
- **Scenario Description:** A user submits an anonymous workplace review that includes a specific ethical policy rating for Inclusive Hiring Practices.
- **The Request:**
```
curl -X 'POST' 'https://jobboard-backend-728855696411.europe-west1.run.app/api/workplace/20/review' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer <USER_JWT_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Lack of Inclusive Hiring Practices",
    "content": "The hiring process does not appear to be inclusive or accessible to candidates from diverse backgrounds. There is limited accommodation for different needs, and diversity considerations are not clearly reflected in recruitment decisions.",
    "ethicalPolicyRatings": {
      "Inclusive Hiring Practices": 1
    },
    "anonymous": true
  }'
```
- **The Response:**
```
{
  "id": 32,
  "workplaceId": 20,
  "userId": null,
  "username": "",
  "nameSurname": "anonymousUser",
  "title": "Lack of Inclusive Hiring Practices",
  "content": "The hiring process does not appear to be inclusive or accessible to candidates from diverse backgrounds. There is limited accommodation for different needs, and diversity considerations are not clearly reflected in recruitment decisions.",
  "anonymous": true,
  "helpfulCount": 0,
  "overallRating": 1,
  "ethicalPolicyRatings": {
    "Inclusive Hiring Practices": 1
  },
  "reply": null,
  "createdAt": "2025-12-15T18:04:59.438531Z",
  "updatedAt": "2025-12-15T18:04:59.488866Z",
  "helpfulByUser": false
}
```

## 4.4 User Interface / User Experience

### Artifacts
#### Frontend
- **Link to Frontend Code:** https://bounswe-jobboard.pages.dev

1. Notification Bell
**Description:**  
This interface displays all in-app notifications related to job applications, mentorship requests, forum interactions, badge awards, and system feedback. Notifications are fetched from the backend, stored persistently, and rendered in chronological order. Also, new notifications arrive in real time without any need for refreshing the page. Users can mark notifications as read individually or in bulk. Visual indicators clearly distinguish read and unread notifications, and timestamps are formatted consistently.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/notifications/components/NotificationBell.tsx

**Screenshot:**  
<img width="1489" height="774" alt="bell" src="https://github.com/user-attachments/assets/cf11bb1e-5b46-4a42-913c-40ea22f84d28" />


---

2. User Profile Page
**Description:**  
The user profile page presents user information, activity history, badges, and forum participation metrics. During this milestone, the layout was refined, profile sections were reorganized for better readability, and real backend data replaced placeholder values. Badge visibility was improved by prioritizing key badges directly on the profile.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/profile/pages/ProfilePage.tsx

**Screenshot:**  
<img width="1486" height="775" alt="profile" src="https://github.com/user-attachments/assets/5b93f60e-2c4f-4a62-8ac9-6235268b9e88" />


---

3. Activity Stream (Profile)
**Description:**  
The activity stream displays a chronological list of user actions such as job applications, mentorship interactions, forum posts, and reviews. It is populated via backend activity stream APIs and improves transparency by allowing users to track their own platform engagement.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/profile/components/profile/ActivityTab.tsx

**Screenshot:**  
<img width="1487" height="774" alt="activitystream" src="https://github.com/user-attachments/assets/85b57fc3-4aa5-477b-89a4-878c04a15af2" />


---

4. Badges Overview Page
**Description:**  
This page lists all available badges, including earned and locked ones, grouped by category or rarity. Each badge includes visual indicators and short descriptions. The page encourages engagement by clearly showing progression paths.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/profile/pages/BadgesPage.tsx

**Screenshot:**  
<img width="1488" height="775" alt="badges" src="https://github.com/user-attachments/assets/638e7517-6622-4824-8841-0a2f3eeda78b" />


---

5. Community Dashboard
**Description:**  
The community dashboard is a publicly accessible element in the home page that displays aggregated platform statistics such as total users, job postings, forum posts, accepted applications, and active mentorships. During this milestone, it was improved using forum data.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/home/pages/HomePage.tsx

**Screenshot:**  
<img width="1488" height="773" alt="communitydashboard" src="https://github.com/user-attachments/assets/6eea0368-21c8-4490-b7b2-a338fd7e8d62" />


---

6. Workplace Reviews & Helpful Votes
**Description:**  
This interface allows users to view and interact with workplace reviews. Helpful vote counts are displayed alongside reviews, and UI feedback confirms user interactions. The feature is fully synchronized with backend logic.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/workplace/pages/WorkplaceProfilePage.tsx

**Screenshot:**  
<img width="1486" height="777" alt="workplacereview" src="https://github.com/user-attachments/assets/b3f4abba-b18b-4b05-b558-d3077696e20b" />


---

7. Resume Review & Mentorship Page
**Description:**  
This page is where the actual mentoring happens. Mentee can upload their resume which will be shown to the mentor on the left hand side, then they can chat in real time based on that resume and mentee can upload the updated versions to keep the mentor updated. This provides a real time mentoring experience.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/mentorship/pages/ChatPage.tsx

**Screenshot:**  
<img width="1491" height="774" alt="resumereview" src="https://github.com/user-attachments/assets/29280e49-bcd1-4643-bc83-bff2592b181f" />


---

8. Mentor Search & Discovery UI
**Description:**  
This interface extends the mentorship page by allowing users to search and discover mentors based on criteria such as skills, experience, or availability. The UI focuses on discoverability and clarity, helping users quickly identify suitable mentors. Search and filtering interactions update the mentor list dynamically, improving usability for larger mentor pools.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/mentorship/pages/MentorshipPage.tsx

**Screenshot:**  
<img width="1488" height="774" alt="mentorsearch" src="https://github.com/user-attachments/assets/4f049234-8f49-4d72-8a46-2b083a205eee" />


---

9. Networking Forum – Forum Home
**Description:**  
The forum home page lists discussion threads along with associated tags, engagement metrics (comments, votes), and timestamps. During this milestone, the UI was connected to real backend data and enhanced to improve readability, tag visibility, and navigation between threads.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/forum/pages/ForumPage.tsx

**Screenshot:**  
<img width="1488" height="774" alt="forumhome" src="https://github.com/user-attachments/assets/8c8387cb-9bda-49fb-b216-29b9740af154" />


---

10. Networking Forum – Thread Detail View
**Description:**  
This page displays the full content of a discussion thread along with its comments. Users can like or dislike comments, edit or delete their own content, and view moderation indicators when applicable. UI improvements focused on clearer separation between posts and comments, as well as better feedback for user actions.

**Code Link:**  
https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/modules/forum/pages/ForumPostDetail.tsx

**Screenshot:**  
<img width="1489" height="777" alt="forumthread" src="https://github.com/user-attachments/assets/c5b5eebe-a302-4df3-9c97-2d4fc3559b10" />


#### Mobile


#### 1. Notification Bell
**Description:**  
The mobile notification bell provides users with real-time in-app notifications related to job applications, mentorship activities, forum interactions, badge achievements, and system updates. Notifications are fetched from the backend and stored persistently on the device. They are displayed in chronological order with clear visual indicators distinguishing read and unread items. Users can mark notifications as read individually, and the interface is optimized for small-screen interaction with consistent timestamp formatting.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/notifications/screens/notifications_screen.dart*

**Screenshot:**  
*[<img width="200" alt="screenshot preview" src="https://github.com/user-attachments/assets/68afa9ae-4f9f-4a40-908f-b3b862ea31f8" />](https://github.com/user-attachments/assets/68afa9ae-4f9f-4a40-908f-b3b862ea31f8)*

---

#### 2. User Profile Page
**Description:**  
The mobile user profile page displays essential user information, activity summaries, earned badges, and forum participation metrics in a compact and scroll-friendly layout. The page is fully integrated with backend services, replacing placeholder data with real-time user information. UI components were optimized for mobile usability, ensuring clear hierarchy and smooth navigation across profile sections.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/profile/screens/profile_page.dart*

**Screenshot:**  
[<img width="200" alt="screenshot 1" src="https://github.com/user-attachments/assets/130e2563-6c14-400c-ab2a-242b6a75d070" />](https://github.com/user-attachments/assets/130e2563-6c14-400c-ab2a-242b6a75d070)

---

#### 3. Badges Overview Page
**Description:**  
This mobile page presents all available badges, including both earned and locked ones, using a visually engaging and touch-friendly layout. Badges are grouped by category or rarity, and each badge includes a short description and visual indicators of progress. The design encourages continued engagement by clearly showing achievement paths and progression.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/profile/screens/badges_page.dart*

**Screenshot:**  
[<img width="200" alt="screenshot 2" src="https://github.com/user-attachments/assets/b10be7d2-7aca-4bf3-b065-5b49d2a85204" />](https://github.com/user-attachments/assets/b10be7d2-7aca-4bf3-b065-5b49d2a85204)

---

#### 4. Resume Review & Mentorship Page
**Description:**  
This page enables real-time mentorship interactions on mobile devices. Mentees can upload their resumes, which are displayed for mentors within the chat interface. Both parties can communicate in real time, and mentees can upload updated resume versions throughout the mentoring process. The mobile UI is optimized for document viewing and messaging, providing a seamless mentoring experience on smaller screens.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/mentorship/screens/direct_message_screen.dart*

**Screenshot:**  
[<img width="200" alt="screenshot 3" src="https://github.com/user-attachments/assets/1628e19c-ac3c-4e91-a0d9-fb3890df0443" />](https://github.com/user-attachments/assets/1628e19c-ac3c-4e91-a0d9-fb3890df0443)

---

#### 5. Mentor Search & Discovery UI
**Description:**  
The mobile mentor discovery interface allows users to search and browse mentors based on criteria such as skills, experience, and availability. Search results update dynamically as filters are applied, ensuring fast and intuitive discovery. The UI prioritizes clarity and accessibility, making it easy for users to explore mentor profiles and initiate mentorship requests on mobile devices.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/mentorship/screens/mentorship_page.dart*

**Screenshot:**  
[<img width="200" alt="screenshot 4" src="https://github.com/user-attachments/assets/302038d2-e5ef-4505-89d3-24f76907dce1" />](https://github.com/user-attachments/assets/302038d2-e5ef-4505-89d3-24f76907dce1)

---

#### 6. Networking Forum – Forum Home
**Description:**  
The mobile forum home page lists discussion threads along with associated tags, engagement metrics (such as comments and votes), and timestamps. The interface is connected to real backend data and optimized for mobile readability, with improved spacing, tag visibility, and smooth navigation between threads.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/forum/screens/forum_page.dart*

**Screenshot:**  
[<img width="200" alt="screenshot 5" src="https://github.com/user-attachments/assets/c3630498-c23b-402f-a03c-cbdac25b5d3c" />](https://github.com/user-attachments/assets/c3630498-c23b-402f-a03c-cbdac25b5d3c)

---

#### 7. Networking Forum – Thread Detail View
**Description:**  
This page displays the full content of a forum thread along with its comments in a mobile-friendly layout. Users can like or dislike comments, edit or delete their own posts, and view moderation indicators when applicable. UI improvements focus on clear separation between posts and comments, responsive feedback for user actions, and comfortable reading on mobile screens.

**Code Link:**  
*https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/lib/features/forum/screens/thread_detail_screen.dart*

**Screenshot:**  
[<img width="200" alt="screenshot 6" src="https://github.com/user-attachments/assets/56693af1-5255-48ab-9a78-7ed65fb526cf" />](https://github.com/user-attachments/assets/56693af1-5255-48ab-9a78-7ed65fb526cf)

---

### 4.4.2 UX & Accessibility Analysis

#### 4.4.2.1 Accessibility & Inclusivity

Several accessibility and inclusivity mechanisms had already been implemented before Milestone 2, such as providing text alternatives for non-text content, enforcing minimum contrast ratios, and supporting dark/light themes. In this milestone, main focus was on completing the product and hence we ensured aforementioned approaches are applied to all features and components of the application.

Main example from the frontend is [PR #511](https://github.com/bounswe/bounswe2025group4/pull/511) which implements theme support for the toast notifications. These were introduced in the second milestone, but they did not support the dark theme until now. In the new features, implementation of a friendly, intuitive UI is prioritized. We have worked hard to make UIs feel natural and support the intended user and data flows.

Aria-labels and keyboard navigation is essential and preserved in the implementation of new modules, such as mentorship module. Some forms which were implemented in previous iterations were polished and many of them are transformed into dialogs rather than being seperate pages to improve clarity for the users.

In order to improve the inclusivity of the application, we have changed the registration schema, adding support for different pronouns for the users to declare their pronouns which would enable a more smooth communication between individuals. [PR #500](https://github.com/bounswe/bounswe2025group4/pull/500) [PR #494](https://github.com/bounswe/bounswe2025group4/pull/494)

#### 4.4.2.2 Ethical Considerations

In Milestone 3, ethical considerations were addressed primarily through **risk mitigation mechanisms** rather than introducing entirely new ethical features. The most significant improvement was the addition of **post and comment reporting functionality**, supported by administrative moderation tools.

Users can now report inappropriate or harmful content directly from the interface. These reports are routed to moderators and administrators, who can review reported content and take appropriate actions such as removal or user banning. By enabling community-driven reporting and centralized moderation, the system actively mitigates risks related to harassment, misinformation, and abusive behavior.

Beyond reporting and moderation, the application maintains its previously established ethical foundations. The system continues to collect **only the minimum data necessary** to deliver its core functionality. All sensitive data is encrypted both in transit and at rest, and users are explicitly asked for consent under Personal Data Protection Law (KVKK) terms during registration.

User autonomy and privacy are further supported through:
- Account deletion mechanisms
- Persistent consent handling
- Anonymous workplace reviews to protect vulnerable users

No additional invasive data collection was introduced in Milestone 3. Instead, the final release reinforces trust by ensuring transparency, user control, and accountability mechanisms remain central to the platform.

Lastly, we have created transparent [Terms of Service](https://bounswe-jobboard.pages.dev/terms) and [Security](https://bounswe-jobboard.pages.dev) texts to inform users about our policies. Upon registration, users accept those terms apply.

## 4.5 Utilized Standards

### 4.5.1 Compliance Summary

#### Internalization (i18n)

During the development of the Ethical Job Board & Resume Mentorship platform, internationalization was treated as a core architectural concern rather than a late-stage enhancement. This is due to the nature of the domain of this app, enabling international users to connect with each other is a must. The system was designed in line with the [W3C Internationalization guidelines](https://www.w3.org/International) and [BCP 47 language tagging conventions](https://www.rfc-editor.org/info/bcp47), with the primary goal of supporting multilingual usage in a maintainable and extensible manner.

For the v1.0.0 release, the platform provides full support for **English, Turkish, and Arabic(RTL)** across both the web and mobile applications. The emphasis was placed on building a solid localization infrastructure, including content decoupling and runtime language switching. RTL support is also implemented throughout the app.

The following table summarizes how the identified internationalization requirements are addressed within the current system.

| Internationalization Requirement | Implementation in the Project |
|----------------------------------|-------------------------------|
| **Language and Locale Identification** | The application consistently uses standardized language identifiers following BCP 47 (e.g., `en`, `tr`, `ar`). These tags are applied across both frontend and backend layers to ensure a unified language context. Frontend implementation uses `i18n-next` to provide these functionalities. |
| **Runtime Language Switching** | Users can switch between supported languages at runtime without requiring a page reload. The selected language is applied globally across navigation, forms, notifications, and feedback messages. |
| **Content Decoupling** | All user-facing text is externalized into language-specific resource files. UI components reference translation keys instead of hardcoded strings, enabling maintainable and scalable localization. |
| **Dynamic Text Interpolation** | Translated messages support variable interpolation, allowing dynamic content such as usernames, counts, and status messages to be localized correctly. |
| **Fallback Strategy** | A default fallback language (English) is configured to ensure that missing or incomplete translations do not break user flows. |

#### WCAG 2.1 Level AA

Throughout the development of the Ethical Job Board & Resume Mentorship platform, internationally recognized accessibility and usability standards were taken as a reference point, with a particular focus on WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21). Rather than aiming for exhaustive coverage, the project prioritized the criteria most relevant to our user flows, technology stack, and supported platforms (web and mobile). The final release reflects a deliberate effort to align critical user interactions such as navigation, content consumption, form usage, and notifications with accessibility best practices.

The following summary outlines how selected WCAG 2.1 AA principles were incorporated into the system and mapped to our project requirements. Except for criteria that are inherently platform-specific, the listed standards are addressed consistently across both the web and mobile applications.

| Project Requirement ID | Project Requirement Description | Related WCAG 2.1 Criterion | Application in the Project |
|------------------------|---------------------------------|----------------------------|-----------------------------|
| **2.5.1** | Text alternatives must be provided for non-text content | **1.1.1 Non-text Content** | Icons, images, badges, and charts include meaningful text alternatives; mobile components expose descriptive accessibility labels for screen readers. |
| **2.5.6** | User interface should follow accessibility guidelines | **1.3.1 Info and Relationships** | Logical heading structure, grouped form controls, and consistent layout hierarchy were used to preserve meaning independent of visual presentation. |
| **2.5.6** |  The user interface shall be designed following accessibility guidelines. | **1.4.3 Contrast (Minimum)** | Dark and light themes were refined to guarantee adequate contrast for text, buttons, notifications, and status indicators. |
| **2.5.8** | The system shall support full keyboard navigation. | **2.1.1 Keyboard** | All core web interactions (menus, dialogs, forms, notification panels) are operable using keyboard-only navigation. |
| **2.5.9** | The system shall follow consistent and predictable navigation patterns | **3.2.3 Consistent Navigation** | Shared navigation elements maintain consistent placement and ordering across pages and routes. |
| **2.5.9** | The system shall follow consistent and predictable navigation patterns. | **3.2.1 On Focus** | Interactive elements do not trigger unexpected context changes when receiving focus, reducing confusion for keyboard and screen reader users. |
| **2.5.10** | The system shall provide dark/light theme options for the UI. | **1.4.8 Visual Presentation** | Theme switching preserves readability, spacing, and contrast preferences without altering content structure or functionality. |

#### ActivityStreams 2.0

For activity tracking and user-facing notifications, the project adopts the [core concepts of the W3C ActivityStreams 2.0 specification](https://www.w3.org/TR/activitystreams-core), with an emphasis on internal consistency and practical usability rather than full external interoperability. The goal was to model user actions in a structured, predictable format that can be reliably consumed by internal services such as the notification system, profile activity stream, and community statistics.

Each activity generated by the system follows a consistent structure inspired by ActivityStreams 2.0. Activities are wrapped in a collection-like response and include a clear activity type, an identified actor, a target object, and a publication timestamp. The `@context` field references the official ActivityStreams namespace to preserve semantic meaning, while identifiers and types are adapted to match the application’s internal domain model.

Although the implementation aligns closely with the standard, certain recommendations—such as strict vocabulary validation and universal IRI usage—are intentionally relaxed. These deviations are acceptable within a closed system where activities are not exchanged with external federated services.

| Requirement | ActivityStreams / JSON-LD Alignment |
|------------|--------------------------------------|
| **1. Context and Core Fields** | Activity payloads include an ActivityStreams context reference and define core fields such as activity type, actor, object, and publication time, ensuring a recognizable semantic structure. |
| **2. Collection Representation** | Activities are exposed as an ordered collection, allowing consumers to process events chronologically while also supporting pagination and aggregation if needed. |
| **3. Actor Modeling** | Actors are represented as `Person` entities with stable identifiers and human-readable names, enabling consistent attribution of actions across the system. |
| **4. Object Representation** | Target objects reflect domain concepts (e.g., applications, posts, mentorship actions) and are modeled as typed entities rather than raw identifiers. |
| **5. Timestamp Handling** | All activities include a publication timestamp encoded in ISO-8601 format, providing precise temporal ordering and compatibility with time-based UI components. |
| **6. Identifier Strategy** | Resource identifiers follow URL-like structures that uniquely identify users and activities within the application, supporting internal traceability without requiring global IRIs. |
| **7. Activity Type Usage** | Activity types are mapped to meaningful action names (e.g., join, apply, review), prioritizing clarity for internal consumers over strict vocabulary enforcement. |
| **8. Serialization and Stability** | JSON serialization is handled by a standardized frontend mapper to reduce the stress on the server with generating streams on demand. |
| **9. Error Handling and Robustness** | Failures during activity generation are handled gracefully and logged, preventing activity tracking issues from affecting primary user workflows. |
| **10. Notification Integration** | Logged activities serve as the primary input for persistent user notifications, preserving a direct relationship between recorded actions and user-visible updates. |

### Deep Dive (New Implementations)

#### Web Content Accessibility Guidelines (WCAG 2.1 AA)

**Evidence (Milestone 3 artifacts):**
- **[PR #533](https://github.com/bounswe/bounswe2025group4/pull/533)** Frontend UI polish, improved error handling, and edge-case fixes (includes accessibility-oriented UI refinements such as consistent interactive behavior, usability improvements in dynamic components, and reduced ambiguity in user feedback states).
- **[PR #521](https://github.com/bounswe/bounswe2025group4/pull/521)** Notification system frontend (new complex interactive UI with a notification dropdown/center that required clear semantics, readable status indicators, and predictable behavior).
- **[PR #523](https://github.com/bounswe/bounswe2025group4/pull/523)** Badges UI (new interactive badge cards and overview page; requires meaningful labeling and consistent navigation behavior).
- **[PR #528](https://github.com/bounswe/bounswe2025group4/pull/528)** Activity stream frontend (new dynamic list UI where each item represents structured user activity; requires accessible presentation and consistent list semantics).
- **[PR #487](https://github.com/bounswe/bounswe2025group4/pull/487)** Frontend architecture and routing restructuring (supports consistent navigation placement and predictable route patterns).
- **[PR #511](https://github.com/bounswe/bounswe2025group4/pull/511)** Theme support for toast notifications (dark/light readability and contrast improvements for transient UI messages).

**Reasoning:**  
After Milestone 2, the project introduced and stabilized multiple **dynamic, stateful UI surfaces** (notifications, badges, activity stream). These features raise accessibility risk because they frequently involve icon-only controls, changing states (read/unread), and list-based navigation with nested interactions. The Milestone 3 work mitigated these risks by ensuring that interactive elements expose clear user intent and consistent behavior.

- **Name / Role / Value (WCAG 2.1 — 4.1.2):** The new UIs rely on consistent component design patterns so that assistive technologies can interpret what an element *is* (role), what it *does* (name), and what its *current state* is (value/state). Notifications, for example, require a clear distinction between read vs unread states; badges require meaningful textual representation rather than icon-only interpretation.
- **Keyboard and focus considerations (WCAG 2.1 — 2.1.1 / 2.4.7):** Routing and UI refactors contributed to more predictable navigation and reduced “focus traps” in menus/modals. UI polish PR work focused on reducing edge-case breakdowns that often cause inaccessible states (e.g., missing feedback, unclear error states, inconsistent navigation paths).
- **Contrast and theme reliability (WCAG 2.1 — 1.4.3):** Toast and notification surfaces are easy to miss for users with low vision, especially under dark mode. Theme work ensured that transient messages and interactive UI states remain readable and distinguishable.

---

#### ActivityStreams 2.0

**Evidence (Milestone 3 artifacts):**
- **[Issue #518](https://github.com/bounswe/bounswe2025group4/issues/518)**  Display user activity stream in profile (frontend consumer requirement).
- **[PR #528](https://github.com/bounswe/bounswe2025group4/pull/528)** Activity stream frontend implementation (renders ActivityStreams-like events into a user-facing timeline).
- **[Issue #507](https://github.com/bounswe/bounswe2025group4/issues/507)** Implement activity stream on backend with logged activity types and retrieval endpoint `/api/activities/user/{userId}`.
- **[PR #529](https://github.com/bounswe/bounswe2025group4/pull/529)** Forum statistics on homepage dashboard (consumes aggregated activity-derived metrics; ensures consistent event-driven counters in UI).

**Reasoning:**  
The ActivityStreams 2.0 standard encourages expressing user actions as structured activities with clear semantics, enabling both machine consumption and human-friendly presentation. During Milestone 3, the system adopted this approach end-to-end: backend logs user actions as activity entries and exposes them through an API, while the frontend consumes and displays these events on the user profile.

Based on the provided example output, the implementation aligns with ActivityStreams intent in the following ways:

- **Standard context and structure:** Activities are returned with an ActivityStreams context (`@context`) and are wrapped in a collection structure (`OrderedCollection`) to support ordered retrieval and timeline rendering.
- **Typed activities:** Each item includes a meaningful `type` (e.g., `Join`) to represent what happened, enabling consistent rendering rules on the frontend.
- **Actor and object modeling:** The payload includes a structured `actor` (as `Person`) and a structured `object` representing the target of the action (e.g., an `Application`), which makes activities self-descriptive and reduces the need for fragile client-side inference.
- **Temporal ordering:** A `published` timestamp exists at both the collection and item level, enabling stable chronological sorting and consistent “time ago” presentation in the UI.

The front-end work in PR #528 specifically fulfills the “consumer” side of the standard by turning machine-readable activity objects into a readable activity feed without losing semantic information (type/actor/object/time).

## 4.6 Testing & Quality Assurance

### Test Execution Reports
- **Backend API:** [Maven Surefire Report](https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-backend/target/reports/surefire.html)
- **Web App:** [Link to HTML Report](https://github.com/bounswe/bounswe2025group4/tree/main/apps/jobboard-frontend/reports/html) Coverage: [Link to HTML Report](https://github.com/bounswe/bounswe2025group4/tree/main/apps/jobboard-frontend/reports/html/coverage) | [Link to XML](https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/reports/junit.xml)
- **Mobile App:** [Link to HTML Report] | [Link to XML]

### New Test Evidence
- **Unit Tests:**
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/__tests__/shared/hooks/useReportModal.test.tsx
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/__tests__/shared/hooks/useReviewHelpful.test.tsx
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/unit/forum_comment_test.dart
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/unit/forum_post_test.dart
- **Integration Tests:**  
  - https://github.com/bounswe/bounswe2025group4/tree/main/apps/jobboard-frontend/src/__tests__/integration
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/src/__tests__/profile/pages/ProfilePage.test.tsx
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/integration/forum_integration_test.dart
- **End-to-end (E2E) Tests:**  
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-frontend/tests/e2e/selenium/specs/jobs/04-job-application.test.ts
- **UI/UX Tests:**
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/features/forum/thread_tile_test.dart
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/features/forum/comment_tile_test.dart
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/features/forum/create_thread_screen_test.dart
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/features/forum/forum_page_test.dart
  - https://github.com/bounswe/bounswe2025group4/blob/main/apps/jobboard-mobile/test/features/forum/thread_detail_screen_test.dart

### Impact Analysis

**Coverage:**  
The improvements in the frontend test suite covers the changes done in the profile page, as activity streams, badges and actual forum data implementation has significantly changed the structure of the profile. Other than that, the moderation and the reporting hooks are investigated to ensure every reportable content can be reported using the same structure and necessary information is provided to the user and to the admin.

**Bug Detection:**  
1. An end-to-end test uncovered a case where backend schema changes in job application due to the workplace feature introduction were not reflected in the UI, resulting in silent failures. The issue was resolved by improving frontend error-state handling, redesigning the job detail and application UI.
2. Integration tests detected a cache invalidation issue where an employer user would see no workplaces screen even if they have just created a new one. Issue could be solved by refreshing the page but that would have made the UX significantly worse. This happened because of a key issue with the Tanstack Query.

**Readiness:**  
The combination of integration, UI, and E2E tests confirms that the web application is stable for a 1.0.0 release. Core workflows behave consistently under real backend responses, regressions from previous milestones are prevented, and newly added features do not introduce breaking changes, providing strong confidence in production readiness. However, some main parts done in the last milestone has not been tested in a standard that meets the other modules, this was due to the tighter schedule in the last milestone and preparing for the final release. Especially forum and mentorship parts could be tested more extensively.

---

## 5. Individual Contributions

### Yağız Kaan Aydoğdu (Frontend)

1. **Responsibilities:**  
During Milestone 3, I worked as a frontend developer with a strong focus on system-wide frontend architecture, feature implementation, testing infrastructure, and UI/UX quality. My responsibilities covered implementing the badge features, ensuring and creating a unified report system for scalability in the UI, designing and integrating the notification system from scratch, ensuring correctness through automated testing, and polishing the user interface to handle edge cases and error scenarios gracefully. In addition, I took ownership of refactoring existing frontend structures like implementing a module structure and seperation of the services, types etc. and also migration to Tanstack Query to improve long-term maintainability. In this process, I have actively collaborated with backend developers to ensure seamless frontend–backend alignment, especially for newly introduced features such as notifications, activity streams, badges, and forum-related functionality.

2. **Main Contributions:**  
I implemented several major user-facing features that are central to the platform’s engagement and transparency goals. These include the frontend notification system, user badges and badge overview pages, the user activity stream displayed on profiles, and real forum statistics integrated into the homepage dashboard. To improve data consistency, performance, and developer experience, I led the migration of API calls to TanStack Query and restructured the API service layer accordingly. Beyond feature development, I established the frontend end-to-end testing framework using Selenium and implemented E2E tests for critical flows such as the job application process. I also contributed to frontend unit and integration testing planning to ensure test coverage is aligned with project quality requirements. Additionally, I carried out a significant refactor of the frontend folder structure, routing, and module organization, which reduced technical debt and improved scalability for future milestones. Throughout the milestone, I focused heavily on UI polish, localization improvements, routing enhancements, and handling of edge cases to deliver a more robust and production-ready frontend experience.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - **[Issue #371](https://github.com/bounswe/bounswe2025group4/issues/371):** Migrated frontend API calls to TanStack Query and overhauled the API service layer, enabling standardized data fetching, caching, and error handling across the application.
     - **[Issue #518](https://github.com/bounswe/bounswe2025group4/issues/518):** Implemented the user activity stream on profile pages, allowing users to view their historical actions and increasing transparency and engagement.
     - **[Issue #504](https://github.com/bounswe/bounswe2025group4/issues/504):** Displayed user badges on profile pages and implemented a dedicated badges overview page, supporting the platform’s gamification and engagement mechanisms.
   - **Non-Code-Related:**
     - **[Issue #395](https://github.com/bounswe/bounswe2025group4/issues/395):** Planned and set up the frontend end-to-end testing framework, defining testing scope, tooling, and best practices.
     - **[Issue #372](https://github.com/bounswe/bounswe2025group4/issues/372):** Planned frontend unit and integration testing strategy, including tooling selection and coverage goals.
     - **[Issue #480](https://github.com/bounswe/bounswe2025group4/issues/480):** Contributed to revisiting and clarifying notification system requirements to ensure consistent frontend behavior and alignment with backend design.

4. **Pull Requests:**  
   - **[PR #533](https://github.com/bounswe/bounswe2025group4/pull/533):** (Created & Merged) Frontend polish, UI cleanup, improved error handling, and resolution of multiple edge cases – No conflicts.
   - **[PR #532](https://github.com/bounswe/bounswe2025group4/pull/532):** (Created & Merged) Added end-to-end tests for the job application flow using Selenium – No conflicts.
   - **[PR #529](https://github.com/bounswe/bounswe2025group4/pull/529):** (Created & Merged) Integrated real forum statistics into the homepage dashboard – No conflicts.
   - **[PR #528](https://github.com/bounswe/bounswe2025group4/pull/528):** (Created & Merged) Implemented the frontend activity stream feature – No conflicts.
   - **[PR #523](https://github.com/bounswe/bounswe2025group4/pull/523):** (Created & Merged) Implemented the frontend badge system and badges overview page – Some conflicts due to refactored mentorship rework resolved with rebase.
   - **[PR #521](https://github.com/bounswe/bounswe2025group4/pull/521):** (Created & Merged) Implemented the notification system frontend, including UI components and state management – No conflicts.
   - **[PR #491](https://github.com/bounswe/bounswe2025group4/pull/491):** (Created & Merged) Refactored frontend data layer using TanStack Query – Minor merge conflicts resolved during rebase.
   - **[PR #487](https://github.com/bounswe/bounswe2025group4/pull/487):** (Created & Merged) Refactored frontend architecture and routing structure to improve maintainability – No conflicts.
   - **[PR #486](https://github.com/bounswe/bounswe2025group4/pull/486):** (Created & Merged) Added helpful vote functionality to workplace reviews on the frontend – No conflicts.
   - **[PR #527](https://github.com/bounswe/bounswe2025group4/pull/527):** (Reviewed) Reviewed backend fix to make Community Dashboard publicly accessible and verified frontend compatibility.  
   - **[PR #512](https://github.com/bounswe/bounswe2025group4/pull/512):** (Reviewed) Reviewed admin panel frontend implementation for correct routing, permissions, and UI consistency.  
   - **[PR #511](https://github.com/bounswe/bounswe2025group4/pull/511):** (Reviewed) Reviewed theme support for toast notifications and ensured dark/light mode compatibility.  
   - **[PR #510](https://github.com/bounswe/bounswe2025group4/pull/510):** (Reviewed) Reviewed mentorship flow UI rework and dashboard integration for frontend consistency and edge cases.  
   - **[PR #500](https://github.com/bounswe/bounswe2025group4/pull/500):** (Reviewed) Reviewed registration form updates adding user profile fields and verified frontend validation logic.  

5. **Additional Information:**  
In addition to my direct contributions, I actively participated in reviewing frontend-related changes and coordinating with backend developers to ensure API compatibility and correct data flow. All contributions were completed and merged under Milestone 3 and are fully verifiable via closed issues and merged pull requests. My work primarily emphasized frontend quality, maintainability, scalability, and alignment with the platform’s non-functional requirements such as robustness, usability, and performance.

### Mehmet Batuhan Çok (Mobile)

1. **Responsibilities:**
During Milestone 3, I worked as a mobile application developer, focusing primarily on the implementation of the mobile badge system and ensuring alignment between backend changes and mobile-side functionality. My responsibilities included designing and implementing badge-related UI components, integrating backend badge APIs, handling localization, and reviewing mobile-related tasks to ensure smooth backend–mobile integration.

2. **Main Contributions:**
I fully implemented the badge system on the mobile application, enabling users to view, track, and earn badges based on their activities across the platform. This included creating reusable badge UI components, integrating backend badge endpoints, managing badge state centrally, and supporting animated feedback when new badges are earned. I also ensured full localization support (English, Turkish, and Arabic) and proper handling of loading and error states. In addition to development, I reviewed and validated tasks related to badge definition and mobile registration flow updates to maintain consistency with backend changes.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - **[Issue #478](https://github.com/bounswe/bounswe2025group4/issues/478):** Implemented the complete mobile badge system, including UI components, animations, backend integration, and profile-level badge display.
     - **[Issue #502](https://github.com/bounswe/bounswe2025group4/issues/502):** Reviewed and validated the updated mobile registration logic to ensure compatibility with backend register endpoint changes and correct profile data rendering.
   - **Non-Code-Related:**
     - **[Issue #495](https://github.com/bounswe/bounswe2025group4/issues/495):** Reviewed and approved the definition of badge types, categories, earning criteria, and thresholds to ensure meaningful and achievable user rewards.

4. **Pull Requests:**
   - **[PR #513](https://github.com/bounswe/bounswe2025group4/pull/513):** (Created & Merged) Implemented the full mobile badge system, including badge state management, UI components, localization support, backend API integration, and profile-to-badges navigation.

5. **Additional Information:**
Throughout Milestone 3, I collaborated closely with backend and mobile team members to ensure that badge-related features were correctly aligned across platforms. I actively participated in reviews to catch integration issues early and contributed to improving the overall user experience by ensuring visual consistency, smooth navigation, and reliable state handling within the mobile application.


### Sezer Çot (Backend)
1. **Responsibilities:** During Milestone 3, I worked on the backend team, focusing primarily on the real-time notification system and refactoring parts of the registration and mentorship flows. I was responsible for implementing and validating backend features related to notification activities, while working closely with the mobile and frontend teams.
2. **Main Contributions:** I implemented the backend endpoints required for the notification system (WebSocket, STOMP, and REST). In addition, I added profile creation to the registration flow and refactored the mentorship models to require motivation during requests and a response message upon responding. Moreover, I helped populate the system with meaningful mock data, which was used during testing and demonstrations to better reflect realistic user scenarios and workflows.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #271](https://github.com/bounswe/bounswe2025group4/issues/271): I implemented a complete `real-time` notification system using `STOMP`, `WebSocket`, and `REST`.
     - [Issue #475](https://github.com/bounswe/bounswe2025group4/issues/475): I updated the registration flow to require `firstName`, `lastName`, `pronun`, and `bio` fields, and to simultaneously create a user profile.
     - [Issue #492](https://github.com/bounswe/bounswe2025group4/issues/492): I updated the mentorship request and related flows by adding `motivation` and `responseMessage` fields.
   - **Non-Code-Related:**
     - [Issue #476](https://github.com/bounswe/bounswe2025group4/issues/476): I revisited the `Resume Review & Mentorship Requirements` to ensure alignment with customer expectations.
     - [Issue #480](https://github.com/bounswe/bounswe2025group4/issues/480): I revisited the `Notification System Requirements` to ensure alignment with customer expectations.
4. **Pull Requests:**

   - [PR #494](https://github.com/bounswe/bounswe2025group4/pull/494): (Created & Merged) I updated the registration flow to require `firstName`, `lastName`, `pronun`, and `bio` fields, and to simultaneously create a user profile.
   - [PR #497](https://github.com/bounswe/bounswe2025group4/pull/497): (Created & Merged) I updated the mentorship request and related flows by adding `motivation` and `responseMessage` fields.
   - [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506): (Created) I implemented a complete `real-time` notification system using `STOMP`, `WebSocket`, and `REST`.
   - [PR #536](https://github.com/bounswe/bounswe2025group4/pull/536): (Created & Merged) I removed the `ROLE_ADMIN` from user registration to prevent users from registering as administrators.
   - [PR #537](https://github.com/bounswe/bounswe2025group4/pull/537): (Created & Merged) I merged the latest changes from the `dev` branch into the `main` branch to prepare and deploy a `production release`.
   - [PR #539](https://github.com/bounswe/bounswe2025group4/pull/539): (Created & Merged) I deactivated `OTP` and `2FA` in the production environment.
   - [PR #496](https://github.com/bounswe/bounswe2025group4/pull/496): (Reviewed) I reviewed and tested the badge system implementation and its end-to-end flow to ensure correct behavior and integration.
   - [PR #508](https://github.com/bounswe/bounswe2025group4/pull/508): (Reviewed) I reviewed and tested the activity stream implementation, verifying its overall flow and functionality.
   - [PR #534](https://github.com/bounswe/bounswe2025group4/pull/534): (Reviewed) I reviewed and tested the enhanced API documentation PR
   - [PR #493](https://github.com/bounswe/bounswe2025group4/pull/493): (Conflict) Conflicts occurred. After rebasing from `origin/dev`, conflicts unexpectedly appeared from the frontend branch, which should not have happened according to our branch policy. Even after resolving these conflicts during the rebase, Git continued to report conflicts, and similar issues also appeared on the mobile side. At this point, I concluded that Git might have entered an inconsistent state, so instead of force-resolving the existing branch, I created a [`new branch`](https://github.com/bounswe/bounswe2025group4/pull/506), migrated the changes there, and resolved the issue.
    
5. **Additional Information:** I actively communicated with mobile and frontend team members to clearly align on component ownership and integration points for the features I implemented. I also provided multiple reviews to ensure consistency between backend logic and UI behavior. Additionally, to effectively test and verify my backend implementations—especially real-time features—I implemented supporting UI components to enable end-to-end, real-time testing and validation.

### Enver Eren (Backend)
1. **Responsibilities:** During Milestone 3, I worked as a backend developer, focusing primarily on admin moderation, content reporting functionality, and API documentation. I was responsible for implementing and validating backend features related to report handling and administrative actions, while also reviewing frontend-related pull requests to ensure smooth backend–frontend integration for admin and report functionalities. 
2. **Main Contributions:** I implemented the backend endpoints required for admin moderation and user-generated content reporting. In addition, I added backend support for displaying helpful vote counts on workplace reviews. I also prepared and finalized the API documentation using Swagger, ensuring that the documentation accurately reflected the implemented endpoints. Moreover, I contributed to improving the overall system consistency by helping populate the system with meaningful mock data, which was used during testing and demonstration to better reflect realistic user scenarios and workflows.
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #520](https://github.com/bounswe/bounswe2025group4/issues/520): I reviewed and tested the delete account endpoint to ensure proper functionality and security.
     - [Issue #260](https://github.com/bounswe/bounswe2025group4/issues/260): I implemented the report and admin moderation endpoints, enabling users to submit reports and allowing administrators to manage reported content and enforce moderation actions.
     - [Issue #481](https://github.com/bounswe/bounswe2025group4/issues/481): I added helpful count functionality to workplace reviews on the backend.
   - **Non-Code-Related:**
     - [Issue #516](https://github.com/bounswe/bounswe2025group4/issues/516): I finalized the Swagger documentation to ensure all backend endpoints are clearly documented with accurate request and response examples.
4. **Pull Requests:**
   - [PR #525](https://github.com/bounswe/bounswe2025group4/pull/525): (Created & Merged) I finalized the API documentation using Swagger.
   - [PR #501](https://github.com/bounswe/bounswe2025group4/pull/501): (Created & Merged) I implemented the report and admin moderation endpoints.
   - [PR #484](https://github.com/bounswe/bounswe2025group4/pull/484): (Created & Merged) I implemented backend logic to calculate and expose helpful counts for workplace reviews.
   - [PR #533](https://github.com/bounswe/bounswe2025group4/pull/533): (Reviewed) I reviewed and tested the Frontend UI changes to ensure consistency and responsiveness.
   - [PR #529](https://github.com/bounswe/bounswe2025group4/pull/529): (Reviewed) I reviewed and tested the forum statistics implementation in the frontend to validate correctness of aggregated data.
   - [PR #524](https://github.com/bounswe/bounswe2025group4/pull/524): (Reviewed) I reviewed and tested the delete account endpoint to ensure proper functionality and security.
   - [PR #515](https://github.com/bounswe/bounswe2025group4/pull/515): (Reviewed) I reviewed and tested the forum statistics feature in the backend to ensure accurate data representation (mock data used in former milestones due to Forum feature is planned and implemented in the 3rd milestone).
   - [PR #512](https://github.com/bounswe/bounswe2025group4/pull/512): (Reviewed) I reviewed and tested the admin panel frontend implementation for correct usage of moderation endpoints.
   - [PR #498](https://github.com/bounswe/bounswe2025group4/pull/498): (Reviewed) I reviewed and tested the required changes to Forum module in backend to enhance functionality and user engagement.
   - [PR #494](https://github.com/bounswe/bounswe2025group4/pull/494): (Reviewed) I reviewed and tested the addition of user profile fields to the registration process to improve user experience and data completeness.
   - [PR #486](https://github.com/bounswe/bounswe2025group4/pull/486): (Reviewed) I reviewed and tested the helpful count functionality to workplace reviews on the frontend to ensure user interaction works as intended.
5. **Additional Information:** I actively participated in code reviews across backend and frontend modules to improve code quality and ensure consistency before Milestone 3 delivery.

### İsmail Tarık Erkan (Frontend)
1. **Responsibilities:**
As a frontend developer for this project, in milestone 3, my main responsibility was to implement the Forum page and its features. I was responsible for checking the endpoints to see if they cover all requirements and made contact with the backend if there are any problems or missing endpoints. Also I was responsible for checking my team's contributions as well.
2. **Main Contributions:**
My main contribution was the Forum page. I first corrected the forum endpoints by contacting with the backend team. After that I implemented the endpoints with the requirements in mind. I thought about the UI/UX while constructing the page and it's components. Also I corrected the theme for the toast notifications and checked my team's PR's.
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #267](https://github.com/bounswe/bounswe2025group4/issues/267): I have implemented the Forum page and its components.
     - [Issue #489](https://github.com/bounswe/bounswe2025group4/issues/489): I have corrected the UI theme for the toast notifications.
   - **Non-Code-Related:**
     - [Issue #479](https://github.com/bounswe/bounswe2025group4/issues/479): I have created an issue for the backend to implement missing endpoints.
4. **Pull Requests:**
   - [PR #511](https://github.com/bounswe/bounswe2025group4/pull/511): (Created & Merged) Correction for the toast notifications.
   - [PR #505](https://github.com/bounswe/bounswe2025group4/pull/505): (Created & Merged) Implementation for the forum page and its components. - Some backend endpoints were missing so I created an issue for it and resolved it.
   - [PR #523](https://github.com/bounswe/bounswe2025group4/pull/523): (Reviewed) Review of frontend badges implementation
   - [PR #528](https://github.com/bounswe/bounswe2025group4/pull/528): (Reviewed) Review of frontend activity stream implementation

5. **Additional Information:**
For the milestone 3, my development process was without any conflict. I have recieved some feedback from my team members and fixed the issues that I had.


### Asaf Kanlıpıçak (Backend)
1. **Responsibilities:** During this milestone, I worked as backend developer responsible for implementing core system features and maintaining existing modules. My primary focus was the development of the activity stream and account deletion systems, while also ensuring the forum module remained stable. Additionally, I took an active role in managing API documentation and performing code reviews to maintain high code quality across the backend repository.
2. **Main Contributions:** I fully implemented the Activity Stream functionality and the Account Deletion feature, covering logic design and database integration. I finalized all requested changes and fixes for the Forum module to ensure seamless operation. Furthermore, I contributed to the API documentation and maintained system consistency by reviewing peer pull requests and aligning them with project standards.
3. **Significant Issues:**
   - **Code-Related:**
     - Issue [#479](https://github.com/bounswe/bounswe2025group4/issues/479): I have implemented the requested changes and fixes for forum module.
     - Issue [#507](https://github.com/bounswe/bounswe2025group4/issues/507): I have created the issue & implemented the activity stream module.
     - Issue [#520](https://github.com/bounswe/bounswe2025group4/issues/520): I have created the issue & implemented account deletion feature.
   - **Non-Code-Related:**
     - Wiki: [Lab 9: Milestone 3 Demo Preparation](https://github.com/bounswe/bounswe2025group4/wiki/Lab-9:-Milestone-3-Demo-Preparation): I have contributed to the Demo Data Strategy
4. **Pull Requests:**
   - PR [#498](https://github.com/bounswe/bounswe2025group4/pull/498): (Created & Merged) Forum module changes and fixes
   - PR [#508](https://github.com/bounswe/bounswe2025group4/pull/508): (Created & Merged) Activity stream implementation
   - PR [#524](https://github.com/bounswe/bounswe2025group4/pull/524): (Created & Merged) Account deletion implementation
   - PR [#525](https://github.com/bounswe/bounswe2025group4/pull/525): (Contributed & Reviewed) API documentation review and contribution
   - PR [#506](https://github.com/bounswe/bounswe2025group4/pull/506): (Reviewed) Review of notification system implementation
5. **Additional Information:** I did not experience any merge conflicts. I rebased my branches properly.



### Hande Karabul (Frontend)

1. **Responsibilities:**  
During Milestone 3, I worked as a frontend developer focusing on implementing and integrating core frontend features. My responsibilities mainly included contributing to the mentorship flow rework, working on admin and report-related UI components, and ensuring correct state handling and UI consistency across user flows.

2. **Main Contributions:**  
I contributed to the mentorship flow rework, improvements in mentorship navigation, and admin/report-related frontend functionality. I also reviewed selected frontend changes to help maintain consistency, correctness, and alignment with backend requirements.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - **[Issue #275](https://github.com/bounswe/bounswe2025group4/issues/275):** Implemented frontend components for the Admin Dashboard, including protected routing and moderation-related UI elements.
     - **[Issue #483](https://github.com/bounswe/bounswe2025group4/issues/483):** Worked on the mentorship flow UI rework and integrations, focusing on combining resume preview and chat functionality.
     - **[Issue #499](https://github.com/bounswe/bounswe2025group4/issues/499):** Updated the registration flow to support additional required and optional profile fields to resolve backend validation issues.
   - **Non-Code-Related:**
     - **[Issue #441](https://github.com/bounswe/bounswe2025group4/issues/441):** Reviewed and closed the issue by validating frontend behavior and ensuring alignment with expected user flows.
     - **[Issue #429](https://github.com/bounswe/bounswe2025group4/issues/429):** Reviewed and validated the module-based frontend architecture refactor to ensure routing correctness and overall build stability.

4. **Pull Requests:**  
   - **[PR #500](https://github.com/bounswe/bounswe2025group4/pull/500):** (Created & Merged) Improved mentorship navigation and state handling across mentorship list, active mentorship, and chat views.  
   - **[PR #505](https://github.com/bounswe/bounswe2025group4/pull/505):** (Reviewed & Merged) Reviewed and merged the Networking Forum module, enabling thread and comment creation, editing, deletion, reactions, and real-time interaction updates.  
   - **[PR #510](https://github.com/bounswe/bounswe2025group4/pull/510):** (Created & Merged) Reworked the mentorship flow UI and integrations by implementing the updated UI structure and combined resume and chat flow.  
   - **[PR #512](https://github.com/bounswe/bounswe2025group4/pull/512):** (Created & Merged) Implemented admin and report-related frontend improvements, focusing on simplifying the UI and supporting moderation workflows.  
   - **[PR #491](https://github.com/bounswe/bounswe2025group4/pull/491):** (Reviewed) Reviewed the TanStack Query migration to validate correct data fetching, caching, and invalidation behavior.  
   - **[PR #511](https://github.com/bounswe/bounswe2025group4/pull/511):** (Reviewed) Reviewed frontend UI theming updates to ensure visual consistency and accessibility.

5. **Additional Information:**  
Throughout Milestone 3, I contributed to frontend development by implementing assigned features, participating in UI improvements, and reviewing frontend changes when needed. My work focused on ensuring correct behavior, usability, and consistency across the application.


### Burcu Kılıç (Mobile)
1. **Responsibilities:** During the 3rd milestone, I was mainly responsible for the mentor-mentee functionalities in hte mobile app. I implemented a smooth system for viewing mentor and mentee profiles, creating a direct messaging system, sending a request as well as accepting or rejecting the request with a response message. I also tested the other mobile functionalities like the forum page and the changed register endpoint.
2. **Main Contributions:** I implemented the system for sending/accepting/rejecting a mentorship request in the mobile. I created the mentor profile and mentee profiles in the mentorship section. I developed the direct messaging between the mentor and the mentee. I fixed the previous problem with the rating of the mentors. I created a system to send/review the resume pdf. 
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #478](https://github.com/bounswe/bounswe2025group4/issues/478): Closed the issue for the badges implementation in the mobile.  
     - [Issue #290](https://github.com/bounswe/bounswe2025group4/issues/290): Resolved and linked the issue for mentorship DM.
4. **Pull Requests:**
   - [PR #522](https://github.com/bounswe/bounswe2025group4/pull/522): (Created & Merged) I implemented mentorship & direct messaging functionalities.  
   - [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509): (Reviewed) I reviewed and approved the PR for the forum in mobile.  
   - [PR #503](https://github.com/bounswe/bounswe2025group4/pull/503): (Reviewed) I tested and reviewed the PR for the changed register endpoint.
5. **Additional Information:** During the milestone 3, I actively participated in the development of the mobile app. I actively engaged in the development of the milestone plan and moderated the mobile app during the milestone presentation.

### Ömer Faruk Koramaz (Mobile)

1. **Responsibilities:**  
   During this milestone, I served as a mobile application developer, taking an active role in the design, implementation, and stabilization of critical mobile features. My responsibilities primarily included developing the notification and navigation infrastructure, ensuring seamless user interaction across the application, reviewing backend–mobile integrations, and preparing the final deliverable APK for release.

2. **Main Contributions:**  
   I designed and implemented a fully functional notification and navigation system that significantly enhanced the usability and responsiveness of the mobile application. This system ensured accurate screen transitions, real-time notification handling, and a smooth overall user experience. In addition, I closely reviewed the backend-side notification implementation and provided constructive feedback to improve compatibility and reliability on the mobile platform.  
   Beyond feature development, I actively reviewed and tested several core modules—including mentership, forum, and direct messaging (DM)—to verify correct behavior, data flow, and user interaction. Finally, I compiled, validated, and published the final [APK version](https://github.com/bounswe/bounswe2025group4/releases/tag/milestone3-apk-release) of the mobile application, ensuring that the release met stability and functionality requirements for the milestone.

3. **Significant Issues:**
   - **Code-Related:**
     - [Issue #477](https://github.com/bounswe/bounswe2025group4/issues/477): Development and integration of the mobile notification and navigation system, enabling consistent and reliable in-app communication and screen routing.
   - **Non-Code-Related:**
     - [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506): Reviewing and providing detailed feedback on the backend notification system to ensure seamless mobile integration and prevent potential runtime issues.

4. **Pull Requests:**
   - [PR #531](https://github.com/bounswe/bounswe2025group4/pull/531): *(Created & Merged)* Implemented the complete notification and navigation system for the mobile application.
   - [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506): *(Reviewed)* Evaluated the notification system implementation and provided feedback to improve robustness and integration quality.
   - [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509): *(Reviewed)* Reviewed and tested mentership-related features on the mobile application.
   - [PR #522](https://github.com/bounswe/bounswe2025group4/pull/522): *(Reviewed)* Reviewed and tested forum and direct messaging (DM) functionalities to ensure correctness and usability.

5. **Additional Information:**  
   Throughout the milestone, I maintained a quality-oriented development approach by combining feature implementation with extensive review and testing processes. By overseeing both the functional and release aspects of the mobile application, I contributed to delivering a stable, polished, and user-ready mobile product for the final milestone submission.


### Burak Tigin (Backend)
1. **Responsibilities:** During Milestone 3, I worked as a backend developer, focusing primarily on the badge system and community dashboard integration. I was responsible for designing and implementing the badge feature, including defining the badge criteria and types. Additionally, I worked on connecting the community dashboard's forum statistics to real data after the forum feature was implemented.
2. **Main Contributions:** I implemented the backend endpoints and logic required for the badge system, including determining which badges would be available in the platform and their earning criteria. I also updated the community dashboard to replace mock forum data with real data from the implemented forum feature, ensuring accurate statistics and seamless integration between the forum and dashboard components.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #261](https://github.com/bounswe/bounswe2025group4/issues/261): I implemented badge system functionality that allows users to earn badges based on their activity.
     - [Issue #514](https://github.com/bounswe/bounswe2025group4/issues/514): I replaced mock forum data to real data for Community Dashboard forum stats.
   - **Non-Code-Related:**
     - [Issue #495](https://github.com/bounswe/bounswe2025group4/issues/495): I determined which badges will be available in the platform.
4. **Pull Requests:**
   - [PR #496](https://github.com/bounswe/bounswe2025group4/pull/496): (Created & Merged) I implemented badge system to reward users for platform activities.
   - [PR #515](https://github.com/bounswe/bounswe2025group4/pull/515): (Created & Merged) I implemented real forum statistics in the community dashboard, replacing the previously mocked data.

### Gökberk Yavuz (Mobile)
1. **Responsibilities:** During this milestone, I worked as a mobile application developer, primarily responsible for implementing and maintaining core mobile features. My main focus was the complete development of the Forum page on the mobile application, ensuring correct UI behavior, data flow, and backend integration. Additionally, I was responsible for updating the mobile registration flow to align with changes made to the backend Register endpoint. Alongside development tasks, I actively followed ongoing mobile-related improvements and reviewed pull requests to ensure consistency, correctness, and alignment with backend changes.
2. **Main Contributions:** I fully implemented the Forum page on the mobile application, covering UI structure, navigation, and integration with backend forum-related endpoints. I updated the mobile Register flow to reflect backend-side changes in the registration endpoint, ensuring compatibility and preventing breaking issues for new users. Furthermore, I contributed to overall mobile code quality by reviewing and monitoring other mobile developments, identifying potential issues early, and providing feedback through pull request reviews.
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #286](https://github.com/bounswe/bounswe2025group4/issues/286): I implemented and integrated the Forum page on the mobile application, ensuring correct data rendering and user interaction.
     - [Issue #502](https://github.com/bounswe/bounswe2025group4/issues/502): I updated the mobile registration flow to match the modified backend Register endpoint and verified correct request–response handling.
     - [Issue #475](https://github.com/bounswe/bounswe2025group4/issues/475): I addressed mobile-side integration and UI consistency issues related to newly added or updated backend functionalities.
4. **Pull Requests:**
   - [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509): (Created & Merged) I implemented the Forum page on the mobile application, including UI and backend integration.
   - [PR #503](https://github.com/bounswe/bounswe2025group4/pull/503): (Created & Merged) I updated the mobile Register flow to reflect backend Register endpoint changes.
   - [PR #531](https://github.com/bounswe/bounswe2025group4/pull/531): (Reviewed) I reviewed mobile-related changes to ensure correctness and consistency with existing features.
   - [PR #513](https://github.com/bounswe/bounswe2025group4/pull/513): (Reviewed) I reviewed and tested mobile functionality updates to verify proper backend integration.
   - [PR #497](https://github.com/bounswe/bounswe2025group4/pull/497): (Reviewed) I reviewed changes affecting user-related flows to ensure a smooth mobile user experience.
   - [PR #494](https://github.com/bounswe/bounswe2025group4/pull/494): (Reviewed) I reviewed and tested updates impacting mobile registration and profile-related features.
5. **Additional Information:** Throughout the milestone, I closely collaborated with both backend and mobile team members, proactively tracking changes that could impact the mobile application. By combining feature development with continuous code review, I helped maintain stability and consistency across the mobile codebase before the milestone delivery.
---

## 6. Final Software Release & Setup
- **Release Tag:** [customer-milestone-3_cmpe451-fall2025](https://github.com/bounswe/bounswe2025group4/tree/customer-milestone-3_cmpe451-fall2025)
- **Live Deployment:** https://bounswe-jobboard.pages.dev
- **README Instructions:** [README.md](https://github.com/bounswe/bounswe2025group4/blob/main/README.md)
- **Docker Setup:** [docker-compose.yml](https://github.com/bounswe/bounswe2025group4/blob/main/docker-compose.yml)
- **Mobile APK:** [app-release.apk](https://github.com/bounswe/bounswe2025group4/releases/download/customer-milestone-3_cmpe451-fall2025/app-release.apk)