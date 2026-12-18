---
name: flutter-coding-style
description: >-
  Unified Flutter Clean Architecture scaffolding, interactive project/feature
  bootstrap, Figma design-token extraction, and strict modular UI style
  enforcement. Use when creating or setting up a Flutter project, adding or
  extending a feature, extracting colors/typography/assets from a Figma URL,
  writing Flutter views/widgets/cubits/repositories/use cases, or refactoring
  Flutter code to match the team's coding standards.
---

# Flutter Coding Style & Clean Architecture Skill

This skill enforces a single, production-ready Flutter engineering standard derived from our real-world mobile and desktop codebases: **Feature-First Strict Clean Architecture**, **`fpdart`** functional error handling, **`Cubit`/`Bloc`** state management, **`get_it`** dependency injection, **`onGenerateRoute`** centralized navigation, and **Strict Modular Widget Composition**.

---

## Core Non-Negotiable Rules

1. **Feature-First Clean Architecture (Strict by Default)**
   - Organize `lib/` into `lib/core/` and `lib/features/<feature_name>/`.
   - Every data/logic feature defaults to the full 3-layer structure:
     - `domain/`: `entities/`, `repos/`, `use_cases/`
     - `data/`: `models/`, `data_sources/`, `repos/`
     - `presentation/`: `manager/` (`*_cubit.dart`, `*_state.dart`), `views/` (`*_view.dart`), `views/widgets/` (`*_view_body.dart` + extracted child widgets)
   - **Conscious Opt-Out:** Purely static/UI-only features (`splash`, `onboarding`, `privacy_policy`) use `presentation/` only — never generate empty `domain/` or fake `use_cases/` folders. For trivial CRUD features, ask during Q&A before omitting `use_cases/` or `local_data_source`.
   - Full layer contracts and `DataSource` vs `RepoImpl` responsibilities: [architecture_and_layers.md](./references/architecture_and_layers.md).

2. **Smart Feature Boundary Check (New vs. Extend Existing)**
   - **ALWAYS** inspect existing folders under `lib/features/` before creating a new feature.
   - If the requested screen/flow logically belongs inside an existing feature (e.g., *Change Password* -> `settings`, *Resend OTP* -> `auth`, *Item Details* -> parent feature), recommend extending the existing feature instead of fragmenting `lib/features/`.

3. **Modular Widget Composition (Zero `_buildX()` Methods)**
   - **NEVER** write monolithic `build()` methods or in-file widget helper methods (`_buildHeader()`, `_buildRow()`, `_buildSection()`, `_buildList()`).
   - Every distinct visual section, composite `Row`, card, dialog section (header/form/actions), or list item **MUST** be extracted into its own dedicated `StatelessWidget` or `StatefulWidget` in a separate file under `views/widgets/` (or nested sub-folders like `header_widgets/`, `filter_widgets/`, `table_widgets/`, `dialogs/` for large views).
   - `[Name]View`: Contains **ONLY** `static const String routeName`, optional scoped `BlocProvider`, and `Scaffold` passing `body: [Name]ViewBody(...)`.
   - `[Name]ViewBody`: Acts purely as a clean coordinator/assembler of modular child widgets.
   - Extract non-trivial `BlocConsumer` / `BlocBuilder` blocks into dedicated widgets (e.g., `<Feature><Action>Consumer`).
   - Detailed examples and folder nesting rules: [ui_and_styling_rules.md](./references/ui_and_styling_rules.md).

4. **State Management, DI & Error Handling**
   - **State Management:** `flutter_bloc` (`Cubit` by default; `Bloc` when event-driven complexity justifies it) with `@immutable sealed class` states and `CustomBlocObserver`. Simple ephemeral UI-only state (tab index, password obscure toggle, animation state) may use `StatefulWidget`, `ValueNotifier`, or `StatefulBuilder`.
   - **Dependency Injection:** `get_it` (`final getIt = GetIt.instance;` in `lib/core/services/get_it_service.dart` via `setupGetit()`). Register Services, DataSources, Repos, UseCases (`registerLazySingleton`), and Cubits (`registerFactory`). Never use `get_it` as a state manager.
   - **Error Handling:** Use **`fpdart`** (`Either<Failure, T>`, `Left`, `Right`, `Unit`/`unit`) — **never `dartz`** (unmaintained). DataSources throw raw exceptions; `RepoImpl` catches exceptions, orchestrates Remote vs. Local DataSources, and returns `Either<Failure, Entity>`.

