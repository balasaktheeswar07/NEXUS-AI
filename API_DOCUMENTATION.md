# 📡 NEXUS-AI API Documentation

## Overview

The NEXUS-AI backend is a RESTful API built with Express.js that provides endpoints for:
- AI chatbot functionality (powered by OpenRouter + GPT-4o)
- Student management
- Project submissions
- Mentor matching
- Leaderboards and statistics
- Data persistence

**Base URL:** `http://localhost:3000/api`

---

## Authentication

Currently, the API uses **no authentication** (open endpoints). For production, consider adding:
- JWT tokens
- OAuth 2.0
- API keys

---

## Chat Endpoints

### POST /api/chat
Send a message to the AI assistant and get an intelligent response.

**Request:**
```javascript
{
  "message": "How do I find a mentor?",
  "userId": "optional-user-id"
}
```

**Response (200):**
```javascript
{
  "response": "I can help connect you with a mentor....",
  "timestamp": "2026-03-11T10:30:00.000Z",
  "model": "openai/gpt-4o"
}
```

**Error Response (500):**
```javascript
{
  "error": "Failed to get response from AI",
  "details": "error message"
}
```

**cURL Example:**
```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"What is NEXUS-AI?"}'
```

**JavaScript Example:**
```javascript
const response = await fetch('http://localhost:3000/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ message: "Hello!" })
});
const data = await response.json();
console.log(data.response);
```

---

### POST /api/chat/clear
Clear the conversation history (for a fresh start).

**Request:** No body needed

**Response (200):**
```javascript
{
  "message": "Chat history cleared"
}
```

---

## Mentor Endpoints

### GET /api/mentors
Get all available mentors across all departments.

**Response (200):**
```javascript
{
  "mentors": {
    "CSE": {
      "name": "Dr. Arul",
      "email": "arul@cit.edu",
      "expertise": "Web Development & AI",
      "available": true
    },
    "ECE": { ... },
    ...
  }
}
```

---

### GET /api/mentor/:dept
Get mentor for a specific department.

**Parameters:**
- `dept` (string): Department code (CSE, ECE, EEE, MECH, BIOMEDICAL, AI&DS, AI&ML, CYBERSECURITY)

**Response (200):**
```javascript
{
  "success": true,
  "mentor": {
    "name": "Dr. Arul",
    "email": "arul@cit.edu",
    "expertise": "Web Development & AI",
    "available": true
  }
}
```

**Response (404):**
```javascript
{
  "success": false,
  "message": "Mentor not found for this department"
}
```

**Example:**
```bash
curl http://localhost:3000/api/mentor/CSE
```

---

## Project Endpoints

### POST /api/projects
Submit a new innovation project.

**Request:**
```javascript
{
  "studentName": "John Doe",
  "projectName": "AI Chatbot for Education",
  "department": "CSE",
  "description": "An intelligent chatbot for campus guidance"
}
```

**Response (200):**
```javascript
{
  "success": true,
  "message": "Project submitted successfully!",
  "project": {
    "id": 1234567890,
    "studentName": "John Doe",
    "projectName": "AI Chatbot for Education",
    "department": "CSE",
    "submittedAt": "2026-03-11T10:30:00.000Z",
    "status": "pending",
    "points": 15
  },
  "studentStats": {
    "id": 9876543210,
    "name": "John Doe",
    "department": "CSE",
    "points": 45,
    "projects": 3,
    "joinedAt": "2026-03-11T10:30:00.000Z"
  }
}
```

**Error Response (400):**
```javascript
{
  "error": "Student name and project name are required"
}
```

---

### GET /api/projects
Get all submitted projects.

**Query Parameters:** None

**Response (200):**
```javascript
{
  "projects": [
    {
      "id": 1234567890,
      "studentName": "John Doe",
      "projectName": "AI Chatbot",
      "department": "CSE",
      "submittedAt": "2026-03-11T10:30:00.000Z",
      "status": "pending",
      "points": 15
    },
    ...
  ]
}
```

---

### GET /api/projects/:id
Get a specific project by ID.

**Parameters:**
- `id` (number): Project ID

