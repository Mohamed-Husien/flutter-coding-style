# Flutter Coding Style & Clean Architecture Skill

Unified Antigravity skill for **Feature-First Strict Clean Architecture**, interactive project & feature scaffolding, Figma design-token extraction, and modular UI composition in Flutter.

Synthesized from production mobile and desktop Flutter projects (`clean_arche_bookly_app`, `alam_belqalam`, `Amad`, `Desktop_System`).

---

## Key Capabilities

1. **Interactive Empty Project Bootstrap (`lib/core/` + `main.dart` + `.agents/AGENTS.md`)**
   - Asks targeted setup questions (platforms, backend/local DB, routing, localization, design tokens / Figma link) before writing code.
   - Scaffolds `core/errors/`, `core/use_cases/`, `core/services/`, `core/helper_functions/`, `core/utils/`, and `core/widgets/`.
2. **Smart Feature Placement & Strict Clean Architecture Scaffolding**
   - Checks `lib/features/` first to advise whether a request belongs inside an existing feature or warrants a new feature folder.
   - Defaults to Strict Clean Architecture (`domain/{entities,repos,use_cases}`, `data/{data_sources,models,repos}`, `presentation/{manager,views/widgets}`) with conscious opt-out for pure UI/static screens.
3. **Figma Design-Token & Asset Extraction**
   - Uses Figma MCP (`get_figma_data`, `download_figma_images`) to extract colors (`AppColors`), typography (`TextStyles`), decorations (`AppDecorations`), and SVG/PNG assets (`assets/images/` + `app_images.dart`).
4. **Always-On Coding Style Guardrails**
   - **Zero `_buildX()` methods** inside widgets; every distinct UI component lives in its own `StatelessWidget` / `StatefulWidget` file.
   - **`View` = `Scaffold` + `routeName` + optional `BlocProvider`**; **`ViewBody` = pure coordinator**.
   - **`fpdart`** (`Either<Failure, T>`) for functional error handling (replacing deprecated/unmaintained `dartz`).
   - **`Cubit` / `Bloc`** for state management + **`get_it`** for dependency injection.
   - **`onGenerateRoute`** centralized routing (with optional RBAC guard; `go_router` when web/deep linking requires it).
   - **Unit Test Templates** (`mocktail` + `bloc_test`) for UseCases, Repositories (Remote + Local DataSources), and Cubits.
5. **Production & Package Guardrails**
   - Build-time SVG compilation (`vector_graphics_compiler` + `colorFilter`), WebP image compression (`flutter_image_compress`), background transfers (`background_downloader`), `share_plus`, `keyboard_actions` v5+, `launcher_icons` / `dynamic_app_icon`, `showcaseview` v5+, OWASP-aligned client security, and UI-first `MockDataSource`.
   - Auto-generates `.agents/AGENTS.md` in new projects so rules stay active automatically.

---

## Structure

```text
flutter-coding-style/
├── SKILL.md
├── README.md
└── references/
    ├── architecture_and_layers.md
    ├── core_templates.md
    ├── feature_templates.md
    ├── figma_token_extraction.md
    ├── production_best_practices.md
    ├── project_rules_template.md
    ├── responsive_and_adaptive.md
    ├── testing_templates.md
    └── ui_and_styling_rules.md
```

---

## Installation (Antigravity)

Clone directly into your global Antigravity skills directory:

```bash
git clone https://github.com/Mohamed-Husien/flutter-coding-style.git ~/.gemini/antigravity/skills/flutter-coding-style
```

On Windows PowerShell:

```powershell
git clone https://github.com/Mohamed-Husien/flutter-coding-style.git "$env:USERPROFILE\.gemini\antigravity\skills\flutter-coding-style"
```
