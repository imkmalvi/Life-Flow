# LifeFlow – Product Requirement Document (PRD)

## Project Name

**LifeFlow**

**Tagline:** Plan • Focus • Transform

---

# Product Vision

LifeFlow is a full-stack MERN life management platform that helps users improve their daily lifestyle by managing routines, habits, workouts, nutrition, goals, and personal productivity in one place.

---

# Problem Statement

People often use multiple applications to manage tasks, habits, workouts, diet, and goals. Switching between different apps creates a fragmented experience and makes it difficult to stay consistent.

LifeFlow aims to solve this problem by providing a single platform where users can manage their daily life, track progress, and build better habits.

---

# Target Users

* Students
* Working Professionals
* Developers
* Fitness Beginners
* Gym Enthusiasts
* Anyone who wants to improve daily life

---

# Primary Goals

* Improve productivity
* Build healthy habits
* Track daily routines
* Help users achieve personal goals
* Encourage a healthy lifestyle
* Visualize progress through analytics

---

# MVP (Version 1) Features

* User Authentication
* User Profile
* Dashboard
* Daily Routine Management
* Habit Tracker
* Workout Module
* Healthy Food Module
* Goal Tracker
* Analytics Dashboard
* Life Score System

---

# Future Scope

* Google Login
* Forgot Password
* Email Verification
* OTP Authentication
* AI Recommendations
* Meal Planner
* Calorie Calculator
* Push Notifications
* Mobile Application
* Wearable Device Integration

---

# Success Criteria

LifeFlow Version 1 will be considered successful if a user can:

* Register and log in securely.
* Manage personal profile information.
* Create and complete daily routines.
* Track habits and maintain streaks.
* View workout and healthy food recommendations.
* Create and track personal goals.
* View analytics and Life Score progress.

---

# Functional Requirements

## 1. Authentication Module

### Purpose

The Authentication module allows users to securely create an account, log in, and access protected features of the application.

### Functional Requirements

- Users can register using their name, email, and password.
- Users can log in using valid email and password.
- Users can securely log out.
- Passwords must be encrypted before storing in the database.
- Only authenticated users can access protected pages.
- Invalid login credentials should display an appropriate error message.

---

## 2. User Profile Module

### Purpose

The User Profile module stores personal information required to personalize the user's experience throughout the application.

### Functional Requirements

- Users can view their profile information.
- Users can update their profile details.
- Users can add age, gender, height, and weight.
- Users can select their activity level.
- Users can choose a primary goal (Weight Loss, Muscle Gain, Stay Fit, etc.).
- The system should automatically calculate the user's BMI.
- Profile information should be securely stored in the database.

---

## 3. Dashboard Module

### Purpose

The Dashboard provides users with a quick overview of their daily activities, goals, habits, routines, and overall progress in one place.

### Functional Requirements

- Display a welcome message with the user's name.
- Display today's date.
- Show the current Life Score.
- Show the current streak.
- Display today's routine summary.
- Display today's habit completion progress.
- Display daily water intake.
- Display calorie summary.
- Display active goals and their progress.
- Display weekly and monthly analytics.
- Provide quick action buttons for adding routines, habits, and goals.