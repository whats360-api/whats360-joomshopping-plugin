# Whats360 Order Alerts for JoomShopping

WhatsApp alerts for JoomShopping orders on Joomla 5 and 6. Every new order, status change, shipment and cancellation is sent to the store owner's WhatsApp through the Whats360 gateway, with the message text built from your own template.

Current version: **1.0.0** · Joomla 5.x / 6.x · PHP 8.1+ · JoomShopping 5.x

[العربية](guide-ar/README.md) · [English guide](guide-en/README.md)

![Whats360 settings](docs/screenshots/settings.png)

## What it does

- Sends a WhatsApp message when an order is created, confirmed, paid, shipped, completed, cancelled or refunded.
- Template placeholders for order number, customer name, total, status, items and store name.
- Two connection modes: **Webhook** (Whats360 gateway URL + token) or **Device token** (connect your own WhatsApp device).
- Built-in AI button that writes the message template for you in Arabic, English or German.
- Read-only message log so you can see exactly what was sent, to which number, and what the gateway answered.
- Nothing is sent twice: each order event is logged with its status so a repeated save does not resend the same alert.

## Install

1. Download `pkg_whats360_js_alerts-1.0.0.zip` from the [latest release](https://github.com/whats360-api/whats360-joomshopping-plugin/releases/latest).
2. In Joomla admin go to **System → Install → Extensions**.
3. Under **Upload Package File** choose the zip and click **Upload & Install**.
   If your host blocks uploads, use **Install from URL** with the release download link instead.
4. The package installs three extensions and enables the two plugins automatically:
   - `System - Whats360 JS Alerts` (`plg_system_whats360js`)
   - `JoomShopping - Whats360 Alerts` (`plg_jshoppingorder_whats360jsb`)
   - `com_whats360js` (message log)
5. Go to **System → Plugins → System - Whats360 JS Alerts** and fill in your connection settings.

Uninstalling the package removes all three extensions and drops its log table.

## Setup

### 1. Get a token

1. Open your Whats360 dashboard and pick the WhatsApp device that should receive the alerts.
2. Copy the **device token** (or the **webhook URL + secret** if you run your own gateway).
3. Keep it out of screenshots and support tickets. The plugin stores it in the plugin parameters, not in the message log.

### 2. Connect the plugin

Open **System → Plugins → System - Whats360 JS Alerts**:

| Field | What to enter |
| --- | --- |
| Connection mode | `Webhook` or `Device token` |
| Webhook URL | Your gateway endpoint, e.g. `https://api.whats360.live/webhook/send` |
| Device token | The token from your dashboard |
| Recipient number | The WhatsApp number that receives the alerts, in international format, e.g. `201001857793` |
| Send for statuses | Tick the order statuses that should trigger a message |
| Message template | The text to send. Placeholders below are replaced per order |

Click **Save**. Then enable the plugin.

### 3. Send a test

Use **Test send** in the plugin settings. A successful test shows the gateway response in the message log.

## Placeholders

| Placeholder | Replaced with |
| --- | --- |
| `{order_number}` | JoomShopping order number |
| `{order_id}` | Internal order ID |
| `{status}` | Order status name in the order's language |
| `{status_code}` | Raw status code (`P`, `C`, `O`, `S`, `F`, `X`, `R`) |
| `{customer_name}` | Billing first + last name |
| `{customer_phone}` | Billing phone |
| `{customer_email}` | Billing email |
| `{total}` | Order total with currency |
| `{items}` | Item lines (`name x qty`) |
| `{store_name}` | Your store name from Joomla global config |
| `{order_date}` | Order creation date |
| `{site_url}` | Store URL |

Example template:

```
طلب جديد #{order_number}
العميل: {customer_name}
الإجمالي: {total}
الحالة: {status}
{items}
```

## Updates

The package registers its own update server, so Joomla shows new versions under **System → Update**:

`https://whats360-api.github.io/whats360-joomshopping-plugin/updates.xml`

If a new version does not appear, go to **System → Update → Update Sites**, select *Whats360 Order Alerts for JoomShopping*, click **Purge Cache**, then **Find Updates**.

## FAQ

**Does it work without JoomShopping?**
No. The bridge plugin listens to JoomShopping order events. The system plugin loads, but nothing is sent until JoomShopping creates an order.

**Which Joomla versions are supported?**
Joomla 5 and Joomla 6. The update feed targets `(5\.|6\.)` and the code uses namespaced Joomla APIs only.

**Nothing arrives on WhatsApp. What do I check?**
1. The system plugin is enabled and a token is saved.
2. The recipient number is in international format with no `+` or spaces.
3. **Components → Whats360 Alerts → Log** shows the attempt. A row with an error means the gateway rejected it; the response column has the reason.
4. The order status is ticked in *Send for statuses*.

**Will a customer see these messages?**
No. Messages go to the recipient number you configure, normally the store owner.

**Does it slow checkout down?**
The send happens after JoomShopping finishes saving the order, and a gateway timeout never blocks the order. Failures are written to the log.

**Is the token safe?**
The token is stored in the plugin parameters and never written to the log or shown in the order screen. Requests are signed and sent over HTTPS.

## Support

- Issues: [GitHub issues](https://github.com/whats360-api/whats360-joomshopping-plugin/issues)
- Guides: [Arabic](guide-ar/README.md) · [English](guide-en/README.md)
- Website: [affiegy.com/whats360-plugins](https://affiegy.com/whats360-plugins/)

## License

GNU General Public License version 2 or later. See [LICENSE.txt](LICENSE.txt).
