# FastAPI Products CRUD Application

A full-stack CRUD application built using **FastAPI**, **React**, **PostgreSQL**, and **SQLAlchemy**. This project demonstrates REST API development, database integration, and frontend-backend communication.

---

## 🚀 Tech Stack

### Backend
- FastAPI
- SQLAlchemy
- PostgreSQL
- Pydantic
- Uvicorn

### Frontend
- React.js
- JavaScript
- CSS

### Database
- PostgreSQL
- pgAdmin 4

---

## 📂 Project Structure

```
project/
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── main.py
├── models.py
├── database.py
├── database_models.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git

cd <repository-name>
```

---

### 2. Create Virtual Environment

```bash
python -m venv myenv
```

Activate

Windows

```bash
myenv\Scripts\activate
```

Mac/Linux

```bash
source myenv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

or

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary
```

---

### 4. Configure PostgreSQL

Create a PostgreSQL database.

Example

```
Database Name : ragul
Username      : postgres
Password      : your_password
Port          : 5432
```

Update `database.py`

```python
db_url = "postgresql+psycopg2://postgres:password@localhost:5432/ragul"
```

---

### 5. Run Backend

```bash
uvicorn main:app --reload
```

Backend runs on

```
http://localhost:8000
```

Swagger Documentation

```
http://localhost:8000/docs
```

---

### 6. Run Frontend

```bash
cd frontend
npm install
npm start
```

Frontend runs on

```
http://localhost:3000
```

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|----------|----------|-------------|
| GET | /products | Get all products |
| GET | /product/{id} | Get product by ID |
| POST | /product | Create new product |
| PUT | /product/{id} | Update product |
| DELETE | /product/{id} | Delete product |

---

## Features

- RESTful CRUD APIs
- PostgreSQL Database Integration
- SQLAlchemy ORM
- FastAPI Dependency Injection
- React Frontend
- JSON Request & Response
- Swagger API Documentation
- CORS Enabled

---

## Future Improvements

- JWT Authentication
- User Login & Registration
- Product Search
- Pagination
- Docker Support
- Deployment using Render/Vercel

---

## Author

**Ragul B**

GitHub:
https://github.com/<your-username>

LinkedIn:
https://linkedin.com/in/<your-linkedin>
