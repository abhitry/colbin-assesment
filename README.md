### Find all Deliverables including API documentation and Database schema and explantion in the Deliverables folder 


### Setup Steps
pnpm install

docker run -d \
--name recruitment-mongo \
-p 27017:27017 \
-e MONGO_INITDB_DATABASE=recruitment \
mongo:7

env
MONGODB_URL=mongodb://localhost:27017/recruitment
JWT_SECRET=secret
PORT=3001


pnpm dev


This starts:
- Backend API on http://localhost:3001
- Frontend React app on http://localhost:3000



```javascript
{
  _id: ObjectId,
  email: String (unique, required),
  password: String (hashed, required),
  fullName: String (required),
  createdAt: Date (default: now)
}
```

## API Documentation

### POST /api/register
Register a new user.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "fullName": "John Doe"
}
```

**Response:**
```json
{
  "token": "jwt_token_here",
  "user": {
    "id": "mongodb_object_id",
    "email": "user@example.com",
    "fullName": "John Doe"
  }
}
```

### POST /api/login
Authenticate user.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

### GET /api/profile
Get user profile (requires Authorization header).

**Headers:**
```
Authorization: Bearer <jwt_token>
```

## Authentication Flow

1. User registers/logs in with credentials
2. Server hashes password with bcryptjs
3. JWT token generated with user ID
4. Frontend stores token in localStorage
5. Token sent in Authorization header for protected routes

## Error Handling

- **400**: Missing required fields
- **401**: Invalid credentials or token
- **404**: User not found
- **409**: Email already exists
- **500**: Server errors

## Security Measures

- Password hashing with bcryptjs
- JWT tokens for authentication
- Input validation
- CORS enabled
- Environment variables for secrets

## Scaling Suggestions
Add indexes, connection pooling, replica sets
Load balancing