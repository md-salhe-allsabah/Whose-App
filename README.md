# Whose-App — Cross-Platform Messaging Application

<p align="center">
  <a href="https://github.com/md-salhe-allsabah/Whose-App">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github" alt="GitHub Repository" />
  </a>
  <img src="https://img.shields.io/badge/Flutter-Cross--Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-Programming%20Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
</p>

**Whose-App** is a cross-platform messaging application built with Flutter and Dart. The project is designed around many-to-many communication, providing a foundation for users to connect and communicate through a shared messaging platform.

The application integrates Firebase services for backend capabilities, including authentication, cloud database functionality, and messaging infrastructure.

## Features

- **Cross-Platform Development:** Built with Flutter for a shared application codebase across supported platforms.
- **Messaging Application:** Designed to support many-to-many communication.
- **Firebase Authentication:** Firebase Authentication dependency for user authentication functionality.
- **Cloud Database:** Cloud Firestore integration for cloud-based data management.
- **Messaging Infrastructure:** Firebase Cloud Messaging integration for push notification capabilities.
- **Custom Interface:** Uses Google Fonts and custom application assets.
- **Flutter UI Components:** Uses Material Design and Cupertino icon support.

## Tech Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application framework |
| Dart | Application programming language |
| Firebase Core | Firebase initialization |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| Firebase Cloud Messaging | Push messaging infrastructure |
| Google Fonts | Typography |
| Cupertino Icons | Platform-style icons |

## Project Structure

```text
Whose-App/
├── android/              # Android platform configuration
├── ios/                  # iOS platform configuration
├── linux/                # Linux platform configuration
├── macos/                # macOS platform configuration
├── web/                  # Web platform configuration
├── windows/              # Windows platform configuration
├── assets/
│   ├── backgroundImage.jpg
│   └── whoseApp_icon.png
├── lib/                  # Main Flutter application source
├── test/                 # Application tests
├── firebase.json         # Firebase configuration
├── pubspec.yaml          # Dependencies and project configuration
├── pubspec.lock          # Locked dependency versions
└── README.md
```

## Getting Started

### Prerequisites

Before running the project, make sure you have:

- Flutter SDK installed
- Dart SDK compatible with the project
- Android Studio or Visual Studio Code
- An Android emulator, iOS simulator, or supported device
- A Firebase project configured for your target platforms

### 1. Clone the Repository

```bash
git clone https://github.com/md-salhe-allsabah/Whose-App.git
```

### 2. Navigate to the Project

```bash
cd Whose-App
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Configure Firebase

Connect the application to your own Firebase project.

Configure Firebase for the platforms you intend to run and ensure the relevant Firebase configuration files are present. You can use FlutterFire CLI to configure Firebase:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Enable the Firebase services required by the application in your Firebase project.

### 5. Run the Application

```bash
flutter run
```

## Useful Flutter Commands

Check available devices:

```bash
flutter devices
```

Analyze the project:

```bash
flutter analyze
```

Run tests:

```bash
flutter test
```

Update dependencies:

```bash
flutter pub upgrade
```

## Firebase Services

The project includes dependencies for the following Firebase services:

- **Firebase Core:** Initializes Firebase in the Flutter application.
- **Firebase Authentication:** Provides authentication capabilities.
- **Cloud Firestore:** Provides cloud database functionality.
- **Firebase Cloud Messaging:** Provides push notification infrastructure.

Firebase configuration and service setup are required before running the application with your own Firebase project.

## Future Improvements

Potential areas for further development include:

- Improving the messaging experience.
- Enhancing the user interface and user experience.
- Adding additional communication features.
- Improving application performance and reliability.
- Expanding platform-specific testing.

## Author

**MD Salhe Allsabah**

- GitHub: [md-salhe-allsabah](https://github.com/md-salhe-allsabah)
- Repository: [Whose-App](https://github.com/md-salhe-allsabah/Whose-App)

---

<p align="center">Built with ❤️ using Flutter and Firebase.</p>
