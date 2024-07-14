Here is the markdown (md) format for your content:

```markdown
# Class Diagram

![Class Diagram](path_to_class_diagram_image)

# System End Points

## Recruiter

### addCategory
**URL:** `127.0.0.1:8000/api/recruiter/category`  
**Method:** `POST`  
**Body:**
```json
{
    "name": "backend"
}
```

**Response Success (Created 201):**
```json
{
    "id": 2,
    "name": "frontend"
}
```

**Response Failed (Bad Request 400):**
```json
{
    "name": [
        "category with this name already exists."
    ]
}
```

**Response Failed (Bad Request 400):**
```json
{
    "name": [
        "This field is required."
    ]
}
```

### getCategories
**URL:** `127.0.0.1:8000/api/recruiter/category`  
**Method:** `GET`  
**Body:** None

**Response Success (OK 200):**
```json
[
    {
        "id": 1,
        "name": "backend"
    }
]
```

### addRecruiter
**URL:** `127.0.0.1:8000/api/recruiter/`  
**Method:** `POST`  
**Body:**
```json
{
    "user": {
        "username": "admin2",
        "email": "admin2@gmail.com"
    },
    "date_of_birth": "1955-04-13"
}
```

**Response Failed (Bad Request 400):**
```json
{
    "username": [
        "A user with that username already exists."
    ]
}
```

**Response Success (Created 201):**
```json
{
    "id": 2,
    "date_of_birth": "1955-04-13"
}
```

### postJob
**URL:** `127.0.0.1:8000/api/recruiter/job`  
**Method:** `POST`  
**Body:**
```json
{
    "recruiter": 1,
    "category": 1,
    "name": "backend",
    "description": "LK",
    "candidates_number": 2,
    "is_application": true,
    "application": [
        "Hello There",
        "Second Application"
    ]
}
```

**Response Success (Created 201):**
```json
{
    "id": 1,
    "recruiter": 1,
    "category": 1,
    "name": "backend",
    "description": "LK",
    "candidates_number": 2,
    "application": 1,
    "active": false
}
```

**Response Failed (Bad Request 400):**
```json
{
    "application": [
        "This field is required."
    ]
}
```

**Response Failed (Not Found 404):**
```json
{
    "detail": "there is no applications"
}
```

### showJobs
**URL:** `127.0.0.1:8000/api/recruiter/jobs`  
**Method:** `GET`  
**Body:**
```json
{
    "recruiter_id": 1
}
```

**Response Success (OK 200):**
```json
[
    {
        "id": 1,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": 1,
        "active": false
    },
    {
        "id": 2,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": null,
        "active": true
    },
    {
        "id": 3,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": null,
        "active": true
    },
    {
        "id": 4,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": 14,
        "active": true
    },
    {
        "id": 5,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": null,
        "active": true
    },
    {
        "id": 6,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": 15,
        "active": true
    }
]
```

### showAllRecruiters
**URL:** `127.0.0.1:8000/api/recruiter/`  
**Method:** `GET`  
**Body:** None

**Response Success (OK 200):**
```json
[
    {
        "id": 1,
        "date_of_birth": "1955-04-13"
    },
    {
        "id": 2,
        "date_of_birth": "1955-04-13"
    }
]
```

### showApplicantsForJob
**URL:** `127.0.0.1:8000/api/recruiter/job/1/applicant`  
**Method:** `GET`  
**Body:** None

**Response Failed (Not Found 404):**
```json
{
    "detail": "No JobPost matches the given query."
}
```

**Response Success (OK 200):**
```json
[
    {
        "id": 1,
        "date_of_birth": "1955-04-13"
    }
]
```

### scheduleInterview
**URL:** `127.0.0.1:8000/api/recruiter/interview/schedule/1`  
**Method:** `POST`  
**Body:**
```json
{
    "recruiter_id": 1,
    "date": "2025-01-01"
}
```

**Response Success (Created 201):**
```json
{
    "applied": 1,
    "date": "2025-01-01T00:00:00Z",
    "attended": false,
    "cancelled": false
}
```

**Response Failed (Bad Request 400):**
```json
{
    "message": [
        "Interview already scheduled for this applicant"
    ]
}
```

### updateScheduledInterview
**URL:** `127.0.0.1:8000/api/recruiter/interview/schedule/1`  
**Method:** `PATCH`  
**Body:**
```json
{
    "recruiter_id": 1,
    "date": "2025-01-02 00:04:00"
}
```

**Response Success Canceled (OK 200):**
```json
{
    "message": [
        "Interview cancelled successfully"
    ],
    "cancelled": false
}
```

**Response Failed (Bad Request 400):**
```json
{
    "message": [
        "Interview already scheduled for this date"
    ]
}
```

**Response Success Date (OK 200):**
```json
{
    "message": [
        "Interview scheduled successfully to 2025-01-02 00:04:00+00:00"
    ],
    "date": "2025-01-02T00:04:00Z"
}
```

### updateApplicantStats
**URL:** `127.0.0.1:8000/api/recruiter/job/applied/1/applicant`  
**Method:** `PATCH`  
**Body:**
```json
{
    "approved": false
}
```

**Response Success (OK 200):**
```json
{
    "approved": false,
    "message": "stats updated successfully to False"
}
```

**Response Failed (Bad Request 400):**
```json
{
    "approved": [
        "This field is required."
    ]
}
```

### showJobInterviews
**URL:** `127.0.0.1:8000/api/recruiter/job/1/interviews`  
**Method:** `GET`  
**Body:**
```json
{
    "recruiter_id": 1
}
```

### showAllInterviews
**URL:** `127.0.0.1:8000/api/recruiter/interview`  
**Method:** `GET`  
**Body:**
```json
{
    "recruiter_id": 1
}
```

### Register
**URL:** `127.0.0.1:8000/api/recruiter/register/`  
**Method:** `POST`  
**Body:**
```json
{
    "username": "kall",
    "email": "kall@gmail.com",
    "password": "12345678",
    "userprofile": {
        "user_address": "non",
        "user_role": "recruiter",
        "user_dob": "1955-04-13"
    }
}
```

**Response token (Created 201):**
```json
```json
{
    "token": "afdf6710a01bcf96c0dcd16879a037c09f311cda",
    "user_id": 3,
    "username": "kall"
}
```

