After installing **Restrictly™**, follow these steps to configure it properly for your site.

---

## ⚙️ Step 1 - Open the Settings Page
Navigate to **Settings → Restrictly™** in your WordPress dashboard.  
This is where all access control and menu visibility options are managed.

---

## 🧩 Step 2 - Enable Content Type Restrictions
Under the **Access Control** tab:

- Select which post types Restrictly™ should manage (for example, **Pages**, **Posts**, or any public custom post types).  
- Only these selected post types will display Restrictly™ visibility controls on their edit screens.

---

## 🔐 Step 3 - Customize Enforcement Actions
Define what happens when a visitor tries to access restricted content.

- **Default Action** – Choose between:  
  - **Show a Message** – Displays a notice to unauthorized users.  
  - **Forward to a URL** – Redirects users to a custom page (for example, a login or upgrade page).  
- **Default Message** – Customize the text shown to unauthorized visitors.  
- **Default Forward URL** – Define the redirect destination if using *Forward to a URL*.

---

## 👑 Step 4 - Allow Administrator Access (Recommended)
Enable the **Always Allow Administrators** option under *Access Control*.

When enabled:
- Administrators can always view and edit all content, regardless of restrictions.  
- This is ideal for site owners and developers using **Divi**, **Elementor**, or other visual builders.

**Tip:**  
If your site includes **custom roles** or **limited admin roles**, consider disabling this option to ensure they respect Restrictly™ visibility rules during testing or client workflows.

---

## 🧱 Step 5 - Block Editor Visibility
At the bottom of the **Access Control** tab, you’ll find the **Block Editor Visibility** option.

- Check **Show visibility indicators in Navigation menus** to display small Restrictly™ visibility icons inside Full Site Editing (FSE) navigation menus.  
- This helps you quickly identify which navigation items are restricted while editing your menus.

---

## ⚠️ Step 6 - Enable Mismatch Highlighting
Open the **Menu Restrictions** tab.

- Activate **Menu Mismatch Highlighting** to visually flag classic menu items whose visibility does not match their linked content.  
- This makes it easy to spot inconsistencies between page restrictions and their assigned menu items.

---

## 💾 Step 7 - Save Your Settings
Click **Save Changes** to apply your configuration.  
Your Restrictly™ setup is now active and enforcing restrictions across all selected content types and menus.

---

✅ **Restrictly™ is now ready to control content and menu visibility based on user roles and login status — while keeping full control for administrators when desired.**