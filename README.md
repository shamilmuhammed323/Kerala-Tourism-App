
# 🌴 Cherai Tourism - Signature Experience Portal ❤️

A professional Full Stack Tourism Platform designed to showcase the beauty of Cherai and Kerala's coastal destinations. The platform provides tourists with a seamless experience for exploring destinations, booking accommodations, discovering activities, making payments, and accessing digital tourist safety services.

## 🚀 Features

- 🌊 **Tourism & Destinations:** Explore Cherai, Kerala beaches, tourist attractions, and destinations.
- 🏨 **Hotel & Hostel Booking:** Browse accommodations and manage bookings.
- 🛳️ **Signature Activities:** Discover coastal adventures, boating, and sunset experiences.
- 🎒 **Tour Packages:** Explore available tourism packages.
- 💳 **UPI Payment Integration:** UPI payment and QR-based payment support.
- 📱 **Responsive Design:** User-friendly interface for desktop and mobile devices.
- 🔐 **Authentication System:** User registration, login, and password recovery.
- 🪪 **Digital Tourist ID:** Digital ID login and tourist dashboard.
- 🛡️ **Tourist Safety System:** GPS-based tracking, geo-fencing, and emergency SOS.
- 📊 **Admin Dashboard:** Manage tourism activities and monitor tourist safety.
- 🗺️ **Interactive Tourist Map:** Location-based tourism information.
- 🌤️ **Weather Information:** Weather-related tourism updates.

## 🛠️ Technologies Used

### Frontend
- React.js
- Vite
- JavaScript
- HTML5
- CSS3
- Tailwind CSS
- React Router DOM
- Axios
- Framer Motion
- Leaflet & React Leaflet
- Lucide React

### Backend
- Node.js
- Express.js
- RESTful APIs
- JWT Authentication
- Bcrypt.js

### Database
- MySQL
- MySQL2
- MongoDB / Mongoose dependencies

### Development Tools
- Git
- GitHub
- Visual Studio Code
- npm

## 📂 Project Structure

```text
Kerala-Toursim-App/
│
├── frontend/
│   │
│   ├── public/
│   │   ├── assets/
│   │   │   ├── phonepe-qr.png
│   │   │   └── pallipuram-fort.png
│   │   └── vite.svg
│   │
│   ├── src/
│   │   │
│   │   ├── assets/
│   │   │
│   │   ├── components/
│   │   │   ├── AdminRoute.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Gallery.jsx
│   │   │   ├── HeroSection.jsx
│   │   │   ├── LiveSection.jsx
│   │   │   ├── MainLayout.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── ProtectedRoute.jsx
│   │   │   ├── SpecialMessage.jsx
│   │   │   ├── TouristMap.jsx
│   │   │   └── Weather.jsx
│   │   │
│   │   ├── context/
│   │   │   └── AppContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Activities.jsx
│   │   │   ├── AdminCrowdControl.jsx
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── Beaches.jsx
│   │   │   ├── Cherai.jsx
│   │   │   ├── DigitalIDDashboard.jsx
│   │   │   ├── DigitalIDLogin.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Hotels.jsx
│   │   │   ├── KeralaStateDashboard.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── MyBookings.jsx
│   │   │   ├── Packages.jsx
│   │   │   ├── Payment.jsx
│   │   │   ├── ResetPassword.jsx
│   │   │   ├── SafetyTips.jsx
│   │   │   └── Signup.jsx
│   │   │
│   │   ├── routes/
│   │   │   └── AppRoutes.jsx
│   │   │
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   └── weatherService.js
│   │   │
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── eslint.config.js
│
├── backend/
│   │
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── activityController.js
│   │   ├── bookingController.js
│   │   ├── hotelController.js
│   │   ├── liveController.js
│   │   ├── packageController.js
│   │   ├── placeController.js
│   │   ├── romanticController.js
│   │   ├── safetyController.js
│   │   └── userController.js
│   │
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── errorMiddleware.js
│   │
│   ├── models/
│   │   ├── Hotel.js
│   │   ├── Place.js
│   │   └── RomanticMessage.js
│   │
│   ├── routes/
│   │   ├── activityRoutes.js
│   │   ├── bookingRoutes.js
│   │   ├── hotelRoutes.js
│   │   ├── liveRoutes.js
│   │   ├── packageRoutes.js
│   │   ├── placeRoutes.js
│   │   ├── romanticRoutes.js
│   │   ├── safetyRoutes.js
│   │   └── userRoutes.js
│   │
│   ├── utils/
│   │   ├── constants.js
│   │   ├── fast2smsHelper.js
│   │   └── sendEmail.js
│   │
│   ├── database.sql
│   ├── database_auth.sql
│   ├── server.js
│   ├── setup_db.js
│   ├── setup_auth.js
│   ├── seed.js
│   └── package.json
│
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Prerequisites

Make sure you have installed the following:

- **Node.js:** https://nodejs.org/
- **MySQL:** https://www.mysql.com/downloads/
- **Git:** https://git-scm.com/
- **Visual Studio Code:** https://code.visualstudio.com/

## 💻 Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Kerala-Toursim-App
```

### 3. Configure the Database

Make sure your MySQL server is running.

Create the database:

```sql
CREATE DATABASE cherai_tourism;
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend folder.

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=cherai_tourism
JWT_SECRET=your_secret_key
PORT=5000
```

Update the credentials according to your local database configuration and the variables required by the backend.

### 5. Install Dependencies

Run this command from the root project directory:

```bash
npm run install-all
```

### 6. Initialize Database Tables

Navigate to the backend folder:

```bash
cd backend
```

Run the database setup:

```bash
npm run setup-db
```

Return to the root folder:

```bash
cd ..
```

### 7. Start the Application

Run the following command:

```bash
npm start
```

This starts both the frontend and backend development servers.

## 🌐 Application Access

**Frontend Development Server:**
http://localhost:5173

**Backend API:**
http://localhost:5000

**Live Frontend:**
https://serene-biscochitos-136c3f.netlify.app

## 🔗 Backend API Modules

| API Endpoint | Description |
|---|---|
| `/api/users` | User authentication and management |
| `/api/places` | Tourist destinations |
| `/api/hotels` | Hotel information |
| `/api/activities` | Tourism activities |
| `/api/packages` | Tour packages |
| `/api/bookings` | Booking management |
| `/api/live` | Live tourism features |
| `/api/romantic` | Special experience features |
| `/api/safety` | Tourist safety and emergency services |

## 🎯 Project Objectives

- Promote Cherai tourism and Kerala's coastal destinations.
- Provide a digital platform for tourism services and bookings.
- Improve tourist convenience through integrated digital services.
- Enhance tourist safety through GPS tracking and geo-fencing.
- Provide administrators with tools to monitor tourism activities.
- Deliver a modern and user-friendly tourism experience.

## 👨‍💻 Developer

**Muhammed Shamil**

MCA Graduate | Aspiring Software Developer | Full Stack Development Enthusiast

Passionate about developing modern web applications, solving real-world problems, and exploring innovative technologies.

## 📄 License

This project is developed for educational and tourism-related purposes.
