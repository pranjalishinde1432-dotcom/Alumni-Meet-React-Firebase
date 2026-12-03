# 🎓 Alumni Meet – Alumni Networking Platform

**Alumni Meet** is a web-based alumni networking platform designed to connect students, alumni, faculty members, and administrators through a centralised digital environment.

The platform provides separate dashboards for different user roles, helping students connect with alumni, explore career opportunities, participate in events, and build professional relationships.

## 🚀 Project Overview

The Alumni Meet platform consists of four independent panels:

### 1. Student Panel
- Student dashboard
- Alumni directory
- Explore job opportunities
- Event information and participation
- Chat and communication
- Profile management
- Notifications

### 2. Alumni Panel
- Alumni dashboard and profile management
- Networking with other alumni
- Job opportunities and career updates
- Chat and communication
- Event information
- Account settings

### 3. Faculty Panel
- Faculty dashboard
- Alumni directory
- Event management and updates
- Announcements
- Student and alumni engagement

### 4. Admin Panel
- Admin dashboard
- Student management
- Alumni management
- Job approval management
- Announcement management
- Donation management

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| TypeScript | Type-safe JavaScript development |
| Firebase | Backend services and database integration |
| Cloud Firestore | NoSQL database |
| Tailwind CSS | Responsive UI styling |
| Vite | Development server and build tool |
| React Router DOM | Application navigation |
| shadcn/ui | Reusable UI components |
| Lucide React | Icons |
| Recharts | Data visualisation |
| Framer Motion | UI animations |
| React Hook Form | Form management |
| Zod | Form validation |

## 📂 Project Structure

```text
Alumni-Meet/
│
├── Student_panel/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
│
├── Faculty_panel/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
│
├── admin_panel/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
│
├── alumini_panel/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm (Node Package Manager)
- Visual Studio Code
- Firebase project configuration

### Step 1: Clone the Repository

```bash
git clone https://github.com/pranjalishinde1432-dotcom/Alumni-Meet-React-Firebase.git
```

### Step 2: Open the Project

```bash
cd Alumni-Meet-React-Firebase
```

### Step 3: Install Dependencies

Install dependencies separately for each panel.

**Student Panel**

```bash
cd Student_panel
npm install
```

**Faculty Panel**

```bash
cd Faculty_panel
npm install
```

**Admin Panel**

```bash
cd admin_panel
npm install
```

**Alumni Panel**

```bash
cd alumini_panel
npm install
```

### Step 4: Configure Firebase

1. Create or open your Firebase project.
2. Configure the required Firebase services.
3. Set up the appropriate Firestore database and security rules.
4. Configure the Firebase application settings in the respective panel configuration files.
5. Keep private credentials and sensitive configuration outside the public repository.

### Step 5: Run the Application

Open the terminal inside the panel you want to run.

```bash
npm run dev
```

Vite will provide a local development URL in the terminal.

Repeat these steps in the other panel folders to run their applications.

## 🗄️ Database

The project uses Firebase Cloud Firestore for database integration.

Firestore collection references in the source code include:

- Students
- Alumni
- Faculty
- Events
- Job Opportunities
- Job Applications
- Mentorship Requests
- Success Feed
- Donations

## 🎯 Project Objectives

- Connect students with alumni and faculty members.
- Provide career guidance and mentorship opportunities.
- Improve communication between students and alumni.
- Share job opportunities and professional updates.
- Manage academic and networking events.
- Provide role-based dashboards for different users.

## 🔮 Future Enhancements

- Improve authentication and role-based access control.
- Add real-time messaging capabilities.
- Integrate advanced search and filtering.
- Improve mobile responsiveness.
- Add analytics and reporting features.
- Enhance data security and privacy.

## 👩‍💻 Developer

**Pranjali Shinde**

GitHub: [@pranjalishinde1432-dotcom](https://github.com/pranjalishinde1432-dotcom)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Project:** Alumni Meet – Alumni Networking Platform  
**Technologies:** React.js | TypeScript | Firebase | Tailwind CSS | Vite
