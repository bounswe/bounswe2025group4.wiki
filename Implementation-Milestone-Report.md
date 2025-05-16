# Group 4 - Implementation Milestone Report
## 1. 🧾 Executive Summary

### a. Project Summary and Status

Ethica Jobs is a job board and resume mentorship platform designed to promote fair employment practices. The platform enables ethical job listings, employee reviews, a resume feedback system, and a community forum.

As of now, we have completed the core infrastructure for backend and frontend development. Initial UI scaffolds are ready, API endpoints are under active development, and CI/CD pipelines are in place.

### b. Deliverables Status

| Deliverable | Status |
|------------|--------|
| Requirements Documentation | ✅ Completed |
| Roadmap & Task Breakdown | ✅ Published in [Github Roadmap](https://github.com/orgs/bounswe/projects/111/views/3?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=192515257) |
| GitHub Issues / PR Templates | ✅ In use |
| Backend API (Spring Boot) | ✅ [Deployed](https://bounswe2025group4-327739565032.europe-west1.run.app) |
| Web Frontend (React 19 + Vite) | ✅ [Deployed](https://bounswe2025group4front-327739565032.europe-west1.run.app/) |
| Mobile Frontend | ✅ [Released](https://github.com/bounswe/bounswe2025group4/releases/tag/v1.1.0) |
| Wiki Documentation | ✅ Available and maintained |
| Dockerization | ✅ Complete |
| Test Infrastructure | ✅ Complete |
| Demo Video | ✅ [Complete](https://drive.google.com/drive/folders/1qfRecLNMqmM69j8AmhjgdfQQz-ODeDXT?usp=sharing) |

### c. Key Decisions and Conventions

- **Frontend** uses React 19 with Vite and MUI v7, employing TanStack Query and Zustand.
- **Backend** uses Spring Boot with PostgreSQL.
- **Mobile** TODO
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

| Task | Description | Link |
|------|-------------|------|
| Setup REST API | Implemented base Spring Boot REST architecture | [PR #12](...) |
| Auth endpoints | Signup/Login with JWT | [PR #15](...) |
| Class Diagrams | Modeled key backend entities | [Wiki](...) |
---

## 4. 🛠 Evaluation of Tools & Processes

### Tools:

| Tool | Purpose | Evaluation |
|------|---------|------------|
| GitHub Issues & PRs | Task management, code review | ⭐⭐⭐⭐☆ (Improved over time with better tagging and linking) |
| Wiki | Documentation hub | ⭐⭐⭐⭐⭐ (Actively maintained and organized) |
| Vite + React | Frontend | ⭐⭐⭐⭐☆ (Fast dev cycle, minor issues with router setup) |
| Spring Boot | Backend API | ⭐⭐⭐⭐☆ (Stable choice with wide library support) |
| Docker | Deployment | ⭐⭐⭐⭐☆ (Enabled environment parity early on) |
| GitHub Actions | CI/CD | ⭐⭐⭐☆☆ (Requires better test coverage integration) |

### Lessons Learned

- Our PR process matured significantly. Using a branch naming convention (`feat/<id>-desc`) helped organize work.
- Earlier adoption of GitHub Projects or Boards might’ve improved transparency of progress.
- Lint/test formatting was enforced too late; we added husky midway through the sprint.
- Wiki documentation and structured issue templates improved onboarding and coordination.

---

