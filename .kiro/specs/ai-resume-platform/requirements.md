# Requirements Document

## Introduction

The AI Resume Reviewer & Job Match Platform is a full-stack SaaS application that helps users improve their resumes and match them against job descriptions using AI-powered analysis. The system provides structured feedback, scoring, and historical tracking of resume reviews and job matches.

## Glossary

- **System**: The AI Resume Reviewer & Job Match Platform
- **User**: A registered person who can upload resumes and get AI feedback
- **Resume_Review**: An AI analysis of a resume that produces a score and feedback
- **Job_Match**: An AI comparison between a resume and job description that produces a match score
- **AI_Service**: The component that interfaces with OpenAI API or mock service
- **Auth_Service**: The JWT-based authentication system
- **Dashboard**: The user interface showing historical reviews and matches
- **Backend**: The Flask REST API server
- **Frontend**: The React-based user interface
- **Database**: The PostgreSQL relational database

## Requirements

### Requirement 1: User Registration

**User Story:** As a new user, I want to register for an account, so that I can access the resume review and job matching features.

#### Acceptance Criteria

1. WHEN a user submits valid registration data (name, email, password), THE System SHALL create a new user account with hashed password
2. WHEN a user attempts to register with an existing email, THE System SHALL reject the registration and return an error message
3. WHEN a user submits invalid registration data (missing fields, invalid email format), THE System SHALL return validation errors
4. THE System SHALL store user credentials securely in the Database with password hashing

### Requirement 2: User Authentication

**User Story:** As a registered user, I want to log in to my account, so that I can access my personalized dashboard and features.

#### Acceptance Criteria

1. WHEN a user submits valid credentials (email, password), THE Auth_Service SHALL generate and return a JWT token
2. WHEN a user submits invalid credentials, THE Auth_Service SHALL reject the login and return an error message
3. THE System SHALL validate JWT tokens on all protected API endpoints
4. WHEN a JWT token is expired or invalid, THE System SHALL return an authentication error

### Requirement 3: Resume Review Submission

**User Story:** As a user, I want to submit my resume text for AI analysis, so that I can receive feedback on how to improve it.

#### Acceptance Criteria

1. WHEN a user submits resume text, THE System SHALL send it to the AI_Service for analysis
2. WHEN the AI_Service completes analysis, THE System SHALL return a structured response containing score (0-100), missing skills, suggested improvements, and better bullet rewrites
3. WHEN a resume review is completed, THE System SHALL store the review in the Database with user_id, resume_text, ai_score, feedback_json, and timestamp
4. WHEN a user submits empty or invalid resume text, THE System SHALL return a validation error

### Requirement 4: Job Match Analysis

**User Story:** As a user, I want to compare my resume against a job description, so that I can understand how well I match the position.

#### Acceptance Criteria

1. WHEN a user submits resume text and job description, THE System SHALL send both to the AI_Service for matching analysis
2. WHEN the AI_Service completes matching, THE System SHALL return a match score (0-100) and missing keywords
3. WHEN a job match is completed, THE System SHALL store the match in the Database with user_id, resume_text, job_description, match_score, missing_keywords_json, and timestamp
4. WHEN a user submits incomplete data (missing resume or job description), THE System SHALL return a validation error

### Requirement 5: Resume Review History

**User Story:** As a user, I want to view my past resume reviews, so that I can track my progress and compare different versions.

#### Acceptance Criteria

1. WHEN a user requests their review history, THE System SHALL retrieve all resume reviews associated with their user_id
2. THE System SHALL return reviews ordered by creation date (most recent first)
3. WHEN a user has no review history, THE System SHALL return an empty list
4. THE System SHALL only return reviews belonging to the authenticated user

### Requirement 6: Job Match History

**User Story:** As a user, I want to view my past job matches, so that I can review which positions I've analyzed.

#### Acceptance Criteria

1. WHEN a user requests their match history, THE System SHALL retrieve all job matches associated with their user_id
2. THE System SHALL return matches ordered by creation date (most recent first)
3. WHEN a user has no match history, THE System SHALL return an empty list
4. THE System SHALL only return matches belonging to the authenticated user

### Requirement 7: AI Service Integration

**User Story:** As a system administrator, I want the AI service to integrate with OpenAI API with fallback to mock mode, so that the system can function even without API credentials.

#### Acceptance Criteria

1. WHEN OpenAI API key is configured, THE AI_Service SHALL use the OpenAI API for analysis
2. WHEN OpenAI API key is not configured, THE AI_Service SHALL use mock responses for analysis
3. THE AI_Service SHALL handle API errors gracefully and return appropriate error messages
4. THE AI_Service SHALL format responses consistently regardless of whether using real or mock API

### Requirement 8: Backend API Structure

**User Story:** As a developer, I want a clean backend architecture, so that the codebase is maintainable and scalable.

#### Acceptance Criteria

1. THE Backend SHALL implement a layered architecture with separate modules for models, routes, services, and utilities
2. THE Backend SHALL use Flask as the REST API framework
3. THE Backend SHALL expose endpoints at /api/auth/register, /api/auth/login, /api/resume/review, /api/resume/history, /api/job/match, and /api/job/history
4. THE Backend SHALL run on port 5000

### Requirement 9: Frontend Application Structure

**User Story:** As a developer, I want a well-organized frontend application, so that the UI is maintainable and user-friendly.

#### Acceptance Criteria

1. THE Frontend SHALL be built using React with Vite
2. THE Frontend SHALL implement pages for Login, Register, Dashboard, Resume Review, and Job Match
3. THE Frontend SHALL use a centralized authentication context for managing user state
4. THE Frontend SHALL run on port 5173

### Requirement 10: Database Schema

**User Story:** As a developer, I want a properly structured database schema, so that data is stored efficiently and relationships are maintained.

#### Acceptance Criteria

1. THE Database SHALL use PostgreSQL as the relational database
2. THE Database SHALL implement a User table with id, name, email, and password_hash columns
3. THE Database SHALL implement a ResumeReview table with id, user_id, resume_text, ai_score, feedback_json, and created_at columns
4. THE Database SHALL implement a JobMatch table with id, user_id, resume_text, job_description, match_score, missing_keywords_json, and created_at columns
5. THE Database SHALL enforce foreign key relationships between User and ResumeReview, and between User and JobMatch

### Requirement 11: User Interface Design

**User Story:** As a user, I want a clean and professional interface, so that I can easily navigate and use the platform.

#### Acceptance Criteria

1. THE Frontend SHALL display a dashboard with cards showing resume review history and job match history
2. THE Frontend SHALL provide forms for login and registration with validation
3. THE Frontend SHALL provide a resume review page with textarea input and display of AI results
4. THE Frontend SHALL provide a job match page with textareas for both resume and job description, and display of match results
5. THE Frontend SHALL display loading states during API calls

### Requirement 12: Security and Authorization

**User Story:** As a user, I want my data to be secure, so that only I can access my reviews and matches.

#### Acceptance Criteria

1. THE System SHALL use JWT tokens for authentication
2. THE System SHALL protect all API endpoints except /api/auth/register and /api/auth/login
3. THE System SHALL validate user ownership before returning historical data
4. THE System SHALL hash passwords before storing them in the Database
