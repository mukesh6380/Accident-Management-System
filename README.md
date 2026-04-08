# Accident Rescue System

An advanced web-based platform designed to bridge the gap between accident victims, ambulance drivers, and hospitals. This system facilitates rapid emergency response through real-time location tracking, automated alerts, and streamlined communication channels.
# link : https://accidentresponse.netlify.app/
![Project Banner](Images/logo.png)

## 🌟 Key Features

### 🚑 Driver Portal
*   **High-Contrast Dashboard**: Designed with a dark theme for optimal visibility in vehicular environments.
*   **Real-Time Alerts**: Receive instant notifications for nearby accidents with geolocation data.
*   **Hospital Locator**: Quickly find and navigate to the nearest hospitals based on service areas.
*   **AI Assistance**: Integrated MedBot for quick medical queries.

### 🏥 Hospital Portal
*   **Medical Dashboard**: Clean, professional interface for managing hospital availability and receiving patients.
*   **Patient Tracking**: Real-time updates on incoming accident victims, including injury details and AI-generated reports.
*   **Capacity Management**: Easily update bed availability and hospital profile details.
*   **Admit/Discharge Workflows**: Streamlined process for handling patient arrivals.

### 🚨 Public & User Interface
*   **Emergency Reporting**: One-click accident reporting with location sharing.
*   **CPR Guide**: Instant access to life-saving CPR instructions.
*   **MediChat AI**: Medical assistant chatbot for general health queries.

## 🛠️ Technology Stack

*   **Frontend**: HTML5, JavaScript (ES6+)
*   **Styling**: Tailwind CSS (via CDN)
*   **Database & Auth**: Firebase Realtime Database & Authentication
*   **AI Integration**: Google Gemini API / Grok API
*   **Icons**: FontAwesome v6
*   **Fonts**: Google Fonts (Inter, Outfit)

## 🚀 Getting Started

### Prerequisites
*   A modern web browser (Chrome, Edge, Firefox).
*   Active internet connection (for Firebase and CDN resources).

### Installation
1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Sukesh45/Accident-Rescue-System.git
    cd Accident-Rescue-System
    ```

2.  **Open the Application**
    *   Simply open `index.html` in your web browser.
    *   No build step or node server is required as the project uses client-side libraries.

### Usage
1.  **Landing Page**: Navigate to `index.html` to view the main hub.
2.  **Driver Access**: Click "Ambulance Driver" to Login/Signup (`Driver/DriverLogin.html`).
3.  **Hospital Access**: Click "Hospital Portal" to Login/Signup (`Hospital/HospitalLogin.html`).

## 📁 Project Structure

```
Accident-Rescue-System/
├── index.html              # Main Landing Page
├── README.md               # Project Documentation
├── Driver/                 # Driver Module
│   ├── DriverLogin.html
│   ├── DriverSignup.Html
│   └── DriverDashboard.html
├── Hospital/               # Hospital Module
│   ├── HospitalLogin.html
│   ├── HospitalSignup.html
│   └── HospitalDashboard.Html
└── Images/                 # Assets
```

## 🔒 Configuration
The project uses **Firebase** for backend services. The configuration is embedded in the HTML files.
*   **Note**: For production deployment, ensure API keys are secured or restricted to specific domains.

## 🤝 Contribution
Contributions are welcome! Please feel free to submit a Pull Request.

---
*Built with ❤️ for Emergency Safety*
