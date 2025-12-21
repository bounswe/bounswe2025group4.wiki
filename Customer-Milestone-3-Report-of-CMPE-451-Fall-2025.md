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
| Mehmet Batuhan Çok | [Summary] | [Link #1], [Link #2] |
| Sezer Çot | [Summary] | [Link #1], [Link #2] |
| Enver Eren | I implemented backend admin moderation and reporting endpoints, added helpful count logic for workplace reviews, and finalized Swagger documentation; additionally reviewed and validated multiple PRs for backend–frontend consistency. | [PR #525](https://github.com/bounswe/bounswe2025group4/pull/525), [Issue #516](https://github.com/bounswe/bounswe2025group4/issues/516), [PR #501](https://github.com/bounswe/bounswe2025group4/pull/501), [Issue #260](https://github.com/bounswe/bounswe2025group4/issues/260), [PR #484](https://github.com/bounswe/bounswe2025group4/pull/484), [Issue #481](https://github.com/bounswe/bounswe2025group4/issues/481) |
| İsmail Tarık Erkan | [Summary] | [Link #1], [Link #2] |
| Asaf Kanlıpıçak | [Summary] | [Link #1], [Link #2] |
| Hande Karabul | [Summary] | [Link #1], [Link #2] |
| Burcu Kılıç | [Summary] | [Link #1], [Link #2] |
| Ömer Faruk Koramaz | I developed and integrated the mobile notification and navigation system, reviewed backend–mobile notification compatibility, tested core mobile modules (mentorship, forum, DM), and prepared and published the final APK to ensure a stable milestone release. | [Issue #477](https://github.com/bounswe/bounswe2025group4/issues/477), [PR #531](https://github.com/bounswe/bounswe2025group4/pull/531), [PR #506](https://github.com/bounswe/bounswe2025group4/pull/506), [PR #509](https://github.com/bounswe/bounswe2025group4/pull/509), [PR #522](https://github.com/bounswe/bounswe2025group4/pull/522), [APK Release](https://github.com/bounswe/bounswe2025group4/releases/tag/milestone3-apk-release) |
| Burak Tigin | [Summary] | [Link #1], [Link #2] |
| Gökberk Yavuz | [Summary] | [Link #1], [Link #2] |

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
- **Link to Frontend Code:** [Link]
- **Screenshots:**
  - [Link] & [Description]
  - [Link] & [Description]

### UX & Accessibility Analysis (New Work Only)
- **Accessibility & Inclusivity:**
- **Ethical Considerations:**


## 4.5 Utilized Standards

### Compliance Summary
- [Standard name]: [Brief explanation]

### Deep Dive (New Implementations)
**Standard:**
- **Evidence:**
- **Reasoning:**


## 4.6 Testing & Quality Assurance

### Test Execution Reports
- **Backend API:** [Link to HTML Report] | [Link to XML]
- **Web App:** [Link to HTML Report] | [Link to XML]
- **Mobile App:** [Link to HTML Report] | [Link to XML]

### New Test Evidence
- **Integration Tests:** [Link to source code]
- **End-to-end (E2E) Tests:** [Link to source code]
- **UI/UX Tests:** [Link to source code]

### Impact Analysis
- **Coverage:**
- **Bug Detection:**
  1.
  2.
- **Readiness:**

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
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] – [Conflict Resolution if applicable]
5. **Additional Information:**

### Sezer Çot (Backend)
1. **Responsibilities:**
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] – [Conflict Resolution if applicable]
5. **Additional Information:**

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
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] – [Conflict Resolution if applicable]
5. **Additional Information:**

### Asaf Kanlıpıçak (Backend)
1. **Responsibilities:**
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] – [Conflict Resolution if applicable]
5. **Additional Information:**

### Hande Karabul (Frontend)
1. **Responsibilities:**
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] – [Conflict Resolution if applicable]
5. **Additional Information:**

### Burcu Kılıç (Mobile)
1. **Responsibilities:**
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] – [Conflict Resolution if applicable]
5. **Additional Information:**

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