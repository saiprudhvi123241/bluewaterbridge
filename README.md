# Getting Started with Yochana CRM

## Welcome

Welcome to Yochana CRM, a Recruitment CRM and Applicant Tracking System (ATS) designed to help recruitment teams manage clients, jobs, candidates, submissions, interviews, teams, and reporting from a single platform.

This guide is intended for:

* New Recruiters
* Recruitment Managers
* Team Leads
* Administrators
* QA/Test Engineers
* Developers

By the end of this guide, you will understand the application's purpose, workflows, and how to start using it effectively.

---

# 1. What is Yochana CRM?

Yochana CRM is a centralized recruitment management platform that enables teams to:

* Manage client requirements
* Create and assign jobs
* Search candidates from multiple ATS providers
* Store candidate information internally
* Submit candidates to clients
* Track interview and hiring progress
* Monitor recruiter and team performance

The system combines CRM functionality with ATS capabilities to provide an end-to-end recruitment workflow.

---

# 2. System Overview

The platform revolves around four major areas:

## Client Management

Stores client information including:

* Company details
* Contact information
* Agreements
* Notes
* Locations

## Job Management

Tracks all job requirements received from clients.

Each job contains:

* Job Title
* Job Description
* Client
* Manager
* Location
* Rate Information
* Work Mode
* Number of Positions
* Status

## Candidate Management

Maintains a centralized database of candidates.

Candidate records include:

* Resume
* Contact Information
* Skills
* Experience
* Location
* Compensation Details
* ATS Metadata

## Submission Pipeline

Tracks candidate progress through stages such as:

* Evaluation
* Client Submission
* Interview
* Offer
* Screening
* Onboarding

---

# 3. User Roles

## Admin

Responsible for:

* Managing users
* Managing roles
* Managing ATS sources
* Managing ATS accounts
* Configuring teams

### Key Screens

* Users
* Roles
* ATS Sources
* ATS Accounts
* Teams

---

## Recruitment Manager

Responsible for:

* Creating jobs
* Assigning recruiters
* Reviewing submissions
* Managing client relationships

### Key Screens

* Jobs
* Clients
* Submissions
* Insights

---

## Team Lead

Responsible for:

* Reviewing candidate quality
* Monitoring team activity
* Providing candidate feedback

### Key Screens

* Teams
* Applicants
* Submissions

---

## Recruiter

Responsible for:

* Searching candidates
* Reviewing profiles
* Saving applicants
* Submitting candidates

### Key Screens

* Search
* Applicants
* Jobs
* Submissions

---

# 4. Main Navigation

After login, you will see the primary modules:

| Module       | Purpose                    |
| ------------ | -------------------------- |
| Home         | Dashboard                  |
| Jobs         | Manage job requirements    |
| Applicants   | Candidate database         |
| Clients      | Client management          |
| Submissions  | Submission tracking        |
| Insights     | Reports and analytics      |
| Teams        | Team management            |
| Search       | Candidate sourcing         |
| Users        | User management            |
| Roles        | Role management            |
| ATS Sources  | ATS provider configuration |
| ATS Accounts | ATS credentials and limits |

---

# 5. First Day Walkthrough

Follow these steps to understand the application quickly.

## Step 1: Login

* Open the application URL.
* Enter your credentials.
* Verify your assigned role.

---

## Step 2: Explore Clients

Navigate to:

Clients → Client Details

Review:

* Company information
* Contacts
* Locations
* Notes

---

## Step 3: Review Existing Jobs

Navigate to:

Jobs → Job List

Understand:

* Job Title
* Client
* Status
* Assigned Recruiters
* Open Positions

---

## Step 4: Open Candidate Profiles

Navigate to:

Applicants → Candidate Profile

Review:

* Resume
* Skills
* Experience
* ATS Information
* Submission History

---

## Step 5: Search Candidates

Navigate to:

Search

Try searching using:

* Skills
* Keywords
* Location
* Experience
* Job Title

