# Forsan (فرسان) - Online Printing App

**An Arabic-first (RTL) Flutter + Firebase app for an online printing and stationery service: upload a file, choose print options, get a live price, and place and track orders.**

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20Storage-FFCA28?logo=firebase&logoColor=black)
![State](https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-5C6BC0)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/Forsan)

Forsan is a mobile app built for a printing service in Jeddah, Saudi Arabia. Customers upload a document, configure the print job and order it for branch pickup or delivery; the app keeps their cart, order history and profile in Firebase.

## Screenshots

| Home | Cart | Products | Profile |
|---|---|---|---|
| <img src="assets/screenshots/Image3.jpeg" width="190"> | <img src="assets/screenshots/Image2.jpeg" width="190"> | <img src="assets/screenshots/Image4.jpeg" width="190"> | <img src="assets/screenshots/Image1.jpeg" width="190"> |

## Features

- **Print-now flow**: pick a file (PDF page count is read with `dart_pdf_reader`), then choose color, paper size (A5 / A4 / A3), paper type, packaging/binding and number of copies; the price updates as options change. An optional discount code field is available.
- **Service catalogue** on the home screen (student services, design services, other services) and a **products** page for stationery items loaded from Firestore.
- **Cart and orders**: active orders, finished-order history, order details and a receipt screen; QR-code scanning (`qr_code_scanner`) and barcode rendering (Syncfusion barcodes) for order lookup.
- **Payment pages**: a bank-transfer payment screen and a Moyasar card/Apple Pay payment screen. The Moyasar screen currently holds placeholder configuration values (see Status).
- **Accounts**: e-mail/password registration and login, password reset, profile editing, local session caching.
- **Vendor contact** form that writes messages to Firestore.
- **Arabic-first UI** (Almarai font, RTL copy, SAR currency label), onboarding slides, animated bottom navigation.
- **Over-the-air patching** configured with Shorebird (`shorebird.yaml`).

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter, Dart `>=3.0.1 <4.0.0` |
| State management | `flutter_bloc` (`AppCubit`, `NaviCubit`, bottom-nav Blocs) |
| Backend | Firebase Auth, Cloud Firestore, Firebase Storage (`cloud_functions` declared) |
| Files and PDF | `file_picker`, `image_picker`, `dart_pdf_reader`, `pdf`, `share_plus`, `screenshot` |
| Payments | `moyasar` |
| Codes | `qr_code_scanner`, `syncfusion_flutter_barcodes` |
| UI | `google_fonts`, Almarai font, `animated_bottom_navigation_bar`, `introduction_screen`, `cached_network_image` |
| Delivery | Shorebird code push |

## Architecture

```mermaid
flowchart LR
    UI["Features<br/>home, product, cart, profile,<br/>authentication, vendor"] --> AppCubit["AppCubit<br/>orders, users, uploads, local cache"]
    UI --> Nav["NaviCubit / BaBBloc<br/>navigation"]
    AppCubit --> Auth["Firebase Auth"]
    AppCubit --> FS[("Cloud Firestore<br/>users, orders, payments, contacts")]
    AppCubit --> ST[("Firebase Storage<br/>uploaded print files")]
    AppCubit --> Prefs[("SharedPreferences")]
    UI --> Pay["Payment pages<br/>bank transfer / Moyasar"]
```

Order lifecycle:

```mermaid
sequenceDiagram
    actor C as Customer
    participant App as Forsan app
    participant ST as Firebase Storage
    participant FS as Cloud Firestore
    C->>App: Choose file and print options
    App->>App: Compute price
    App->>ST: Upload file
    App->>FS: Create order (userOrders)
    C->>App: Pay (bank transfer / card)
    App->>FS: Record payment
    FS-->>App: Order moves to finishedOrders when completed
```

## Project structure

```
lib/
├── main.dart                 # Firebase init, providers
├── core/                     # theme, constants, colors, fonts, extensions
├── data/                     # local data, firebase_options.dart
├── domain/                   # models (order, product, user, payment, contact), auth router
├── state/                    # AppCubit, navigation Cubit/Blocs
└── features/
    ├── authentication/       # intro, login, 3-step registration, password reset
    ├── home_screen/          # print-now, other services, file chooser
    ├── product/              # product list and details
    ├── cart/                 # cart, history, order info, QR scanner, payment, receipt
    ├── profile/              # profile and settings
    └── vendor/               # contact vendor
assets/                       # logos, GIFs, fonts, screenshots
```

## Getting started

**Prerequisites:** Flutter SDK (stable, Dart 3) and a Firebase project with Auth, Firestore and Storage.

```bash
git clone https://github.com/Syf-Almjd/Forsan.git
cd Forsan
flutter pub get
flutter run
```

### Setup: use your own Firebase project

The repository contains the original Firebase **client** configuration (`lib/data/remote/firebase_options.dart`, `android/app/google-services.json`, and the iOS/macOS `GoogleService-Info.plist` files). They are public client identifiers rather than server secrets, but you should run the app against your own project:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Also set your own Shorebird `app_id` in `shorebird.yaml` (or remove the file and its asset entry), and provide a Moyasar publishable key in `lib/features/cart/screens/payment/payment_page.dart`.

## Status

Client app (version 1.0.20 in `pubspec.yaml`) built for a print shop, with Android and iOS projects. Notes on the current state of the code:

- The Moyasar card payment configuration contains placeholder values and its result handler is a stub; the bank-transfer flow is the complete payment path.
- Pricing rules are hard-coded in the print-now screen.
- Only the default Flutter widget test is present.

## Service information (from the original README)

Forsan offers online printing with delivery across Saudi Arabia.

- **Branch pickup**: orders paid via Mada are processed within 24 working hours; pay-on-pickup orders are printed when you visit the branch. Friday is not a working day.
- **Delivery within Jeddah**: printed and delivered within 24-48 working hours (website or WhatsApp orders).
- **Delivery outside Jeddah**: printed within 24-48 hours and shipped by Aramex; delivery times follow Aramex. No cash on delivery; WhatsApp orders require advance payment.
- **Support**: [forsan.print@gmail.com](mailto:forsan.print@gmail.com)

<details>
<summary>العربية</summary>

فرسان تقدم خدمات طباعة عالية الجودة لأوراقك وملفاتك عبر الإنترنت بأسعار تنافسية، مع خدمة التوصيل المتاحة في جميع مناطق المملكة.

- **استلام من الفرع**: تتم معالجة الطلبات المدفوعة عبر "مدى" خلال 24 ساعة عمل، ولا يُعتبر يوم الجمعة يوم عمل. الطلبات المدفوعة عند الاستلام تُطبع عند زيارة الفرع والدفع.
- **التوصيل داخل جدة**: طباعة وتوصيل الطلب خلال 24 إلى 48 ساعة عمل (عبر الموقع أو واتساب).
- **التوصيل خارج جدة**: طباعة الطلب خلال 24-48 ساعة ثم شحنه عبر أرامكس وفق سياستها. لا يتوفر الدفع عند الاستلام، وطلبات واتساب تتطلب الدفع مسبقًا.
- **الدعم**: [forsan.print@gmail.com](mailto:forsan.print@gmail.com)

</details>

## Author

**Saif Almajd** - full-stack / Flutter / AI engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd)

Licensed under the [MIT License](LICENSE).
