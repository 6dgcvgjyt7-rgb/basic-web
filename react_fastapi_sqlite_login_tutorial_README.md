# Build a Simple Login App with React, FastAPI, SQLite, and Postman

## Goal

Build a local full-stack login prototype with:

```text
React frontend
FastAPI backend
SQLite database
Postman API testing
```

By the end, the app will support:

```text
Register a user
Log in a user
Store user records in SQLite
Store passwords as hashes, not plain text
Test backend APIs with Postman
Use a minimal React UI
```

The local URLs will be:

```text
Frontend: http://localhost:5173
Backend:  http://localhost:8000
Database: backend/users.db
```

---

## 1. What is being built?

The app has three main parts:

```text
React frontend  →  FastAPI backend  →  SQLite database
```

For this project:

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React | Shows the register/login forms |
| Backend | FastAPI | Handles API requests and login logic |
| Database | SQLite | Stores users |

The user interacts with the frontend. The frontend sends data to the backend. The backend talks to the database.

The frontend does **not** directly access the database.

Correct flow:

```text
React → FastAPI → SQLite
```

Incorrect flow:

```text
React → SQLite
```

---

## 2. What is the frontend?

The **frontend** is the part of the application the user sees and uses.

In this project, the frontend is the React app.

It includes:

```text
Email input
Password input
Register button
Login button
Success/error messages
Basic styling
```

The frontend runs in the browser:

```text
Chrome
Edge
Safari
Firefox
```

The frontend’s job is to:

```text
1. Display the page.
2. Collect user input.
3. Send requests to the backend.
4. Display the backend response.
```

For example, when a user submits the login form, React sends this JSON to the backend:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

React does **not** decide whether the password is correct. FastAPI does that.

---

## 3. What is the backend?

The **backend** is the server-side part of the application.

In this project, the backend is the FastAPI app.

The backend’s job is to:

```text
1. Receive requests from the frontend.
2. Validate incoming data.
3. Apply business logic.
4. Talk to the database.
5. Return a response.
```

For this login app, the backend will:

```text
Check whether an email is already registered.
Hash a password before saving it.
Save a new user in SQLite.
Find a user by email.
Verify a password during login.
Return success or error messages.
```

Example backend endpoint:

```text
POST /login
```

Example request:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Example success response:

```json
{
  "message": "Login successful",
  "email": "test@example.com"
}
```

Example error response:

```json
{
  "detail": "Invalid email or password"
}
```

Sensitive logic belongs in the backend, not the frontend.

---

## 4. What is the database?

The **database** stores data permanently.

In this project, the database is SQLite.

SQLite stores the database in a local file:

```text
users.db
```

The database will contain a `users` table.

Example:

| id | email | hashed_password |
|---:|---|---|
| 1 | test@example.com | `$2b$12$...` |

The password should never be stored in plain text.

Bad:

```text
secret123
```

Good:

```text
$2b$12$KIXa1f9B...
```

That long value is a password hash.

---

## 5. How the frontend and backend communicate

The frontend and backend communicate using HTTP.

In this project:

```text
React runs at:   http://localhost:5173
FastAPI runs at: http://localhost:8000
```

When the user logs in:

```text
Browser
  ↓
React form
  ↓
HTTP POST request
  ↓
FastAPI /login endpoint
  ↓
SQLite users table
  ↓
FastAPI response
  ↓
React message
```

Example HTTP request:

```http
POST /login
Content-Type: application/json
```

Request body:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Response body:

```json
{
  "message": "Login successful",
  "email": "test@example.com"
}
```

---

## 6. OSI model overview

The OSI model is a way to understand how data moves across a network.

For this tutorial, do not memorize every detail. The goal is to understand that a web app uses several layers underneath.

| Layer | Name | Simple meaning | Login app example |
|---:|---|---|---|
| 7 | Application | App-level protocols and data | HTTP, JSON, REST API |
| 6 | Presentation | Data formatting and encoding | JSON, encryption formats |
| 5 | Session | Managing communication sessions | Cookies or tokens later |
| 4 | Transport | Moving data between programs | TCP |
| 3 | Network | Moving data between machines | IP |
| 2 | Data Link | Local network transfer | Wi-Fi, Ethernet frames |
| 1 | Physical | Physical signals | Cables, radio waves |

Most of this project happens at **Layer 7: Application Layer**.

That is where these concepts live:

```text
HTTP
REST APIs
JSON
GET
POST
Status codes
```

Simplified view:

```text
Layer 7: HTTP request
Layer 4: TCP connection
Layer 3: IP routing
Layer 2: Wi-Fi/Ethernet
Layer 1: Physical signal
```

