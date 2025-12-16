Restrictly™ extends its powerful visibility engine directly into **Full Site Editing (FSE)** — giving you complete control over who can see **individual blocks** and **Navigation menu items** in the Site Editor.

You can hide or show content based on login status, user roles, or both — all enforced **server‑side** for total security. ⚡🔒

---

## 🔑 Login-Based Block Visibility

Toggle visibility by authentication state:

* ✅ **Logged-In Users Only**
* 🚪 **Logged-Out Users Only**
* 🌍 **Everyone** (default)

Perfect for hiding login links from authenticated users or showing member‑only content.

---

## 👥 Role-Based Block Visibility

Restrictly™ also lets you target **specific WordPress roles**.

Supported roles include:

* Administrator
* Editor
* Author
* Contributor
* Subscriber

Only allowed roles will see the block — everyone else sees nothing. No gaps. No placeholders. Completely clean.

---

## 🧭 Navigation Block Visibility (FSE Menus)

Restrictly™ brings this same logic to **Navigation blocks**.

Whenever you select a navigation link block (`Navigation`, `Navigation Link`, `Submenu`, etc.), the sidebar will show a **Restrictly™ Visibility** panel.

You can choose:

1. **Everyone**
2. **Logged‑in Users**
3. **Logged‑out Users**
4. **Specific Roles**

> 💡 **Tip:** Visibility indicators (colored badges) can be toggled in
> **Settings → Restrictly → Access Control → Show visibility indicators in Navigation menus**.

Disable them if you prefer a cleaner workspace.

---

## 🧑‍🔬 How to Set Restrictions

1. Open **Appearance → Editor** (Site Editor).
2. Click the block or navigation item you want to restrict.
3. In the sidebar, open the **Restrictly™ Visibility** panel.
4. Choose the visibility mode:

   * Everyone
   * Logged‑in Users
   * Logged‑out Users
   * Specific Roles
5. Save your template or navigation.

Restrictly™ enforces your choices instantly — in both the editor preview and the live site.

---

## 👁️ Editor Indicators

Restricted blocks can display **small visibility badges** inside the editor.

| Badge             | Meaning                         |
| ----------------- | ------------------------------- |
| 🟢 **Public**     | Visible to everyone             |
| 🔵 **Logged‑in**  | Only visible to logged‑in users |
| 🔴 **Logged‑out** | Only visible to guests          |
| 🟣 **Roles**      | Restricted to specific roles    |

Hover any badge to see details about the restriction.

> Indicators can be turned on/off in Restrictly Settings.

---

## ⚙️ Enforcement Logic

Restrictly™ removes restricted blocks **before** they reach:

* the front end
* REST API output
* RSS feeds
* FSE rendering

This guarantees **zero leakage** of restricted content.

Key attributes used:

* `restrictlyVisibility`
* `restrictlyRoles`

And enforcement is handled consistently through:

* **BlockVisibility** (editor UI logic)
* **FSEHandler** (server‑side visibility filtering)
* **Enforcement / QueryFilter** (front‑end logic)
* **RestHandler** (REST redaction)

---

## 🌐 Example Scenarios

* Show a welcome banner only to logged‑in users.
* Hide the *Login* CTA once a user is authenticated.
* Display admin‑only tools.
* Show a “My Account” menu link only when logged in.
* Create private navigation sections for specific departments.

---

## 🧬 Notes

* Administrator Bypass ensures admins always see everything (optional).
* Works with **all block themes**.
* Visibility rules match those for pages, posts, and classic menus.
* Navigation indicators and FSE visibility can be toggled anytime in settings.

---

## ✅ Result

Your Site Editor is now **fully access‑aware**.

Restrictly™ gives you **granular, secure, lightning‑fast block‑level visibility control**, keeping your editing workflow clean while ensuring protected content stays protected.

Perfectly integrated. Zero bloat. Fully Restrictly™.
