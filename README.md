# Task Management Backend

A RESTful backend system for task management, built with **Node.js**, **Express**, **MongoDB**, and **JWT authentication**. This project demonstrates backend API design, database modeling, authentication, authorization, and modular server architecture.

## Features

- User registration and login
- Password hashing with bcrypt
- JWT-based authentication
- Create, read, update, and delete tasks
- User-specific task access control
- MongoDB schema design with Mongoose
- Modular MVC-style project structure

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcryptjs
- dotenv

## Project Structure

```text
src/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   └── taskController.js
├── middleware/
│   └── authMiddleware.js
├── models/
│   ├── Task.js
│   └── User.js
├── routes/
│   ├── authRoutes.js
│   └── taskRoutes.js
├── app.js
└── server.js
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/task-management-backend.git
cd task-management-backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create environment file

Copy `.env.example` to `.env` and update the values:

```bash
cp .env.example .env
```

### 4. Start MongoDB

Make sure MongoDB is running locally or replace `MONGO_URI` with your MongoDB Atlas connection string.

### 5. Run the server

```bash
npm run dev
```

Server will run on:

```text
http://localhost:5000
```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Get all tasks for logged-in user |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

## Example Task Request

```json
{
  "title": "Finish resume project",
  "description": "Build backend project and upload to GitHub",
  "status": "in-progress",
  "priority": "high"
}
```

## Resume Description

**Task Management Backend (Node.js, MongoDB)**

- Designed and built a RESTful backend system using Node.js, Express, and MongoDB.
- Implemented JWT authentication and authorization for secure user access.
- Developed CRUD APIs for task management with user-specific data control.
- Structured the codebase using modular MVC architecture for maintainability.

## Author

Yan Lisong
