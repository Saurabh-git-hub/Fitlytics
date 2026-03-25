# <div align="center">Fitlytics 🏋️

<div align="center">

Fitlytics is a modern, full-stack AI-powered fitness tracker built with React and Strapi. Track your calories, log workouts, set fitness goals, and let AI analyze your food images automatically using Google Gemini AI.

---

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-Styling-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Strapi](https://img.shields.io/badge/Strapi-Headless%20CMS-2F2E8B?style=flat-square&logo=strapi&logoColor=white)](https://strapi.io/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-F7C815?style=flat-square&logo=google&logoColor=black)](https://gemini.google.com/)
[![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com/)

</div>

---
## <div align="center"> [🎬 Demo Video](https://drive.google.com/file/d/1MqGeNF6TMvcSxobuLZsvhPb-Gk7oGTFq/view?usp=sharing)  / [ 🌐 Live Demo](https://fitlytics-web-app.vercel.app)

![SyncDocs Home](frontend/public/Fitlytics-Home.png)

## ✨ Features

- **🎯 Fitness Goal Management** - Set daily calorie targets and track progress
- **🍔 Food Logging** - Manually log meals and track calorie intake
- **🏃 Workout Tracking** - Log activities and track calories burned
- **🤖 AI Food Analysis** - Upload food images for AI-powered calorie estimation
- **🔐 Authentication** - Secure JWT-based user login and signup
- **👤 User Profiles** - Manage personal fitness preferences and settings
- **📊 Dashboard** - Visual overview of fitness progress and statistics
- **☁️ Cloud Hosted** - Frontend on Vercel, Backend on Strapi Cloud
- **📱 Responsive Design** - Fully optimized for all devices
- **Real-time Sync** - Instant updates across the application

---

## 🛠️ Technologies Used

| Technology | Purpose |
|-----------|---------|
| **React 18** | Frontend UI library |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **Vite** | Lightning-fast build tool |
| **Strapi** | Headless CMS & API |
| **PostgreSQL** | Database |
| **JWT** | Secure authentication |
| **Google Gemini AI** | Food image analysis |
| **Axios** | HTTP client |
| **Vercel** | Frontend deployment |

---

## 📦 Installation

### Prerequisites
- Node.js v16 or higher
- npm or yarn package manager
- Google Gemini API key
- Strapi account (optional for local development)

### Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Saurabh-git-hub/Fitlytics
   cd Fitlytics
   ```

2. **Setup Backend (Strapi)**
   ```bash
   cd backend
   npm install
   npm run develop
   ```
   The backend will start at `http://localhost:1337`

3. **Setup Frontend (React)**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   The frontend will start at `http://localhost:5173`

4. **Environment Configuration**
   
   Create `frontend/.env.local`:
   ```env
   VITE_API_URL=http://localhost:1337
   ```

   Create `backend/.env`:
   ```env
   DATABASE_CLIENT=postgres
   DATABASE_HOST=localhost
   DATABASE_NAME=fitlytics
   DATABASE_USERNAME=postgres
   DATABASE_PASSWORD=your_password
   JWT_SECRET=your_jwt_secret
   GEMINI_API_KEY=your_google_gemini_key
   ```

5. **Start Development**
   ```bash
   # Terminal 1 - Backend
   cd backend && npm run develop

   # Terminal 2 - Frontend
   cd frontend && npm run dev
   ```

---

## 💡 Usage

### Creating Fitness Goals
1. Sign up with your email
2. Complete your profile setup
3. Set your daily calorie targets
4. Start tracking your fitness journey

### Tracking Meals
1. Navigate to "Food Log"
2. Click "Add Meal" to manually log food
3. Or use "AI Food Snap" to upload a food image
4. Gemini AI analyzes the image and logs calories automatically

### Logging Workouts
1. Go to "Activity Log"
2. Select the workout type
3. Enter duration and intensity
4. Calories burned are automatically calculated

### Dashboard Overview
- View daily calorie intake vs. goal
- Track weekly progress
- See workout history
- Monitor fitness trends

---

## 🧠 How AI Works

The AI-powered food analysis workflow:

1. **Image Upload** - User uploads a food photo
2. **Backend Processing** - Image sent to Strapi backend
3. **Gemini Analysis** - Google Gemini AI analyzes the image
4. **Data Extraction** - AI identifies food type and estimates calories
5. **Auto-Logging** - Calories automatically added to food log
6. **Real-time Sync** - Dashboard updates instantly

---

## 📁 Project Structure

```
Fitlytics/
├── frontend/                   # React Frontend
│   ├── src/
│   │   ├── components/         # Reusable components
│   │   ├── pages/              # Page components
│   │   ├── context/            # Context providers
│   │   ├── configs/            # API configuration
│   │   ├── types/              # TypeScript types
│   │   ├── assets/             # Images & styles
│   │   ├── App.tsx             # Main app component
│   │   └── main.tsx            # Entry point
│   ├── vite.config.ts          # Vite configuration
│   ├── tsconfig.json           # TypeScript config
│   └── package.json
│
├── backend/                    # Strapi Backend
│   ├── src/
│   │   ├── api/                # API endpoints
│   │   │   ├── activity-log/   # Workout tracking
│   │   │   ├── food-log/       # Food tracking
│   │   │   └── image-analysis/ # AI analysis
│   │   ├── extensions/         # Custom extensions
│   │   └── types/              # Generated types
│   ├── config/                 # Strapi config
│   ├── database/               # Database setup
│   └── package.json
│
└── README.md
```

---

## 📝 Available Scripts

**Frontend:**
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Lint code
```

**Backend:**
```bash
npm run develop  # Start development server
npm run build    # Build for production
npm run start    # Start production server
```

---

## 🔐 Authentication

- **JWT Tokens** - Secure token-based authentication
- **Protected Routes** - Only authenticated users access features
- **Session Management** - Automatic token refresh
- **User Data Privacy** - Personal data securely stored

---

## 📊 Database Schema

### Collections
- **Users** - User accounts and profiles
- **Food Logs** - Food intake records
- **Activity Logs** - Workout records
- **Fitness Goals** - User targets and preferences

---

## ⚡ Performance

- **Fast Build** - Vite provides lightning-fast builds
- **Optimized Images** - Automatic image optimization
- **Code Splitting** - Lazy loading of routes
- **Real-time Updates** - Efficient API communication
- **Mobile Optimized** - Responsive design for all devices

---

## 🚀 Deployment

### Frontend Deployment (Vercel)
```bash
npm install -g vercel
vercel login
vercel
```

### Backend Deployment (Strapi Cloud)
1. Push your code to GitHub
2. Connect your Strapi project to Strapi Cloud
3. Deploy with automatic CI/CD

---

## 🐛 Troubleshooting

### Backend Connection Issues
- Ensure `VITE_API_URL` matches your backend URL
- Check CORS settings in Strapi config
- Verify backend is running on correct port

### Authentication Errors
- Clear browser cookies and localStorage
- Regenerate JWT secret if needed
- Check user credentials in database

### AI Analysis Not Working
- Verify Google Gemini API key is valid
- Check API quota and billing
- Ensure image format is supported

### Build Errors
- Delete `node_modules` and reinstall: `rm -rf node_modules && npm install`
- Clear cache: `npm run build` (frontend) or `npm cache clean --force`
- Check Node.js version compatibility (v16+)

### Environment Variables Not Loading
- Rename `.env.example` to `.env` or `.env.local`
- Restart development servers after adding variables
- Check file is in correct directory
---

## 📄 License

This project is open source and available under the **MIT License**.

```
MIT License

Copyright (c) 2024 Fitlytics Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction.
```

---

<div align="center">

## 👨‍💻 Author

**Saurabh Chauhan**

<div align="center">

### Connect With Me

[![Portfolio](https://img.shields.io/badge/Portfolio-000?style=flat-square&logo=vercel&logoColor=white)](https://saurabh-s-w-e.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-000?style=flat-square&logo=github&logoColor=white)](https://github.com/Saurabh-git-hub)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saurabhchauhan2000/)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=flat-square&logo=twitter&logoColor=white)](https://x.com/saurabh_10_12)

</div>

---

<div align="center">

**⭐ If you found this project helpful, please star it on GitHub!**

**Made with ❤️ by Saurabh Chauhan**

</div>

---
