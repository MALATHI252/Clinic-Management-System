# Clinic Management System

A full-stack web application designed to streamline clinic operations by managing patients, appointments, doctors, prescriptions, pharmacy inventory, laboratory services, and billing through a centralized system.

## 📌 Project Overview

The Clinic Management System is a collaborative team project developed to digitize and simplify day-to-day clinic activities.

The application provides role-based access for different clinic personnel, allowing administrators, doctors, receptionists, pharmacists, and lab technicians to manage their respective responsibilities through dedicated modules.

The system uses Django REST Framework to provide backend APIs and React.js to build an interactive frontend. MySQL is used for data storage.

## ✨ Key Features

### 1. Admin Module
- Manage users and staff accounts.
- Manage roles and permissions.
- Manage doctors and departments.
- Manage laboratory tests and medicines.
- View dashboard information.
- Maintain audit logs of system activities.

### 2. Doctor Module
- View doctor information and dashboard.
- Manage patient consultations.
- Record symptoms, diagnosis, and remarks.
- Create and manage prescriptions.
- View consultation and prescription details.

### 3. Receptionist Module
- Register and manage patients.
- Schedule and manage appointments.
- Generate patient tokens.
- Manage billing and payment records.
- View appointment information.

### 4. Pharmacist Module
- Manage medicine information.
- Maintain pharmacy stock.
- View incoming prescriptions.
- Process and dispense prescriptions.
- Manage suppliers and stock reorder requests.
- Generate pharmacy revenue and reorder reports.
- Manage notifications.

### 5. Lab Technician Module
- View laboratory test orders.
- Process laboratory test requests.
- Manage lab prescriptions.
- Create and manage laboratory reports.
- Handle laboratory billing.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML, CSS, JavaScript |
| Frontend Tool | Vite |
| Backend | Python, Django |
| API Development | Django REST Framework |
| Database | MySQL |
| Authentication | JWT (JSON Web Tokens) |
| API Communication | Axios |
| Routing | React Router |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

The application follows a frontend-backend architecture.

- **Frontend:** React.js provides the user interface and communicates with backend APIs using Axios.
- **Backend:** Django REST Framework handles API requests, application logic, authentication, and data processing.
- **Database:** MySQL stores application data such as users, patients, appointments, medicines, prescriptions, and other clinic records.
- **Authentication:** JWT-based authentication is used to authenticate users and protect application routes.

## 📂 Project Structure

```text
ClinicManagementSystem/
│
├── clinicmanagementsystem/
│   ├── clinicmanagementsystem/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   │
│   ├── apibackendapp/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── passwords.py
│   │
│   ├── adminapp/
│   ├── doctor/
│   ├── receptionist/
│   ├── pharmacist/
│   ├── LabTechnicianApp/
│   │
│   ├── manage.py
│   └── .env.example
│
├── frontend-react/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── styles/
│   │
│   ├── package.json
│   └── vite.config.js
│
├── frontend/
│   ├── admin/
│   ├── doctor/
│   ├── receptionist/
│   ├── pharmacist/
│   ├── lab/
│   └── shared/
│
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following are installed:

- Python
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/MALATHI252/Clinic-Management-System.git
```

Navigate to the project directory:

```bash
cd Clinic-Management-System
```

### 2. Backend Setup

Navigate to the Django backend directory:

```bash
cd clinicmanagementsystem
```

Create a virtual environment:

```bash
python -m venv cmsvenv
```

Activate the virtual environment on Windows:

```bash
cmsvenv\Scripts\activate
```

Install Python dependencies:

```bash
pip install -r ../requirements.txt
```

### 3. Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE clinic_db;
```

Create a `.env` file inside the `clinicmanagementsystem/` backend directory.

Add the following configuration:

```env
SECRET_KEY=your-django-secret-key
DB_NAME=clinic_db
DB_USER=your-mysql-username
DB_PASSWORD=your-mysql-password
```

Replace the database credentials with your local MySQL configuration.

### 4. Apply Database Migrations

Run:

```bash
python manage.py migrate
```

### 5. Start the Backend Server

```bash
python manage.py runserver
```

The Django backend will be available at:

```text
http://127.0.0.1:8000/
```

### 6. Frontend Setup

Open another terminal and navigate to the React frontend:

```bash
cd frontend-react
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

The frontend will be available at the Vite development URL displayed in the terminal (usually `http://localhost:5173/`).

## 🔐 Authentication

The application uses JSON Web Token (JWT) authentication.

- Users authenticate through the login interface.
- The backend validates user credentials.
- Access and refresh tokens are generated.
- Authenticated API requests include a Bearer token.
- Protected frontend routes restrict access to authenticated users.

## 👥 Project Contribution

**Project Type:** Team Project

**My Role:** Team Member

This project was developed collaboratively with contributions from multiple team members.

I participated as a team member and gained practical experience in full-stack application development, backend API integration, database management, and collaborative development using Git and GitHub.

## 📚 Learning Outcomes

Through this project, I gained practical exposure to:

- Full-stack web application development.
- Django REST Framework and API development.
- React component-based development.
- MySQL database integration.
- JWT authentication.
- Frontend and backend integration.
- Git and GitHub collaboration.

## 🔗 Repository

**Personal Repository:**  
https://github.com/MALATHI252/Clinic-Management-System

**Original Team Repository:**  
https://github.com/pra4teek/ClinicManagementSystem

---

*Developed as a collaborative team project for learning and practical application development.*
