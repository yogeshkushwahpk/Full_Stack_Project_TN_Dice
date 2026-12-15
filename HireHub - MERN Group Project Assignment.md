# HireHub - Job Portal and Application Tracking System

MERN Stack Group Project Assignment

| Item | Details |
| --- | --- |
| Project type | Full Stack Web Application (MERN) |
| Category | Recruitment / HR-Tech |
| Team size | 3 to 4 students |
| Duration | 4 weeks |
| Difficulty | Intermediate |
| Core scope | Only topics taught in class |
| Advanced features | Optional bonus. AI and research are allowed |

## 1. Project Overview

Rohan is a final-year student. He applies to 30 companies through email and WhatsApp. After two weeks he cannot remember which company replied, which one rejected him, and which resume version he sent where.

On the other side, Priya is a recruiter at a small company. She receives 200 resumes in her inbox for one opening. She cannot filter them, cannot track who is shortlisted, and cannot tell candidates their status.

Your task is to build **HireHub**, a job portal that solves both problems. Recruiters post jobs and manage applicants. Candidates search jobs, apply with a resume and track every application. An admin keeps the platform clean.

Your goal is not just to finish a website. Your goal is to build a product that you can confidently demo in a placement interview and put on your resume.

## 2. Problems Your Application Must Solve

- Candidates cannot find relevant jobs quickly.
- Candidates do not know the status of their applications.
- Recruiters receive resumes in an unorganised way.
- Recruiters cannot track applicants stage by stage.
- Fake or unverified companies can post jobs.
- Resumes and company logos are scattered and not stored properly.

## 3. Scope Rule (Please Read)

**Core requirements** (sections 4 to 9) use only what we have already covered in class:

- Route parameters, query parameters, pagination, sorting and search APIs
- MVC folder structure, middleware and error handling
- Authentication with bcrypt and JWT, role-based access
- Request validation
- File uploading with Multer and Cloudinary
- React with React Router, Axios and Context API

Core features are **mandatory**. No marks are given for bonus features if the core is incomplete.

**Advanced features** (section 15) are optional. You are free to use AI tools and do your own research to build them. This is where you can make your project stand out.

## 4. User Roles and Permissions

The application has three roles.

| Feature | Candidate | Recruiter | Admin |
| --- | --- | --- | --- |
| Register and login | Yes | Yes | Login only (created by seed script) |
| Browse and search jobs | Yes | Yes | Yes |
| Update own profile, avatar | Yes | Yes | Yes |
| Upload resume (PDF) | Yes | No | No |
| Apply to jobs, withdraw application | Yes | No | No |
| Save jobs | Yes | No | No |
| Create and edit own company | No | Yes | No |
| Post, edit, close, delete own jobs | No | Yes | No |
| View applicants of own jobs, change status | No | Yes | No |
| Verify companies | No | No | Yes |
| Block or unblock users, delete users | No | No | Yes |
| Delete any job | No | No | Yes |
| View platform statistics | No | No | Yes |

A user can choose Candidate or Recruiter at registration. The Admin role must never be selectable from the registration form or API body.

## 5. Functional Requirements (Modules)

### Module 1: Authentication and Authorization

- Register with name, email, password and role (candidate or recruiter).
- Login and receive a JWT. Get current user. Change password.
- Passwords hashed with bcrypt. Password must never appear in any response.
- `protect` middleware for login check and `authorize(...roles)` middleware for role check.
- Blocked users must not be able to login or use an old token.
- Rate limiting on login and register routes.
- Frontend: protected routes, role-based routes, auth persists after page refresh, auto logout on expired token.

### Module 2: Profile and File Uploads

- Update name, phone, location and bio.
- Candidate profile also has: headline, skills (list), experience level, education and resume.
- Upload and remove profile photo (image, Cloudinary).
- Candidate can upload and replace a resume (PDF only, max 5 MB, Cloudinary).
- When a file is replaced or removed, the old file must be deleted from Cloudinary.

### Module 3: Company Management

- A recruiter can create **one** company: name, description, industry, website, location, company size and logo.
- Recruiter can edit own company and change the logo.
- Public company listing with search by name and pagination.
- Public company page showing its open jobs.
- A new company is **unverified** by default until the admin verifies it.

