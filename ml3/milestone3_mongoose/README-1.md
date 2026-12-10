# Node.js and MongoDB Practice Programs

## About

This repository contains Node.js practice programs and small applications covering Express.js, JavaScript modules, file handling, MongoDB, and Mongoose. The examples are organized into separate folders so each topic can be explored and run independently.

## Technologies

- JavaScript
- Node.js
- Express.js
- MongoDB Node.js Driver
- Mongoose

## Repository Structure

```text
node_codes/
├── empmgmtrest/              # Employee management REST API
├── importexportes6/          # JavaScript module import and export examples
├── milestone3_mongoClient/  # Task API using the MongoDB driver
├── milestone3_mongoose/     # Task API using Mongoose
├── myfirstnodeapp/           # Basic Express application
└── node_file_mongodb/        # File system and MongoDB examples
```

## Topics Covered

### 1. Basic Express Application

A simple server application built with Express.js.

### 2. JavaScript Modules

Examples demonstrating how JavaScript code can be organized using module exports and imports.

### 3. Employee Management REST API

An Express-based REST API that works with MongoDB for employee-related operations.

### 4. Task Management with MongoDB

A task-management API implemented using the MongoDB Node.js driver. The project includes separate route and controller files.

### 5. Task Management with Mongoose

A task-management API using Mongoose, with separate database configuration, model, route, and controller files.

### 6. File Handling

Examples for reading, writing, appending, and copying files, including stream-based file operations. The folder also contains MongoDB-related employee examples.

## Prerequisites

- Node.js and npm installed
- MongoDB Community Server installed and running for database examples
- A code editor such as Visual Studio Code
- Postman (optional, for testing REST API endpoints)

## Installation and Running

Each project is maintained in its own folder. Open a terminal in the folder you want to run.

1. Install the dependencies (where a `package.json` is available):

   ```bash
   npm install
   ```

2. Start the relevant JavaScript file. For example:

   ```bash
   node server.js
   ```

   For individual examples, run the required file, for example:

   ```bash
   node readdemo.js
   ```

The exact file to run depends on the example. Check the files in the selected folder before starting it. MongoDB must be running for programs that connect to a database. If a project uses a database connection string, configure it for your local MongoDB instance before running the program.

## Learning Outcomes

- Understand the basics of Node.js and Express.js.
- Create and organize JavaScript modules.
- Work with file system operations and streams.
- Understand REST API structure using routes and controllers.
- Connect Node.js applications to MongoDB.
- Perform database operations using the MongoDB driver and Mongoose.

## Author

Sankari
