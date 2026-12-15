# Week 4 – Full Stack Student Management System

React + Node.js + Express + MySQL student management application with CRUD and search.

## Setup
1. Start your MySQL server and open MySQL Workbench.
2. Open and execute `server/database/student_management.sql`.
3. Copy `server/.env.example` to `server/.env`. Set DB_USER and DB_PASSWORD to your MySQL credentials. If root has no password, keep DB_PASSWORD blank.
4. Open a terminal in this project root and run:
   ```bash
   npm install
   npm run install:all
   npm run dev
   ```
5. Open http://localhost:5173

Backend: http://localhost:5000
Health check: http://localhost:5000/api/health

## Features
- Add, list, view, edit and delete students
- Search by name, email or course
- MySQL persistence and basic validation
- Responsive React interface

## API
GET /api/students?search=term
POST /api/students
GET /api/students/:id
PUT/PATCH /api/students/:id
DELETE /api/students/:id

Example JSON:
{"first_name":"Kavin","last_name":"Raj","email":"kavin@example.com","course":"Computer Science","age":21}

This is a local development project, not yet deployed or connected to your personal MySQL instance. Never commit server/.env or share your database password.