For this local project, both frontend and backend run on the same computer.

```text
localhost = this computer
```

The ports identify different programs:

| URL | Program |
|---|---|
| `http://localhost:5173` | React development server |
| `http://localhost:8000` | FastAPI backend server |

---

## 7. What is HTTP?

HTTP is the protocol the frontend uses to communicate with the backend.

Common HTTP methods:

| Method | Meaning | Used in this project? |
|---|---|---|
| GET | Read data | Yes |
| POST | Send/create data | Yes |
| PUT | Replace data | No |
| PATCH | Partially update data | No |
| DELETE | Delete data | No |

This app uses:

```text
GET /health
POST /register
POST /login
```

---

## 8. What is JSON?

JSON is a data format used between frontend and backend.

Example JSON:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

JSON looks similar to a Python dictionary.

Python dictionary:

```python
{
    "email": "test@example.com",
    "password": "secret123"
}
```

JSON:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

FastAPI receives JSON from React or Postman and converts it into Python objects.

---

## 9. What is a REST API?

A REST API exposes URLs called endpoints.

For this project:

| Endpoint | Purpose |
|---|---|
| `GET /health` | Check whether backend is running |
| `POST /register` | Create a new user |
| `POST /login` | Verify credentials |

Example:

```text
POST /register
```

Request:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Response:

```json
{
  "message": "User registered successfully"
}
```

---

## 10. Status codes

The backend uses HTTP status codes to tell the frontend what happened.

| Status code | Meaning | Example |
|---:|---|---|
| 200 | OK | Login successful |
| 201 | Created | User registered |
| 401 | Unauthorized | Invalid login |
| 409 | Conflict | Email already registered |
| 500 | Server error | Backend bug |

Examples:

```text
201 Created → registration worked
401 Unauthorized → login failed
409 Conflict → user already exists
```

---

## 11. What is CORS?

CORS stands for **Cross-Origin Resource Sharing**.

A browser uses CORS to decide whether JavaScript from one origin can call a backend on another origin.

These are different origins because the ports are different:

```text
http://localhost:5173
http://localhost:8000
```

FastAPI needs to allow the React frontend to call it.

That is why the backend will include this:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

In simple words:

```text
Allow requests from the React frontend.
```

---

## 12. FastAPI and Python type annotations

FastAPI uses Python type annotations heavily.

A type annotation tells Python, FastAPI, and the reader what kind of data is expected.

Example:

```python
def greet(name: str) -> str:
    return "Hello " + name
```

This means:

```text
name should be a string.
The function returns a string.
```

FastAPI uses annotations to:

```text
Validate request data
Convert incoming data
Generate API documentation
Show request schemas in /docs
Understand where values should come from
```

### Simple FastAPI annotation example

```python
@app.get("/hello")
def say_hello(name: str):
    return {"message": f"Hello {name}"}
```

FastAPI sees:

```python
name: str
```

and understands:

```text
This endpoint expects a string query parameter named name.
```

Example request:

```text
GET /hello?name=Alex
```

Example response:

```json
{
  "message": "Hello Alex"
}
```

### Request body annotation

In this project, registration uses this:

```python
def register_user(user_data: UserCreate, db: Session = Depends(get_db)):
```

Focus on:

```python
user_data: UserCreate
```

This means:

```text
The request body must match the UserCreate schema.
```

The schema is:

```python
class UserCreate(BaseModel):
    email: EmailStr
    password: str
```

So FastAPI expects JSON like:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

If `email` is missing or invalid, FastAPI automatically rejects the request.

### Database dependency annotation

This line will appear in the backend code:

```python
db: Session = Depends(get_db)
```

Breakdown:

```python
db: Session
```

means:

```text
db is expected to be a SQLAlchemy database session.
```

This part:

```python
Depends(get_db)
```

means:

```text
FastAPI should call get_db() and provide the result to the endpoint.
```

The full line:

```python
db: Session = Depends(get_db)
```

means:

```text
Before running this endpoint, FastAPI should create a database session and pass it in as db.
```

Then the endpoint can use:

```python
db.query(User)
db.add(new_user)
db.commit()
```

---

## 13. SQLAlchemy model vs Pydantic schema

This project uses two kinds of models.

This is a common source of confusion.

### SQLAlchemy model

File:

```text
models.py
```

Purpose:

```text
Defines the database table.
```

Example:

```python
class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True, nullable=False)
    hashed_password = Column(String, nullable=False)
```

This controls how data is stored in SQLite.

### Pydantic schema

File:

