# BlogHub - Full-Stack Blog Platform

A modern, fully-featured blogging platform built with Node.js, Express, MongoDB, and React. Users can create posts, comment on articles, and interact with the community.

## 🎯 Features

### Authentication & User Management
- ✅ User registration with email validation
- ✅ Secure login with JWT authentication
- ✅ User profiles with bio and profile images
- ✅ Protected routes and API endpoints

### Blog Posts
- ✅ Create, read, update, and delete (CRUD) blog posts
- ✅ Rich post content with tags and featured images
- ✅ Post statistics (views, likes, comments count)
- ✅ Pagination for better performance
- ✅ User-specific post management

### Comments & Interaction
- ✅ Comment on blog posts
- ✅ Edit and delete your comments
- ✅ Like posts and comments
- ✅ Comment replies (nested comments)
- ✅ Real-time comment updates

### User Experience
- ✅ Responsive mobile-first design
- ✅ Modern, intuitive UI with smooth animations
- ✅ Form validation and error handling
- ✅ Loading states and user feedback
- ✅ Search and filter posts

## 📋 Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **express-validator** - Input validation

### Frontend
- **React 18** - UI library
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **Context API** - State management
- **date-fns** - Date formatting
- **CSS3** - Styling with animations

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud, e.g., MongoDB Atlas)
- npm or yarn

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd blog-platform/backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create .env file**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables** (edit `.env`)
   ```
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/blog-platform
   JWT_SECRET=your-super-secret-jwt-key-change-this
   ```

5. **Start MongoDB**
   ```bash
   # If using local MongoDB
   mongod
   
   # Or use MongoDB Atlas connection string in .env
   ```

6. **Start the server**
   ```bash
   npm run dev
   ```
   Server runs on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd blog-platform/frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create .env file** (optional)
   ```bash
   REACT_APP_API_URL=http://localhost:5000/api
   ```

4. **Start the development server**
   ```bash
   npm start
   ```
   App opens on `http://localhost:3000`

## 📚 API Documentation

### Authentication Endpoints

#### Register
```
POST /api/auth/register
Body: { username, email, password }
Returns: { token, user }
```

#### Login
```
POST /api/auth/login
Body: { email, password }
Returns: { token, user }
```

#### Get Current User
```
GET /api/auth/me
Headers: Authorization: Bearer {token}
Returns: { user }
```

#### Update Profile
```
PUT /api/auth/profile
Headers: Authorization: Bearer {token}
Body: { bio, profileImage }
Returns: { user }
```

### Posts Endpoints

#### Get All Posts (Paginated)
```
GET /api/posts?page=1&limit=10
Returns: { posts, pagination }
```

#### Get Single Post
```
GET /api/posts/:id
Returns: { post with author and comments }
```

#### Create Post
```
POST /api/posts
Headers: Authorization: Bearer {token}
Body: { title, content, excerpt, tags[], image }
Returns: { post }
```

#### Update Post
```
PUT /api/posts/:id
Headers: Authorization: Bearer {token}
Body: { title, content, excerpt, tags[], image }
Returns: { post }
```

#### Delete Post
```
DELETE /api/posts/:id
Headers: Authorization: Bearer {token}
Returns: { message }
```

#### Like Post
```
POST /api/posts/:id/like
Headers: Authorization: Bearer {token}
Returns: { likes, liked }
```

#### Get User Posts
```
GET /api/posts/user/:userId
Returns: { posts[] }
```

### Comments Endpoints

#### Get Comments for Post
```
GET /api/comments/post/:postId
Returns: { comments[] }
```

#### Create Comment
```
POST /api/comments
Headers: Authorization: Bearer {token}
Body: { content, post, parentComment }
Returns: { comment }
```

#### Update Comment
```
PUT /api/comments/:id
Headers: Authorization: Bearer {token}
Body: { content }
Returns: { comment }
```

#### Delete Comment
```
DELETE /api/comments/:id
Headers: Authorization: Bearer {token}
Returns: { message }
```

#### Like Comment
```
POST /api/comments/:id/like
Headers: Authorization: Bearer {token}
Returns: { likes, liked }
```

#### Reply to Comment
```
POST /api/comments/:id/reply
Headers: Authorization: Bearer {token}
Body: { content }
Returns: { reply }
```

## 🏗️ Project Structure

