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


### 1.3 Key Decisions and Practices

#### **Technology Stack**
- **Frontend**: React 19 with Vite, Material UI v7, Zustand for state management, and TanStack Query for data fetching.
- **Backend**: Spring Boot with PostgreSQL for relational data management.
- **Mobile**: Flutter, Provider for state management.
- **Tooling**: ESLint, Prettier, Husky (pre-commit hooks), and Vitest are used to maintain consistent code quality and enforce standards.

#### **Issue Management**
We actively used **GitHub Issues** to manage tasks, bugs, feature requests, and documentation efforts. Each issue was labeled appropriately. Team members were assigned to each issue to maintain clear ownership and accountability.

#### **Meeting Routine**
We conducted **weekly meetings** to align on progress and plan upcoming tasks.  
Before each meeting, we opened a dedicated **GitHub Issue** to:
- Set the agenda
- Propose suitable meeting times    

After the meeting, detailed **meeting notes were added to the Wiki** for documentation and transparency. This approach helped us stay organized and ensured continuity for all team members.

#### **Wiki Usage**
The **GitHub Wiki** serves as a central knowledge base. It includes:
- Requirements and elicitation questions  
- Use-case, class, and sequence diagrams  
- User scenarios and mockups
- Weekly meeting notes and key design decisions  
- **All teams** (frontend, backend, design) document progress and decisions



### First Version
- **Frontend** uses React 19 with Vite and MUI v7, employing TanStack Query and Zustand.
- **Backend** uses Spring Boot with PostgreSQL.
- **Mobile** Flutter, Provider for state management.
- **Issue tracking** follows GitHub Issues with labels, milestones, and assignments.
- **CI/CD** via GitHub Actions with lint, test, and deploy workflows.
- **All teams** (frontend, backend, design) document progress and decisions in the [Wiki](https://github.com/<repo>/wiki).
- **Code quality** is enforced using ESLint, Prettier, Husky pre-commit hooks, and Vitest.

### d. Group Challenges

- We initially struggled with GitHub Projects and roadmap usage. We resolved this by planning ahead in the meetings and subplanning of the activities of teams. For example, in the frontend part, we tracked our process by creating a structured `ROADMAP.md` file in the repo.
- API design involved intensive discussion due to the number of different user roles. We adopted a role-based access approach.
- Coordinating design changes across frontend and backend teams required more frequent integration tests and sync calls.

---

## 2. 📅 Project Plan

Our roadmap is documented at [Github Roadmap](https://github.com/orgs/bounswe/projects/111/views/3?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=192515257). Tasks are broken down by features (Authentication, Job Listings, Mentorship, Forum, Profiles) and organized into sections for Frontend, Backend, Mobile, Devops.

We use issues and PRs with checklists to indicate completion and include relevant context from the roadmap in each PR.

---

## 3. 👤 Individual Contributions



### 👤 **[Full Name]**

- **GitHub Profile**: [@username](https://github.com/username)

#### Responsibilities
Backend development (auth, API structure), database schema, and wiki documentation.

#### Contributions

| Task | Link |
|-----|------|
| Setup REST API | [PR #12](...) |
| Auth endpoints | [PR #15](...) |
| Class Diagrams | [Wiki](...) |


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

---

## 4. 🛠 Evaluation of Tools & Processes

### Tools:

| Tool | Purpose | Evaluation |
|------|---------|------------|
| GitHub Issues & PRs | Task management, code review | ⭐⭐⭐⭐☆ (Improved over time with better tagging and linking) |
| Wiki | Documentation hub | ⭐⭐⭐⭐⭐ (Actively maintained and organized) |
| Vite + React | Frontend | ⭐⭐⭐⭐☆ (Fast dev cycle, minor issues with router setup) |
| Spring Boot | Backend | ⭐⭐⭐⭐☆ (Stable choice with wide library support) |
| JUnit & Mockito     | Backend unit testing                | ⭐⭐⭐⭐☆ (Effective for verifying service and controller logic) |
| Postman          | Backend API testing                | ⭐⭐⭐⭐☆ (Useful for manual verification of endpoints)          |
| Swagger | API documentation     | ⭐⭐⭐⭐⭐ (Crucial for frontend-backend contract and testing)  |
| Docker | Deployment | ⭐⭐⭐⭐☆ (Enabled environment parity early on) |
| GitHub Actions | CI/CD | ⭐⭐⭐☆☆ (Requires better test coverage integration) |

### Lessons Learned

- Our PR process matured significantly. Using a branch naming convention (`feat/<id>-desc`) helped organize work.
- Earlier adoption of GitHub Projects or Boards might’ve improved transparency of progress.
- Lint/test formatting was enforced too late; we added husky midway through the sprint.
- Wiki documentation and structured issue templates improved onboarding and coordination.
- Implementing backend unit tests earlier would have improved confidence during early development and prevented potential issues during refactoring.


---

