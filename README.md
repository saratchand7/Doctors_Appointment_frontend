# 🏥 Doctor Appointment Booking System

A modern healthcare web application built with React and Vite,
designed to streamline doctor discovery, appointment scheduling
and healthcare management.

The application integrates dedicated Patient, Doctor and Admin
portals with role-based navigation, centralized state management
and a cloud-hosted REST API.

---

## ✨ Key Features

### 👤 Patient Portal
- User registration and login
- Browse doctors and view detailed profiles
- Book and view appointments
- Manage favorite doctors
- Personalized patient dashboard

### 👨‍⚕️ Doctor Portal
- Dedicated doctor dashboard
- Appointment management interface

### 🛡️ Admin Portal
- Dedicated administration dashboard
- Add and update doctor information
- Manage doctor listings

### ⚡ Application Features
- Authentication and protected routes
- Role-based navigation
- Reusable UI components
- Centralized state management
- Interactive animations and toast notifications
- Loading and empty-state handling
- Cloud-hosted API integration

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| React.js | Frontend development |
| Vite | Development and build tool |
| JavaScript | Application logic |
| Material UI | UI components and theming |
| Redux Toolkit | Global state management |
| Context API | Authentication state |
| React Router DOM | Navigation and protected routes |
| Axios | REST API integration |
| Motion | UI animations |
| Lucide React | Icons |
| React Toastify | Notifications |
| CSS & Emotion | Styling |
| Render | Backend API hosting |
| ESLint | Code quality |

---

## 🏗️ Application Architecture

```mermaid
graph LR
    A[React Frontend] --> B[React Router]
    A --> C[Context API]
    A --> D[Redux Toolkit]
    A --> E[Axios]
    E --> F[REST API]
    F --> G[Render]
```

The application follows a modular, component-based architecture,
separating presentation, authentication, routing, state management
and API communication for improved maintainability.

---

## 📂 Project Structure

```text
Doctors_Appointment_frontend/
├── public/
├── src/
│   ├── app/          # Redux store
│   ├── assets/       # Images and static resources
│   ├── components/   # Reusable UI components
│   ├── context/      # Authentication context
│   ├── features/     # Redux slices
│   ├── pages/        # Application pages and dashboards
│   ├── routes/       # Routing and access control
│   ├── services/     # API configuration
│   ├── App.jsx
│   ├── main.jsx
│   └── theme.js
├── db.json
├── package.json
├── vite.config.js
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/saratchand7/Doctors_Appointment_frontend.git
cd Doctors_Appointment_frontend
npm install
```

### Run the Application

```bash
npm run dev
```

🌐 Open the application at:

http://localhost:5173

---

## 🔗 Backend Integration

The frontend communicates with a REST API hosted on Render
through a centralized Axios configuration.

**API Base URL:**

https://doctors-appointment-backend-5.onrender.com

**API Configuration:** `src/services/api.js`

The repository also includes `db.json` for mock API development.

---

## ⚙️ Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Generate production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint checks |

---

## 💡 Technical Highlights

- Modular and component-based architecture
- Multi-role application design
- Redux-based favorites management
- Context-based authentication state
- Centralized API communication
- Client-side routing and access control
- Custom Material UI theme
- Cloud-hosted backend integration

---

## 👨‍💻 Developer

**Chintala Sarat Chand**

MCA Graduate | Python Full Stack Developer

Independently designed and developed this application to
demonstrate practical expertise in modern frontend development,
state management, REST API integration and application architecture.

🔗 GitHub: [saratchand7](https://github.com/saratchand7)

---

## ⭐ Support

If you find this project useful, consider giving the repository
a star. Feedback and suggestions are always welcome.

---

<div align="center">

**💙 Designed to simplify healthcare access through technology.**

**Designed with Purpose. Developed with Passion.**
