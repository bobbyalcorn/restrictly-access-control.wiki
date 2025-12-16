A streamlined, professional-grade checklist ensuring Restrictly™ remains secure, stable, and release-ready — from QA to packaging and GitHub release.

---

## **1. Functional Testing**

### **A. Installation & Activation**

* [ ] Install via **WordPress Plugin Manager**
* [ ] Upload and activate ZIP manually
* [ ] Confirm no **PHP errors, warnings, or notices**
* [ ] Verify activation hooks (`register_activation_hook`) execute
* [ ] Check **dependency checks** (PHP + WP version)
* [ ] Confirm **text domain** loads correctly
* [ ] Ensure **custom capabilities** (e.g., `manage_restrictly`) install

### **B. Uninstallation**

* [ ] Settings removed from `wp_options`
* [ ] Meta data cleared from `wp_postmeta`
* [ ] No orphaned transients remain
* [ ] Deactivation/uninstall hooks clean correctly

---

## **2. Meta Box & Quick Edit**

### **A. Meta Box (Edit Screen)**

* [ ] Appears on selected content types
* [ ] Restrictions save and persist correctly
* [ ] Values stored accurately in `wp_postmeta`
* [ ] Autosave & drafts function normally
* [ ] REST API hides restricted meta for unauthorized users
* [ ] REST API returns correct meta for authorized users
* [ ] Respects `current_user_can()`

### **B. Quick Edit**

* [ ] Displays correct saved values
* [ ] Saves via AJAX without errors
* [ ] Values persist after refresh
* [ ] Works across multiple post types

---

## **3. Content Restriction Enforcement**

### **A. By Login Status**

* [ ] Public users see unrestricted content
* [ ] Logged-in users access restricted content
* [ ] Logged-out users access guest content

### **B. By User Role**

* [ ] Restrict content by specific roles
* [ ] Multiple roles = access granted if user matches **any**
* [ ] Non-matching roles blocked

### **C. Enforcement Actions**

* [ ] Custom message displays for blocked users
* [ ] Redirects work (internal, external, query strings)
* [ ] No infinite redirect loops
* [ ] REST API respects restriction rules
* [ ] **Always Allow Administrators** override respected globally

### **D. Search, Archive & Feed Enforcement**

* [ ] Restricted posts hidden from **search results**, **archives**, and **feeds**
* [ ] Authorized users see restricted content
* [ ] `/wp-json/wp/v2/posts` redacts restricted items
* [ ] Admins see all posts when override enabled
* [ ] Verified via **Query Monitor**

---

## **4. Menu Restriction (Classic & FSE)**

### **A. Core Functionality**

* [ ] Works for All, Logged-in, and Logged-out users
* [ ] Role restrictions apply correctly
* [ ] Restricted items hidden from ineligible users
* [ ] Tested in **Appearance → Menus**
* [ ] Persists after **theme switch**
* [ ] Fallback works for missing roles
* [ ] Validated with **block-based menus (FSE)**
* [ ] Admin override respected

---

## **5. Menu Mismatch Validation**

### **A. Visibility Logic**

* [ ] Page/Menu mismatch highlights correctly (orange/green indicators)
* [ ] Unrestricted pages with restricted menus flagged

### **B. Role Logic**

* [ ] Role alignment validated (Admin, Editor, mixed roles)

### **C. Combined Behavior**

* [ ] Multiple mismatches counted accurately
* [ ] Fixing instantly updates highlights

### **D. UI & Edge Cases**

* [ ] Works with **custom links** and **duplicate items**

---

## **6. Block Visibility (Gutenberg / FSE)**

* [ ] “Restrictly Visibility” panel visible in Block Editor
* [ ] Options: Everyone, Logged-In, Logged-Out, Admins, Editors
* [ ] Attributes saved (`restrictlyVisibility`, `restrictlyRoles`)
* [ ] Visibility respected on frontend only
* [ ] Compatible with all core blocks
* [ ] No layout breaks or console errors

---

## **7. Full Site Editing (FSE) Compatibility**

* [ ] Tested with **Twenty Twenty-Five**
* [ ] Restricted links hidden in frontend navigation
* [ ] Restricted posts excluded from Query blocks
* [ ] External links unaffected
* [ ] No PHP warnings during `render_block`
* [ ] FSEHandler safe on non-FSE themes
* [ ] Admin override respected
* [ ] Confirm behavior in **Reusable Blocks / Patterns**

---

## **8. Settings Page**

* [ ] All settings save & persist correctly
* [ ] Default enforcement actions apply
* [ ] Menu restriction toggle functional
* [ ] Admin override toggle functional
* [ ] Nonce + capability checks validated (`manage_options`)
* [ ] Defaults load properly on fresh install

---

## **9. Security & Performance**

### **Security**

* [ ] All forms use **nonces**
* [ ] Input sanitized, output escaped
* [ ] Capability checks enforced
* [ ] AJAX endpoints secured
* [ ] Direct file access blocked
* [ ] Passed **PHPCS WordPress-Extra** + **PHPStan** scans

### **Performance**

* [ ] No unnecessary queries (verified via Query Monitor)
* [ ] Admin scripts load only on relevant screens
* [ ] No front-end overhead when inactive

---

## **10. Compatibility & Debugging**

* [ ] Works with **Gutenberg** & **Classic Editor**
* [ ] Compatible with **Divi**, **Elementor**, **FSE**
* [ ] Extended caching plugin tests (pending)
* [ ] MemberPress / RCP / BuddyBoss tests (pending)
* [ ] Multisite testing (pending)
* [ ] Clean under `WP_DEBUG` + `SCRIPT_DEBUG`
* [ ] No JS console errors or AJAX failures

---

## **11. Codebase Polish & Validation**

* [ ] Clean remaining debug logs or test hooks
* [ ] Verify all class docblocks include `@since 0.1.0`
* [ ] Check namespace and `require_once` consistency
* [ ] Run `composer validate`, `phpstan`, `npm run check` clean
* [ ] Rebuild `/dist` with clean script
* [ ] Final PHPCS + plugin-checker run

---

## **12. GitHub Release Packaging & Finalization**

* [ ] Version numbers updated across `restrictly.php`, `readme.txt`, and `README.md`
* [ ] `CHANGELOG.md` updated with all new changes
* [ ] All automated tests pass (linting, PHPStan, PHPCS)
* [ ] Code validated using plugin-checker
* [ ] Production build generated using automated build script
* [ ] Package verified clean (no dev-only files or logs)
* [ ] Commit and push final state to `main`
* [ ] Tag release (e.g., `v0.1.0`)
* [ ] Publish GitHub release with attached production ZIP
* [ ] Release notes match CHANGELOG
* [ ] Confirm WP.org export builds correctly
* [ ] Ensure `TESTING.md` is accurate and up-to-date

---

## ✅ **Final Sign-Off**

All systems validated, screenshots complete, and documentation synced.

Restrictly™ is **secure, optimized, and production-ready.**

💥 **Restrictly™** — The Ultimate Access Control System. 🔒🚀