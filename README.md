# 🚆 KHOJ – A Lost & Found and Safety Assistance System for Railway Passengers

**KHOJ** is a web-based railway passenger assistance platform designed to make train journeys safer, easier, and more convenient. It provides a centralized solution for lost belongings, medical emergencies, and passenger safety through three role-based modules: Admin, Passenger, and Volunteer.

The platform also includes an intelligent object detection feature to help volunteers identify lost items using uploaded images or webcam input.

## 🌟 Key Features

### 1. Admin / Railway Employee Module
- Secure admin login.
- Manage passenger details.
- Register and manage volunteers.
- Generate passenger tickets.
- View and monitor complaints.
- Check medical assistance requests.
- Monitor overall system activities.

### 2. Passenger Module
- User registration and secure login.
- Raise Lost & Found complaints.
- Submit lost item descriptions.
- Request medical assistance during travel.
- Search for co-passengers travelling on the same date and in the same compartment.
- View available co-passenger details, including contact information.
- Track complaint status.

### 3. Volunteer Module
- Secure volunteer login.
- View passenger complaints.
- View medical assistance requests.
- Assist passengers during emergencies.
- Upload images for lost-item detection.
- Use webcam input for real-time object detection.
- Verify detected objects against lost-item complaints.
- Update complaint status after verification.

### 4. Women's Safety & Co-Passenger Search 🛡️

One of the important features of KHOJ is its **Women Safety and Companion Search** functionality.

- Passengers can search for other passengers travelling on the same journey.
- The system identifies co-passengers based on travel date and compartment.
- Passengers can view available companion details, including their phone numbers.
- Women travelling alone can find co-passengers to make their journey more comfortable and safer.

This feature helps passengers connect with fellow travellers rather than travelling completely alone.

### 5. Lost & Found with Object Detection
- Passengers submit complaints about lost belongings.
- Volunteers view the reported complaints.
- Volunteers upload an image or use a webcam.
- The integrated object detection model identifies objects.
- Detected objects are checked against complaint descriptions.
- When a match is identified, the complaint status can be updated.
- Email notifications are sent to the respective passenger.

### 6. Medical Assistance
- Passengers can request medical help during their journey.
- Volunteers can view medical assistance requests.
- Requests contain passenger journey information, including compartment and seat number.
- Volunteers can visit the passenger and provide assistance.

### 7. Complaint Tracking & Email Notifications
- Passengers can track complaint progress.
- Volunteers update complaint status.
- The system sends email notifications when an item is identified or complaint status is updated.

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python |
| Web Framework | Flask / Django |
| Database | MySQL |
| Machine Learning | Pre-trained Object Detection Model |
| Image Processing | Image and Webcam Input |
| Authentication | BCRYPT |
| Notifications | Email Service |
| IDE | Visual Studio Code / PyCharm |

**Note:** The project documentation mentions Flask/Django as backend framework options. Confirm the actual framework used in the repository before specifying one as the final implementation.

## 🏗️ System Architecture

KHOJ follows a three-tier architecture:

1. **Presentation Layer:** HTML, CSS, and JavaScript provide the user interface.
2. **Application Layer:** Python handles authentication, complaint management, medical assistance, companion search, object detection, and notifications.
3. **Database Layer:** MySQL stores passenger, admin, volunteer, complaint, and assistance information.

## 🔄 Project Workflow

1. Passenger registers or logs into the application.
2. Passenger selects a required service:
   - Lost & Found
   - Medical Assistance
   - Women Safety & Companion Search
3. The complaint or request is stored in the MySQL database.
4. Volunteers access the relevant complaints or requests.
5. For lost items, volunteers use image upload or webcam-based object detection.
6. The system helps identify matching objects.
7. Volunteers update the complaint status.
8. Passengers receive email notifications about relevant updates.

## 🔐 Security Features

- BCRYPT password encryption.
- Role-based access control.
- Separate dashboards for Admin, Passenger, and Volunteer.
- Secure login and session handling.
- Restricted access to role-specific functionalities.

## 📂 Project Modules

```text
KHOJ
│
├── Admin Module
│   ├── Admin Login
│   ├── Manage Passengers
│   ├── Manage Volunteers
│   ├── Generate Tickets
│   └── Monitor Complaints
│
├── Passenger Module
│   ├── Registration
│   ├── Login
│   ├── Lost & Found
│   ├── Medical Assistance
│   ├── Women Safety
│   ├── Companion Search
│   └── Complaint Tracking
│
├── Volunteer Module
│   ├── Volunteer Login
│   ├── View Complaints
│   ├── Medical Assistance Requests
│   ├── Image Detection
│   ├── Webcam Detection
│   └── Update Complaint Status
│
├── Database
│   └── MySQL
│
└── Notification System
    └── Email Notifications
```

*This is a logical module overview, not a verified physical repository folder structure.*

## ⚙️ Installation and Execution

### Prerequisites
- Python 3.10
- MySQL Server
- Visual Studio Code or PyCharm
- Google Chrome or Microsoft Edge

### Step 1: Clone the Repository

```bash
git clone https://github.com/harshithareddy2303/khoj-for-railway-passengers.git
```

### Step 2: Open the Project

```bash
cd khoj-for-railway-passengers
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure MySQL Database

1. Install and start MySQL.
2. Open the MySQL console.
3. Copy the SQL commands from `database.txt`.
4. Execute the commands to create the required database and tables.

### Step 5: Start the Application

Run:

```bash
runServer.bat
```

### Step 6: Open the Application

Visit:

```text
http://127.0.0.1:8000/index.html
```

Follow the project configuration for any database credentials or environment variables required.

## 🎯 Advantages

- Combines multiple railway assistance services in one platform.
- Reduces manual complaint handling.
- Provides complaint status tracking.
- Helps passengers recover lost belongings.
- Supports image and webcam-based object detection.
- Helps women and solo travellers find co-passengers.
- Provides a structured medical assistance request system.
- Improves communication through email notifications.
- Provides separate access based on user roles.

## 🔮 Future Enhancements

- Integration with official railway services.
- Real-time train and PNR information.
- GPS-based passenger location tracking.
- Emergency SOS functionality.
- OTP-based verification for companion connections.
- In-app messaging between verified co-passengers.
- Improved AI-based image similarity matching.
- Mobile application for Android and iOS.

## 📌 Project Information

**Project Name:** KHOJ – A Lost & Found and Safety Assistance System for Railway Passengers

**Project Type:** Web-Based Application

**Domain:** Web Development, Machine Learning, Railway Passenger Safety

**Primary Objective:** To provide a centralized digital platform for lost-item recovery, medical assistance, and safer railway journeys.

## 👩‍💻 Developer

**GitHub:** [harshithareddy2303](https://github.com/harshithareddy2303)

**Project Repository:** [KHOJ – GitHub](https://github.com/harshithareddy2303/khoj-for-railway-passengers)

---

⭐ If you find this project useful, consider giving the repository a star!
