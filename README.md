# Smart Personal Health Management System

A console-based Java OOP Semester Project.

## Description
A multi-user health management system that helps users manage medicines,
track daily health records, and generate health reports.

## Features
- User Registration & Login
- Medicine Management (Add, View, Search, Update, Delete)
- Medicine Reminders (Today, Pending, Missed)
- Health Tracker (Water Intake & Notes)
- Reports (Daily, Weekly, Monthly)

## Tech Stack
- Language: Java JDK 17+
- Storage: CSV Files (File Handling)
- Interface: Console / Terminal
- Architecture: 3-Layer (Presentation, Business, Storage)

## Package Structure
```
src/
├── main/      → Entry point
├── model/     → Data classes
├── service/   → Business logic
├── storage/   → File I/O
├── menu/      → Console menus
└── utils/     → Helpers

data/
├── users.csv
├── medicines.csv
├── health.csv
└── reports.csv
```

## Milestones
- M1 - Project Setup
- M2 - Model Classes
- M3 - Utility Classes
- M4 - Storage Layer
- M5 - User Module
- M6 - Medicine Module
- M7 - Reminder Module
- M8 - Health Tracker
- M9 - Reports Module
- M10 - Final Polish

## Team
- Student 1: User Module, Medicine Module, Storage Layer, Utils
- Student 2: Reminder Module, Health Tracker, Reports, Console Menus
