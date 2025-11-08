
# 🎓 Student Management Portal (DevOps Learning Project)

This is a full-stack web app I’m using for my **DevOps learning and practice**.  
It helps manage student information with a simple interface and is completely **dockerized**, so it runs anywhere easily.

The app has a **React (Vite)** frontend, a **Flask** backend, and uses **MongoDB** for storing data.

---

## 🧠 What This Project Is About

I’m using this project to learn and apply different DevOps tools and concepts like:

-   Docker and Docker Compose
    
-   CI/CD (GitHub Actions / Jenkins)
    
-   Kubernetes and AWS deployment
    
-   Basic cloud and infrastructure automation
    

The goal is to take a working app and turn it into a full DevOps pipeline project.

---

## 🚀 Main Features

-   Add, edit, delete, and search student records (CRUD)
    
-   Manage student status (Active / Inactive / Graduated)
    
-   Simple, clean, and mobile-friendly user interface
    
-   Docker setup for easy run and deployment
    
-   Configurable with environment variables
    

---

## 🛠 Tech Stack

| Part | Technology |
| --- | --- |
| Frontend | React 18 + Vite |
| Backend | Flask (Python) |
| Database | MongoDB |
| Containerization | Docker & Docker Compose |

---

## 📁 Project Structure

```bash
student-management-portal/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   ├── Dockerfile
│   └── .env
└── docker-compose.yml
```

---

## ⚙️ How to Run the Project

### Prerequisites

Make sure you have these installed:

-   **Docker Desktop**
    
-   **Docker Compose**
    

### Run the app

In the project folder, open a terminal and run:

```bash
docker-compose up --build
```

This command will:

-   Build Docker images for frontend and backend
    
-   Pull MongoDB image
    
-   Start everything together
    

When it’s done:

-   Frontend → [http://localhost:5173](http://localhost:5173)
    
-   Backend API → [http://localhost:5000/api](http://localhost:5000/api)
    
-   MongoDB → localhost:27017
    

To stop:

```bash
docker-compose down
```

To remove database data too:

```bash
docker-compose down -v
```

---

## 🎮 Usage

### ➕ Add a Student

1.  Click **Add Student**
    
2.  Fill out the form with name, email, and status
    
3.  Click **Create**
    

### ✏️ Edit a Student

1.  Click the **Edit** button next to the student
    
2.  Update the information
    
3.  Click **Update**
    

### 🗑️ Delete a Student

1.  Click the **Delete** button
    
2.  Confirm when asked
    

### 🔍 Search Students

1.  Type in the search bar
    
2.  Press **Enter** or click **Search**
    

That’s it — very simple and user-friendly!

---

## 💻 Development Setup (Optional – without Docker)

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # (Windows: venv\Scripts\activate)
pip install -r requirements.txt
python app.py
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/health` | Health check |
| GET | `/api/students` | Get all students |
| GET | `/api/students/:id` | Get one student |
| POST | `/api/students` | Add new student |
| PUT | `/api/students/:id` | Update student |
| DELETE | `/api/students/:id` | Delete student |
| GET | `/api/students/search?q=query` | Search students |

---

## 🧾 Environment Variables

### Backend (`backend/.env`)

| Name | Description | Default |
| --- | --- | --- |
| `MONGO_URI` | MongoDB connection string | `mongodb://admin:password123@mongo:27017/student_portal?authSource=admin` |
| `FLASK_ENV` | Flask environment mode | `development` |

### Frontend (`frontend/.env`)

| Name | Description | Default |
| --- | --- | --- |
| `VITE_API_URL` | Backend API URL | `http://localhost:5000/api` |

---

## 🐛 Common Problems

### ❌ Port already in use

Change the ports in `docker-compose.yml` or stop other running containers.

### ❌ MongoDB not connecting

Run:

```bash
docker-compose logs mongo
```

If it still fails:

```bash
docker-compose down -v
docker-compose up --build
```

### ❌ Frontend not loading data

-   Check if the backend is running (`http://localhost:5000/api/health`)
    
-   Verify `VITE_API_URL` in `frontend/.env`
    
-   Restart containers if you changed any `.env` files
    

---

## 🔮 Future Plans

-   Add GitHub Actions for CI/CD
    
-   Deploy to AWS using ECS or Kubernetes
    
-   Add Terraform for infrastructure setup
    
-   Add login and role-based user access
    

---

## 🤝 Contributing

If you have ideas to improve the app or the DevOps setup, feel free to fork this repo and send a pull request.

---

## 📜 License

This project is under the **MIT License** – free to use and modify for learning.

---

## 👨‍💻 Maintained By

**Tejaswa Gupta**  
*(DevOps & Cloud Enthusiast – practicing full-stack and deployment workflows)*

---
