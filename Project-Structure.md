Restrictly™ follows a **well-organized, modern directory structure** to ensure maintainability, scalability, and professional-grade development workflows.

```bash
restrictly/
├── assets/                                      # Static assets loaded by the plugin
│   ├── css/                                     # Admin & editor styles (Stylelint validated)
│   │   ├── admin-bulk-edit-content-type.css     # Bulk Edit UI styles for visibility controls
│   │   ├── admin-core.css                       # Global admin styles and shared UI utilities
│   │   ├── admin-menus.css                      # Classic menu editor restriction styling
│   │   ├── admin-quick-edit-content-type.css    # Quick Edit UI styles for visibility controls
│   │   ├── admin-settings.css                   # Restrictly settings page layout and components
│   │   ├── admin-standard-edit-content-type.css # Meta box styling for post edit screens
│   │   ├── admin-block-visibility.css           # Gutenberg/FSE block visibility indicators
│   │   └── index.php                            # Prevents direct access
│   │
│   ├── js/                                 # Admin & editor scripts (ESLint + JSHint validated)
│   │   ├── bulk-edit-content-type.js       # Bulk Edit visibility behavior & AJAX handling
│   │   ├── quick-edit-content-type.js      # Quick Edit visibility behavior & validation
│   │   ├── settings.js                     # Admin settings page interactivity and validation
│   │   ├── standard-edit-content-type.js   # Meta box logic for standard post edit screens
│   │   ├── block-visibility.js             # Block-level visibility attributes & indicators (Gutenberg/FSE)
│   │   ├── editor.js                       # FSE navigation block visibility controls
│   │   ├── menu.js                         # Classic menu visibility enforcement & mismatch detection
│   │   ├── nav-screen-controls.js          # Site Editor navigation screen visibility toggles
│   │   └── index.php                       # Prevents direct access
│   │
│   ├── images/                             # Plugin UI icons and branding assets
│   │   ├── restrictly-icon.png             # Restrictly™ admin icon (used in UI badges)
│   │   └── index.php                       # Prevents direct access
│   │
│   └── index.php                           # Prevents direct access
│
├── branding/                               # Repository & marketing assets (not loaded by plugin)
│   ├── banner-1544x500.png                 # WP.org header banner (2x)
│   ├── banner-772x250.png                  # WP.org header banner (1x)
│   ├── icon.svg                            # WP.org plugin icon
│   ├── icon-256x256.png                    # WP.org plugin icon (large)
│   ├── icon-128x128.png                    # WP.org plugin icon (small)
│   ├── screenshot-1.png                    # Global Settings → Access Control
│   ├── screenshot-2.png                    # Global Settings → Menu Restrictions
│   ├── screenshot-3.png                    # Pages List Columns (visibility overview)
│   ├── screenshot-4.png                    # Edit Page/Post → Restrictly Meta Box
│   ├── screenshot-5.png                    # Quick Edit → Visibility controls
│   ├── screenshot-6.png                    # Bulk Edit → Visibility controls
│   ├── screenshot-7.png                    # Menu Mismatch Highlighting (classic menus)
│   ├── screenshot-8.png                    # Block Editor → Restrictly Block Visibility Panel
│   ├── screenshot-9.png                    # FSE Navigation Block → Restrictly Menu Visibility
│   ├── screenshot-10.png                   # Frontend Demo → Logged OUT user
│   ├── screenshot-11.png                   # Frontend Demo → Logged IN (Editor role)
│   ├── screenshot-12.png                   # Frontend Demo → Logged IN (Admin)
│
├── languages/                              # Internationalization and translations
│   ├── restrictly.pot                      # Translation template file
│   ├── restrictly-en_US.po                 # English (US) translation source
│   ├── restrictly-en_US.mo                 # Compiled English (US) machine object file
│   └── index.php
│
├── src/                                    # PSR-4 autoloaded source code
│   └── Core/                               # Core Restrictly™ domain logic
│       ├── Admin/                          # Admin UI, editor integration, and admin-only logic
│       │   ├── BlockVisibility.php         # Registers and manages per-block visibility attributes & UI (Gutenberg/FSE)
│       │   ├── BulkEditContentType.php     # Adds Restrictly controls to Bulk Edit for posts/pages
│       │   ├── ContentTypeBase.php         # Shared base class for post-type visibility handling
│       │   ├── EditorNavigation.php        # Enhances Navigation blocks in the Site Editor (FSE)
│       │   ├── FSENavigation.php           # Handles FSE navigation visibility logic and controls
│       │   ├── Menus.php                   # Classic (non-FSE) menu restriction and mismatch highlighting
│       │   ├── QuickEditContentType.php    # Adds Restrictly controls to Quick Edit for posts/pages
│       │   ├── Settings.php                # Admin settings page, options registration, and validation
│       │   ├── StandardEditContentType.php # Restrictly meta box for standard post edit screens
│       │   └── index.php                   # Prevents direct access
│       │
│       ├── Common/                         # Shared core logic used across admin, frontend, and REST
│       │   ├── Base.php                    # Plugin bootstrap, asset loading, and core initialization
│       │   ├── Enforcement.php             # Centralized visibility enforcement (frontend + admin previews)
│       │   ├── FSEHandler.php              # Registers FSE filters and coordinates block-level enforcement
│       │   ├── QueryFilter.php             # Filters WP_Query results based on Restrictly rules
│       │   ├── RoleHelper.php              # Role resolution, normalization, and visibility helpers
│       │   └── index.php                   # Prevents direct access
│       │
│       ├── Rest/                           # REST API enforcement and response filtering
│       │   ├── RestHandler.php             # Restricts REST API responses based on visibility rules
│       │   └── index.php                   # Prevents direct access
│       │
│       ├── autoload.php                    # Lightweight PSR-4 autoloader for production (no Composer dependency)
│       └── index.php                       # Prevents direct access
├── node_modules/                           # NPM dependencies (auto-generated)
├── vendor/                                 # Composer dependencies (auto-generated)
│
├── .eslintrc                               # ESLint configuration
├── .eslintignore                           # Files ignored by ESLint
├── .stylelintrc.json                       # Stylelint configuration
├── .stylelintignore                        # Files ignored by Stylelint
├── .prettierrc                             # Prettier configuration for JS/CSS
├── .jshintrc                               # JSHint configuration
├── .gitattributes                          # Git attributes (e.g., line endings, export-ignore)
├── .gitignore                              # Specifies files ignored by Git
├── phpstan.neon                            # PHPStan static analysis configuration
├── phpcs.xml.dist                          # PHPCS configuration (WPCS + PHPCompatibility)
│
├── build.sh                                # Build automation script (ignored in dist)
├── build-github.sh                         # GitHub release build (ignored in dist)
├── build-repo.sh                           # WordPress.org repo build (ignored in dist)
├── CHANGELOG.md                            # Changelog for version tracking
├── composer.json                           # Composer configuration and scripts
├── composer.lock                           # Composer lock file
├── eslint.config.js                        # Shared ESLint setup
├── LICENSE                                 # GPL-2.0+ license
├── package.json                            # NPM configuration and scripts
├── package-lock.json                       # NPM lock file
├── README.md                               # GitHub readme file
├── readme.txt                              # WordPress.org plugin repository readme
├── restrictly.php                          # Main plugin file (entry point)
├── uninstall.php                           # Plugin cleanup handler (includes new options)
├── index.php                               # Prevents direct access
└── wp-cli.phar                             # Optional WP-CLI binary (if not global)
```

---

### 🩺 **Supporting Configuration Files**

| **File**                                | **Purpose**                                                   |
| --------------------------------------- | ------------------------------------------------------------- |
| `.eslintrc`, `.eslintignore`            | JavaScript linting configuration                              |
| `.stylelintrc.json`, `.stylelintignore` | CSS linting configuration                                     |
| `.prettierrc`                           | Code formatting (JS, CSS)                                     |
| `.jshintrc`                             | Secondary JS quality checks                                   |
| `phpstan.neon`                          | PHPStan static analysis ruleset                               |
| `phpcs.xml.dist`                        | PHPCS ruleset (WPCS, PHPCompatibilityWP, and WordPress-Extra) |
| `.gitattributes`                        | Git export-ignore and LF normalization                        |
| `.gitignore`                            | Defines ignored files for Git                                 |
| `build.sh`                              | Automated build and packaging script                          |

---

### ✅ **Summary**

This structure ensures Restrictly™ remains **maintainable, scalable, and developer-friendly**, combining clean organization with a fully automated validation, build, and deployment workflow.