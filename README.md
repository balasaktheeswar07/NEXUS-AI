# NEXUS-AI with Chatbot Enhancement

## 🤖 Chatbot Features Added

Our NEXUS-AI platform now includes an intelligent chatbot assistant with the following features:

### Features:
✨ **Floating Chat Widget** - A modern, animated chat bubble in the bottom-right corner
💬 **Smart Responses** - Contextual responses about mentors, projects, placements, and startup ecosystem
⚡ **Real-time Messaging** - Instant message sending and receiving
🎨 **Beautiful UI** - Neon-themed design matching your platform
📱 **Responsive Design** - Works on desktop and mobile devices
🔄 **Message History** - Keeps track of conversation history

## 📋 How to Use the Chatbot

### Client-Side (No Backend Required):
1. Open `index.html` in your browser
2. Click the **💬** button in the bottom-right corner to open the chatbot
3. Type your message and press Enter or click Send
4. The chatbot will respond to queries about:
   - Finding mentors
   - Submitting projects
   - Career guidance & placements
   - Startup ecosystem information
   - General platform information

### Example Questions to Try:
- "Hello!"
- "How do I find a mentor?"
- "Tell me about projects"
- "What about placements?"
- "Show me startup ecosystem"
- "Can you help me?"

## 🚀 Running the Backend Server

### Prerequisites:
- Node.js installed on your system
- npm (comes with Node.js)

### Installation & Setup:

1. **Install dependencies** (if not already installed):
```bash
npm install
```

2. **Start the server**:
```bash
npm start
```

The server will run on `http://localhost:3000`

### API Endpoints Available:

- `POST /api/chat` - Send chat messages
  ```javascript
  {
    "message": "Your message here"
  }
  ```

- `GET /api/mentor/:dept` - Get mentor for a department
  ```
  /api/mentor/CSE
  /api/mentor/AI&ML
  ```

- `GET /api/mentors` - Get all mentors

- `POST /api/projects` - Submit a project
  ```javascript
  {
    "studentName": "John Doe",
    "projectName": "AI Chatbot",
    "department": "CSE"
  }
  ```

- `GET /api/stats` - Get platform statistics

- `GET /api/health` - Check server status

## 🎨 Customizing the Chatbot

### Change Chatbot Responses:
Edit the `getChatbotResponse()` function in `index.html` to add custom responses:

```javascript
if(lowerMessage.includes('your_keyword')) {
  return "Your custom response here";
}
```

### Modify Chatbot Appearance:
The chatbot styles are in the `<style>` section of `index.html`:
- `.chatbot-container` - Main container styling
- `.message.user` - User message styling
- `.message.bot` - Bot message styling
- `.chatbot-toggle` - Chat button styling

### Change Colors:
The chatbot uses CSS variables from your root:
```css
:root{
  --neon:#00f2ff;  /* Change this color */
  --card:#16161a;
  --bg:#0a0a0c;
}
```

## 📁 File Structure

```
sdg/
├── package.json          (Project dependencies)
├── sdghacks/
│   ├── index.html       (Main page with chatbot)
│   ├── style.css        (Optional: External styles)
│   ├── script.js        (Optional: External scripts)
│   └── server.js        (Backend server with API endpoints)
└── README.md            (This file)
```

## 🔧 Technical Details

### Frontend Chatbot:
- Pure JavaScript (no external libraries needed)
- Local message storage
- Responsive design with Flexbox
- CSS animations for smooth UX

### Backend Server:
- Express.js framework
- CORS enabled for cross-origin requests
- JSON API endpoints
- Sample mentor database

## 🎯 Future Enhancements You Can Add:

1. **Database Integration** - Store messages and user data
2. **AI API Integration** - Connect to OpenAI, Google Gemini, etc.
3. **User Authentication** - Preserve chat history per user
4. **Admin Dashboard** - Monitor chatbot interactions
5. **Multi-language Support** - Support multiple languages
6. **File Upload** - Allow users to upload attachments
7. **Rich Media** - Send images, links, formatting
8. **Analytics** - Track common questions and user behavior

## 📞 Support

If you need to enhance the chatbot further, you can:
1. Modify the response logic in `getChatbotResponse()` function
2. Add more API endpoints in `server.js`
3. Customize the styling in the CSS section
4. Connect to external AI services for smarter responses

## ✅ Checklist to Get Started:

- [x] Chatbot UI added to index.html
- [x] Chatbot JavaScript functionality implemented
- [x] Backend server created (server.js)
- [x] API endpoints defined
- [x] Package.json configured with start script
- [ ] Run `npm install` to install dependencies
- [ ] Run `npm start` to start the server
- [ ] Open http://localhost:3000 in browser
- [ ] Test the chatbot by clicking the 💬 button

Enjoy your enhanced NEXUS-AI platform! 🚀

