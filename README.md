# 🍳 Wasafatk | وصفاتك — Arabic Recipe App

A complete Arabic (RTL) recipe app built with Flutter: 100+ mostly Egyptian recipes, smart Arabic search, a step-by-step cooking mode, and full offline support.

![Wasafatk poster](assets/wasafatk-poster.png)

- **▶️ Live demo:** https://wasafatk.vercel.app
- **📱 Download APK:** https://drive.google.com/file/d/1PZ7cD0VBYqB_8t5uEzo0YSTbGYv6waMD/view?usp=drivesdk
- **🔒 Privacy policy:** https://wasafatk-privacy.vercel.app
- **👤 Developer:** [Mohamed Elgohary](https://github.com/mohamedelgohary883) — Flutter Developer

## ✨ Features

- **100+ recipes**, mostly Egyptian home cooking, organized by category
- **Smart Arabic search** that understands spelling variants and synonyms, so users find a recipe the way they actually type it
- **Step-by-step cooking mode** with per-step timers and a keep-screen-awake option while cooking
- **Serving-size scaling** — change the number of people and every ingredient quantity recalculates automatically
- **Favorites** and a **shopping list** built from recipe ingredients
- **Daily notifications** suggesting a recipe of the day
- **Fully offline** — the whole catalogue is available without a connection, synced with Firebase/Firestore when online
- **Light & dark themes**, Arabic RTL interface with the Cairo typeface
- Share a recipe as formatted text

## 🛠️ Tech Stack

| Technology | Why |
|---|---|
| **Flutter / Dart** | One codebase for Android and the web demo, with full RTL support |
| **Cubit (flutter_bloc)** | Predictable, testable state management without boilerplate |
| **Firebase / Cloud Firestore** | Remote recipe catalogue that can be updated without an app release |
| **Hive** | Fast local storage for the offline catalogue, favorites, and settings |
| **GoRouter** | Declarative, type-safe navigation |
| **GetIt** | Simple dependency injection wiring data sources, repositories, and cubits |
| **flutter_local_notifications** | Scheduled daily recipe notifications with correct timezone handling |
| **CachedNetworkImage + Skeletonizer** | Smooth recipe images with loading placeholders |
| **Equatable** | Value equality for states and models |

## 🏗️ Architecture

Feature-first clean architecture. Each feature owns its `data`, `logic`, and `presentation` layers; shared code lives in `core`. Cubits depend on repositories, repositories depend on data sources — the UI never talks to Firestore or Hive directly.

```mermaid
flowchart TD
    subgraph Presentation
        Screens[Screens & Widgets]
    end
    subgraph Logic
        Cubits[Cubits & States]
        Rules[Pure logic: ingredient scaling,<br/>Arabic normalization, filtering]
    end
    subgraph Data
        Repos[Repositories]
        Remote[Firestore data source]
        Local[Local / Hive data source]
    end
    Screens --> Cubits
    Cubits --> Rules
    Cubits --> Repos
    Repos --> Remote
    Repos --> Local
    Remote --> Firestore[(Cloud Firestore)]
    Local --> Hive[(Hive boxes)]
```

### Folder structure (real, from the private repo)

```
lib/
├── main.dart
├── app.dart
├── firebase_options.dart
├── core/
│   ├── constants/
│   ├── di/            # GetIt service locator
│   ├── routing/       # GoRouter routes
│   ├── theme/         # light & dark themes
│   ├── utils/         # arabic_normalizer, arabic_synonyms, arabic_count
│   └── widgets/       # shared UI components
└── features/
    ├── splash/
    ├── onboarding/
    ├── name_entry/
    ├── main/          # bottom-navigation shell
    ├── home/          # logic + presentation
    ├── recipes/       # data / logic / presentation
    │   ├── data/      # data_sources, models, repos
    │   ├── logic/     # recipes & cooking-mode cubits, ingredient scaling
    │   └── presentation/  # screens, widgets
    ├── search/        # data / logic / presentation
    ├── favourites/
    ├── shopping_list/ # data / logic / presentation
    ├── notifications/ # data / logic
    ├── settings/
    └── credits/
```

## 💡 Key Technical Decisions

**1. Arabic search normalization.**
Arabic users type the same word many ways (ة/ه, ي/ى, with or without hamza and diacritics). Instead of exact string matching, search normalizes both the query and recipe text through a dedicated `arabic_normalizer`, and expands common ingredient synonyms (`arabic_synonyms`) — searching by an ingredient also works. This logic is pure Dart and unit-tested.

**2. Offline-first with a local fallback catalogue.**
The app must open instantly and work in a kitchen with no signal. Recipes are served through a repository backed by a local data source (Hive) with Firestore as the remote source, so the catalogue is always available offline and refreshes when online. A dedicated fallback data source guarantees content even on first launch.

**3. Serving-size scaling as pure logic.**
Ingredient quantities are structured data, not display text. Scaling lives in a standalone `ingredient_scaling` unit with its own tests, so changing servings from 4 to 6 recalculates every quantity consistently — including fractions and Arabic number formatting (`arabic_count`, `people_format`).

**4. Notifications that survive release builds.**
Daily notifications are planned by testable logic (`recipe_notification_plan`) and scheduled with timezone-aware local notifications. A release-build resource-shrinking issue that silently dropped the notification icon was found, fixed with a keep rule, and is now verified inside every release APK.

## ✅ Quality

- **~298 automated tests** (unit + widget): search normalization, ingredient scaling, cooking-mode flow and timers, repository and fallback data source, notifications planning, dark mode, navigation, and more
- Static analysis clean (`flutter analyze`)
- Release-signed App Bundle prepared for Google Play; version 1.0.0

## 📸 Screenshots

| Home | Recipe details | Cooking mode | Search |
|---|---|---|---|
| ![Home](assets/home.png) | ![Recipe details](assets/recipe-details.png) | ![Cooking mode](assets/cooking-mode.png) | ![Search](assets/search.png) |

| Recipes | Favourites (dark) | Settings | Home (dark) |
|---|---|---|---|
| ![Recipes](assets/recipes-grid.png) | ![Favourites](assets/favourites.png) | ![Settings](assets/settings.png) | ![Home dark](assets/home-dark.png) |

## 🔒 About the source code

The source code is kept in a **private repository** to protect the work. This page documents the architecture, structure, and decisions behind it. I am happy to grant temporary read access for evaluation, or walk through the code live in an interview.

**Contact:** mohamedelgohary883@gmail.com · https://github.com/mohamedelgohary883
