# Milestone Preparation Report

## 1. Demo Data Strategy

### Overview
The demo data strategy is designed to create a realistic, emotionally resonant user journey that showcases EthicaJob's commitment to workplace transparency, professional development, and social impact. The data tells a cohesive story of a young professional transitioning from a toxic workplace environment to a healthier, more ethical career path with community engagement.

### Why We Designed Each Data Element

**Character Design**
* **Ayşe Yılmaz:** Social work graduate naturally bridges workplace ethics, mentorship needs, and community volunteering, creating authentic flow across all platform features.

**Workplaces (Evil Corp)**
* Consistently low ratings (2.1/5) with multiple discrimination complaints validate Ayşe's decision to leave and demonstrate the platform's value in exposing toxic workplaces.

**Mentors**
* **Dr. Zeynep Kaya:** Specializes in "Career Transition & Recovery from Toxic Workplaces" to perfectly match Ayşe's needs, proving the platform's intelligent mentor-matching algorithm.
* **Murat Öztürk:** Shown as "currently full" to demonstrate realistic capacity constraints and platform honesty about mentor availability.
* **Elif Arslan:** Offers tactical career skills (resume, interviews) rather than emotional support, showing diverse mentorship options for different user needs.

**Volunteering Opportunities**
* **Reading Buddies Program:** Matches Ayşe's youth mentorship experience, social work training, and passion for education equity, demonstrating smart algorithmic recommendations based on skills and values.
* **Women's Career Development Workshop:** Allows Ayşe to transform her discrimination experience into helping other women.
* **Mental Health Support Line:** Included but not top-ranked because it requires crisis training Ayşe hasn't mentioned.
* **Urban Community Garden & Elderly Companionship:** Listed to demonstrate platform breadth but ranks lower to prove recommendations prioritize relevant experience.

### Mobile Data Strategy
For the Milestone 2 demo, we created realistic, user-centered data to ensure that the mobile experience reflects authentic mentor interactions and community engagement. We selected **Zeynep Kaya** as our primary persona because she embodies the target user profile for the EthicaJob Mentor App: experienced professionals seeking to provide ethical mentorship while contributing to social impact.

The demo data focuses on mentorship requests, active mentees, completed mentorships, and volunteering opportunities to simulate real-world usage. Each data point is designed to highlight key app features, including reviewing mentorship requests, managing existing mentees, and creating new volunteering opportunities.

