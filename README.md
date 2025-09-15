Student Commute Optimizer
Description
This project is designed specifically for students, built on a modern full-stack architecture. The application aims to facilitate convenient and safe transportation by connecting students with similar travel routes to share rides. The Frontend, developed using React, provides a user-friendly interface for students to log in, register, and input their home and destination addresses. It also integrates a Map API to visually display potential ride matches and their routes, and a chat interface for communication. The core logic resides in the Backend, powered by Node.js and Express. It handles all API calls from the frontend, manages user authentication, and performs the crucial task of route matching. This process involves analyzing and comparing the travel paths of different students to identify overlaps. The backend uses Socket.io to enable real-time, peer-to-peer chat between students, allowing them to coordinate rides once a match is found. All user data, including personal information, saved routes, and chat logs, is stored securely in a MongoDB database.

i] Setup Required:
1. Install Tools
Git →(to clone & push repo).
Node.js (LTS version) → Download Node.js (for backend & frontend)
VS Code → Download VS Code (IDE).
MongoDB: MongoDb Atlas (cloud, easier).
2. VS Code Extensions
Prettier (code formatting).
ES7+ React/Redux snippets (React shortcuts).
MoNgoDB for VS Code (if using Atlas).
REST Client (optional, for API testing inside VS Code).

ii] Project Structure:
FS_KevalGala/
│── backend/           # Node.js + Express
│   ├── server.js
│   ├── models/
│   │   └── Student.js
│   └── routes/
│       └── studentRoutes.js
│
│── frontend/          # React app
│   └── commute-frontend/
│       ├── src/
│       │   ├── App.js
│       │   ├── components/
│       │   │   ├── MapView.js
│       │   │   └── ChatBox.js
│       │   └── ...
│
│── README.md
│── .gitignore

iii]Frontend Components & Setup in REACT:
Login/Signup Page → generates a unique username (cannot be duplicated).


Home/Map Page:
Students enter home location + destination.
Show map (Google Maps API / Leaflet + OpenStreetMap).
Show markers of nearby students.
Click on Student Icon → open Chat Box (WebSocket/Socket.io)

1.Go to frontend folder:
cd ../frontend
npx create-react-app commute-frontend
cd commute-frontend
npm install axios socket.io-client

2.Replace src/App.js:

import React, { useEffect, useState } from "react";
import axios from "axios";

function App() {
  const [students, setStudents] = useState([]);
  useEffect(() => {
    axios.get("http://localhost:5000/students")
      .then(res => setStudents(res.data))
      .catch(err => console.error(err));
  }, []);

  return (
    <div style={{ padding: 20 }}>
      <h1>🚗 Student Commute Optimizer</h1>
      <ul>
        {students.map(s => (
          <li key={s._id}>{s.username} → {s.destination}</li>
        ))}
      </ul>
    </div>
  );
}
export default App;
iv]Backend Responsibilities & Setup (NodeJS + Express):
Authentication: Generate unique usernames.
API Endpoints:
POST /register → register student with location + destination.
GET /students → list all active students.
GET /match/:id → return students with overlapping routes.
Chat Service (via Socket.io).
Data Security: Store students with anonymous username only.


1. Go to backend folder:

 cd backend
npm init -y
npm install express mongoose cors socket.io

2. Create server.js:

 const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

app.get("/", (req, res) => res.send("🚗 Backend running"));

const PORT = 5000;
app.listen(PORT, () => console.log(`Server running on ${PORT}`));







v]DataBase (MongoDB):
Collections:
students:

 {
  "username": "user123",
  "lat": 19.07,
  "lng": 72.88,
  "destination": "College"
}

chats:

 {
  "from": "user123",
  "to": "user456",
  "message": "Hey, want to share ride?",
  "timestamp": "2025-09-15T12:00:00Z"
}



vi]DataBase Setup:
Create MongoDB Atlas cluster (free).

Get connection string:
 mongodb+srv://<username>:<password>@cluster.mongodb.net/commute

In backend/server.js, connect:
mongoose.connect("your-mongo-uri-here")
  .then(() => console.log("MongoDB Connected"))
 .catch(err => console.error(err));
vii]FlowChart:




Conclusion:
The application successfully integrates key technologies to create a functional and efficient platform for student transportation. The modular design, with a clear separation between the frontend, backend, and database, ensures scalability and maintainability. The use of React for the user interface provides a dynamic and responsive experience, while the Node.js backend efficiently processes and matches routes in real-time. By leveraging MongoDB for data storage, the application can effectively manage user and route information. Ultimately, this project demonstrates a robust solution to a common student problem, offering a practical and tech-driven way to foster community, reduce travel costs, and decrease individual carbon footprints.







