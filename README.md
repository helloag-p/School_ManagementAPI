# 🎓 School Management API

A RESTful API built using **Node.js**, **Express.js**, and **MySQL** for managing school data and sorting schools based on proximity to a user’s location.

---

# 👨‍💻 Author

**Parv Agarwal**

* GitHub: https://github.com/helloag-p
* LinkedIn: https://linkedin.com/in/parv-agarwal-09b042215

---

# 🌐 Live Deployment

* **Live API:** https://school-management-api-15fm.onrender.com
* **GitHub Repository:** https://github.com/helloag-p/School_ManagementAPI

---

# ✨ Features

✅ Add new schools
✅ Fetch schools sorted by distance
✅ MySQL database integration
✅ Input validation
✅ Distance calculation using Haversine Formula
✅ RESTful API architecture
✅ Backend deployed on Render
✅ MySQL hosted on Railway

---

# 🛠️ Tech Stack

| Technology | Purpose               |
| ---------- | --------------------- |
| Node.js    | JavaScript Runtime    |
| Express.js | Backend Framework     |
| MySQL      | Database              |
| mysql2     | MySQL Driver          |
| dotenv     | Environment Variables |
| CORS       | Cross-Origin Requests |
| Render     | Backend Hosting       |
| Railway    | MySQL Hosting         |
| Postman    | API Testing           |

---

# 📁 Project Structure

```bash
School_ManagementAPI/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── schoolController.js
│
├── routes/
│   └── schoolRoutes.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/helloag-/School_ManagementAPI.git
```

---

## 2️⃣ Navigate to Project

```bash
cd School_ManagementAPI
```

---

## 3️⃣ Install Dependencies

```bash
npm install
```

---

## 4️⃣ Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000

DB_HOST=your_host
DB_PORT=your_port
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=your_database
```

---

## 5️⃣ Run Server

### Development Mode

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

---

# 🗄️ Database Schema

```sql
CREATE TABLE schools (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    address VARCHAR(255) NOT NULL,
    latitude FLOAT NOT NULL,
    longitude FLOAT NOT NULL
);
```

---

# 📡 API Endpoints

## ➕ Add School

### Endpoint

```http
POST /addSchool
```

### Request Body

```json
{
  "name": "Delhi Public School",
  "address": "Meerut",
  "latitude": 28.9845,
  "longitude": 77.7064
}
```

### Response

```json
{
  "message": "School added successfully"
}
```

---

## 📍 List Schools

### Endpoint

```http
GET /listSchools?latitude=28.9845&longitude=77.7064
```

### Sample Response

```json
[
  {
    "id": 1,
    "name": "Delhi Public School",
    "address": "Meerut",
    "latitude": 28.9845,
    "longitude": 77.7064,
    "distance": "0.00 km"
  }
]
```

---

# 📏 Distance Calculation

The API uses the **Haversine Formula** to calculate the geographical distance between the user’s coordinates and school coordinates.

Schools are returned in ascending order of distance.

---

# 🧪 API Testing

The APIs were tested using **Postman**.

### Sample Test Cases

#### Add School

```http
POST /addSchool
```

#### List Schools

```http
GET /listSchools?latitude=28.9845&longitude=77.7064
```

---

# ☁️ Deployment

| Service          | Platform |
| ---------------- | -------- |
| Backend Hosting  | Render   |
| Database Hosting | Railway  |

---

# 📦 Postman Collection

The Postman collection JSON file is included for API testing.

---

# 🚀 Live API Endpoints

## Base URL

```bash
https://school-management-api-15fm.onrender.com
```

## Add School

```bash
https://school-management-api-15fm.onrender.com/addSchool
```

## List Schools

```bash
https://school-management-api-15fm.onrender.com/listSchools?latitude=28.9845&longitude=77.7064
```

---

# 📝 License

This project is developed for assignment and educational purposes.

---

# ❤️ Developed By

**Parv Agarwal**
