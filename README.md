# Smart Parking System

<div align="center">
  <img src="assets/images/smart_park_logo.png" alt="Smart Park Logo" width="300" />
  
  A modern Flutter application designed to help users find and manage parking spaces using real-time location services and Firebase backend.

  ![Flutter](https://img.shields.io/badge/Flutter-3.9.0+-blue?style=flat-square&logo=flutter)
  ![Dart](https://img.shields.io/badge/Dart-3.0+-blue?style=flat-square&logo=dart)
  ![Firebase](https://img.shields.io/badge/Firebase-Integrated-orange?style=flat-square&logo=firebase)
  ![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
</div>

---

## Features

- **User Authentication**: Secure login and registration using Firebase Authentication
- **Real-time Location Tracking**: Track user location using GPS with Geolocator
- **Parking Space Discovery**: Find available parking spots near your location using Geocoding
- **Firebase Integration**: Cloud-based data storage with Firestore
- **Multi-platform Support**: Works on Android, iOS, Web, Linux, macOS, and Windows

## Expected Results & Functionality

### User-Facing Features:
1. **Authentication Results**
   - Users can create accounts and log in securely
   - Session management and user profile persistence
   
2. **Location-Based Parking Search**
   - Real-time GPS location tracking (with user permission)
   - Display of nearby parking locations on an interactive map
   - Distance calculations to each parking spot
   
3. **Parking Information Display**
   - Availability status (available/occupied spaces)
   - Parking rates and pricing information
   - Operating hours and special conditions
   - User reviews and ratings
   
4. **Reservation & Booking**
   - Reserve parking spaces in advance
   - Real-time availability updates
   - Payment processing integration
   
5. **User Management**
   - View booking history
   - Manage saved locations
   - Receive notifications for reservations and availability

### Data Results:
- Real-time parking space availability data stored in Firestore
- User location history and preferences
- Booking transactions and history
- Analytics on parking usage patterns

## Technologies Used

- **Flutter 3.9.0+**: Cross-platform mobile development framework
- **Firebase Core & Auth**: Backend authentication and cloud services
- **Firestore**: Real-time database for parking data
- **Geolocator**: GPS and location services
- **Geocoding**: Address conversion and location services

## Installation

### Prerequisites
- Flutter SDK (3.9.0 or higher)
- Firebase project setup
- Android Studio or Xcode for mobile development

### Installation Steps

1. Clone the repository:
```bash
git clone https://github.com/ajayreddy510/Smart-Parking-System.git
cd Smart-Parking-System
```

2. Install dependencies:
```bash
flutter pub get
```

3. Configure Firebase:
   - Follow [Firebase setup guide](https://firebase.google.com/docs/flutter/setup)
   - Add your `google-services.json` for Android
   - Add your `GoogleService-Info.plist` for iOS

4. Run the application:
```bash
# Run on Android
flutter run -d android

# Run on iOS
flutter run -d ios

# Run on Web
flutter run -d web
```

## Screenshots & App Interface

The application includes the following key screens:

| Feature | Description |
|---------|-------------|
| **Login Screen** | Secure Firebase authentication with email/password |
| **Home Screen** | Dashboard showing nearby parking locations and availability |
| **Map View** | Interactive map displaying parking spots with real-time locations |
| **Parking Details** | Detailed information about selected parking including rates and reviews |
| **Booking Screen** | Reserve parking spaces with date/time selection |
| **My Bookings** | View active and past reservations |
| **Profile Screen** | Manage user account and preferences |

---

## Project Structure

```
lib/
├── main.dart           # Application entry point
└── ...                 # Additional Dart files

assets/
├── images/             # App images and logos

android/               # Android-specific files
ios/                   # iOS-specific files
web/                   # Web platform files
linux/                 # Linux platform files
macos/                 # macOS platform files
windows/               # Windows platform files
```

## Dependencies

See `pubspec.yaml` for the complete list of dependencies including:
- firebase_core: ^3.8.1
- firebase_auth: ^5.3.3
- cloud_firestore: ^5.5.0
- geolocator: ^13.0.2
- geocoding: ^3.0.0

## Support

For help with Flutter development, visit the [Flutter documentation](https://docs.flutter.dev/).

## License

This project is open source and available under the MIT License.

## Author

Created by Ajay Reddy (ajayreddy510)
