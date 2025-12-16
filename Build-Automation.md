*A fully automated, versioned, platform-specific build pipeline.*

Restrictly™ uses a **modular build system** that generates clean, production-ready packages for:

* Local testing
* GitHub releases
* WordPress.org deployment

Every build is reproducible, cleaned of dev files, and versioned automatically from the plugin header in **`restrictly-wp.php`**.

---

# 🧱 Build Overview

Restrictly ships with **three dedicated build scripts**, each targeting a different distribution channel:

| Script            | Purpose                                            | Output Folder                             | Output ZIP                           |
| ----------------- | -------------------------------------------------- | ----------------------------------------- | ------------------------------------ |
| `build.sh`        | Standard installable plugin build                  | `/dist/restrictly-wp/`                    | `restrictly-wp-<version>.zip`        |
| `build-github.sh` | GitHub release build (includes docs + screenshots) | `/dist/restrictly-wp-github/`             | `restrictly-wp-github-<version>.zip` |
| `build-repo.sh`   | WordPress.org repository build                     | `/dist/restrictly-wp-repo/{trunk,assets}` | *(No ZIP — SVN-ready folder)*        |

✔ Each script automatically extracts the version from:

```
restrictly-wp.php
```

✔ Cleans previous builds
✔ Removes dev/config/tooling artifacts
✔ Produces **perfect production bundles** for each platform

---

# 🧩 1) `build.sh` — Standard Installation Build

Creates a clean ZIP ready for local installation, staging sites, client sites, etc.

Uses `.distignore` + additional hard safety cleanup.

### Output

```
dist/restrictly-wp/
dist/restrictly-wp-<version>.zip
```

### Script (Excerpt)

```bash
#!/usr/bin/env bash
set -e

PLUGIN_SLUG="restrictly-wp"

# 🔍 Robust version extraction
VERSION=$(
  grep -m1 -E '^[[:space:]]*\*?[[:space:]]*Version:[[:space:]]*[0-9]+\.[0-9]+(\.[0-9]+)?' restrictly-wp.php \
  | sed -E 's/.*Version:[[:space:]]*([0-9]+(\.[0-9]+){1,2}).*/\1/'
)

# 🧩 Fallback: use Stable tag from readme.txt if header missing
if [ -z "$VERSION" ]; then
  VERSION=$(grep -m1 -E '^Stable tag:[[:space:]]*[0-9]+\.[0-9]+(\.[0-9]+)?' readme.txt \
    | sed -E 's/.*:[[:space:]]*([0-9]+(\.[0-9]+){1,2}).*/\1/')
fi

# 🛡️ Final safety net
: "${VERSION:=0.0.0-dev}"

BUILD_DIR="dist/${PLUGIN_SLUG}"
ZIP_NAME="${PLUGIN_SLUG}-${VERSION}.zip"

echo "🚀 Building clean package for ${PLUGIN_SLUG} v${VERSION}..."

# 🧹 Cleanup old build
rm -rf dist
mkdir -p "${BUILD_DIR}"

# 📦 Copy plugin files (excluding dev/config junk)
rsync -av ./ "${BUILD_DIR}" --exclude-from=.distignore --exclude "dist"

# 🧼 Extra cleanup just in case
rm -rf "${BUILD_DIR}/node_modules" \
       "${BUILD_DIR}/vendor" \
       "${BUILD_DIR}/branding" \
       "${BUILD_DIR}/.git" \
       "${BUILD_DIR}/.github" \
       "${BUILD_DIR}/.vscode" \
       "${BUILD_DIR}/.idea" \
       "${BUILD_DIR}/tests" \
       "${BUILD_DIR}/scripts" \
       "${BUILD_DIR}/dist" \
       "${BUILD_DIR}/phpcs*" \
       "${BUILD_DIR}/eslint*" \
       "${BUILD_DIR}/stylelint*" \
       "${BUILD_DIR}/webpack.config.js" \
       "${BUILD_DIR}/vite.config.js" \
       "${BUILD_DIR}/tailwind.config.js" \
       "${BUILD_DIR}/postcss.config.js" \
       "${BUILD_DIR}/tsconfig.json" \
       "${BUILD_DIR}/*.log" \
       "${BUILD_DIR}/*.phar" || true

# 🧹 Remove system artifacts
rm -f "${BUILD_DIR}/object_id" "${BUILD_DIR}/object_id," || true
rm -f "${BUILD_DIR}/Thumbs.db" "${BUILD_DIR}/.DS_Store" || true

# 🗜️ Create the ZIP file (versioned)
cd dist || exit
zip -rq "${ZIP_NAME}" "${PLUGIN_SLUG}"

echo "✅ Done! Created dist/${ZIP_NAME}"
echo "📦 Version: ${VERSION}"
echo "🧱 Clean plugin build generated successfully!"
```

