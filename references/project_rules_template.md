# Project `.agents/rules/` Bootstrap Template

When bootstrapping a new Flutter project (`Workflow 1`), generate `.agents/AGENTS.md` (and optionally split into `.agents/rules/*.md` if large) at the new project's root so Antigravity automatically enforces these rules in every future conversation.

```markdown
# Project Engineering & Coding Style Rules

## Architecture & State Management
- Follow Feature-First Strict Clean Architecture under `lib/features/<feature>/`:
  - `domain/` (`entities/`, `repos/`, `use_cases/`)
  - `data/` (`models/`, `data_sources/`, `repos/`)
  - `presentation/` (`manager/<name>_cubit/`, `views/`, `views/widgets/`)
- Use `fpdart` (`Either<Failure, T>`) for repository and use-case return types — never `dartz`.
- Use `Cubit` (or `Bloc`) for async/business state management, and `get_it` (`setupGetit()`) strictly for Dependency Injection.
- For UI-first development before backend readiness, use `Mock<Feature>RemoteDataSource` in `data/data_sources/` and swap in `get_it_service.dart` — never hardcode dummy data in UI widgets.

## Modular UI & Styling
- NEVER write `_buildX()` helper methods inside widgets; extract every distinct section, row, card, or dialog part into its own `StatelessWidget`/`StatefulWidget` file under `views/widgets/`.
- `[Name]View` holds only `routeName`, optional `BlocProvider`, and `Scaffold` with `[Name]ViewBody`.
- Always use centralized styles from `lib/core/utils/app_text_styles.dart` + `.copyWith(...)` — never inline `TextStyle(...)` or `fontFamily`.
- Always use `AppColors`, `AppDecorations`, `Assets` (`app_images.dart`), and core widgets from `lib/core/widgets/` (`CustomButton`, `CustomTextFormField`, etc.).
- Navigate via `Navigator.pushNamed` + centralized `onGenerateRoute` (or `AppRouter` if `go_router` was chosen).

## Production & Package Standards
- SVG: Use `colorFilter: ColorFilter.mode(..., BlendMode.srcIn)` (never deprecated `color`), export with Presentation Attributes, and prefer `vector_graphics_compiler` for build-time compilation.
- Images: Compress before upload with `flutter_image_compress` (`CompressFormat.webp`, `quality: 80`, proportional sizing ~1000px max side, JPEG fallback; never `quality: 100` WebP on Android).
- Uploads: `Dio` Multipart for small images; `background_downloader` (`FileDownloader().start()` + `userInitiated` on Android 14+) for large files/videos.
- Sharing: `SharePlus.instance.share(ShareParams(...))` (never deprecated `Share.share`).
- Security: `FlutterSecureStorage` for tokens, HTTPS only, no hardcoded secrets, safe user-facing `Failure` messages, and explicit `Dio` timeouts.
```
