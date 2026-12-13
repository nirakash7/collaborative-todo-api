# Collaborative To-Do List REST API

## 1. Project Overview

The Collaborative To-Do List REST API is a backend application developed using Node.js, Express.js, and MongoDB. It allows users to create, view, update, and delete tasks through RESTful API endpoints.

## 2. Technologies Used

- Node.js – JavaScript runtime environment.
- Express.js – Backend web framework.
- MongoDB Atlas – Cloud database.
- Mongoose – Object Data Modeling (ODM).
- REST Client – API testing in Visual Studio Code.

## 3. Features

- Create new tasks.
- Retrieve all tasks.
- Retrieve a specific task using its ID.
- Update existing tasks.
- Delete tasks.
- Filter tasks by completion status.
- Validate task titles.
- Handle errors using global middleware.
- Store task information persistently in MongoDB.

## 4. Installation and Setup

### Requirements

- Node.js and npm
- MongoDB Atlas account
- Visual Studio Code

### Installation

Clone the repository:

```bash
git clone https://github.com/nirakash7/collaborative-todo-api.git
```

Navigate to the project directory:

```bash
cd collaborative-todo-api
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the root directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
NODE_ENV=development
```

Start the development server:

```bash
npm run dev
```

The API will run at:

`http://localhost:5000`

## 5. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Create a task |
| GET | /api/tasks | Retrieve all tasks |
| GET | /api/tasks/:id | Retrieve a task by ID |
| PATCH | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |
| GET | /api/tasks?completed=true | Retrieve completed tasks |

## 6. Task Data Structure

Each task contains:

- title: Required string, maximum 100 characters.
- description: Optional string.
- isCompleted: Boolean, defaults to false.
- dueDate: Optional date.
- createdAt: Automatically generated timestamp.
- updatedAt: Automatically generated timestamp.

## 7. Error Handling

The application handles invalid task data, invalid MongoDB IDs, missing tasks, invalid JSON, and unexpected server errors using appropriate HTTP status codes.

## 8. Testing

The API was tested using the REST Client extension in Visual Studio Code. Testing included creating, retrieving, updating, deleting, filtering tasks, and checking invalid inputs.

## 9. Author

Developed as an undergraduate Information Technology project.