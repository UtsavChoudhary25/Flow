# Flow

Flow is a simple Android application developed as part of the **Mobile Application Development (MAD) Lab**. The project demonstrates navigation between multiple activities using **Explicit Intents**.

The app starts with a login screen and navigates to a personalized home screen after successful input.

## Features

* Login screen with username and password
* Navigation from `LoginActivity` to `HomeActivity`
* Passing username data between activities using Intent extras
* Personalized welcome message
* Light and dark mode
* Custom application icon
* Logout navigation back to the login screen
* Simple dashboard-style home screen

## Tech Stack

* **Language:** Kotlin
* **UI:** XML
* **IDE:** Android Studio
* **Build System:** Gradle
* **Minimum SDK:** 24
* **Compile SDK:** 37.1

## Project Structure

```text
Flow/
├── app/
│   └── src/
│       └── main/
│           ├── java/com/utsav/flow/
│           │   ├── LoginActivity.kt
│           │   └── HomeActivity.kt
│           │
│           ├── res/
│           │   └── layout/
│           │       ├── activity_login.xml
│           │       └── activity_home.xml
│           │
│           └── AndroidManifest.xml
│
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## Activity Flow

```text
LoginActivity
      |
      | Explicit Intent
      v
HomeActivity
      |
      | Logout Intent
      v
LoginActivity
```

## Intent Implementation

The login activity creates an explicit Intent to open `HomeActivity`:

```kotlin
val intent = Intent(this, HomeActivity::class.java)
intent.putExtra("USERNAME", name)
startActivity(intent)
```

The username is retrieved in `HomeActivity` using:

```kotlin
val username = intent.getStringExtra("USERNAME")
```

This demonstrates both **activity navigation** and **data transfer using Intent extras**.

## Screens

### Login

The login screen provides username and password fields along with a login button.

### Home

The home screen displays a personalized greeting and provides access to the application's dashboard features.

## Getting Started

### Prerequisites

* Android Studio
* Android SDK
* Android device or emulator

### Run the Project

1. Clone the repository.

```bash
git clone https://github.com/UtsavChoudhary25/Flow.git
```

2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies.
4. Connect an Android device or start an emulator.
5. Click **Run**.

## Academic Information

**Course:** Mobile Application Development (MAD)
**Experiment:** Implement an Android application to demonstrate linking activities using Intents.

## Author

**Utsav Choudhary**
**25MCAR0125**

MCA — Jain (Deemed-to-be) University
