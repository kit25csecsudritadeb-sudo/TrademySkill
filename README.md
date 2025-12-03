# 🔄 TradeMySkill  
*A peer-to-peer skill exchange platform where learning becomes a currency.*

TradeMySkill enables users to **teach and learn skills from each other** in a credit-based, trust-driven ecosystem.  
Users showcase skills they can teach, verify their expertise through tests, match with compatible learners/tutors, and conduct sessions via integrated communication tools.

This platform transforms learning into a collaborative, community-powered experience.

---

## ⭐ Key Features

### 📘 Skill Portfolio  
Create a personalized profile listing the skills you want to **learn** and **teach**.

### 🧠 Skill Verification Tests  
Users must pass a verification test (≥ 75%) before being eligible to tutor, ensuring credibility and preventing misinformation.

### 🔍 Smart Matching  
Automatically pairs users who:
- Teach skills you want to learn  
- Want to learn skills you teach  

Perfect for skill-barter exchanges.

### 💬 In-App Messaging  
Secure chat system for planning sessions without sharing personal details.

### 🎥 Google Meet Integration  
Generate instant Google Meet links for seamless skill-exchange sessions.

### 📈 Post-Session Assessment  
Learners receive external assessment links to validate what they learned.

### ⭐ Ratings & Feedback  
After each session, learners rate tutors to maintain quality, trust, and transparency.

### 💳 Credit-Based Economy  
- Teach to **earn credits**  
- Spend credits to **learn**  
Every new user starts with **5 free credits**.

### 🚫 Anti-Dropout Protection  
Session abandonment can trigger penalties or permanent bans to ensure fairness and responsibility.

---

## 🛠️ Technology Stack

### **Frontend**
- **React (Vite)**
- **TypeScript**
- **TailwindCSS**
- **ShadCN UI Components**
- **Zustand / React Hooks** for state management

### **Backend**
- **Supabase** (PostgreSQL + Auth)
- Realtime updates  
- Row Level Security (RLS) for secure data access

### **Deployment**
- **Vercel** for production hosting  
- **GitHub** for version control + CI/CD workflows

### **Mobile App**
- Native **Android WebView wrapper** built using Android Studio  
- Displays the live Vercel deployment inside a native shell  
- Supports APK distribution for easy installation

### **Build Tools**
- Vite  
- TypeScript Compiler  
- ESLint  

## License
This project is licensed under the Apache License 2.0.  
See the LICENSE file for details.