### Script (Excerpt)

```bash
#!/usr/bin/env bash
set -e

PLUGIN_SLUG="restrictly-wp"

# 🔍 Robust version extraction from plugin header
VERSION=$(
  grep -m1 -E '^[[:space:]]*\*?[[:space:]]*Version:[[:space:]]*[0-9]+\.[0-9]+(\.[0-9]+)?' restrictly-wp.php \
  | sed -E 's/.*Version:[[:space:]]*([0-9]+(\.[0-9]+){1,2}).*/\1/'
)

# 🧩 Fallback: use Stable tag from readme.txt if header missing
if [ -z "$VERSION" ]; then
  VERSION=$(grep -m1 -E '^Stable tag:[[:space:]]*[0-9]+\.[0-9]+(\.[0-9]+)?' readme.txt \
    | sed -E 's/.*:[[:space:]]*([0-9]+(\.[0-9]+){1,2}).*/\1/')
fi

# 🛡️ Final safety net
: "${VERSION:=0.0.0-dev}"

BUILD_DIR="dist/${PLUGIN_SLUG}-github"
ZIP_NAME="${PLUGIN_SLUG}-github-${VERSION}.zip"

echo "🚀 Building GitHub release package for ${PLUGIN_SLUG} v${VERSION}..."

# 🧹 Cleanup old build
rm -rf dist
mkdir -p "${BUILD_DIR}"

# 📦 Copy plugin source (excluding dev cruft)
rsync -av ./ "${BUILD_DIR}" \
  --exclude "node_modules" \
  --exclude "vendor" \
  --exclude ".git" \
  --exclude ".github" \
  --exclude ".vscode" \
  --exclude ".idea" \
  --exclude "tests" \
  --exclude "dist" \
  --exclude "scripts" \
  --exclude "*.cache" \
  --exclude "*.log" \
  --exclude "*.phar"

# 🖼️ Include documentation and screenshots from branding/
mkdir -p "${BUILD_DIR}/branding"
cp -r branding/screenshot-*.png "${BUILD_DIR}/branding/" 2>/dev/null || true
cp -r README.md "${BUILD_DIR}/" 2>/dev/null || true
cp -r CHANGELOG.md "${BUILD_DIR}/" 2>/dev/null || true

# 🧼 Remove system artifacts
rm -f "${BUILD_DIR}/object_id" "${BUILD_DIR}/object_id," || true
rm -f "${BUILD_DIR}/Thumbs.db" "${BUILD_DIR}/.DS_Store" || true

# 🗜️ Create versioned ZIP (root files, no nested folder)
cd dist || exit
cd "${PLUGIN_SLUG}-github" || exit
zip -rq "../${ZIP_NAME}" ./*
cd ../..

echo "✅ Done! GitHub release package created: dist/${ZIP_NAME}"
echo "📦 Version: ${VERSION}"
echo "🧩 Includes README.md, CHANGELOG.md, and branding screenshots"
echo "🚀 Ideal for GitHub releases and development distribution"
```

---

# 🧩 3) `build-repo.sh` — WordPress.org Repository Build

Creates the official SVN structure required by WordPress.org:

```
dist/restrictly-wp-repo/
  ├── trunk/
  └── assets/
```

### What it does

* Builds `/trunk/` → production plugin code
* Builds `/assets/` → banner, icon, screenshots
* Strips dev files, composer configs, node configs, docs, tooling
* No ZIP — because SVN deploys folders, not archives

### Script (Excerpt)