### Module 4: Job Management (Recruiter)

A job has: title, description, location, job type (Full-time, Part-time, Internship, Contract), work mode (On-site, Remote, Hybrid), experience level (Fresher, 1-3 years, 3-5 years, 5+ years), minimum and maximum salary, skills required, number of openings, application deadline and status (Open or Closed).

- Recruiter can create, edit, close or reopen and delete own jobs.
- Recruiter has a My Jobs page with status filter and pagination.
- Recruiter can only manage jobs of their own company.

### Module 5: Job Search and Discovery (Public)

The job listing API must support all of these together:

| Query param | Purpose |
| --- | --- |
| `q` | Search in title, skills and company name |
| `location` | Filter by location |
| `jobType` | Full-time, Part-time, Internship, Contract |
| `workMode` | On-site, Remote, Hybrid |
| `experience` | Experience level |
| `minSalary` | Jobs paying at least this amount |
| `sort` | latest, oldest, salary\_high, salary\_low, deadline |
| `page`, `limit` | Pagination (limit capped at 50) |

Standard response format for every list API:

```json
{
  "success": true,
  "data": [],
  "pagination": { "page": 1, "limit": 10, "total": 42, "totalPages": 5, "hasNext": true, "hasPrev": false }
}
```

Public listing shows only jobs that are Open, not past deadline, and belong to a verified company.

### Module 6: Application Management

**Candidate side**

- Apply to a job with an optional cover letter. The resume is taken from the profile, or the candidate uploads a new PDF at the time of applying.
- View My Applications with status filter, sorting and pagination.
- Withdraw an application, only while its status is still Applied.

**Recruiter side**

- View all applicants of a job with status filter, search by candidate name and pagination.
- Open an applicant to see profile, skills, cover letter and resume link.
- Update application status and add a private note.

**Application status flow**

`Applied` -> `Shortlisted` -> `Interview` -> `Selected` or `Rejected`

A recruiter can also move Applied or Shortlisted or Interview directly to Rejected. Once an application is Selected or Rejected, its status cannot be changed. Every change must be stored in a status history (status, date, changed by) so the candidate can see a timeline.

### Module 7: Saved Jobs

- Candidate can save and unsave a job.
- Saved Jobs page with pagination.
- If a saved job is deleted by the recruiter, it must not break the page.

### Module 8: Dashboards

All numbers must come from real database records. Hardcoded statistics will lose marks.

- **Candidate dashboard:** total applications, shortlisted, interviews, selected, rejected, saved jobs count and the 5 latest applications.
- **Recruiter dashboard:** total jobs, open jobs, total applicants, applicants count by status, 5 latest applicants and jobs closing within 7 days.

### Module 9: Admin Panel

- Platform statistics: total users, candidates, recruiters, companies, jobs and applications.
- User management: list with search, role filter and pagination. Block, unblock and delete users.
- Company management: list with verified or unverified filter. Verify a company.
- Job management: list all jobs and delete any job.
- Deleting a user, company or job must also clean up related records and Cloudinary files.

### Module 10: Quality and Security (applies to all modules)

- Request validation on every POST and PUT or PATCH route (express-validator, Joi or Zod).
- Centralised error handler. Correct HTTP status codes (400, 401, 403, 404, 409, 500).
- Invalid ObjectId and duplicate key errors must return a clean message, not a crash.
- Helmet, CORS configured for your frontend URL, and secrets only in `.env`.
- Frontend must show loading state, empty state, error message and success message on every page.
- Confirmation dialog before any delete or withdraw action.

## 6. Mandatory Business Rules

These are the heart of the project. Your viva will focus on them.

