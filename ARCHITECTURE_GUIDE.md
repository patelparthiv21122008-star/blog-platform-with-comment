# 🏗️ BlogHub Architecture & Development Guide

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT SIDE                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │        React.js Frontend (Port 3000)                 │  │
│  │  ┌─────────┐  ┌─────────┐  ┌──────────────────────┐ │  │
│  │  │  Pages  │  │Components│  │ Auth Context & API   │ │  │
│  │  │  • Home │  │ • Navbar │  │ Services            │ │  │
│  │  │ • Posts │  │ • Cards  │  │                      │ │  │
│  │  │ • Login │  │ • Forms  │  │ localStorage: Token  │ │  │
│  │  │ • Auth  │  │          │  │                      │ │  │
│  │  └─────────┘  └─────────┘  └──────────────────────┘ │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓↑ (HTTP/REST API)
┌─────────────────────────────────────────────────────────────┐
│                       SERVER SIDE                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │      Express.js API Server (Port 5000)              │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │  │
│  │  │ Auth Routes  │  │ Post Routes  │  │Comment Rts │ │  │
│  │  │ • Register   │  │ • GET /posts │  │ • GET /c.  │ │  │
│  │  │ • Login      │  │ • POST /post │  │ • POST /c. │ │  │
│  │  │ • Get User   │  │ • PUT /post  │  │ • DELETE   │ │  │
│  │  │ • Update Pro │  │ • DELETE     │  │ • LIKE     │ │  │
│  │  └──────────────┘  └──────────────┘  └────────────┘ │  │
│  │          ↓↑ (Mongoose ORM)                           │  │
│  │  ┌──────────────────────────────────────────────┐   │  │
│  │  │    Authentication Middleware (JWT)          │   │  │
│  │  │    • Verify token for protected routes      │   │  │
│  │  │    • Add user to request object             │   │  │
│  │  └──────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓↑ (Mongoose)
┌─────────────────────────────────────────────────────────────┐
│                      DATABASE SIDE                           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         MongoDB (Local or Cloud Atlas)              │  │
│  │  Collections:                                        │  │
│  │  • users        { username, email, password, bio }  │  │
│  │  • posts        { title, content, author, likes }   │  │
│  │  • comments     { content, author, post, likes }    │  │
│  │                                                       │  │
│  │  Indexes: username, email, author, post             │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## Request/Response Flow

### Example: User Creates a Post

```
Frontend                          Backend                    Database
   │                               │                            │
   ├─── POST /api/posts ──────────>│                            │
   │    (title, content, tags)     │                            │
   │                               ├─ Verify JWT Token          │
   │                               │                            │
   │                               ├─ Validate Input            │
   │                               │                            │
   │                               ├──── INSERT post ──────────>│
   │                               │                            │
   │                               │<─── Return post doc ───────┤
   │                               │                            │
   │<──── { post object } ─────────┤                            │
   │                               │                            │
   └─ Update UI with new post      │                            │
```

---

## Component Tree

```
App
├── AuthProvider (Context)
│   ├── Navbar
│   │   ├── Brand Logo
│   │   ├── Nav Links
│   │   └── User Menu
│   │
│   └── Routes
│       ├── HomePage
│       │   ├── Hero Section
│       │   └── PostCard[] (Grid)
│       │       ├── Image
│       │       ├── Title
│       │       ├── Excerpt
│       │       ├── Author Info
│       │       └── Stats
│       │
│       ├── PostDetailPage
│       │   ├── Post Header
│       │   ├── Post Body
│       │   └── CommentsSection
│       │       ├── CommentForm
│       │       └── CommentList[]
│       │           ├── Comment
│       │           └── DeleteBtn
│       │
│       ├── CreatePostPage
│       │   └── PostForm
│       │       ├── Title Input
│       │       ├── Content Textarea
│       │       ├── Tags Input
│       │       └── Submit Button
│       │
│       ├── LoginPage
│       │   └── LoginForm
│       │
│       ├── RegisterPage
│       │   └── RegisterForm
│       │
│       └── ProfilePage
│           ├── Profile Header
│           ├── Edit Form
│           └── PostsTable
```

---

## Data Flow Diagram

