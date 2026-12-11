# Figma Design-Token & Asset Extraction Workflow

Use this workflow whenever the user provides a Figma URL during **Project Bootstrap (`Workflow 1`)** or **Feature Scaffolding (`Workflow 2`)**.

---

## 1. Parse the Figma URL

Extract `fileKey` and optional `nodeId` from the URL:
- `https://www.figma.com/design/<fileKey>/<title>?node-id=12-345`
- `https://www.figma.com/file/<fileKey>/<title>?node-id=12:345`

Normalize `node-id` hyphens (`12-345`) to colons (`12:345`) when passing `nodeId` to Figma MCP tools.

---

## 2. Inspect Design Data (`get_figma_data`)

Call the `figma` MCP tool `get_figma_data`:
- Pass `fileKey` and `nodeId` (if present in the URL; omit `depth` unless traversing a massive file).
- Inspect the returned node tree, styles, fills, typography, corner radii, and effects.

---

## 3. Map Extracted Tokens to Our Core Files

### A. Colors -> `lib/core/utils/app_colors.dart`
Group extracted fills and color variables cleanly inside `abstract class AppColors`:
- Primary / Secondary / Tertiary brand colors (+ light/dark variants if present)
- Backgrounds & Surfaces (`bgLight`, `cardWhite`, `surfaceSubtle`)
- Borders (`borderSubtle`, `borderMedium`)
- Text hierarchy (`textPrimary`, `textSecondary`, `textMuted`)
- Semantic status colors (`success`, `warning`, `error`, `info` + soft background tints)

### B. Typography -> `lib/core/utils/app_text_styles.dart`
Extract unique `(fontFamily, fontWeight, fontSize)` combinations and map them to centralized constants inside `abstract class TextStyles` (or `AppTextStyles`):
- Naming convention: `<weight><size>` (e.g., `bold24`, `semiBold16`, `medium15`, `regular14`) or semantic names (`heading1`, `bodyRegular`, `caption`).
- Set the dominant `fontFamily` once in `ThemeData` inside `main.dart`, and omit redundant `fontFamily` from individual `TextStyle` constants unless mixing a second font (e.g., `Inter` for tabular numbers).

### C. Radii, Borders & Shadows -> `lib/core/utils/app_decorations.dart`
Extract repeated corner radii (`radiusSm`, `radiusMd`, `radiusLg`), border strokes, and drop shadows into `AppDecorations.cardDecoration(...)`, `badgeDecoration(...)`, or `inputContainerDecoration(...)`.

---

## 4. Download Icons & Images (`download_figma_images`)

1. Identify vector icons (export as `.svg` — leave `imageRef` blank) and raster illustrations/photos (export as `.png` with `imageRef` and `pngScale: 2`, or `.gif` with `gifRef`).
2. Use clean `snake_case` filenames (e.g., `home_icon.svg`, `hero_banner.png`).
3. Call `download_figma_images` with `fileKey`, `localPath: "assets/images"`, and the `nodes` list.
4. **Verify File Location:** Check whether `download_figma_images` wrote into `<project_root>/assets/images/` or relative to the Figma MCP server's base directory (`C:\Users\1\AppData\Local\Programs\antigravity\assets\images\`). If saved outside the workspace, copy/move the files into `<project_root>/assets/images/`.
5. **Update `pubspec.yaml` & `lib/core/utils/app_images.dart`:**
   - Ensure `assets/images/` is listed under `flutter: assets:`.
   - Register every downloaded asset as a `static const String` in `class Assets` (`lib/core/utils/app_images.dart`) or regenerate with `flutter_assets` if configured.
   - Reference assets in UI strictly via `Assets.<name>` — never raw string paths.