```
blog-platform/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   └── Comment.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── posts.js
│   │   └── comments.js
│   ├── middleware/
│   │   └── authenticate.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.js
    │   │   └── Navbar.css
    │   ├── contexts/
    │   │   └── AuthContext.js
    │   ├── pages/
    │   │   ├── HomePage.js
    │   │   ├── PostDetailPage.js
    │   │   ├── CreatePostPage.js
    │   │   ├── LoginPage.js
    │   │   ├── RegisterPage.js
    │   │   └── ProfilePage.js
    │   ├── services/
    │   │   └── api.js
    │   ├── App.js
    │   ├── App.css
    │   └── index.js
    ├── public/
    │   └── index.html
    ├── package.json
    └── .env.example
```

## 🎨 Design Features

- **Modern Gradient UI** - Beautiful gradient backgrounds and smooth transitions
- **Responsive Design** - Mobile-friendly layouts
- **Smooth Animations** - CSS animations for enhanced UX
- **Card-based Layout** - Clean card design for posts
- **Color Scheme** - Professional blue and purple gradients
- **Typography** - Custom fonts with excellent readability
- **Interactive Elements** - Hover effects and micro-interactions

## 🔐 Security Features

- **JWT Authentication** - Secure token-based authentication
- **Password Hashing** - Passwords hashed with bcryptjs
- **Input Validation** - Server-side validation for all inputs
- **Protected Routes** - Authorization middleware for protected endpoints
- **CORS** - Cross-Origin Resource Sharing configured
- **Environment Variables** - Sensitive data stored in .env

## 📈 Performance Optimizations

- **Pagination** - Posts loaded in pages to reduce load
- **Indexed Queries** - Database indexes for faster searches
- **Lazy Loading** - Images load on demand
- **Caching** - Token caching in localStorage
- **Minification** - Production builds minified

## 🐛 Testing the Application

1. **Register a new account**
   - Go to `/register`
   - Fill in username, email, and password
   - Click "Create Account"

2. **Create your first post**
   - Click the "Write" button in navbar
   - Fill in title, content, and optional tags
   - Click "Publish Post"

3. **Comment on posts**
   - Go to any post
   - Scroll to comments section
   - Write and post your comment

4. **Like posts and comments**
   - Click the heart icon on posts or comments

5. **Edit your profile**
   - Click your avatar in navbar
   - Select "Profile"
   - Update bio and profile image

## 🚀 Deployment

### Deploy Backend (Heroku/Railway/Render)

1. Push code to GitHub
2. Connect repository to hosting platform
3. Set environment variables
4. Deploy

### Deploy Frontend (Vercel/Netlify)

1. Set API URL in environment
2. Deploy to Vercel/Netlify
3. Configure domain (optional)

## 📝 Sample Data

```javascript
// Sample user
{
  username: "john_doe",
  email: "john@example.com",
  password: "securepassword123"
}

// Sample post
{
  title: "Learning Web Development",
  content: "Today I learned about...",
  tags: ["web", "development", "learning"],
  excerpt: "A beginner's guide to web development"
}

// Sample comment
{
  content: "Great post! Very informative.",
  post: "postId123",
  author: "userId456"
}
```

## 🔄 Workflow

1. **Authentication** → Register/Login
2. **Home Feed** → Browse all posts
3. **Create** → Write new post
4. **Read** → View full post with comments
5. **Interact** → Like and comment on posts
6. **Profile** → Manage your posts and bio

## 🤝 Contributing

Feel free to fork this project and add new features:
- Hashtag search
- Post scheduling
- Draft saving
- Email notifications
- Social sharing
- Advanced analytics

## 📄 License

MIT License - Feel free to use this project for learning or commercial purposes.

## 🆘 Troubleshooting

**Port already in use?**
```bash
# Change port in .env or kill process
lsof -i :5000
kill -9 <PID>
```

**MongoDB connection error?**
- Check MongoDB is running
- Verify connection string in .env
- Check firewall/network access

**CORS error?**
- Check API_URL in frontend .env
- Verify backend CORS configuration

**Token expired?**
- Clear localStorage and login again
- Token expires in 7 days by default

## 📞 Support

For issues and questions, please create an issue in the repository.

## 🎓 Learning Outcomes

By building this project, you'll learn:
- ✅ Full-stack development with MERN
- ✅ RESTful API design
- ✅ Database modeling with MongoDB
- ✅ Authentication and authorization
- ✅ Form handling and validation
- ✅ React Context for state management
- ✅ Responsive design with CSS
- ✅ Error handling and user feedback
- ✅ Git workflows and version control
- ✅ Deployment and DevOps basics

---

**Happy Blogging! 📝✨**
