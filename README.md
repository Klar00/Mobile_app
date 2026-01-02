# Mobile_app


# Study Planner – Android Application

This repository contains an **Android application project** called **Study Planner**, created as a final coursework project. The app is designed to help students plan school or university classes using a simple, offline-first approach.

---

## Application Overview

* **Application name:** Study Planner
* **Platform:** Android
* **Programming language:** Kotlin
* **UI framework:** Jetpack Compose + Material 3
* **Data storage:** SharedPreferences (JSON, offline mode)
* **Internet connection:** Not required

The main goal of the application is to simplify **daily and weekly class planning** by allowing users to add, view, edit, and delete lessons.

---

## Project Goal

The objective of this project was to:

* build a fully functional **offline Android application**,
* practice modern Android development using **Jetpack Compose**,
* implement CRUD operations for lesson management,
* design a clear and user-friendly interface following **Material 3** guidelines.

---

## Application Features

The application allows the user to:

* add new lessons by providing:

  * day of the week,
  * subject name,
  * time in `HH:MM` format,
* view lessons in two modes:

  * **Week view** – all lessons grouped by day,
  * **Day view** – lessons for a selected day only,
* edit existing lessons,
* delete lessons,
* automatically save data locally,
* sort lessons within a day by time.

All data is stored locally in JSON format and remains available after restarting the app.

---

## User Interface Structure

The application consists of a single main screen with the following sections:

### Top App Bar

* Application title: **"Study Planner"**

### View Mode Switch

* Toggle between **Week** and **Day** view using FilterChips
* In Day view, an additional day-of-week selector is displayed

### Lesson Form

* Day selector (in Week mode)
* Text field: subject
* Text field: time (`HH:MM`)
* **Add** button
* **Clear** button

### Lesson List

* **Week view:** lessons grouped by day with headers (Mon, Tue, etc.)
* **Day view:** lessons for a single selected day
* Each lesson is displayed on a card with:

  * **Edit** button
  * **Delete** button

### Edit Dialog

* Implemented using `AlertDialog`
* Allows changing day, subject, and time
* **Save** / **Cancel** actions

---

## Data Validation

The application validates user input:

* subject field cannot be empty,
* time must follow the `HH:MM` format:

  * `HH`: 00–23
  * `MM`: 00–59

If validation fails, an error message is displayed.

---

## Data Model

### Day Enum

```
MON, TUE, WED, THU, FRI, SAT, SUN
```

### Lesson Object

* `id`: String (unique identifier, e.g. timestamp)
* `day`: Day
* `subject`: String
* `hour`: String (`HH:MM`)

---

## Local Data Storage

* Data is stored in **SharedPreferences** under the key `lessons_json`
* Operations:

  * Load data on app start (`LaunchedEffect`)
  * Save data after add, edit, or delete
  * Sort lessons by day and time (converted to minutes)

---

## Non-functional Requirements

* Works completely offline
* Fast startup time
* No user accounts or login required
* Simple, clean, and readable UI
* Easily extendable for future features

---

## Summary

**Study Planner** is a lightweight Android application that fulfills basic class planning needs. It offers clear daily and weekly views, full CRUD functionality for lessons, and reliable local data storage. The project demonstrates practical use of **Kotlin**, **Jetpack Compose**, and modern Android development practices, and can be easily extended with additional features in the future.
