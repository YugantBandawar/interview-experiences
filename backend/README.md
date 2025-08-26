# InterviewHub Backend API

A Node.js + Express + MongoDB backend API for the InterviewHub platform, where students can share and explore interview and online assessment experiences.

## 🚀 Features

- **User Authentication**: Register, login, and JWT-based authentication
- **Interview Experiences**: CRUD operations for sharing interview experiences
- **Advanced Filtering**: Search and filter experiences by company, role, year, difficulty
- **Pagination**: Efficient data loading with pagination support
- **Security**: Password hashing, JWT tokens, and protected routes

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Environment**: dotenv

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd interview-experiences/backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/interview_experiences
   JWT_SECRET=your_jwt_secret_here_change_this_in_production
   NODE_ENV=development
   ```

4. **Start MongoDB**
   Make sure MongoDB is running on your system:
   ```bash
   # On Windows
   net start MongoDB
   
   # On macOS/Linux
   sudo systemctl start mongod
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

## 📁 Project Structure

```
backend/
├── config/
│   └── db.js              # Database connection
├── middleware/
│   └── authMiddleware.js  # JWT authentication middleware
├── models/
│   ├── User.js           # User model
│   └── Experience.js     # Experience model
├── routes/
│   ├── auth.js           # Authentication routes
│   └── experiences.js    # Experience routes
├── .env                  # Environment variables
├── package.json          # Dependencies and scripts
├── server.js             # Main server file
└── README.md             # This file
```

## 🔌 API Endpoints

### Authentication Routes

#### Register User
- **POST** `/api/auth/register`
- **Body**: `{ "name": "John Doe", "email": "john@example.com", "password": "password123" }`
- **Response**: `{ "_id": "...", "name": "John Doe", "email": "john@example.com", "token": "..." }`

#### Login User
- **POST** `/api/auth/login`
- **Body**: `{ "email": "john@example.com", "password": "password123" }`
- **Response**: `{ "_id": "...", "name": "John Doe", "email": "john@example.com", "token": "..." }`

#### Get User Profile
- **GET** `/api/auth/profile`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: `{ "_id": "...", "name": "John Doe", "email": "john@example.com" }`

### Experience Routes

#### Get All Experiences
- **GET** `/api/experiences`
- **Query Parameters**:
  - `pageNumber`: Page number (default: 1)
  - `company`: Filter by company name
  - `role`: Filter by role
  - `year`: Filter by year
  - `difficulty`: Filter by difficulty (Easy/Medium/Hard)
  - `type`: Filter by type (Interview/OA)
  - `search`: Search in company, role, tips, and tags
- **Response**: `{ "experiences": [...], "page": 1, "pages": 5, "total": 50 }`

#### Get Single Experience
- **GET** `/api/experiences/:id`
- **Response**: Experience object with populated user

#### Create Experience
- **POST** `/api/experiences`
- **Headers**: `Authorization: Bearer <token>`
- **Body**:
  ```json
  {
    "name": "Anonymous",
    "company": "Google",
    "role": "Software Engineer",
    "year": 2024,
    "type": "Interview",
    "difficulty": "Hard",
    "rounds": [
      {
        "name": "Technical Round 1",
        "description": "DSA questions",
        "questions": ["Two Sum", "Valid Parentheses"],
        "tips": "Focus on time complexity"
      }
    ],
    "overallTips": "Practice coding on whiteboard",
    "tags": ["DSA", "System Design"]
  }
  ```

#### Update Experience
- **PUT** `/api/experiences/:id`
- **Headers**: `Authorization: Bearer <token>`
- **Body**: Same as create (partial updates supported)

#### Delete Experience
- **DELETE** `/api/experiences/:id`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: `{ "message": "Experience removed" }`

#### Like Experience
- **PUT** `/api/experiences/:id/like`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: `{ "likes": 42 }`

## 🔐 Authentication

Protected routes require a JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

## 📊 Database Models

### User Model
```javascript
{
  name: String (required),
  email: String (required, unique),
  password: String (required, hashed),
  createdAt: Date,
  updatedAt: Date
}
```

### Experience Model
```javascript
{
  user: ObjectId (ref: User, required),
  name: String (default: "Anonymous"),
  company: String (required),
  role: String (required),
  year: Number (required),
  type: String (enum: ["Interview", "OA"]),
  difficulty: String (enum: ["Easy", "Medium", "Hard"]),
  rounds: [{
    name: String (required),
    description: String (required),
    questions: [String],
    tips: String
  }],
  overallTips: String (required),
  tags: [String],
  likes: Number (default: 0),
  createdAt: Date,
  updatedAt: Date
}
```

## 🚀 Deployment

### Production Setup

1. **Set environment variables**:
   ```env
   NODE_ENV=production
   MONGO_URI=your_production_mongodb_uri
   JWT_SECRET=your_secure_jwt_secret
   PORT=5000
   ```

2. **Install dependencies**:
   ```bash
   npm install --production
   ```

3. **Start the server**:
   ```bash
   npm start
   ```

### Using PM2 (Recommended)
```bash
npm install -g pm2
pm2 start server.js --name "interviewhub-api"
pm2 save
pm2 startup
```

## 🧪 Testing

You can test the API using tools like:
- **Postman**
- **Insomnia**
- **cURL**

### Example cURL Commands

#### Register a user:
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"password123"}'
```

#### Login:
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password123"}'
```

#### Get experiences:
```bash
curl http://localhost:5000/api/experiences
```

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server with nodemon
- `npm start` - Start production server
- `npm test` - Run tests (not implemented yet)

### Code Style

- Use ES6+ features
- Follow Express.js best practices
- Use async/await for database operations
- Implement proper error handling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

---

**Built with ❤️ for the student community**
