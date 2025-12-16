This page provides solutions to the most common issues users may encounter when using Restrictly™.
If you experience unexpected behavior, check below for troubleshooting steps before reaching out for support.

---

## 1️⃣ Cache Not Reflecting Restriction Changes

**Problem:** Restriction changes appear to save but do not take effect immediately.

**Cause:** Page caching, object caching, or CDN caching (e.g., Cloudflare) is serving old content.

**Solution:**

* Clear your WordPress cache if using a caching plugin (e.g., WP Rocket, W3 Total Cache).
* Clear your browser cache or test in Incognito/Private mode.
* If using Cloudflare or another CDN, purge its cache.
* Temporarily disable object caching (Redis or Memcached) to verify results.

---

## 2️⃣ Users Still See Restricted Content

**Problem:** A user can still see pages, posts, or blocks they shouldn’t have access to.

**Cause:** Incorrect configuration, role mismatch, or a conflicting plugin.

**Solution:**

* Confirm the restriction is set correctly in the **Restrictly™ meta box** or **FSE visibility panel**.
* Double-check the selected **roles** or **visibility mode**.
* Ensure no other access-control plugin (e.g., MemberPress, RCP) is overriding permissions.
* Temporarily disable other plugins to identify potential conflicts.

---

## 3️⃣ Menus Not Updating with Restrictions

**Problem:** Restricted menu items still appear for unauthorized users.

**Cause:** Some themes cache menu output or use custom walkers that bypass WordPress filters.

**Solution:**

* Clear your menu cache if using a performance plugin.
* Test with a default theme (e.g., Twenty Twenty-Four) to isolate theme issues.
* Check that your theme uses `wp_nav_menu()` — Restrictly™ hooks into WordPress core functions only.
* If a custom walker is used, ensure it applies the `wp_nav_menu_objects` filter.
* For **FSE Navigation blocks**, ensure Restrictly™ visibility is enabled in the block sidebar and saved in the template.

---

## 4️⃣ Users Getting Redirected Incorrectly

**Problem:** Users are redirected to the wrong page when accessing restricted content.

**Cause:** Misconfigured **Default Action** or invalid **Custom URL** redirect.

**Solution:**

* Go to **Settings → Restrictly™** and verify the **Default Enforcement Action**.
* Confirm custom redirect URLs point to valid, published pages.
* Disable redirect plugins (e.g., Rank Math, Yoast SEO, Redirection) to test conflicts.
* Avoid redirecting a restricted page to itself — this causes an infinite loop.

---

## 5️⃣ Restrictly™ Not Working on Certain Content

**Problem:** Restrictions don’t appear or apply on some content types.

**Cause:** The content type may not be supported or another plugin is overriding editor fields.

**Solution:**

* Verify you’re editing a supported **Page**, **Post**, or **FSE Block**.
* For **custom post types**, Restrictly™ Pro adds full CPT and taxonomy support.
* If meta boxes are missing, temporarily disable conflicting plugins or custom field managers.

---

## 6️⃣ REST API Showing Restricted Content

**Problem:** Restricted content still appears in REST API responses (`/wp-json/wp/v2/pages/{id}`).

**Cause:** You may be viewing the API while **logged out** or your cache is returning a stale response.

**Solution:**

* Restrictly™ enforces restrictions across all REST API endpoints.
* When testing:

  * Ensure you are **logged in** to see authorized content.
  * Logged-out requests will correctly return redacted content:

    ```json
    "content": {
      "rendered": "<p>This content is restricted.</p>"
    }
    ```
* Purge server or CDN cache if old responses persist.
* Use authenticated REST clients (cookies, Application Passwords, or JWT).

---

## 7️⃣ Restriction Settings Missing from Quick, Bulk, or Block Editors

**Problem:** Restrictly™ options don’t appear in Quick Edit, Bulk Edit, or the FSE block sidebar.

**Cause:** Another plugin or script may be filtering edit panels or causing JavaScript conflicts.

**Solution:**

* Make sure Quick Edit and Bulk Edit are enabled in your post table settings.
* Check the browser console for JavaScript errors.
* Temporarily switch to a default theme to rule out admin-UI conflicts.
* Clear browser cache and reload — Restrictly™ registers these panels dynamically on load.

---

## 8️⃣ Divi Blog Module Showing Restricted Posts in Listings

**Problem:** Divi's Blog Module shows restricted posts in the grid even when the user is logged out.

**Cause:**
Divi uses a **custom query** for its Blog Module that does **not** follow WordPress' default `post_status`, visibility filters, or standard WP_Query hooks.
Because of this, restricted posts may still appear in the listing.

This behavior affects **all** visibility plugins (Members, PublishPress, RCP, etc.) — not just Restrictly™.

**Important:**
Restrictly™ still fully enforces restrictions on the **single post view**, blocking access when a user clicks the restricted post.

**Notes:**

* This is **not a Restrictly™ issue** and cannot be fixed via settings.
* Divi does not expose filter hooks to modify or replace the Blog Module's internal query.
* Restrictly™ remains fully compatible with Divi layouts, templates, and the Visual Builder.
* Only the **listing grid** is affected — access control is still enforced everywhere else.

---

## ✅ Need More Help?

If you’ve tried the above and still experience issues, check:

* [Debugging Access Restrictions](https://github.com/bobbyalcorn/restrictly/wiki/Debugging-Access-Restrictions)
* [GitHub Issues](https://github.com/bobbyalcorn/restrictly/issues) for known bugs or compatibility notes
* [Restrictly™ Pro](https://restrictlypro.com) for extended restriction support and professional assistance