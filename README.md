# Smart-Reminder-Android-App
A smart and user-friendly Android Reminder App developed to help users manage daily tasks, schedule important reminders, set priorities, and receive timely notifications so they never miss important activities.
# Reminder App 📅

## Project Overview

Reminder App is an Android-based application designed to help users organize their daily activities and manage important tasks efficiently. The application allows users to create, schedule, edit, view, and delete reminders with specific dates, times, descriptions, and priority levels.

It provides a simple and intuitive interface with a notification system that alerts users about their scheduled tasks at the selected time.

## Features

- **Add Reminders:** Create reminders with titles, descriptions, dates, and times.
- **Schedule Notifications:** Receive notifications for scheduled reminders.
- **Priority Management:** Categorize reminders into High, Medium, and Low priorities.
- **Repeat Options:** Includes None, Daily, Weekly, and Custom repeat options in the reminder interface.
- **Edit Reminders:** Update existing reminder details.
- **Delete Reminders:** Remove reminders using swipe gestures.
- **Search Reminders:** Quickly find reminders by searching their titles.
- **Reminder Details:** View complete information about individual reminders.
- **Profile Management:** Manage profile information and profile picture.
- **Dark Mode:** Switch between light and dark mode.
- **Notification Settings:** Manage notification preferences.

## Technology Stack

- **Programming Languages:** Java, Kotlin
- **Platform:** Android
- **IDE:** Android Studio
- **Database:** SQLite
- **UI Components:** XML Layouts, Material Components
- **Android Libraries:** AndroidX, RecyclerView, CardView, WorkManager
- **Notification System:** Android Notifications and AlarmManager

## Application Workflow

1. Open the Reminder App.
2. Navigate to the Add Reminder section.
3. Enter the reminder title and description.
4. Select the required date and time.
5. Choose a priority level.
6. Save the reminder.
7. Receive a notification when the scheduled time arrives.
8. View, edit, search, or delete reminders whenever required.

## Project Structure

- `MainActivity` – Main application screen and navigation.
- `AddReminderActivity` – Creates and updates reminders.
- `HomeFragment` – Displays and searches saved reminders.
- `DBHelper` – Handles SQLite database operations.
- `ReminderModel` – Represents reminder data.
- `ReminderAdapter` – Displays reminders using RecyclerView.
- `ReminderReceiver` – Handles reminder broadcast notifications.
- `ReminderWorker` – Handles notification work.
- `ViewReminderActivity` – Displays individual reminder details.
- `ProfileActivity` – Manages profile and application settings.

## Installation

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies.
4. Connect an Android device or start an emulator.
5. Click the Run button to build and launch the application.

## Project Objective

The main objective of this project is to develop a practical Android application that simplifies daily task management through scheduled reminders, priority management, and timely notifications.

## Developer

Developed as an Android Application Development Project.

**Technologies:** Java | Kotlin | Android Studio | SQLite
