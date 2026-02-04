# Admin Quizzz - Quiz Management Application

A comprehensive Android application for managing and administering quiz content with an intuitive user interface.

## 📱 Features

- **Quiz Category Management** - Upload and organize quiz categories
- **Splash Screen** - Professional splash screen with smooth transitions
- **Material Design** - Modern UI following Material Design 3 guidelines
- **Responsive Layout** - Optimized for various Android devices
- **Edge-to-Edge Display** - Full-screen immersive experience support

## 🛠 Tech Stack

- **Language:** Java
- **Build System:** Gradle (Kotlin DSL)
- **Minimum SDK:** Android 7.0 (API 24)
- **Target SDK:** Android 15 (API 36)
- **Compile SDK:** Android 15 (API 36)
- **Architecture:** androidx AppCompat, Material Components

## 📋 Prerequisites

- Android Studio (latest version)
- Java Development Kit (JDK 11 or higher)
- Android SDK (API 36)
- Git

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Mair-cpu/Admin-Quizz-App-5th-sym-project-.git
cd AdminQuizzz
```

### 2. Open in Android Studio

1. Launch Android Studio
2. Select **File** → **Open**
3. Navigate to the cloned project directory
4. Click **OK**

### 3. Build the Project

```bash
./gradlew build
```

### 4. Run the Application

Connect an Android device or start an emulator, then run:

```bash
./gradlew installDebug
```

Or use Android Studio's **Run** button.

## 📁 Project Structure

```
AdminQuizzz/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/adminquizzz/
│   │   │   │   ├── MainActivity.java              # Main activity
│   │   │   │   ├── SplashScreenActivity.java      # Splash screen
│   │   │   │   ├── UploadCategoryActivity.java    # Category upload
│   │   │   │   └── Models/
│   │   │   │       └── CatagoryModel.java         # Data model
│   │   │   ├── res/
│   │   │   │   ├── layout/                        # XML layouts
│   │   │   │   ├── drawable/                      # Vector drawables
│   │   │   │   ├── values/                        # Colors, strings
│   │   │   │   └── mipmap/                        # App icons
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/                           # Instrumented tests
│   │   └── test/                                  # Unit tests
│   └── build.gradle.kts                           # App module build config
├── gradle/                                        # Gradle wrapper
├── build.gradle.kts                               # Root build config
├── settings.gradle.kts                            # Gradle settings
├── gradle.properties                              # Gradle properties
├── local.properties                               # Local SDK configuration
└── README.md                                      # This file
```

## 📱 Activities

### SplashScreenActivity
The entry point of the application that displays a splash screen before launching the main interface.

### MainActivity
The primary activity that serves as the main hub of the application.

### UploadCategoryActivity
Allows administrators to upload and manage quiz categories.

## 🔧 Build Configuration

- **Source Compatibility:** Java 11
- **Target Compatibility:** Java 11
- **ProGuard/R8:** Enabled for release builds with optimization

## 📦 Dependencies

- **androidx.appcompat** - AppCompat support library
- **com.google.android.material** - Material Design components
- **androidx.activity** - Activity compatibility library
- **androidx.constraintlayout** - ConstraintLayout for layouts
- **androidx.test** - Testing libraries

## 🧪 Testing

Run unit tests:
```bash
./gradlew test
```

Run instrumented tests:
```bash
./gradlew connectedAndroidTest
```

## 🔒 Privacy & Security

- Follows Android security best practices
- Implements proper data extraction rules
- Backup rules configured for data security

## 📝 Development Guidelines

- Follow Material Design 3 specifications
- Use androidx libraries for compatibility
- Maintain Java code style consistency
- Add comprehensive comments for complex logic

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and enhancement requests.

## 📄 License

This project is part of the 5th Semester project curriculum.

## 👨‍💻 Author

**Mair-cpu**

## 📮 Support

For issues, questions, or suggestions, please open an issue on the GitHub repository.

---

**Last Updated:** February 2026