```
User Action                API Call                    Response
    ↓                          ↓                            ↓
Register             POST /auth/register           ← JWT Token
    ↓                          ↓                            ↓
Login                POST /auth/login               ← JWT Token
    ↓                          ↓                            ↓
Store Token          localStorage.setItem()         ← Token saved
    ↓                          ↓                            ↓
Create Post          POST /api/posts                ← Post created
    ↓                    (headers: Auth: JWT)         
Browse Posts         GET /api/posts?page=1          ← Post array
    ↓                          ↓                            ↓
View Post            GET /api/posts/:id             ← Full post
    ↓                          ↓                            ↓
Add Comment          POST /api/comments             ← Comment added
    ↓                          ↓                            ↓
Like Post            POST /api/posts/:id/like       ← Like count
```

---

## Authentication Flow

```
Frontend                        Backend
    │                              │
    ├─── Email + Password ────────>│
    │                              │
    │                              ├─ Find user by email
    │                              │
    │                              ├─ Compare password hash
    │                              │
    │                              ├─ Generate JWT token
    │                              │  (userId + username)
    │                              │
    │<─── JWT Token ───────────────┤
    │                              │
    ├─ Store in localStorage       │
    │                              │
    ├─ Include in every request    │
    │  (Authorization: Bearer JWT) │
    │                              │
    └─ Use for protected routes    │
```

---

## File Organization Best Practices

### Backend Structure
```
routes/
├── auth.js          ← All auth endpoints
├── posts.js         ← All post endpoints
└── comments.js      ← All comment endpoints

models/
├── User.js          ← User schema & methods
├── Post.js          ← Post schema
└── Comment.js       ← Comment schema

middleware/
└── authenticate.js  ← JWT verification

server.js           ← Main app setup
```

### Frontend Structure
```
pages/
├── HomePage.js           ← Post list view
├── PostDetailPage.js     ← Single post + comments
├── CreatePostPage.js     ← Create post form
├── LoginPage.js          ← Login form
├── RegisterPage.js       ← Register form
└── ProfilePage.js        ← User profile

components/
└── Navbar.js            ← Navigation component

contexts/
└── AuthContext.js       ← Auth state

services/
└── api.js              ← API calls with axios
```

---

## State Management Pattern

```
AuthContext provides:
├── user          { id, username, email, bio, profileImage }
├── token         JWT token string
├── isAuthenticated Boolean
├── loading       Boolean (during auth check)
└── Methods
    ├── login()      → Sets token + user
    ├── register()   → Sets token + user
    ├── logout()     → Clears token + user
    └── updateProfile() → Updates user data
```

---

## API Response Format

### Success Response
```javascript
{
  "post": {
    "_id": "507f1f77bcf86cd799439011",
    "title": "My Blog Post",
    "content": "...",
    "author": { "_id": "...", "username": "john" },
    "likes": [...],
    "comments": [...],
    "createdAt": "2024-01-01T00:00:00Z"
  }
}
```

### Error Response
```javascript
{
  "message": "Validation failed",
  "error": "Title is required"
}
```

---

## Database Relations

```
┌─────────────┐         ┌──────────────┐
│    User     │         │     Post     │
├─────────────┤         ├──────────────┤
│ _id (PK)    │◄────────│ author (FK)  │
│ username    │1     ∞ │ likes (array)│
│ email       │         │ comments (FK)│
│ password    │         │              │
└─────────────┘         └──────────────┘
                              ▲
                              │
                        ┌─────────────┐
                        │   Comment   │
                        ├─────────────┤
                        │ _id         │
                        │ author (FK) │
                        │ post (FK)   │
                        │ likes       │
                        │ replies     │
                        └─────────────┘
```

---

## Security Considerations

```
Frontend Security:
├── Store JWT in localStorage (consider httpOnly for production)
├── Validate form inputs before submission
├── Protect routes with authentication checks
└── Clear data on logout

Backend Security:
├── Verify JWT on all protected routes
├── Hash passwords with bcryptjs
├── Validate all inputs server-side
├── Check user authorization (own posts/comments)
├── Use environment variables for secrets
└── Enable CORS only for trusted origins
```

---

## Error Handling Pattern