5. **Design System, Assets, Core Widgets & Navigation**
   - **Colors & Decorations:** Centralize in `lib/core/utils/app_colors.dart` (`AppColors`) and `app_decorations.dart` (`AppDecorations`).
   - **Typography:** Every UI `Text` must use centralized styles from `lib/core/utils/app_text_styles.dart` (`TextStyles` or `AppTextStyles`, consistent within the project) + `.copyWith(...)`. **Never** write inline `TextStyle(...)` or inline `fontFamily` inside widgets.
   - **Images & Assets:** Register all assets in `lib/core/utils/app_images.dart` (`Assets` class, generated via `flutter_assets` or maintained statically). Never hardcode asset string paths in widgets.
   - **Core Widgets First:** Always check `lib/core/widgets/` (`CustomButton`, `CustomTextFormField`, `CustomDropdownFormField`, `CustomCachedNetworkImage`, `CustomAppBar`) before using raw Material widgets (`ElevatedButton`, `TextButton`, `TextFormField`). Extend the core widget if a property is missing instead of bypassing it.
   - **Navigation:** Default to centralized `onGenerateRoute` (`lib/core/helper_functions/on_generate_route.dart`) with `static const String routeName` on every `View` (supporting optional `_routeRoles` RBAC guard). Never use inline `Navigator.push(MaterialPageRoute(...))`. Use `go_router` (`AppRouter`) only when web URL routing or complex deep linking is explicitly needed.

---

## Interactive Workflows

Choose the workflow matching the user's request. **In Workflows 1 and 2, ALWAYS complete the short Q&A before generating files.**

### Workflow 1: Empty Project Bootstrap (`lib/core/` + Foundation)

Use when starting a fresh Flutter project or setting up Clean Architecture on an empty workspace.

1. **Ask 5 concise scoping questions first** (in one compact prompt):
   - **Target Platforms:** Mobile (Android/iOS), Desktop (Windows/macOS/Linux), or Web?
   - **Backend & Local Storage:** REST API (`Dio`), Firebase, Supabase, or local SQLite (`sqflite`)? Plus local cache (`Hive` / `SharedPreferences`)?
   - **Navigation:** Standard `onGenerateRoute` + `routeName` (default) or `go_router`?
   - **Localization:** `intl_utils` (`S.of(context)`) or `flutter_localizations` + `context.l10n`?
   - **Design System / Figma:** Style class name (`TextStyles` vs `AppTextStyles`), primary font (e.g., `Cairo`, `Almarai`), and optionally **a Figma URL** to extract colors, typography, decorations, and icons/images automatically.
2. **If a Figma URL is provided**, run Workflow 3 first to extract real design tokens and assets.
3. **Generate the complete foundation** using templates in [core_templates.md](./references/core_templates.md):
   - `pubspec.yaml` dependencies (`flutter_bloc`, `get_it`, `fpdart`, `equatable`, `dio` / Firebase / `hive_flutter`, etc.)
   - `lib/core/errors/` (`failures.dart`, `exceptions.dart`)
   - `lib/core/use_cases/` (`use_case.dart`)
   - `lib/core/helper_functions/` (`on_generate_route.dart`, `custom_toast.dart`, `build_error_bar.dart`)
   - `lib/core/services/` (`get_it_service.dart`, `custom_bloc_observer.dart`, `shared_preference_singlton.dart`, plus API/DB service)
   - `lib/core/utils/` (`app_colors.dart`, `app_text_styles.dart`, `app_decorations.dart`, `app_images.dart`, `validator_class.dart`, `constants.dart`)
   - `lib/core/widgets/` (`custom_button.dart`, `custom_text_form_field.dart`, `custom_cached_network_image.dart`, `custom_app_bar.dart`)
   - `lib/main.dart` wired with `CustomBlocObserver`, `Prefes.init()`, `setupGetit()`, localization, theme, and `onGenerateRoute`.
   - Project `.agents/AGENTS.md` (using [project_rules_template.md](./references/project_rules_template.md)) so Antigravity auto-enforces all architecture, UI, and production rules in every future session.
   - Project `README.md` at the repo root documenting the architecture, layers, state management, DI, routing, and coding standards for team onboarding on GitHub.