```text
schemas.py
```

Purpose:

```text
Defines the API request shape.
```

Example:

```python
class UserCreate(BaseModel):
    email: EmailStr
    password: str
```

This controls what data the API expects from React or Postman.

### Simple comparison

| File | Type | Purpose |
|---|---|---|
| `models.py` | SQLAlchemy model | Defines database table |
| `schemas.py` | Pydantic schema | Defines API input |

Easy memory rule:

```text
models.py  → database structure
schemas.py → API request structure
```

---

## 14. Three-day plan

### Day 1

Build the FastAPI backend.

Deliverable:

```text
GET /health works
POST /register works
POST /login works
```

### Day 2

Test the backend with Postman and inspect SQLite.

Deliverable:

```text
Postman collection works
SQLite database contains users
Passwords are hashed
```

### Day 3

Build the minimal React frontend and README.

Deliverable:

```text
Register from browser
Login from browser
README is ready
Demo script is practiced
```

---

## 15. Project structure

The final project will look like this:

```text
login-app/
  backend/
    main.py
    database.py
    models.py
    schemas.py
    auth.py
    requirements.txt
    users.db

  frontend/
    src/
      App.jsx
      App.css
      main.jsx

  README.md
```

---

# Day 1: Build the FastAPI backend

## 16. Create the project folders

Open a terminal.

Run:

```bash
mkdir login-app
cd login-app
mkdir backend
mkdir frontend
```

The project now looks like:

```text
login-app/
  backend/
  frontend/
```

Go into the backend folder:

```bash
cd backend
```

---

## 17. Create a Python virtual environment

A virtual environment keeps this project’s Python packages separate from other projects.

Run:

```bash
python -m venv venv
```

This creates:

```text
backend/venv/
```

Activate it.

On macOS or Linux:

```bash
source venv/bin/activate
```

On Windows PowerShell:

```powershell
venv\Scripts\Activate.ps1
```

On Windows Command Prompt:

```cmd
venv\Scripts\activate
```

After activation, the terminal may show:

```text
(venv)
```

That means the virtual environment is active.

---

## 18. Install backend packages

Run:

```bash
pip install fastapi uvicorn sqlalchemy passlib[bcrypt] pydantic[email]
```

Package purpose:

| Package | Purpose |
|---|---|
| `fastapi` | Creates the backend API |
| `uvicorn` | Runs the FastAPI app locally |
| `sqlalchemy` | Talks to SQLite |
| `passlib[bcrypt]` | Hashes and verifies passwords |
| `pydantic[email]` | Validates request data and email format |

Save the dependencies:

```bash
pip freeze > requirements.txt
```

---

## 19. Create backend files

Inside `backend`, create these files:

```text
main.py
database.py
models.py
schemas.py
auth.py
```

The backend folder should now look like:

```text
backend/
  venv/
  main.py
  database.py
  models.py
  schemas.py
  auth.py
  requirements.txt
```

---

## 20. Create `database.py`

Open:

```text
database.py
```

Paste:

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

DATABASE_URL = "sqlite:///./users.db"

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False}
)

SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)

Base = declarative_base()


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### Explanation

This line:

```python
DATABASE_URL = "sqlite:///./users.db"
```

means:

```text
Use SQLite.
Create a database file called users.db.
Place it in the backend folder.
```

This creates the database engine:

```python
engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False}
)
```

This creates database sessions:

```python
SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)
```

This creates a base class for database models:

```python
Base = declarative_base()
```

This function gives each API request a database session:

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## 21. Create `models.py`

Open:

```text
models.py
```

Paste:

```python
from sqlalchemy import Column, Integer, String
from database import Base


class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True, nullable=False)
    hashed_password = Column(String, nullable=False)
```

### Explanation

This defines a database table named:

```text
users
```

The table has:

| Column | Meaning |
|---|---|
| `id` | Unique user ID |
| `email` | User email |
| `hashed_password` | Hashed password |

The password column is called `hashed_password` because we do not store plain text passwords.

---

## 22. Create `schemas.py`

Open:

```text
schemas.py
```

Paste:

```python
from pydantic import BaseModel, EmailStr


class UserCreate(BaseModel):
    email: EmailStr
    password: str


class UserLogin(BaseModel):
    email: EmailStr
    password: str
```

### Explanation

These classes define the JSON shape the backend expects.

Registration expects:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Login expects:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

This annotation:

```python
email: EmailStr
```

means the value must look like a valid email address.

This annotation:

```python
password: str
```

means the password must be a string.

---

## 23. Create `auth.py`

Open:

```text
auth.py
```

