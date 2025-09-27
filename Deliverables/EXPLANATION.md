# Technical Explanation

## Architectural Choices

### 1. Monorepo Structure with pnpm Workspaces
**Decision:** Used pnpm workspaces to manage both frontend and backend in a single repository.


**Structure:**
```
recruitment-platform/
├── backend/           # Express.js API server
├── frontend/          # React application
└── package.json       # Root workspace configuration
```

### 2. Technology Stack

**Backend:**
- **Express.js**: Lightweight, flexible Node.js framework
- **MongoDB + Mongoose**: NoSQL database with ODM for rapid prototyping
- **JWT**: Stateless authentication suitable for APIs
- **bcryptjs**: Industry-standard password hashing

**Frontend:**
- **React**: Component-based UI library
- **Vite**: Fast build tool and dev server
- **Tailwind CSS**: Utility-first CSS framework for rapid styling



### 3. API Design
**RESTful Architecture:**
- Clear resource-based URLs (`/api/register`, `/api/login`, `/api/profile`)
- Standard HTTP methods and status codes
- JSON request/response format
- Stateless design with JWT tokens

## Authentication and Security Measures

### 1. Password Security
```javascript
// Password hashing during registration
const hashedPassword = await bcrypt.hash(password, 10);

// Password verification during login
const isValidPassword = await bcrypt.compare(password, user.password);
```

**Security Features:**
- Passwords hashed with bcryptjs (salt rounds: 10)
- Original passwords never stored
- Secure password comparison

### 2. JWT Authentication
```javascript
// Token generation
const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET);

// Token verification
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```

**Security Features:**
- Stateless authentication
- Tokens contain minimal user information (only user ID)
- Secret key stored in environment variables
- Token required for protected routes

### 3. Input Validation
- Required field validation on both client and server
- Email format validation
- Password strength requirements (frontend)
- Mongoose schema validation

### 4. CORS Configuration
```javascript
app.use(cors()); // Allows cross-origin requests from frontend
```

### 5. Environment Variables
- JWT secret key
- Database connection string
- Sensitive configuration kept out of source code

## Error Handling Approach

### 1. Structured Error Responses
All API errors return consistent JSON format:
```json
{
  "error": "Descriptive error message"
}
```

### 2. HTTP Status Codes
- `400`: Bad Request (missing/invalid data)
- `401`: Unauthorized (authentication failed)
- `404`: Not Found (user doesn't exist)
- `409`: Conflict (email already exists)
- `500`: Internal Server Error (unexpected errors)

### 3. Error Handling Patterns

**Backend:**
```javascript
try {
  // Operation
} catch (error) {
  res.status(500).json({ error: 'Server error' });
}
```

**Frontend:**
```javascript
try {
  const response = await fetch(url, options);
  if (!response.ok) {
    const data = await response.json();
    setError(data.error);
  }
} catch (error) {
  setError('Network error');
}
```

### 4. Validation Errors
- Missing required fields
- Invalid email format
- Duplicate email registration
- Invalid credentials

## Suggestions for Scaling and Improvement

### 1. Database Scaling
**Current State:** Single MongoDB instance
**Improvements:**
- **Indexing**: Add indexes on frequently queried fields
- **Connection Pooling**: Configure mongoose connection pool
- **Replica Sets**: For high availability
- **Sharding**: For horizontal scaling with large datasets