**Response (200):**
```javascript
{
  "success": true,
  "project": { ... }
}
```

**Response (404):**
```javascript
{
  "success": false,
  "message": "Project not found"
}
```

---

## Student Endpoints

### POST /api/students
Create or register a new student profile.

**Request:**
```javascript
{
  "name": "John Doe",
  "department": "CSE",
  "email": "john@cit.edu"
}
```

**Response (200):**
```javascript
{
  "success": true,
  "student": {
    "id": 1234567890,
    "name": "John Doe",
    "department": "CSE",
    "email": "john@cit.edu",
    "points": 0,
    "projects": 0,
    "joinedAt": "2026-03-11T10:30:00.000Z"
  }
}
```

**Error (400):**
```javascript
{
  "error": "Name and department are required"
}
```

---

### GET /api/students
Get all students (sorted by points descending).

**Response (200):**
```javascript
{
  "students": [
    {
      "id": 1234567890,
      "name": "John Doe",
      "department": "CSE",
      "points": 100,
      "projects": 5,
      "joinedAt": "2026-03-11T10:30:00.000Z"
    },
    ...
  ]
}
```

---

### GET /api/students/:name
Get a specific student by name.

**Parameters:**
- `name` (string): Full name of student

**Response (200):**
```javascript
{
  "success": true,
  "student": { ... }
}
```

**Response (404):**
```javascript
{
  "success": false,
  "message": "Student not found"
}
```

---

### PUT /api/students/:name
Update a student's points.

**Parameters:**
- `name` (string): Full name of student

**Request:**
```javascript
{
  "points": 10  // Points to add
}
```

**Response (200):**
```javascript
{
  "success": true,
  "student": {
    "id": 1234567890,
    "name": "John Doe",
    "department": "CSE",
    "points": 110,  // Updated
    "projects": 5,
    "joinedAt": "2026-03-11T10:30:00.000Z"
  }
}
```

---

## Leaderboard Endpoints

### GET /api/leaderboard
Get top 50 students by points.

**Response (200):**
```javascript
{
  "leaderboard": [
    {
      "id": 1234567890,
      "name": "John Doe",
      "department": "CSE",
      "points": 150,
      "projects": 6,
      "joinedAt": "2026-03-11T10:30:00.000Z"
    },
    ...
  ]
}
```

---

### GET /api/leaderboard/by-projects
Get top 50 students by project submissions.

**Response (200):**
```javascript
{
  "leaderboard": [
    {
      "id": 1234567890,
      "name": "Alice Smith",
      "department": "AI&ML",
      "points": 120,
      "projects": 10,
      "joinedAt": "2026-03-11T10:30:00.000Z"
    },
    ...
  ]
}
```

---

## Statistics Endpoints

### GET /api/stats
Get platform-wide statistics.

**Response (200):**
```javascript
{
  "totalStudents": 45,
  "totalProjects": 123,
  "activeMentors": 8,
  "partnerships": 5,
  "chatMessages": 456,
  "topStudent": {
    "id": 1234567890,
    "name": "John Doe",
    "department": "CSE",
    "points": 250,
    "projects": 8,
    "joinedAt": "2026-03-11T10:30:00.000Z"
  }
}
```

---

### GET /api/health
Health check endpoint to verify server is running.

**Response (200):**
```javascript
{
  "status": "Server is running",
  "timestamp": "2026-03-11T10:30:00.000Z",
  "database": "Connected",
  "model": "openai/gpt-4o"
}
```

---

## Error Handling

All errors follow this format:

```javascript
{
  "error": "Human readable error message",
  "details": "Technical details if available"
}
```

**Common HTTP Status Codes:**
- `200` - Success
- `400` - Bad request (missing/invalid parameters)
- `404` - Not found
- `500` - Server error

---

## Rate Limiting

Currently no rate limiting. For production, add:

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

