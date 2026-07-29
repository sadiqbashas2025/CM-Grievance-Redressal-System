# 🏛️ CM Grievance Redressal System (Makkal Kural AI)
> **Government of Tamil Nadu - Public Administration & Civic Grievance Management Platform**

---

## 📌 Project Overview
The **CM Grievance Redressal System** is a modern, high-contrast Java Swing desktop application designed to streamline public grievance reporting, ticket tracking, and administrative dispatch for citizens and government officers in Tamil Nadu.

It provides a dual-interface platform:
1. **📝 Citizen Portal:** Allows Tamil Nadu citizens to lodge complaints (Water Supply, Electricity, Roads, Sanitation, Revenue, etc.) and receive a unique Ticket ID (`TN-XXXX`) for real-time tracking.
2. **👮 Officer Dashboard:** Enables administrative officers to monitor live metrics, filter complaints by district/sector/status, assign response teams, update resolution status, and send status updates directly to citizens.

---

## ✨ Key Features

### 1. Citizen Portal Features
- **Grievance Lodging:** Input Name, Phone, District, Sector/Category, and detailed complaint description.
- **Unique Ticket Generation:** Auto-generates indexed tickets (`TN-1001`, `TN-1002`, etc.) with accurate timestamping.
- **Real-Time Ticket Tracking:** Instant lookup of grievance status, assigned officer, resolution updates, and helpdesk notes.
- **Success Modal Dialog:** Instant visual confirmation with ticket details upon submission.

### 2. Officer Dashboard Features
- **KPI Summary Cards:** Instant visual count of **Total Grievances**, **Pending**, **Work In Progress**, and **Resolved** complaints.
- **Filterable JTable View:** Filter complaints by Sector and Status dynamically.
- **Status & Officer Assignment:** Update complaint status across lifecycle states (*Pending*, *Department Assigned*, *Work In Progress*, *Resolved*).
- **Preset & Custom Officer Responses:** Quick selection of official response templates or custom officer notes.

### 3. Modern Slate Dark Theme UI
- High-contrast color palette optimized for accessibility and long operational hours.
- Custom-painted `ModernButton` implementation eliminating Look & Feel text bugs.
- Responsive layout using standard AWT/Swing layout managers (`CardLayout`, `BorderLayout`, `GridBagLayout`).

---

## 🚀 How to Run the Application

### Prerequisites
- **Java Development Kit (JDK 8 or higher)** installed and configured in your system `PATH`.

### Quick Start (Windows)
Double-click the `run.bat` file in the project folder, or run:
```cmd
.\run.bat
```

### Manual Command Line Steps
1. Open terminal / command prompt in the project directory.
2. Compile Java source files:
   ```bash
   javac GrievanceApp.java Grievance.java
   ```
3. Execute the application:
   ```bash
   java GrievanceApp
   ```

---

## 📁 File Structure
```
demo/
├── Grievance.java           # Data model representing a citizen complaint ticket
├── GrievanceApp.java        # Main GUI entry point, Citizen Portal & Officer Dashboard
├── run.bat                  # Batch script for 1-click compilation and execution
├── README.md                # Project README overview & documentation
├── Project_Report.md        # Comprehensive Academic & Software Engineering Project Report
└── Project_Report.html      # Styled printable HTML version of the Project Report
```

---
*Developed for Government of Tamil Nadu Civic Service Digitalization Initiative.*
"# CM-Grievance-Redressal-System" 
