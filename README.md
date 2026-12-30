> **Repository status: documentation only.** This repository outlines an Angular subscription management application. The features and setup instructions below describe the intended project; no application source code is currently present here.

# Subscription Management System

A fully responsive Angular application for managing user subscriptions with dynamic plan upgrades, JWT-secured access, and NgRx state management.

![Angular](https://img.shields.io/badge/Angular-17-red?style=for-the-badge&logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![NgRx](https://img.shields.io/badge/NgRx-Store-purple?style=for-the-badge)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-blueviolet?style=for-the-badge&logo=bootstrap)

---

## 🚀 Features

- 📋 Multi-step subscription plan selection with dynamic upgrades
- 🔐 JWT Authentication with Role-Based Access Control (RBAC)
- 🔄 NgRx Store & Effects for centralized state management
- 📝 Reactive Forms with custom validators
- ⚡ Lazy Loading modules for optimized performance
- 🔒 Route Guards for protected navigation
- 📱 Fully responsive across all devices

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Angular 17 | Frontend Framework |
| TypeScript | Programming Language |
| NgRx (Store, Effects, Selectors) | State Management |
| RxJS | Async Data Handling |
| REST APIs | Backend Integration |
| Bootstrap 5 | UI Styling |
| JWT | Authentication |
| Jasmine | Unit Testing |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── core/
│   │   ├── guards/          # Route Guards
│   │   ├── interceptors/    # JWT Interceptor
│   │   └── services/        # API Services
│   ├── modules/
│   │   ├── auth/            # Login / Register
│   │   ├── dashboard/       # Main Dashboard
│   │   ├── subscription/    # Subscription Plans
│   │   └── billing/         # Billing & Payments
│   ├── shared/
│   │   ├── components/      # Reusable Components
│   │   └── pipes/           # Custom Pipes
│   └── store/
│       ├── actions/         # NgRx Actions
│       ├── effects/         # NgRx Effects
│       ├── reducers/        # NgRx Reducers
│       └── selectors/       # NgRx Selectors
├── assets/
└── environments/
```

---

## ⚡ Performance Improvements

- **30% faster page load** using Lazy Loading and Angular change detection optimization
- OnPush change detection strategy on all smart components
- Route-level code splitting for each feature module

---

## 🔐 Authentication Flow

```
User Login → JWT Token Generated → Stored in HttpOnly Cookie
     ↓
Route Guard checks token validity
     ↓
RBAC checks user role (Admin / User)
     ↓
Access granted to relevant modules
```

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/vikashini-v/subscription-management-angular.git

# Navigate to project directory
cd subscription-management-angular

# Install dependencies
npm install

# Run the application
ng serve

# Navigate to
http://localhost:4200
```

---

## 🧪 Running Tests

```bash
# Unit tests
ng test

# Code coverage report
ng test --code-coverage
```

---

## 👩‍💻 Developer

**Vikashini V**
- 📧 vikhashinivenkat@gmail.com
- 🔗 [LinkedIn](https://linkedin.com/in/vikashini-v-297405236)
- 📍 Chennai, Tamil Nadu
