=== HDWebmobile Post-Purchase Upsell ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: post purchase upsell, thank you page, one click upsell, order upsell, upsell offer
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show a one-click upsell offer on the order-received page. The original order is verified by its key and the price is always set on the server.

== Description ==

HDWebmobile Post-Purchase Upsell shows one extra product, at a discount, on the order-received page right after checkout. Accepting it creates a brand new, separate order for just that item, with its own payment link -- nothing is added to or recharged on the original order.

= Key Features =
* One admin-configured upsell offer shown right after checkout
* Accepting creates a genuinely separate order, pre-filled with the same billing details, ready to pay
* Works for guests and logged-in customers alike

= Technical & Security Highlights =
* **Only the real buyer can accept.** The offer checks both the order number and its secret order key, the same way WooCommerce protects its own order pages.
* **Price calculated on your server** from the upsell product and your discount.
* **One upsell per order,** even if the button is clicked twice.
* **Block and classic Checkout.** The offer appears on the order-received page, which WooCommerce shows after both the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* One global offer, not per-product upselling
* No automatic payment/recharge -- the customer completes a normal (short) checkout for the new order

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-post-purchase-upsell/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-post-purchase-upsell/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-post-purchase-upsell` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Post-Purchase Upsell** to choose a product and discount.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The offer appears on the order-received page, which WooCommerce shows after both the block-based and the classic Checkout.

= Will it work with my theme? =
The offer is added to WooCommerce's standard order-received page, on classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Configure the offer =
Pick a product, a discount percentage, and a headline.

= 2. Customers see it right after checkout =
A single button on the order-received page creates a new order for the upsell item at its discounted price.

== Screenshots ==

1. The upsell offer on the order-received page.
2. The settings screen under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: a one-click post-purchase upsell, with the original order always re-verified by its real key and the price always computed server-side.
