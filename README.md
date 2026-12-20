# AgriDirect — Flutter Farming Marketplace

A Flutter mobile app for a two-sided farmer ↔ buyer marketplace: farmer and buyer roles, product listings with image upload, orders, in-app chat, and location fields.

> **Provenance and attribution**
>
> This repository was uploaded by [Harsh Kumar (@Harsh-jha23)](https://github.com/Harsh-jha23) as a single "initial commit". It is **not an original implementation**. It matches the app published by [@pravesh1731](https://github.com/pravesh1731) at **[pravesh1731/agriDirect](https://github.com/pravesh1731/agriDirect)** (identical README, `lib/features` layout and configuration).
>
> The broader AgriDirect team project lives at **[kritika1265/AgriDirect](https://github.com/kritika1265/AgriDirect)**, developed by @kritika1265 and @hastipatel404 and licensed MIT © 2025 "AgriDirect Development Team". That repository has a different, larger codebase and contains the original team commit history.
>
> **License status:** this copy currently has **no LICENSE file**. Because the code originates with the AgriDirect developers, a license should be confirmed with them before redistribution or reuse. Do not assume this copy is MIT-licensed until that is resolved.

## Overview

AgriDirect connects farmers directly with buyers, removing middlemen. Farmers publish products; buyers browse, place orders and chat with farmers. Each role has its own home, orders, chat and profile screens.

## Features (as implemented in `lib/`)

- Email/password onboarding and authentication screens for both roles
- Separate buyer and farmer navigation and home screens
- Farmer product listing/upload with image picking and Cloudinary upload call
- Buyer and farmer orders screens
- Real-time one-to-one chat (buyer ↔ farmer) with chat list and detail pages
- Profile pages with location fields (Geolocator/Geocoding)
- Light/dark theme toggle
- Firestore security rules for users, products, orders, buyer/farmer order copies, chats and messages

## Tech stack

- **App:** Flutter / Dart (SDK `^3.9.2`)
- **State management:** Riverpod (`flutter_riverpod`) plus `get` (mixed — see roadmap)
- **Backend:** Firebase Auth, Cloud Firestore, Firebase Storage, Firebase Messaging
- **Images:** Cloudinary client configuration (unsigned upload preset) + Firebase Admin maintenance scripts
- **Other packages:** dio, geolocator, geocoding, image_picker, shared_preferences, url_launcher, lottie, carousel_slider, smooth_page_indicator, dots_indicator, iconsax, intl, flutter_native_splash, flutter_launcher_icons

## Repository layout

```text
lib/
├── main.dart                     # ProviderScope setup, app entry
├── firebase_options.dart         # Generated Firebase client configuration
├── features/
│   ├── authentication/           # Controllers, onboarding, sign in / sign up
│   ├── chat/                     # Chat helpers
│   └── home/
│       ├── Buyer/                # Home, chat, orders, profile, navigation menu
│       └── Farmer/               # Home, product upload, orders, chat, profile, menu
├── common/widgets/               # App bar, buttons, text fields, logo, location, theme toggle
└── utils/                        # cloudinary.dart, google_keys.dart, constants, helpers, theme
cloudinary_server/
├── migrate_products.js           # firebase-admin script: backfill ownerName/ownerLocation
├── index.js                      # placeholders in this copy (see note below)
├── package.json                  # placeholders in this copy
└── README.md                     # placeholder in this copy
scripts/
└── backfill_chats.js             # firebase-admin script: backfill chat participants array
firestore.rules                   # Firestore security rules
firebase.json
pubspec.yaml
```

**Note on `cloudinary_server/`:** in this copy `index.js`, `package.json` and `README.md` are empty placeholder files (2 bytes each). The working image-upload flow here is the client-side unsigned Cloudinary upload configured in `lib/utils/cloudinary.dart`, with the actual Cloudinary URL/preset passed directly from the app. `migrate_products.js` and `scripts/backfill_chats.js` are one-off Firebase Admin backfill scripts, not a running API server.

## Flutter app setup

Prerequisites: Flutter (Dart SDK `^3.9.2`), a Firebase project, Android Studio / Xcode for the target platform.

```bash
flutter pub get
flutter run
```

Firebase configuration files are already tracked for this project:

- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`
- `macos/Runner/GoogleService-Info.plist`

To run against your own Firebase project, replace those files and regenerate `lib/firebase_options.dart` with `flutterfire configure`, then deploy `firestore.rules`.

### One-off backfill scripts

```bash
# from cloudinary_server/ or scripts/ after installing firebase-admin
npm install firebase-admin
set GOOGLE_APPLICATION_CREDENTIALS=C:\path\to\serviceAccount.json
node cloudinary_server/migrate_products.js
node scripts/backfill_chats.js
```

These scripts write to Firestore in place. Test on a copy first.

## Configuration and security notes

- `lib/utils/cloudinary.dart` contains a Cloudinary cloud name and an **unsigned upload preset** (`presentMe`). Anyone with the app can upload with that preset. Rotate/disable the preset or move to signed uploads before production use.
- `lib/utils/cloudinary.dart` also references `http://10.0.2.2:4000` (Android emulator loopback) and an empty server key constant. Move URLs/keys to build-time configuration (`--dart-define`).
- Firebase API keys in `google-services.json`, `GoogleService-Info.plist` and `firebase_options.dart` are client identifiers, not secrets, but should be restricted (package name + SHA fingerprints) and protected with Firebase App Check.
- `firestore.rules` should be reviewed and deployed together with the app. It is not deployed automatically by this repository.

## Credits

- **@pravesh1731** — the upstream app this copy matches (`pravesh1731/agriDirect`).
- **@kritika1265** and **@hastipatel404** — authors of the team repository `kritika1265/AgriDirect` (MIT © 2025 AgriDirect Development Team).
- **@Harsh-jha23** — uploaded this copy to `Harsh-jha23/agriDirect`.

## Roadmap

- Confirm licensing with the AgriDirect authors and add the appropriate LICENSE.
- Unify state management on Riverpod; add repository/service layers.
- Replace the unsigned Cloudinary upload with signed uploads through a small backend.
- Add error/loading states, pagination for products and chats, and offline caching.
- Add widget/unit tests, `flutter analyze` CI and modernize outdated dependencies.
- Write a real product README section with screenshots once cleaned up.
