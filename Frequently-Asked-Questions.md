Below are some of the most common questions about Restrictly™.
If you don't find the answer here, check out our
[Common Issues](https://github.com/bobbyalcorn/restrictly/wiki/Common-Issues) or
[Debugging Access Restrictions](https://github.com/bobbyalcorn/restrictly/wiki/Debugging-Access-Restrictions) pages for deeper troubleshooting.

---

## **Table of Contents**

* [Can I restrict content on custom post types (CPTs)?](#can-i-restrict-content-on-custom-post-types-cpts)
* [Can I restrict individual blocks in Full Site Editing (FSE)?](#can-i-restrict-individual-blocks-in-full-site-editing-fse)
* [Can I restrict pages and posts?](#can-i-restrict-pages-and-posts)
* [Is Restrictly™ compatible with Divi and Elementor?](#is-restrictly-compatible-with-divi-and-elementor)
* [Does Restrictly™ modify WordPress menus?](#does-restrictly-modify-wordpress-menus)
* [Will Restrictly™ slow down my website?](#will-restrictly-slow-down-my-website)
* [Can I restrict WooCommerce products, carts, or checkout pages?](#can-i-restrict-woocommerce-products-carts-or-checkout-pages)
* [Does Restrictly™ hide restricted content from search results?](#does-restrictly-hide-restricted-content-from-search-results)
* [Does Restrictly™ protect the REST API?](#does-restrictly-protect-the-rest-api)
* [Does Restrictly™ hide restricted posts inside Divi's Blog Module?](#does-restrictly-hide-restricted-posts-inside-divis-blog-module)

---

## **Can I restrict content on custom post types (CPTs)?**

✅ **Yes - in Restrictly™ Pro.**

The free version supports **Pages** and **Posts** only.
Restrictly™ Pro expands this to include **custom post types (CPTs)** such as:

* Portfolios
* Events
* Courses
* Products
* Any other registered CPT

---

## **Can I restrict individual blocks in Full Site Editing (FSE)?**

✅ **Yes - included in the free version.**

Restrictly™ integrates directly with the WordPress **Site Editor (FSE)**, allowing you to:

* Hide or show any block by **login status** or **specific roles**
* See visibility indicators while editing
* Preview access behavior instantly in the editor

See the full guide:
👉 [Restricting Blocks (FSE)](https://github.com/bobbyalcorn/restrictly/wiki/Restricting-Blocks-FSE)

---

## **Can I restrict pages and posts?**

✅ **Yes - included in the free version.**

You can restrict visibility of **any page or post** using the Restrictly™ panel, Quick Edit, or Bulk Edit.
Choose who can access the content - Everyone, Logged-In, Logged-Out, or Specific Roles.

See the full guide:
👉 [Restricting Pages & Posts](https://github.com/bobbyalcorn/restrictly/wiki/Restricting-Pages-&-Posts)

---

## **Is Restrictly™ compatible with Divi and Elementor?**

✅ **Yes - fully compatible with both.**

Restrictly™ uses **native WordPress APIs**, ensuring full compatibility with **Divi**, **Elementor**, Beaver Builder, Bricks, Oxygen, and other visual builders.

Restrictly™:

* Does **not** break the Visual Builder
* Does **not** modify builder output
* Works inside builder templates and layouts
* Fully supports block-level visibility inside FSE

### ⚠️ Note About Divi's Blog Module

Divi's Blog Module uses a **custom internal query** that does **not** respect WordPress' visibility or post status filters.

Because of this, Divi may still *list* restricted posts in its blog grid-but Restrictly™ will **block access** when the user clicks through.

This is a Divi limitation, not a Restrictly™ issue.

Restrictly™ guarantees:
✔ Full builder compatibility
✔ Zero layout conflicts
✔ Guaranteed protection on single post/page views

But it does **not** override Divi's custom blog query.

---

## **Does Restrictly™ modify WordPress menus?**

❌ No. Restrictly™ does **not alter menu structures** - it only manages **visibility** based on user roles and login state.
This ensures full compatibility with all themes and editors.

*(Restrictly™ Pro will include **Auto-Sync Menu Visibility**, automatically hiding menu items linked to restricted content.)*

---

## **Will Restrictly™ slow down my website?**

⚡ **Absolutely not.**

Restrictly™ is built for **performance-first access control**, running lightweight logic only when necessary.
It's fully caching-compatible and optimized for production environments.

---

## **Can I restrict WooCommerce products, carts, or checkout pages?**

🛒 **Available in Restrictly™ Pro.**

The free version focuses on core WordPress content (Pages, Posts, and Blocks).
Restrictly™ Pro adds full WooCommerce integration, allowing you to restrict:

* Individual products
* Product categories
* Pricing visibility
* Shop and member-only sections

Checkout and payment processes remain fully stable and unaffected.

---

## **Does Restrictly™ hide restricted content from search results?**

🔍 **Yes - built into the free version.**

Restrictly™ automatically removes restricted content from:

* Search results
* Category, tag, and author archives
* Home and custom queries

Unauthorized users never see private titles, snippets, or excerpts - keeping your site secure and user-friendly.

---

## **Does Restrictly™ protect the REST API?**

🔒 **Yes - built into the core plugin.**

Restrictly™ enforces all visibility rules in **REST API responses**.
Unauthorized users receive sanitized data instead of exposed content:

```json
"content": {
  "rendered": "<p>This content is restricted.</p>"
}
```

---

## **Does Restrictly™ hide restricted posts inside Divi's Blog Module?**

⚠️ **Not currently, and this is by design.**

Divi's Blog Module uses a **non-standard custom query** that does not expose WordPress' native filtering hooks. Because of this:

* Divi may show restricted posts in its blog listing/grid.
* But Restrictly™ will still **block access** when the user clicks the post.
* This behavior affects all visibility plugins (Members, RCP, ACF, PublishPress, etc.).
