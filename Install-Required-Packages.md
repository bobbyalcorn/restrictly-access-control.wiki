Restrictly™ requires **Node.js, npm, Composer, and WP-CLI** along with PHP development tools to enforce strict code standards and ensure a fully validated, modern WordPress plugin development workflow.

This updated guide reflects your **current working environment**, the **correct WP-CLI installation method**, and the **modernized toolchain** used by Restrictly™.

---

## ⚙️ Global Installations (Server-Wide)

Install these **once per server** via SSH or WHM:

| Tool                          | Purpose                                           |
| ----------------------------- | ------------------------------------------------- |
| **Node.js + npm**             | JS linting, formatting, build tools               |
| **Composer**                  | PHP dependencies (PHPCS, WPCS, PHPStan, WP stubs) |
| **WP-CLI**                    | WordPress command-line tools & i18n extraction    |
| **PHPStan + WordPress stubs** | Strict static analysis                            |

---

## 🟩 1️⃣ Install Node.js (Recommended via WHM EasyApache 4)

If using WHM/cPanel, install **Node.js 20+** using EasyApache 4.
This ensures compatibility and avoids binary conflicts.

---

## 🧠 2️⃣ Manual Node.js Install (if WHM is not available)

```bash
yum install nodejs npm -y
```

Verify:

```bash
node -v && npm -v
```

Expected:

```
v20.x.x
11.x.x
```

---

## 🐘 3️⃣ Install Composer (Global)

```bash
curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
```

Verify:

```bash
composer --version
```

---

## 📦 4️⃣ Install PHP Development Dependencies (Inside `/restrictly/`)

After cloning or creating your Restrictly™ plugin directory:

```bash
composer install
```

If you need to install fresh dependencies:

```bash
composer require --dev \
    squizlabs/php_codesniffer \
    wp-coding-standards/wpcs \
    phpcompatibility/phpcompatibility-wp \
    phpstan/phpstan \
    php-stubs/wordpress-stubs
```

This installs:

* **PHPCS + WPCS**
* **PHPCompatibilityWP**
* **PHPStan**
* **WordPress function stubs**

---

## 💻 5️⃣ Install NPM Packages (JavaScript/CSS Tooling)

Inside `/restrictly/`:

```bash
npm install
```

Installs:

* ESLint
* JSHint
* Stylelint
* Prettier
* All JS/CSS validation + formatting tools

---

## 🧰 6️⃣ Install or Verify WP-CLI (Updated / Correct Method)

Check if installed:

```bash
wp --info
```

If WP-CLI is **not** installed globally, install it **locally for your user**, which works perfectly on shared hosting:

### 🔽 Download WP-CLI

```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
```

### 📦 Move it to `~/bin/wp` (User-Level Install)

```bash
mkdir -p ~/bin
mv wp-cli.phar ~/bin/wp
chmod +x ~/bin/wp
```

### 🔧 Add to PATH

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

### ✅ Verify

```bash
wp --info
```

Expected sample output:

```
OS: Linux
PHP binary: /opt/cpanel/ea-php82/root/usr/bin/php
PHP version: 8.2.x
WP-CLI version: 2.12.0
```

🔥 **Note:** The old `plugin check` WP-CLI package has been deprecated and removed. The correct way to run Plugin Check is via the official **Plugin Check GUI** inside WordPress.

---

## 🧪 7️⃣ Installing the Plugin Check Plugin (WP.org Review Tool)

WP-CLI plugin-check is deprecated.
The official review process now uses the **Plugin Check GUI**:

**Tools → Plugin Check → Select Restrictly → Run Checks**

This is the same tool WordPress.org reviewers use.

---

## ✅ Summary of Required Setup

| Command                                          | Purpose                          |
| ------------------------------------------------ | -------------------------------- |
| `composer install`                               | Install PHP dependencies         |
| `npm install`                                    | Install JS/CSS developer tooling |
| `npm run check`                                  | Full PHP/JS/CSS linting          |
| `composer phpstan -- --memory-limit=1G`          | PHPStan static analysis          |
| `npm run build`                                  | Build distribution files         |
| `wp i18n make-pot ./ ./languages/restrictly.pot` | Generate translation files       |

---

This updated installation guide ensures your Restrictly™ environment is **fully modern, standards-compliant, and aligned with current WordPress.org development requirements**. Let me know if you want a "Quick Install" version for contributors!