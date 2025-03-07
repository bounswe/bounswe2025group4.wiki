# Job Listing Platform: Requirements Document

## Platform Summary
The **Job Listing Platform** is designed to connect job seekers with ethical companies that prioritize fair labor practices. It ensures transparency in employment opportunities by allowing companies to post job openings aligned with ethical work policies.

To support career development, the platform provides a **resume review system** and **mentorship programs**, helping users refine applications, improve resume writing, and enhance interview skills.

A **networking forum** allows job seekers and professionals to engage in discussions and share experiences. The system also includes **job search filters** based on ethical work policies, ensuring users can find opportunities that align with their values.

By integrating these features, the platform empowers individuals to build their careers while promoting fair employment practices.

---

## Glossary
- **User**: All individuals using the platform.
- **Job Seeker**: An individual using the platform to search for job opportunities, apply to job postings, and engage in career development resources such as resume reviews and mentorship.
- **Employer**: A company or individual responsible for posting job listings, reviewing applications, and interacting with job seekers through the platform.
- **Ethical Work Policies**: A set of predefined principles that companies must comply with to post job listings on the platform. These may include fair wages, diversity and inclusion policies, employee well-being programs, and sustainability commitments.
- **Job Posting**: A listing created by an employer that includes job details such as title, description, ethical policy compliance, salary range, and contact information.
- **Application**: A submission made by a job seeker in response to a job posting, which can be accepted or rejected by an employer.
- **Mentor**: A user who volunteers to provide resume feedback and career guidance to job seekers through the platform.
- **Mentorship Request**: A request sent by a job seeker to a mentor seeking guidance, which can be accepted or declined by the mentor.
- **Resume Review**: A process where mentors evaluate and provide feedback on job seekers’ resumes to improve their quality and effectiveness.
- **Networking Forum**: A discussion space where users can create and engage in conversations about career-related topics using predefined or custom tags.
- **Discussion Thread**
A topic created by a user in the networking forum, allowing others to comment and share insights.
- **Workplace Review**: A review submitted by an employee about their workplace, including ratings and written comments, which can be posted anonymously.
- **Company Profile**: A public page for an employer, displaying job postings, ethical compliance details, and aggregated workplace ratings.
- **User Profile**: A personalized space for users, displaying their activity history, past workplaces, mentorship status, and forum contributions.

---

## **1. Functional Requirements**
### **1.1 User Requirements**

#### **1.1.2 Job Postings and Applications**
- **1.1.2.1** Employers shall be able to create job posts by providing a title and description.
- **1.1.2.2** Job posts shall include ethical policy compliance information, selected from a predefined list.
- **1.1.2.3** Employers shall be required to provide contact information in job posts.
- **1.1.2.4** Employers shall be able to include a salary range in job posts.
- **1.1.2.5** Employees shall be able to filter job searches based on ethical work policies.
- **1.1.2.6** Employees shall be able to apply for job postings.
- **1.1.2.7** Employers shall be able to approve applications.
  - **1.1.2.7.1** Employers shall be able to provide optional feedback when accepting an application.
- **1.1.2.8** Employers shall be able to reject applications.
  - **1.1.2.8.1** Employers shall be able to provide optional feedback when rejecting an application.

#### **1.1.5 Resume Review and Feedback**
- **1.1.5.1** There should be a mentorship page for users to see mentors and connect with them.
- **1.1.5.2** Mentor profiles shall display their average rating, comments and the number of reviews they have provided.
- **1.1.5.3** Mentors shall be able to choose how many people they want to mentor.
- **1.1.5.4** Mentors shall be notified via in-app notifications when they receive a resume review request.
- **1.1.5.5** Mentors shall be able to accept or decline resume review requests.
- **1.1.5.6** Once a Mentor accepts a review request, a direct messaging channel shall be opened between the Mentor and Job Seeker for that specific review.
- **1.1.5.7** The direct messaging channel shall remain open until the review process is completed or closed by either party.
- **1.1.5.8** Users shall be able to see how many people a mentor is mentoring and their capacity on the Mentorship screen.
- **1.1.5.9** Users shall be able to send a mentorship request to an available mentor they select on the Mentorship screen.
- **1.1.5.10** Users shall be able to rate and comment on the mentor from whom they received mentorship services.

#### **1.1.6 Networking Forum**
- **1.1.6.1** Users shall be able to create discussion threads with predefined or custom tags.
- **1.1.6.2** Users shall be able to comment on discussion threads.
- **1.1.6.3** Users shall be able to edit their own content in the forum.
- **1.1.6.4** Users shall be able to delete their own content in the forum.
- **1.1.6.5** Users shall be able to report inappropriate content in the forum.

#### **1.1.7 Workplace Experiences**
- **1.1.7.1** Employees shall be able to post workplace reviews.
- **1.1.7.2** Employees shall be able to post anonymous workplace reviews.
- **1.1.7.3** Workplace reviews shall include written comments and ratings.
- **1.1.7.4** The average rating calculated from workplace reviews shall be displayed on the company's profile page.

#### **1.1.11 User Profiles**
- **1.1.11.1** Users shall have profiles and be able to add their past workplaces.
- **1.1.11.2** Users’ profiles shall include an indicator showing the number of messages they have posted in the forum.
- **1.1.11.3** Users shall be able to earn badges based on their activity in the application. These badges shall be displayed on their profiles for everyone to see.
---

## 2. Non-Functional Requirements

### 2.1 Performance Requirements
- **2.1.1** The system shall support up to XXX concurrent users without performance degradation.
- **2.1.2** The job search functionality shall return results within XX seconds.

### 2.2 Security and Privacy
- **2.2.1** Users shall be able to control the visibility of their personal information.
- **2.2.2** Anonymous reviews shall not store personally identifiable information.

### 2.3 Usability
- **2.3.1** The platform shall be accessible on desktop and mobile devices.
- **2.3.2** The user interface shall be designed following accessibility guidelines.
- **2.3.3** Users shall be able to navigate the platform with minimal training.

### 2.4 Compliance
- **2.4.1** Ethical job postings shall comply with predefined ethical standards.

---
