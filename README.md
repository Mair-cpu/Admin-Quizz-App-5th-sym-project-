# Admin Quizzz - Quiz Management Application

A comprehensive Android application for managing and administering quiz content with an intuitive user interface.

## 📱 Features

- **Quiz Category Management** - Upload and organize quiz categories with name and image
- **Splash Screen** - Professional splash screen with 2-second delay and smooth transitions to main activity
- **Navigation Drawer** - Side navigation menu for easy access to app features
- **Toolbar** - Modern toolbar with menu icon and status bar customization (Navy Blue theme)
- **Material Design** - Modern UI following Material Design 3 guidelines
- **Responsive Layout** - Optimized for various Android devices using ConstraintLayout
- **Edge-to-Edge Display** - Full-screen immersive experience support
- **Image Picker** - Select category images from device gallery
- **Category Form** - Input fields for category name and image upload
- **Custom Status Bar** - Dynamic status bar color with light icon support for API 6.0+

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
The entry point of the application that displays a professional splash screen. Features include:
- **2-second delay** before transitioning to MainActivity
- **Status bar customization** with Navy Blue color (API 6.0+)
- **Light status bar icons** for better visibility on colored backgrounds
- **Smooth navigation** transition using Intent and finish()

### MainActivity
The primary activity serving as the main hub of the application. Features include:
- **Navigation Drawer** for accessing different sections
- **Toolbar** with menu icon for drawer toggle
- **Navy Blue theme** consistent with app branding
- **Edge-to-Edge** display support for modern Android devices

### UploadCategoryActivity
Allows administrators to upload and manage quiz categories. Features include:
- **Image picker** - Select category images (120dp x 120dp display)
- **Category name input** - EditText field for category naming
- **Image preview** - Shows selected image with border styling
- **Form submission** - Upload category data with validation
- **Custom styling** - Themed input fields and image borders

## 📦 Data Models

### CatagoryModel
Data model for quiz categories with the following properties:
- **categoryName** (String) - Name of the quiz category
- **categoryImage** (String) - URL or path to category image
- **key** (String) - Unique identifier for the category
- **Getters/Setters** - Full accessor methods for all properties
- **Empty Constructor** - For Firebase/database serialization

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

## 🎯 Core Functionalities

### 1. Splash Screen Navigation
- Automatic transition from SplashScreenActivity to MainActivity after 2 seconds
- Custom status bar color (Navy Blue) for branding consistency
- Light status bar icons for enhanced visibility

### 2. Category Management System
- **Add Category** - Create new quiz categories with name and image
- **Image Upload** - Select and preview category images
- **Data Validation** - Ensure required fields are filled before submission
- **Database Integration** - Store categories (Firebase-ready model)

### 3. User Interface Components
- **Navigation Drawer** - Access to multiple menu options
- **Toolbar with Menu Icon** - Drawer toggle functionality
- **EditText Fields** - Input for category information
- **ImageView** - Display selected category images
- **ConstraintLayout** - Responsive design that adapts to different screen sizes

### 4. Material Design Implementation
- Navy Blue color theme throughout the app
- Material 3 components and styling
- Proper spacing and padding for content
- Dark mode support with separate theme files

## 🔗 Architecture Overview

```
SplashScreenActivity
    ↓ (2 second delay)
MainActivity (with Navigation Drawer)
    ├─ Navigation Menu
    └─ Upload Category Section
        └─ UploadCategoryActivity
            ├─ Image Picker
            ├─ Category Form (name input)
            └─ CatagoryModel (data storage)
```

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
