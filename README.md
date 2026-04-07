# Backend API - Reusable Backend Files

A modern, type-safe Node.js backend starter built with Express.js and TypeScript. This project provides a solid foundation for building scalable APIs with user authentication, JWT tokens, and MongoDB integration.

## 🚀 Features

- **Express.js Server** - Fast and minimalist web framework
- **TypeScript** - Full type safety and better code maintainability
- **MongoDB & Mongoose** - Document database with schema validation
- **JWT Authentication** - Secure token-based authentication with access and refresh tokens
- **Password Security** - Bcrypt hashing with configurable salt rounds
- **CORS Support** - Cross-Origin Resource Sharing enabled
- **Error Handling** - Centralized error handling with custom `ApiError` class
- **API Response Formatting** - Standardized response format with `ApiResponse` class
- **Async Handler** - Clean error handling for async route handlers
- **Environment Configuration** - Dotenv support for environment variables
- **Code Formatting** - Prettier integration for consistent code style

## 📁 Project Structure

```
reuseable-backend-files/
├── src/
│   ├── app.ts                 # Express app configuration
│   ├── index.ts               # Server entry point
│   ├── controllers/
│   │   └── auth.controllers.ts    # Authentication logic
│   ├── db/
│   │   └── connectDB.ts           # MongoDB connection
│   ├── middlewares/
│   │   └── auth.middlewares.ts    # Authentication middleware
│   ├── models/
│   │   └── user.models.ts         # User schema and methods
│   ├── routes/
│   │   └── auth.routes.ts         # Authentication endpoints
│   ├── types/
│   │   ├── Api.types.ts           # API response types
│   │   ├── express.d.ts           # Express type extensions
│   │   ├── jwt.types.ts           # JWT payload types
│   │   └── userModel.types.ts     # User model types
│   └── utils/
│       ├── ApiError.ts            # Custom error handler
│       ├── ApiResponse.ts         # Standardized response format
│       ├── AsyncHandler.ts        # Async route wrapper
│       └── index.ts               # Utility exports
├── public/                    # Static files
│   └── temp/
├── .env                      # Environment variables (not committed)
├── .env.example              # Environment template
├── package.json              # Dependencies and scripts
├── tsconfig.json             # TypeScript configuration
├── .prettierrc                # Prettier configuration
├── LICENSE                   # ISC License
└── README.md                 # This file
```

## 📦 Dependencies

### Production
- **express** ^5.2.1 - Web framework
- **typescript** ^5.9.3 - Type safety
- **mongoose** ^9.1.5 - MongoDB ODM
- **jsonwebtoken** ^9.0.3 - JWT token generation
- **bcrypt** ^6.0.0 - Password hashing
- **cors** ^2.8.6 - CORS middleware
- **cookie-parser** ^1.4.7 - Cookie parsing
- **dotenv** ^17.2.3 - Environment variables

### Development
- **tsx** ^4.21.0 - TypeScript execution
- **ts-node** ^10.9.2 - TypeScript Node
- **nodemon** ^3.1.11 - File watcher
- **prettier** ^3.8.1 - Code formatter
- **@types/\*** - TypeScript type definitions

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd reuseable-backend-files
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Configure your `.env` file:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/your-database
   JWT_ACCESS_SECRET=your-access-token-secret
   JWT_REFRESH_SECRET=your-refresh-token-secret
   REACT_CLIENT_URL=http://localhost:3000
   ```

## 📝 Compilation and Execution

### Development Mode
Run the development server with hot reload:
```bash
npm run dev
```

### Build
Compile TypeScript to JavaScript:
```bash
npm run build
```

### Production
Run the compiled JavaScript:
```bash
npm start
```

### Code Formatting
Format code with Prettier:
```bash
npm run prettier
```

## 🔐 Authentication Flow

### User Registration
- **Endpoint**: `POST /api/v1/auth/signup`
- **Request Body**:
  ```json
  {
    "username": "user123",
    "email": "user@example.com",
    "password": "secure-password"
  }
  ```
- **Response**: User object with access and refresh tokens
- **Security**: Password is hashed with bcrypt (12 salt rounds)

### Token Generation
- **Access Token**: Short-lived token for API requests (expires based on JWT_ACCESS_SECRET)
- **Refresh Token**: Long-lived token stored in database for obtaining new access tokens
- Both tokens use HMAC-SHA256 algorithm

## 🗄️ Database Models

### User Model
```typescript
{
  username: String (required, trimmed),
  email: String (required, unique, lowercase),
  mobile_no: Number (optional, unique),
  password: String (required, not selected by default),
  isVerified: Boolean (default: false),
  refreshToken: String,
  timestamps: true (createdAt, updatedAt)
}
```

## 🛡️ Utility Classes

### ApiError
Custom error handler for consistent error responses:
```typescript
throw new ApiError(400, "Invalid input")
```

### ApiResponse
Standardized response format:
```typescript
new ApiResponse(200, data, "Success message")
```

### AsyncHandler
Wrapper for async route handlers to catch errors:
```typescript
router.post("/route", AsyncHandler(async (req, res) => { ... }))
```

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check - returns API status |
| POST | `/api/v1/auth/signup` | User registration |

## 🔧 Configuration

### CORS Configuration
The app is configured to accept requests from:
- Origin: `process.env.REACT_CLIENT_URL`
- Credentials: `true` (cookies allowed)

### Payload Limits
- JSON body limit: 16KB
- URL-encoded limit: unlimited

## 🎯 Best Practices

- **Type Safety**: Full TypeScript implementation for compile-time error detection
- **Error Handling**: Centralized error handling with custom error classes
- **Security**: Password hashing, CORS protection, secure token management
- **Code Quality**: Prettier for consistent formatting
- **Environment Isolation**: Environment variables for sensitive configuration

## 📚 Additional Resources

- [Express.js Documentation](https://expressjs.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [JWT Best Practices](https://tools.ietf.org/html/rfc7519)

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Vishal Jati**

---

## 🚦 Getting Started

1. Install dependencies: `npm install`
2. Configure `.env` with your MongoDB and JWT secrets
3. Run in development: `npm run dev`
4. Access API at `http://localhost:5000`

Happy coding! 🎉