app.post('/api/chat', limiter, chatHandler);
```

---

## Database Schema

### Students Collection
```javascript
{
  "id": number,
  "name": string,
  "department": enum(CSE, ECE, EEE, MECH, BIOMEDICAL, AI&DS, AI&ML, CYBERSECURITY),
  "email": string,
  "points": number,
  "projects": number,
  "joinedAt": ISO8601 timestamp
}
```

### Projects Collection
```javascript
{
  "id": number,
  "studentName": string,
  "projectName": string,
  "department": enum,
  "description": string,
  "submittedAt": ISO8601 timestamp,
  "status": enum(pending, approved, rejected),
  "points": number
}
```

### Chat History Collection
```javascript
{
  "userId": string,
  "userMessage": string,
  "aiResponse": string,
  "timestamp": ISO8601 timestamp
}
```

---

## Common Use Cases

### Case 1: User Logs In
```javascript
// 1. POST to /api/students to create/get profile
const student = await fetch('/api/students', {
  method: 'POST',
  body: JSON.stringify({ name, department })
});

// 2. GET /api/leaderboard to show rankings
const leaderboard = await fetch('/api/leaderboard');
```

### Case 2: Chat with AI
```javascript
// Send message to chatbot
const chat = await fetch('/api/chat', {
  method: 'POST',
  body: JSON.stringify({ message: userInput, userId: student.id })
});

// Display response
console.log(chat.response);
```

### Case 3: Submit Project
```javascript
// Create project
const project = await fetch('/api/projects', {
  method: 'POST',
  body: JSON.stringify({
    studentName: student.name,
    projectName: 'My Project',
    department: student.department
  })
});

// Update student points
await fetch(`/api/students/${student.name}`, {
  method: 'PUT',
  body: JSON.stringify({ points: 15 })
});
```

---

## Environment Variables

```
OPENROUTER_API_KEY=sk-or-v1-...
OPENROUTER_MODEL=openai/gpt-4o
PORT=3000
NODE_ENV=development
DATABASE_URL=./data/database.json
```

---

## Extending the API

### Add New Endpoint

```javascript
// In server.js
app.post('/api/new-feature', (req, res) => {
  try {
    const { param1, param2 } = req.body;
    
    // Validate
    if (!param1) {
      return res.status(400).json({ error: 'param1 required' });
    }
    
    // Process
    const result = { /* ... */ };
    
    // Save to database if needed
    db.collection.push(result);
    saveDatabase(db);
    
    res.json({ success: true, result });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### Add Validation Middleware

```javascript
const validateRequest = (req, res, next) => {
  if (!req.body.message) {
    return res.status(400).json({ error: 'message required' });
  }
  next();
};

app.post('/api/chat', validateRequest, chatHandler);
```

---

## Testing with cURL

```bash
# Test health
curl http://localhost:3000/api/health

# Get mentors
curl http://localhost:3000/api/mentors

# Create student
curl -X POST http://localhost:3000/api/students \
  -H "Content-Type: application/json" \
  -d '{"name":"John","department":"CSE"}'

# Send chat message
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello!"}'
```

---

## Testing with Postman

1. Import collection:
   - Create new POST request
   - URL: `http://localhost:3000/api/chat`
   - Body (JSON): `{"message":"Hello!"}`
   - Send

2. Create environment variable:
   - Set `BASE_URL` = `http://localhost:3000/api`
   - Use `{{BASE_URL}}/endpoint` in requests

---

## API Versioning (Future)

When API needs breaking changes:

```
/api/v1/chat      - Version 1 (stable)
/api/v2/chat      - Version 2 (new features)
```

---

## Support & Debugging

**Enable detailed logs:**
```javascript
console.log('Detailed error:', error);
console.log('Request body:', req.body);
console.log('Database:', db);
```

**Check database manually:**
```bash
cat sdghacks/data/database.json | jq .
```

**Monitor API calls:**
- Open browser DevTools (F12)
- Go to Network tab
- Make requests
- See request/response

---

## Production Checklist

- [ ] Authentication system
- [ ] Input validation
- [ ] Rate limiting
- [ ] HTTPS/SSL
- [ ] Database backup
- [ ] Error logging
- [ ] Performance monitoring
- [ ] API documentation
- [ ] Unit tests
- [ ] Load testing

---

**Last Updated:** 2026-03-11
**API Version:** 1.0
**Model:** OpenRouter GPT-4o
