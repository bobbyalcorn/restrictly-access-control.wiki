Restrictly™ enforces **strict, modern code quality standards** across PHP, JavaScript, and CSS using a complete automated validation pipeline. This ensures code that is **secure, maintainable, WordPress‑compliant, and professional‑grade**.

Before running validation, install dependencies:

```bash
composer install && npm install
```

---

# 🔍 **1️⃣ Full Linting (JS + CSS + PHP)**

Run this from inside the `/restrictly-wp/` directory:

```bash
npm run check
```

### ✔ What this performs

* **ESLint** (JavaScript)
* **JSHint** (JavaScript)
* **Stylelint** (CSS)
* **PHPCS** (PHP WordPress Coding Standards)

If output is long:

```bash
npm run check | less
```

---

# 🧠 **2️⃣ Deep PHP Static Analysis (PHPStan)**

Run:

```bash
composer phpstan -- --memory-limit=1G
```

### ✔ What this performs

* Scans all PHP using **MAX strictness**
* Uses WordPress stubs for accurate type analysis
* Detects:

  * Invalid types
  * Undefined properties
  * Bad return values
  * Improper array access

If you see:

```
[OK] No errors
```

Your PHP logic is fully clean.

---

# 🧼 **3️⃣ Auto-Fix PHP Coding Standard Issues**

Run:

```bash
npm run fix
```

### ✔ What this performs

* Executes **PHPCBF**
* Automatically fixes:

  * Spacing
  * Tabs/indentation
  * Simple PHPCS violations

Re-run:

```bash
npm run check
```

---

# ⚡ **4️⃣ Manual Tools (Optional)**

### Run PHPCS manually:

```bash
vendor/bin/phpcs --standard=phpcs.xml.dist
```

### Auto-fix with PHPCBF:

```bash
vendor/bin/phpcbf --standard=phpcs.xml.dist
```

### Run PHPStan directly:

```bash
vendor/bin/phpstan analyse . --level=max --memory-limit=1G
```

---

# 🎨 **5️⃣ JavaScript & CSS Validation**

### Run all linters:

```bash
npm run lint
```

### JS only:

```bash
npm run lint:js
```

### CSS only:

```bash
npm run lint:css
```

### Auto-format (Prettier):

```bash
npm run format
```

### Check formatting (no changes):

```bash
npm run format:check
```

---

# 🔥 **6️⃣ Validate EVERYTHING (Pre‑Release Command)**

Use the combined suite:

```bash
npm run validate-all
```

### ✔ This runs:

* ESLint
* JSHint
* Stylelint
* PHPCS
* Composer Validate
* Composer Audit
* PHPStan (MAX strictness)

This is your **nuclear pre‑commit / pre‑release test**.

---

# 🧰 **7️⃣ Tools Used by Restrictly™**

| Category | Tools                                            | Purpose                                        |
| -------- | ------------------------------------------------ | ---------------------------------------------- |
| **PHP**  | PHPCS, PHPCBF, WPCS, PHPCompatibilityWP, PHPStan | Coding standards, auto-fixing, static analysis |
| **JS**   | ESLint, JSHint, Prettier                         | Linting + formatting                           |
| **CSS**  | Stylelint, Prettier                              | Linting + formatting                           |

All tools are configured via:

* `.eslintrc`
* `.jshintrc`
* `.prettierrc`
* `.stylelintrc.json`
* `phpstan.neon`
* `phpcs.xml.dist`

---

# 🌐 **8️⃣ Internationalization (i18n)**

Regenerate the translation file:

```bash
wp i18n make-pot ./ ./languages/restrictly.pot
```

This extracts all translatable strings.

---

# 🧾 **Summary of Validation Commands**

| Command                | Purpose                        |
| ---------------------- | ------------------------------ |
| `npm run check`        | Full lint: JS, CSS, PHP        |
| `composer phpstan`     | MAX‑strict PHPStan analysis    |
| `npm run fix`          | Auto-fix PHP code style issues |
| `npm run format`       | Format JS/CSS                  |
| `npm run validate-all` | Run everything at once         |
| `wp i18n make-pot`     | Update translation file        |

---

Restrictly™ maintains **elite, professional-grade code quality** through a unified validation pipeline used in modern engineering standards and fully aligned with WordPress.org review expectations.
