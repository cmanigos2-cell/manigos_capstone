# Class Timetable Mobile Application

## Project Overview

Class Timetable is a Flutter-based mobile application designed to help students organize and manage their daily and weekly class schedules.

The application allows students to view their classes, add new schedules, edit existing class information, and delete unnecessary schedules. It also provides class reminder notifications and light and dark mode options.

## Project Objectives

- Provide an organized view of daily and weekly class schedules.
- Allow users to create, view, update, and delete class schedules.
- Store and retrieve class information using Firebase Cloud Firestore.
- Provide notifications 10 minutes before scheduled classes.
- Improve the user experience through light and dark themes.

## Developer Information

- **Student Name:** Charlie Manigos
- **Course:** Bachelor of Science in Information Technology (BSIT)
- **Subject:** CSIT284 – Platform-based Development (Mobile)
- **Section:** [Enter your section]

## Features

1. **Today's Classes** – View the scheduled classes for the current day.
2. **Weekly Timetable** – View class schedules organized by day.
3. **Add Class** – Create a new class schedule.
4. **Edit Class** – Update existing class information.
5. **Delete Class** – Remove unnecessary class schedules.
6. **Firebase Integration** – Store and manage schedules through Cloud Firestore.
7. **Class Notifications** – Receive reminders 10 minutes before scheduled classes.
8. **Light and Dark Mode** – Switch between different application themes.
9. **Input Validation** – Validate required fields and class time entries.

## Technology Stack

- Flutter
- Dart
- Firebase Core
- Cloud Firestore
- Flutter Local Notifications
- Flutter Timezone
- Shared Preferences
- Android Studio / Visual Studio Code

## Project Structure

```text
capstone_manigos/
│
├── android/
├── ios/
├── lib/
│   ├── data/
│   │   ├── class_session.dart
│   │   └── schedule_data.dart
│   │
│   ├── screens/
│   │   ├── class_form_screen.dart
│   │   ├── home_screen.dart
│   │   ├── root_screen.dart
│   │   └── weekly_screen.dart
│   │
│   ├── services/
│   │   ├── class_repository.dart
│   │   ├── notification_service.dart
│   │   └── theme_controller.dart
│   │
│   ├── widgets/
│   ├── firebase_options.dart
│   └── main.dart
│
├── pubspec.yaml
├── firebase.json
└── README.md
```

## Installation and Setup

### Requirements

- Flutter SDK
- Dart SDK
- Visual Studio Code or Android Studio
- Android Emulator or Android device
- Firebase account

### Steps

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project folder:

```bash
cd capstone_manigos
```

3. Install the dependencies:

```bash
flutter pub get
```

4. Configure Firebase using your own Firebase project credentials if necessary.

5. Run the application:

```bash
flutter run
```

## Firebase Database

The application uses Firebase Cloud Firestore.

The main collection used by the application is:

- `classes`

The application supports the following database operations:

- Create class schedules.
- Read class schedules.
- Update class schedules.
- Delete class schedules.

## Notifications

The application schedules weekly class reminders 10 minutes before the scheduled starting time.

It uses Flutter Local Notifications and timezone support.

## Screenshots

Add your actual application screenshots here.

Recommended screenshots:

- Today's Classes screen
- Weekly Timetable screen
- Add Class screen
- Edit Class screen
- Light Mode
- Dark Mode
- Class Notification

Example:

```markdown
![Home Screen](screenshots/home_screen.png)
![Weekly Timetable](screenshots/weekly_screen.png)
![Add Class](screenshots/add_class.png)
```

## Known Limitations

- The application requires a working Firebase configuration and internet connection for Firestore operations.
- Notification delivery may depend on device permissions and operating system settings.

## Future Improvements

- Add user authentication.
- Add individual student accounts.
- Improve timetable customization.
- Add additional schedule management features.
- Improve synchronization and user experience.

## Conclusion

Class Timetable is developed to provide students with a convenient way to organize their academic schedules.

This project demonstrates the use of Flutter, Dart, Firebase Cloud Firestore, and mobile notification technologies.

Developed as part of CSIT284 Platform-based Development (Mobile) Capstone Project.
