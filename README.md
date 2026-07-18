<div align="center">

# Assets Tree App

**Hierarchical visualization of industrial companies, locations, and assets.**

A Flutter app that consumes the Tractian fake API and renders companies, locations, sub-locations, assets, sub-assets, and components as an interactive expandable tree.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.4+-0175C2?logo=dart)](https://dart.dev)
[![GetX](https://img.shields.io/badge/State-GetX-9C27B0)](https://pub.dev/packages/get)
[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-lightgrey)]()

</div>

---

## Overview

This project is a **technical challenge submission** for Tractian. The goal is to consume a hierarchical industrial dataset (companies, physical locations, equipment assets, and sensor components) and present it through a clean, navigable tree UI suitable for a maintenance-management mobile app.

The user picks a company on the home screen, and the next view loads its locations and assets, then weaves them together into a single expandable hierarchy where each node can be drilled down independently.

### Key Features

- **Company list** — fetched from the fake Tractian API on app start
- **Hierarchical tree** — locations nest sub-locations, assets nest sub-assets, components attach to their parent assets
- **Sensor components** — leaf nodes display sensor type metadata (energy / vibration)
- **Light & dark themes** — toggleable via the `HomeController`, persisted in app state
- **GetX architecture** — modules with bindings, controllers, and reactive `Obx` views
- **Responsive layout** — `LayoutBuilder` adapts container sizes to screen constraints

## Tech Stack

- **Language**: Dart (SDK >= 3.4.3)
- **Framework**: Flutter
- **State management & DI**: [get](https://pub.dev/packages/get) 4.6.6
- **HTTP**: [http](https://pub.dev/packages/http) ^1.2.1
- **SVG rendering**: [flutter_svg](https://pub.dev/packages/flutter_svg) ^2.0.10
- **Layout helpers**: [gap](https://pub.dev/packages/gap) ^3.0.1
- **API**: `https://fake-api.tractian.com` (companies, locations, assets endpoints)

## Getting Started

### Prerequisites

- Flutter SDK 3.x with Dart 3.4.3+ ([install](https://docs.flutter.dev/get-started/install))
- An iOS Simulator, Android Emulator, or connected device

### Installation

```bash
git clone git@gitlab.com:mikaeldavidlopes/assets_tree_app_challenge.git
cd assets_tree_app_challenge
flutter pub get
```

### Running

```bash
flutter run
```

To target a specific device:

```bash
flutter devices
flutter run -d <device-id>
```

### Tests & Analysis

```bash
flutter analyze
flutter test
```

## How It Works

1. `main.dart` boots `GetMaterialApp`, locks orientation to portrait, and registers `HomeController` via `Get.put`.
2. `HomeController.fetchCompanies()` calls `ApiService.fetchData('companies')` on init and exposes the result as a reactive `RxList<Company>`.
3. `HomeView` renders the company list; tapping a company navigates to `TreeView` with the selected `companyId`.
4. `TreeView` fetches the company's locations and assets in parallel, then recursively builds nested `ExpansionTile` widgets:
   - Locations → sub-locations → assets in that location
   - Assets → sub-assets → components (leaf nodes with sensor metadata)

## Project Structure

```
lib/
├── main.dart                        # App entry, theme + routes setup
└── app/
    ├── routes/                      # GetX route table (HOME, TREE)
    ├── utilities/theme_data.dart    # Light & dark Material themes
    ├── widgets/                     # Shared widgets (custom_container, tractian_icon)
    ├── data/
    │   ├── models/model.dart        # Company, Location, Asset entities
    │   └── services/api_service.dart # Tractian fake-API client
    └── modules/
        └── home/
            ├── bindings/            # GetX dependency bindings
            ├── controllers/         # HomeController (reactive state)
            └── views/               # HomeView, TreeView

assets/
├── companies_asset.png
├── component.png
├── location.png
├── machines_asset.png
├── tractian_icon.svg
└── fonts/Roboto-Medium.ttf
```

## Notes

This is a coding challenge submission and is not intended for production use. The API base URL points to a public fake API maintained by Tractian for evaluation purposes.

## License

Personal project — no license. All rights reserved.

---

<div align="center">
Built by <a href="https://github.com/MikaelDDavidd">Mikael David</a>
</div>