## Applicant

### createApplicant
**URL:** `127.0.0.1:8000/api/applicant/`  
**Method:** `POST`  
**Body:**
```json
{
    "user": {
        "username": "user",
        "email": "user@gmail.com"
    },
    "date_of_birth": "1955-04-13"
}
```

**Response Failed (Bad Request 400):**
```json
{
    "username": [
        "A user with that username already exists."
    ]
}
```

**Response Success (Created 201):**
```json
{
    "id": 2,
    "date_of_birth": "1955-04-13"
}
```

### applyJob
**URL:** `127.0.0.1:8000/api/applicant/job/1`  
**Method:** `POST`  
**Body:**
```json
{
    "user_id": 1,
    "application": {
        "1": "No",
        "2": "Yes"
    }
}
```

**Response Success (Created 201):**
```json
{
    "message": "Applied successfully"
}
```

**Response Failed (Bad Request 400):**
```json
{
    "message": "You have already applied for this job"
}
```

### showApplicants
**URL:** `127.0.0.1:8000/api/applicant/`  
**Method:** `GET`  
**Body:** None

**Response Success (OK 200):**
```json
[
    {
        "id": 1,
        "date_of_birth": "1955-04-13"
    }
]
```

### showJobs
**URL:** `127.0.0.1:8000/api/applicant/job`  
**Method:** `GET`  
**Body:**
```json
{
    "user_id": 1
}
```

**Response Success (OK 200):**
```json
[
    {
        "id": 1,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": 1,
        "active": false
    },
    {
        "id": 2,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": null,
        "active": true
    },
    {
        "id": 3,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": null,
        "active": true
    },
    {
        "id": 4,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": 14,
        "active": true
    },
    {
        "id": 5,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": null,
        "active": true
    },
    {
        "id": 6,
        "recruiter": 1,
        "category": 1,
        "name": "backend",
        "description": "LK",
        "candidates_number": 2,
        "application": 15,
        "active": true
    }
]
```

### showAppliedJobs
**URL:** `127.0.0.1:8000/api/applicant/job/applied`  
**Method:** `GET`  
**Body:**
```json
{
    "user_id": 1
}
```

### Register
**URL:** `127.0.0.1:8000/api/applicant/create`  
**Method:** `POST`  
**Body:**
```json
{
    "user": {
        "username": "Ahmed_Tarek_Radwan22",
        "email": "tara2664@gmail.com",
        "password": "ahmed123"
    },
    "date_of_birth": "1990-01-01"
}
```
```