### Workflow 2: Feature Discovery & Scaffolding (`lib/features/<name>/`)

Use when adding a new feature or extending an existing one.

1. **Check Feature Boundaries First:**
   - List `lib/features/`. Determine whether the request is truly a standalone feature or belongs inside an existing feature. If it belongs inside an existing feature, propose extending it and wait for confirmation.
2. **Run Brief Feature Q&A** (1 short turn):
   - **Purpose & Screens:** What views/dialogs are needed?
   - **Operations / Use Cases:** List expected operations (Strict Clean Architecture `use_cases/` is **ON by default**; confirm only if it's a pure UI feature to skip `domain/`).
   - **Data Sources:** Remote API/DB needed? Local caching/pagination/drafts needed (`LocalDataSource`)? Building UI-first before backend readiness (`MockDataSource` — see [production_best_practices.md](./references/production_best_practices.md))?
   - **Unit Tests:** Generate a `test/features/<name>/` skeleton (`mocktail` + `bloc_test`)?
3. **Generate Feature Files** using [feature_templates.md](./references/feature_templates.md) & [testing_templates.md](./references/testing_templates.md):
   - `domain/entities/`, `domain/repos/`, `domain/use_cases/`
   - `data/models/`, `data/data_sources/` (remote + optional local), `data/repos/`
   - `presentation/manager/<name>_cubit/` (`*_cubit.dart`, `*_state.dart`)
   - `presentation/views/` (`*_view.dart`) + `presentation/views/widgets/` (`*_view_body.dart`, consumer/builder widgets, modular sub-widgets)
   - Wire into `lib/core/services/get_it_service.dart` (`setupGetit()`) and `lib/core/helper_functions/on_generate_route.dart` (`routeName`).

### Workflow 3: Figma Design-Token & Asset Extraction

Use whenever a Figma URL is supplied for project theming or feature UI implementation.
- Follow [figma_token_extraction.md](./references/figma_token_extraction.md) using the `figma` MCP tools (`get_figma_data`, `download_figma_images`).
- Map extracted fills -> `AppColors`, text styles -> `TextStyles` / `AppTextStyles`, radii & shadows -> `AppDecorations`, and vector icons / raster images -> `assets/images/` + `app_images.dart`.

### Workflow 4: Ongoing Style Enforcement & Pre-Delivery Verification

Before completing **any** Flutter coding task:
- [ ] Every `View` only holds `routeName`, optional `BlocProvider`, and `Scaffold` with `[Name]ViewBody`.
- [ ] Zero `_buildX()` widget helper methods exist inside any file; all composite sections/rows/dialogs are separate widget files.
- [ ] Zero inline `TextStyle(...)` or inline `fontFamily` in UI widgets (all go through `app_text_styles.dart` + `.copyWith()`).
- [ ] Zero hardcoded `'assets/...'` strings in UI widgets (all go through `Assets.*` in `app_images.dart`).
- [ ] `CustomButton` / core widgets from `lib/core/widgets/` are used instead of raw `ElevatedButton` / `TextButton` / `TextFormField`.
- [ ] No direct `Navigator.push(MaterialPageRoute(...))`; uses `Navigator.pushNamed` + `onGenerateRoute`.
- [ ] Uses `fpdart` (`Either<Failure, T>`) in `domain/` and `data/` repos (never `dartz`).
- [ ] Follows [production_best_practices.md](./references/production_best_practices.md) when handling SVGs, image compression, background uploads, sharing, iOS keyboard toolbars, launcher/dynamic icons, feature tours, or security/timeouts.
- [ ] Follows [responsive_and_adaptive.md](./references/responsive_and_adaptive.md) (uses `MediaQuery.sizeOf(context)` — never `MediaQuery.of(context)`, `LayoutBuilder`/`AdaptiveLayout`, and overflow-safe layouts).
- [ ] Keep the project's `README.md` up to date (architecture, setup, and coding conventions) before pushing to GitHub so teammates can onboard smoothly.
- [ ] Run `flutter analyze` (or `dart analyze`) and any generated unit tests (`flutter test`) after edits and verify clean output.
