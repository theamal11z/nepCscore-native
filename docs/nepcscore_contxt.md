# context.md

## 📱 Project Name
**nepCscore – Nepal’s Complete Cricket Community App**

---

## 🎯 Purpose

nepCscore is a native Android application that serves as Nepal’s central hub for community cricket. It is designed to connect **fans**, **players**, and **organizers** under a unified platform with real-time data, personalized experiences, and grassroots support tools.

The app empowers users to follow matches, track performance, manage tournaments, and engage with the local cricket scene. It is localized, lightweight, and optimized for performance on entry-level Android devices.

---

## 👥 User Roles

There is **one shared user model** with **role-based dashboards and access control**, determined at signup:

- **🏏 Fan** – Follows matches, reacts live, participates in polls, joins fan leaderboards.
- **🧢 Player** – Logs performance, applies to teams, builds a public profile, tracks stats.
- **📋 Organizer** – Creates and manages matches, teams, venues, and live scoring.

---

## 🔐 Authentication

- **Firebase Authentication**  
  - Email/password login  
  - Google sign-in  
  - Role selection embedded in signup form  
  - User metadata includes: role, verification status, name, avatar URL

---

## ☁️ Backend Services

- **Firebase Firestore**  
  - User profiles  
  - Match metadata  
  - Polls, votes  
  - Fan leaderboard data  
  - Player statistics  
  - Team info and applications

- **Firebase Storage**  
  - Uploads for profile images, match photos, and documents (e.g., reports)

- **Firebase Cloud Messaging (FCM)**  
  - Push notifications for match updates, poll alerts, invites

- **Firebase Functions** (future phases)  
  - Poll results tallying  
  - Match report generation  
  - Fan engagement score automation

---

## 📱 UI/UX Overview

The app uses **Material Design** for Android with custom visual language inspired by Nepali cricket culture.  
**Three separate navigations** are loaded based on user role.

### Common Screens (All Roles):
- WelcomeScreen  
- Onboarding (x4)  
- Signup/Login (with role selection)  
- Profile  
- Edit Profile  
- Settings  
- Help & Support  
- About Nepal Cricket  

### Fan Screens:
- FanDashboard (Live Matches + Teams)  
- MatchDetail  
- Polls & Reactions  
- FanLeaderboard  
- CommunityFeed  

### Player Screens:
- PlayerDashboard  
- MatchStatEntry  
- CareerStats  
- PersonalCalendar  
- TeamSearch & Apply  
- Achievements  

### Organizer Screens:
- OrganizerDashboard  
- MatchCreationForm  
- LiveScoringInterface  
- TeamManager  
- VenueManager  
- MatchReports  

---

## 🔄 Navigation

- **Fan**: Home, Matches, Community, Profile  
- **Player**: Dashboard, Stats, Calendar, Teams, Profile  
- **Organizer**: Overview, Matches, Teams, Venues, Profile  

Each role uses a **BottomNavigationView**, and navigation is isolated by role after login.

---

## 🔧 Platform Requirements

- **Target SDK**: 34  
- **Minimum SDK**: 23 (Android 6.0)  
- **Architecture**: MVVM  
- **Language**: Kotlin  
- **UI Toolkit**: Android Jetpack Compose (or XML-based UI if not Compose)  
- **Dependency Injection**: Hilt  
- **Firebase SDKs**: Auth, Firestore, Storage, Messaging  

---

## ⚙️ Key Features – Phase 1

1. Authentication with role selection  
2. Real-time match updates (manual for now)  
3. Player stat logging  
4. Match creation (organizer only)  
5. Fan polls and reactions  
6. Calendar integration  
7. Push notifications  
8. Team join/apply workflows  
9. Leaderboard based on engagement (likes, votes)  
10. Profile verification badges  

---

## 🧪 Testing Strategy

- Firebase Emulator Suite for local dev  
- UI tests with Espresso or Compose UI Test  
- Unit tests on ViewModels and Repositories  
- Manual testing on low-end Android devices

---

## 🗂 Folder Structure Suggestion (Kotlin MVVM)
/src
/ui
/fan
/player
/organizer
/shared
/data
/models
/repositories
/network
/firebase
/auth
/firestore
/functions
/viewmodel
/utils


---

## 🧭 User Flow Summary

Launch → Onboarding → Signup (role selection) → Role-Based Dashboard
→ Features per role (Match view, stat input, creation, polls, etc.)
→ Notifications, calendar, profile, settings


---

## 📌 Notes & Constraints

- All features must function smoothly on low-end Android devices  
- App must support Nepali language in future phases  
- Future: live scoring sync, automated match report generation, verified player system  
- Focus on offline handling and low data usage for rural regions

---

## 📅 Current Scope: MVP

- All dashboards complete  
- Role-based navigation  
- Polls, reactions, basic stats  
- Match creation (organizer only)  
- Profile & authentication working  
- Firebase setup with test rules

---