```bash
#!/usr/bin/env bash
set -e

# GitHub/plugin folder slug
PLUGIN_SLUG="restrictly-wp"

# Extract version from main plugin file
VERSION=$(
  grep -m1 -E '^[[:space:]]*\*?[[:space:]]*Version:[[:space:]]*[0-9]+\.[0-9]+(\.[0-9]+)?' restrictly-wp.php \
  | sed -E 's/.*Version:[[:space:]]*([0-9]+(\.[0-9]+){1,2}).*/\1/'
)

# Fallback: Stable tag in readme.txt
if [ -z "$VERSION" ]; then
  VERSION=$(grep -m1 -E '^Stable tag:[[:space:]]*[0-9]+\.[0-9]+(\.[0-9]+)?' readme.txt \
    | sed -E 's/.*:[[:space:]]*([0-9]+(\.[0-9]+){1,2}).*/\1/')
fi

# Safety net
: "${VERSION:=0.0.0-dev}"

BUILD_DIR="dist/${PLUGIN_SLUG}-repo"
TRUNK_DIR="${BUILD_DIR}/trunk"
ASSETS_DIR="${BUILD_DIR}/assets"

echo "Building WordPress.org repository package for ${PLUGIN_SLUG} v${VERSION}..."

# Reset build folder
rm -rf dist
mkdir -p "${TRUNK_DIR}"
mkdir -p "${ASSETS_DIR}"

# Copy plugin files into trunk/
rsync -av ./ "${TRUNK_DIR}" \
  --exclude "vendor/*" \
  --exclude "node_modules" \
  --exclude "vendor" \
  --exclude ".git" \
  --exclude ".github" \
  --exclude ".vscode" \
  --exclude ".idea" \
  --exclude "tests" \
  --exclude "dist" \
  --exclude "scripts" \
  --exclude "npm" \
  --exclude "branding" \
  --exclude "build*.sh" \
  --exclude "composer.*" \
  --exclude "package*.json" \
  --exclude "phpcs*" \
  --exclude "phpstan*" \
  --exclude "eslint*" \
  --exclude ".eslintrc*" \
  --exclude "stylelint*" \
  --exclude ".stylelint*" \
  --exclude ".jshintrc" \
  --exclude ".prettier*" \
  --exclude "webpack.config.js" \
  --exclude "vite.config.js" \
  --exclude "tailwind.config.js" \
  --exclude "postcss.config.js" \
  --exclude "tsconfig.json" \
  --exclude "*.md" \
  --exclude ".gitattributes" \
  --exclude ".gitignore" \
  --exclude ".distignore" \
  --exclude "*.log" \
  --exclude "*.phar" \
  --exclude "TESTING.md"

# Copy branding assets to /assets (required by WordPress.org)
cp -r branding/banner-*.png "${ASSETS_DIR}/" 2>/dev/null || true
cp -r branding/icon-*.png "${ASSETS_DIR}/" 2>/dev/null || true
cp -r branding/icon.svg "${ASSETS_DIR}/" 2>/dev/null || true
cp -r branding/screenshot-*.png "${ASSETS_DIR}/" 2>/dev/null || true

# Clean OS artifacts
rm -f "${TRUNK_DIR}/object_id" "${TRUNK_DIR}/object_id," || true
rm -f "${TRUNK_DIR}/Thumbs.db" "${TRUNK_DIR}/.DS_Store" || true

echo "Done. Repo package ready at dist/${PLUGIN_SLUG}-repo/"
echo "Version: ${VERSION}"
echo "trunk/: production plugin"
echo "assets/: icons, banners, screenshots"
echo "Ready for WordPress.org SVN deployment."
```

---

# 🗂️ Output Structure

```
dist/
├── restrictly-wp/
│   ├── assets/
│   ├── includes/
│   ├── languages/
│   ├── readme.txt
│   ├── restrictly-wp.php
│   └── uninstall.php
│
├── restrictly-wp-0.1.0.zip
│
├── restrictly-wp-github/
├── restrictly-wp-github-0.1.0.zip
│
└── restrictly-wp-repo/
    ├── trunk/
    └── assets/
```

---

# 🚀 Running Builds

| Command                | Description                        |
| ---------------------- | ---------------------------------- |
| `npm run build`        | Standard plugin build              |
| `npm run build:github` | GitHub release build               |
| `npm run build:repo`   | WordPress.org repo build           |
| `npm run build:all`    | Runs all three builds sequentially |

---

# 🧠 Why This Build System Is Elite

* 🔁 **Reproducible builds**
* 🧹 **Fully cleaned production ZIPs**
* 💾 **Versioned from plugin header**
* 🚀 **Instant GitHub + WP.org compatibility**
* ♻️ **Zero manual cleanup needed**

Restrictly™ delivers **enterprise-grade, professional, automated builds** every single time.