Paste:

```python
from passlib.context import CryptContext

pwd_context = CryptContext(
    schemes=["bcrypt"],
    deprecated="auto"
)


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

### Explanation

This file handles password hashing.

This function hashes a password:

```python
def hash_password(password: str) -> str:
    return pwd_context.hash(password)
```

Example:

```text
secret123 → $2b$12$...
```

This function checks a typed password against a stored hash:

```python
def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

Example:

```text
Typed password: secret123
Stored hash:    $2b$12$...
Result:         True
```

Wrong password:

```text
Typed password: wrongpassword
Stored hash:    $2b$12$...
Result:         False
```

---

## 24. Create `main.py`

Open:

```text
main.py
```

Paste:

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.middleware.cors import CORSMiddleware
from sqlalchemy.orm import Session

from database import Base, engine, get_db
from models import User
from schemas import UserCreate, UserLogin
from auth import hash_password, verify_password

Base.metadata.create_all(bind=engine)

app = FastAPI(title="Login App API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.get("/health")
def health_check():
    return {"status": "ok"}


@app.post("/register", status_code=status.HTTP_201_CREATED)
def register_user(user_data: UserCreate, db: Session = Depends(get_db)):
    existing_user = db.query(User).filter(User.email == user_data.email).first()

    if existing_user:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Email already registered"
        )

    new_user = User(
        email=user_data.email,
        hashed_password=hash_password(user_data.password)
    )

    db.add(new_user)
    db.commit()
    db.refresh(new_user)

    return {
        "message": "User registered successfully",
        "user_id": new_user.id,
        "email": new_user.email
    }


@app.post("/login")
def login_user(user_data: UserLogin, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.email == user_data.email).first()

    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid email or password"
        )

    password_is_valid = verify_password(
        user_data.password,
        user.hashed_password
    )

    if not password_is_valid:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid email or password"
        )

    return {
        "message": "Login successful",
        "user_id": user.id,
        "email": user.email
    }
```

---

## 25. Understand `main.py`

### Imports

```python
from fastapi import FastAPI, Depends, HTTPException, status
```

| Import | Purpose |
|---|---|
| `FastAPI` | Creates the app |
| `Depends` | Injects dependencies such as database sessions |
| `HTTPException` | Returns API errors |
| `status` | Provides readable HTTP status code names |

### Create the database tables

```python
Base.metadata.create_all(bind=engine)
```

This creates the `users` table if it does not already exist.

### Create the FastAPI app

```python
app = FastAPI(title="Login App API")
```

This creates the backend application.

### Add CORS

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

This allows the React frontend to call the backend.

### Health endpoint

```python
@app.get("/health")
def health_check():
    return {"status": "ok"}
```

This creates:

```text
GET /health
```

It returns:

```json
{
  "status": "ok"
}
```

Purpose:

```text
Check whether the backend is running.
```

### Register endpoint

```python
@app.post("/register", status_code=status.HTTP_201_CREATED)
def register_user(user_data: UserCreate, db: Session = Depends(get_db)):
```

This creates:

```text
POST /register
```

It expects:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

This line checks whether the email already exists:

```python
existing_user = db.query(User).filter(User.email == user_data.email).first()
```

This returns an error if the email already exists:

```python
if existing_user:
    raise HTTPException(
        status_code=status.HTTP_409_CONFLICT,
        detail="Email already registered"
    )
