# 🚀 NEXUS-AI Backend Setup & Deployment Guide

## Prerequisites

Make sure you have Node.js installed:
```bash
node --version  # Should be v14+ 
npm --version
```

## Installation Steps

### 1. Install Dependencies
```bash
npm install
```

This will install:
- `express` - Web framework
- `cors` - Cross-Origin Resource Sharing
- `dotenv` - Environment variable management

### 2. Configure Environment Variables

The `.env` file contains:
```
OPENROUTER_API_KEY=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
OPENROUTER_MODEL=openai/gpt-4o
PORT=3000
NODE_ENV=development
DATABASE_URL=./data/database.json
```

**⚠️ IMPORTANT:** The API key is stored in `.env`. Keep this file private and never commit it to version control!

### 3. Start the Backend Server

```bash
npm start
```

You should see:
```
╔══════════════════════════════════════════════════════════╗
║                   🚀 NEXUS-AI SERVER                    ║
╚══════════════════════════════════════════════════════════╝

✅ Server running on http://localhost:3000
🤖 AI Model: openai/gpt-4o
💾 Database: ./data/database.json
🌐 CORS: Enabled
📊 Ready for production!
```

### 4. Open in Browser

Navigate to: `http://localhost:3000`

## 🤖 AI Chatbot Integration

The chatbot now uses **OpenRouter's free tier** with **GPT-4o** model:

### Features:
✅ Conversational AI
✅ Context-aware responses
✅ Multi-turn conversations
✅ Error handling
✅ Rate limiting support

### How It Works:
1. User sends a message through the chatbot UI
2. Frontend sends message to: `POST /api/chat`
3. Backend makes API request to OpenRouter
4. Response is stored in local database
5. Message displayed in chat UI with typing indicator

### Example Chat:
```
User: "How do I find a mentor?"
AI Response: "I can help connect you with an expert mentor in your 
department! We have mentors in 8 different fields..."
```

## 📡 API Endpoints

### Chat
```
POST /api/chat
Headers: Content-Type: application/json
Body: { "message": "Your question", "userId": "optional" }
Response: { "response": "AI response", "timestamp": "...", "model": "gpt-4o" }
```

### Mentors
```
GET /api/mentors
GET /api/mentor/:dept
```

### Projects
```
POST /api/projects
GET /api/projects
GET /api/projects/:id
```

### Students
```
POST /api/students
GET /api/students
GET /api/students/:name
PUT /api/students/:name
```

### Leaderboard
```
GET /api/leaderboard
GET /api/leaderboard/by-projects
```

### Statistics
```
GET /api/stats
GET /api/health
```

## 💾 Database Structure

The backend automatically creates a JSON database at `data/database.json`:

```json
{
  "students": [
    {
      "id": 1234567890,
      "name": "John Doe",
      "department": "CSE",
      "points": 45,
      "projects": 3,
      "joinedAt": "2026-03-11T10:30:00.000Z"
    }
  ],
  "projects": [
    {
      "id": 1234,
      "studentName": "John Doe",
      "projectName": "AI Chatbot",
      "department": "CSE",
      "submittedAt": "2026-03-11T10:30:00.000Z",
      "status": "pending",
      "points": 15
    }
  ],
  "chatHistory": [
    {
      "userId": "john-doe",
      "userMessage": "How do I find a mentor?",
      "aiResponse": "I can help you find a mentor...",
      "timestamp": "2026-03-11T10:30:00.000Z"
    }
  ],
  "mentors": {},
  "stats": { "totalProjects": 1, "totalStudents": 1 }
}
```

## 🔧 Configuration

### Change Model
Edit `.env`:
```
OPENROUTER_MODEL=openai/gpt-3.5-turbo  # Faster, cheaper
OPENROUTER_MODEL=openai/gpt-4-turbo    # Balanced
OPENROUTER_MODEL=openai/gpt-4o         # Best quality (default)
```

### Change Port
Edit `.env`:
```
PORT=5000
```

Then restart server: `npm start`

### Add Environment Variables
Edit `.env` with any custom variables:
```
ENVIRONMENT_VARIABLE=value
```

