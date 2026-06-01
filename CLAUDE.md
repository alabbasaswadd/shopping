# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the app
flutter run

# Build for release
flutter build apk --release
flutter build ios --release

# Run tests
flutter test
flutter test test/widget_test.dart  # single test file

# Code generation (required after modifying freezed/json_serializable models)
flutter pub run build_runner build --delete-conflicting-outputs
flutter pub run build_runner watch --delete-conflicting-outputs  # watch mode

# Linting
flutter analyze

# Get dependencies
flutter pub get
```

## Architecture

This is a food e-commerce app following a 3-layer clean architecture:

```
lib/
├── core/          # Shared infrastructure
├── data/          # Data layer (models, web services, repository)
├── presentation/  # UI layer (cubits, screens, widgets)
├── main.dart
└── routes.dart    # Named routes (17 routes, GetX navigation)
```

### Data Flow

`Screen → Cubit → Repository → WebServices → Dio (HTTP)`

- **WebServices** (`lib/data/web_services/web_services.dart`) — raw Dio calls to the REST API (`https://food-api-omega.vercel.app/api/v1/`)
- **Repository** (`lib/data/repository/repository.dart`) — single class wrapping WebServices; the only data access point for cubits
- **Cubits** (`lib/presentation/business_logic/cubit/`) — 12 cubits (auth, cart, category, delivery, notifications, offer, order, products, searching, shop, user); each has a matching `*_state.dart` with Loading/Success/Error/Init states
- **Screens** (`lib/presentation/screens/`) — consume cubits via `BlocBuilder`/`BlocListener`

### Core Layer

- `lib/core/api/` — Dio setup, interceptors (auth token injection, logging), and `end_ponits.dart` for all endpoint constants
- `lib/core/constants/functions.dart` — `UserPreferencesService` (SharedPreferences wrapper) and `UserSession` (in-memory user state)
- `lib/core/constants/cached/` — `CacheHelper` for local storage (SharedPreferences + Hive)
- `lib/core/localization/translation.dart` — `AppTranslations` with Arabic and English strings
- `lib/core/widgets/` — app-wide reusable widgets prefixed with `my_` (e.g., `MyButton`, `MyAppBar`)

### Models

All domain models live in `lib/data/model/` and are generated with `freezed` + `json_serializable`. After editing any `.dart` file with `@freezed` or `@JsonSerializable`, run `build_runner` to regenerate the `.freezed.dart` and `.g.dart` files.

### Key Patterns

- **State management**: BLoC/Cubit (`flutter_bloc`). Cubits emit typed state sealed classes.
- **Dependency injection**: `get_it` — register services at startup in `main.dart`.
- **Routing**: GetX named routes. All routes defined in `routes.dart` and `lib/core/constants/route.dart`.
- **Responsive sizing**: `flutter_screenutil` with a 392×825 design base. Use `.w`, `.h`, `.sp` extensions instead of hardcoded pixels.
- **Theming**: `adaptive_theme` for light/dark switching; palette in `lib/core/constants/colors.dart`.
- **Localization**: GetX translations. Arabic is the primary language; English is secondary.

## Firebase

Firebase Messaging is initialized in `main.dart`. The FCM token is stored via `CacheHelper`. Background message handler is registered at app start. Do not remove the `@pragma('vm:entry-point')` annotation on the background handler.

## Code Generation

The project uses `freezed` and `json_serializable`. Any model with `part 'filename.freezed.dart'` or `part 'filename.g.dart'` requires a `build_runner` pass before the generated code is valid. Never edit `.freezed.dart` or `.g.dart` files manually.

## API

Base URL: `https://food-api-omega.vercel.app/api/v1/`

All endpoints are defined as constants in `lib/core/api/end_ponits.dart`. Auth token is injected automatically by `ApiInterceptors` from `CacheHelper`.