| No. | Rule |
| --- | --- |
| BR1 | A candidate cannot apply to the same job twice. Enforce it with a unique compound index on (job, candidate) and also handle the error in the controller. |
| BR2 | A candidate cannot apply to a job that is Closed, past its deadline, or belongs to an unverified company. |
| BR3 | A candidate cannot apply without a resume. |
| BR4 | A recruiter can only edit or delete their own jobs and only see applicants of their own jobs. Another recruiter must get 403. |
| BR5 | A recruiter cannot apply to jobs. A candidate cannot create jobs or companies. |
| BR6 | One recruiter can create only one company. |
| BR7 | Application status can only move forward as described in Module 6. Selected and Rejected are final. |
| BR8 | A candidate can withdraw only while status is Applied. Withdrawing removes the application and its uploaded resume from Cloudinary. |
| BR9 | Salary minimum must not be greater than salary maximum. Deadline must be a future date when creating a job. |
| BR10 | Jobs of unverified companies must not appear in public search. |
| BR11 | A blocked user cannot login and cannot use an existing token. |
| BR12 | Deleting a job deletes its applications, their Cloudinary resumes and removes the job from all saved lists. No orphan data. |
| BR13 | A candidate can see only their own applications. No user can see another user's private data. |

## 7. API Requirements

You must build **at least 40 routes**. The table below lists 42 routes you should aim for. You may rename routes, but keep them RESTful and consistent.

| No. | Method | Route | Access |
| --- | --- | --- | --- |
|  | **Auth and Users** |  |  |
| 1 | POST | `/api/auth/register` | Public |
| 2 | POST | `/api/auth/login` | Public |
| 3 | GET | `/api/auth/me` | Logged in |
| 4 | PUT | `/api/auth/change-password` | Logged in |
| 5 | PUT | `/api/users/profile` | Logged in |
| 6 | PUT | `/api/users/avatar` | Logged in |
| 7 | DELETE | `/api/users/avatar` | Logged in |
| 8 | PUT | `/api/users/resume` | Candidate |
| 9 | DELETE | `/api/users/resume` | Candidate |
|  | **Companies** |  |  |
| 10 | POST | `/api/companies` | Recruiter |
| 11 | GET | `/api/companies` | Public |
| 12 | GET | `/api/companies/:id` | Public |
| 13 | PUT | `/api/companies/:id` | Recruiter (owner) |
| 14 | PUT | `/api/companies/:id/logo` | Recruiter (owner) |
| 15 | GET | `/api/companies/:id/jobs` | Public |
|  | **Jobs and Saved Jobs** |  |  |
| 16 | GET | `/api/jobs` | Public |
| 17 | GET | `/api/jobs/my` | Recruiter |
| 18 | GET | `/api/jobs/saved` | Candidate |
| 19 | GET | `/api/jobs/:id` | Public |
| 20 | POST | `/api/jobs` | Recruiter |
| 21 | PUT | `/api/jobs/:id` | Recruiter (owner) |
| 22 | PATCH | `/api/jobs/:id/status` | Recruiter (owner) |
| 23 | DELETE | `/api/jobs/:id` | Recruiter (owner) |
| 24 | POST | `/api/jobs/:id/save` | Candidate |
| 25 | DELETE | `/api/jobs/:id/save` | Candidate |
|  | **Applications** |  |  |
| 26 | POST | `/api/jobs/:jobId/apply` | Candidate |
| 27 | GET | `/api/applications/my` | Candidate |
| 28 | GET | `/api/applications/:id` | Candidate (own) or Recruiter (own job) |
| 29 | DELETE | `/api/applications/:id` | Candidate (own, Applied only) |
| 30 | GET | `/api/jobs/:jobId/applications` | Recruiter (owner) |
| 31 | PATCH | `/api/applications/:id/status` | Recruiter (owner) |
| 32 | PATCH | `/api/applications/:id/note` | Recruiter (owner) |
|  | **Dashboards** |  |  |
| 33 | GET | `/api/dashboard/candidate` | Candidate |
| 34 | GET | `/api/dashboard/recruiter` | Recruiter |
|  | **Admin** |  |  |
| 35 | GET | `/api/admin/stats` | Admin |
| 36 | GET | `/api/admin/users` | Admin |
| 37 | PATCH | `/api/admin/users/:id/status` | Admin |
| 38 | DELETE | `/api/admin/users/:id` | Admin |
| 39 | GET | `/api/admin/companies` | Admin |
| 40 | PATCH | `/api/admin/companies/:id/verify` | Admin |
| 41 | GET | `/api/admin/jobs` | Admin |
| 42 | DELETE | `/api/admin/jobs/:id` | Admin |