Access in code:
```javascript
const value = process.env.ENVIRONMENT_VARIABLE
```

## 🚀 Deployment Options

### Local Development
```bash
npm start
# Access at http://localhost:3000
```

### Production with PM2
```bash
npm install -g pm2
pm2 start sdghacks/server.js --name "nexus-ai"
pm2 save
pm2 startup
```

### Docker
Create `Dockerfile`:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["npm", "start"]
```

Build and run:
```bash
docker build -t nexus-ai .
docker run -p 3000:3000 nexus-ai
```

### Heroku
```bash
heroku create your-app-name
git push heroku main
heroku logs --tail
```

## 📊 Monitoring

### Check Server Health
```bash
curl http://localhost:3000/api/health
```

Response:
```json
{
  "status": "Server is running",
  "timestamp": "2026-03-11T10:30:00.000Z",
  "database": "Connected",
  "model": "openai/gpt-4o"
}
```

### View Database
Check `data/database.json` directly

### View Logs
Server logs appear in terminal:
```
✅ Server running on http://localhost:3000
📊 Chat message received from user: john-doe
🤖 AI Response generated (tokens: 150)
💾 Data saved to database
```

## 🐛 Troubleshooting

### "API key not configured"
- Check `.env` file exists
- Verify `OPENROUTER_API_KEY` is set
- Restart server: `npm start`

### "Cannot connect to server"
- Make sure port 3000 is available
- Check firewall settings
- Try different port: `PORT=5000 npm start`

### "Database access denied"
- Check file permissions on `data/` folder
- Make sure folder exists (auto-created on first run)
- Check disk space

### "Chat not responding"
- Verify API key is valid
- Check internet connection
- View server logs for errors
- Check OpenRouter account for rate limits

### Module not found errors
- Run `npm install` again
- Delete `node_modules` folder
- Clear npm cache: `npm cache clean --force`
- Reinstall: `npm install`

## 🔒 Security Best Practices

1. **Never commit `.env` to Git**
   - Add to `.gitignore`:
     ```
     .env
     node_modules/
     data/
     ```

2. **Use environment variables for sensitive data**
   - API keys
   - Database URLs
   - Passwords

3. **Validate all inputs**
   - Backend validates request data
   - Sanitize user messages

4. **Rate limiting** (Optional enhancement)
   - Add `express-rate-limit` for production

5. **HTTPS in production**
   - Use reverse proxy (nginx)
   - SSL certificates (Let's Encrypt)

## 📚 Learning Resources

- [Express.js Documentation](https://expressjs.com/)
- [OpenRouter API Docs](https://openrouter.ai/docs)
- [Node.js Best Practices](https://nodejs.org/en/docs/)
- [REST API Design](https://restfulapi.net/)

## 🤝 Contributing

To extend the backend:

1. Add new endpoints in `server.js`
2. Update frontend API calls
3. Test with `curl` or Postman
4. Update this README

Example:
```javascript
app.post('/api/new-feature', (req, res) => {
  try {
    // Your code here
    res.json({ success: true, data: {} });
  } catch(error) {
    res.status(500).json({ error: error.message });
  }
});
```

## 📞 Support

If you encounter issues:

1. Check the server logs
2. Verify all dependencies: `npm ls`
3. Check `.env` configuration
4. Test API endpoints with curl
5. Review error messages carefully

## ✅ Checklist

- [x] Node.js installed
- [x] Dependencies installed (`npm install`)
- [x] `.env` file configured with API key
- [x] Server starts without errors (`npm start`)
- [x] Can access http://localhost:3000
- [x] Chatbot responds with AI
- [x] Database file created at `data/database.json`
- [x] Login and create student profile
- [x] Submit project and see points increase
- [x] Check leaderboard updates

## 🎉 You're All Set!

Your NEXUS-AI platform now has:
✅ Real AI chatbot powered by GPT-4o
✅ Complete data persistence
✅ Student and project management
✅ Mentor matching system
✅ Leaderboards and statistics
✅ Production-ready backend

Happy innovating! 🚀
