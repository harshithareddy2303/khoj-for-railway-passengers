# 🚆 KHOJ – Railway Passenger Safety & Assistance System

KHOJ is a web-based Railway Passenger Safety and Assistance System developed using Python and Django. It aims to provide a common platform for railway passengers to seek assistance with lost belongings, medical emergencies, and women's safety concerns.

The system is designed around three user roles: Passengers, Volunteers, and Administrators.

## 🎯 Problem Statement

Railway passengers may face several difficulties during their journeys, including:
- Losing personal belongings.
- Facing medical emergencies.
- Experiencing safety concerns while travelling.
- Finding the right person to contact for assistance.

KHOJ aims to simplify these situations through a centralized digital assistance and complaint management platform.

## ✨ Key Features

### 1. Lost & Found Assistance
- Submit complaints about lost belongings.
- Provide item descriptions and journey details.
- Maintain complaint information for further processing.

### 2. Medical Assistance
- Submit medical assistance requests.
- Provide train, compartment, seat, and symptom details.
- Maintain medical request information.

### 3. Women's Safety
- Provide a dedicated assistance category for women's safety concerns.
- Enable passengers to report safety-related issues.

### 4. Passenger Management
- Maintain passenger information.
- Associate passenger details with assistance requests.

### 5. Volunteer Support
- Designed to connect passengers with volunteers.
- Supports the assistance-request workflow.

### 6. Administrator Management
- Designed to support user and complaint management.
- Monitor passenger assistance requests.

### 7. User Authentication
- User authentication and role-based access.
- Password security using bcrypt.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Django 5.1.6 |
| Database | SQLite database file included; MySQL schema also provided |
| Database Connectivity | PyMySQL |
| Authentication Security | bcrypt |
| Computer Vision | OpenCV |
| Deep Learning | PyTorch, Torchvision |
| Object Detection | Ultralytics YOLO |
| Data Processing | NumPy, Pandas |
| Data Visualization | Matplotlib, Seaborn |

## 🏗️ Project Architecture

The project follows a Django-based web application structure.

- **Frontend:** User-facing web interface.
- **Backend:** Python and Django application logic.
- **Database:** Stores user, passenger, lost-item complaint, and medical information.
- **Computer Vision Libraries:** OpenCV and YOLO dependencies are included for image-processing and object-detection capabilities.

## 📂 Repository Structure

```text
khoj-for-railway-passengers/
│
├── Data/
│
├── Khoj/
│   └── Django project configuration
│
├── KhojApp/
│   └── Django application
│
├── key/
│
├── model/
│   └── Model-related files
│
├── testImages/
│
├── DatasetLink.txt
├── README.md
├── SCREENS.docx
├── database.txt
├── db.sqlite3
├── manage.py
├── requirements.txt
└── runServer.bat
```

## 🗄️ Database Design

The provided MySQL schema defines the following tables:

| Table | Purpose |
|---|---|
| users | Stores user details and user roles |
| addpassenger | Stores passenger journey details |
| lostcomplaint | Stores lost-item complaint information |
| medical | Stores medical assistance details |

The `lostcomplaint` table references the `users` table through the username field.

## 🔄 System Workflow

1. Passenger accesses the application.
2. Passenger selects the required assistance category.
3. Relevant passenger, journey, and complaint details are entered.
4. The application processes the submitted information.
5. Complaint information is maintained for further handling.
6. The assistance workflow supports tracking and resolution.

## 🔐 Security

- User authentication.
- Password hashing using bcrypt.
- Role-based access control.
- Database-backed user information.

## 🚀 Future Enhancements

- AI
