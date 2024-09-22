# Overview: 
- UserFlow
- Pages
- Components
- Features
- Design pattern

---

# 1. **User Flow**

![Untitled-2024-09-16-2236](https://github.com/user-attachments/assets/26c09537-33e6-4fab-a218-b2ec407d6685)

---

# 2. **Pages**

## Key Pages Users Will Interact With:

- **Landing Page**: 
  - Overview of available actions and features, serving as the central hub for navigation.

- **Sign-up and Sign-in Pages**: 
  - **Sign-up Page (For Applicant)**:
    1. User name
    2. Email
    3. Password
    4. Job Title
    5. Sign-up options: 
       - **LinkedIn** (preferred): This option highlights the benefits of connecting via LinkedIn.
       - **Google** (optional)

  - **Sign-up Page (For Recruiter)**:
    1. User name
    2. Company name
    3. Business Email
    4. Mobile number
    3. Password
    4. Sign-up options: 
       - **LinkedIn** 
       - **Google**

  - **Sign-in Page**: 
    - Fields for email and password.
    - Sign-in options: 
       - **LinkedIn**
       - **Google**

- **Explore Jobs Page**: 
  - Features search filters, job listings, and pagination details.
  - Displays recommended jobs tailored to user preferences.

- **Profile Page**: 
  - Overview of profile details with options to edit personal information.
  - Option to sign in using LinkedIn, allowing automatic data filling (if not already signed in with LinkedIn).
  - Alerts for updated data, suggesting updates for each input field as needed.

- **Job History Page**: 
  - Displays application statuses and related actions.
  - Each application includes:
    - Job title
    - Company name
    - Application status (Pending, Scheduled, Approved, Denied)
    - Short Report (For details Page we can set the full report)

---

# 3. **Components**
   Break down the individual components that make up the key pages:

   - **Job Card Component**: 
     - Displays job summary including title, company, and salary.
   
   - **Filter Component**: 
     - Allows users to filter job listings based on criteria like location, type, and salary.
   
   - **Profile Component**: 
     - Displays personal information and job recommendations.
   
   - **Application Status Component**: 
     - Shows the status of job applications (Approved, Pending, Denied).

---

# 4. **Features**
   Highlight the key features:

   - **Authentication**: 
     - Sign-up, sign-in, and session management.
   
   - **Job Browsing**: 
     - Search and filter jobs, view details, and apply.
   
   - **Application Tracking**: 
     - View application history and statuses.
   
   - **Profile Management**: 
     - Update personal information and view job recommendations.

---

# 5. **Endpoints**
   Define the back-end API endpoints:

   - **POST** `/auth/signup`: 
     - User registration.
   
   - **POST** `/auth/login`: 
     - User authentication.
   
   - **GET** `/jobs`: 
     - Fetch jobs with optional filters (e.g., location, salary).
   
   - **POST** `/jobs/apply`: 
     - Apply to a job.
   
   - **GET** `/user/applications`: 
     - Get the list of applications and their statuses.
   
   - **PATCH** `/user/profile`: 
     - Update profile information.

---

# 6. **Design Patterns**
   - **Authentication & Authorization**: 
     - Explain token-based authentication, role-based access control, etc.
   
   - **Model-View-Controller (MVC)**: 
     - Describe how the frontend (React) interacts with the backend (Go/Rust) services and database models.
   
   - **Error Handling**: 
     - Centralized error handling pattern in both frontend and backend.
