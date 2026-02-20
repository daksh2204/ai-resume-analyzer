# Design Document: AI Resume Reviewer & Job Match Platform

## Overview

The AI Resume Reviewer & Job Match Platform is a full-stack web application that leverages AI to provide resume feedback and job matching analysis. The system follows a three-tier architecture with a React frontend, Flask REST API backend, and PostgreSQL database. The platform uses JWT authentication for security and integrates with OpenAI API (with mock fallback) for AI-powered analysis.

The application enables users to:
- Register and authenticate securely
- Submit resumes for AI-powered feedback including scores, missing skills, and improvement suggestions
- Compare resumes against job descriptions to get match scores and identify gaps
- View historical analysis results through a personalized dashboard

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (React)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Login   │  │Dashboard │  │  Resume  │  │   Job    │   │
│  │ Register │  │          │  │  Review  │  │  Match   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                         │                                    │
│                    AuthContext                               │
└─────────────────────────┼───────────────────────────────────┘
                          │ HTTP/JSON (JWT)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend (Flask REST API)                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                    Routes Layer                       │  │
│  │  /api/auth/*  /api/resume/*  /api/job/*             │  │
│  └────────────────────┬─────────────────────────────────┘  │
│                       │                                      │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │                 Services Layer                        │  │
│  │  AuthService  │  ResumeService  │  JobMatchService   │  │
│  └────────────────────┬─────────────────────────────────┘  │
│                       │                                      │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │              AI Service & Models                      │  │
│  │  AIService (OpenAI/Mock)  │  SQLAlchemy Models       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────┼───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  PostgreSQL Database                         │
│     User  │  ResumeReview  │  JobMatch                      │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- React 18+ with Vite for fast development
- Axios for HTTP requests
- React Router for navigation
- Context API for state management

**Backend:**
- Python 3.9+
- Flask for REST API
- Flask-SQLAlchemy for ORM
- Flask-JWT-Extended for authentication
- Flask-CORS for cross-origin requests
- Bcrypt for password hashing

**Database:**
- PostgreSQL 14+
- SQLAlchemy ORM

**AI Integration:**
- OpenAI API (GPT-3.5/4)
- Fallback mock service for development

## Components and Interfaces

### Backend Components

#### 1. Application Entry Point

**File:** `backend/run.py`
- Initializes Flask application
- Starts development server on port 5000

**File:** `backend/app/main.py`
- Creates Flask app instance
- Registers blueprints
- Configures extensions (CORS, JWT, SQLAlchemy)

#### 2. Configuration

**File:** `backend/app/config.py`
- Database connection string
- JWT secret key
- OpenAI API key
- Environment-specific settings

**File:** `backend/app/extensions.py`
- Initializes Flask extensions (db, jwt, bcrypt, cors)

#### 3. Models Layer

**File:** `backend/app/models/user.py`
```python
class User:
    id: Integer (Primary Key)
    name: String(100)
    email: String(120) (Unique, Indexed)
    password_hash: String(255)
    created_at: DateTime
```

**File:** `backend/app/models/resume_review.py`
```python
class ResumeReview:
    id: Integer (Primary Key)
    user_id: Integer (Foreign Key -> User.id)
    resume_text: Text
    ai_score: Integer (0-100)
    feedback_json: JSON
    created_at: DateTime
```

**File:** `backend/app/models/job_match.py`
```python
class JobMatch:
    id: Integer (Primary Key)
    user_id: Integer (Foreign Key -> User.id)
    resume_text: Text
    job_description: Text
    match_score: Integer (0-100)
    missing_keywords_json: JSON
    created_at: DateTime
```

#### 4. Routes Layer

**File:** `backend/app/routes/auth.py`
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Authenticate and return JWT

**File:** `backend/app/routes/resume.py`
- `POST /api/resume/review` - Submit resume for AI analysis (Protected)
- `GET /api/resume/history` - Get user's review history (Protected)

**File:** `backend/app/routes/job.py`
- `POST /api/job/match` - Submit resume and job description for matching (Protected)
- `GET /api/job/history` - Get user's match history (Protected)

#### 5. Services Layer

**File:** `backend/app/services/auth_service.py`
- `register_user(name, email, password)` - Create new user with hashed password
- `authenticate_user(email, password)` - Verify credentials and generate JWT
- `hash_password(password)` - Hash password using bcrypt
- `verify_password(password, hash)` - Verify password against hash

**File:** `backend/app/services/resume_service.py`
- `create_review(user_id, resume_text)` - Process resume and store review
- `get_user_reviews(user_id)` - Retrieve user's review history

**File:** `backend/app/services/job_match_service.py`
- `create_match(user_id, resume_text, job_description)` - Process match and store result
- `get_user_matches(user_id)` - Retrieve user's match history

**File:** `backend/app/services/ai_service.py`
- `analyze_resume(resume_text)` - Returns structured feedback
  - Output: `{score: int, missing_skills: list, improvements: list, better_bullets: list}`
- `match_job(resume_text, job_description)` - Returns match analysis
  - Output: `{match_score: int, missing_keywords: list, recommendations: list}`
- `_use_openai()` - Check if OpenAI API key is configured
- `_mock_analyze_resume(resume_text)` - Mock implementation for development
- `_mock_match_job(resume_text, job_description)` - Mock implementation for development

#### 6. Utilities

**File:** `backend/app/utils/validators.py`
- `validate_email(email)` - Email format validation
- `validate_password(password)` - Password strength validation
- `validate_resume_text(text)` - Resume text validation

**File:** `backend/app/utils/decorators.py`
- `@jwt_required()` - Decorator for protected routes

### Frontend Components

#### 1. Application Entry

**File:** `frontend/src/main.jsx`
- React app initialization
- Router setup

**File:** `frontend/src/App.jsx`
- Main app component
- Route definitions

#### 2. Context

**File:** `frontend/src/context/AuthContext.jsx`
- User authentication state
- Login/logout functions
- JWT token management
- Protected route logic

#### 3. API Layer

**File:** `frontend/src/api/axios.js`
- Axios instance with base URL
- Request interceptor for JWT token
- Response interceptor for error handling

#### 4. Pages

**File:** `frontend/src/pages/Login.jsx`
- Login form
- Email and password inputs
- Error display
- Redirect to dashboard on success

**File:** `frontend/src/pages/Register.jsx`
- Registration form
- Name, email, password inputs
- Validation and error display
- Redirect to login on success

**File:** `frontend/src/pages/Dashboard.jsx`
- Display resume review history cards
- Display job match history cards
- Navigation to review/match pages
- Summary statistics

**File:** `frontend/src/pages/ResumeReview.jsx`
- Textarea for resume input
- Submit button
- Loading state
- Display AI results (score, missing skills, improvements, better bullets)

**File:** `frontend/src/pages/JobMatch.jsx`
- Textarea for resume input
- Textarea for job description input
- Submit button
- Loading state
- Display match results (score, missing keywords, recommendations)

#### 5. Components

**File:** `frontend/src/components/Navbar.jsx`
- Navigation links
- Logout button
- User info display

**File:** `frontend/src/components/ProtectedRoute.jsx`
- Route wrapper for authenticated pages
- Redirect to login if not authenticated

**File:** `frontend/src/components/ReviewCard.jsx`
- Display single resume review summary
- Show score, date, preview

**File:** `frontend/src/components/MatchCard.jsx`
- Display single job match summary
- Show score, date, preview

## Data Models

### User Model

```
User {
  id: INTEGER PRIMARY KEY AUTO_INCREMENT
  name: VARCHAR(100) NOT NULL
  email: VARCHAR(120) UNIQUE NOT NULL
  password_hash: VARCHAR(255) NOT NULL
  created_at: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
}

Indexes:
  - PRIMARY KEY (id)
  - UNIQUE INDEX (email)
```

### ResumeReview Model

```
ResumeReview {
  id: INTEGER PRIMARY KEY AUTO_INCREMENT
  user_id: INTEGER NOT NULL FOREIGN KEY REFERENCES User(id)
  resume_text: TEXT NOT NULL
  ai_score: INTEGER NOT NULL CHECK (ai_score >= 0 AND ai_score <= 100)
  feedback_json: JSON NOT NULL
  created_at: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
}

Indexes:
  - PRIMARY KEY (id)
  - INDEX (user_id, created_at DESC)

feedback_json structure:
{
  "missing_skills": ["skill1", "skill2", ...],
  "improvements": ["suggestion1", "suggestion2", ...],
  "better_bullets": ["bullet1", "bullet2", ...]
}
```

### JobMatch Model

```
JobMatch {
  id: INTEGER PRIMARY KEY AUTO_INCREMENT
  user_id: INTEGER NOT NULL FOREIGN KEY REFERENCES User(id)
  resume_text: TEXT NOT NULL
  job_description: TEXT NOT NULL
  match_score: INTEGER NOT NULL CHECK (match_score >= 0 AND match_score <= 100)
  missing_keywords_json: JSON NOT NULL
  created_at: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
}

Indexes:
  - PRIMARY KEY (id)
  - INDEX (user_id, created_at DESC)

missing_keywords_json structure:
{
  "missing_keywords": ["keyword1", "keyword2", ...],
  "recommendations": ["rec1", "rec2", ...]
}
```

## API Specifications

### Authentication Endpoints

#### POST /api/auth/register

**Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Response (201):**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Error Response (400):**
```json
{
  "error": "Email already exists"
}
```

#### POST /api/auth/login

**Request:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Response (200):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Error Response (401):**
```json
{
  "error": "Invalid credentials"
}
```

### Resume Review Endpoints

#### POST /api/resume/review

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request:**
```json
{
  "resume_text": "Software Engineer with 5 years experience..."
}
```

**Response (200):**
```json
{
  "id": 1,
  "score": 78,
  "feedback": {
    "missing_skills": ["Docker", "Kubernetes"],
    "improvements": [
      "Add quantifiable achievements",
      "Include more technical keywords"
    ],
    "better_bullets": [
      "Led team of 5 engineers to deliver project 2 weeks ahead of schedule",
      "Improved system performance by 40% through optimization"
    ]
  },
  "created_at": "2026-02-18T10:30:00Z"
}
```

#### GET /api/resume/history

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "reviews": [
    {
      "id": 1,
      "score": 78,
      "created_at": "2026-02-18T10:30:00Z",
      "resume_preview": "Software Engineer with 5 years..."
    }
  ]
}
```

### Job Match Endpoints

#### POST /api/job/match

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request:**
```json
{
  "resume_text": "Software Engineer with 5 years experience...",
  "job_description": "Looking for Senior Software Engineer with Python..."
}
```

**Response (200):**
```json
{
  "id": 1,
  "match_score": 85,
  "missing_keywords": ["AWS", "Microservices"],
  "recommendations": [
    "Highlight cloud experience",
    "Add distributed systems projects"
  ],
  "created_at": "2026-02-18T10:30:00Z"
}
```

#### GET /api/job/history

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "matches": [
    {
      "id": 1,
      "match_score": 85,
      "created_at": "2026-02-18T10:30:00Z",
      "job_preview": "Looking for Senior Software Engineer..."
    }
  ]
}
```

## AI Service Implementation

### OpenAI Integration

The AI service uses OpenAI's GPT models to analyze resumes and match jobs. The implementation includes:

**Resume Analysis Prompt:**
```
Analyze the following resume and provide:
1. A score from 0-100 indicating overall quality
2. A list of missing skills that would strengthen the resume
3. Specific improvements the candidate should make
4. 3-5 rewritten bullet points that are more impactful

Resume:
{resume_text}

Return response as JSON with keys: score, missing_skills, improvements, better_bullets
```

**Job Matching Prompt:**
```
Compare this resume against the job description and provide:
1. A match score from 0-100
2. Keywords from the job description missing in the resume
3. Recommendations for improving the match

Resume:
{resume_text}

Job Description:
{job_description}

Return response as JSON with keys: match_score, missing_keywords, recommendations
```

### Mock Service

When OpenAI API key is not configured, the system uses a mock service that:
- Generates random scores between 60-90
- Returns predefined lists of common skills and improvements
- Provides generic but realistic feedback
- Maintains consistent response structure

This allows development and testing without API costs.


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: User Registration Creates Valid Accounts

*For any* valid registration data (name, email, password), creating a user account should result in a stored user record with a hashed password that is different from the original password.

**Validates: Requirements 1.1, 1.4, 12.4**

### Property 2: Invalid Registration Data Returns Errors

*For any* invalid registration data (missing fields, malformed email, weak password), the registration attempt should be rejected with appropriate validation error messages.

**Validates: Requirements 1.3**

### Property 3: Valid Authentication Returns JWT Token

*For any* registered user with correct credentials, authentication should return a valid JWT token that can be decoded to reveal the user's identity.

**Validates: Requirements 2.1, 12.1**

### Property 4: Protected Endpoints Require Authentication

*For any* protected API endpoint (excluding /api/auth/register and /api/auth/login), requests without a valid JWT token should be rejected with an authentication error.

**Validates: Requirements 2.3, 12.2**

### Property 5: Resume Analysis Returns Structured Feedback

*For any* valid resume text submitted for analysis, the AI service should return a response containing all required fields: score (0-100), missing_skills (array), improvements (array), and better_bullets (array).

**Validates: Requirements 3.2**

### Property 6: Resume Review Round-Trip Persistence

*For any* resume review created by a user, storing the review and then retrieving it should return a record with all original data intact (user_id, resume_text, ai_score, feedback_json, timestamp).

**Validates: Requirements 3.3**

### Property 7: Job Match Returns Structured Results

*For any* valid resume and job description submitted for matching, the AI service should return a response containing all required fields: match_score (0-100), missing_keywords (array), and recommendations (array).

**Validates: Requirements 4.2**

### Property 8: Job Match Round-Trip Persistence

*For any* job match created by a user, storing the match and then retrieving it should return a record with all original data intact (user_id, resume_text, job_description, match_score, missing_keywords_json, timestamp).

**Validates: Requirements 4.3**

### Property 9: User Data Isolation

*For any* two different users, each user should only be able to retrieve their own resume reviews and job matches, never seeing data belonging to the other user.

**Validates: Requirements 5.1, 5.4, 6.1, 6.4, 12.3**

### Property 10: History Ordered by Recency

*For any* user with multiple resume reviews or job matches, retrieving their history should return results ordered by creation date with the most recent items first.

**Validates: Requirements 5.2, 6.2**

### Property 11: AI Service Response Consistency

*For any* resume analysis or job match request, the response structure should be identical whether using the OpenAI API or the mock service, ensuring consistent behavior across configurations.

**Validates: Requirements 7.4**

### Property 12: Database Referential Integrity

*For any* user with associated resume reviews or job matches, the foreign key relationships should be maintained, ensuring that reviews and matches always reference valid users.

**Validates: Requirements 10.5**

## Error Handling

### Backend Error Handling

**Validation Errors (400 Bad Request):**
- Missing required fields in requests
- Invalid email format
- Weak passwords (less than 8 characters)
- Empty resume text or job descriptions
- Invalid data types

**Authentication Errors (401 Unauthorized):**
- Invalid credentials during login
- Missing JWT token on protected endpoints
- Expired JWT tokens
- Malformed JWT tokens

**Authorization Errors (403 Forbidden):**
- Attempting to access another user's data

**Not Found Errors (404 Not Found):**
- Requesting non-existent resources

**Server Errors (500 Internal Server Error):**
- Database connection failures
- OpenAI API failures (with graceful degradation to mock)
- Unexpected exceptions

**Error Response Format:**
```json
{
  "error": "Error message describing what went wrong",
  "details": {
    "field": "Specific field-level errors if applicable"
  }
}
```

### Frontend Error Handling

**Network Errors:**
- Display user-friendly messages for connection failures
- Retry logic for transient failures
- Timeout handling for slow requests

**Validation Errors:**
- Client-side validation before API calls
- Display field-specific error messages
- Prevent form submission with invalid data

**Authentication Errors:**
- Redirect to login page on 401 errors
- Clear stored tokens on authentication failure
- Display appropriate error messages

**User Feedback:**
- Loading spinners during API calls
- Success messages after operations
- Error alerts with actionable information

## Testing Strategy

### Unit Testing

Unit tests verify specific examples, edge cases, and error conditions. They focus on individual functions and components in isolation.

**Backend Unit Tests:**
- Password hashing and verification functions
- Email validation logic
- JWT token generation and validation
- Individual service methods with mocked dependencies
- Database model validation
- API endpoint error handling

**Frontend Unit Tests:**
- Form validation logic
- Authentication context state management
- API client error handling
- Component rendering with different props

**Key Edge Cases to Test:**
- Empty input handling
- Duplicate email registration
- Invalid credentials
- Expired JWT tokens
- Missing required fields
- Malformed data

### Property-Based Testing

Property-based tests verify universal properties across many generated inputs. Each test should run a minimum of 100 iterations to ensure comprehensive coverage.

**Testing Framework:** 
- Backend: `hypothesis` (Python property-based testing library)
- Frontend: `fast-check` (JavaScript property-based testing library)

**Property Test Implementation:**
- Each correctness property from the design document should be implemented as a property-based test
- Tests should generate random valid inputs to verify properties hold universally
- Each test must be tagged with a comment referencing its design property

**Tag Format:**
```python
# Feature: ai-resume-platform, Property 1: User Registration Creates Valid Accounts
```

**Backend Property Tests:**
- Property 1: Generate random valid user data, verify account creation with hashed passwords
- Property 2: Generate random invalid registration data, verify error responses
- Property 3: Create random users, verify JWT token generation on login
- Property 4: Test random protected endpoints without tokens, verify rejection
- Property 5: Generate random resume text, verify AI response structure
- Property 6: Create random reviews, verify round-trip persistence
- Property 7: Generate random resume/job pairs, verify match response structure
- Property 8: Create random matches, verify round-trip persistence
- Property 9: Create multiple users with data, verify isolation
- Property 10: Create multiple reviews/matches, verify ordering
- Property 11: Test AI service with both configurations, verify response consistency
- Property 12: Test foreign key constraints with random data

**Frontend Property Tests:**
- Form validation with random inputs
- Authentication state transitions
- API error handling with random error responses

**Test Configuration:**
- Minimum 100 iterations per property test
- Use realistic data generators (valid emails, reasonable text lengths)
- Include edge cases in generators (empty strings, boundary values)

### Integration Testing

Integration tests verify that components work together correctly:
- Full authentication flow (register → login → access protected resource)
- Complete resume review flow (submit → AI analysis → storage → retrieval)
- Complete job match flow (submit → AI matching → storage → retrieval)
- Database transactions and rollbacks
- API endpoint integration with services and database

### Testing Approach

**Dual Testing Strategy:**
- Unit tests catch specific bugs and verify edge cases
- Property tests verify general correctness across all inputs
- Both are necessary for comprehensive coverage
- Unit tests are faster and easier to debug
- Property tests provide broader confidence in correctness

**Test Execution:**
- Run unit tests on every code change
- Run property tests before commits
- Run full test suite in CI/CD pipeline
- Maintain test coverage above 80%

## Deployment Considerations

### Environment Variables

**Backend (.env):**
```
DATABASE_URL=postgresql://user:password@localhost:5432/resume_platform
JWT_SECRET_KEY=your-secret-key-here
OPENAI_API_KEY=sk-... (optional)
FLASK_ENV=development|production
```

**Frontend (.env):**
```
VITE_API_BASE_URL=http://localhost:5000
```

### Database Setup

1. Create PostgreSQL database
2. Run migrations to create tables
3. Set up indexes for performance
4. Configure connection pooling

### Production Considerations

- Use environment-specific configuration
- Enable HTTPS for all communications
- Set secure JWT secret keys
- Configure CORS for production domains
- Set up database backups
- Implement rate limiting on API endpoints
- Add logging and monitoring
- Use production-grade WSGI server (Gunicorn)
- Optimize database queries with proper indexes
- Implement caching for AI responses (optional)

## Future Enhancements

1. **Resume Templates:** Provide downloadable resume templates
2. **ATS Optimization:** Check resume compatibility with Applicant Tracking Systems
3. **Cover Letter Generation:** AI-powered cover letter writing
4. **Interview Prep:** Generate interview questions based on job description
5. **Skill Gap Analysis:** Detailed learning paths for missing skills
6. **Resume Versions:** Track and compare multiple resume versions
7. **Export Options:** PDF generation with improved formatting
8. **Collaboration:** Share reviews with mentors or career coaches
9. **Analytics Dashboard:** Track improvement over time
10. **LinkedIn Integration:** Import profile data automatically
