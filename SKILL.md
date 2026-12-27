---
name: super-flutter-architecture-en
description: >
  The master skill for Flutter/Dart projects: Clean Architecture + SOLID + Clean Code,
  with Flutter Bloc for large projects and Provider for medium projects. Covers the full
  project structure (lib/main.dart + lib/src: core, features, localization, routing),
  a strict design system (colors/spacing/radius/typography), unified error handling
  (Exceptions -> Failure -> Result), DI via get_it, GoRouter, ARB localization with
  gen-l10n, and priority-based testing (DataSource/Repository -> Bloc/Provider -> Widget).
  Use when creating a new Flutter project, designing or reviewing a feature, adding
  state management, or writing tests.
metadata:
  version: "1.0.0"
  author: Makintoshz
---

# 🚀 Super Flutter Architecture

> **The master skill for every Flutter project** — combines: Clean Architecture + SOLID + Clean Code +
> Design System + State Management (BLoC for large projects / Provider for medium ones) + Routing + Localization + Testing.

**When to use:** creating a new project, designing a new feature, reviewing layer boundaries, adding state management, writing tests.

---

## 📑 Table of Contents

1. [Overview & Decision Tree (BLoC or Provider)](#1-overview--decision-tree-bloc-or-provider)
2. [Architecture Principles & Layer Rules](#2-architecture-principles--layer-rules)
3. [SOLID in Practice](#3-solid-in-practice)
4. [Clean Code](#4-clean-code)
5. [Project Structure (lib + test)](#5-project-structure-lib--test)
6. [Core Layer — Ready Files](#6-core-layer--ready-files)
7. [Feature Anatomy (Address Example)](#7-feature-anatomy-address-example)
8. [State Management: BLoC & Provider](#8-state-management-bloc--provider)
9. [Routing (GoRouter)](#9-routing-gorouter)
10. [Localization (ARB + gen-l10n)](#10-localization-arb--gen-l10n)
11. [Testing (by priority)](#11-testing-by-priority)
12. [Common Pitfalls ❌ → ✅](#12-common-pitfalls--)
13. [Checklists](#13-checklists)
14. [Dependencies](#14-dependencies)

---

## 1. Overview & Decision Tree (BLoC or Provider)

### Decision rule: which state management do I use?

```
Starting a new project → How big is it?
    │
    ├─ Large project (team / many features / complex state / long lifetime)
    │   → Flutter Bloc + bloc_concurrency
    │     ✅ Explicit events and states (full predictability)
    │     ✅ Complete separation between UI and logic
    │     ✅ Easy state-transition tests (bloc_test)
    │     ✅ bloc_concurrency: restartable/droppable/sequential
    │
    ├─ Medium project (one or two important screens / small team)
    │   → Provider + ChangeNotifier
    │     ✅ Simpler and faster to write and read
    │     ✅ Selector prevents unnecessary rebuilds
    │     ✅ Perfectly sufficient for simple states
    │
    └─ ⚠️ Golden rule: never mix the two in the same project.
        Pick one from the start and stick to it in every feature.
```

**Very important:** the state-management choice only affects the `presentation/` folder — the `domain/`, `data/`, and `core/` layers are **identical in both cases**. You can migrate later from Provider to BLoC without touching the logic at all.

### Data flow

```mermaid
sequenceDiagram
  participant UI as UI (Page/Widget)
  participant ST as State (Bloc/Provider)
  participant UC as Use Case
  participant RP as Repository
  participant DS as Data Source
  participant NET as Network

  UI->>ST: event / call
  ST->>ST: Loading (notify)
  ST->>UC: call(params)
  UC->>RP: repository.method()
  RP->>NET: connectivity check
  RP->>DS: datasource.method()
  DS->>NET: HTTP (Dio)
  NET-->>DS: JSON (DTO)
  DS-->>RP: Model
  RP-->>RP: Model → Entity + Exception → Failure
  RP-->>UC: Result<Entity>
  UC-->>ST: Result<Entity>
  ST->>ST: Success / Error (notify)
  ST-->>UI: new state
```

---

## 2. Architecture Principles & Layer Rules

### Layer diagram

```mermaid
graph TD
  subgraph PRESENTATION["Presentation (Flutter)"]
    P1["pages/ + widgets/"]
    P2["bloc/ or providers/"]
  end
  subgraph DOMAIN["Domain (Pure Dart)"]
    D1["entities/"]
    D2["repositories/ (interfaces)"]
    D3["usecases/"]
  end
  subgraph DATA["Data"]
    DA1["repositories/ (impl)"]
    DA2["models/ (DTO)"]
    DA3["datasources/"]
  end
  PRESENTATION -->|"depends on"| DOMAIN
  DATA -->|"implements contracts of"| DOMAIN
  DATA -->|"uses"| CORE[Core: network/error/result/di]
```

### The Dependency Rule

> Outer layers depend on inner layers — **never the reverse**. `domain/` knows nothing.

| Layer           | May import from                                               | Strictly forbidden                                           |
| --------------- | ------------------------------------------------------------- | ------------------------------------------------------------ |
| `domain/`       | Pure Dart only + `core/result`, `core/error`, `core/usecases` | ❌ Flutter / Dio / Firebase / get_it / any other layer       |
| `data/`         | `domain/` + `core/network`, `core/error`, `core/result`       | ❌ any file from `presentation/`                             |
| `presentation/` | `domain/` + `core/` + Flutter                                 | ❌ `data/` files directly (knows only repository interfaces) |

### Strict rules (Non-Negotiable)

1. **DTOs never appear above the data layer** — `AddressModel` never reaches the UI. Conversion happens in the repository.
2. **Mappers are one-directional: DTO → Entity** — the reverse only when writing data by hand (`toJson`).
3. **No SDK calls (Dio/Supabase/Firebase) outside `datasources/`** — the repository only orchestrates.
4. **No business logic inside widgets** — all logic lives in bloc/provider/use case.
5. **Every async UI operation goes through a Loading state** before success or error.
6. **`core/` vs `shared/`:** `core/` = infrastructure (DI, network, error, result, design system). Code shared by 2+ features (a model or a widget) goes into `core/` (or a `src/shared/` folder if the project grows). If you catch yourself writing `shared/<feature-name>/`, stop — that is a full feature, not shared code.

### When to split a feature into two features

- Two routes in the same feature don't share entities or repositories.
- One half of the feature is used by a different feature, not by its "own" routes.
- Different teams own them.

Otherwise keep it together — many small features are more ceremony than one well-organized feature.

---

## 3. SOLID in Practice

| Principle                     | Application in this structure                 | Example                                                                                  |
| ----------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **S — Single Responsibility** | One reason to change per file                 | Datasource only touches the network, Repository only translates, Bloc only manages state |
| **O — Open/Closed**           | New features never modify `core/`             | `UseCase<Type, Params>` abstract — add new use cases freely                              |
| **L — Liskov Substitution**   | Any impl works where the contract is expected | `AddressRepositoryImpl` works anywhere an `AddressRepository` is expected                |
| **I — Interface Segregation** | Small contracts per feature                   | `AddressRepository` only knows addresses, nothing about Auth                             |
| **D — Dependency Inversion**  | Upper layers depend on abstractions           | Bloc knows `AddressRepository` (interface), not the impl nor Dio                         |

```dart
// ❌ BAD: upper layer depends on the implementation directly
class AddressBloc {
  final Dio dio; // knows networking details!
  Future<void> load() async => dio.get('/addresses');
}

// ✅ GOOD: depends on the abstraction only
class AddressBloc {
  final GetAddressesUseCase getAddresses; // pure abstraction
  Future<void> load() async => getAddresses(const NoParams());
}
```

---

## 4. Clean Code

### Naming

- ✅ `AddressesFetched` / `GetAddressesUseCase` / `fetchAddresses` — clear verbs.
- ❌ `data1` / `handleEvent` / `doStuff`.
- Events in **past tense** (something happened): `AddressesFetched`, `AddressDeleted`.
- Use cases in **verb + noun** form: `GetAddress`, `AddAddress`, `DeleteAddress`.

### Functions

- One function = one task (preferably under 20 lines).
- Minimal parameters (max 3 — use a Params class beyond that).
- `Future<Result<T>>` for fallible operations — no `throw` across layers.

### Objects

- **Immutability**: all Entities/States/Models are final (`final` + `const` constructors).
- `Equatable` on every entity/event/state.
- No bloated `copyWith` — add fields only when needed.

### Formatting

- `dart format .` always before any commit.
- `flutter analyze` clean — zero warnings.
- `///` docs on every public API (why, not what).
- No magic numbers/strings: `AppSpacing.md` not `16.0`, `Routes.addresses` not `'/addresses'`.

---

## 5. Project Structure (lib + test)

### 📁 `lib/`

```
lib/
├── main.dart                          # entry point + DI init + MaterialApp.router
└── src/
    ├── core/                          # infrastructure — no business logic here
    │   ├── constants/
    │   │   └── colors.dart            # 🎨 Design System: AppColors/Spacing/Radius/Typography/Theme
    │   ├── di/
    │   │   └── injection.dart         # 🧩 get_it — all registrations here
    │   ├── error/
    │   │   ├── exceptions.dart        # 🧨 technical exceptions (data layer only)
    │   │   ├── failures.dart          # 🚦 Failure + Exception→Failure mapping
    │   │   └── routing_exception.dart # 🧭 navigation exceptions
    │   ├── network/
    │   │   ├── dio_client.dart        # 🔌 the only HTTP client + Dio error mapping
    │   │   └── network_info.dart      # 📶 connectivity check
    │   ├── result/
    │   │   └── result.dart            # ✅ Result<T> = Ok | Err (exception-free)
    │   ├── usecases/
    │   │   └── usecase.dart           # 🎯 UseCase<Type, Params> + NoParams
    │   ├── utils/
    │   │   └── utils.dart             # 🧰 Extensions + Formatters
    │   └── widgets/
    │       └── common_button.dart     # 🔘 unified buttons + any cross-feature widget
    │
    ├── features/                      # ⭐ every feature is a complete vertical slice
    │   ├── address/                   # example: feature1
    │   │   ├── data/
    │   │   │   ├── datasources/
    │   │   │   │   └── address_datasource.dart      # SDK only
    │   │   │   ├── models/
    │   │   │   │   └── address_model.dart           # DTO + fromJson/toJson
    │   │   │   └── repositories/
    │   │   │       └── address_repository_impl.dart # contract implementation
    │   │   ├── domain/
    │   │   │   ├── entities/
    │   │   │   │   └── address_entity.dart          # pure object (Equatable)
    │   │   │   ├── repositories/
    │   │   │   │   └── address_repository.dart      # interface only
    │   │   │   └── usecases/
    │   │   │       └── address_usecase.dart         # domain operations
    │   │   └── presentation/
    │   │       ├── bloc/               # ⬅️ large projects (BLoC)
    │   │       │   ├── address_bloc.dart
    │   │       │   ├── address_event.dart
    │   │       │   └── address_state.dart
    │   │       ├── providers/          # ⬅️ medium projects (Provider)
    │   │       │   └── address_provider.dart
    │   │       ├── pages/
    │   │       │   └── address_page.dart
    │   │       └── widgets/
    │   │           └── address_widget.dart
    │   ├── feature2/
    │   │   └── ...                     # same structure
    │   └── feature3/
    │       └── ...
    │
    ├── localization/
    │   ├── generated/                  # ⚙️ generated — never edit by hand
    │   │   ├── app_localizations.dart
    │   │   ├── app_localizations_ar.dart
    │   │   └── app_localizations_en.dart
    │   ├── app_ar.arb                  # source strings (Arabic = default)
    │   ├── app_en.arb
    │   └── localization.dart           # extension: context.l10n
    │
    └── routing/
        └── routing.dart                # 🧭 GoRouter + route names
```

> **Folder rules:**
>
> - Widget used by one feature → `features/<f>/presentation/widgets/`
> - Widget/model used by 2+ features → `core/` (or `src/shared/`)
> - In a Provider project: no `presentation/bloc/` — in a BLoC project: no `presentation/providers/`

### 📁 `test/` — mirror of `lib/`

```
test/
├── core/
│   ├── error/
│   │   └── failures_test.dart
│   ├── result/
│   │   └── result_test.dart
│   └── utils/
│       └── utils_test.dart
├── features/
│   └── address/
│       ├── data/
│       │   ├── datasources/
│       │   │   └── address_datasource_test.dart       # priority 1
│       │   ├── models/
│       │   │   └── address_model_test.dart            # priority 1
│       │   └── repositories/
│       │       └── address_repository_impl_test.dart  # priority 1
│       ├── domain/
│       │   └── usecases/
│       │       └── address_usecase_test.dart          # priority 1
│       └── presentation/
│           ├── bloc/
│           │   └── address_bloc_test.dart             # priority 2
│           ├── providers/
│           │   └── address_provider_test.dart         # priority 2
│           └── pages/
│               └── address_page_test.dart             # priority 3 (optional)
└── helpers/
    ├── fakes.dart                    # shared fixtures
    └── pump_app.dart                 # wrapWithApp(...)
```

---

## 6. Core Layer — Ready Files

### 6.1 `core/constants/colors.dart` — Design System

```dart
// lib/src/core/constants/colors.dart
import 'package:flutter/material.dart';

/// 🎨 The single source of truth for the design system.
///
/// ❌ Never use raw values anywhere else:
///   Color(0xFF...)          → AppColors.primary
///   EdgeInsets.all(16)      → EdgeInsets.all(AppSpacing.md)
///   BorderRadius.circular(12) → AppRadius.md
///   TextStyle(fontSize: 16) → AppTypography.bodyLarge
///
/// Note: if this file grows, split it into app_colors.dart / app_spacing.dart / ...
abstract final class AppColors {
  static const Color primary = Color(0xFF2F6FED);
  static const Color primaryLight = Color(0xFFE8F0FE);
  static const Color accent = Color(0xFFFFB020);
  static const Color background = Color(0xFFF7F8FA);
  static const Color surface = Colors.white;
  static const Color textPrimary = Color(0xFF1A1D26);
  static const Color textSecondary = Color(0xFF6B7280);
  static const Color error = Color(0xFFD92D20);
  static const Color success = Color(0xFF12B76A);
  static const Color warning = Color(0xFFF79009);
  static const Color divider = Color(0xFFE5E7EB);
  static const Color shadow = Color(0x14000000);
  static const Color disabled = Color(0xFFD1D5DB);
}

abstract final class AppSpacing {
  static const double xs = 4;
  static const double sm = 8;
  static const double md = 16;
  static const double lg = 24;
  static const double xl = 32;
  static const double xxl = 48;
  static const double screenHorizontal = 24;
  static const double screenVertical = 16;
}

abstract final class AppRadius {
  static const double sm = 8;
  static const double md = 12;
  static const double lg = 16;
  static const double xl = 24;
  static const double pill = 999;
}

abstract final class AppTypography {
  static const TextStyle displayLarge = TextStyle(fontSize: 32, fontWeight: FontWeight.w700, height: 1.2);
  static const TextStyle headlineLarge = TextStyle(fontSize: 24, fontWeight: FontWeight.w700, height: 1.3);
  static const TextStyle headlineMedium = TextStyle(fontSize: 20, fontWeight: FontWeight.w600, height: 1.3);
  static const TextStyle titleLarge = TextStyle(fontSize: 18, fontWeight: FontWeight.w600, height: 1.4);
  static const TextStyle titleMedium = TextStyle(fontSize: 16, fontWeight: FontWeight.w600, height: 1.4);
  static const TextStyle bodyLarge = TextStyle(fontSize: 16, fontWeight: FontWeight.w400, height: 1.5);
  static const TextStyle bodyMedium = TextStyle(fontSize: 14, fontWeight: FontWeight.w400, height: 1.5);
  static const TextStyle bodySmall = TextStyle(fontSize: 12, fontWeight: FontWeight.w400, height: 1.5);
  static const TextStyle labelLarge = TextStyle(fontSize: 14, fontWeight: FontWeight.w600, height: 1.4);
}

abstract final class AppTheme {
  static ThemeData get light => _build(Brightness.light);
  static ThemeData get dark => _build(Brightness.dark);

  static ThemeData _build(Brightness brightness) {
    final isDark = brightness == Brightness.dark;
    final scheme = ColorScheme.fromSeed(seedColor: AppColors.primary, brightness: brightness);
    return ThemeData(
      useMaterial3: true,
      colorScheme: scheme,
      scaffoldBackgroundColor: isDark ? const Color(0xFF111827) : AppColors.background,
      appBarTheme: AppBarTheme(
        backgroundColor: isDark ? const Color(0xFF111827) : AppColors.background,
        elevation: 0,
        centerTitle: true,
        titleTextStyle: AppTypography.titleLarge,
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          minimumSize: const Size.fromHeight(52),
          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(AppRadius.md)),
          textStyle: AppTypography.labelLarge,
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        border: OutlineInputBorder(borderRadius: BorderRadius.circular(AppRadius.md)),
        contentPadding: const EdgeInsets.symmetric(horizontal: AppSpacing.md, vertical: AppSpacing.sm),
      ),
      snackBarTheme: const SnackBarThemeData(behavior: SnackBarBehavior.floating),
    );
  }
}
```

### 6.2 `core/di/injection.dart` — Dependency Injection

```dart
// lib/src/core/di/injection.dart
import 'package:dio/dio.dart';
import 'package:get_it/get_it.dart';

import '../network/dio_client.dart';
import '../network/network_info.dart';
import '../../features/address/data/datasources/address_datasource.dart';
import '../../features/address/data/repositories/address_repository_impl.dart';
import '../../features/address/domain/repositories/address_repository.dart';
import '../../features/address/domain/usecases/address_usecase.dart';
import '../../features/address/presentation/bloc/address_bloc.dart';
import '../../routing/routing.dart';

/// 🧩 Service locator — every registration lives here.
final GetIt sl = GetIt.instance;

Future<void> configureDependencies() async {
  // ── Core ─────────────────────────────────
  sl.registerLazySingleton<Dio>(() => DioClient.instance.dio);
  sl.registerLazySingleton<NetworkInfo>(() => NetworkInfoImpl());
  sl.registerLazySingleton<AppRouter>(() => AppRouter());

  // ── Features ─────────────────────────────
  await initAddressFeature();
  // await initAuthFeature();
}

Future<void> initAddressFeature() async {
  // Data
  sl.registerLazySingleton<AddressRemoteDataSource>(
    () => AddressRemoteDataSourceImpl(dio: sl()),
  );
  sl.registerLazySingleton<AddressRepository>(
    () => AddressRepositoryImpl(remoteDataSource: sl(), networkInfo: sl()),
  );

  // Domain
  sl.registerFactory(() => GetAddressesUseCase(sl()));
  sl.registerFactory(() => AddAddressUseCase(sl()));
  sl.registerFactory(() => DeleteAddressUseCase(sl()));

  // Presentation — ⚠️ Bloc/Provider is auto-closed by BlocProvider/ChangeNotifierProvider
  sl.registerFactory(() => AddressBloc(
        getAddresses: sl(),
        addAddress: sl(),
        deleteAddress: sl(),
      ));
}
```

**DI rules:**

- `registerLazySingleton` for stateless services (Dio, NetworkInfo, DataSources, Repositories).
- `registerFactory` for use cases and blocs/providers (a fresh instance per request).
- Every feature's registrations live in its own `init<Feature>Feature()` function.
- Services in get_it, state objects in `BlocProvider`/`ChangeNotifierProvider` — the two work together.

### 6.3 `core/error/exceptions.dart` — Technical Exceptions

```dart
// lib/src/core/error/exceptions.dart

/// 🧨 Technical exceptions — thrown inside the Data layer only,
/// then converted to Failure in the repository. Never shown to users directly.
class ServerException implements Exception {
  final String? message;
  final int? statusCode;
  const ServerException({this.message, this.statusCode});

  @override
  String toString() => 'ServerException($statusCode): $message';
}

class NetworkException implements Exception {
  final String message;
  const NetworkException({this.message = 'No internet connection'});
}

class TimeoutException implements Exception {
  final String message;
  const TimeoutException({this.message = 'Connection timed out'});
}

class UnauthorizedException implements Exception {
  const UnauthorizedException();
}

class ForbiddenException implements Exception {
  const ForbiddenException();
}

class NotFoundException implements Exception {
  const NotFoundException();
}

class BadRequestException implements Exception {
  final String? message;
  final Map<String, String>? fieldErrors;
  const BadRequestException({this.message, this.fieldErrors});
}

/// The UI ignores this one (e.g. a request was cancelled while leaving the screen).
class CancelledException implements Exception {
  const CancelledException();
}

class CacheException implements Exception {
  final String message;
  const CacheException({this.message = 'Local storage access failed'});
}

class ParsingException implements Exception {
  final String message;
  const ParsingException(this.message);
}

class UnknownException implements Exception {
  final String? message;
  const UnknownException({this.message});
}
```

### 6.4 `core/error/failures.dart` — Unified Error Model

```dart
// lib/src/core/error/failures.dart
import 'package:equatable/equatable.dart';

import 'exceptions.dart';

/// 🚦 Errors that cross layers up to the UI — sealed + Equatable.
/// The UI matches them with exhaustive pattern matching.
sealed class Failure extends Equatable {
  const Failure({this.message, this.code, this.rootCause, this.stackTrace});

  final String? message;
  final String? code;
  final Object? rootCause;
  final StackTrace? stackTrace;

  /// Display-ready message — replace with l10n keys when needed.
  String get userMessage => message ?? 'Something went wrong, please try again';

  @override
  List<Object?> get props => [message, code, rootCause];

  @override
  String toString() => '$runtimeType($message${code == null ? '' : ', code: $code'})';
}

final class ServerFailure extends Failure {
  const ServerFailure({super.message = 'Server error, try again later', super.code, super.rootCause, super.stackTrace});
}

final class NetworkFailure extends Failure {
  const NetworkFailure({super.message = 'No internet connection', super.code, super.rootCause, super.stackTrace});
}

final class AuthFailure extends Failure {
  const AuthFailure({super.message = 'Session expired, please sign in again', super.code, super.rootCause, super.stackTrace});
}

final class ForbiddenFailure extends Failure {
  const ForbiddenFailure({super.message = 'You do not have permission to access this', super.code, super.rootCause, super.stackTrace});
}

final class NotFoundFailure extends Failure {
  const NotFoundFailure({super.message = 'Requested item not found', super.code, super.rootCause, super.stackTrace});
}

final class ValidationFailure extends Failure {
  const ValidationFailure({super.message = 'Check the entered data', this.fieldErrors = const {}}) : super(code: 'validation');
  final Map<String, String> fieldErrors;

  @override
  List<Object?> get props => [...super.props, fieldErrors];
}

final class CacheFailure extends Failure {
  const CacheFailure({super.message = 'Local storage failed', super.code, super.rootCause, super.stackTrace});
}

/// ⚠️ Usually ignored by the UI (operation intentionally cancelled).
final class CancelledFailure extends Failure {
  const CancelledFailure({super.message = 'Cancelled'});
}

final class RateLimitFailure extends Failure {
  const RateLimitFailure({this.retryAfter, super.message = 'Too many requests, try again later'});
  final Duration? retryAfter;
}

final class UnknownFailure extends Failure {
  const UnknownFailure({super.message, super.code, super.rootCause, super.stackTrace});
}

/// 🔁 The single conversion point: Exception → Failure.
Failure exceptionToFailure(Object error, {StackTrace? stackTrace}) {
  return switch (error) {
    NetworkException(:final message) => NetworkFailure(message: message, rootCause: error, stackTrace: stackTrace),
    TimeoutException(:final message) => NetworkFailure(message: message, rootCause: error, stackTrace: stackTrace),
    UnauthorizedException() => AuthFailure(rootCause: error, stackTrace: stackTrace),
    ForbiddenException() => ForbiddenFailure(rootCause: error, stackTrace: stackTrace),
    NotFoundException() => NotFoundFailure(rootCause: error, stackTrace: stackTrace),
    BadRequestException(:final message, :final fieldErrors) => ValidationFailure(
        message: message ?? 'Check the entered data',
        fieldErrors: fieldErrors ?? const {},
        rootCause: error,
        stackTrace: stackTrace,
      ),
    CancelledException() => CancelledFailure(rootCause: error, stackTrace: stackTrace),
    CacheException(:final message) => CacheFailure(message: message, rootCause: error, stackTrace: stackTrace),
    ParsingException(:final message) => UnknownFailure(message: message, rootCause: error, stackTrace: stackTrace),
    ServerException(:final message) => ServerFailure(message: message ?? 'Server error, try again later', rootCause: error, stackTrace: stackTrace),
    Failure() => error as Failure,
    _ => UnknownFailure(message: error.toString(), rootCause: error, stackTrace: stackTrace),
  };
}
```

### 6.5 `core/error/routing_exception.dart`

```dart
// lib/src/core/error/routing_exception.dart

/// 🧭 Thrown when navigation or page access fails:
/// - unknown route / invalid deep link
/// - access denied (auth guard)
/// - failure to load initial data before opening the page
class RoutingException implements Exception {
  final String message;
  final int? statusCode;
  const RoutingException({this.message = 'Could not open the requested page', this.statusCode});

  @override
  String toString() => 'RoutingException($statusCode): $message';
}
```

### 6.6 `core/network/dio_client.dart`

```dart
// lib/src/core/network/dio_client.dart
import 'package:dio/dio.dart';
import 'package:flutter/foundation.dart';

import '../error/exceptions.dart';

abstract final class ApiConstants {
  static const String baseUrl = 'https://api.example.com/v1'; // put the real URL in --dart-define
  static const Duration connectTimeout = Duration(seconds: 15);
  static const Duration receiveTimeout = Duration(seconds: 30);
  static const Duration sendTimeout = Duration(seconds: 30);
}

/// 🔌 The only HTTP client in the app (Singleton).
/// Every DataSource receives Dio from DI — no private connections anywhere.
final class DioClient {
  DioClient._();
  static final DioClient instance = DioClient._();

  late final Dio dio = _build();

  Dio _build() {
    final dio = Dio(BaseOptions(
      baseUrl: ApiConstants.baseUrl,
      connectTimeout: ApiConstants.connectTimeout,
      receiveTimeout: ApiConstants.receiveTimeout,
      sendTimeout: ApiConstants.sendTimeout,
      headers: const {'Accept': 'application/json', 'Content-Type': 'application/json'},
    ));

    dio.interceptors.addAll([
      _AuthInterceptor(),
      if (kDebugMode) LogInterceptor(requestBody: true, responseBody: true),
    ]);
    return dio;
  }
}

class _AuthInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    // final token = sl<AuthStorage>().token; // when an Auth feature exists
    // if (token != null) options.headers['Authorization'] = 'Bearer $token';
    handler.next(options);
  }
}

/// Unified wrapper for every network call — converts DioException to a custom exception.
Future<T> guardApiCall<T>(Future<T> Function() call) async {
  try {
    return await call();
  } on DioException catch (e) {
    throw mapDioException(e);
  }
}

/// 🔁 The single conversion point: DioException → custom Exception.
Exception mapDioException(DioException e) {
  switch (e.type) {
    case DioExceptionType.connectionTimeout:
    case DioExceptionType.sendTimeout:
    case DioExceptionType.receiveTimeout:
      return const TimeoutException();
    case DioExceptionType.connectionError:
      return const NetworkException();
    case DioExceptionType.cancel:
      return const CancelledException();
    case DioExceptionType.badCertificate:
      return const UnknownException(message: 'Invalid connection certificate');
    case DioExceptionType.badResponse:
      final status = e.response?.statusCode ?? 0;
      final data = e.response?.data;
      final message = data is Map ? (data['message'] as String?) : null;
      return switch (status) {
        400 => BadRequestException(message: message, fieldErrors: _parseFieldErrors(data)),
        401 => const UnauthorizedException(),
        403 => const ForbiddenException(),
        404 => const NotFoundException(),
        >= 500 => ServerException(message: message, statusCode: status),
        _ => UnknownException(message: message ?? 'Unknown error ($status)'),
      };
    case DioExceptionType.unknown:
      return UnknownException(message: e.message);
  }
}

Map<String, String>? _parseFieldErrors(dynamic data) {
  if (data is Map && data['errors'] is Map) {
    return (data['errors'] as Map).map((k, v) => MapEntry('$k', '$v'));
  }
  return null;
}
```

### 6.7 `core/network/network_info.dart`

```dart
// lib/src/core/network/network_info.dart
import 'package:connectivity_plus/connectivity_plus.dart';

/// 📶 Connectivity check before any network call.
abstract interface class NetworkInfo {
  Future<bool> get isConnected;
}

final class NetworkInfoImpl implements NetworkInfo {
  final Connectivity _connectivity;
  NetworkInfoImpl({Connectivity? connectivity}) : _connectivity = connectivity ?? Connectivity();

  @override
  Future<bool> get isConnected async {
    final results = await _connectivity.checkConnectivity();
    return !results.contains(ConnectivityResult.none);
  }
}
```

### 6.8 `core/result/result.dart`

```dart
// lib/src/core/result/result.dart
import '../error/failures.dart';

/// ✅ Unified return type — no exceptions cross layers.
///   Ok<T>  = success with a value
///   Err<T> = failure with a Failure
sealed class Result<T> {
  const Result();

  bool get isSuccess => this is Ok<T>;
  bool get isFailure => this is Err<T>;

  T? get dataOrNull => switch (this) {
        Ok<T>(:final value) => value,
        _ => null,
      };

  Failure? get failureOrNull => switch (this) {
        Err<T>(:final failure) => failure,
        _ => null,
      };

  R fold<R>(R Function(T value) onSuccess, R Function(Failure failure) onFailure) {
    return switch (this) {
      Ok<T>(:final value) => onSuccess(value),
      Err<T>(:final failure) => onFailure(failure),
    };
  }

  Result<R> map<R>(R Function(T value) mapper) => switch (this) {
        Ok<T>(:final value) => Ok(mapper(value)),
        Err<T>(:final failure) => Err(failure),
      };
}

final class Ok<T> extends Result<T> {
  final T value;
  const Ok(this.value);
}

final class Err<T> extends Result<T> {
  final Failure failure;
  const Err(this.failure);
}

/// Convenience for working with Future<Result<T>> directly.
extension FutureResultX<T> on Future<Result<T>> {
  Future<R> fold<R>(R Function(T value) onSuccess, R Function(Failure failure) onFailure) async {
    final result = await this;
    return result.fold(onSuccess, onFailure);
  }
}
```

### 6.9 `core/usecases/usecase.dart`

```dart
// lib/src/core/usecases/usecase.dart
import 'package:equatable/equatable.dart';

import '../result/result.dart';

/// 🎯 Every use case = exactly one operation (Single Responsibility).
abstract interface class UseCase<Type, Params> {
  Future<Result<Type>> call(Params params);
}

/// For tasks that need no input.
class NoParams extends Equatable {
  const NoParams();

  @override
  List<Object?> get props => const [];
}
```

### 6.10 `core/utils/utils.dart`

```dart
// lib/src/core/utils/utils.dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';

import '../constants/colors.dart';

/// 🧰 String extensions & validation
extension StringExtensions on String? {
  bool get isNullOrEmpty => this == null || this!.trim().isEmpty;
  bool get isNotNullOrEmpty => !isNullOrEmpty;
  String get orEmpty => this ?? '';

  bool get isValidEmail => RegExp(r'^[\w.+-]+@[\w-]+\.[\w.]{2,}$').hasMatch(this ?? '');
  bool get isValidSaudiPhone => RegExp(r'^(\+?966)?0?5\d{8}$').hasMatch((this ?? '').replaceAll(' ', ''));

  String get capitalizeFirst =>
      (this ?? '').isEmpty ? '' : '${this![0].toUpperCase()}${this!.substring(1)}';
}

/// 🧰 BuildContext extensions
extension ContextExtensions on BuildContext {
  ThemeData get theme => Theme.of(this);
  TextTheme get textTheme => Theme.of(this).textTheme;
  ColorScheme get colors => Theme.of(this).colorScheme;
  Size get screenSize => MediaQuery.sizeOf(this);
  bool get isRtl => Directionality.of(this) == TextDirection.rtl;

  void showSnackBar(String message, {bool isError = false}) {
    ScaffoldMessenger.of(this)
      ..hideCurrentSnackBar()
      ..showSnackBar(SnackBar(
        content: Text(message),
        backgroundColor: isError ? AppColors.error : null,
      ));
  }
}

/// 🧰 Formatters
String formatDate(DateTime? date, {String pattern = 'yyyy/MM/dd'}) =>
    date == null ? '-' : DateFormat(pattern).format(date);

String formatCurrency(num? value, {String symbol = 'SAR', int fractionDigits = 2}) {
  if (value == null) return '-';
  final formatter = NumberFormat('#,##0.${'0' * fractionDigits}');
  return '$symbol ${formatter.format(value)}';
}

List<T> asUnmodifiable<T>(List<T> list) => List.unmodifiable(list);
```

### 6.11 `core/widgets/common_button.dart`

```dart
// lib/src/core/widgets/common_button.dart
import 'package:flutter/material.dart';

import '../constants/colors.dart';

enum ButtonVariant { primary, secondary, outline, danger }

/// 🔘 The unified button across the app — never build custom buttons inside features.
class CommonButton extends StatelessWidget {
  const CommonButton({
    super.key,
    required this.label,
    this.onPressed,
    this.icon,
    this.variant = ButtonVariant.primary,
    this.isLoading = false,
    this.isExpanded = true,
  });

  final String label;
  final VoidCallback? onPressed;
  final IconData? icon;
  final ButtonVariant variant;
  final bool isLoading;
  final bool isExpanded;

  bool get _disabled => onPressed == null || isLoading;

  @override
  Widget build(BuildContext context) {
    final (background, foreground, border) = switch (variant) {
      ButtonVariant.primary => (AppColors.primary, Colors.white, null),
      ButtonVariant.secondary => (AppColors.primaryLight, AppColors.primary, null),
      ButtonVariant.outline => (Colors.transparent, AppColors.primary, AppColors.primary),
      ButtonVariant.danger => (AppColors.error, Colors.white, null),
    };

    return SizedBox(
      width: isExpanded ? double.infinity : null,
      height: 52,
      child: FilledButton.icon(
        onPressed: _disabled ? null : onPressed,
        style: FilledButton.styleFrom(
          backgroundColor: background,
          foregroundColor: foreground,
          disabledBackgroundColor: AppColors.disabled,
          disabledForegroundColor: Colors.white,
          side: border != null ? BorderSide(color: border) : null,
          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(AppRadius.md)),
          textStyle: AppTypography.labelLarge,
        ),
        icon: isLoading
            ? const SizedBox(
                width: 20,
                height: 20,
                child: CircularProgressIndicator(strokeWidth: 2, color: Colors.white),
              )
            : (icon != null ? Icon(icon) : const SizedBox.shrink()),
        label: Text(label),
      ),
    );
  }
}
```

---

## 7. Feature Anatomy (Address Example)

### 7.1 Domain Layer

**`domain/entities/address_entity.dart`**

```dart
// lib/src/features/address/domain/entities/address_entity.dart
import 'package:equatable/equatable.dart';

/// 📦 The pure domain object — knows nothing about JSON, Flutter, or Dio.
class AddressEntity extends Equatable {
  final String id;
  final String title;
  final String street;
  final String city;
  final String? notes;
  final bool isDefault;

  const AddressEntity({
    required this.id,
    required this.title,
    required this.street,
    required this.city,
    this.notes,
    this.isDefault = false,
  });

  /// Empty value for the initial UI state.
  static const AddressEntity empty = AddressEntity(id: '', title: '', street: '', city: '');

  AddressEntity copyWith({
    String? id,
    String? title,
    String? street,
    String? city,
    String? notes,
    bool clearNotes = false,
    bool? isDefault,
  }) =>
      AddressEntity(
        id: id ?? this.id,
        title: title ?? this.title,
        street: street ?? this.street,
        city: city ?? this.city,
        notes: clearNotes ? null : notes ?? this.notes,
        isDefault: isDefault ?? this.isDefault,
      );

  @override
  List<Object?> get props => [id, title, street, city, notes, isDefault];
}
```

**`domain/repositories/address_repository.dart`**

```dart
// lib/src/features/address/domain/repositories/address_repository.dart
import '../../../core/result/result.dart';
import '../entities/address_entity.dart';

/// 🔌 The repository contract — defined by domain, implemented by data.
/// Presentation never sees the implementation (Dependency Inversion).
abstract interface class AddressRepository {
  Future<Result<List<AddressEntity>>> getAddresses();
  Future<Result<AddressEntity>> getAddress(String id);
  Future<Result<AddressEntity>> addAddress(AddressEntity address);
  Future<Result<void>> deleteAddress(String id);
}
```

**`domain/usecases/address_usecase.dart`**

```dart
// lib/src/features/address/domain/usecases/address_usecase.dart
import 'package:equatable/equatable.dart';

import '../../../core/error/failures.dart';
import '../../../core/result/result.dart';
import '../../../core/usecases/usecase.dart';
import '../entities/address_entity.dart';
import '../repositories/address_repository.dart';

class GetAddressesUseCase implements UseCase<List<AddressEntity>, NoParams> {
  final AddressRepository repository;
  GetAddressesUseCase(this.repository);

  @override
  Future<Result<List<AddressEntity>>> call(NoParams params) => repository.getAddresses();
}

class AddAddressParams extends Equatable {
  final AddressEntity address;
  const AddAddressParams(this.address);

  @override
  List<Object?> get props => [address];
}

class AddAddressUseCase implements UseCase<AddressEntity, AddAddressParams> {
  final AddressRepository repository;
  AddAddressUseCase(this.repository);

  @override
  Future<Result<AddressEntity>> call(AddAddressParams params) {
    // Logic that earns its own use case: validation before hitting the network
    final error = _validate(params.address);
    if (error != null) {
      return Future.value(Err(ValidationFailure(message: error)));
    }
    return repository.addAddress(params.address);
  }

  String? _validate(AddressEntity address) {
    if (address.title.trim().isEmpty) return 'Address title is required';
    if (address.city.trim().isEmpty) return 'City is required';
    if (address.street.trim().isEmpty) return 'Street is required';
    return null;
  }
}

class DeleteAddressUseCase implements UseCase<void, String> {
  final AddressRepository repository;
  DeleteAddressUseCase(this.repository);

  @override
  Future<Result<void>> call(String id) => repository.deleteAddress(id);
}
```

> **When does a use case earn its own file?** When it: orchestrates more than one repository, or contains non-trivial transformation/validation, or is reused by more than one bloc, or has branching logic worth testing in isolation.
> **If it is just a one-line pass-through** (`repo.getX()` ← `useCase()` ← `repo.getX()`), delete the file and call the repository directly from the bloc/provider — this is the single biggest source of dead code in Clean Architecture apps.

### 7.2 Data Layer

**`data/models/address_model.dart`**

```dart
// lib/src/features/address/data/models/address_model.dart
import '../../domain/entities/address_entity.dart';

/// 🗄️ DTO — knows JSON and stays inside the data layer. Never appears above it.
class AddressModel extends AddressEntity {
  const AddressModel({
    required super.id,
    required super.title,
    required super.street,
    required super.city,
    super.notes,
    super.isDefault,
  });

  factory AddressModel.fromJson(Map<String, dynamic> json) => AddressModel(
        id: json['id'] as String? ?? '',
        title: json['title'] as String? ?? '',
        street: json['street'] as String? ?? '',
        city: json['city'] as String? ?? '',
        notes: json['notes'] as String?,
        isDefault: json['is_default'] as bool? ?? false,
      );

  factory AddressModel.fromEntity(AddressEntity entity) => AddressModel(
        id: entity.id,
        title: entity.title,
        street: entity.street,
        city: entity.city,
        notes: entity.notes,
        isDefault: entity.isDefault,
      );

  Map<String, dynamic> toJson() => {
        if (id.isNotEmpty) 'id': id,
        'title': title,
        'street': street,
        'city': city,
        if (notes != null) 'notes': notes,
        'is_default': isDefault,
      };

  /// DTO → Entity
  AddressEntity toEntity() => AddressEntity(
        id: id,
        title: title,
        street: street,
        city: city,
        notes: notes,
        isDefault: isDefault,
      );
}
```

**`data/datasources/address_datasource.dart`**

```dart
// lib/src/features/address/data/datasources/address_datasource.dart
import 'package:dio/dio.dart';

import '../../../core/network/dio_client.dart';
import '../models/address_model.dart';

/// 📡 The only source allowed to touch the network for this feature.
abstract interface class AddressRemoteDataSource {
  Future<List<AddressModel>> getAddresses();
  Future<AddressModel> getAddress(String id);
  Future<AddressModel> addAddress(AddressModel address);
  Future<void> deleteAddress(String id);
}

final class AddressRemoteDataSourceImpl implements AddressRemoteDataSource {
  final Dio dio;
  AddressRemoteDataSourceImpl({required this.dio});

  @override
  Future<List<AddressModel>> getAddresses() => guardApiCall(() async {
        final response = await dio.get<List<dynamic>>('/addresses');
        return (response.data ?? const [])
            .map((json) => AddressModel.fromJson(json as Map<String, dynamic>))
            .toList();
      });

  @override
  Future<AddressModel> getAddress(String id) => guardApiCall(() async {
        final response = await dio.get<Map<String, dynamic>>('/addresses/$id');
        return AddressModel.fromJson(response.data ?? const {});
      });

  @override
  Future<AddressModel> addAddress(AddressModel address) => guardApiCall(() async {
        final response = await dio.post<Map<String, dynamic>>('/addresses', data: address.toJson());
        return AddressModel.fromJson(response.data ?? const {});
      });

  @override
  Future<void> deleteAddress(String id) => guardApiCall(() => dio.delete<void>('/addresses/$id'));
}
```

**`data/repositories/address_repository_impl.dart`**

```dart
// lib/src/features/address/data/repositories/address_repository_impl.dart
import '../../../core/error/failures.dart';
import '../../../core/network/network_info.dart';
import '../../../core/result/result.dart';
import '../../domain/entities/address_entity.dart';
import '../../domain/repositories/address_repository.dart';
import '../datasources/address_datasource.dart';
import '../models/address_model.dart';

/// 🏗️ The contract implementation — translates: Model ↔ Entity and Exception → Failure.
final class AddressRepositoryImpl implements AddressRepository {
  final AddressRemoteDataSource remoteDataSource;
  final NetworkInfo networkInfo;

  AddressRepositoryImpl({required this.remoteDataSource, required this.networkInfo});

  @override
  Future<Result<List<AddressEntity>>> getAddresses() => _guard(() async {
        final models = await remoteDataSource.getAddresses();
        return models.map((m) => m.toEntity()).toList();
      });

  @override
  Future<Result<AddressEntity>> getAddress(String id) => _guard(() async {
        final model = await remoteDataSource.getAddress(id);
        return model.toEntity();
      });

  @override
  Future<Result<AddressEntity>> addAddress(AddressEntity address) => _guard(() async {
        final created = await remoteDataSource.addAddress(AddressModel.fromEntity(address));
        return created.toEntity();
      });

  @override
  Future<Result<void>> deleteAddress(String id) async {
    if (!await networkInfo.isConnected) {
      return const Err(NetworkFailure());
    }
    try {
      await remoteDataSource.deleteAddress(id);
      return const Ok(null);
    } catch (e, st) {
      return Err(exceptionToFailure(e, stackTrace: st));
    }
  }

  /// Unified wrapper: connectivity check + Exception → Failure conversion.
  Future<Result<T>> _guard<T>(Future<T> Function() call) async {
    if (!await networkInfo.isConnected) {
      return const Err(NetworkFailure());
    }
    try {
      return Ok(await call());
    } catch (e, st) {
      return Err(exceptionToFailure(e, stackTrace: st));
    }
  }
}
```

### 7.3 Presentation Layer — BLoC version (large projects)

**`presentation/bloc/address_event.dart`**

```dart
// lib/src/features/address/presentation/bloc/address_event.dart
import 'package:equatable/equatable.dart';

import '../../domain/entities/address_entity.dart';

/// 🎬 Events — user and system actions only. No logic here.
/// sealed class = guaranteed exhaustive matching in the bloc.
sealed class AddressEvent extends Equatable {
  const AddressEvent();

  @override
  List<Object?> get props => const [];
}

/// Initial load (shows Loading).
final class AddressesFetched extends AddressEvent {
  const AddressesFetched();
}

/// Refresh without Loading (e.g. pull-to-refresh) — the list stays visible.
final class AddressesRefreshed extends AddressEvent {
  const AddressesRefreshed();
}

final class AddressAdded extends AddressEvent {
  const AddressAdded(this.address);
  final AddressEntity address;

  @override
  List<Object?> get props => [address];
}

final class AddressDeleted extends AddressEvent {
  const AddressDeleted(this.id);
  final String id;

  @override
  List<Object?> get props => [id];
}
```

**`presentation/bloc/address_state.dart`**

```dart
// lib/src/features/address/presentation/bloc/address_state.dart
import 'package:equatable/equatable.dart';

import '../../../core/error/failures.dart';
import '../../domain/entities/address_entity.dart';

/// 🖼️ Every possible screen state — sealed for exhaustive UI matching.
sealed class AddressState extends Equatable {
  const AddressState();

  @override
  List<Object?> get props => const [];
}

final class AddressInitial extends AddressState {
  const AddressInitial();
}

final class AddressLoading extends AddressState {
  const AddressLoading();
}

final class AddressesLoaded extends AddressState {
  const AddressesLoaded(this.addresses);
  final List<AddressEntity> addresses;

  @override
  List<Object?> get props => [addresses];
}

final class AddressError extends AddressState {
  const AddressError(this.failure);
  final Failure failure;

  @override
  List<Object?> get props => [failure];
}
```

**`presentation/bloc/address_bloc.dart`**

```dart
// lib/src/features/address/presentation/bloc/address_bloc.dart
import 'package:bloc_concurrency/bloc_concurrency.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

import '../../../core/usecases/usecase.dart';
import '../../domain/usecases/address_usecase.dart';
import 'address_event.dart';
import 'address_state.dart';

final class AddressBloc extends Bloc<AddressEvent, AddressState> {
  final GetAddressesUseCase _getAddresses;
  final AddAddressUseCase _addAddress;
  final DeleteAddressUseCase _deleteAddress;

  AddressBloc({
    required GetAddressesUseCase getAddresses,
    required AddAddressUseCase addAddress,
    required DeleteAddressUseCase deleteAddress,
  })  : _getAddresses = getAddresses,
        _addAddress = addAddress,
        _deleteAddress = deleteAddress,
        super(const AddressInitial()) {
    // restartable: a new request automatically cancels the previous one
    on<AddressesFetched>(_onFetched, transformer: restartable());
    on<AddressesRefreshed>(_onRefreshed, transformer: restartable());
    on<AddressAdded>(_onAdded);
    on<AddressDeleted>(_onDeleted);
  }

  Future<void> _onFetched(AddressesFetched event, Emitter<AddressState> emit) async {
    emit(const AddressLoading());
    final result = await _getAddresses(const NoParams());
    result.fold(
      (addresses) => emit(AddressesLoaded(addresses)),
      (failure) => emit(AddressError(failure)),
    );
  }

  Future<void> _onRefreshed(AddressesRefreshed event, Emitter<AddressState> emit) async {
    final result = await _getAddresses(const NoParams());
    result.fold(
      (addresses) => emit(AddressesLoaded(addresses)),
      (failure) => emit(AddressError(failure)),
    );
  }

  Future<void> _onAdded(AddressAdded event, Emitter<AddressState> emit) async {
    final result = await _addAddress(AddAddressParams(event.address));
    result.fold(
      (_) => _refreshAfterMutation(emit),
      (failure) => emit(AddressError(failure)),
    );
  }

  Future<void> _onDeleted(AddressDeleted event, Emitter<AddressState> emit) async {
    final result = await _deleteAddress(event.id);
    result.fold(
      (_) => _refreshAfterMutation(emit),
      (failure) => emit(AddressError(failure)),
    );
  }

  Future<void> _refreshAfterMutation(Emitter<AddressState> emit) async {
    final result = await _getAddresses(const NoParams());
    result.fold(
      (addresses) => emit(AddressesLoaded(addresses)),
      (failure) => emit(AddressError(failure)),
    );
  }
}
```

**`presentation/pages/address_page.dart`**

```dart
// lib/src/features/address/presentation/pages/address_page.dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

import '../../../core/constants/colors.dart';
import '../../../core/di/injection.dart';
import '../../../core/utils/utils.dart';
import '../../../core/widgets/common_button.dart';
import '../../../localization/localization.dart';
import '../bloc/address_bloc.dart';
import '../bloc/address_event.dart';
import '../bloc/address_state.dart';
import '../widgets/address_widget.dart';

/// 🖥️ The page: provides the Bloc + renders the View.
/// (bloc is optional for tests — inject a real/mocked bloc)
class AddressPage extends StatelessWidget {
  const AddressPage({super.key, this.bloc});

  final AddressBloc? bloc;

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => bloc ?? (sl<AddressBloc>()..add(const AddressesFetched())),
      child: const _AddressView(),
    );
  }
}

class _AddressView extends StatelessWidget {
  const _AddressView();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.addresses)),
      body: BlocConsumer<AddressBloc, AddressState>(
        // Side effects only here: SnackBar / navigation / dialog
        listener: (context, state) {
          if (state is AddressError && state.failure is! CancelledFailure) {
            context.showSnackBar(state.failure.userMessage, isError: true);
          }
        },
        builder: (context, state) {
          return switch (state) {
            AddressInitial() => const SizedBox.shrink(),
            AddressLoading() => const Center(child: CircularProgressIndicator()),
            AddressesLoaded(:final addresses) => addresses.isEmpty
                ? _EmptyState(
                    onRetry: () => context.read<AddressBloc>().add(const AddressesFetched()),
                  )
                : RefreshIndicator(
                    onRefresh: () async {
                      context.read<AddressBloc>().add(const AddressesRefreshed());
                    },
                    child: ListView.separated(
                      padding: const EdgeInsets.all(AppSpacing.md),
                      itemCount: addresses.length,
                      separatorBuilder: (_, __) => const SizedBox(height: AppSpacing.sm),
                      itemBuilder: (_, index) => AddressWidget(address: addresses[index]),
                    ),
                  ),
            AddressError(:final failure) => _ErrorState(
                message: failure.userMessage,
                onRetry: () => context.read<AddressBloc>().add(const AddressesFetched()),
              ),
          };
        },
      ),
    );
  }
}

class _EmptyState extends StatelessWidget {
  const _EmptyState({required this.onRetry});
  final VoidCallback onRetry;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          const Icon(Icons.location_off_outlined, size: 64, color: AppColors.textSecondary),
          const SizedBox(height: AppSpacing.md),
          Text(context.l10n.noAddresses, style: AppTypography.bodyMedium),
        ],
      ),
    );
  }
}

class _ErrorState extends StatelessWidget {
  const _ErrorState({required this.message, required this.onRetry});
  final String message;
  final VoidCallback onRetry;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          const Icon(Icons.error_outline, size: 64, color: AppColors.error),
          const SizedBox(height: AppSpacing.md),
          Text(message, style: AppTypography.bodyMedium, textAlign: TextAlign.center),
          const SizedBox(height: AppSpacing.lg),
          CommonButton(label: context.l10n.retry, onPressed: onRetry, isExpanded: false),
        ],
      ),
    );
  }
}
```

**`presentation/widgets/address_widget.dart`**

```dart
// lib/src/features/address/presentation/widgets/address_widget.dart
import 'package:flutter/material.dart';

import '../../../core/constants/colors.dart';
import '../../domain/entities/address_entity.dart';

/// 🧩 Feature-specific widget — never put it in core/widgets.
class AddressWidget extends StatelessWidget {
  const AddressWidget({super.key, required this.address, this.onDelete});

  final AddressEntity address;
  final VoidCallback? onDelete;

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(AppSpacing.md),
      decoration: BoxDecoration(
        color: AppColors.surface,
        borderRadius: BorderRadius.circular(AppRadius.md),
        boxShadow: const [
          BoxShadow(color: AppColors.shadow, blurRadius: 8, offset: Offset(0, 2)),
        ],
      ),
      child: Row(
        children: [
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Row(
                  children: [
                    Text(address.title, style: AppTypography.titleMedium),
                    if (address.isDefault) ...[
                      const SizedBox(width: AppSpacing.sm),
                      const _DefaultBadge(),
                    ],
                  ],
                ),
                const SizedBox(height: AppSpacing.xs),
                Text(
                  '${address.street}, ${address.city}',
                  style: AppTypography.bodyMedium.copyWith(color: AppColors.textSecondary),
                ),
              ],
            ),
          ),
          IconButton(
            onPressed: onDelete,
            icon: const Icon(Icons.delete_outline, color: AppColors.error),
          ),
        ],
      ),
    );
  }
}

class _DefaultBadge extends StatelessWidget {
  const _DefaultBadge();

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: AppSpacing.sm, vertical: 2),
      decoration: BoxDecoration(
        color: AppColors.primaryLight,
        borderRadius: BorderRadius.circular(AppRadius.sm),
      ),
      child: Text('Default', style: AppTypography.bodySmall.copyWith(color: AppColors.primary)),
    );
  }
}
```

### 7.4 Presentation Layer — Provider version (medium projects)

> **The exact same domain/data/core layers** — only `presentation/providers/` replaces `presentation/bloc/`.

**`presentation/providers/address_provider.dart`**

```dart
// lib/src/features/address/presentation/providers/address_provider.dart
import 'package:flutter/foundation.dart';

import '../../../core/error/failures.dart';
import '../../../core/usecases/usecase.dart';
import '../../domain/entities/address_entity.dart';
import '../../domain/usecases/address_usecase.dart';

enum AddressStatus { initial, loading, success, error }

/// 🧠 Provider version — a ChangeNotifier managing state with the same Loading → Success/Error pattern.
final class AddressProvider extends ChangeNotifier {
  final GetAddressesUseCase _getAddresses;
  final AddAddressUseCase _addAddress;
  final DeleteAddressUseCase _deleteAddress;

  AddressProvider({
    required GetAddressesUseCase getAddresses,
    required AddAddressUseCase addAddress,
    required DeleteAddressUseCase deleteAddress,
  })  : _getAddresses = getAddresses,
        _addAddress = addAddress,
        _deleteAddress = deleteAddress;

  AddressStatus _status = AddressStatus.initial;
  List<AddressEntity> _addresses = const [];
  Failure? _failure;

  AddressStatus get status => _status;
  List<AddressEntity> get addresses => _addresses;
  Failure? get failure => _failure;
  bool get isLoading => _status == AddressStatus.loading;
  bool get hasError => _status == AddressStatus.error;

  /// silentRefresh = update without showing loading (pull-to-refresh).
  Future<void> loadAddresses({bool silentRefresh = false}) async {
    if (!silentRefresh) {
      _status = AddressStatus.loading;
      notifyListeners();
    }
    final result = await _getAddresses(const NoParams());
    result.fold(
      (list) {
        _addresses = List.unmodifiable(list);
        _status = AddressStatus.success;
      },
      (failure) {
        _failure = failure;
        _status = AddressStatus.error;
      },
    );
    notifyListeners();
  }

  Future<bool> addAddress(AddressEntity address) async {
    final result = await _addAddress(AddAddressParams(address));
    return result.fold(
      (_) {
        _failure = null;
        return true;
      },
      (failure) {
        _failure = failure;
        notifyListeners();
        return false;
      },
    );
  }

  Future<bool> deleteAddress(String id) async {
    final result = await _deleteAddress(id);
    return result.fold(
      (_) {
        _failure = null;
        return true;
      },
      (failure) {
        _failure = failure;
        notifyListeners();
        return false;
      },
    );
  }

  void clearError() {
    _failure = null;
    notifyListeners();
  }
}
```

**`presentation/pages/address_page.dart` (Provider version)**

```dart
// lib/src/features/address/presentation/pages/address_page.dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

import '../../../core/constants/colors.dart';
import '../../../core/di/injection.dart';
import '../../../core/utils/utils.dart';
import '../../../localization/localization.dart';
import '../providers/address_provider.dart';
import '../widgets/address_widget.dart';

class AddressPage extends StatelessWidget {
  const AddressPage({super.key, this.provider});

  final AddressProvider? provider;

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => provider ?? (sl<AddressProvider>()..loadAddresses()),
      child: const _AddressView(),
    );
  }
}

class _AddressView extends StatelessWidget {
  const _AddressView();

  @override
  Widget build(BuildContext context) {
    // Rebuilds the whole screen on any notifyListeners
    final state = context.watch<AddressProvider>();

    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.addresses)),
      body: switch (state.status) {
        AddressStatus.initial => const SizedBox.shrink(),
        AddressStatus.loading => const Center(child: CircularProgressIndicator()),
        AddressStatus.success => state.addresses.isEmpty
            ? _EmptyState(onRetry: state.loadAddresses)
            : RefreshIndicator(
                onRefresh: () => state.loadAddresses(silentRefresh: true),
                child: ListView.separated(
                  padding: const EdgeInsets.all(AppSpacing.md),
                  itemCount: state.addresses.length,
                  separatorBuilder: (_, __) => const SizedBox(height: AppSpacing.sm),
                  itemBuilder: (_, index) => AddressWidget(address: state.addresses[index]),
                ),
              ),
        AddressStatus.error => _ErrorState(
            message: state.failure?.userMessage ?? context.l10n.unexpectedError,
            onRetry: state.loadAddresses,
          ),
      },
    );
  }
}
```

**Precise rebuilds with `Selector`** (when one part of the state changes frequently):

```dart
// Rebuilds only when isLoading changes — the rest of the screen is untouched
Selector<AddressProvider, bool>(
  selector: (_, provider) => provider.isLoading,
  builder: (_, isLoading, __) =>
      isLoading ? const LinearProgressIndicator() : const SizedBox.shrink(),
)
```

---

## 8. State Management: BLoC & Provider

### 8.1 `lib/main.dart` — BLoC version

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:flutter/foundation.dart' show kDebugMode;
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:flutter_localizations/flutter_localizations.dart';

import 'src/core/constants/colors.dart';
import 'src/core/di/injection.dart';
import 'src/localization/localization.dart';
import 'src/routing/routing.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await configureDependencies(); // register every service before runApp

  if (kDebugMode) Bloc.observer = AppBlocObserver();

  runApp(const App());
}

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return MultiBlocProvider(
      providers: [
        // Only blocs shared across screens (Auth / Settings) — screens create
        // their own blocs internally via BlocProvider (lazy + auto-close on exit).
      ],
      child: MaterialApp.router(
        onGenerateTitle: (context) => context.l10n.appTitle,
        routerConfig: sl<AppRouter>().router,
        theme: AppTheme.light,
        darkTheme: AppTheme.dark,
        locale: const Locale('ar'),
        localizationsDelegates: AppLocalizations.localizationsDelegates,
        supportedLocales: AppLocalizations.supportedLocales,
      ),
    );
  }
}

/// 🕵️ Bloc observer printing events and states in debug mode.
class AppBlocObserver extends BlocObserver {
  @override
  void onChange(BlocBase<dynamic> bloc, Change<dynamic> change) {
    super.onChange(bloc, change);
    debugPrint('${bloc.runtimeType} → ${change.currentState}');
  }

  @override
  void onError(BlocBase<dynamic> bloc, Object error, StackTrace stackTrace) {
    super.onError(bloc, error, stackTrace);
    debugPrint('BLOC ERROR ${bloc.runtimeType}: $error');
  }
}
```

**Provider version — only the changed part:**

```dart
return MultiProvider(
  providers: [
    // Provider/ChangeNotifierProvider for shared services only
  ],
  child: MaterialApp.router(/* same settings as above */),
);
```

### 8.2 Quick reference

**BLoC:**

| Action                     | Pattern                                                                |
| -------------------------- | ---------------------------------------------------------------------- |
| Dispatch an event          | `context.read<AddressBloc>().add(const AddressesFetched())`            |
| Build from state           | `BlocBuilder<AddressBloc, AddressState>(builder: (_, state) => ...)`   |
| Listen only (side effects) | `BlocListener<AddressBloc, AddressState>(listener: ...)`               |
| Both together              | `BlocConsumer<AddressBloc, AddressState>(listener: ..., builder: ...)` |
| Provide a bloc             | `BlocProvider(create: (_) => bloc ..add(...))`                         |
| Prevent duplicate requests | `transformer: restartable()` (from bloc_concurrency)                   |

**Provider:**

| Action                       | Pattern                                                                |
| ---------------------------- | ---------------------------------------------------------------------- |
| Read + rebuild               | `context.watch<AddressProvider>()`                                     |
| Read only (in callbacks)     | `context.read<AddressProvider>()`                                      |
| Rebuild on part of the state | `Selector<AddressProvider, bool>(selector: ..., builder: ...)`         |
| Explicit build               | `Consumer<AddressProvider>(builder: (_, p, __) => ...)`                |
| Provide                      | `ChangeNotifierProvider(create: (_) => sl<AddressProvider>()..load())` |
| Mutate state                 | methods in the provider ending with `notifyListeners()`                |

### 8.3 Shared state-management rules

1. **Always**: Loading → Success/Error. Never jump straight to the result.
2. State is **immutable**: `List.unmodifiable`, `final` fields, `copyWith` on change.
3. **No `emit` after `close`** (bloc) and **no `notifyListeners` after `dispose`** (provider).
4. Side effects (SnackBar/navigation) in `BlocListener` or after the method result in Provider — **not** in the builder.
5. `CancelledFailure` is ignored by the UI.
6. Don't read `context` while emitting/notifying (build phase).
7. For rapid repeated operations (search): debounce with `restartable()` (bloc) or a `Timer` (provider).

---

## 9. Routing (GoRouter)

**`routing/routing.dart`**

```dart
// lib/src/routing/routing.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

import '../core/constants/colors.dart';
import '../core/error/routing_exception.dart';
import '../core/utils/utils.dart';
import '../core/widgets/common_button.dart';
import '../features/address/presentation/pages/address_page.dart';
import '../localization/localization.dart';

/// 🧭 Route names in one place — no scattered route strings in the code.
abstract final class Routes {
  static const String home = '/';
  static const String addresses = '/addresses';

  static String addressDetails(String id) => '/addresses/$id';
}

final class AppRouter {
  AppRouter()
      : router = GoRouter(
          initialLocation: Routes.home,
          routes: _routes,
          errorBuilder: _errorBuilder,
          redirect: _redirect,
        );

  final GoRouter router;

  static final List<RouteBase> _routes = [
    GoRoute(
      path: Routes.home,
      name: 'home',
      builder: (context, state) => const AddressPage(), // example — put the real HomePage here
    ),
    GoRoute(
      path: Routes.addresses,
      name: 'addresses',
      builder: (context, state) => const AddressPage(),
    ),
    // GoRoute(path: Routes.addressDetails(':id'), ...)
  ];

  /// Convert any navigation error into a friendly screen.
  static Widget _errorBuilder(BuildContext context, GoRouterState state) {
    final message = switch (state.error) {
      RoutingException(:final message) => message,
      _ => context.l10n.pageNotFound,
    };
    return Scaffold(
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(AppSpacing.xl),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Icon(Icons.error_outline, size: 64, color: AppColors.error),
              const SizedBox(height: AppSpacing.md),
              Text(message, style: AppTypography.titleMedium, textAlign: TextAlign.center),
              const SizedBox(height: AppSpacing.lg),
              CommonButton(
                label: context.l10n.goBack,
                isExpanded: false,
                onPressed: () => context.canPop() ? context.pop() : context.go(Routes.home),
              ),
            ],
          ),
        ),
      ),
    );
  }

  /// Auth guard — example: redirect to the login page.
  static Future<String?> _redirect(BuildContext context, GoRouterState state) async {
    // final isLoggedIn = sl<AuthRepository>().isLoggedIn;
    // if (!isLoggedIn && state.matchedLocation != Routes.login) return Routes.login;
    return null;
  }
}
```

**Routing rules:**

- All paths as `static const` in `Routes` — use `Routes.xxx` everywhere.
- `context.go()` to replace the page, `context.push()` for normal navigation, `context.pop()` to go back.
- Guards via `redirect`.
- For custom errors in guards/navigation, throw `RoutingException` — `_errorBuilder` catches it.
- Advanced (optional): typed routes with `GoRouteData` + `TypedGoRoute` annotations for type-safe generated routes.

---

## 10. Localization (ARB + gen-l10n)

### `l10n.yaml` — at the project root

```yaml
arb-dir: lib/src/localization
template-arb-file: app_ar.arb # Arabic is the default
output-localization-file: app_localizations.dart
output-dir: lib/src/localization/generated
nullable-getter: false
```

### `localization/app_ar.arb`

```json
{
  "@@locale": "ar",
  "appTitle": "تطبيقي",
  "addresses": "العناوين",
  "addAddress": "إضافة عنوان",
  "addressAdded": "تمت إضافة العنوان بنجاح",
  "addressDeleted": "تم حذف العنوان",
  "noAddresses": "لا توجد عناوين بعد",
  "noInternet": "لا يوجد اتصال بالإنترنت",
  "unexpectedError": "حدث خطأ غير متوقع",
  "retry": "إعادة المحاولة",
  "goBack": "رجوع",
  "pageNotFound": "الصفحة المطلوبة غير موجودة"
}
```

### `localization/app_en.arb`

```json
{
  "@@locale": "en",
  "appTitle": "My App",
  "addresses": "Addresses",
  "addAddress": "Add Address",
  "addressAdded": "Address added successfully",
  "addressDeleted": "Address deleted",
  "noAddresses": "No addresses yet",
  "noInternet": "No internet connection",
  "unexpectedError": "Something went wrong",
  "retry": "Retry",
  "goBack": "Go Back",
  "pageNotFound": "Page not found"
}
```

### `localization/localization.dart`

```dart
// lib/src/localization/localization.dart
import 'package:flutter/widgets.dart';

import 'generated/app_localizations.dart';

export 'generated/app_localizations.dart';

/// Quick access: context.l10n.addresses
/// instead of AppLocalizations.of(context)!.addresses
extension LocalizationX on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this);
}
```

### `localization/generated/` — generated files

> ⚙️ **These files are generated automatically by `flutter gen-l10n` — never edit them by hand.** After any ARB change run:
>
> ```bash
> flutter gen-l10n
> ```

Shape of the generated `app_localizations.dart` (for reference only):

```dart
// AUTO-GENERATED — DO NOT EDIT
abstract class AppLocalizations {
  AppLocalizations(String locale) : localeName = locale.toString();
  final String localeName;

  static AppLocalizations? of(BuildContext context) =>
      Localizations.of<AppLocalizations>(context, AppLocalizations);

  static const LocalizationsDelegate<AppLocalizations> delegate = AppLocalizationsDelegate();

  static const List<LocalizationsDelegate<dynamic>> localizationsDelegates = [
    delegate,
    GlobalMaterialLocalizations.delegate,
    GlobalCupertinoLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
  ];

  static const List<Locale> supportedLocales = [Locale('ar'), Locale('en')];

  String get appTitle;
  String get addresses;
  // ... remaining keys
}
```

And `app_localizations_ar.dart` / `app_localizations_en.dart` contain `AppLocalizationsAr` / `AppLocalizationsEn` extending it.

**Localization rules:**

- **Every user-facing string goes through `context.l10n`** — zero hardcoded strings in widgets.
- Every new key is added to `app_ar.arb` **and** `app_en.arb` together.
- Use placeholders for dynamic messages: `"welcome": "Welcome {name}"` with `@welcome` metadata.
- For numbers and dates use `intl` with `DateFormat`/`NumberFormat` (they respect the locale automatically).

---

## 11. Testing (by priority)

### 11.1 Priority order

```
Priority 1: Repository + DataSource + Model + Use Case (business logic)
Priority 2: Bloc / Provider (state transitions)
Priority 3: Widget tests (optional — for interactive screens)
```

- **Never test:** real SDKs (Dio/Supabase) or databases — mock everything external.
- **Never skip:** repository tests, state-management tests, error-handling tests.
- One test = one behavior assertion. Descriptive names: `returns NetworkFailure when offline`.

### 11.2 Helpers

**`test/helpers/fakes.dart`**

```dart
// test/helpers/fakes.dart
import 'package:your_app/src/core/network/network_info.dart';
import 'package:your_app/src/features/address/data/models/address_model.dart';
import 'package:your_app/src/features/address/domain/entities/address_entity.dart';

/// Shared fixtures — don't recreate them in every test file.
const tAddressJson = {
  'id': '1',
  'title': 'Home',
  'street': 'King Street',
  'city': 'Riyadh',
  'notes': 'Near the park',
  'is_default': true,
};

const tAddressEntity = AddressEntity(
  id: '1',
  title: 'Home',
  street: 'King Street',
  city: 'Riyadh',
  notes: 'Near the park',
  isDefault: true,
);

final tAddressModel = AddressModel.fromJson(tAddressJson);

/// Simple fake instead of a mock for connectivity checks.
class FakeNetworkInfo implements NetworkInfo {
  const FakeNetworkInfo({this.connected = true});
  final bool connected;

  @override
  Future<bool> get isConnected async => connected;
}
```

**`test/helpers/pump_app.dart`**

```dart
// test/helpers/pump_app.dart
import 'package:flutter/material.dart';
import 'package:your_app/src/localization/localization.dart';

/// Wraps any widget in a full MaterialApp (localization + theme) for tests.
Widget wrapWithApp(Widget child, {Locale locale = const Locale('ar')}) {
  return MaterialApp(
    locale: locale,
    localizationsDelegates: AppLocalizations.localizationsDelegates,
    supportedLocales: AppLocalizations.supportedLocales,
    home: child,
  );
}
```

### 11.3 Test templates

**① Model — `address_model_test.dart`**

```dart
// test/features/address/data/models/address_model_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:your_app/src/features/address/data/models/address_model.dart';
import 'package:your_app/src/features/address/domain/entities/address_entity.dart';

import '../../../helpers/fakes.dart';

void main() {
  group('AddressModel', () {
    test('fromJson converts JSON into a Model', () {
      final model = AddressModel.fromJson(tAddressJson);

      expect(model.id, '1');
      expect(model.title, 'Home');
      expect(model.isDefault, isTrue);
    });

    test('toJson returns the same data', () {
      final encoded = tAddressModel.toJson();

      expect(encoded['city'], 'Riyadh');
      expect(encoded['is_default'], true);
    });

    test('toEntity converts to a pure entity', () {
      final entity = tAddressModel.toEntity();

      expect(entity, isA<AddressEntity>());
      expect(entity.street, 'King Street');
    });
  });
}
```

**② DataSource — `address_datasource_test.dart` (Mock Dio)**

```dart
// test/features/address/data/datasources/address_datasource_test.dart
import 'package:dio/dio.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:your_app/src/core/error/exceptions.dart';
import 'package:your_app/src/features/address/data/datasources/address_datasource.dart';
import 'package:your_app/src/features/address/data/models/address_model.dart';

class MockDio extends Mock implements Dio {}

void main() {
  late MockDio mockDio;
  late AddressRemoteDataSourceImpl dataSource;

  setUp(() {
    mockDio = MockDio();
    dataSource = AddressRemoteDataSourceImpl(dio: mockDio);
  });

  group('getAddresses', () {
    test('returns a list of AddressModel on success', () async {
      when(() => mockDio.get<List<dynamic>>('/addresses')).thenAnswer(
        (_) async => Response(
          requestOptions: RequestOptions(path: '/addresses'),
          data: [
            {'id': '1', 'title': 'Home', 'street': 'King Street', 'city': 'Riyadh', 'is_default': true},
          ],
        ),
      );

      final result = await dataSource.getAddresses();

      expect(result, isA<List<AddressModel>>());
      expect(result.single.id, '1');
    });

    test('throws ServerException on a 500 response', () async {
      when(() => mockDio.get<List<dynamic>>('/addresses')).thenThrow(
        DioException(
          requestOptions: RequestOptions(path: '/addresses'),
          type: DioExceptionType.badResponse,
          response: Response(statusCode: 500, requestOptions: RequestOptions(path: '/addresses')),
        ),
      );

      expect(() => dataSource.getAddresses(), throwsA(isA<ServerException>()));
    });
  });
}
```

**③ Repository — `address_repository_impl_test.dart`**

```dart
// test/features/address/data/repositories/address_repository_impl_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:your_app/src/core/error/failures.dart';
import 'package:your_app/src/core/result/result.dart';
import 'package:your_app/src/features/address/data/datasources/address_datasource.dart';
import 'package:your_app/src/features/address/data/repositories/address_repository_impl.dart';
import 'package:your_app/src/features/address/domain/entities/address_entity.dart';

import '../../../helpers/fakes.dart';

class MockAddressRemoteDataSource extends Mock implements AddressRemoteDataSource {}

void main() {
  late MockAddressRemoteDataSource mockRemote;
  late AddressRepositoryImpl repository;

  setUp(() {
    mockRemote = MockAddressRemoteDataSource();
    repository = AddressRepositoryImpl(
      remoteDataSource: mockRemote,
      networkInfo: const FakeNetworkInfo(connected: true),
    );
  });

  test('returns Ok with addresses when the source succeeds', () async {
    when(() => mockRemote.getAddresses()).thenAnswer((_) async => [tAddressModel]);

    final result = await repository.getAddresses();

    expect(result, isA<Ok<List<AddressEntity>>>());
    expect((result as Ok).value.first.title, 'Home');
  });

  test('returns NetworkFailure without calling the network when offline', () async {
    final offlineRepo = AddressRepositoryImpl(
      remoteDataSource: mockRemote,
      networkInfo: const FakeNetworkInfo(connected: false),
    );

    final result = await offlineRepo.getAddresses();

    expect(result, isA<Err<List<AddressEntity>>>());
    expect((result as Err).failure, isA<NetworkFailure>());
    verifyNever(() => mockRemote.getAddresses());
  });

  test('returns ServerFailure when the source throws ServerException', () async {
    when(() => mockRemote.getAddresses()).thenThrow(const ServerException(statusCode: 500));

    final result = await repository.getAddresses();

    expect(result, isA<Err<List<AddressEntity>>>());
    expect((result as Err).failure, isA<ServerFailure>());
  });
}
```

**④ Use Case — `address_usecase_test.dart`**

```dart
// test/features/address/domain/usecases/address_usecase_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:your_app/src/core/error/failures.dart';
import 'package:your_app/src/core/result/result.dart';
import 'package:your_app/src/features/address/domain/entities/address_entity.dart';
import 'package:your_app/src/features/address/domain/repositories/address_repository.dart';
import 'package:your_app/src/features/address/domain/usecases/address_usecase.dart';

import '../../../helpers/fakes.dart';

class MockAddressRepository extends Mock implements AddressRepository {}

void main() {
  late MockAddressRepository mockRepository;
  late AddAddressUseCase useCase;

  setUp(() {
    mockRepository = MockAddressRepository();
    useCase = AddAddressUseCase(mockRepository);
  });

  test('returns Err(ValidationFailure) on invalid data and never touches the network', () async {
    const invalid = AddressEntity(id: '', title: '', street: '', city: '');

    final result = await useCase(const AddAddressParams(invalid));

    expect(result, isA<Err<AddressEntity>>());
    expect((result as Err).failure, isA<ValidationFailure>());
    verifyZeroInteractions(mockRepository);
  });

  test('calls the repository and returns the address when validation passes', () async {
    when(() => mockRepository.addAddress(tAddressEntity))
        .thenAnswer((_) async => const Ok(tAddressEntity));

    final result = await useCase(const AddAddressParams(tAddressEntity));

    expect(result, isA<Ok<AddressEntity>>());
    verify(() => mockRepository.addAddress(tAddressEntity)).called(1);
  });
}
```

**⑤ Bloc — `address_bloc_test.dart` (bloc_test)**

```dart
// test/features/address/presentation/bloc/address_bloc_test.dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:your_app/src/core/error/failures.dart';
import 'package:your_app/src/core/result/result.dart';
import 'package:your_app/src/core/usecases/usecase.dart';
import 'package:your_app/src/features/address/domain/usecases/address_usecase.dart';
import 'package:your_app/src/features/address/presentation/bloc/address_bloc.dart';
import 'package:your_app/src/features/address/presentation/bloc/address_event.dart';
import 'package:your_app/src/features/address/presentation/bloc/address_state.dart';

import '../../../helpers/fakes.dart';

class MockGetAddressesUseCase extends Mock implements GetAddressesUseCase {}
class MockAddAddressUseCase extends Mock implements AddAddressUseCase {}
class MockDeleteAddressUseCase extends Mock implements DeleteAddressUseCase {}

void main() {
  late MockGetAddressesUseCase getAddresses;
  late MockAddAddressUseCase addAddress;
  late MockDeleteAddressUseCase deleteAddress;

  setUp(() {
    getAddresses = MockGetAddressesUseCase();
    addAddress = MockAddAddressUseCase();
    deleteAddress = MockDeleteAddressUseCase();
  });

  AddressBloc buildBloc() => AddressBloc(
        getAddresses: getAddresses,
        addAddress: addAddress,
        deleteAddress: deleteAddress,
      );

  blocTest<AddressBloc, AddressState>(
    'emits [AddressLoading, AddressesLoaded] on successful fetch',
    build: () {
      when(() => getAddresses.call(const NoParams()))
          .thenAnswer((_) async => const Ok([tAddressEntity]));
      return buildBloc();
    },
    act: (bloc) => bloc.add(const AddressesFetched()),
    expect: () => const [
      AddressLoading(),
      AddressesLoaded([tAddressEntity]),
    ],
  );

  blocTest<AddressBloc, AddressState>(
    'emits [AddressLoading, AddressError] on failed fetch',
    build: () {
      when(() => getAddresses.call(const NoParams()))
          .thenAnswer((_) async => const Err(ServerFailure()));
      return buildBloc();
    },
    act: (bloc) => bloc.add(const AddressesFetched()),
    expect: () => const [
      AddressLoading(),
      AddressError(ServerFailure()),
    ],
  );
}
```

**⑥ Provider — `address_provider_test.dart`**

```dart
// test/features/address/presentation/providers/address_provider_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:your_app/src/core/error/failures.dart';
import 'package:your_app/src/core/result/result.dart';
import 'package:your_app/src/core/usecases/usecase.dart';
import 'package:your_app/src/features/address/domain/usecases/address_usecase.dart';
import 'package:your_app/src/features/address/presentation/providers/address_provider.dart';

import '../../../helpers/fakes.dart';

class MockGetAddressesUseCase extends Mock implements GetAddressesUseCase {}
class MockAddAddressUseCase extends Mock implements AddAddressUseCase {}
class MockDeleteAddressUseCase extends Mock implements DeleteAddressUseCase {}

void main() {
  late MockGetAddressesUseCase getAddresses;
  late MockAddAddressUseCase addAddress;
  late MockDeleteAddressUseCase deleteAddress;

  setUp(() {
    getAddresses = MockGetAddressesUseCase();
    addAddress = MockAddAddressUseCase();
    deleteAddress = MockDeleteAddressUseCase();
  });

  AddressProvider buildProvider() => AddressProvider(
        getAddresses: getAddresses,
        addAddress: addAddress,
        deleteAddress: deleteAddress,
      );

  test('transitions from loading to success on successful fetch', () async {
    when(() => getAddresses.call(const NoParams()))
        .thenAnswer((_) async => const Ok([tAddressEntity]));

    final provider = buildProvider();
    final statuses = <AddressStatus>[];
    provider.addListener(() => statuses.add(provider.status));

    await provider.loadAddresses();

    expect(statuses, [AddressStatus.loading, AddressStatus.success]);
    expect(provider.addresses, [tAddressEntity]);
  });

  test('transitions to error on failed fetch', () async {
    when(() => getAddresses.call(const NoParams()))
        .thenAnswer((_) async => const Err(NetworkFailure()));

    final provider = buildProvider();

    await provider.loadAddresses();

    expect(provider.status, AddressStatus.error);
    expect(provider.failure, isA<NetworkFailure>());
  });
}
```

**⑦ Widget — `address_page_test.dart`**

```dart
// test/features/address/presentation/pages/address_page_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:your_app/src/core/result/result.dart';
import 'package:your_app/src/core/usecases/usecase.dart';
import 'package:your_app/src/features/address/domain/usecases/address_usecase.dart';
import 'package:your_app/src/features/address/presentation/bloc/address_bloc.dart';
import 'package:your_app/src/features/address/presentation/bloc/address_event.dart';
import 'package:your_app/src/features/address/presentation/pages/address_page.dart';

import '../../../helpers/fakes.dart';
import '../../../helpers/pump_app.dart';

class MockGetAddressesUseCase extends Mock implements GetAddressesUseCase {}
class MockAddAddressUseCase extends Mock implements AddAddressUseCase {}
class MockDeleteAddressUseCase extends Mock implements DeleteAddressUseCase {}

void main() {
  late MockGetAddressesUseCase getAddresses;
  late MockAddAddressUseCase addAddress;
  late MockDeleteAddressUseCase deleteAddress;

  setUp(() {
    getAddresses = MockGetAddressesUseCase();
    addAddress = MockAddAddressUseCase();
    deleteAddress = MockDeleteAddressUseCase();
  });

  AddressBloc buildBloc() => AddressBloc(
        getAddresses: getAddresses,
        addAddress: addAddress,
        deleteAddress: deleteAddress,
      );

  testWidgets('shows the address list on success', (tester) async {
    when(() => getAddresses.call(const NoParams()))
        .thenAnswer((_) async => const Ok([tAddressEntity]));
    final bloc = buildBloc()..add(const AddressesFetched());

    await tester.pumpWidget(wrapWithApp(AddressPage(bloc: bloc)));
    await tester.pumpAndSettle();

    expect(find.text('Home'), findsOneWidget);
  });

  testWidgets('shows a loading indicator while fetching', (tester) async {
    when(() => getAddresses.call(const NoParams()))
        .thenAnswer((_) async => const Ok([tAddressEntity]));
    final bloc = buildBloc()..add(const AddressesFetched());

    await tester.pumpWidget(wrapWithApp(AddressPage(bloc: bloc)));

    expect(find.byType(CircularProgressIndicator), findsOneWidget);
  });
}
```

### 11.4 Running tests & verification

```bash
flutter test                                              # all tests
flutter test test/features/address/                       # a specific feature
flutter test test/features/address/presentation/bloc/address_bloc_test.dart
flutter test --coverage                                  # with coverage
genhtml coverage/lcov.info -o coverage/html              # HTML report (requires lcov)
```

Final verification before delivering:

```bash
flutter pub get
dart format .
flutter analyze                      # expected: No issues found
flutter test                         # expected: all tests pass
flutter gen-l10n                     # after any ARB change
flutter build apk --debug            # smoke build
```

| Stage       | Command                                 | Expected           |
| ----------- | --------------------------------------- | ------------------ |
| Per file    | `flutter analyze lib/path/file.dart`    | No issues found    |
| Per feature | `flutter analyze lib/src/features/<f>/` | No issues found    |
| Tests       | `flutter test test/features/<f>/`       | All pass           |
| Final       | `flutter build apk --debug`             | Built successfully |

---

## 12. Common Pitfalls ❌ → ✅

| ❌ Mistake                                               | ✅ Correct                                                    |
| -------------------------------------------------------- | ------------------------------------------------------------- |
| Business logic inside widgets                            | Move it to bloc/provider/use case                             |
| Calling Dio/Supabase directly in the repository          | Only the datasource touches the SDK                           |
| Skipping Loading before async work                       | Always Loading → Success/Error                                |
| `Color(0xFF...)` or `EdgeInsets.all(16)`                 | `AppColors.primary` / `AppSpacing.md`                         |
| DTO (Model) reaching the UI                              | Convert in the repository: `model.toEntity()`                 |
| `domain/` importing Flutter or dio                       | Pure Dart only in domain                                      |
| One-line pass-through use case                           | Delete it and call the repository directly from bloc/provider |
| Hardcoded user-facing strings in widgets                 | `context.l10n.xxx` always                                     |
| Scattered route strings                                  | `Routes.addresses`                                            |
| `emit` after `close` / `notifyListeners` after `dispose` | Always check the lifecycle                                    |
| Mixing BLoC with Provider in the same project            | Pick one from the start                                       |
| Mutable state (mutating a list in place)                 | `List.unmodifiable` + `copyWith`                              |
| Raw exceptions crossing layers to the UI                 | `Result<T>` + `Failure` only                                  |
| `FutureBuilder` for everything without structure         | bloc/provider manages the state                               |
| Missing `Equatable` on events/states                     | Every event/state extends `Equatable`                         |
| Handling `CancelledFailure` as a real error              | Ignore it in the UI (intentionally cancelled)                 |

---

## 13. Checklists

### ✅ New-feature checklist

- [ ] `domain/entities/` — entity (Equatable + immutable + `copyWith`).
- [ ] `domain/repositories/<name>_repository.dart` — interface returning `Future<Result<T>>`.
- [ ] `domain/usecases/` — only when it earns it (see the pass-through rule).
- [ ] `data/models/<name>_model.dart` — DTO with `fromJson/toJson/toEntity`.
- [ ] `data/datasources/` — all SDK calls here, wrapped in `guardApiCall`.
- [ ] `data/repositories/<name>_repository_impl.dart` — translates Model↔Entity and Exception→Failure.
- [ ] `presentation/bloc/` or `providers/` — Events/States (sealed + Equatable) + Loading→Success/Error.
- [ ] `presentation/pages/<name>_page.dart` — provides the state + BlocConsumer/Consumer.
- [ ] `presentation/widgets/` — screen widgets (no business logic).
- [ ] `core/di/injection.dart` — feature registrations inside `init<Feature>()`.
- [ ] `routing/routing.dart` — new route in `Routes`.
- [ ] New ARB keys in `app_ar.arb` and `app_en.arb` + `flutter gen-l10n`.
- [ ] Tests by priority in `test/features/<feature>/`.

### ✅ Code-review checklist

- [ ] Do imports respect the dependency direction (no reverse import)?
- [ ] Is there a DTO above the data layer? Any SDK outside datasources?
- [ ] Is every async operation wrapped in Loading → Success/Error?
- [ ] Does the UI use the design system (zero raw values)?
- [ ] Are all strings through `context.l10n`?
- [ ] Are errors `Failure`s, not raw exceptions?
- [ ] Are there one-line pass-through use cases? (delete them)
- [ ] Do states/events use `sealed` + `Equatable`?
- [ ] Is the state immutable?

### ✅ Pre-delivery checklist

- [ ] `dart format .` executed.
- [ ] `flutter analyze` clean (zero issues).
- [ ] `flutter test` all passing.
- [ ] `flutter gen-l10n` run after the last ARB change.
- [ ] Smoke build succeeded.
- [ ] Small commits with conventional messages.

---

## 14. Dependencies

### BLoC projects (large)

```bash
flutter pub add flutter_localizations --sdk=flutter
flutter pub add flutter_bloc bloc_concurrency equatable dio get_it go_router connectivity_plus intl
flutter pub add dev:bloc_test dev:mocktail dev:flutter_lints

# Optional — generated entities and states:
flutter pub add freezed_annotation json_annotation
flutter pub add dev:build_runner dev:freezed dev:json_serializable
```

### Provider projects (medium)

```bash
flutter pub add flutter_localizations --sdk=flutter
flutter pub add provider equatable dio get_it go_router connectivity_plus intl
flutter pub add dev:mocktail dev:flutter_lints
```

### `pubspec.yaml` — essential parts

```yaml
environment:
  sdk: ">=3.0.0 <4.0.0" # required: sealed classes + pattern matching

flutter:
  uses-material-design: true
  generate: true # ⚠️ required for flutter gen-l10n
```

> **Freezed note:** in large projects prefer `freezed` for entities/states (auto-generates `copyWith`, `==`, `toString`, `union` states). In medium projects manual `Equatable` is enough, as in this skill's examples.

---

## 🏁 Quick summary

1. **Before anything:** decide BLoC (large) or Provider (medium) — and commit to it.
2. **Every new feature:** Domain → Data → Presentation → Tests → DI (in that order).
3. **Golden rules:** dependency rule + DTO never crosses data + always Loading + zero hardcoded values + all strings from l10n.
4. **Errors:** `DioException → Exception → Failure` in two conversion points only (dio_client + failures.dart), displayed via `Result<T>`.
5. **Test:** repository/datasource first, then state, then widgets (optional).
6. **Deliver:** clean `format` + `analyze` + `test` + `build`.
