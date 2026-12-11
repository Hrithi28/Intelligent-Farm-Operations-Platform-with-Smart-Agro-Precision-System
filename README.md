# 🌱 FarmVerse Nexus
### Intelligent Farm Operations Platform with Smart Agro Precision System

An integrated digital agriculture platform designed to simplify farm operations through centralized farm management, crop lifecycle tracking, irrigation planning, GIS mapping, agricultural analytics, and AI-powered assistance.

FarmVerse Nexus brings essential agricultural operations into one platform, helping farmers organize resources, monitor farming activities, and make informed operational decisions.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [AI Farm Assistant](#-ai-farm-assistant)
- [User Roles](#-user-roles)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Future Enhancements](#-future-enhancements)

---

## 🌾 Overview

FarmVerse Nexus is a web-based intelligent farm management system that provides a centralized environment for managing agricultural activities.

The platform combines a React-based user interface, a Java Spring Boot backend, a MySQL database, and a Python-based AI chatbot service.

It provides functionalities for:

- Managing farms and agricultural plots.
- Monitoring crop cycles and growth stages.
- Planning and recording irrigation activities.
- Tracking inventory, suppliers, and warehouses.
- Managing agricultural machinery and equipment.
- Visualizing farm locations through GIS mapping.
- Monitoring weather conditions and forecasts.
- Analyzing agricultural performance and generating reports.
- Interacting with an AI-powered farm assistant.

## 🎯 Problem Statement

Traditional agricultural operations often rely on manual record-keeping and disconnected management processes. This creates challenges in tracking resources, coordinating farming activities, monitoring crop progress, and analyzing operational performance.

FarmVerse Nexus addresses these challenges by providing a centralized digital platform that organizes agricultural information and supports data-driven farm management.

## 🚀 Key Features

### 1. Farm & Plot Management
- Create and manage multiple farms.
- Maintain agricultural plot information.
- Organize farm-related records and documents.
- Manage farm workers and assignments.

### 2. Crop Lifecycle Management
- Create and monitor crop cycles.
- Track crop growth stages.
- Record agricultural activities.
- Maintain pest and disease observations.
- Manage harvest records.

### 3. Smart Irrigation Management
- Create and manage irrigation schedules.
- Record irrigation activities.
- Track water usage.
- View irrigation suggestions.

### 4. Weather Monitoring
- Access current weather information.
- View weather forecasts.
- Monitor weather alerts.
- Support weather-informed agricultural planning.

### 5. Inventory & Warehouse Management
- Manage seeds, fertilizers, pesticides, and other supplies.
- Maintain warehouse and supplier records.
- Track incoming and outgoing stock movements.
- Monitor inventory alerts and stock history.

### 6. Equipment & Machinery Management
- Maintain agricultural equipment records.
- Manage equipment bookings.
- Record equipment usage.
- Track breakdowns and maintenance reminders.

### 7. GIS-Based Farm Mapping
- Visualize farm and plot information geographically.
- Access geographical farm data.
- Filter farm and plot information through mapping APIs.

### 8. Agricultural Analytics & Reporting
- View agricultural dashboard information.
- Analyze crop yield.
- Monitor water consumption.
- Review cost and profit information.
- Analyze machinery-related metrics.
- Generate Excel and PDF reports.

### 9. AI-Powered Farm Assistant
- Ask natural-language questions about farm operations.
- Retrieve farm, crop, irrigation, inventory, equipment, and weather information.
- Generate conversational responses using an LLM.
- Use authenticated application data to provide context-aware answers.

### 10. User & Access Management
- User registration and authentication.
- Role-based access management.
- Admin user management.
- Password recovery and reset workflows.
- Notifications and activity logs.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js 18, Vite, JavaScript, CSS |
| Backend | Java 17, Spring Boot |
| API Development | Spring Web / REST APIs |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| AI Service | Python, FastAPI |
| LLM Integration | Groq API, Llama 3.3 70B Versatile |
| HTTP Communication | HTTPX |
| Build Tools | Maven, npm |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

The application follows a layered architecture with separate frontend, backend, database, and AI service components.

```text
             FARMER / ADMIN / FIELD WORKER
                         |
                         v
                REACT FRONTEND
                   (Vite)
                         |
                         v
               SPRING BOOT BACKEND
                    (Java)
                         |
             +-----------+-----------+
             |                       |
             v                       v
         MySQL DB              REST API Layer
                                     |
                                     |
                              PYTHON FASTAPI
                               AI CHATBOT
                                     |
                                     v
                                GROQ API
                                     |
                                     v
                              LLAMA 3.3 70B
                                     |
                                     v
                          NATURAL LANGUAGE RESPONSE
```

**Communication flow:**

1. Users interact with the React frontend.
2. The frontend communicates with the Spring Boot backend through REST APIs.
3. Spring Boot processes business logic and accesses MySQL through JPA.
4. The AI chatbot receives authenticated user queries.
5. The chatbot retrieves relevant information through Spring Boot APIs.
6. Groq and Llama generate a natural-language response based on the retrieved information.

---

## 🤖 AI Farm Assistant

The AI assistant is implemented as an independent Python FastAPI service.

**How it works:**

1. Receives a user's question through the `/chat` endpoint.
2. Validates the Bearer authentication token.
3. Identifies the query category using intent-based routing.
4. Retrieves relevant information from the Spring Boot application.
5. Sends the question, detected intent, and retrieved data to the LLM.
6. Returns a conversational response to the user.

**Supported intents:**

- Farm information
- Crop information
- Irrigation
- Inventory
- Equipment
- Weather
- General farm-related queries

**AI Model:** `llama-3.3-70b-versatile`

The assistant is designed to use retrieved application data as its source of truth instead of inventing farm-specific records.

---

## 👥 User Roles

| Role | Access |
|---|---|
| Admin | User administration and overall platform management |
| Farmer | Farm management and agricultural operations |
| Field Worker | Assigned farm activities and operational tasks |

Access to application functionalities is controlled through role-based authorization.

---

## 📂 Project Structure

```text
FarmVerse-Nexus/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── .env.example
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/backend/
│   │       │   ├── controller/
│   │       │   ├── service/
│   │       │   ├── repository/
│   │       │   ├── model/
│   │       │   └── ...
│   │       └── resources/
│   │
│   ├── chatbot/
│   │   ├── app/
│   │   │   ├── main.py
│   │   │   ├── services/
│   │   │   └── tools/
│   │   └── requirements.txt
│   │
│   ├── pom.xml
│   └── .env.example
│
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Install the following before running the application:

- Java Development Kit (JDK 17)
- Apache Maven
- Node.js and npm
- Python 3
- MySQL Server
- Groq API key (for AI chatbot functionality)

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Intelligent-Farm-Operations-Platform-with-Smart-Agro-Precision-System
```

### 2. Database Setup

Start MySQL and create the database:

```sql
CREATE DATABASE farmverse_nexus;
```

Configure the database credentials in the backend environment file.

### 3. Start the Backend

```bash
cd backend
```

Create a `.env` file using `.env.example` and configure the required credentials.

Run the Spring Boot application:

```bash
mvn spring-boot:run
```

Backend default address:

`http://localhost:8080`

### 4. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file using `.env.example`.

Start the development server:

```bash
npm run dev
```

Frontend default address:

`http://localhost:5173`

### 5. Start the AI Chatbot

Open another terminal:

```bash
cd backend/chatbot
```

Create and activate a Python virtual environment:

```bash
python -m venv venv
```

Windows:

```powershell
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and configure the Groq API key and backend URL.

Start the FastAPI service:

```bash
uvicorn app.main:app --reload --port 8000
```

Chatbot API:

`http://localhost:8000`

API documentation:

`http://localhost:8000/docs`

---

## 🔐 Environment Configuration

Never commit API keys, database passwords, or other sensitive credentials.

### Backend

Refer to `backend/.env.example`.

```env
DB_PASSWORD=your_mysql_password
MAIL_ENABLED=false
MAIL_USERNAME=your_smtp_username
MAIL_PASSWORD=your_smtp_password
MAIL_FROM=your_verified_email
FRONTEND_BASE_URL=http://localhost:5173
MAIL_DIAGNOSTICS=false
```

### Frontend

Refer to `frontend/.env.example`.

```env
VITE_API_BASE_URL=http://localhost:8080
```

### AI Chatbot

Create a separate `.env` inside `backend/chatbot/`.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile
SPRING_API_BASE_URL=http://localhost:8080
```

---

## 🔮 Future Enhancements

Potential areas for further development include:

- IoT-based real-time soil moisture and environmental monitoring.
- Automated irrigation using sensor-driven decisions.
- Machine-learning-based crop disease identification.
- Predictive crop yield estimation.
- Satellite imagery and advanced geospatial analysis.
- Multilingual AI assistance for regional farmers.
- Mobile application support for field operations.

---

## 🌱 Project Vision

To create a connected and intelligent agricultural ecosystem that simplifies farm operations, improves resource management, and supports informed decision-making through modern software technologies and AI.

**FarmVerse Nexus — Smarter Farm Management, Better Agricultural Decisions.**

---

## 📄 License

Add an appropriate open-source license if you intend to distribute this project publicly.
