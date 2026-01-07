Restrictly™ follows a **well-organized, modern directory structure** to ensure maintainability, scalability, and professional-grade development workflows.

```bash
restrictly-access-control/
├── assets/                                      # Static assets loaded by the plugin
│   ├── css/                                     # Admin & editor styles (Stylelint validated)
│   │   ├── admin-block-visibility.css           # Gutenberg/FSE block visibility indicators
│   │   ├── admin-bulk-edit-content-type.css     # Bulk Edit UI styles for visibility controls
│   │   ├── admin-core.css                       # Global admin styles and shared UI utilities
│   │   ├── admin-menus.css                      # Classic menu editor restriction styling
│   │   ├── admin-quick-edit-content-type.css    # Quick Edit UI styles for visibility controls
│   │   ├── admin-settings.css                   # Restrictly settings page layout and components
│   │   ├── admin-standard-edit-content-type.css # Meta box styling for post edit screens
│   │   └── index.php                            # Prevents direct access
│   │
│   ├── js/                                      # Admin & editor scripts (ESLint + JSHint validated)
│   │   ├── block-visibility.js                  # Block-level visibility attributes & indicators (Gutenberg/FSE)
│   │   ├── bulk-edit-content-type.js            # Bulk Edit visibility behavior & AJAX handling
│   │   ├── editor.js                            # FSE editor integration and UI hooks
│   │   ├── menu.js                              # Classic menu visibility enforcement & mismatch detection
│   │   ├── nav-screen-controls.js               # Site Editor navigation screen visibility toggles
│   │   ├── quick-edit-content-type.js           # Quick Edit visibility behavior & validation
│   │   ├── settings.js                          # Admin settings page interactivity and validation
│   │   ├── standard-edit-content-type.js        # Meta box logic for standard post edit screens
│   │   └── index.php                            # Prevents direct access
│   │
│   ├── images/                                  # Plugin UI icons and branding assets
│   │   ├── restrictly-icon.png                  # Restrictly™ admin icon (used in UI badges)
│   │   └── index.php                            # Prevents direct access
│   │
│   └── index.php                                # Prevents direct access
│
├── branding/                                    # Repository & marketing assets (not loaded by plugin)
│   ├── banner-1544x500.png                      # WordPress.org header banner (2×)
│   ├── banner-772x250.png                       # WordPress.org header banner (1×)
│   ├── icon.svg                                 # WordPress.org vector plugin icon
│   ├── icon-256x256.png                         # WordPress.org plugin icon (large)
│   ├── icon-128x128.png                         # WordPress.org plugin icon (small)
│   ├── screenshot-1.png                         # Global Settings → Access Control
│   ├── screenshot-2.png                         # Global Settings → Menu Restrictions
│   ├── screenshot-3.png                         # Content list table visibility indicators
│   ├── screenshot-4.png                         # Edit Post/Page → Restrictly meta box
│   ├── screenshot-5.png                         # Quick Edit → Visibility controls
│   ├── screenshot-6.png                         # Bulk Edit → Visibility controls
│   ├── screenshot-7.png                         # Menu mismatch highlighting (classic menus)
│   ├── screenshot-8.png                         # Block Editor → Restrictly block visibility panel
│   ├── screenshot-9.png                         # FSE Navigation block → Menu visibility
│   ├── screenshot-10.png                        # Frontend demo → Logged-out user
│   ├── screenshot-11.png                        # Frontend demo → Logged-in editor
│   └── screenshot-12.png                        # Frontend demo → Logged-in administrator
│
├── languages/                                   # Internationalization and translation templates
│   ├── restrictly-access-control.pot            # Translation template file
│   └── index.php                                # Prevents direct access
│
├── src/                                         # PSR-4 autoloaded source code
│   ├── autoload.php                             # Lightweight PSR-4 autoloader (no Composer dependency)
│   ├── index.php                                # Prevents direct access
│   │
│   └── Core/                                    # Core Restrictly™ domain logic
│       ├── Admin/                               # Admin UI, editor integration, and admin-only logic
│       │   ├── BlockVisibility.php               # Registers and manages per-block visibility UI (Gutenberg/FSE)
│       │   ├── BulkEditContentType.php           # Adds Restrictly controls to Bulk Edit for posts/pages
│       │   ├── ContentTypeBase.php               # Shared base class for post-type visibility handling
│       │   ├── EditorNavigation.php              # Enhances navigation blocks in the Site Editor
│       │   ├── FSENavigation.php                 # Handles FSE navigation visibility logic and controls
│       │   ├── Menus.php                         # Classic (non-FSE) menu restriction logic
│       │   ├── QuickEditContentType.php          # Adds Restrictly controls to Quick Edit
│       │   ├── Settings.php                      # Admin settings page, options registration, and validation
│       │   ├── StandardEditContentType.php       # Restrictly meta box for standard post edit screens
│       │   └── index.php                         # Prevents direct access
│       │
│       ├── Common/                              # Shared core logic used across admin & frontend
│       │   ├── Base.php                         # Plugin bootstrap, asset loading, and initialization
│       │   ├── Enforcement.php                  # Centralized visibility enforcement engine
│       │   ├── FSEHandler.php                   # Coordinates FSE block registration and enforcement
│       │   ├── QueryFilter.php                  # Filters WP_Query results based on Restrictly rules
│       │   └── index.php                        # Prevents direct access
│       │
│       ├── Rest/                                # REST API enforcement layer
│       │   ├── RestHandler.php                  # Restricts REST API responses based on visibility rules
│       │   └── index.php                        # Prevents direct access
│
├── .distignore                                  # Files excluded from distribution builds
├── .eslintrc                                    # ESLint configuration
├── .gitattributes                               # Git export-ignore rules and LF normalization
├── .gitignore                                   # Git ignored files and directories
├── .jshintrc                                    # JSHint configuration
├── .prettierrc                                  # Prettier formatting rules
├── .stylelintignore                             # Stylelint ignore rules
├── .stylelintrc.json                             # Stylelint configuration
│
├── build.sh                                     # Master build automation script
├── build-github.sh                              # GitHub release build script
├── build-repo.sh                                # WordPress.org repository build script
│
├── CHANGELOG.md                                 # Versioned changelog
├── composer.json                                # Composer metadata and scripts
├── composer.lock                                # Composer dependency lock file
├── eslint.config.js                              # Shared ESLint configuration
├── index.php                                    # Prevents direct access
├── LICENSE                                      # GPL-2.0+ license
├── package.json                                 # NPM configuration and scripts
├── package-lock.json                            # NPM dependency lock file
├── phpcs.xml.dist                               # PHPCS ruleset (WPCS + PHPCompatibility)
├── phpstan.neon                                 # PHPStan static analysis configuration
├── README.md                                    # GitHub-facing README
├── readme.txt                                   # WordPress.org plugin readme
├── restrictly-access-control.php                # Main plugin bootstrap file
├── TESTING.md                                   # Internal testing & QA documentation
├── uninstall.php                                # Plugin cleanup handler
└── wp-cli.phar                                  # Optional bundled WP-CLI binary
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