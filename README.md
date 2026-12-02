# EVERYHEALTH — Android Client

An Android application for exercise discovery, recommendations, and schedule management designed for people with physical disabilities.

Developed by Team HMH at Ewha Womans University for the 2024 Google Solution Challenge.

![EVERYHEALTH project overview](https://github.com/Solution-Challenge-HMH/every-health-android/assets/110734087/15173395-304f-4e6b-b379-a7e5ab2808d5)

## Overview

EVERYHEALTH aims to support people with physical disabilities in planning and tracking their exercise routines. The Android client connects to the project's backend API and provides interfaces for user profiles, exercise recommendations, bookmarks, and calendar-based workout planning.

## Key Features

- **Account and profile management:** Google Sign-In, Firebase Authentication, and backend account integration. User profiles include physical ability level and body-region information.
- **Exercise discovery:** Browse exercises with duration, difficulty, descriptions, precautions, and references.
- **Exercise recommendations:** Retrieve and display recommendations from the backend, including a recommended exercise of the day.
- **Bookmarks:** Save and remove favorite exercises through the backend API.
- **Workout planning:** Create, view, update, and delete exercise plans by date using a calendar interface.
- **Progress tracking:** Record completed exercise time and track plan completion.
- **Stopwatch:** Measure workout duration with start, pause, stop, and lap controls.

## Technology Stack

| Component | Technologies |
|---|---|
| Language | Kotlin 1.9.0 |
| Platform | Android SDK (compile 34, target 33, minimum 28) |
| UI | AndroidX, Material Components, XML layouts, RecyclerView, View Binding |
| State management | Android ViewModel, LiveData, Flow |
| Local persistence | Room 2.6.1 (SQLite), DAO, repository pattern |
| Networking | Retrofit 2.9.0, OkHttp, Gson |
| Authentication | Google Sign-In, Firebase Authentication, backend bearer tokens |
| Asynchronous operations | Kotlin coroutines, Retrofit callbacks |
| Build | Gradle 8.0, Android Gradle Plugin 8.1.3 |

## Client Architecture

The application uses MVVM-style components for local data management, alongside direct Retrofit calls from UI components for remote operations. Room stores exercise and plan records locally; the backend provides account, exercise, recommendation, and scheduling APIs.

```mermaid
flowchart TD
    UI[Activities, Fragments, Adapters and Dialogs]
    VM[ExerciseViewModel / PlanViewModel]
    Repo[Local Repositories]
    DAO[Room DAOs]
    DB[(Local SQLite Databases)]
    API[Retrofit / OkHttp]
    BE[EVERYHEALTH Backend API]
    AUTH[Google Sign-In / Firebase Auth]
    UI --> VM
    VM --> Repo
    Repo --> DAO
    DAO --> DB
    DB -. Observable local data .-> VM
    VM -. LiveData .-> UI
    UI --> API
    API --> BE
    UI --> AUTH
```

### Local Data Models

| Entity | Main fields |
|---|---|
| Exercise | ID, name, duration, difficulty, description, precautions, reference, bookmark state |
| Plan | ID, exercise ID and name, scheduled date, planned duration, completed duration, completion state |

Room DAOs expose observable exercise lists, bookmarked exercises, and date-specific plans. ViewModels use coroutines for local database operations and expose observable data to UI components.

## Backend API Integration

The client defines 13 Retrofit service methods across the following API groups. The recommendation algorithm itself is outside this Android repository.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/user/login` | Backend login |
| POST | `/user/info` | Submit user profile |
| GET | `/exercise` | Retrieve exercise list |
| GET | `/exercise/{exerciseId}` | Retrieve exercise details |
| GET | `/exercise/recommended` | Retrieve recommended exercise |
| POST | `/exercise/{exerciseId}/bookmark` | Add bookmark |
| DELETE | `/exercise/{exerciseId}/bookmark` | Remove bookmark |
| POST | `/plan` | Create exercise plan |
| GET | `/plan` | Retrieve today's plans |
| GET | `/plan?date=...` | Retrieve plans for a selected date |
| GET | `/plan/calendar` | Retrieve calendar plans |
| PATCH | `/plan/{planId}` | Update exercise plan |
| DELETE | `/plan/{planId}` | Delete exercise plan |

## Project Structure

```text
app/src/main/
├── java/com/example/solutionchallenge/
│   ├── activity/       # Screens and navigation
│   ├── adapter/        # RecyclerView and ViewPager adapters
│   ├── datamodel/      # Exercise and plan entities
│   ├── db/             # Room databases and DAOs
│   ├── decorator/      # Calendar decorators
│   ├── dialog/         # Planning and exercise dialogs
│   ├── fragment/       # Exercise and calendar views
│   ├── repository/     # Local data access
│   ├── serverdata/     # Retrofit service and API models
│   └── viewmodel/      # Observable UI state
└── res/                # Layouts, images and other resources
```

## Getting Started

This repository contains a 2024 student project prototype. Running the full application requires an appropriately configured Firebase project, Google Sign-In integration, and a compatible backend API. Historical external services may no longer be available.

1. Clone the repository:

   ```bash
   git clone https://github.com/Solution-Challenge-HMH/every-health-android.git
   cd every-health-android
   ```

2. Open the project in Android Studio. Install Android SDK 34 and use a JDK compatible with Android Gradle Plugin 8.1.3 (JDK 17).
3. Configure a Firebase Android app with the corresponding application ID and signing certificate, and supply the project's `app/google-services.json` configuration.
4. Configure the backend base URL in `serverdata/ServiceCreator.kt` and update the authentication integration to use a secure server-side OAuth flow. Never embed confidential OAuth credentials in an Android application.
5. Sync Gradle and build a debug APK:

   ```bash
   ./gradlew assembleDebug
   ```

6. Run the application on an Android emulator or device (API level 28 or higher).

These steps describe the intended setup; current build and backend availability have not been verified.

## Android Team

| Member | Role |
|---|---|
| Minseo Son | Android / Frontend Developer |
| MinGyeong Song | Android / Frontend Developer |

Ewha Womans University

## Project Links

- [EVERYHEALTH — Project Organization](https://github.com/Solution-Challenge-HMH)
- [Android Client](https://github.com/Solution-Challenge-HMH/every-health-android)

## Project Status

Academic prototype developed for the 2024 Google Solution Challenge. Exercise recommendations and precautions are informational and are not a substitute for individualized medical or rehabilitation advice.
