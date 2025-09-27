# Database Schema

## Overview
The application uses MongoDB as the primary database with Mongoose ODM for schema definition and validation.

## Collections

### Users Collection
**Collection Name:** `users`

**Schema Definition:**
```javascript
const userSchema = new mongoose.Schema({
  email: { 
    type: String, 
    required: true, 
    unique: true 
  },
  password: { 
    type: String, 
    required: true 
  },
  fullName: { 
    type: String, 
    required: true 
  },
  createdAt: { 
    type: Date, 
    default: Date.now 
  }
});
```

**Indexes:**
- Primary index on `_id` (automatic)
- Unique index on `email` field

**Sample Document:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "email": "john.doe@example.com",
  "password": "$2a$10$N9qo8uLOickgx2ZMRZoMye...",
  "fullName": "John Doe",
  "createdAt": "2024-01-15T10:30:00.000Z"
}
```

## Data Validation

### Application Level (Mongoose)
- **Email**: Required, unique, string type
- **Password**: Required, string type (minimum 6 characters in frontend)
- **Full Name**: Required, string type
- **Created At**: Auto-generated timestamp

### Database Level (MongoDB)
- Unique constraint on email field
- Required field validation
- Type validation for all fields

## Security Considerations

### Password Storage
- Passwords are hashed using bcryptjs with salt rounds of 10
- Original passwords are never stored in the database
- Password comparison is done using bcrypt.compare()

### Data Integrity
- Email uniqueness enforced at database level
- Required field validation prevents incomplete records
- Mongoose schema validation ensures data types

## Connection Configuration
```javascript
mongoose.connect(process.env.MONGODB_URL)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB connection error:', err));
```
