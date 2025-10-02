📘 Student Attendance Tracker

A basic attendance management application built with React Native for the frontend and Node.js for the backend. This app helps you track student presence in real time.

🔧 Project Overview

This mobile-first app lets users:

Register students

Log attendance as Present or Absent

Display a list of all students

Monitor attendance updates instantly

⚙️ Getting Started
🔙 Backend Setup (Node.js + Express)

Install required packages:

npm install express


Launch the backend server:

node server.js


Default server URL: http://localhost:3000

📱 Frontend Setup (React Native with Expo)

Install node modules:

npm install


Start the development server:

npx expo start

🔌 API Overview
Method	Endpoint	Description
GET	/students	Fetch all student records
POST	/students	Add a new student
POST	/attendance	Record attendance status
GET	/attendance	Retrieve attendance logs
👇 How to Use

Register a Student: Provide the student’s name and ID, then submit.

Take Attendance: Tap on Present or Absent beside each student.

Review Attendance: The status appears under each student’s name.

💾 Data Handling

The backend uses temporary in-memory storage (data is cleared when server restarts).

No database integration is required.

📁 Project Structure

server.js – Express backend handling API requests

app.js – Main React Native app interface

🧰 Prerequisites

Node.js installed

React Native development environment (Expo CLI recommended)

Express.js for backend routing
