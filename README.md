# bills (T25)

A simple place to keep our bills organised.

**bills** is a Flutter application developed for Transcendence 2025. It lets users upload and keep track of their bills, with the associated files stored in Google Drive and bill information maintained in Firebase.

## What it does

- **Account management** – Register and sign in using a username and password.
- **Email verification** – Verify your email through an OTP during registration.
- **Admin approval** – Newly created accounts require admin approval before accessing the main dashboard.
- **Bill uploads** – Upload a bill image along with its name, date, amount, and category.
- **Bill organisation** – Keep uploaded bills listed under your account.
- **Expense overview** – View the combined amount of your uploaded bills.
- **Registrations** – Access the registrations section when enabled for your account.
- **Admin panel** – Provides additional controls for approved admin users.

## Built with

| Technology | Purpose |
|---|---|
| Flutter & Dart | Application and UI |
| Firebase Authentication | User authentication |
| Cloud Firestore | User details and bill records |
| Google Drive API | Bill file storage |

Other packages used include `image_picker`, `googleapis`, `googleapis_auth`, and `url_launcher`.

## How it works

1. A user creates an account and verifies their email.
2. The account waits for admin approval.
3. Once approved, the user can access their dashboard.
4. Bills can be uploaded with the required details and an image.
5. The image is stored in Google Drive, while its associated information is saved in Firestore.
6. The dashboard displays the user's uploaded bills and total amount.

## Getting started

You'll need the [Flutter SDK](https://docs.flutter.dev/get-started/install) and a configured Firebase project.

Clone the repository:

```bash
git clone https://github.com/roshan2007git/bills.git
cd bills
```

Install the dependencies:

```bash
flutter pub get
```

Configure the Firebase project and Google Drive integration required by the application. Make sure the necessary credentials and permissions are configured locally.

Run the application:

```bash
flutter run
```

## Project structure

```text
bills/
├── android/
├── ios/
├── lib/
│   ├── backend/       # Firebase and Google Drive operations
│   ├── pages/         # Application screens
│   └── main.dart      # Application entry point
├── assets/            # App assets and configuration files
├── web/
├── windows/
├── macos/
└── pubspec.yaml
```

## A note on configuration

This project relies on Firebase and Google Drive configuration to handle authentication and file storage. A working local setup needs the appropriate project configuration, API access, and permissions.

**Before deploying:** Review the Firestore security rules and ensure that no private credentials or service-account keys are exposed in the repository. Use appropriately scoped credentials and secure production rules.

---

Developed for **Transcendence 2025**, by:
- [Roshan Pramod](https://github.com/roshan2007git)
- [Pratyaksh Mehrotra](https://github.com/happy7054)
