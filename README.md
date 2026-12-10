# 🛍️ Product App (Flutter)

A Flutter shopping app with **Firebase Authentication**, a product catalogue and a cart with **offline storage in SQLite**. Built with **feature-first Clean Architecture** and **BLoC**.

## ✨ Features

- 🔐 **Firebase Authentication** for sign-in
- 🏠 **Home / product listing** fetched from a REST API with shimmer loading
- 🛒 **Cart** stored locally in SQLite, so it survives app restarts
- 🔁 **Resilient networking**: Dio with automatic retry
- 🔔 In-app notifications and loading overlays
- 📐 **Responsive UI** with `flutter_screenutil`

## 🧱 Architecture

```
lib/
├── features/
│   ├── splash/   # Startup & auth check
│   ├── auth/     # Firebase sign-in
│   ├── home/     # Product listing
│   └── cart/     # Cart (SQLite)
├── shared/       # Theme, widgets, network, DI, utils
├── firebase_options.dart
├── my_app.dart
└── main.dart
```

Each feature keeps its own **data → domain → presentation** layers, with BLoC handling the presentation state.

## 🛠️ Tech stack

| Area | Packages |
|---|---|
| State management | `flutter_bloc`, `bloc`, `equatable` |
| Dependency injection | `get_it`, `injectable`, `injectable_generator` |
| Backend & auth | `firebase_core`, `firebase_auth` |
| Networking | `dio`, `dio_smart_retry` |
| Local storage | `sqflite`, `path` |
| UI | `flutter_screenutil`, `flutter_svg`, `shimmer`, `cached_network_image`, `overlay_support`, `loader_overlay` |

## 🚀 Getting started

```bash
git clone https://github.com/SangeethCK/product_app.git
cd product_app
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

Firebase is configured through `firebase_options.dart`. To use your own Firebase project, run `flutterfire configure`.

## 👤 Author

**Sangeeth CK** · Senior Flutter Developer
[LinkedIn](https://www.linkedin.com/in/sangeeth-ck-b9944712b) · [GitHub](https://github.com/SangeethCK)
