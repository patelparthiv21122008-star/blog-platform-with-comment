# BlogHub - Setup & Running Guide

## Prerequisites
- Node.js v14+ (Download from https://nodejs.org/)
- MongoDB (Local or Cloud - https://www.mongodb.com/cloud/atlas)
- Git
- Code editor (VS Code recommended)

## Step 1: Clone/Setup the Project

```bash
# Extract the project files to your desired location
cd blog-platform
```

## Step 2: Setup MongoDB

### Option A: Use MongoDB Atlas (Cloud - Recommended)
1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free account
3. Create a cluster
4. Get your connection string
5. Replace the MONGODB_URI in backend/.env with your connection string

### Option B: Use Local MongoDB
1. Install MongoDB Community Edition
2. Start MongoDB service:
   ```bash
   # macOS (if installed via Homebrew)
   brew services start mongodb-community
   
   # Windows (MongoDB Compass or Services)
   net start MongoDB
   
   # Linux
   sudo systemctl start mongod
   ```

## Step 3: Backend Setup & Run

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env file and update:
# - MONGODB_URI (if using custom connection)
# - JWT_SECRET (keep it secret!)

# Start the backend server
npm run dev

# You should see: "Server running on port 5000"
```

**Backend API Health Check:**
Open browser and visit: http://localhost:5000/api/health
You should see: `{ "status": "Server is running" }`

## Step 4: Frontend Setup & Run

### In a new terminal:

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Create .env file (optional, uses default localhost)
cp .env.example .env

# Start the frontend development server
npm start

# Browser will automatically open at http://localhost:3000
```

## Step 5: Test the Application

### 1. Register a New Account
- Navigate to http://localhost:3000/register
- Fill in:
  - Username: testuser
  - Email: test@example.com
  - Password: password123
- Click "Create Account"

### 2. Create Your First Post
- After login, click "✍️ Write" button
- Fill in:
  - Title: "My First Blog Post"
  - Content: "This is my first blog post on BlogHub!"
  - Tags: "first, blog"
- Click "Publish Post"

### 3. Test Comments
- Go to your post
- Scroll to comments section
- Write a comment: "Great article!"
- Click "Post Comment"

### 4. Like Posts/Comments
- Click the ❤️ button on posts or comments
- Watch the count increase

### 5. View Your Profile
- Click your avatar in the top-right
- Click "Profile"
- Update your bio and profile image URL
- Click "Save Changes"

### 6. View Your Posts
- In Profile page, see all your posts in the table
- Click "View" to go to any post

## Troubleshooting

### Backend Issues

**Error: "Cannot connect to MongoDB"**
```
Solution:
1. Check if MongoDB is running
2. Verify MONGODB_URI in .env
3. Check internet connection (if using Atlas)
4. Check IP whitelist in MongoDB Atlas (allow all)
```

**Error: "Port 5000 already in use"**
```bash
# Find and kill the process
lsof -i :5000
kill -9 <PID>

# Or change PORT in .env to 5001
```

**Error: "Module not found"**
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Frontend Issues

**Error: "Failed to fetch from API"**
```
Solution:
1. Check if backend is running (http://localhost:5000/api/health)
2. Verify REACT_APP_API_URL in .env
3. Check browser console for CORS errors
```

**Error: "npm: command not found"**
```
Solution:
1. Install Node.js from https://nodejs.org/
2. Restart your terminal
3. Verify: node --version
```

**Port 3000 already in use**
```bash
# The app will prompt to use a different port
# Or kill the process manually
```

## Useful Commands

### Backend

```bash
# Start development server
npm run dev

# Start production server
npm start

# Install a new package
npm install package-name
```

### Frontend

```bash
# Start development server
npm start

# Build for production
npm run build

# Install a new package
npm install package-name

# Format code
npm run format
```

## Project Structure Overview

```
blog-platform/
├── backend/
│   ├── models/              # Database schemas
│   ├── routes/              # API endpoints
│   ├── middleware/          # Authentication
│   ├── server.js            # Main server file
│   ├── package.json         # Backend dependencies
│   └── .env.example         # Environment template
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── contexts/        # React contexts
│   │   ├── pages/           # Page components
│   │   ├── services/        # API calls
│   │   └── App.js           # Main component
│   ├── public/              # Static files
│   ├── package.json         # Frontend dependencies
│   └── .env.example         # Environment template
│
└── README.md                # Full documentation
```

## Environment Variables Explanation

### Backend (.env)
```
NODE_ENV         - development/production
PORT             - Server port (default: 5000)
MONGODB_URI      - Database connection string
JWT_SECRET       - Token secret (change in production!)
```

### Frontend (.env)
```
REACT_APP_API_URL - Backend API base URL
```

## Common Tasks

### Add a New Feature
1. Plan the feature (backend + frontend)
2. Update backend API
3. Update frontend to call API
4. Test thoroughly

### Add a New Package
```bash
# Backend
cd backend
npm install package-name

# Frontend
cd frontend
npm install package-name
```

### Debug Issues
```bash
# Backend - check network tab in browser dev tools
# Frontend - open browser console (F12)
# Check API calls in Network tab

# Use console.log() for debugging
```

## Next Steps After Setup

1. **Explore the Code** - Understand the structure
2. **Add Features** - Like post search, user follow, etc.
3. **Deploy** - Put it online using Heroku/Vercel
4. **Customize** - Change branding, colors, features
5. **Optimize** - Improve performance, add caching

## Useful Resources

- **MongoDB Docs**: https://docs.mongodb.com/
- **Express Docs**: https://expressjs.com/
- **React Docs**: https://react.dev/
- **Node.js Docs**: https://nodejs.org/docs/

## Getting Help

If you encounter issues:
1. Check the error message carefully
2. Search for the error online
3. Check the Troubleshooting section above
4. Review the README.md for more details
5. Check the code comments

## Happy Blogging! 🎉

You now have a fully functional blog platform. Start creating content and exploring the features!