### Data Consistency & Narrative Flow
* **Thematic Connections:** From Harm to Healing (Ayşe's journey moves from exposing workplace harm → seeking guidance → giving back to community).
* **Value Alignment:** All three activities (review, mentorship, volunteering) demonstrate commitment to ethics, transparency, and social impact.
* **Emotional Arc:** Frustration/Warning (review) → Hope/Growth-seeking (mentorship) → Purpose/Contribution (volunteering).

### Technical Requirements for Demo Data
* **Pre-populated Data Needed:** Evil Corp profile (3 reviews), 3-4 mentor profiles, 5-6 volunteering opportunities, Ayşe's user profile.
* **Form Auto-fills:** User contact info, Profile data references, Location-based filtering.
* **Visual Elements:** Company logos, Mentor photos, Rating visualizations, Impact badges.

---

## 2. Demo Cases

### Case 1: Workplace Review – Evil Corp
* **Company Context:** Corporate Consulting firm, 2.1/5 ⭐ rating. Red flags include gender discrimination and inadequate HR response.
* **Ayşe's Review (Submission):**
    * **Role:** Junior Social Worker (Former Employee).
    * **Rating:** 1/5 ⭐
    * **Review Title:** "Toxic culture with discriminatory practices".
    * **Details:** Reports unequal pay, sexist comments, and unethical billing.
    * **Tags:** ☑ Gender discrimination, ☑ Unfair compensation, ☑ Hostile work environment.

### Case 2: Mentorship Program
* **Featured Mentor:** Dr. Zeynep Kaya (Expert in Career Transition & Recovery from Toxic Workplaces).
* **Ayşe's Application (Submission):**
    * **Goal:** Transition to ethical non-profit work.
    * **Needs:** Recovering from toxic workplace experience, finding ethical employers.
    * **Why This Mentor:** Resonates with Zeynep's background in community development and recovery coaching.

### Case 3: Volunteering Opportunities
* **Selected Opportunity:** Education Support for Underprivileged Youth - "Reading Buddies Program" (Geleceğe Işık Foundation).
* **Ayşe's Application (Submission):**
    * **Motivation:** "Education transformed my life... I want to reconnect with work that makes a real difference."
    * **Skills Offered:** ☑ Mentoring, ☑ Tutoring, ☑ Child development knowledge.
    * **Commitment:** 4 hours/week.

### Mobile Case: The Mentor (Zeynep Kaya)
* **User Persona:** Zeynep Kaya, Community Development Specialist & Social Impact Consultant (12 years exp).
* **Goals:** Support professionals recovering from toxic workplaces, provide trauma-informed mentorship, and contribute to social good.
* **Scenario Context:** Zeynep uses the mobile app to manage her mentorships and identifies a gap in volunteering opportunities, leading her to create a new "Youth Mental Health Peer Support" initiative.

---

## 3. Demo Plan (Presentation Flow & Key Scenarios)

### Frontend EthicaJob Demo Plan (Web)
* **Introduction:** Brief overview of EthicaJob’s purpose (transparency, mentorship, volunteering).
* **User Persona:** Ayşe Yılmaz (Job Seeker).
* **Step 1: Navigate to Workplaces Page:** Browse directory, use search bar for "Evil Corp".
* **Step 2: View Evil Corp Profile:** Observe low ratings, breakdown of scores, and existing negative reviews.
* **Step 3: Write a Workplace Review:** Ayşe submits a 1-star detailed review about her toxic experience at Evil Corp.
* **Step 4: Explore Mentorship Page:** Browse mentor list, view profiles.
* **Step 5: View Mentor Profile:** Click on Dr. Zeynep Kaya to see experience and areas of guidance.
* **Step 6: Apply for Mentorship:** Ayşe submits a request to Zeynep Kaya detailing her background and needs.
* **Step 7: Navigate to Volunteering Page:** View opportunities filtered by interests (Top matches: Education & Women's Empowerment).
* **Step 8: Explore Volunteering Details:** View "Reading Buddies Program" details (impact metrics, responsibilities).
* **Step 9: Apply for Volunteering:** Ayşe submits her application, leveraging her social work skills.

### Mobile EthicaJob Demo Plan (Mobile)
* **User Persona:** Zeynep Kaya (Mentor).
* **Step 1: Open App:** Log in to Mentor App.
* **Step 2: View Mentor Dashboard:** Check Stats (New Requests, Active Mentees).
* **Step 3: Manage Existing Mentees (Complete):** Mark mentorship with 'Hazal Aslan' as complete.
* **Step 4: Manage Existing Mentees (Decline):** Decline 'Hakan Aktaş' (Out of expertise).
* **Step 5: Review Mentorship Request:** Review Ayşe Yılmaz’s request (from the Web demo case). Read detailed background and goals.
* **Step 6: Explore Volunteering:** Zeynep browses opportunities and notices a gap in "Youth Mental Health".
* **Step 7: Create Voluntary Job:** Zeynep creates a new opportunity: "Youth Mental Health Peer Support Facilitator" with specific requirements and tags.

### Assigned Roles
* **Introduction & Problem:** Sezer
* **Web Demo (Presenter/Runner):** Yağız / Tarık
* **Mobile Demo (Presenter/Runner):** Burcu / Gökberk

---

## 4. Status of Software Requirements Compliance

* **Web Application:** 1 day
* **Mobile Application:** 2 days