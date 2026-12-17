# Production Best Practices & Package Rules

Apply these rules whenever a feature involves assets, uploads, sharing, forms, icons, onboarding tours, security, or UI-first development.

---

## 1. SVG & Vector Graphics (`flutter_svg` + `vector_graphics_compiler`)

- **Coloring:** Never use the deprecated `color` parameter on `SvgPicture.asset`. Always use:
  ```dart
  SvgPicture.asset(
    Assets.iconsHome,
    colorFilter: const ColorFilter.mode(AppColors.primaryColor, BlendMode.srcIn),
  )
  ```
- **Build-Time Pre-Compilation:** For production apps with many SVGs, configure `vector_graphics_compiler` in `pubspec.yaml` under `flutter: assets:`:
  ```yaml
  flutter:
    assets:
      - path: assets/icons/
        transformers:
          - package: vector_graphics_compiler
  ```
  Render pre-compiled assets using `VectorGraphic(loader: AssetBytesLoader(Assets.iconsHome))` from `package:vector_graphics/vector_graphics.dart`.
- **Designer & Debug Rules:**
  - Designers must export SVGs using **Presentation Attributes** (not inline/internal CSS).
  - Test new SVGs with the compiler early; if an SVG fails to render, check the debug console (failures may be silent on screen).

---

## 2. Image Compression Before Upload (`flutter_image_compress`)

- **Always compress** user-picked images before uploading:
  - Use `FlutterImageCompress.compressWithFile(...)` with `format: CompressFormat.webp` and `quality: 80` (never leave default `95`, and **never** use `quality: 100` with WebP on Android — it switches to lossless and bloats ~7x).
  - `minWidth` and `minHeight` bound the **shorter** side; calculate them proportionally so the **longer** side is capped around `1000px`.
  - **Fallback:** If WebP compression returns `null` or empty bytes, fall back to `CompressFormat.jpeg` (`quality: 80`) instead of uploading the raw original.
  - EXIF metadata (including GPS location) is stripped automatically.

---

## 3. Uploads & Background Transfers (`Dio` vs `background_downloader`)

- **Small Images / Normal Files (1–5 compressed images):** Use `Dio` Multipart (`FormData`) — fast, lightweight, no OS foreground notification overhead.
- **Large Files / Videos / Heavy Batches:** Use `background_downloader` so transfers survive backgrounding:
  - Call `FileDownloader().start()` in `main.dart` to recover completed background tasks.
  - Use `UploadTask` / `DownloadTask` + `ProgressNotifier`.
  - On **Android 14+**, enable `userInitiated` with a progress notification and required Manifest permissions to avoid the 9-minute OS cutoff (and avoid priority `< 5` without `userInitiated`, which drops the window to ~2 minutes).
  - Note: Force-closing the app from Recents can still terminate OS transfers.

---

## 4. Sharing (`share_plus`)

- Never use deprecated `Share.share(...)`. Always use **`SharePlus.instance.share(ShareParams(...))`**.
- When sharing images, wrap bytes with `XFile.fromData(bytes, mimeType: ..., name: ...)` and set `fileNameOverrides` so filenames aren't randomized.
- **Never** pass `uri` and `text` together in `ShareParams` (throws an error).
- On iOS, some apps (e.g., WhatsApp) may accept only the image or the text; if the link is most important, share `text` alone.
- Pass `sharePositionOrigin` (from the button's `RenderBox`) for iPad support, and inspect `ShareResult.status`.

---

## 5. iOS Keyboard Toolbar (`keyboard_actions` v5+)

- Wrap numeric/phone/decimal fields or multi-field forms with `KeyboardActions` (v5+ auto-discovers fields and provides Previous / Next / Done without manual `FocusNode` boilerplate).
- Keep `Scaffold.resizeToAvoidBottomInset` as default (`true`) — never `false`.
- Use `enabled: !kIsWeb && Platform.isIOS` if the toolbar is only needed on iOS, and style with `KeyboardActionsThemeData` to match `AppColors`.

---

## 6. App Icons (`launcher_icons`) & Seasonal Icons (`dynamic_app_icon`)

- **Static Generation:** Use `launcher_icons` (maintained fork of `flutter_launcher_icons`) in `dev_dependencies` with `launcher_icons.yaml` and `dart run launcher_icons` from a `1024x1024` PNG:
  - Configure Android Adaptive + Monochrome icons and iOS Dark / Tinted icons.
  - Set `remove_alpha_ios: true` if the source PNG has transparency.
  - For iOS Liquid Glass, verify in Xcode that assets are placed in `Runner`, not `RunnerTests`.
- **Dynamic / Seasonal Icons (`dynamic_app_icon`):**
  - Bundle alternate icons ahead of time (iOS Alternate App Icons in Xcode; Android `<activity-alias>` in `AndroidManifest.xml`).
  - Switch via `setAlternateIconName('name')` and reset with `null`.
  - **Never** hide the iOS system alert (private API -> App Store rejection).
  - Set `deferUntilBackground: true` on Android (prevents Xiaomi/Samsung from killing the app mid-use).
  - **Never** delete an `<activity-alias>` in future updates, and control seasonal switching via a **Remote Flag or user settings toggle** (never hardcoded dates).

---

## 7. Interactive Feature Tour (`showcaseview` v5+)

- Register in `initState` with `ShowcaseView.register(...)` and clean up with `unregister()` in `dispose()`.
- Wrap target widgets with `Showcase` (or `Showcase.withWidget` for custom tooltips) and trigger `startShowcase([...])` inside `WidgetsBinding.instance.addPostFrameCallback`.
- Enable `globalTooltipActions` (Next / Previous / Skip) and persist completion in `Prefes` inside `onFinish` so the tour only runs **once**.

---

## 8. Client-Side Security & Network Resilience (OWASP-Aligned)

- **Secure Storage:** Store auth tokens and sensitive data in `FlutterSecureStorage` — never `SharedPreferences`.
- **No Hardcoded Secrets:** Never commit API keys, private keys, or service-account JSONs in Dart code; use `--dart-define` or untracked `.env` files.
- **Safe Error Messages:** Never expose raw `e.toString()`, stack traces, or server internals to users in `ServerFailure`; show clean user-facing messages and log details only in `kDebugMode`.
- **Timeouts & Circuit-Breaker Mindset:** Always configure explicit `connectTimeout` and `receiveTimeout` on `Dio`. When an external service fails repeatedly, return a fast, graceful fallback (e.g., cash on delivery) instead of blocking the entire app.

---

## 9. UI-First Development via `MockDataSource`

- **Never** hardcode dummy lists inside UI widgets.
- When building UI before the backend is ready:
  1. Define the `Entity` and `Model` matching the expected API contract.
  2. Create `Mock<Feature>RemoteDataSource implements <Feature>RemoteDataSource` in `data/data_sources/` returning `Model`s after a short `Future.delayed` (to test `Loading` / `Skeletonizer` / `Error` states).
  3. Register the `Mock` in `get_it_service.dart`.
  4. When the backend is ready, swap **one line** in `get_it_service.dart` to `<Feature>RemoteDataSourceImpl` — zero changes to UI, Cubits, or UseCases.
