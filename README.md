# Full-Stack Application

A complete full-stack application with FastAPI backend, SQLAlchemy ORM, JWT authentication, and React frontend.

## Project Structure

```
.
├── backend/              # FastAPI backend
│   ├── main.py          # Application entry point with API routes
│   ├── auth.py          # JWT authentication utilities
│   ├── config.py        # Configuration settings
│   ├── database.py      # Database setup
│   ├── models.py        # SQLAlchemy models (User, Item)
│   ├── schemas.py       # Pydantic schemas
│   ├── crud.py          # CRUD operations
│   ├── requirements.txt # Python dependencies
│   └── .env             # Environment variables
└── frontend/            # React frontend
    ├── public/
    ├── src/
    │   ├── App.js                    # Main component with auth state
    │   ├── components/
    │   │   ├── Login.js              # Login component
    │   │   ├── Register.js           # Registration component
    │   │   ├── ItemList.js           # Task management component
    │   │   ├── ItemList.css
    │   │   └── Auth.css              # Auth form styling
    │   └── services/
    │       ├── api.js                # API client with token auth
    │       └── authService.js        # Authentication service
    ├── package.json     # Dependencies
    └── .env             # Environment variables
```

## Features

- ✅ **JWT Token-Based Authentication** - Secure token generation and validation
- ✅ **User Registration & Login** - Complete auth flow with password hashing
- ✅ **Protected Routes** - API endpoints require authentication
- ✅ **User-specific Tasks** - Each user manages their own tasks
- ✅ **RESTful API** with FastAPI
- ✅ **SQLite Database** with SQLAlchemy ORM
- ✅ **React Frontend** with component-based UI
- ✅ **CORS** enabled for cross-origin requests
- ✅ **Token Storage** - JWT stored in localStorage on client
- ✅ **Automatic Token Injection** - Token included in all API requests
- ✅ **Error Handling** - Session management and logout on token expiration

## Getting Started

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment:
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

5. (Optional) Generate a secure secret key:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```
   Then update `SECRET_KEY` in `.env` with the generated key.

6. Run the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```

The API will be available at `http://localhost:8000`

API Documentation available at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

The application will open at `http://localhost:3000`

## Authentication Flow

### Registration
```bash
POST /register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

### Login
```bash
POST /token
Content-Type: application/x-www-form-urlencoded

username=john_doe&password=securepassword123
```

Returns:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

### Using the Token
Include the token in the `Authorization` header for protected endpoints:
```bash
GET /items
Authorization: Bearer <access_token>
```

## API Endpoints

### Authentication
- `POST /register` - Register a new user
- `POST /token` - Login and get access token
- `GET /users/me` - Get current user info (requires auth)

### Items (Tasks)
- `GET /items` - Get all items for current user (requires auth)
- `GET /items/{id}` - Get a single item (requires auth)
- `POST /items` - Create a new item (requires auth)
- `PUT /items/{id}` - Update an item (requires auth)
- `DELETE /items/{id}` - Delete an item (requires auth)

## Database Schema

### Users Table
- `id` (Integer, PK)
- `username` (String, Unique)
- `email` (String, Unique)
- `hashed_password` (String)
- `is_active` (Boolean)
- `created_at` (DateTime)

### Items Table
- `id` (Integer, PK)
- `title` (String)
- `description` (String)
- `completed` (Boolean)
- `user_id` (Integer, FK to users)
- `created_at` (DateTime)
- `updated_at` (DateTime)

## Environment Variables

### Backend (.env)
```
DATABASE_URL=sqlite:///./test.db
DEBUG=True
API_TITLE=Sample API
API_VERSION=1.0.0
SECRET_KEY=your-secret-key-change-this-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:8000
```

## Technology Stack

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - SQL toolkit and ORM
- **Pydantic** - Data validation
- **python-jose** - JWT token handling
- **Passlib** - Password hashing with bcrypt
- **Uvicorn** - ASGI server

### Frontend
- **React** - UI library
- **Axios** - HTTP client
- **CSS** - Styling

## Development

### Running Both Services

Terminal 1 (Backend):
```bash
cd backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
uvicorn main:app --reload
```

Terminal 2 (Frontend):
```bash
cd frontend
npm start
```

## Testing the Application

1. **Register a new user:**
   - Go to http://localhost:3000
   - Click "Go to Register"
   - Fill in the registration form
   - Submit

2. **Login:**
   - Enter your credentials
   - You'll be redirected to the task manager

3. **Create tasks:**
   - Add a task title and description
   - Click "Add Task"

4. **Manage tasks:**
   - Check tasks as complete
   - Edit tasks
   - Delete tasks

5. **Logout:**
   - Click "Logout" button in the header
   - You'll be returned to the login screen

## Security Notes

- **Always change the SECRET_KEY** in production:
  ```bash
  python -c "import secrets; print(secrets.token_hex(32))"
  ```
- **Use environment variables** for sensitive data
- **Enable HTTPS** in production
- **Set CORS origins** to specific domains instead of "*"
- **Use strong passwords** (enforce in registration)
- **Token expiration** is set to 30 minutes by default

## Building for Production

Backend:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Frontend:
```bash
npm run build
# Deploy the build/ directory to your web server
```

## License

This project is open source and available under the MIT License.
