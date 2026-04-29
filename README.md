#  Student Forum & Contact Application

A full-featured Android application that enables students to authenticate, participate in a discussion forum, and submit inquiries. Demonstrates core Android development skills with Firebase integration, Material Design UI, and real-time data handling.

---

## 📱 App Overview

| Feature | Description |
|---------|-------------|
| **Login System** | Email/password authentication with Firebase Realtime Database |
| **Student Forum** | Real-time messaging platform where students can post and view discussions |
| **Contact Support** | Inquiry form for students to submit questions to administrators |

---

## 🛠 Tech Stack

### Framework & Language
- **Language:** Java
- **Min SDK:** 21 (Android 5.0 Lollipop)
- **Target SDK:** 31 (Android 12)
- **Compile SDK:** 31

### Key Libraries & Dependencies
- **Firebase Realtime Database** (20.0.3) - Backend data storage
- **Material Components** (1.4.0) - Modern UI design
- **AndroidX** - AppCompat, Navigation, ConstraintLayout
- **ViewBinding** - Type-safe view access

### Build Tools
- **Gradle** - Build automation
- **ProGuard** - Code obfuscation

---

## 🚀 How to Run

### Prerequisites
- Android Studio (Arctic Fox or later recommended)
- Java Development Kit (JDK) 8+
- Android SDK with API 31

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone 
   cd I021Task
   ```

2. **Open in Android Studio**
   - File → Open → Select the project folder
   - Wait for Gradle sync to complete

3. **Configure Firebase**
   - Replace `app/google-services.json` with your own Firebase config file
   - Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
   - Enable Realtime Database and set rules to read/write true (for development)

4. **Build & Run**
   - Build → Build APK
   - Run → Run 'app' (or install the generated APK on device/emulator)

### Database Structure
```
/users/{email}/password
/messages/{messageId}/name, question, id
/asking/{inquiryId}/name, question
```

---

## 📂 Project Structure

```
I021Task/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/i021task/
│   │   │   ├── MainActivity.java       # Login screen
│   │   │   ├── ForumActivity.java      # Forum with real-time messages
│   │   │   ├── ContactActivity.java    # Contact inquiry form
│   │   │   └── Student.java            # Data model
│   │   ├── res/
│   │   │   ├── layout/                 # XML layouts
│   │   │   ├── drawable/               # Icons, backgrounds
│   │   │   ├── values/                 # Colors, strings, themes
│   │   │   └── navigation/             # Nav graph
│   │   └── AndroidManifest.xml
│   ├── build.gradle
│   └── google-services.json            # Firebase config
├── build.gradle                         # Root build file
├── settings.gradle
└── gradle/wrapper/                      # Gradle wrapper
```

---

## 💡 What I Learned

### Core Skills Demonstrated

| Skill | Implementation |
|-------|----------------|
| **Android Fundamentals** | Activities, Intents, XML Layouts, ViewBinding |
| **Firebase Integration** | Realtime Database, CRUD operations, Listeners |
| **UI/UX Design** | Material Design, DrawerLayout, Navigation |
| **Data Handling** | ArrayAdapter, ListView, Model classes |
| **Async Programming** | Firebase ChildEventListener, ValueEventListener |
| **Build Configuration** | Gradle, Dependencies, ProGuard |

### Key Concepts Applied

- **Authentication Flow** - Custom email/password validation stored in Firebase
- **Real-time Data Sync** - Live forum updates using Firebase listeners
- **Navigation** - Activity-based navigation with Intent extras
- **Error Handling** - Toast messages for user feedback
- **Material Design** - Consistent theming with colors, dimensions, styles

