A fully modern, accurate guide for preparing a complete Restrictly™ development environment — including PHPCS, PHPStan, JS/CSS tooling, build scripts, WP-CLI, and all required configuration files.

This guide matches the **current Restrictly Free v1.0 toolchain**, including the updated `npx`-driven scripts for maximum compatibility on cPanel/WHM and all dev machines.

---

# 🟩 1️⃣ Install PHP Dependencies (Local, Project-Level)

Restrictly uses **local Composer dependencies**.
Run inside your `/restrictly/` plugin directory:

```bash
composer install
```

If installing fresh:

```bash
composer require --dev \
    squizlabs/php_codesniffer \
    wp-coding-standards/wpcs \
    phpcompatibility/phpcompatibility-wp \
    phpstan/phpstan \
    php-stubs/wordpress-stubs
```

This installs:

* ✅ PHPCS + WPCS (WordPress standards)
* ✅ PHPCompatibilityWP (PHP 7.4–8.3)
* ✅ PHPStan (MAX strictness)
* ✅ WP Function Stubs for analysis

👉 **No global PHPCS required anymore. Everything is local.**

---

# 🧰 2️⃣ PHPCS Configuration (`phpcs.xml.dist`)

Restrictly includes a full ruleset:

```xml
<?xml version="1.0"?>
<ruleset name="Restrictly Coding Standards">
	<description>
		Restrictly™ plugin coding standards — modern WordPress + PHPCompatibility.
	</description>

	<!-- === Target === -->
	<file>./</file>

	<!-- === Exclusions === -->
	<exclude-pattern>vendor/*</exclude-pattern>
	<exclude-pattern>node_modules/*</exclude-pattern>
	<exclude-pattern>wp-cli.phar</exclude-pattern>
	<exclude-pattern>*.js</exclude-pattern>
	<exclude-pattern>assets/js/*</exclude-pattern>
	<exclude-pattern>*.css</exclude-pattern>
	<exclude-pattern>assets/css/*</exclude-pattern>

	<!-- === PHP Compatibility === -->
	<config name="testVersion" value="7.4-8.3" />

	<!-- === Rulesets === -->
	<rule ref="WordPress-Core">
		<exclude name="WordPress.Files.FileName" />
	</rule>

	<rule ref="WordPress-Docs">
		<exclude name="WordPress.Files.FileName" />
	</rule>

	<rule ref="WordPress-Extra">
		<exclude name="WordPress.Files.FileName" />
	</rule>

	<rule ref="PHPCompatibilityWP" />
</ruleset>
```

---

# 🧠 3️⃣ PHPStan Configuration (`phpstan.neon`)

Restrictly uses MAX strictness + WP stubs:

```yaml
parameters:
	bootstrapFiles:
		- vendor/php-stubs/wordpress-stubs/wordpress-stubs.php

	level: 6
	treatPhpDocTypesAsCertain: false
	reportUnmatchedIgnoredErrors: false

	tmpDir: /home/restrictlypro/.phpstan/cache

	paths:
		- src
		- restrictly-wp.php
		- uninstall.php

	excludePaths:
		- vendor/*
		- node_modules/*
		- languages/*

	ignoreErrors:
		# Generic WordPress dynamic behavior.
		- '#Call to function add_action\(\) not found#'
		- '#Call to function add_filter\(\) not found#'
		- '#Call to function do_action\(\) not found#'
		- '#Call to function apply_filters\(\) not found#'
		- '#Call to function esc_.* not found#'
		- '#Call to function __\(\) not found#'
		- '#Call to function _e\(\) not found#'
		- '#Call to function get_option#'
		- '#Call to function get_post_meta#'
		- '#WP_REST_Request but does not specify its types#'
```

Run PHPStan:

```bash
composer phpstan -- --memory-limit=1G
```

---

# 🎨 4️⃣ Install JavaScript & CSS Tooling

Inside the plugin root:

```bash
npm install
```

Installs:

* ESLint
* JSHint
* Prettier
* Stylelint
* WordPress Stylelint config

---

# ⚙️ 5️⃣ JS/CSS Linting Config Files

### `.eslintrc`

```json
{
  "extends": ["eslint:recommended"],
  "env": { "browser": true, "es6": true },
  "rules": {
    "no-unused-vars": "warn",
    "no-console": "warn",
    "indent": ["error", "tab"],
    "quotes": ["error", "single"],
    "semi": ["error", "always"]
  }
}
```

### `.jshintrc`

```json
{ "esversion": 6 }
```

### `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "printWidth": 100,
  "trailingComma": "es5",
  "bracketSpacing": true
}
```

### `.stylelintrc.json`

```json
{
  "extends": ["@wordpress/stylelint-config", "stylelint-config-standard"],
  "rules": {
    "color-no-invalid-hex": true,
    "max-nesting-depth": 3,
    "selector-max-id": 0,
    "block-no-empty": true,
    "declaration-block-no-duplicate-properties": true
  }
}
```

---

# 🧰 6️⃣ Updated `package.json` (npx-based, current pipeline)

```json
{
	"name": "restrictly",
	"version": "1.0.0",
	"description": "Restrictly™ — The Ultimate Access Control System for WordPress.",
	"scripts": {
		"lint": "npm run lint:js && npm run lint:css",
		"lint:js": "node ./node_modules/eslint/bin/eslint.js assets/js/ && node ./node_modules/jshint/bin/jshint assets/js/",
		"lint:css": "npx stylelint \"assets/css/**/*.css\" --allow-empty-input",
		"format": "npx prettier --write 'assets/**/*.{js,css}'",
		"format:check": "npx prettier --check 'assets/**/*.{js,css}'",
		"check": "npm run lint && vendor/bin/phpcs --standard=phpcs.xml.dist",
		"validate-all": "npm run lint && vendor/bin/phpcs --standard=phpcs.xml.dist && composer validate && composer audit && composer phpstan -- --memory-limit=1G",
		"fix": "vendor/bin/phpcbf --standard=phpcs.xml.dist",
		"build": "bash build.sh",
		"build:github": "bash build-github.sh",
		"build:repo": "bash build-repo.sh",
		"pretest": "npm run check",
		"phpstan": "vendor/bin/phpstan analyse --memory-limit=1G"
	},
	"devDependencies": {
		"@wordpress/stylelint-config": "^23.25.0",
		"eslint": "^9.38.0",
		"eslint-config-prettier": "^10.1.8",
		"eslint-plugin-prettier": "^5.5.4",
		"jshint": "^2.13.6",
		"prettier": "^3.3.3",
		"stylelint": "^16.25.0",
		"stylelint-config-standard": "^39.0.1"
	}
}
```

---

# 🧰 7️⃣ WP-CLI Setup (Updated Method)

Restrictly uses WP-CLI only for `.pot` file generation.

### Check WP-CLI:

```bash
wp --info
```

### If not installed:

```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
mkdir -p ~/bin
mv wp-cli.phar ~/bin/wp
chmod +x ~/bin/wp
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

### Generate translations:

```bash
wp i18n make-pot ./ ./languages/restrictly.pot
```

---

# 🧪 8️⃣ Final Validation Commands

Run these after setup:

```bash
npm install
composer install

npm run lint
npm run check

composer validate
composer audit
composer phpstan -- --memory-limit=1G
```

If all pass → **Restrictly™ is fully validated and ready for development.**