```

This creates the new user:

```python
new_user = User(
    email=user_data.email,
    hashed_password=hash_password(user_data.password)
)
```

This saves the user:

```python
db.add(new_user)
db.commit()
db.refresh(new_user)
```

Meaning:

```text
db.add      → prepare to save
db.commit   → save to database
db.refresh  → reload user with generated ID
```

### Login endpoint

```python
@app.post("/login")
def login_user(user_data: UserLogin, db: Session = Depends(get_db)):
```

This creates:

```text
POST /login
```

It expects:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

This finds the user:

```python
user = db.query(User).filter(User.email == user_data.email).first()
```

If no user is found, it returns:

```json
{
  "detail": "Invalid email or password"
}
```

This verifies the password:

```python
password_is_valid = verify_password(
    user_data.password,
    user.hashed_password
)
```

If the password is wrong, it also returns:

```json
{
  "detail": "Invalid email or password"
}
```

Using the same error message for missing email and wrong password avoids revealing which emails are registered.

---

## 26. Run the backend

Make sure you are in:

```text
login-app/backend
```

Make sure the virtual environment is active.

Run:

```bash
uvicorn main:app --reload
```

Expected terminal output will include something like:

```text
Uvicorn running on http://127.0.0.1:8000
```

Open:

```text
http://localhost:8000/health
```

Expected response:

```json
{
  "status": "ok"
}
```

Open:

```text
http://localhost:8000/docs
```

You should see the FastAPI interactive docs.

---

## Day 1 checkpoint

Confirm:

```text
[ ] Backend server starts without errors.
[ ] http://localhost:8000/health returns {"status": "ok"}.
[ ] http://localhost:8000/docs opens.
[ ] /health, /register, and /login are visible in docs.
```

---

# Day 2: Test the backend with Postman

## 27. Why use Postman?

Postman lets you test the backend before building React.

This is useful because:

```text
If Postman works but React fails, the issue is likely in React, fetch, or CORS.
If Postman fails, the issue is likely in the backend.
```

---

## 28. Create a Postman collection

In Postman, create a collection named:

```text
Login App API
```

Add the following requests.

---

## 29. Postman Test 1: Health check

Method:

```text
GET
```

URL:

```text
http://localhost:8000/health
```

Body:

```text
None
```

Expected response:

```json
{
  "status": "ok"
}
```

Expected status:

```text
200 OK
```

This proves:

```text
The backend server is running.
```

---

## 30. Postman Test 2: Register a new user

Method:

```text
POST
```

URL:

```text
http://localhost:8000/register
```

In Postman:

```text
Body → raw → JSON
```

Body:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Expected response:

```json
{
  "message": "User registered successfully",
  "user_id": 1,
  "email": "test@example.com"
}
```

Expected status:

```text
201 Created
```

This proves:

```text
The backend can create a user.
The backend can save the user in SQLite.
The backend can hash the password.
```

---

## 31. Postman Test 3: Register the same user again

Send the same request again:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Expected response:

```json
{
  "detail": "Email already registered"
}
```

Expected status:

```text
409 Conflict
```

This proves:

```text
The backend prevents duplicate email accounts.
```

---

## 32. Postman Test 4: Login with correct password

Method:

```text
POST
```

URL:

```text
http://localhost:8000/login
```

Body:

```json
{
  "email": "test@example.com",
  "password": "secret123"
}
```

Expected response:

```json
{
  "message": "Login successful",
  "user_id": 1,
  "email": "test@example.com"
}
```

Expected status:

```text
200 OK
```

This proves:

```text
The backend can find a user by email.
The backend can verify a password hash.
```

---

## 33. Postman Test 5: Login with wrong password

Body:

```json
{
  "email": "test@example.com",
  "password": "wrongpassword"
}
```

Expected response:

```json
{
  "detail": "Invalid email or password"
}
```

Expected status:

```text
401 Unauthorized
```

This proves:

```text
The backend rejects incorrect passwords.
```

---

## 34. Postman Test 6: Login with unknown email

Body:

```json
{
  "email": "unknown@example.com",
  "password": "secret123"
}
```

Expected response:

```json
{
  "detail": "Invalid email or password"
}
```

Expected status:

```text
401 Unauthorized
```

This proves:

```text
The backend rejects users who do not exist.
```

---

## 35. Inspect the SQLite database

After registering a user, this file should exist:

```text
backend/users.db
```

Open it with a SQLite viewer such as DB Browser for SQLite.

Look for:

```text
users
```

Expected columns:

```text
id
email
hashed_password
```

Expected row:

| id | email | hashed_password |
|---:|---|---|
| 1 | test@example.com | long bcrypt hash |

Important:

```text
The email should be readable.
The password should not be readable.
The password should appear as a long hash.
```

A good demo explanation:

```text
The users are stored in SQLite. The password is stored as a bcrypt hash, not plain text.
```

---

## Day 2 checkpoint

Confirm:

```text
[ ] GET /health works in Postman.
[ ] POST /register creates a user.
[ ] Duplicate registration returns 409.
[ ] POST /login works with correct password.
[ ] POST /login fails with wrong password.
[ ] users.db exists.
[ ] Password is stored as a hash.
```

---

# Day 3: Build the minimal React frontend

## 36. React goal for this project

React will only do this:

```text
1. Show input fields.
2. Remember what the user typed.
3. Send data to FastAPI.
4. Show success or error messages.
```

Avoid these for the first version:

```text
React Router
Redux
Context API
Tailwind
Component libraries
Advanced CSS
JWT storage
Protected routes
```

---

## 37. Create the React app

Open a new terminal.

Go to the main project folder:

```bash
cd login-app
```

You should see:

```text
backend/
frontend/
```

Create the React app:

```bash
npm create vite@latest frontend -- --template react
```

If asked to proceed, choose yes.

If asked about overwriting the existing empty `frontend` folder, choose the option that allows the setup to continue.

Go into the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

You should see the default Vite React page.

---

## 38. Minimal React concepts

Only four React concepts are needed.

### Component

A component is a function that returns UI.

Example:

```jsx
function App() {
  return <h1>Hello</h1>;
}
```

Meaning:

```text
Display a heading that says Hello.
```

### State

State is data React remembers.

Example:

```jsx
const [email, setEmail] = useState("");
```

Meaning:

```text
email is the current value.
setEmail updates the value.
useState("") starts it as an empty string.
```

### Event

An event is something the user does.

Examples:

```text
Typing into a field
Clicking a button
Submitting a form
```

React examples:

```jsx
onChange={...}
onSubmit={...}
```

### Fetch

`fetch` sends HTTP requests from JavaScript.

Example:

```jsx
fetch("http://localhost:8000/login", {
  method: "POST"
});
```

Meaning:

```text
Send a POST request to the backend login endpoint.
```

---

## 39. Replace `App.jsx`

Open:

```text
frontend/src/App.jsx
```

Delete everything.

Paste:

```jsx
import { useState } from "react";
import "./App.css";