```
Frontend:
├── Try/Catch for API calls
├── Show user-friendly error messages
├── Store errors in component state
└── Clear errors after 3 seconds

Backend:
├── Validate input → 400 Bad Request
├── Not found → 404 Not Found
├── Unauthorized → 401 Unauthorized
├── Forbidden → 403 Forbidden
└── Server error → 500 Internal Error
```

---

## Performance Optimization

```
Database:
├── Indexes on: username, email, author, post
├── Pagination: 10 items per page
└── Limit queries to needed fields

Frontend:
├── Component memoization
├── Lazy load images
├── Minimize re-renders
└── Cache tokens

Backend:
├── Lean queries (select specific fields)
├── Populate only needed relations
├── Limit concurrent connections
└── Use compression middleware
```

---

## Development Workflow

```
1. Start Backend
   └─ npm run dev (in backend folder)

2. Start Frontend
   └─ npm start (in frontend folder)

3. Test Locally
   └─ http://localhost:3000

4. Check API
   └─ http://localhost:5000/api/health

5. Make Changes
   └─ Edit code, auto-reload

6. Test Features
   └─ Register → Create → Comment → Like

7. Commit Code
   └─ git add . && git commit -m "message"

8. Deploy
   └─ Push to GitHub → Auto-deploy
```

---

## Adding a New Feature: Step by Step

### Example: Add "Popular Posts" Section

**1. Backend**
```javascript
// routes/posts.js
router.get('/popular', async (req, res) => {
  const posts = await Post.find()
    .sort({ views: -1 })
    .limit(5)
    .populate('author');
  res.json(posts);
});
```

**2. Frontend API Service**
```javascript
// services/api.js
export const postsAPI = {
  getPopularPosts: () => api.get('/posts/popular')
};
```

**3. React Component**
```javascript
// pages/HomePage.js
const [popular, setPopular] = useState([]);

useEffect(() => {
  const fetchPopular = async () => {
    const res = await postsAPI.getPopularPosts();
    setPopular(res.data);
  };
  fetchPopular();
}, []);
```

**4. Add UI**
```jsx
<div className="popular-section">
  <h2>Trending Now</h2>
  {popular.map(post => (
    <PostCard key={post._id} post={post} />
  ))}
</div>
```

---

## Testing Checklist

- [ ] **Registration**: Create new account with valid email
- [ ] **Login**: Sign in with correct credentials
- [ ] **Validation**: Try invalid inputs (empty fields, wrong email)
- [ ] **Posts**: Create, read, update, delete posts
- [ ] **Comments**: Add, edit, delete comments
- [ ] **Likes**: Like/unlike posts and comments
- [ ] **Profile**: Update bio and profile image
- [ ] **Pagination**: Navigate through pages
- [ ] **Responsive**: Test on mobile, tablet, desktop
- [ ] **Edge Cases**: Network errors, expired tokens

---

## Common Debugging Tips

**Backend not responding:**
```bash
# Check if running
curl http://localhost:5000/api/health

# Check logs for errors
# Restart with npm run dev
```

**API calls failing:**
```javascript
// Add logging
console.log('Request:', req.body);
console.log('Response:', res.data);

// Check headers
console.log('Authorization:', req.headers.authorization);
```

**Frontend issues:**
```javascript
// Open browser console (F12)
// Check Network tab for API requests
// Look for CORS errors
// Check localStorage for token
```

---

## Production Deployment Checklist

- [ ] Update JWT_SECRET to strong value
- [ ] Set NODE_ENV=production
- [ ] Use MongoDB Atlas (cloud)
- [ ] Enable HTTPS on frontend
- [ ] Set proper CORS origins
- [ ] Add rate limiting
- [ ] Set up error logging
- [ ] Configure CDN for static files
- [ ] Use environment variables
- [ ] Test all features on staging

---

## Further Learning Resources

**MongoDB**
- https://docs.mongodb.com/manual/
- CRUD operations guide

**Express.js**
- https://expressjs.com/
- Middleware guide

**React**
- https://react.dev/
- Hooks documentation
- Context API guide

**JWT**
- https://jwt.io/
- Token structure and validation

---

**Start Building! Happy Coding! 🚀**
