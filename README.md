# Handyman Service Flutter Apps

This repository contains two Flutter mobile applications for an on-demand home services platform:

## Apps

### 1. User App (`user app/handyman_user_flutter_app`)
- **Package Name**: `com.pradeepx.servicebooking`
- **Description**: Customer-facing app for booking home services
- **Features**:
  - Browse and search services
  - Book appointments with service providers
  - Track booking status
  - Make payments
  - Chat with providers
  - Rate and review services

### 2. Provider App (`provider-handyman app/provider_flutter_app`)
- **Package Name**: `com.pradeepx.provider`
- **Description**: Service provider/handyman app for managing bookings
- **Features**:
  - Manage service requests
  - Accept/reject bookings
  - Track earnings
  - Chat with customers
  - Update service status

## Configuration

### API Endpoint
Both apps are configured to connect to: `https://pradeepx.com`

### Firebase Authentication
- Google Sign-In enabled
- Phone/OTP authentication enabled
- Firebase Project ID: `handyman-f0c74`

### SHA-1 Certificate Fingerprint
```
3E:D6:AD:51:C9:79:8A:5D:06:42:AC:68:69:D6:74:6A:1A:8F:B6:56
```

## Setup Instructions

### Prerequisites
- Flutter SDK 3.41.1 or later
- Dart 3.11.0 or later
- Android Studio / VS Code
- Android SDK (API 36 for Android 16)

### Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "Mobile app"
   ```

2. **Install dependencies for User App**
   ```bash
   cd "user app/handyman_user_flutter_app"
   flutter pub get
   ```

3. **Install dependencies for Provider App**
   ```bash
   cd "provider-handyman app/provider_flutter_app"
   flutter pub get
   ```

4. **Configure Firebase** (if using your own Firebase project)
   - Place `google-services.json` in `android/app/` directory
   - For iOS, place `GoogleService-Info.plist` in `ios/Runner/` directory
   - Enable Google Sign-In and Phone authentication in Firebase Console

5. **Run the app**
   ```bash
   flutter run
   ```

### Building APK

```bash
# Debug APK
flutter build apk --debug

# Release APK
flutter build apk --release
```

## Project Structure

```
Mobile app/
├── user app/
│   └── handyman_user_flutter_app/
│       ├── lib/
│       │   ├── main.dart
│       │   ├── screens/
│       │   ├── services/
│       │   ├── utils/
│       │   └── ...
│       ├── android/
│       ├── ios/
│       └── pubspec.yaml
├── provider-handyman app/
│   └── provider_flutter_app/
│       ├── lib/
│       │   ├── main.dart
│       │   ├── screens/
│       │   ├── services/
│       │   ├── utils/
│       │   └── ...
│       ├── android/
│       ├── ios/
│       └── pubspec.yaml
└── README.md
```

## Technologies Used

- **Flutter**: Cross-platform mobile development
- **Dart**: Programming language
- **Firebase**: Authentication and notifications
- **Google Maps**: Location services
- **Various Payment Gateways**: Stripe, Razorpay, PayPal, etc.

## License

This project is proprietary software. All rights reserved.

## Support

For support, contact: hello@iqonic.design
