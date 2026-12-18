# Responsive & Adaptive Design Rules

Apply these rules across all mobile, tablet, and desktop Flutter layouts to prevent `RenderFlex overflow` errors and unnecessary widget rebuilds.

---

## 1. Strictly Use `MediaQuery.sizeOf(context)` (Never `MediaQuery.of(context)`)

- **Rule:** Always use granular `MediaQuery` accessors:
  - `MediaQuery.sizeOf(context)` instead of `MediaQuery.of(context).size`
  - `MediaQuery.paddingOf(context)` instead of `MediaQuery.of(context).padding`
  - `MediaQuery.viewInsetsOf(context)` instead of `MediaQuery.of(context).viewInsets`
- **Why:** `MediaQuery.of(context)` subscribes the widget to *every* `MediaQueryData` change (including keyboard animations and orientation/text-scale shifts), causing unnecessary full-tree rebuilds and performance drops.

---

## 2. Standard Breakpoints & `AdaptiveLayout`

Use `LayoutBuilder` (preferred for local parent constraints) or `MediaQuery.sizeOf(context).width` with consistent breakpoints:
- **Mobile:** `width < 600`
- **Tablet:** `600 <= width < 1024`
- **Desktop:** `width >= 1024`

For screens with distinct Mobile / Tablet / Desktop structures, use a reusable `AdaptiveLayout` widget in `lib/core/widgets/adaptive_layout.dart`:

```dart
import 'package:flutter/material.dart';

class AdaptiveLayout extends StatelessWidget {
  final WidgetBuilder mobileLayout;
  final WidgetBuilder? tabletLayout;
  final WidgetBuilder? desktopLayout;

  const AdaptiveLayout({
    super.key,
    required this.mobileLayout,
    this.tabletLayout,
    this.desktopLayout,
  });

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        if (constraints.maxWidth >= 1024 && desktopLayout != null) {
          return desktopLayout!(context);
        }
        if (constraints.maxWidth >= 600 && tabletLayout != null) {
          return tabletLayout!(context);
        }
        return mobileLayout(context);
      },
    );
  }
}
```

---

## 3. Overflow Prevention & Fluid Sizing

- **Never** hardcode large fixed widths or heights (e.g., `width: 400`, `height: 600`) on cards, dialogs, or containers.
- Inside `Row` / `Column`, wrap flexible text or expanding children with `Expanded` or `Flexible`, and use `maxLines` + `TextOverflow.ellipsis` where appropriate.
- Use `Wrap` instead of `Row` for chip groups, tags, or action buttons that may wrap on narrow screens.
- Use `FittedBox(fit: BoxFit.scaleDown)` for single-line KPI numbers or badges that must never clip.
- Wrap scrollable forms and long content in `SingleChildScrollView` / `CustomScrollView` + `SafeArea` so keyboards and small viewports never cause bottom overflow.
- **Constrained Width on Large Screens:** Wrap centered forms, auth views, and dialogs in `Center(child: ConstrainedBox(constraints: const BoxConstraints(maxWidth: 520), child: ...))` so they don't stretch awkwardly on tablets or desktop.
