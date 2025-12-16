If Restrictly™ isn't enforcing access restrictions correctly, this guide will help you identify and resolve common issues.

Follow the steps below to check user roles, metadata, plugin conflicts, and other potential causes.

---

## 1️⃣ Checking User Role & Login Status

If a restriction isn't working as expected, confirm what role WordPress sees the user as:

```php
// Add this to a custom plugin or functions.php to debug user role
add_action('wp_footer', function () {
    if (is_user_logged_in()) {
        $user = wp_get_current_user();
        echo '<pre>Current User Role: ' . implode(', ', $user->roles) . '</pre>';
    } else {
        echo '<pre>User is NOT logged in</pre>';
    }
});
```

**Steps:**

1. Add this snippet to a custom plugin or your theme's functions.php.
2. Visit the site as a logged-in user.
3. It will display the current user role in the footer.
4. If the wrong role is detected, it could be due to role conflicts or custom user management plugins.
5. Ensure the user has the correct role to view the restricted content.
6. If the user is not logged in, the restriction may not be applied correctly.
7. Check if the restriction is set to apply to logged-in users only.
8. **Note:** If you’re testing as an Administrator and “Always Allow Administrators” is enabled, access restrictions will always pass — disable this in **Settings → Restrictly™** to test restrictions accurately.

---

## 2️⃣ Enabling Debug Mode for Restrictly™

Restrictly™ doesn't output errors by default, but you can enable WordPress Debug Mode to check for conflicts.

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
@ini_set('log_errors', 1);
@ini_set('display_errors', 0);
```

**Steps:**

1. Add this to **wp-config.php**.
2. Errors will be logged in `/wp-content/debug.log`.
3. If Restrictly™ conflicts with another plugin, it will show in the log.
4. Check the log after reproducing the issue.
5. If you see errors related to Restrictly™, reach out to the plugin developer for assistance.

---

## 3️⃣ Manually Checking Restriction Metadata

Each restricted post/page stores metadata. You can manually check the settings via the database.

```sql
SELECT * FROM wp_postmeta WHERE meta_key = '_restrictly_restrictions';
```

**Steps:**

1. Run this query in phpMyAdmin or a database management tool.
2. It will return all posts with Restrictly™ restrictions applied.
3. If there are missing entries, the restrictions may not be saved correctly.
4. Check if the post/page ID matches the one you're having issues with.
5. If the restrictions are incorrect, try re-saving the post/page.
6. If the issue persists, reach out to the plugin developer for further assistance.

---

## 4️⃣ Plugin & Theme Conflict Testing

If restrictions are not applying correctly, do a conflict test:

1. Temporarily disable other plugins (except Restrictly™) and test.
2. Switch to a default WordPress theme (e.g., Twenty Twenty-Four).
3. If the issue is fixed, re-enable plugins one by one to find the conflict.
4. If the issue persists, reach out to the plugin/theme developer for further assistance.

---

## 5️⃣ Using WP-CLI to Debug

WP-CLI can be used to check user roles and capabilities without logging in.

```bash
wp user get USER_ID --fields=roles
```

This will return the roles assigned to a user, allowing you to confirm if Restrictly™ is enforcing the right restrictions.

**Steps:**

1. Replace `USER_ID` with the ID of the user you want to check.
2. Run the command in the terminal.
3. It will return the roles assigned to the user.
4. If the user doesn't have the correct role, they may not be restricted correctly.
5. Check if the user has the necessary role to view the content.
6. If the role is incorrect, update the user's role accordingly.
7. If the issue persists, reach out to the plugin/theme developer for further assistance.

---

## 6️⃣ Checking for Custom User Roles

If custom user roles are used, ensure they are correctly set up:

```php
// Add this to a custom plugin or functions.php to debug custom roles
add_action('wp_footer', function () {
    $roles = get_editable_roles();
    echo '<pre>Custom Roles: ' . print_r($roles, true) . '</pre>';
});
```

**Steps:**

1. Add this snippet to a custom plugin or your theme's functions.php.
2. Visit the site as an admin.
3. It will display all custom roles and their capabilities.
4. If a custom role is missing capabilities, it may not be restricted correctly.
5. Check if the custom role is assigned to the user in question.
6. Ensure the role has the necessary capabilities to view the content.
7. If not, update the role's capabilities accordingly.
8. If the role is still not working, it may be due to a conflict with another plugin or theme.
9. Perform a conflict test to identify the conflicting plugin or theme.
10. If the issue persists, reach out to the plugin/theme developer for further assistance.

---

## 7️⃣ Understanding Administrator Access Override

**Scenario:**
You’re debugging restrictions while logged in as an Administrator and notice restricted pages remain visible.

**Explanation:**
The **“Always Allow Administrators”** option (enabled by default) gives Administrators unrestricted access to all content — even when restrictions are applied. This prevents lockouts during editing and ensures full compatibility with visual builders like **Divi** and **Elementor**.

**To Debug or Test Restrictions:**

1. Go to **Settings → Restrictly™ → Access Control**.
2. Disable the **Always Allow Administrators** option.
3. Refresh the restricted page and test again as a lower-level role (e.g., Editor or Subscriber).
4. Re-enable the option afterward for normal admin operation.

---

## 🚀 Need More Help?

If the issue persists after following these debugging steps:

* **Check the [Restrictly™ Wiki](https://github.com/bobbyalcorn/restrictly/wiki) for additional documentation.**
* **Search GitHub Discussions or open a new topic [here](https://github.com/bobbyalcorn/restrictly/discussions).**
* **Ensure your WordPress setup, plugin version, and PHP version meet the [system requirements](Installation-Guide).**
* **Report unresolved issues to the plugin developer with details on your setup, errors, and steps taken.**

By following these steps, you should be able to quickly identify and resolve most access restriction issues.

If the issue persists, don't hesitate to ask for help! Our community and support team are here to assist.

We're committed to making Restrictly™ the most reliable and efficient access control solution for WordPress!