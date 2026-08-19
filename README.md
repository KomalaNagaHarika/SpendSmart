# 💰 SpendSmart – Expense Tracker App

SpendSmart is an Android-based expense tracking application developed to help users manage and monitor their daily expenses in a simple and organized way.

## 📱 About the Project

Managing daily expenses manually can be difficult. SpendSmart provides a simple mobile solution where users can record their expenses, view their expense history, and analyze their spending.

The application is developed using **Java and XML** in Android Studio, with **SQLite** used for local data storage.

## ✨ Features

* 🔐 User Registration and Login
* 💵 Add and record expenses
* 📋 View expense history
* 📊 View expense reports
* 🗂️ Categorize expenses
* 🧮 Calculate total expenses
* 🗑️ Manage expense records
* 💾 Store data locally using SQLite
* 📱 Simple and user-friendly Android interface

## 🛠️ Technologies Used

* **Java** – Application development
* **XML** – User interface design
* **Android Studio** – Development environment
* **SQLite** – Local database
* **MPAndroidChart** – Expense visualization

## 📂 Project Structure

```text
SpendSmart/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── Activities and database classes
│           │
│           ├── res/
│           │   ├── layout/
│           │   ├── drawable/
│           │   └── values/
│           │
│           └── AndroidManifest.xml
│
├── gradle/
├── build.gradle
├── settings.gradle
└── README.md
```

## 🖥️ Main Modules

### Splash Screen

Displays the application logo when the app starts.

### User Authentication

Users can register and log in using their credentials.

### Dashboard

Displays the main information and total expenses.

### Add Expense

Users can enter expense details such as:

* Expense title
* Amount
* Category
* Date

### Expense History

Displays previously recorded expenses.

### Reports

Provides a visual representation of expenses using a pie chart.

## 🗄️ Database

SpendSmart uses **SQLite** for storing application data locally.

### Users Table

Stores user information such as:

* User ID
* Name
* Email
* Password

### Expenses Table

Stores:

* Expense ID
* Title
* Amount
* Category
* Date

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open the project in **Android Studio**.
3. Allow Gradle to finish syncing.
4. Connect an Android phone or start an Android emulator.
5. Click **Run ▶**.
6. Install and launch SpendSmart.

## 📸 Screenshots

Add screenshots of your application here.

Example:

```text
Login Screen
Dashboard
Add Expense
Expense History
Reports
```

## 🔮 Future Improvements

Some features that can be added in future versions:

* ☁️ Cloud data synchronization
* 📈 Advanced expense analytics
* 🔔 Budget notifications
* 📅 Monthly and yearly reports
* 👤 User profile management
* 🔒 Improved authentication and security
* 📤 Export expenses to PDF or Excel
* 🌐 Online backup

## 🎯 Purpose

The main purpose of SpendSmart is to provide users with an easy way to record, monitor, and understand their spending habits.

This project also demonstrates practical knowledge of **Android application development, Java, XML, SQLite databases, UI design, and data visualization**.

## 👩‍💻 Developer

**Harika Chithajallu**

B.Tech – Computer Science and Engineering

## 📄 License

This project is created for educational and learning purposes.
