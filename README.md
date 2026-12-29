# SAHARA-AI (सहारा-AI)
### AI-Powered Senior Care, Voice Monitoring & Early Warning Platform

**Every Signal Matters. Every Senior Matters. ❤️**

SAHARA-AI is an AI-powered senior care platform designed to support elderly people living independently through intelligent voice interactions, health monitoring and proactive care management.

The platform brings together AI voice agents, automated calling workflows, senior monitoring and centralized dashboards to create a connected elderly care ecosystem.

---

## 🌟 Key Features

### 🤖 AI Voice Agent
- AI-powered voice-based interactions with senior citizens.
- Automated calling and check-in workflows.
- Hindi and English communication support.
- Intelligent conversational assistance.
- Voice-based engagement for elderly users.

### 👴 Senior Citizen Application
- Simple and accessible user interface.
- One-tap check-in functionality.
- Medication checklist.
- Emergency SOS functionality.
- Easy communication options.

### 📊 Care Coordinator Dashboard
- Centralized senior monitoring.
- Senior profiles and wellbeing overview.
- Call history and monitoring information.
- Priority-based care management.
- Individual senior information.

### 👨‍👩‍👧 Family Dashboard
- Senior wellbeing overview.
- Medication and activity information.
- Health monitoring insights.
- Communication and care updates.

### ⚙️ AI & Backend Integration
- FastAPI-based backend services.
- AI service integration.
- Application calling workflows.
- API communication between frontend and backend.
- Voice agent-related functionality.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React.js |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | SQLite |
| AI Integration | Google Gemini, Sarvam AI |
| API | REST APIs |
| Voice | AI Voice Agents, Speech Processing |
| Version Control | Git, GitHub |

---

## 🏗️ Project Architecture

```text
SAHARA-AI/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   ├── scripts/
│   ├── requirements.txt
│   └── Dockerfile
│
├── docs/
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- Python 3.10+
- npm
- Git

### 1. Clone Repository

```bash
git clone https://github.com/harshit-ht22/SAHARA-AI.git
cd SAHARA-AI
```

### 2. Backend Setup

```bash
cd backend
python -m venv .venv
```

Activate virtual environment on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using the appropriate example configuration.

Run backend:

```bash
python -m uvicorn app.main:app --reload
```

Backend URL: `http://localhost:8000`

API Documentation: `http://localhost:8000/docs`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:3000`

---

## 🗺️ Application Modules

| Module | Description |
|---|---|
| Senior Application | Interface for senior citizens |
| AI Voice Agent | Voice-based AI communication |
| Care Coordinator | Senior monitoring and management |
| Family Dashboard | Family-side monitoring |
| Operations Dashboard | Centralized operations management |

---

## 👨‍💻 My Role & Contributions

**Frontend & Backend Developer | SAHARA-AI**

My contributions to the project included:

- **Frontend UI Development:** Worked on developing and implementing application user interfaces with a focus on usability, accessibility and user experience.
- **Backend Integration:** Contributed to backend application functionality and integration of calling-related workflows.
- **AI Agent Integration:** Worked on AI voice agent functionality and application-level calling workflows.
- **API Integration:** Worked on frontend-backend communication and connecting application components with backend services.
- **Calling Workflows:** Contributed to the integration of calling functionality within the application to support voice-based interactions.

---

## 🔐 Privacy & Security

- API keys and credentials should be stored in environment variables.
- Sensitive configuration files should never be committed.
- Personal recordings and private database files should remain protected.
- User information should be handled securely.

---

## 🎯 Project Vision

SAHARA-AI aims to make elderly care more proactive, accessible and technology-driven.

By combining AI-powered voice interactions, automated calling workflows and centralized monitoring, the platform seeks to improve communication and support between senior citizens, families and care coordinators.

---

## 🤝 Contributors

Built collaboratively with a focus on AI-powered senior assistance, intelligent voice communication and healthcare monitoring.

---

**SAHARA-AI — Technology with Care. ❤️**
