A clean, safe, professional, **bulletproof** release workflow for shipping new Restrictly™ versions to GitHub and (optionally) WordPress.org.

This workflow reflects your **modern QA pipeline**, **npx-based validation**, **automated build scripts**, and **GitHub-first release strategy**.

All paths now reference the correct plugin directory: **`restrictly-wp`**.

---

# 1️⃣ Update Version Numbers

Update version references in **all required files**:

* `restrictly-wp.php` — Plugin header version
* `readme.txt` — Stable tag + changelog for WP.org
* `README.md` — GitHub documentation
* `CHANGELOG.md` — New version entry
* `package.json` — JS tooling version

---

# 2️⃣ Update Changelog

Update version notes in:

* `CHANGELOG.md`
* `readme.txt` (if deploying to WP.org)
* `README.md`

Include:

* Enhancements
* Bug fixes
* Internal refactors
* New features
* Developer notes

---

# 3️⃣ Run Full QA Validation

Restrictly™ requires a **complete, automated validation sweep**.

Run inside `/restrictly-wp/`.

---

## 🔹 JS + CSS + PHP Linting

```bash
npm run check
```

Runs:

* ESLint
* JSHint
* Stylelint
* PHPCS (WordPress standards)

---

## 🔹 PHPStan (Static Analysis)

```bash
composer phpstan -- --memory-limit=1G
```

Confirms:

* No undefined methods
* No type errors
* No bad array access
* No unreachable logic

---

## 🔹 Full Combined Validation Suite

```bash
npm run validate-all
```

Executes:

* JS lint
* CSS lint
* PHPCS
* Composer validate
* Composer audit
* PHPStan MAX strictness

This is your **pre-release nuclear test**.

---

## 🔹 Translation Update (if text changed)

```bash
wp i18n make-pot restrictly-wp/ restrictly-wp/languages/restrictly.pot
```

---

# 4️⃣ Build & Package (Automated)

Your build scripts produce **clean, production-ready ZIPs**.

### Build Commands:

```bash
npm run build
npm run build:github
npm run build:repo
```

### Build Script Handles:

* Installing production Composer deps (`--no-dev`)
* Cleaning dev files
* Exporting clean build folder
* Preparing GitHub ZIP
* Preparing WP.org `trunk/` structure (if needed)

### Build QA Checklist:

* [ ] ZIP contains no dev files
* [ ] `/vendor` includes prod-only deps
* [ ] No logs or temporary files
* [ ] No source maps unless necessary
* [ ] Version numbers updated

---

# 5️⃣ Final Functional Verification

Before tagging the release, manually test:

* [ ] Plugin installs cleanly
* [ ] Settings page works
* [ ] Meta boxes save properly
* [ ] Quick edit visibility works
* [ ] Classic menu restrictions work
* [ ] FSE block restrictions work
* [ ] Query restriction logic works
* [ ] No PHP notices/warnings
* [ ] No JS console errors
* [ ] REST API responses correct

---

# 6️⃣ Create the Git Tag

### Commit changes:

```bash
git add .
git commit -m "Release vX.X.X – summary here"
```

### Tag the release:

```bash
git tag -a vX.X.X -m "Version X.X.X"
```

### Push tag:

```bash
git push origin main --tags
```

---

# 7️⃣ Publish GitHub Release

1. Go to: [https://github.com/bobbyalcorn/restrictly/releases](https://github.com/bobbyalcorn/restrictly/releases)
2. **Draft a new release**
3. Select tag `vX.X.X`
4. Upload the `restrictly-wp` production ZIP
5. Paste changelog notes
6. Publish

This becomes the **official downloadable version**.

---

# 8️⃣ Optional — Deploy to WordPress.org

Your build script generates a WP.org-ready folder.

### Check out SVN repo:

```bash
svn co https://plugins.svn.wordpress.org/restrictly/ svn-restrictly-wp
```

### Copy build output:

```bash
cd svn-restrictly
cp -r ../restrictly-wp-build/* trunk/
```

### Commit to WP.org:

```bash
svn ci -m "Release vX.X.X"
```

### Requirements:

* `/assets` contains only banners + screenshots
* `trunk/` contains **production-only** plugin files

---

# ✅ Release Complete

Your Restrictly™ release is now:

* ✔ Fully linted (JS/CSS/PHP)
* ✔ PHPStan clean
* ✔ WordPress-standards compliant
* ✔ Compatibility-validated (7.4–8.3)
* ✔ Built with automated scripts
* ✔ Tagged in Git
* ✔ Published to GitHub
* ✔ Optionally deployed to WordPress.org

🔥 **Restrictly™ — The Ultimate Access Control System.**