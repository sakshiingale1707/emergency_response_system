# Emergency Response System 🚨

A QR-code-based Emergency Response System designed to make essential vehicle and emergency information accessible through a simple QR code scan.

## 🌐 Live Demo

[Visit Emergency Response System](https://emergency-response-system-jl3r.onrender.com)

## 📌 Project Overview

In emergency situations, accessing important vehicle and emergency contact information can be difficult.

This project provides a QR-code-based solution. Users can register vehicle and emergency details through a web application and generate a unique QR code. Scanning the QR code opens a webpage displaying the associated information.

## ✨ Features

- Vehicle and emergency information registration.
- Unique QR code generation for registered vehicles.
- QR-code-based access to emergency information.
- Firebase Firestore database integration.
- Web-based interface built using Flask.
- Cloud deployment using Render.

## 📸 Screenshots

### Homepage
![Homepage](media/screenshots/homepage.png)

### Vehicle Registration
![Vehicle Registration](media/screenshots/registration.png)

### Emergency Details
![Emergency Details](media/screenshots/emergency-details.jpeg)

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| HTML/CSS | Frontend development |
| Firebase Firestore | Cloud database |
| QR Code | Information access |
| Render | Cloud deployment |
| Git & GitHub | Version control |

## ⚙️ How It Works

1. The user opens the web application.
2. Vehicle and emergency details are entered.
3. The application stores the information in Firebase Firestore.
4. A unique QR code is generated.
5. The QR code can be scanned using a smartphone.
6. The associated emergency information is displayed.

## 📂 Project Structure

```text
emergency_response_system/
│
├── app.py
├── requirements.txt
├── Procfile
├── .gitignore
├── README.md
│
├── templates/
│   ├── home.html
│   ├── register.html
│   ├── success.html
│   └── vehicle.html
│
└── static/
    └── images/
        └── logo.jpeg
```

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/sakshiingale1707/emergency_response_system.git
```

### 2. Navigate into the project

```bash
cd emergency_response_system
```

### 3. Create a virtual environment

```bash
python3 -m venv venv
```

### 4. Activate the environment

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Firebase

Configure Firebase Admin SDK credentials securely before running the application.

Do not upload Firebase service-account keys or other secrets to GitHub.

### 7. Run the application

```bash
python3 app.py
```

Open `http://127.0.0.1:5000` in your browser.

## ☁️ Deployment

The application is deployed using Render.

Firebase Firestore is used for cloud data storage.

## 🔒 Security

- Firebase credentials must be kept private.
- Personal vehicle and emergency information should not be committed to the repository.
- Environment variables should be used for sensitive configuration.
- Access to emergency information should be handled responsibly.

## 👩‍💻 Author

**Sakshi Prabhakar Ingale**

B.Tech – Robotics and Automation

GitHub: [sakshiingale1707](https://github.com/sakshiingale1707)

---

*Developed as a QR-code-based solution for easier access to emergency vehicle information.*
