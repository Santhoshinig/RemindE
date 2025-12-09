# RemindMe - React Native Reminder App

A beautiful reminder app with Google Sign-In and Email/Password authentication, styled in light purple and white theme.

## Features

- ✅ Google Sign-In authentication
- ✅ Email/Password login with validation
- ✅ Light purple and white theme
- ✅ Clean and modern UI
- ✅ Automatic navigation to home screen after login

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Google Sign-In for Android

You need to add the SHA-1 certificate fingerprint to your Google Cloud Console:

1. Generate debug keystore SHA-1:
```bash
cd android
./gradlew signingReport
```

2. Copy the SHA-1 fingerprint from the output
3. Go to Google Cloud Console > Your Project > Credentials
4. Add the SHA-1 to your Android OAuth client

### 3. Download google-services.json

1. Go to Firebase Console (or Google Cloud Console)
2. Download the `google-services.json` file
3. Place it in the root of the RemindMe project folder

### 4. Run the App

For Android:
```bash
npm run android
```

For iOS (requires Mac):
```bash
npm run ios
```

For Web:
```bash
npm run web
```

## Credentials Used

- **Web Client ID**: `642776732777-rf95dcb7dk1joiolmmu31fb4o5dc3m.apps.googleusercontent.com`
- **Android Client ID**: `642776732777-ff2jyjtqajqmaf5g8urgeveuhjljdrkolg.apps.googleusercontent.com`

## Email/Password Validation

- Email must be in valid format (example@domain.com)
- Password must be at least 6 characters long

## Theme Colors

- Primary Purple: `#7C3AED`
- Light Purple Background: `#F5F3FF`
- Purple Border: `#E9D5FF`
- White: `#FFFFFF`

## Project Structure

```
RemindMe/
├── App.js                 # Main app component
├── screens/
│   ├── LoginScreen.js     # Login with Google & Email/Password
│   └── HomeScreen.js      # Home screen after login
├── app.json              # Expo configuration
└── package.json          # Dependencies
```

## Notes

- The email/password login is currently a demo implementation (no backend)
- Google Sign-In requires proper configuration in Google Cloud Console
- Make sure to add your app's package name and SHA-1 certificate to Google Cloud Console
