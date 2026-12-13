# MongoDB Database Setup Guide

## 1. Introduction

This project uses MongoDB Atlas as its cloud database to store task information. Mongoose is used to connect the Node.js application to MongoDB.

## 2. Create a MongoDB Atlas Account

1. Visit https://www.mongodb.com/cloud/atlas.
2. Create an account or sign in.
3. Create a free MongoDB cluster.
4. Give the cluster a name, such as `TodoCluster`.

## 3. Configure Database Access

1. Open the MongoDB Atlas dashboard.
2. Navigate to Database Access.
3. Create a database user with a username and password.
4. Save the credentials securely.

## 4. Configure Network Access

1. Navigate to Network Access.
2. Select Add Current IP Address.
3. Confirm the IP address and save the configuration.

## 5. Get the Connection String

1. Open the cluster and select Connect.
2. Choose Drivers.
3. Select Node.js.
4. Copy the provided connection string.
5. Replace the username, password, and other placeholders with the appropriate values.

## 6. Configure Environment Variables

Create a `.env` file in the project's root directory and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
NODE_ENV=development
```

Replace the connection string placeholder with your actual MongoDB Atlas connection string.

**Important:** Never upload or share your `.env` file publicly because it contains database credentials.

## 7. Run the Application

Install the project dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

When the connection is successful, the terminal should display a MongoDB connection message and the server's running port.

## 8. Database and Collection

The application uses the `todo_app` database. MongoDB creates the `tasks` collection automatically when the first task is inserted through the API.