# 📌 Project Plan: Ethical Job Board & Resume Mentorship Platform

## 🎯 Project Goal
To develop a full-stack platform that promotes fair employment and career growth. The system includes:

- A job listing board where only ethical companies can post jobs  
- A mentorship feature to help users improve resumes and interview skills  
- A forum area where all users can discuss about ethical jobs

## 🚀 Key Features

- Resume review and feedback system  
- Job search filters based on ethical work policies  
- Networking forum for career advice  

## 🧱 Tech Stack

| Layer         | Technology                |
|---------------|---------------------------|
| **Backend**   | Spring Boot (Java)        |
| **Frontend**  | React (JavaScript)        |
| **Mobile**    | Flutter (Dart)            |
| **Database**  | PostgreSQL                |
| **Infra**     | Docker, GCP.              |

## 👥 Team Roles

| Role            | Responsibilities                                      |
|-----------------|--------------------------------------------------------|
| Mobile (Flutter) | Mobile UI development, mentorship module, APK release |
| Frontend (React) | Web UI development, job board filters, forum system   |
| Backend (Spring) | RESTful APIs, authentication, resume feedback logic   |

## Project Plan

Although we didn’t initially use GitHub Projects, we have retroactively structured our implementation into a Project board:  
🔗 [GitHub Project Board Link](https://github.com/orgs/bounswe/projects/111)
We have decided on milestones and deadlines for the tasks through meetings and frequently updated them through our communication channel. This work represents a reported version of our planning.

We divided our implementation into 3 milestones:

| Milestone | Description |
|----------|-------------|
| M1 | Repo Initialization: Initialization of the file structure, allowing us to work on independent parts in the same repo. |
| M1 | Implementation of Core Features: Main implementation. Implementation of API, functionalities, bug fixing. |
| M1 | Deployment and Test: Writing unit tests, validating them and deploying all our work in Google Cloud. |

Each task was mapped to relevant PRs/issues and assigned to contributors. Task status reflects retrospective progress tracking.
                                                                   
## ✅ Deliverables

- [ ] Functional web frontend (React)  
- [ ] Functional mobile application (Flutter)  
- [ ] Secure backend with Spring Boot  
- [ ] Documented PostgreSQL schema and UML diagrams  
- [ ] API documentation (Postman or Swagger)  
- [ ] Deployment and/or APK download  
- [ ] Final documentation (README, Wiki, user guide)  
- [ ] GitHub repository with clean commits and structure  

## 📁 Suggested Repo Structure

Proposed root-level folder structure for our full-stack project:

- `apps/frontend` → React web application  
- `apps/mobile` → Flutter mobile app  
- `apps/backend` → Spring Boot backend services  