Hint: write static routes like `/jobs/my` and `/jobs/saved` before `/jobs/:id`.

## 8. Suggested Database Collections

Design your own schema. These are the minimum collections and key fields.

| Collection | Key fields |
| --- | --- |
| User | name, email (unique), password, role, isBlocked, phone, location, bio, avatar {url, publicId}, headline, skills\[\], experienceLevel, education, resume {url, publicId, originalName} |
| Company | name, description, industry, website, location, size, logo {url, publicId}, owner (User), isVerified |
| Job | title, description, location, jobType, workMode, experienceLevel, salaryMin, salaryMax, skills\[\], openings, deadline, status, company (Company), postedBy (User) |
| Application | job (Job), candidate (User), resume {url, publicId}, coverLetter, status, statusHistory\[{status, changedAt, changedBy}\], recruiterNote |
| SavedJob | user (User), job (Job). Alternative: store a savedJobs array inside User |

Required indexes: unique (job, candidate) on Application, unique email on User, unique owner on Company.

Recommended folder structure:

```
hirehub/
  server/  config, models, controllers, routes, middleware, validators, utils, app.js, server.js, seed.js
  client/  src/api, context, components, pages, routes
```

## 9. Required Screens

| Area | Screens |
| --- | --- |
| Public | Home with job search and filters, Job details, Company listing, Company page, Login, Register, 404 page |
| Candidate | Dashboard, Profile (photo, skills, resume), My Applications with status timeline, Saved Jobs |
| Recruiter | Dashboard, Company profile (create and edit with logo), Post Job, Edit Job, My Jobs, Applicants list of a job, Applicant detail with status change |
| Admin | Dashboard, Manage Users, Manage Companies, Manage Jobs |

Design expectations: responsive layout, navbar or sidebar that changes by role, filter sidebar with pagination on the job search page, status badges with colours, and consistent form validation messages.

## 10. Technical Requirements

| Layer | Requirement |
| --- | --- |
| Frontend | React, React Router, Axios, Context API, Tailwind CSS or Bootstrap |
| Backend | Node.js, Express, REST APIs, MVC structure, middleware |
| Database | MongoDB with Mongoose |
| Auth | bcrypt and JWT |
| Files | Multer and Cloudinary. Resumes only PDF, images only JPG, PNG or WEBP |
| Validation | express-validator, Joi or Zod |
| Tools | Git and GitHub, Postman, `.env` files with `.env.example` |
| Deployment | Frontend on Vercel or Netlify. Backend on Render or Railway. Database on MongoDB Atlas |

You must also provide a **seed script** that creates 1 admin, 2 recruiters with verified companies, 3 candidates and at least 15 sample jobs. Put the test login details in your README so the evaluator can log in immediately.

## 11. Group Work Rules

Every member must build a **vertical slice** (backend and frontend of their modules). Do not split the team into only frontend and only backend people. Interviewers ask each person about the full flow of what they built.

Suggested split for a team of 4:

| Member | Modules |
| --- | --- |
| Member 1 | Authentication, user profile, uploads, admin user management |
| Member 2 | Company management, company verification, admin company and job management |
| Member 3 | Job management, job search and filters, saved jobs |
| Member 4 | Applications, status workflow, dashboards |

For a team of 3, merge Member 1 and Member 2 work as agreed with the instructor.

Git rules:

- The `main` branch is protected. Nobody pushes directly to it.
- One branch per feature, for example `feature/job-search`.
- Every merge happens through a Pull Request reviewed by at least one teammate.
- Meaningful commit messages. Minimum 15 commits per member.
- Contribution is checked from GitHub history and Pull Requests.

One member should own the shared pieces first (project setup, error handler, auth middleware, axios setup) and finish them in the first 3 days so that everyone can build on them.

## 12. Development Plan

| Week | Goal |
| --- | --- |
| Week 1 | Team and role split, wireframes, database schema, GitHub repo, backend skeleton, authentication, protected routes in React |
| Week 2 | Company and job modules, search with filters and pagination, Cloudinary uploads, job pages in React |
| Week 3 | Applications and status workflow, saved jobs, dashboards, admin panel, frontend integration |
| Week 4 | Validation, error handling, business rule testing, Postman collection, deployment, README, demo video |

