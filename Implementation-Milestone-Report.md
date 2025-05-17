# Group 4 - Implementation Milestone Report
## 1. 🧾 Executive Summary

### a. Project Summary and Status

Ethica Jobs is a job board and resume mentorship platform designed to promote fair employment practices. The platform enables ethical job listings, employee reviews, a resume feedback system, and a community forum.

As of now, we have completed the core infrastructure for backend and frontend development. Initial UI scaffolds are ready, API endpoints are under active development, and CI/CD pipelines are in place.

### b. Deliverables Status

| Deliverable | Status |
|------------|--------|
|Communication Plan|✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki/Communication-Plan)|
|Elicitation Questions|✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki/Elicitation-Questions)|
| Requirements Documentation | ✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki/Requirements) |
| Scenarios | ✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki#-user-scenarios) |
| UML Use Case Diagram | ✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki/Use-Case-Diagram-Final) |
| UML Sequence Diagrams | ✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki/Sequence-Diagrams) |
| UML Class Diagram | ✅ [Completed](https://github.com/bounswe/bounswe2025group4/wiki/Class-Diagram) |
| Roadmap & Task Breakdown | ✅ Published in [Github Roadmap](https://github.com/orgs/bounswe/projects/111/views/3?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=192515257) |
| GitHub Issues / PR Templates | ✅ In use |
| Backend API (Spring Boot) | ✅ [Deployed](https://bounswe2025group4-327739565032.europe-west1.run.app) |
| Web Frontend (React 19 + Vite) | ✅ [Deployed](https://bounswe2025group4front-327739565032.europe-west1.run.app/) |
| Mobile Frontend | ✅ [Released](https://github.com/bounswe/bounswe2025group4/releases/tag/v1.1.0) |
| Wiki Documentation | ✅ Available and maintained |
| Dockerization | ✅ Completed |
| Test Infrastructure | ✅ Completed |
| Demo Video | ✅ [Completed](https://drive.google.com/drive/folders/1qfRecLNMqmM69j8AmhjgdfQQz-ODeDXT?usp=sharing) |

### c. Key Decisions and Conventions

#### **Technology Stack**
- **Frontend**: React 19 with Vite, Material UI v7, Zustand for state management, and TanStack Query for data fetching.
- **Backend**: Spring Boot 3.4.5 with Java 17 as a core, Spring MVC for RESTful API development, OpenAPI/Swagger for API documentation, Spring Data JPA/Hibernate as an ORM, PostgreSQL as main database, JWT and Spring Security for authentication/authorization, JUnit 5 and Mockito for unit tests, Maven as dependency manager, Lombok, Caffeine, Spring Mail for the utilities.
- **Mobile**: Flutter, Provider for state management.
- **Tooling**: ESLint, Prettier, Husky (pre-commit hooks), and Vitest are used to maintain consistent code quality and enforce standards.

#### **Issue Management**
We actively used **GitHub Issues** to manage tasks, bugs, feature requests, and documentation efforts. Each issue was labeled appropriately. Team members were assigned to each issue to maintain clear ownership and accountability. We have also assigned reviewers to each issue by tagging to assess the quality of work done. At the beginning, we have created [templates](https://github.com/bounswe/bounswe2025group4/tree/main/.github/ISSUE_TEMPLATE) the ensure we used a shared format to create issues, which enhanced readability.

#### **Meeting Routine**
We conducted **meetings** to align on progress and plan upcoming tasks.  
Before each meeting, we opened a dedicated **GitHub Issue** to:
- Set the agenda
- Propose suitable meeting times    

After the meeting, detailed **meeting notes were added to the Wiki** for documentation and transparency. This approach helped us stay organized and ensured continuity for all team members.

#### **Wiki Usage**
The **GitHub Wiki** serves as a central knowledge base. It includes:
- Requirements and elicitation questions  
- Use-case, class, and sequence diagrams  
- User scenarios and mockups
- Meeting notes and key design decisions  

#### Backend Development

We followed a layered architecture to improve modularity and maintainability. The backend was structured into distinct layers including `Entity`, `DTO`, `Repository`, `Service`, and `Controller`.

- **Persistence and ORM**: Instead of writing raw SQL queries, we utilized Hibernate and JPA for object-relational mapping, which streamlined database interactions and ensured compatibility with PostgreSQL.
- **DTO Separation**: For clean API contracts, we created separate DTOs for sending and receiving data. This allowed us to expose only necessary fields and format responses clearly.
- **Security**: The application uses JWT-based authentication to secure endpoints. Only authenticated users can access protected routes, and roles are validated accordingly.
- **REST Principles**: We designed the API endpoints to comply with REST standards, including proper usage of HTTP verbs and status codes.
- **Exception Handling**: We implemented centralized and descriptive exception handling. Custom exceptions are thrown for cases like unauthorized access or entity not found, ensuring client-side clarity.
- **API Documentation**: [Swagger](https://bounswe2025group4-327739565032.europe-west1.run.app/swagger-ui/index.html#) is integrated for live, interactive API documentation. This helped both backend and frontend teams to align on the contract and test endpoints efficiently.
- **Testing**: We used JUnit and Mockito for writing unit tests. Key services and controllers were tested to ensure correctness.


#### Frontend Development
- We have tried to use latest tools like vite and avoided to use depreciated tools.
- Also, we have designed a file structure system which allowed us to work more efficiently. We have categorized source code files into folders and introduced conventions for API calls and such. This enabled us being able to work independently on different features while following the same framework sufficed to get everything inplace.
- We have used MUI component library to speed up our development process, given the tight schedule. Rather than concerning about the design more, we chose to focus on functionalities using the components from the library.
- We have written unit tests using vitest, and we have tried to make them as extensive as possible.

### d. Group Challenges

#### Management Issues
- We initially struggled with GitHub Projects and roadmap usage. We resolved this by planning ahead in the meetings and subplanning of the activities of teams. For example, in the frontend part, we tracked our process by creating a structured `ROADMAP.md` file in the repo.

#### Backend
- API design involved intensive discussion due to the number of different user roles. We adopted a role-based access approach.
- Coordinating design changes across frontend and backend teams required more frequent integration tests and sync calls.
- Due to the fact that we were not going to implement all the requirements for the first milestone, we had a hard time deciding on which endpoints to prioritize, and how much should they be covering the related requirements. We prioritized the specific endpoints requested by frontend team.

#### Frontend
Due to our team being smaller than the other teams, and different schedules of our teammates, we have struggled to finalize the features. This was mainly because our poor planning of the communication between backend and frontend team. Endpoints were not ready or not in the format we would like to, leading us to become confused about the UI and UX elements of the feature we are implementing.

Also, while writing unit tests, we have seen that writing tests for a visual element in the frontend is hard. Mocking all the functions while trying to preserve the structure and file conventions we have introduced cost us lots of time.

#### CORS Errors and Deployment
We have learned that it is cumbersome to connect our apps together. At the beginning, while we are trying to run the apps locally and connect the frontend to the backend, we have encountered several issues, mostly about the CORS. Then, while we are deploying our apps, we saw that our local solutions do not work there and we had to reinvent everything. We were still developing things while deployment, and protracted deployment process hindered our timetable.
 
#### External Factors
Due to extraordinary events in Türkiye, our progress was halted, resulting in a huge time loss. After we have settled down, we have conducted a meeting to immediately form development groups and begin implementation as soon as possible. However, nearly a month was lost in the process, and we have tried to do our best in the remaining time frame.

---

## 2. 📅 Project Plan

Our roadmap is documented at [Github Roadmap](https://github.com/orgs/bounswe/projects/111/views/3?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=192515257). Tasks are broken down by features (Authentication, Job Listings, Mentorship, Forum, Profiles) and organized into sections for Frontend, Backend, Mobile, Devops.

We use issues and PRs with checklists to indicate completion and include relevant context from the roadmap in each PR.

We have created 3 milestones for the implementation phase.
1. [Repo Initialization](https://github.com/bounswe/bounswe2025group4/milestone/1)
  - This milestone includes initializing the monorepo structure, initializing all three projects using suitable tools.
  - Also, we have created the database structure in PostgreSQL using the previous work about the UML diagrams.
2. [Implementation of Core Features](https://github.com/bounswe/bounswe2025group4/milestone/2)
  - This was the longest part of our implementation.
  - This included implementing pages for all features in the frontend and mobile, ensuring a good UI and UX design, and creating endpoints in the backend.
  - We have also fetched data from external APIs such as ZenQuotes in this stage.
3. [Deployment and Test](https://github.com/bounswe/bounswe2025group4/milestone/6)
  - We have written unit tests for frontend and backend, ensuring our apps work as intended.
  - Finally, we have deployed our app to Google Cloud.
  - Starting from the deployment, since we were all working on the same instance, for testing and demo purposes, we have generated realistic mock data for our app, and injected it into the app via direct SQL queries. Our restrictive database design allowed us to do that, elliminating any invalid entries.

---

## 3. 👤 Individual Contributions

📄 **[Contribution Template](https://github.com/bounswe/bounswe2025group4/wiki/Contribution-Template)**  
Use this page to structure and document your personal contributions.

---
## 👥 Team Members – Contributions Overview

Here are the individual contributions of each team member.
<details>
    <summary>Asaf Kanlıpıçak</summary>

## 👤 **Asaf Kanlıpıçak**

- **GitHub**: [@Asaf31214](https://github.com/Asaf31214)

### 🧩 Responsibilities
* Wiki: Taking parts of diagram tasks
* Repository: Initializing and preparing the repository for people to work on.
* Backend development: Implementing, testing and fixing the feature endpoints. 
* Devops: Integrating a continuous deployment for backend and frontend apps.

### ✅ Summary of Contributions

| Task              | Link       |
|-------------------|------------|
| Attended all meetings    | [Meeting Notes](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
| Created personal wiki page    | [Issue #5](https://github.com/bounswe/bounswe2025group4/issues/5) |
| Created Meeting 2 Page    | [Issue #18](https://github.com/bounswe/bounswe2025group4/issues/18), [Meeting #2](https://github.com/bounswe/bounswe2025group4/wiki/Meeting-%232)
| Create a user scenario    | [Issue #46](https://github.com/bounswe/bounswe2025group4/issues/46), [Wiki Scenario](https://github.com/bounswe/bounswe2025group4/wiki/Scenario-%E2%80%90-Accepting-or-Declining-a-Mentorship-Request-as-a-Mentor) |
| Create the initial  class diagram    | [Issue #47](https://github.com/bounswe/bounswe2025group4/issues/47) |
| Created Meeting 6 page    | [Issue #70](https://github.com/bounswe/bounswe2025group4/issues/70), [Meeting #6](https://github.com/bounswe/bounswe2025group4/wiki/Meeting-%236)
| Initialize monorepo structure    | [Issue #72](https://github.com/bounswe/bounswe2025group4/issues/72), [PR #73](https://github.com/bounswe/bounswe2025group4/pull/73) |
| Implement job page endpoints    | [Issue #103](https://github.com/bounswe/bounswe2025group4/issues/103), [PR #104](https://github.com/bounswe/bounswe2025group4/pull/104) |
| Fix application endpoints    | [Issue #132](https://github.com/bounswe/bounswe2025group4/issues/132), [PR #155](https://github.com/bounswe/bounswe2025group4/pull/155) |
| Implement mentorship endpoints    | [Issue #140](https://github.com/bounswe/bounswe2025group4/issues/140), [PR #141](https://github.com/bounswe/bounswe2025group4/pull/141) |
| Fix mentorship endpoint parameters   | [Issue #152](https://github.com/bounswe/bounswe2025group4/issues/152), [PR #153](https://github.com/bounswe/bounswe2025group4/pull/153) |
| Deploy cloud database   | [Issue #185](https://github.com/bounswe/bounswe2025group4/issues/185), [Commit](https://github.com/bounswe/bounswe2025group4/commit/d7b07b1f34bf8c4dee322f85d261e8c1ec69a521) |
| Deploy backend    | [Issue #189](https://github.com/bounswe/bounswe2025group4/issues/189) |
| Deploy frontend   | [Issue #190](https://github.com/bounswe/bounswe2025group4/issues/190), [Commit](https://github.com/bounswe/bounswe2025group4/commit/fd8f9d93ed29690ede7dc63e4410a5ba7b144750) |
| Implement unit tests for job    | [Issue #192](https://github.com/bounswe/bounswe2025group4/issues/192), [PR #196](https://github.com/bounswe/bounswe2025group4/pull/196) |
| Generate Mock Data    | [Issue #198](https://github.com/bounswe/bounswe2025group4/issues/198) |

    
</details>
<details>
    <summary>Sezer Çot</summary>

## 👤 Sezer Çot

- **GitHub**: [@cotsezer](https://github.com/cotsezer)

### 🧩 Responsibilities
* Wiki: Reviewing class and sequence diagrams to ensure they are ready for backend implementation.
* Repository: Re-initializing and preparing the backend repository as a modular monolith using Spring, providing the initial classes as examples.
* Backend  Implementing, testing, and fixing feature endpoints in the backend.
* Devops: Dockerizing the backend application both backend application.

### ✅ Summary of Contributions

| Task              | Link       |
|-------------------|------------|
| Attended 8 out of 9 meetings.    | [Meeting Notes](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
| Prepare Scenarios    | [Issue #25](https://github.com/bounswe/bounswe2025group4/issues/25) |
| Introduce yourself    | [Issue #27](https://github.com/bounswe/bounswe2025group4/issues/27) |
| Pre-Meeting Issue Template    | [Issue #32](https://github.com/bounswe/bounswe2025group4/issues/32), [Temp](https://github.com/bounswe/bounswe2025group4/blob/main/.github/ISSUE_TEMPLATE/pre-meeting-template.md) |
| Create Class Diagram - Review    | [Issue #47](https://github.com/bounswe/bounswe2025group4/issues/47) |
| Backend API Gateway   | [Issue #78](https://github.com/bounswe/bounswe2025group4/issues/78) |
| Backend Config Server    | [Issue #79](https://github.com/bounswe/bounswe2025group4/issues/79), [Commit #f0dc59f](https://github.com/bounswe/bounswe2025group4/commit/f0dc59fe9ae9ab9fd249411a160d1a6ca74fee4e) |
| Backend Database Connection    | [Issue #80](https://github.com/bounswe/bounswe2025group4/issues/80), [Commit #88ac26f](https://github.com/bounswe/bounswe2025group4/commit/88ac26f5cb122b33176e8e8fee40c29dc359f266) |
| User CRUD endpoints    | [Issue #92](https://github.com/bounswe/bounswe2025group4/issues/92), [Commit #98f466f](https://github.com/bounswe/bounswe2025group4/commit/98f466fd01ebbf0984cd8ec71312b5a7258ca09e) |
| Job Post endpoints    | [Issue #93](https://github.com/bounswe/bounswe2025group4/issues/93), [Commit #04a0a8c](https://github.com/bounswe/bounswe2025group4/commit/04a0a8c5fdda94908985693f439d916955b254c4) |
| Login and Register Endpoints   | [Issue #95](https://github.com/bounswe/bounswe2025group4/issues/95), [PR #141](https://github.com/bounswe/bounswe2025group4/pull/141) |
| Dockerfile   | [Issue #99](https://github.com/bounswe/bounswe2025group4/issues/99), [Commit #8e984f8](https://github.com/bounswe/bounswe2025group4/commit/8e984f8625af29046efac6b5e76a388d8cbc8c65) |
| Job Page Endpoints - Review   | [Issue #103](https://github.com/bounswe/bounswe2025group4/issues/103), [PR #104](https://github.com/bounswe/bounswe2025group4/pull/104) |
| Reset Password Flow Implementation    | [Issue #118](https://github.com/bounswe/bounswe2025group4/issues/118), [PR #151](https://github.com/bounswe/bounswe2025group4/pull/151)|
| Application Endpoints Require Unnecessary Fields   | [Issue #132](https://github.com/bounswe/bounswe2025group4/pull/132), [PR #177](https://github.com/bounswe/bounswe2025group4/pull/177) |
| Uninformative API Error Responses    | [Issue #134](https://github.com/bounswe/bounswe2025group4/issues/134), [PR #135](https://github.com/bounswe/bounswe2025group4/pull/135) |
| Missing Endpoints for Mentorship - Review  | [Issue #160](https://github.com/bounswe/bounswe2025group4/issues/160) |
| Update Registration Flow with Profile Fields    | [Issue #168](https://github.com/bounswe/bounswe2025group4/issues/168), [PR #175](https://github.com/bounswe/bounswe2025group4/pull/175) |
| Unnecessary Fields in Job Post Endpoints & Missing Posted Date    | [Issue #174](https://github.com/bounswe/bounswe2025group4/issues/174), [PR #177](https://github.com/bounswe/bounswe2025group4/pull/177) |
| Implement Unit Tests for UserService and UserController    | [Issue #174](https://github.com/bounswe/bounswe2025group4/issues/191), [PR #193](https://github.com/bounswe/bounswe2025group4/pull/193) |
| Testing for scrum (empty issue)    | [Issue #197](https://github.com/bounswe/bounswe2025group4/issues/197) |

</details>



<details>
    <summary>İsmail Tarık Erkan</summary>

[Bio](#)
    
</details>
<details>
    <summary>Burak Tigin</summary>

### 👤 **Burak Tigin**

- **GitHub Profile**: [@buraktigin](https://github.com/buraktigin)

#### Responsibilities
Backend development (Profile and Forum features), unit testing, documentation of requirements and scenarios, UML modeling, and PR reviews.

#### Contributions

| Task | Link |
|------|------|
|Created a Personal Wiki Page| [#3](https://github.com/bounswe/bounswe2025group4/issues/3),[Personal Wiki Page](https://github.com/bounswe/bounswe2025group4/wiki/Personal-Wiki:-Burak-Tigin)|
|Created a Template for Meeting Notes|[#15](https://github.com/bounswe/bounswe2025group4/issues/15), [Template](https://github.com/bounswe/bounswe2025group4/wiki/Meeting-Notes-Template)|
|Documented Meeting Notes 1|[#7](https://github.com/bounswe/bounswe2025group4/issues/7), [Meeting Note](https://github.com/bounswe/bounswe2025group4/wiki/Meeting-%231)|
|Created a Template for Scenarios|[#39](https://github.com/bounswe/bounswe2025group4/issues/39), [Template](https://github.com/bounswe/bounswe2025group4/wiki/Scenario-Template)|
| Wrote user requirements | [#21](https://github.com/bounswe/bounswe2025group4/issues/21), [#35](https://github.com/bounswe/bounswe2025group4/issues/35) |
| Created a user scenario and corresponding mockup | [#44](https://github.com/bounswe/bounswe2025group4/issues/44), [Scenario](https://github.com/bounswe/bounswe2025group4/wiki/Scenario-%E2%80%90-Applying-for-a-Job-Posting) |
| Created a sequence diagram | [#65](https://github.com/bounswe/bounswe2025group4/issues/65), [Sequence Diagram 1](https://github.com/bounswe/bounswe2025group4/wiki/Sequence-Diagrams) |
| Created a draft use case diagram | [#55](https://github.com/bounswe/bounswe2025group4/issues/55), [Use Case Diagram](https://github.com/bounswe/bounswe2025group4/wiki/Use-Case-Diagram-Drafts) |
| Reviewed, updated, and finalized the class diagram | [#77](https://github.com/bounswe/bounswe2025group4/issues/77), [Class Diagram](https://github.com/bounswe/bounswe2025group4/wiki/Class-Diagram) |
| Implemented backend for profile page (entity, DTOs, service, controller, repository, api endpoints) | [#126](https://github.com/bounswe/bounswe2025group4/issues/126), [#128](https://github.com/bounswe/bounswe2025group4/pull/128) (implemented endpoints can be seen from this pr) |
| Implemented backend for forum page (entity, DTOs, service, controller, repository, api endpoints) | [#102](https://github.com/bounswe/bounswe2025group4/issues/102), [#109](https://github.com/bounswe/bounswe2025group4/pull/109) (implemented endpoints can be seen from this pr) |
| Wrote unit tests for Profile endpoints | [#158](https://github.com/bounswe/bounswe2025group4/pull/158) |
| Wrote unit tests for Forum endpoints | [#166](https://github.com/bounswe/bounswe2025group4/pull/166), [#165](https://github.com/bounswe/bounswe2025group4/pull/165) |
| Reviewed pull requests of teammates and provided feedback | [#162](https://github.com/bounswe/bounswe2025group4/pull/162), [#138](https://github.com/bounswe/bounswe2025group4/pull/138), [#175](https://github.com/bounswe/bounswe2025group4/pull/175) |

    
</details>
<details>
    <summary>Enver Eren</summary>

## 👤 Enver Eren
- **Bio**: [My Bio Page](https://github.com/bounswe/bounswe2025group4/wiki/Enver-Eren)
- **GitHub**: [@enverern](https://github.com/enverern)

### 🧩 Responsibilities

* Flutter mobile development for Forum and Profile modules.
* Integrate external API (datamuse) to enhance in-app features.
* Collaborate on Spring Boot backend enhancements to support functionality.
* Configure the CI/CD pipeline for automated mobile testing via GitHub Actions.

### ✅ Summary of Contributions

| Task                                                                                   | Link                                                                                                                                                                  |
|----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Created personal wiki page “Enver Eren”                                                | [Issue #4](https://github.com/bounswe/bounswe2025group4/issues/4), [Wiki](https://github.com/bounswe/bounswe2025group4/wiki/Enver-Eren)                                 |
| Standardized GitHub issue templates                                                    | [PR #30](https://github.com/bounswe/bounswe2025group4/pull/30)                                                                                                         |
| Logged Meeting 5 agenda & notes                                                        | [Issue #57](https://github.com/bounswe/bounswe2025group4/issues/57)                                                                                                   |
| **Software Requirements Specification** – contributed to defining and refining both user-oriented (functional) and system-level (non-functional) requirements in the project wiki | [Issue #21](https://github.com/bounswe/bounswe2025group4/issues/21), [Issue #35](https://github.com/bounswe/bounswe2025group4/issues/35), [Issue #51](https://github.com/bounswe/bounswe2025group4/issues/51), [Wiki](https://github.com/bounswe/bounswe2025group4/wiki/Requirements) |
| Wrote user scenario for workplace review                                               | [Issue #45](https://github.com/bounswe/bounswe2025group4/issues/45), [Wiki](https://github.com/bounswe/bounswe2025group4/wiki/Scenario-%E2%80%90-Posting-an-Anonymous-Workplace-Review) |
| Drafted Use-Case diagram                                                                | [Issue #52](https://github.com/bounswe/bounswe2025group4/issues/52), [Wiki](https://github.com/bounswe/bounswe2025group4/wiki/Use-Case-Diagram-Drafts)                  |
| Created UML Sequence diagrams                                                           | [Issue #66](https://github.com/bounswe/bounswe2025group4/issues/66), [Wiki](https://github.com/bounswe/bounswe2025group4/wiki/Sequence-Diagrams#sequence-diagram-4-submit-workplace-review) |
| **Forum Page Implementation (Mobile)** – screens for thread list, detail view, comment posting | [Issue #84](https://github.com/bounswe/bounswe2025group4/issues/84), [PR #159](https://github.com/bounswe/bounswe2025group4/pull/159), [Commit](https://github.com/bounswe/bounswe2025group4/pull/159/commits/7f37ef3ae6c7cf33e8a9dc14852d81f9cc752f3a#diff-9d1ca548ed3ab4733fc506fe532e8af96f167f7a64b3eb076f64affbfd961976) |
| **Forum Page Improvements (Mobile)**  – bug fixes (new-thread button), utility enhancements (fetchUser, creatorId type safety), improved error messaging | [Issue #84](https://github.com/bounswe/bounswe2025group4/issues/84), [PR #159](https://github.com/bounswe/bounswe2025group4/pull/159), [Commits](https://github.com/bounswe/bounswe2025group4/compare/7f37ef3...e496b80) |
| **Forum Backend Enhancements** – added timestamps, commentCount. GET `/api/threads/{id}` and POST `/api/threads/tags` added | [Issue #131](https://github.com/bounswe/bounswe2025group4/issues/131), [PR #162](https://github.com/bounswe/bounswe2025group4/pull/162) |
| **Tag Recommendation & Filtering** – integrated external (Datamuse) API for tag suggestions in thread creation and mobile filter UI | [Issue #164](https://github.com/bounswe/bounswe2025group4/issues/164), [PR #167](https://github.com/bounswe/bounswe2025group4/pull/167) |
| **Improved TagRecommendationService & Mockito Unit Tests** – refactored service and added tests | [Issue #164](https://github.com/bounswe/bounswe2025group4/issues/164), [PR #181](https://github.com/bounswe/bounswe2025group4/pull/181) |
| **Mobile Profile Feature** – models, provider state management, UI components, photo upload, and forum-to-profile navigation | [PR #182](https://github.com/bounswe/bounswe2025group4/pull/182) |
| **CI/CD Pipeline Setup (Mobile)** – configured GitHub Actions for automated test of the mobile app | [PR #199](https://github.com/bounswe/bounswe2025group4/pull/199) |
</details>
<details>
    <summary>Gökberk Yavuz</summary>

### 👤 **Gökberk YAVUZ**

- **GitHub Profile**: [@gokberkyavuz](https://github.com/bounswe/bounswe2025group4/wiki/G%C3%B6kberk-Yavuz)

#### Responsibilities
Mobile team lead and wiki documentation.

#### Contributions
| Contribution Description | Link to Artifact |
|--------------------------|------------------|
| Created Mentorship page for both Mentors and Mentees, used real API calls. | [PR2](https://github.com/bounswe/bounswe2025group4/pull/159), [#157](https://github.com/bounswe/bounswe2025group4/issues/157) |
| Created Mobile Job page for both Job Seekers and Employers, used real API calls. | [#82](https://github.com/bounswe/bounswe2025group4/issues/82) |
| Implemented GET Jobs by EmployerId - Created GET /api/jobs/employer/{employerId}. Added applicantName, title, and company information to JobApplicationDto | [#112](https://github.com/bounswe/bounswe2025group4/pull/112) |
| Added mobile app logo and name. | [Commit](https://github.com/bounswe/bounswe2025group4/commit/9b9bfd84c72e63dac33ef4923dcc027223016923) |
| Modified Mentorship Endpoints for Backend, added Mentorship Completion/Cancellation and Mentor Rating Systems. Created Test Files for mobile. | [#PR3](https://github.com/bounswe/bounswe2025group4/pull/170), [Commit](https://github.com/bounswe/bounswe2025group4/commit/630564da0ac1635f84653bf264195aabec9337ad) |
| Added the Contact parameter to both Backend and Mobile to enable the communication between Employer and Job Seekers.| [#PR4](https://github.com/bounswe/bounswe2025group4/pull/172) |
| Created login and register logic in mobile. Created the Provider and User logic to handle the authentication process. | [Commits](https://github.com/bounswe/bounswe2025group4/commits/main/apps/mobile/lib/features/auth/services/auth_service.dart) |
| Created Initial Mobile Pages for Register / Login, Mentorship, Job, Profile, Forum and Workplaces. Designed project structure. | [PR1](https://github.com/bounswe/bounswe2025group4/pull/94) |
| Implemented external API (Zenquotes) to show an inspirational quote in mentor profiles | [Commit](https://github.com/bounswe/bounswe2025group4/commit/0567afd2e8b95919a70ba4d393e9cc5b72dabf7a) |
| Created a sequence diagram | [#64](https://github.com/bounswe/bounswe2025group4/issues/64) |
| Created a use case diagram | [#54](https://github.com/bounswe/bounswe2025group4/issues/54) |
| Created a scenario with mockup | [#53](https://github.com/bounswe/bounswe2025group4/issues/53) |
| Designed elicitation questions | [#20](https://github.com/bounswe/bounswe2025group4/issues/20),[#28](https://github.com/bounswe/bounswe2025group4/issues/28) |
| Designed requirements | [#36](https://github.com/bounswe/bounswe2025group4/issues/36) |
| Created a personal wiki page | [#2](https://github.com/bounswe/bounswe2025group4/issues/2) |
| Created customized labels | [#1](https://github.com/bounswe/bounswe2025group4/issues/1) |
| Created Pre-Meeting 4 and Meeting 3 pages | [#40](https://github.com/bounswe/bounswe2025group4/issues/40),[Meeting 3](https://github.com/bounswe/bounswe2025group4/wiki/Meeting-%233) |
| Attended all the meetings | [Meetings](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
    
</details>
<details>
    <summary>Yağız Kaan Aydoğdu</summary>

### 👤 **Yağız Kaan Aydoğdu (Frontend Team)**

- **Bio**: [My Bio Page](https://github.com/bounswe/bounswe2025group4/wiki/Ya%C4%9F%C4%B1z-Kaan-Aydo%C4%9Fdu)
- **GitHub**: [@ykaydogdu](https://github.com/ykaydogdu)

#### 🧩 Responsibilities
* Wiki: Taking parts of diagram tasks
* Repository: Initializing frontend project with vite. Constructing the file structure and API call conventions in the frontend app.
* Frontend development: Implementing and testing the the following pages: Home, Login, Register, Jobs, Profile. 
* Devops: Dockerizing the frontend app by creating a Dockerfile using NGINX.

#### ✅ Summary of Contributions

| Contribution | Desctiption | Link |
|--------------|-------------|------|
| Attended all meetings except the first one. | I have missed the first meeting due to loss of a family member. | [Meeting Notes](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
| Created my personal wiki page    | Created the wiki page in the template of my other teammates | [Issue #8](https://github.com/bounswe/bounswe2025group4/issues/8) |
| Tidying the wiki up | I have maintained the wiki pages and the structure of the home page. | [Issue #26](https://github.com/bounswe/bounswe2025group4/issues/26) [Issue #100](https://github.com/bounswe/bounswe2025group4/issues/100)
| Preparing use case scenarios | I have prepared two use case scenarios about Registration and Profile Creation and Requesting a Mentor for Career Guidance | [Issue #25](https://github.com/bounswe/bounswe2025group4/issues/25) [Scenario 1](https://github.com/bounswe/bounswe2025group4/wiki/Scenario-%E2%80%90-Registration-and-Profile-Creation) [Scenario 2](https://github.com/bounswe/bounswe2025group4/wiki/Scenario%E2%80%90Requesting-a-Mentor-for-Career-Guidance) [Issue #49](https://github.com/bounswe/bounswe2025group4/issues/49)
| I have attended the first meeting with the customer | We have reviewed the draft requirements using the elicitation questions. | [Issue #34](https://github.com/bounswe/bounswe2025group4/issues/34)
| Conduct a Research About Ethical Jobs | I have conducted a research about the concept of ethical jobs to gain a deeper understanding about the subject we are working on. I have heavily incorparated AI tools to this task, using features like _deep research_. I have documented my findings in wiki. | [Issue #37](https://github.com/bounswe/bounswe2025group4/issues/37) [Research Report](https://github.com/bounswe/bounswe2025group4/wiki/Research-Report-About-Ethical-Jobs)
| Creation of UML diagrams | I have created a draft use case and a sequence diagram, reflecting the interactions between entities in the app. Our draft use case diagrams were then combined into a final version. | [Issue #50](https://github.com/bounswe/bounswe2025group4/issues/50) [Draft Use Case Diagram: bottom of the page](https://github.com/bounswe/bounswe2025group4/wiki/Use-Case-Diagram-Drafts) [Issue #62](https://github.com/bounswe/bounswe2025group4/issues/62) [Sequence Diagram 1: Login](https://github.com/bounswe/bounswe2025group4/wiki/Sequence-Diagrams#sequence-diagram-1-login)
| Created the initial structure of the frontend app | Created the file structure and helped creating the [ROADMAP.md](https://github.com/bounswe/bounswe2025group4/blob/main/apps/frontend/ROADMAP.md). Then using this roadmap, I have initialized the libraries that will be used in the project, using the package manager. | [PR #76](https://github.com/bounswe/bounswe2025group4/pull/76) [PR #97](https://github.com/bounswe/bounswe2025group4/pull/97)
| I have implemented the layout of the frontend app | Mainly the Header and Footer [components](https://github.com/bounswe/bounswe2025group4/tree/main/apps/frontend/src/components/layout) placed in the Root [layout](https://github.com/bounswe/bounswe2025group4/blob/main/apps/frontend/src/layouts/Root.tsx).| [PR #108](https://github.com/bounswe/bounswe2025group4/pull/108)
| Creation of API client | I have created a single API client file to ensure all requests are formatted in the same way. | [PR #115](https://github.com/bounswe/bounswe2025group4/pull/115)
| Creation of loading and error pages | I have created reusable loading and error pages which are used throughout the app | [PR #117](https://github.com/bounswe/bounswe2025group4/pull/117)
| I have implemented several pages in the frontend | Implemented pages are [Home](https://bounswe2025group4front-327739565032.europe-west1.run.app/), [Login](https://bounswe2025group4front-327739565032.europe-west1.run.app/login), [Register](https://bounswe2025group4front-327739565032.europe-west1.run.app/register), [Profile](https://bounswe2025group4front-327739565032.europe-west1.run.app/profile), [Jobs Page (for job seeker)](https://bounswe2025group4front-327739565032.europe-west1.run.app/jobs/list), [Jobs Dashboard (for employer)](https://bounswe2025group4front-327739565032.europe-west1.run.app/dashboard/jobs) and related creation, application pages. | [PR #127](https://github.com/bounswe/bounswe2025group4/pull/127) [PR #133](https://github.com/bounswe/bounswe2025group4/pull/133) [PR #143](https://github.com/bounswe/bounswe2025group4/pull/143) [PR #175](https://github.com/bounswe/bounswe2025group4/pull/175) [PR #178](https://github.com/bounswe/bounswe2025group4/pull/178)
| I have implemented the job filtering in the backend. | I have added parameters to the existing GET endpoint for the job posts, enabling server side more efficient filtering of the jobs using SQL. | [PR #129](https://github.com/bounswe/bounswe2025group4/pull/129)
| I have started the implementation of a unified error framework in backend. | At the beginning, all invalid requests, (from bad request body to wrong credentials) were returning 403 FORBIDDEN response code. To ensure good practices about REST APIs and enabling frontend to process the errors returned from the API, I have introduced several error types and [`ApiErrorResponse`](https://github.com/bounswe/bounswe2025group4/blob/main/apps/backend/src/main/java/org/bounswe/backend/common/exception/ApiErrorResponse.java) class to return all the exception responses in a shared format. | [PR #135](https://github.com/bounswe/bounswe2025group4/pull/135)
| I have created the profile picture feature | I have developed in from scratch. There was no mechanism to upload and retreive files from the backend. So, I introduced endpoints about the profile picture in the backend. Then I have implemented this feature in the frontend, in profile, to use the endpoints I have created. Finally to ensure preserving of the files the users have uploaded, I have modified the [`Dockerfile`](https://github.com/bounswe/bounswe2025group4/blob/main/apps/backend/Dockerfile) of the backend to handle volumes. To enable more efficient testing, I have updated the [`docker.compose.yml`](https://github.com/bounswe/bounswe2025group4/blob/main/docker-compose.yml) file and introduced [scripts](https://github.com/bounswe/bounswe2025group4/blob/main/apps/backend/run_container.ps1) to enable fast initialization of the docker container for the backend. | [PR #138](https://github.com/bounswe/bounswe2025group4/pull/138) [PR #143](https://github.com/bounswe/bounswe2025group4/pull/143)
| I have implemented [ZenQuotes API](https://zenquotes.io/) | I have implemented fetching data from the API to get the motivational quote of the day provided by them. This fetching happens in the backend and then passed if requested. I have also created a quote card in the home page of the frontend to display that quote. I have implemented a [scheduled job](https://github.com/bounswe/bounswe2025group4/blob/main/apps/backend/src/main/java/org/bounswe/backend/external/service/QuoteScheduler.java#L15C5-L19C6) to fetch the quote of the day at 12AM.| [PR #147 Backend](https://github.com/bounswe/bounswe2025group4/pull/147) [PR #149 Frontend](https://github.com/bounswe/bounswe2025group4/pull/149)
| I have made several refactoring due to the changes in the structure of backend. | These include application process and registration and profile creation. | [PR #175](https://github.com/bounswe/bounswe2025group4/pull/175) [PR #178](https://github.com/bounswe/bounswe2025group4/pull/178)
| I have created unit tests for the components I was responsible for. | These tests use mainly the vitest library, which enables us to get a coverage report and work on a good looking UI for the tests. | [PR #183](https://github.com/bounswe/bounswe2025group4/pull/183)
| I have dockerized the frontend application. | I have created a [`Dockerfile`](https://github.com/bounswe/bounswe2025group4/blob/main/apps/frontend/Dockerfile) and modified the [`docker.compose.yml`](https://github.com/bounswe/bounswe2025group4/blob/main/docker-compose.yml). | [PR #186](https://github.com/bounswe/bounswe2025group4/pull/186)
    
</details>
<details>
    <summary>Mehmet Batuhan Çok</summary>

### 👤 **Mehmet Batuhan ÇOK**

- **GitHub Profile**: [@mbatuhancok](https://github.com/mbatuhancok)

#### Responsibilities  
Mobile development and enhancing documentation/wiki.

#### Contributions

| Contribution Description | Link to Artifact |
|--------------------------|------------------|
| Attended all team meetings except two | [Meeting Notes](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
| Created elicitation questions to clarify project scope and requirements | [Issue #20](https://github.com/bounswe/bounswe2025group4/issues/20) |
| Created a sequence diagram for a core system interaction | [Issue #67](https://github.com/bounswe/bounswe2025group4/issues/67) |
| Designed initial UI/UX mockups for mobile screens | [Issue #88](https://github.com/bounswe/bounswe2025group4/issues/88) |
| Implemented onboarding, sign-in, and registration flow | [Issue #89](https://github.com/bounswe/bounswe2025group4/issues/89), [PR #91](https://github.com/bounswe/bounswe2025group4/pull/91) |
| Improved the layout and visuals of the main wiki landing page | [Issue #100](https://github.com/bounswe/bounswe2025group4/issues/100) |
| Implemented mentorship status field and created API for updating it | [Issue #120](https://github.com/bounswe/bounswe2025group4/issues/120), [PR #123](https://github.com/bounswe/bounswe2025group4/pull/123) |
| Updated mentorship role logic and default values in user model | [Issue #139](https://github.com/bounswe/bounswe2025group4/issues/139) |
| Developed workplace screen using mock data (dropped from milestone) | [Issue #142](https://github.com/bounswe/bounswe2025group4/issues/142) |
| Integrated external motivational quote API into onboarding screen | [Issue #145](https://github.com/bounswe/bounswe2025group4/issues/145), [PR #146](https://github.com/bounswe/bounswe2025group4/pull/146) |


[Bio](#)
    
</details>
<details>
    <summary>Ömer Faruk Koramaz</summary>

### 👤 **Ömer Faruk Koramaz**  
- **GitHub**: [@koramazzz](https://github.com/koramazzz)  
- **Bio**: [My Bio Page](https://github.com/bounswe/bounswe2025group4/wiki/%C3%96mer-Faruk-Koramaz)

#### 🧩 Responsibilities
* Wiki: Enhance project documentation and contribute to creating/updating UML diagrams
* Mobile: Develop mobile‐app user‐profile page
* DevOps: Automate build and release pipelines to generate and distribute APKs

#### ✅ Summary of Contributions

| Task                                             | Link                                                                 |
|--------------------------------------------------|----------------------------------------------------------------------|
| Personal Wiki Page creation                      | [Issue #9](https://github.com/bounswe/bounswe2025group4/issues/9)     |
| Usage and Documentation of Git                   | [Issue #10](https://github.com/bounswe/bounswe2025group4/issues/10)   |
| Meeting 2 Agenda setup                           | [Issue #17](https://github.com/bounswe/bounswe2025group4/issues/17)   |
| Create & refine draft requirements document      | [Issue #21](https://github.com/bounswe/bounswe2025group4/issues/21)   |
| Scenario creation for user flows                 | [Issue #56](https://github.com/bounswe/bounswe2025group4/issues/56)   |
| Created 2 sequence diagrams                      | [Issue #63](https://github.com/bounswe/bounswe2025group4/issues/63) [Sequence Diagram 6-7](https://github.com/bounswe/bounswe2025group4/wiki/Sequence-Diagrams)   |
| Docs: Learn Basics of GitHub Actions             | [Issue #69](https://github.com/bounswe/bounswe2025group4/issues/69)   |
| Propose Naming & Logo Design for the Platform            | [Issue #122](https://github.com/bounswe/bounswe2025group4/issues/122) |
| Update NDK version in mobile build process       | [PR #179](https://github.com/bounswe/bounswe2025group4/pull/179)      |
| Generate APK file for Mobile (build & upload)    | [Issue #180](https://github.com/bounswe/bounswe2025group4/issues/180) |
| Attended almost all meetings  | [Meetings](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
    
</details>
<details>
    <summary>Battal Hazar</summary>

## 👤 **Battal Hazar**

- **GitHub**: [@battal255](https://github.com/battal255)

### 🧩 Responsibilities
* Wiki: Taking parts of diagram tasks
* Frontend Team member 

### ✅ Summary of Contributions

| Task              | Link       |
|-------------------|------------|
| Attended meetings    | [Meeting Notes](https://github.com/bounswe/bounswe2025group4/wiki#-meeting-notes) |
| Created personal wiki page    | [Issue #33](https://github.com/bounswe/bounswe2025group4/issues/33) |
| Create a user scenario    | [Issue #59](https://github.com/bounswe/bounswe2025group4/issues/59), [Wiki Scenario](https://github.com/bounswe/bounswe2025group4/wiki/Scenario%E2%80%90Requesting-a-Mentor-for-Career-Guidance) |
| Create the draft  class diagram    | [Issue #42](https://github.com/bounswe/bounswe2025group4/issues/42) |
| Create the final class diagraö   | [Issue #60](https://github.com/bounswe/bounswe2025group4/issues/60)|
| Frontend Team meeting  | [Issue #74](https://github.com/bounswe/bounswe2025group4/issues/74) |
| Frontend Core Setup(reviewer)    | [Issue #85](https://github.com/bounswe/bounswe2025group4/issues/85),|
| Initial Infrastructure reviewer    | [Issue #86](https://github.com/bounswe/bounswe2025group4/issues/86)|
| Frontend Page İmplementation | [Issue #98](https://github.com/bounswe/bounswe2025group4/issues/98)|

</details>


---

## 4. 🛠 Evaluation of Tools & Processes

### Tools:

| Tool | Purpose | Evaluation |
|------|---------|------------|
| GitHub Issues & PRs | Task management, code review | ⭐⭐⭐⭐☆ (Improved over time with better tagging and linking) |
| Wiki | Documentation hub | ⭐⭐⭐⭐⭐ (Actively maintained and organized) |
| Vite + React | Frontend | ⭐⭐⭐⭐☆ (Fast dev cycle, minor issues with router setup) |
| Spring Boot | Backend | ⭐⭐⭐⭐☆ (Stable choice with wide library support) |
| Flutter | Mobile  | ⭐⭐⭐⭐☆  (Hot reload & lightweight state)|
| JUnit & Mockito     | Backend unit testing                | ⭐⭐⭐⭐☆ (Effective for verifying service and controller logic) |
| Postman          | Backend API testing                | ⭐⭐⭐⭐☆ (Useful for manual verification of endpoints)          |
| Swagger | API documentation     | ⭐⭐⭐⭐⭐ (Crucial for frontend-backend contract and testing)  |
| Docker | Deployment | ⭐⭐⭐⭐☆ (Enabled environment parity early on) |
| GitHub Actions | CI/CD | ⭐⭐⭐☆☆ (Requires better test coverage integration) |

#### React + MUI
Using React.js as a framwork enabled us to write more structured code rather than actual HTML+CSS+JS stack. We have felt that in all stages, and we saw that it is just a better way of developing web applications.

Besides, we did not have much time to design our pages, and we have no expertise about aesthetic design. Thus, from the beginning, we have chosen the Material UI library, which enables us to use hundreds of components and icons. This really helped our progress, however, modifying the appearance of the components was harder than we have thought. So, we have basically used the default appearance of the library. Furthermore, due to changes and updates in the library, AI tools struggled to help us developing UI.

### Lessons Learned

- Our PR process matured significantly. Using a branch naming convention (`feat/<id>-desc`) helped organize work.
- Earlier adoption of GitHub Projects or Boards might’ve improved transparency of progress.
- Lint/test formatting was enforced too late; we added husky midway through the sprint.
- Wiki documentation and structured issue templates improved onboarding and coordination.
- Implementing backend unit tests earlier would have improved confidence during early development and prevented potential issues during refactoring.


---

