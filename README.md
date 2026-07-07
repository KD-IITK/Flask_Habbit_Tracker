# 📈 Habit Tracker

A modern Habit Tracker web application built with **Flask**, **SQLite**, and **SQLAlchemy**. It helps users create habits, track daily progress, maintain streaks, and visualize weekly activity through an analytics dashboard.

---

## Features

- Create and delete habits
- Automatic daily streak calculation
- Track habit completion over the last 7 days
- Weekly analytics using Chart.js
- Color-coded habits
- SQLite database with SQLAlchemy ORM
- Responsive UI built with Tailwind CSS

---

## Built With

- Python 3
- Flask
- Flask-SQLAlchemy
- SQLite
- Jinja2
- Tailwind CSS
- Chart.js
- Axios

---

## How It Works

### Dashboard

- Displays all habits
- Shows the current streak for each habit
- Allows marking habits as completed
- Displays a weekly completion chart

### Habits Page

- Create new habits
- Choose a custom color
- Delete existing habits

### Analytics

- Shows weekly check-in statistics
- Lists all tracked habits

---

## Database

The application uses **SQLite** with two tables:

### Habit

- ID
- Name
- Color
- Goal Type
- Target Per Day
- Created Date

### Checkin

- ID
- Habit ID
- Date

Each habit can only have one check-in per day.

---

## Future Improvements

- User authentication
- Edit existing habits
- Monthly and yearly analytics
- Habit categories
- Dark/Light mode
- Habit reminders
- Export statistics
- Docker support
- Unit testing
- Deploy to Render or Railway

---

## Learning Objectives

This project demonstrates:

- Flask routing
- SQLAlchemy models
- CRUD operations
- Database relationships
- Template inheritance (Jinja2)
- REST-style endpoints
- AJAX requests with Axios
- Data visualization using Chart.js
- Responsive web design with Tailwind CSS

