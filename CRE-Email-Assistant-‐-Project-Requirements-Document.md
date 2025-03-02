# CRE Email Assistant - Project Requirements Document

## Project Overview
The CRE Email Assistant is an AI-powered email management system designed specifically for commercial real estate brokers. The system automatically organizes email communications into intelligent "Capsules" that group related conversations about specific deals, properties, or projects. This helps busy brokers track and reference important information without manual organization.

### Core Value Proposition
- Automatically categorize and organize emails into meaningful Capsules
- Extract and summarize key information from email threads
- Provide an intuitive interface to quickly access relevant communications
- Reduce time spent managing email and increase productivity

## Technology Stack
- **Backend**: Python with Flask
- **Database**: MongoDB
- **Frontend**: React.js
- **APIs**: Gmail API, OpenAI API
- **Deployment**: Docker containers on AWS

## System Architecture

### 1. Email Integration Layer
- Connect to Gmail API using OAuth 2.0
- Fetch and process emails in batches
- Monitor for new emails in real-time (optional for prototype)

### 2. NLP Processing Engine
- Utilize OpenAI API for:
  - Text summarization
  - Entity extraction (people, properties, companies)
  - Intent classification
- Store processed data in MongoDB

### 3. Capsule Management System
- Create and manage Capsules based on related emails
- Generate and update summaries for each Capsule
- Track important dates and follow-up items

### 4. User Interface
- Authentication and user management
- Sidebar listing Capsules in chronological order
- Main view for Capsule details and contained emails
- Simple actions for Capsule management (pin, archive, etc.)

## Detailed Requirements

### 1. Backend Development

#### 1.1 Project Setup
- Set up Flask application structure
- Configure development environment
- Initialize Git repository
- Create requirements.txt

#### 1.2 Database Configuration
- Set up MongoDB connection
- Design schemas for:
  - Users
  - Emails
  - Capsules
- Implement data access layer

#### 1.3 Authentication
- Implement user registration and login
- Set up Gmail API OAuth 2.0 integration
- Store and manage access tokens securely

#### 1.4 Email Processing
- Fetch emails from Gmail API
- Parse email content and metadata
- Extract email threads and conversations
- Store emails in the database

#### 1.5 NLP Integration
- Connect to OpenAI API
- Create prompts for:
  - Identifying related emails
  - Extracting entities and key information
  - Generating summaries
- Process emails through the NLP pipeline

#### 1.6 Capsule Logic
- Implement algorithms to group related emails
- Create Capsule generation logic
- Build Capsule update mechanism for new emails
- Implement Capsule management functions

#### 1.7 API Endpoints
- Create RESTful API endpoints for:
  - User authentication
  - Email retrieval
  - Capsule CRUD operations
  - Capsule actions (pin, archive, etc.)

### 2. Frontend Development

#### 2.1 Project Setup
- Initialize React application
- Configure build system
- Set up routing

#### 2.2 Authentication UI
- Create login/registration forms
- Implement OAuth flow for Gmail
- Add user profile and settings components

#### 2.3 Main UI Components
- Design and implement sidebar for Capsule listing
- Create Capsule detail view
- Build email preview component
- Implement header with navigation and user info

#### 2.4 State Management
- Set up application state management
- Create API service layer
- Implement data fetching and caching

#### 2.5 Interactions
- Add Capsule interaction functions (click, pin, archive)
- Implement search functionality
- Create loading states and error handling

### 3. Integration and Testing

#### 3.1 Backend-Frontend Integration
- Connect frontend to backend API
- Test authentication flow
- Verify data flow between components

#### 3.2 Email Integration Testing
- Test email fetching and processing
- Verify correct Capsule creation
- Ensure proper handling of email threads

#### 3.3 User Testing
- Test application with sample data
- Verify application functionality
- Fix identified issues

### 4. Deployment

#### 4.1 Docker Configuration
- Create Dockerfile for backend
- Create Dockerfile for frontend
- Set up Docker Compose

#### 4.2 AWS Deployment
- Set up AWS environment
- Configure deployment pipeline
- Deploy application

## User Interface Mockups

### Main Layout
```
+----------------------------------------+
| HEADER                        User Info|
+----------------------------------------+
| +----------+ |                         |
| | Capsule 1| |                         |
| +----------+ |                         |
| | Capsule 2| |                         |
| +----------+ |     Capsule Details     |
| | Capsule 3| |                         |
| +----------+ |                         |
| | Capsule 4| |                         |
| +----------+ |                         |
+----------------------------------------+
```

### Capsule Listing (Sidebar)
- Display Capsule name/title
- Show date of last update
- Indicate number of emails in Capsule
- Add visual indicators for pinned Capsules

### Capsule Detail View
- Display Capsule title and summary
- Show key entities (people, properties, companies)
- List important dates and follow-up items
- Show contained emails in chronological order
- Provide actions (pin, archive, etc.)

## Data Models

### User
```json
{
  "_id": "ObjectId",
  "email": "string",
  "passwordHash": "string",
  "firstName": "string",
  "lastName": "string",
  "createdAt": "date",
  "gmailToken": {
    "accessToken": "string",
    "refreshToken": "string",
    "expiresAt": "date"
  }
}
```

### Email
```json
{
  "_id": "ObjectId",
  "userId": "ObjectId",
  "gmailId": "string",
  "threadId": "string",
  "from": "string",
  "to": ["string"],
  "cc": ["string"],
  "bcc": ["string"],
  "subject": "string",
  "body": "string",
  "htmlBody": "string",
  "date": "date",
  "attachments": [
    {
      "name": "string",
      "contentType": "string",
      "size": "number"
    }
  ],
  "processed": "boolean",
  "entities": {
    "people": ["string"],
    "properties": ["string"],
    "companies": ["string"],
    "dates": ["date"]
  }
}
```

### Capsule
```json
{
  "_id": "ObjectId",
  "userId": "ObjectId",
  "title": "string",
  "summary": "string",
  "emailIds": ["ObjectId"],
  "threadIds": ["string"],
  "entities": {
    "people": ["string"],
    "properties": ["string"],
    "companies": ["string"],
    "dates": ["date"]
  },
  "isPinned": "boolean",
  "isArchived": "boolean",
  "createdAt": "date",
  "updatedAt": "date",
  "lastEmailDate": "date"
}
```

## Development Timeline

### Day 1: Backend Foundation
- Set up Flask application
- Configure MongoDB
- Implement user authentication
- Create basic API structure

### Day 2: Email Integration
- Set up Gmail API connection
- Implement email fetching
- Create email processing pipeline
- Design and implement database schemas

### Day 3: NLP and Capsule Logic
- Integrate OpenAI API
- Implement email analysis
- Create Capsule generation logic
- Build Capsule management endpoints

### Day 4: Frontend Basics
- Set up React application
- Create authentication UI
- Implement main application layout
- Build Capsule listing component

### Day 5: Frontend Completion
- Implement Capsule detail view
- Add email preview component
- Create user interactions
- Connect to backend API

### Day 6: Integration and Testing
- Test entire application flow
- Fix identified issues
- Optimize performance
- Prepare for deployment

### Day 7: Deployment and Documentation
- Set up Docker containers
- Deploy to AWS
- Create user documentation
- Final testing and adjustments

## Conclusion
This Project Requirements Document provides a comprehensive roadmap for developing the CRE Email Assistant prototype. The focus is on creating a functional prototype that demonstrates the core value proposition of automatically organizing email communications into intelligent Capsules for commercial real estate brokers.

The development approach is modular, allowing for incremental progress and testing. The simplified UI design ensures that users can quickly understand and benefit from the application without extensive training.