## 13. Submission Checklist

- GitHub repository link with clean commit history and Pull Requests.
- Live frontend link and live backend link.
- README with project description, tech stack, setup steps, environment variables list, test accounts and screenshots.
- Postman collection with all routes, including negative tests (401, 403, 404, 409).
- Database schema or ER diagram.
- Demo video of 3 to 5 minutes showing all three roles.
- Team presentation and individual viva.
- AI usage declaration (see section 15).

## 14. Evaluation (100 Marks)

| Area | Marks |
| --- | --- |
| UI/UX design and responsiveness | 10 |
| React development (components, routing, context, state) | 15 |
| Backend and API development | 15 |
| Database design and relationships | 10 |
| Authentication, authorization and security | 10 |
| Business rules (BR1 to BR13) | 15 |
| Cloudinary and file handling | 5 |
| Git workflow and teamwork | 5 |
| API testing and deployment | 5 |
| Presentation and viva | 10 |
| **Total** | **100** |

**Bonus:** up to 10 extra marks for advanced features, only if the core is complete.

**Individual marks:** the team score is adjusted for each member based on viva and GitHub contribution. A member who cannot explain their own modules will lose marks even if the team project is excellent.

## 15. Advanced Features (Optional, AI and Research Allowed)

The core project is complete without these. If you finish early and want a project that stands out, pick one or two and do them well rather than adding many half-done features.

**Ideas**

- AI resume and job match score using an LLM API (Gemini, OpenAI or others)
- AI job description generator for recruiters
- Email notifications on application status change (Nodemailer)
- Real-time notifications with Socket.IO
- Kanban board for applicants with drag and drop
- Refresh tokens with httpOnly cookies
- Google login (OAuth)
- Analytics charts using MongoDB aggregation and Recharts
- Interview scheduling with calendar slots
- Saved search with job alerts
- Swagger API documentation
- Automated tests with Jest and Supertest
- Docker setup and CI/CD with GitHub Actions
- Caching with Redis

**Rules for using AI and research**

- You are free to use ChatGPT, Claude, Gemini, Copilot or any other tool, for the core as well as the advanced features.
- You must understand every line you submit. In the viva you may be asked to explain or modify any part of your code live.
- AI makes mistakes. Test everything. Check that every package it suggests really exists.
- Never paste your `.env` secrets, API keys or database password into any AI tool.
- Add an **AI Usage Declaration** in your README: which feature, which tool, what you asked, and what you changed or fixed yourself.
- Every advanced feature must be documented in the README with a short explanation of how it works.

## 16. How to Show This Project on Your Resume

Add the live link, GitHub link and demo video link. Write only what you really built, and be ready to explain it. Replace the numbers in brackets with your real numbers.

**Sample resume entry**

HireHub - Job Portal and Application Tracking System | MERN Stack | Live | GitHub

- Built a role-based job portal (Candidate, Recruiter, Admin) with React, Node.js, Express and MongoDB, exposing \[42\]+ REST APIs secured with JWT authentication and role-based authorization.
- Implemented server-side search, filtering, sorting and pagination for job listings using MongoDB query operators and query parameters.
- Designed an application tracking workflow (Applied to Selected) with status history and duplicate-application prevention using a unique compound index.
- Integrated Cloudinary for resume (PDF), profile photo and company logo uploads, including automatic cleanup of replaced and orphaned files.
- Deployed frontend on \[Vercel\] and backend on \[Render\]; documented and tested APIs with Postman; collaborated in a team of \[4\] using GitHub feature branches and pull requests.

Interview tip: be ready to answer why you used a compound index, how your JWT middleware works, how you stopped a recruiter from seeing another recruiter's applicants, and what you would improve next.

## 17. Final Words

A recruiter should be able to post a job in two minutes. A candidate should be able to find that job, apply, and know exactly where their application stands. If your project does this smoothly, with clean code and clear business rules, it is already stronger than most college projects.

Build it. Test it. Deploy it. Be proud to show it.
