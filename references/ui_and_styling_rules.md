# UI Composition, Styling, Core Widgets & Navigation Rules

---

## 1. Strict Modular Widget Composition (Zero `_buildX()` Methods)

### What is FORBIDDEN
Never define private widget-building helper methods inside a `View`, `ViewBody`, `Dialog`, or `Widget` class:
- `_buildHeader()`
- `_buildBody()`
- `_buildKpiSection()`
- `_buildFormFields()`
- `_buildActionButtons()`
- `_buildListItem(...)`

### What is REQUIRED
Every distinct visual section, composite `Row`, card, dialog part, or list item **must** be its own `StatelessWidget` or `StatefulWidget` in its own file under `views/widgets/`.

```dart
// ✅ GOOD: View file — ONLY routeName, BlocProvider (if scoped), and Scaffold
class OrdersView extends StatelessWidget {
  static const String routeName = '/orders';
  const OrdersView({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => getIt<OrdersCubit>()..fetchOrders(),
      child: Scaffold(
        appBar: CustomAppBar(title: S.of(context).ordersTitle),
        body: const SafeArea(child: OrdersViewBody()),
      ),
    );
  }
}

// ✅ GOOD: ViewBody — clean coordinator/assembler ONLY
class OrdersViewBody extends StatelessWidget {
  const OrdersViewBody({super.key});

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.symmetric(horizontal: 16),
      child: Column(
        children: [
          OrdersFilterBar(),
          SizedBox(height: 16),
          Expanded(child: OrdersListBlocBuilder()),
        ],
      ),
    );
  }
}
```

### Nested Widget Sub-Folders for Complex Screens & Desktop Apps
When a view or dialog has many modular parts (e.g., dashboards, tables, multi-section dialogs), organize `views/widgets/` into clear sub-folders instead of a flat list of 30 files:

```text
views/widgets/
├── <feature>_view_body.dart
├── header_widgets/
│   ├── <feature>_header_bar.dart
│   └── <feature>_header_actions.dart
├── filter_widgets/
│   ├── <feature>_filter_bar.dart
│   └── <feature>_status_chips.dart
├── kpi_widgets/
│   └── <feature>_kpi_section.dart
├── table_widgets/        # Or list_widgets/
│   ├── <feature>_list_view.dart
│   └── <feature>_list_item.dart
└── dialogs/
    └── add_<item>_dialog_widgets/
        ├── add_<item>_dialog.dart
        ├── add_<item>_header.dart
        ├── add_<item>_form.dart
        └── add_<item>_actions.dart
```

---

## 2. `BlocConsumer` / `BlocBuilder` Extraction Pattern

Do not bury large `BlocConsumer` or `BlocBuilder` trees inside `ViewBody` alongside layout boilerplate. Extract them into dedicated consumer/builder widgets:
- `<Feature><Action>Consumer` (for mutations/forms with loading states + toast/navigation listeners)
- `<Feature><List>BlocBuilder` (for loading/skeletonizer, error widget, empty state, and data list)

Use `ModalRoute.of(context)?.isCurrent == true` inside listeners when multiple screens might listen to a shared Cubit so background routes do not react unexpectedly.

---

## 3. Centralized Design Tokens & Typography

### Colors (`lib/core/utils/app_colors.dart`)
- Define all brand, neutral, background, border, and semantic colors as `static const Color` inside `abstract class AppColors`.
- Never scatter raw `Color(0xFF...)` literals inside feature widgets.

### Text Styles (`lib/core/utils/app_text_styles.dart`)
- Standardize on one class name per project: `abstract class TextStyles` (or `abstract class AppTextStyles`).
- **Rule:** Every `Text` widget **must** reference `TextStyles.<token>` (with `.copyWith(color: ...)` when customizing color or height).
- **Forbidden:** Inline `TextStyle(fontSize: 16, fontWeight: FontWeight.bold, fontFamily: 'Cairo')` inside UI widgets. If a scale token is missing, add it to `app_text_styles.dart` first.
- Set `fontFamily` once in `ThemeData` inside `main.dart` (except when mixing a dedicated numeric/tabular font like `Inter` alongside Arabic `Almarai` on desktop dashboards).

### Decorations (`lib/core/utils/app_decorations.dart`)
- Centralize repeated card decorations, input containers, status badges, and radius constants inside `abstract class AppDecorations`.

---

## 4. Images & Assets (`lib/core/utils/app_images.dart`)

- Never hardcode `'assets/images/logo.png'` inside UI code.
- Use `class Assets` in `lib/core/utils/app_images.dart` (compatible with `flutter_assets` codegen in `pubspec.yaml` or manually maintained constants).
- Always reference `Assets.imagesLogo`, `Assets.animationEmptyBox`, etc.

---

## 5. Core Widgets Reuse Policy (`lib/core/widgets/`)

Before writing any standard Flutter input or button (`ElevatedButton`, `TextButton`, `OutlinedButton`, `TextFormField`, `DropdownButtonFormField`, `Image.network`):
1. Check `lib/core/widgets/`.
2. Use `CustomButton`, `CustomTextFormField`, `CustomDropdownFormField`, `CustomCachedNetworkImage`, `CustomAppBar`, etc.
3. If the core widget lacks a parameter you need (e.g., `borderRadius`, `height`, `variant`, `prefixIcon`), **enhance the core widget with an optional parameter** rather than bypassing it with a raw Flutter widget.

---

## 6. Navigation Rules (`onGenerateRoute` Default)

1. Every screen declares its route constant inside the View class itself:
   ```dart
   static const String routeName = '/feature-name';
   ```
2. Register every route in `lib/core/helper_functions/on_generate_route.dart`.
3. Navigate via `Navigator.pushNamed(context, MyView.routeName, arguments: ...)` or `pushReplacementNamed` / `pushNamedAndRemoveUntil`.
4. **Never** call `Navigator.push(context, MaterialPageRoute(...))`.
5. For multi-role apps (Admin / Teacher / Parent / Driver), protect routes in `on_generate_route.dart` using a centralized `_routeRoles` map and `_guarded(...)` helper returning `UnauthorizedView` when unauthorized.
6. Only switch to `go_router` (`AppRouter`) when the app specifically targets Web URLs or complex deep-linking requirements.

---

## 7. Localization

- **Mobile / Standard (`intl_utils`):** Define keys in `lib/l10n/intl_ar.arb` and `lib/l10n/intl_en.arb`, and access strings via `S.of(context).someKey`.
- **Flutter `gen-l10n` (`l10n.yaml`):** Define an extension `extension LocalizationExt on BuildContext { AppLocalizations get l10n => AppLocalizations.of(this)!; }` in `lib/core/localization/l10n_extension.dart` and access via `context.l10n.someKey`.
- Never hardcode user-facing UI strings directly in widgets when localization is enabled.
