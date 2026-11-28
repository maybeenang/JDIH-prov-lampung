# JDIH Provinsi Lampung

Mobile app for **JDIH Provinsi Lampung** (Legal Documentation and Information Network of Lampung Province), built with **Flutter (Dart)**. It consumes the JDIH backend API.

## Features

- Browse legal documents (monographs), news, articles, and galleries
- Android app with a clean Flutter layout

## Prerequisites

- Flutter SDK
- Android SDK / emulator or a physical device

## Installation

```bash
flutter pub get
```

## Running

```bash
flutter run
```

Build a release APK:

```bash
flutter build apk
```

## Project Structure

```
├── lib/                  # Dart source
├── android/              # Android platform files
├── pubspec.yaml          # Dependencies
└── README.md
```

## Backend

This app consumes the companion repository `JDIH-prov-lampung-backend`, which serves regulations, news, monographs, and gallery data.

## License

No license declared.
