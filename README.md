# GamView

GamView is a Flutter application for discovering games, reading and managing news, browsing game categories, writing reviews, and organizing a personal game list.

## Features

- Firebase authentication and registration
- Home feed with games and news
- Game discovery and category browsing
- Game detail and review screens
- Personal game lists with statuses such as On Progress, Wishlist, Finished, and Favorited
- User profiles and profile images
- Firebase-backed news and game management

## Technology

- Flutter and Dart
- Firebase Core, Authentication, Cloud Firestore, and Storage
- Provider for application state management

## Project Structure

```text
lib/
  Admin/       Administration screens
  Models/      Application data models
  Provider/    Provider-based state management
  Screen/      Main application screens
  Service/     Firebase and data services
  Widget/      Reusable UI components
assets/
  Images/      Local application images
  Icon/        Platform and category icons
test/          Flutter tests
```

## Prerequisites

- Flutter SDK with Dart 3.1 or newer
- An Android device/emulator or another configured target platform
- A Firebase project
- FlutterFire CLI for generating platform configuration

Verify your local setup:

```bash
flutter doctor
flutter --version
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Tqim88/GamView-App.git
cd GamView-App
```

2. Install the Flutter dependencies:

```bash
flutter pub get
```

3. Configure Firebase:

The Android project currently includes `android/app/google-services.json`, and the app also contains web and Android options in `lib/firebase_options.dart`.

For a new Firebase project or updated app configuration, install and run FlutterFire CLI:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

4. Run the app:

```bash
flutter run
```

For a specific Android device:

```bash
flutter devices
flutter run -d <device-id>
```

## Firebase Data

The app expects Firebase services to be enabled and uses Firestore collections and Firebase Storage. Configure Authentication, Cloud Firestore, and Storage rules for the collections and uploaded profile assets used by the app before deploying it.

The app is currently most complete for Android and web. Additional iOS, macOS, Windows, or Linux Firebase options may require running `flutterfire configure` for the target platforms.

## Running Tests

```bash
flutter test
```

## Useful Commands

```bash
flutter analyze
flutter pub outdated
flutter clean
flutter pub get
flutter build apk
```