function App() {
  const [registerEmail, setRegisterEmail] = useState("");
  const [registerPassword, setRegisterPassword] = useState("");

  const [loginEmail, setLoginEmail] = useState("");
  const [loginPassword, setLoginPassword] = useState("");

  const [message, setMessage] = useState("");

  async function handleRegister(event) {
    event.preventDefault();

    setMessage("Registering user...");

    try {
      const response = await fetch("http://localhost:8000/register", {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          email: registerEmail,
          password: registerPassword
        })
      });

      const data = await response.json();

      if (!response.ok) {
        setMessage(data.detail || "Registration failed");
        return;
      }

      setMessage(data.message);
      setRegisterEmail("");
      setRegisterPassword("");
    } catch (error) {
      setMessage("Could not connect to backend");
    }
  }

  async function handleLogin(event) {
    event.preventDefault();

    setMessage("Logging in...");

    try {
      const response = await fetch("http://localhost:8000/login", {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          email: loginEmail,
          password: loginPassword
        })
      });

      const data = await response.json();

      if (!response.ok) {
        setMessage(data.detail || "Login failed");
        return;
      }

      setMessage(`${data.message}. Welcome, ${data.email}`);
      setLoginEmail("");
      setLoginPassword("");
    } catch (error) {
      setMessage("Could not connect to backend");
    }
  }

  return (
    <div className="container">
      <h1>Login App</h1>

      <div className="card">
        <h2>Register</h2>

        <form onSubmit={handleRegister}>
          <label>Email</label>
          <input
            type="email"
            value={registerEmail}
            onChange={(event) => setRegisterEmail(event.target.value)}
            required
          />

          <label>Password</label>
          <input
            type="password"
            value={registerPassword}
            onChange={(event) => setRegisterPassword(event.target.value)}
            required
          />

          <button type="submit">Register</button>
        </form>
      </div>

      <div className="card">
        <h2>Login</h2>

        <form onSubmit={handleLogin}>
          <label>Email</label>
          <input
            type="email"
            value={loginEmail}
            onChange={(event) => setLoginEmail(event.target.value)}
            required
          />

          <label>Password</label>
          <input
            type="password"
            value={loginPassword}
            onChange={(event) => setLoginPassword(event.target.value)}
            required
          />

          <button type="submit">Login</button>
        </form>
      </div>

      {message && <p className="message">{message}</p>}
    </div>
  );
}

