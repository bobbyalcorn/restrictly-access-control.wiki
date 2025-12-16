Restrictly™ extends its access control system into **Full Site Editing (FSE)** Navigation blocks — allowing you to restrict menu items directly inside the **Site Editor**.

This ensures your navigation menus built with the **Navigation** block respect the same visibility rules as classic menus — with clean, integrated controls inside the editor. ⚡

---

## 🧭 Overview

Restrictly™ adds visibility options to the following core Navigation-related blocks:

* `core/navigation`
* `core/navigation-link`
* `core/navigation-submenu`
* `core/page-list`
* `core/page-list-item`

Each of these blocks can be individually restricted by login status or user role — directly from the sidebar controls.

---

## 🔑 Login-Based Restrictions

You can set menu items to appear only for:

* ✅ **Logged-in Users**
* 🚪 **Logged-out Users**
* 🌍 **Everyone** (default)

Restrictly™ ensures those items are hidden or displayed automatically across both the editor and frontend — no manual conditions or extra code required.

---

## 👥 Role-Based Restrictions

Restrictly™ also supports **role-based visibility** for FSE navigation items.

Choose **Specific Roles** to make a link visible only to selected user roles such as:

* Administrator
* Editor
* Author
* Subscriber

Users without one of the selected roles will never see or receive the restricted link.

---

## 🧑‍🔬 How to Restrict Navigation Items

1. Open your site’s **Site Editor**.
2. Select a **Navigation** block, **Navigation Link**, or **Page List Item**.
3. In the **Sidebar**, locate the **Restrictly™ Visibility** panel.
4. Choose who should see the item:

   * Everyone
   * Logged-in Users
   * Logged-out Users
   * Specific Roles
5. If you select *Specific Roles*, check the roles you want to allow.
6. Save your template or navigation changes.

Restrictly™ instantly applies your selections to both the editor preview and live output.

---

## 👁️ Visibility Indicators

When Restrictly™ visibility is applied, navigation items inside the editor display a **small label** or **indicator** that reflects their visibility status (when enabled in settings).

These visual cues are optional — you can toggle them under:

**Settings → Restrictly → Access Control → Show visibility indicators in Navigation menus**

This allows you to keep your navigation workspace clean or display contextual visibility info as you prefer.

---

## ⚙️ Enforcement Logic

All restrictions are enforced **server-side** for maximum security and consistency.

Restrictly™ uses the following internal attributes for enforcement:

* `restrictlyVisibility` – defines who can see the item
* `restrictlyRoles` – specifies allowed roles (if applicable)

Visibility is consistently enforced across:

* ✅ Frontend output
* ✅ Site Editor preview
* ✅ REST API responses

Unauthorized users never see or receive restricted menu items.

---

## 🧬 Notes

* Restrictly™ automatically integrates with block-based themes using the **Navigation block**.
* The **Always Allow Administrators** option (in *Settings → Restrictly → Access Control*) applies to content visibility but does **not** override navigation restrictions.
* Visibility indicators can be globally toggled in plugin settings.
* Restrictly™ Pro will introduce advanced navigation logic, inheritance, and role customization.

---

## ✅ Result

Your FSE Navigation menus now fully respect Restrictly™ visibility logic — giving you precise control over every item in your site’s block-based menus.

Clean, consistent, and secure — all natively integrated into the Site Editor. 🔒✨
