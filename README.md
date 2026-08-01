# Course Access

WordPress plugin that provisions course portal access from WooCommerce orders.

When an order reaches the configured status the plugin sends a signed message to
the course portal, which creates the student's account, grants the purchased
courses and emails their login details. The order's thank-you page then shows a
one-click sign-in button.

Refunded and cancelled orders revoke access automatically.

## Install

Download `course-access-sync.zip` from the [latest release](../../releases/latest),
then in WordPress go to **Plugins → Add New → Upload Plugin**.

Once installed the plugin updates itself from this repository — new releases show
up under **Plugins** like any other update.

## Configure

**Settings → Course Access**

| Field | Value |
|-------|-------|
| Course Portal URL | The portal address, no trailing slash |
| Shared Secret | Must match `WOO_WEBHOOK_SECRET` in the portal's `.env` |
| Grant access on | Order statuses that unlock the course |

Use **Test Connection** to confirm the address and secret before going live.

## Requirements

- WordPress 6.0+
- WooCommerce
- PHP 7.4+

---

Developed by [Shoriful Haque Hridoy](https://facebook.com/abhridoy.official)
