# ⚡ EVShare – EV Charger Sharing App

**Flutter app (Android + iOS) for finding, booking and sharing EV chargers.**
Built by **Zen xElligence** · Dark theme with the Zen Orange brand palette.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20preview-FF7A1A)
![Status](https://img.shields.io/badge/Status-UI%20prototype-A8A8A8)

---

## About

EVShare connects EV drivers with people who own chargers (homes, offices, societies).
Drivers find a nearby charger, book a slot, pay by UPI and charge. Hosts list their charger and earn from idle time. Admins handle verification, disputes and alerts.

The app has three roles in one codebase:

| Role | What they can do |
|------|------------------|
| **Driver** | Browse chargers on a map, filter, view details, book a slot, pay, track live charging, get a receipt, rate the host |
| **Host** | See earnings and payouts, accept or decline booking requests, add a charger, complete KYC |
| **Admin** | Sign in with email + password + 2FA, view the operations dashboard, approve KYC, resolve disputes, see alerts |

> **Status:** UI prototype built from the supplied design PDF. Screens and navigation work with sample data. Backend, payments and real maps are not connected yet (see [Roadmap](#roadmap)).

## Screens (24)

- **Shared:** Splash, Role selection, Phone login, OTP verify, Notifications, Profile
- **Driver:** Home map, Search & filters, Charger details, Book a slot, Payment (UPI), Live charging, Receipt & rating, My bookings, Payment history
- **Host:** Dashboard (earnings & payouts), Booking requests, Add charger, KYC verification
- **Admin:** Login (with 2FA), Dashboard, KYC approvals, Disputes, Alerts

## Brand colours

Defined once in `lib/theme/app_colors.dart`.

| Name | Hex | Use |
|------|-----|-----|
| Zen Orange (`accent`) | `#FF7A1A` | Buttons, active states, highlights |
| Brand Black (`bg`) | `#0B0B0B` | App background |
| Card (`card`) | `#181818` | Cards and panels |
| Grey (`muted`) | `#A8A8A8` | Secondary text |
| White (`text`) | `#FFFFFF` | Primary text |
| Espresso (`onAccent`) | `#17120D` | Text on orange buttons |

## Screenshots

_Add screenshots here after running the app (for example in a `screenshots/` folder)._

## Getting started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.27 or newer
- [VS Code](https://code.visualstudio.com/) with the **Flutter** extension (or Android Studio)
- Google Chrome (for the quickest preview)
- For Android builds: Android Studio / Android SDK
- For iOS builds: a Mac with Xcode

Check your setup with `flutter doctor`.

### Run in Chrome (fastest, no Android SDK needed)

```bash
git clone https://github.com/<your-username>/evshare.git
cd evshare

# generate the platform folders (first time only)
flutter create . --platforms=web,android,ios --org com.zenxelligence --project-name evshare

flutter pub get
flutter run -d chrome
```

To see the phone layout in Chrome, press **F12** and click the device-toolbar icon.

### Run on Android or iOS

```bash
flutter devices        # list emulators / connected phones
flutter run            # run on the selected device
```

### Build

```bash
flutter build apk --release     # Android APK
flutter build ios --release     # iOS (macOS only)
```

## Project structure

```
lib/
├── main.dart                  # App entry point
├── theme/
│   ├── app_colors.dart        # Brand colour palette
│   └── app_theme.dart         # Dark theme
├── models/
│   └── models.dart            # Charger, booking models, sample data
├── widgets/
│   └── common.dart            # Shared buttons, cards, chips, fields, nav
└── screens/
    ├── shared_screens.dart    # Splash, login, OTP, notifications, profile
    ├── driver_screens.dart    # Map, booking, payment, charging, receipt
    ├── host_screens.dart      # Host dashboard, requests, add charger, KYC
    ├── admin_screens.dart     # Admin login, dashboard, KYC, disputes, alerts
    └── shells.dart            # Bottom-navigation shells
```

## Sample data

`kDesignSampleData` in `lib/models/models.dart` pre-fills the phone number, admin email and the add-charger form so screens match the design. Set it to `false` for production.

## Roadmap

Integration points are marked `TODO(...)` in the code.

- [ ] Firebase Authentication (phone OTP and Google sign-in)
- [ ] Razorpay checkout (UPI) and Razorpay Route for host payouts
- [ ] Backend REST API (chargers, bookings, accept/decline, disputes)
- [ ] Live charging data over WebSocket (currently simulated)
- [ ] Real map with `google_maps_flutter` and price-pin markers
- [ ] Photo capture with `image_picker` (dashboard and charger photos)
- [ ] KYC provider SDK (Digio)
- [ ] Camera and location permissions for Android and iOS
- [ ] Bundle fonts for offline use (currently loaded via `google_fonts`)
- [ ] Website and admin web panel

## Tech stack

- Flutter (Dart 3.3+), Material 3
- `google_fonts` (Inter)

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes and push the branch
4. Open a pull request

## License

Add a license of your choice (for example MIT) in a `LICENSE` file. Until then, all rights are reserved by Zen xElligence.

## Contact

**Zen xElligence** · hello@zenxelligence.com