export default App;
```

---

## 40. Understand the React code

### Import state

```jsx
import { useState } from "react";
```

This lets React remember changing values.

### Register state

```jsx
const [registerEmail, setRegisterEmail] = useState("");
const [registerPassword, setRegisterPassword] = useState("");
```

This stores the register form values.

### Login state

```jsx
const [loginEmail, setLoginEmail] = useState("");
const [loginPassword, setLoginPassword] = useState("");
```

This stores the login form values.

### Message state

```jsx
const [message, setMessage] = useState("");
```

This stores the message shown to the user.

Examples:

```text
User registered successfully
Login successful
Invalid email or password
Could not connect to backend
```

### Form submit

```jsx
<form onSubmit={handleRegister}>
```

This means:

```text
When the register form is submitted, run handleRegister.
```

### Prevent page refresh

```jsx
event.preventDefault();
```

This stops the browser from refreshing the page.

Without this, submitting the form would reload the page.

### Send request to backend

```jsx
const response = await fetch("http://localhost:8000/register", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    email: registerEmail,
    password: registerPassword
  })
});
```

This sends JSON to FastAPI.

The JSON looks like:

```json
{
  "email": "the email typed by the user",
  "password": "the password typed by the user"
}
```

### Read backend response

```jsx
const data = await response.json();
```

This converts the backend response into a JavaScript object.

Example backend response:

```json
{
  "message": "User registered successfully"
}
```

Then React can use:

```jsx
data.message
```

### Handle backend errors

```jsx
if (!response.ok) {
  setMessage(data.detail || "Registration failed");
  return;
}
```

This means:

```text
If the backend returns an error, show the error message.
```

For duplicate registration, FastAPI returns:

```json
{
  "detail": "Email already registered"
}
```

React displays:

```text
Email already registered
```

---

## 41. Replace `App.css`

Open:

```text
frontend/src/App.css
```

Delete everything.

Paste:

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.container {
  max-width: 420px;
  margin: 40px auto;
  padding: 16px;
}

h1 {
  text-align: center;
}

.card {
  background: white;
  padding: 20px;
  margin-bottom: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

form {
  display: flex;
  flex-direction: column;
}

label {
  margin-top: 12px;
  margin-bottom: 4px;
}

input {
  padding: 10px;
  font-size: 16px;
}

button {
  margin-top: 16px;
  padding: 10px;
  font-size: 16px;
  cursor: pointer;
}

.message {
  background: white;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

This styling is intentionally simple.

Goal:

```text
Readable form
Readable buttons
Readable messages
```

---

## 42. Check `main.jsx`

Open:

```text
frontend/src/main.jsx
```

It should look like this:

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

Simple explanation:

```text
This file tells React to display the App component on the page.
```

---

## 43. Run backend and frontend together

You need two terminals.

### Terminal 1: Backend

Go to:

```text
login-app/backend
```

Activate the virtual environment if needed.

Run:

```bash
uvicorn main:app --reload
```

Backend:

```text
http://localhost:8000
```

### Terminal 2: Frontend

Go to:

```text
login-app/frontend
```

Run:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

Open:

```text
http://localhost:5173
```

---

## 44. Test the full app from the browser

### Test 1: Register a user

In the register form:

```text
Email: browser@example.com
Password: secret123
```

Click:

```text
Register
```

Expected message:

```text
User registered successfully
```

What happened:

```text
React sent POST /register.
FastAPI hashed the password.
FastAPI saved the user in SQLite.
FastAPI returned success.
React displayed the message.
```

### Test 2: Register the same user again

Use:

```text
Email: browser@example.com
Password: secret123
```

Expected message:

```text
Email already registered
```

What happened:

```text
FastAPI checked the database.
It found an existing user.
It returned a 409 error.
React displayed the error.
```

### Test 3: Login with correct password

In the login form:

```text
Email: browser@example.com
Password: secret123
```

Expected message:

```text
Login successful. Welcome, browser@example.com
```

What happened:

```text
React sent POST /login.
FastAPI found the user.
FastAPI verified the password hash.
FastAPI returned success.
React displayed the message.
```

### Test 4: Login with wrong password

Use:

```text
Email: browser@example.com
Password: wrongpassword
```

Expected message:

```text
Invalid email or password
```

What happened:

```text
FastAPI found the user.
FastAPI checked the password.
The password did not match.
FastAPI returned 401.
React displayed the error.
```

---

## 45. Common errors and fixes

### Error: `ModuleNotFoundError: No module named 'fastapi'`

Cause:

```text
The virtual environment is not active, or packages were not installed.
```

Fix:

```bash
cd backend
source venv/bin/activate
pip install -r requirements.txt
```

On Windows:

```cmd
cd backend
venv\Scripts\activate
pip install -r requirements.txt
```

### Error: Backend does not start

Check:

```text
Are you inside login-app/backend?
Is the virtual environment active?
Is main.py in the backend folder?
Did you copy all files correctly?
```

Run:

```bash
uvicorn main:app --reload
```

### Error: `Could not connect to backend`

Cause:

```text
React cannot reach FastAPI.
```

Check:

```text
Is FastAPI running?
Is it running on port 8000?
Can you open http://localhost:8000/health?
```

### Error: CORS error in browser console

Cause:

```text
React and FastAPI are on different origins.
```

Check this in `main.py`:

```python
allow_origins=["http://localhost:5173"]
```

Also confirm React is running at:

```text
http://localhost:5173
```

### Error: `Email already registered`

This usually means the app is working correctly.

Fix:

```text
Use a different email address.
```

For a clean start, delete:

```text
backend/users.db
```

Then restart FastAPI.

### Error: Port 8000 already in use

Cause:

```text
Another backend server is already running.
```

Fix:

```text
Stop the old backend terminal.
```

Alternative:

```bash
uvicorn main:app --reload --port 8001
```

But then React must call:

```text
http://localhost:8001
```

For this tutorial, keep port `8000`.

---

## 46. Demo script

Use this order for the demo.

### Step 1: Start backend

```bash
cd backend
uvicorn main:app --reload
```

Open:

```text
http://localhost:8000/docs
```

Say:

```text
This is the FastAPI backend. It exposes three endpoints: /health, /register, and /login.
```

### Step 2: Show Postman tests

Run:

```text
GET /health
POST /register
POST /login
```

Say:

```text
I tested the backend independently in Postman before connecting the React frontend.
```

### Step 3: Show SQLite database

Open:

```text
backend/users.db
```

Say:

```text
The users are stored in SQLite. The password is stored as a bcrypt hash, not plain text.
```

### Step 4: Start frontend

```bash
cd frontend
npm run dev
```

Open:

```text
http://localhost:5173
```

Say:

```text
This is a minimal React frontend. It collects email and password, sends JSON requests to FastAPI, and displays the backend response.
```

### Step 5: Register and login from UI

Register:

```text
demo@example.com
secret123
```

Login:

```text
demo@example.com
secret123
```

Say:

```text
The frontend uses fetch to send JSON requests to the backend.
```

---

## 47. What to be able to explain

### Frontend, backend, database

```text
The frontend is the browser-based React app.
The backend is the FastAPI server that handles API requests.
The database is SQLite, where user records are stored.
```

### Register flow

```text
User enters email and password
↓
React sends POST /register
↓
FastAPI receives JSON
↓
FastAPI validates the request using Pydantic
↓
FastAPI checks if email already exists
↓
FastAPI hashes the password
↓
FastAPI saves the user in SQLite
↓
FastAPI returns success
↓
React displays the success message
```

### Login flow

```text
User enters email and password
↓
React sends POST /login
↓
FastAPI receives JSON
↓
FastAPI finds the user by email
↓
FastAPI verifies the password against the stored hash
↓
FastAPI returns success or error
↓
React displays the result
```

### FastAPI annotations

```text
FastAPI uses Python type annotations to understand request data.
UserCreate tells FastAPI what the register request body should look like.
UserLogin tells FastAPI what the login request body should look like.
Session = Depends(get_db) tells FastAPI to provide a database session.
```

### OSI model connection

```text
Most of this project is at the Application Layer.
React sends HTTP requests.
FastAPI receives HTTP requests.
JSON is the data format.
TCP/IP and lower network layers handle the transport underneath.
```

---

## 48. Final checklist

### Day 1 checklist

```text
[ ] Created login-app folder
[ ] Created backend folder
[ ] Created Python virtual environment
[ ] Installed backend packages
[ ] Created database.py
[ ] Created models.py
[ ] Created schemas.py
[ ] Created auth.py
[ ] Created main.py
[ ] Started FastAPI server
[ ] Opened http://localhost:8000/health
[ ] Opened http://localhost:8000/docs
```

### Day 2 checklist

```text
[ ] Created Postman collection
[ ] Tested GET /health
[ ] Tested POST /register
[ ] Tested duplicate registration
[ ] Tested POST /login with correct password
[ ] Tested POST /login with wrong password
[ ] Opened users.db
[ ] Confirmed password is hashed
```

### Day 3 checklist

```text
[ ] Created React app with Vite
[ ] Replaced App.jsx
[ ] Replaced App.css
[ ] Started React app
[ ] Registered a user from browser
[ ] Logged in from browser
[ ] Tested wrong password from browser
[ ] Created README.md
[ ] Practiced demo script
```

---

## 49. Keep out of scope for the first version

Do not add these before the basic app works:

```text
JWT tokens
Protected routes
Logout
Forgot password
Email verification
Docker
Deployment
Tailwind
React Router
Redux
Complex UI
```

These can be mentioned as future improvements:

```text
Next steps would be adding JWT authentication, protected routes, logout, password rules, email verification, and deployment.
```

---

## Final success criteria

The project is successful when all of these are true:

```text
The backend runs locally.
Postman can test all endpoints.
SQLite stores registered users.
Passwords are hashed.
The React page can register a user.
The React page can log in a user.
The README explains how to run the app.
The demo explanation is clear.
```
