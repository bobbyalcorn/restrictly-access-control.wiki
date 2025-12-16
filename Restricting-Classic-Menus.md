Restrictly™ allows you to control the visibility of WordPress menu items based on **user roles** and **login status** — ensuring your navigation only shows what each user should actually see.

---

## 🔑 Login-Based Restrictions

Restrictly™ lets you conditionally display menu items depending on whether a visitor is logged in or not:

- ✅ **Logged-in Users**  
- 🚪 **Logged-out Users**

This makes it simple to show or hide links like login buttons, dashboards, or member areas automatically.

---

## 👥 Role-Based Restrictions

Restrictly™ also supports menu visibility based on specific **user roles**, such as:

- Administrator  
- Editor  
- Author  
- Subscriber  

Only users with the selected roles will see those items — everyone else won't even know they exist.

---

## 🧑‍🔬 How to Restrict Menu Items

1. Go to **Appearance → Menus** in your WordPress dashboard.  
2. Expand a menu item to reveal its Restrictly™ settings.  
3. Locate the **Restrictly™ Menu Visibility** section.  
4. Choose your preferred restriction type:  
   - Logged-in Users  
   - Logged-out Users  
   - Specific Roles  
5. If using *Specific Roles*, check the roles you want to include.  
6. Click **Save Menu** to apply your changes.

Restrictly™ instantly enforces those settings across your site navigation.

---

## ⚙️ Behavior & Visibility Logic

- Restrictly™ evaluates each menu item's restriction rules at runtime and removes hidden items automatically.  
- Non-`WP_Post` items (like categories or custom taxonomies) are safely ignored in the free version to prevent editor errors.  
- Visual mismatch indicators highlight unsynced restrictions inside the Menu Editor but do not affect frontend behavior.  
- Menu visibility uses the same **enforcement engine** as page and post restrictions, ensuring consistent access control across your site.

---

## 🧬 Notes

- The **Always Allow Administrators** setting applies to **content restrictions only** — it does not override menu visibility.  
- Restrictly™ automatically ignores taxonomy and non-post menu types in the free version for stability.  
- Restrictly™ Pro expands this system with advanced capabilities:  
  - Custom role definitions  
  - Menu logic inheritance  
  - Integration with theme and plugin menu systems

---

## ✅ Result

Your classic WordPress menus now adapt dynamically to each user's role and login state — keeping navigation clean, secure, and perfectly in sync with Restrictly™ access rules. 🔒✨