Review returned candidate results.

---

## Step 6: Submit a Candidate

Open a candidate profile.

Select:

Submit Candidate

Choose:

* Job
* Client
* Recruiter

Submit the profile.

---

## Step 7: Track Candidate Progress

Navigate to:

Submissions

Monitor:

* Status changes
* Comments
* Interview schedules
* Client feedback

---

# 6. Core Recruitment Workflow

The standard recruitment process follows this sequence:

Client Requirement
↓
Job Creation
↓
Recruiter Assignment
↓
Candidate Search
↓
Candidate Shortlisting
↓
Candidate Submission
↓
Client Review
↓
Interview Process
↓
Offer
↓
Onboarding

---

# 7. Candidate Search Process

The Search module supports multiple ATS providers.

Recruiters can search using:

### Keywords

Examples:

* Java Developer
* Data Engineer
* DevOps

### Skills

Examples:

* Python
* React
* AWS
* SQL

### Location Filters

Examples:

* State
* City
* ZIP Code

### Experience Filters

Examples:

* Total Experience
* Years in Skill
* Years in Title

### Compensation Filters

Examples:

* Salary Range
* Contract Type
* Employment Type

---

# 8. Candidate Migration

Candidate migration allows external ATS profiles to be saved internally.

Benefits:

* Reduces ATS credit usage
* Avoids duplicate profile retrieval
* Improves recruiter productivity

Migration Process:

1. Search candidate externally
2. Check internal existence
3. Fetch profile
4. Save internally
5. Create ATS mapping
6. Track migration history

---

# 9. Submission Lifecycle

A candidate submission can move through the following statuses:

1. Waiting for Evaluation
2. Rejected Internally
3. Client Submitted
4. Candidate Received
5. Candidate Reviewed
6. Feedback Pending
7. Interview Scheduled
8. Interview Feedback Pending
9. Candidate Selected
10. Offer Requested
11. Offer Extended
12. Offer Accepted
13. Offer Rejected
14. Screening Pending
15. Screening Completed
16. Screening Rejected
17. Onboarding Pending
18. Onboarding Completed
19. Onboarding Rejected

---

# 10. Reporting and Insights

The Insights module provides:

* Recruiter performance
* Team activity
* Submission statistics
* Interview metrics
* Search utilization
* Placement tracking

Managers should review these dashboards regularly.

---

# 11. Local Development Setup

## Backend Setup

```bash
cd backend
npm install
```

Configure:

```env
DATABASE_URL=
JWT_SECRET=
```

Run:

```bash
npm run db:generate
npm run db:migrate
npm run dev
```

Backend URL:

```text
http://localhost:3000/api
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:

```text
http://localhost:5000
```

---

# 12. Useful Commands

## Backend

```bash
npm run dev
npm run build
npm test
npm run typecheck
```

## Frontend

```bash
npm run dev
npm run build
npm run preview
```

---

# 13. Common Beginner Tasks

### Recruiter

* Search candidates
* Review resumes
* Submit candidates
* Update statuses

### Manager

* Create jobs
* Assign recruiters
* Review submissions
* Track team performance

### Admin

* Create users
* Assign roles
* Configure ATS accounts
* Manage permissions

---

# 14. Known Limitations

Current areas still under development include:

* Internal candidate search enhancements
* Candidate migration improvements
* Skill synchronization
* Advanced ATS extraction
* HR onboarding workflows
* Recruitment automation features

---

# 15. Success Checklist

You are ready to use the system when you can:

✅ Login successfully

✅ Find a client

✅ Open a job

✅ Search candidates

✅ Open a candidate profile

✅ Submit a candidate

✅ Track submission progress

✅ Review dashboards

✅ Understand the recruitment workflow

---

# Conclusion

Yochana CRM provides a complete recruitment lifecycle management platform. Start by understanding Clients, Jobs, Candidates, and Submissions, then gradually explore ATS integrations, migration, reporting, and administration features.
