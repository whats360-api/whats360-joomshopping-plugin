# Whats360 Order Alerts for JoomShopping (English)

WhatsApp alerts for JoomShopping: every new order and every status change goes to the store owner's phone.

- Version: 1.0.0
- Joomla: 5.x and 6.x
- PHP: 8.1+
- JoomShopping: 5.x

## 1. Install

1. Download `pkg_whats360_js_alerts-1.0.0.zip` from the [latest release](https://github.com/whats360-api/whats360-joomshopping-plugin/releases/latest).
2. In Joomla admin open **System → Install → Extensions**.
3. Choose **Upload Package File**, pick the zip, click **Upload & Install**.
   If your host blocks uploads, use **Install from URL** with the release download link.
4. The package installs three extensions and enables both plugins:
   - `System - Whats360 JS Alerts` (settings and sending)
   - `JoomShopping - Whats360 Alerts` (bridge that listens to order events)
   - `com_whats360js` (message log)

Uninstalling removes all three and drops the log table.

## 2. Connect your device

1. In the Whats360 dashboard pick the WhatsApp device that should receive alerts.
2. Copy the **device token**, or the **webhook URL + secret** for your own gateway.
3. In Joomla open **System → Plugins → System - Whats360 JS Alerts**.

| Field | Value |
| --- | --- |
| Connection mode | Webhook or Device token |
| Webhook URL | Your endpoint, e.g. `https://api.whats360.live/webhook/send` |
| Device token | The token from your dashboard |
| Recipient number | Alert number in international format, no `+`, no spaces, e.g. `201001857793` |
| Send for statuses | Tick the statuses that should send a message |
| Message template | The text to send, with placeholders |

Click **Save**, then make sure the plugin is enabled.

## 3. Test it

In the plugin settings click **Send a test and show the answer**. A gateway reply in the log means the setup works.

## 4. Placeholders

| Placeholder | Replaced with |
| --- | --- |
| `{order_number}` | JoomShopping order number |
| `{order_id}` | Internal order ID |
| `{status}` | Status name in the order's language |
| `{status_code}` | Raw code (`P`, `C`, `O`, `S`, `F`, `X`, `R`) |
| `{customer_name}` | Customer name |
| `{customer_phone}` | Billing phone |
| `{customer_email}` | Billing email |
| `{total}` | Order total with currency |
| `{items}` | Item lines |
| `{store_name}` | Store name from Joomla global config |
| `{order_date}` | Order date |
| `{site_url}` | Store URL |

Example:

```
New order #{order_number}
Customer: {customer_name}
Total: {total}
Status: {status}
{items}
```

## 5. Statuses

| Code | Meaning |
| --- | --- |
| P | Pending |
| C | Confirmed |
| O | Paid |
| S | Shipped |
| F | Complete |
| X | Cancelled |
| R | Refunded |

## 6. Updates

The package registers its own update server, so new versions appear under **System → Update**:

`https://whats360-api.github.io/whats360-joomshopping-plugin/updates.xml`

If a new version does not show up, open **System → Update → Update Sites**, select *Whats360 Order Alerts for JoomShopping*, click **Purge Cache**, then **Find Updates**.

## 7. Troubleshooting

**Nothing arrives.**
1. The system plugin is enabled and a token is saved.
2. The recipient number is in international format, no `+` or spaces.
3. **Components → Whats360 Alerts → Log** lists every attempt; the response column says why a send failed.
4. The order status is ticked under *Send for statuses*.

**Duplicate messages.** Check the JoomShopping bridge plugin is enabled once, and that the status is not ticked in more than one alert plugin.

**Do customers see the messages?** No. They go to the recipient number you configure.

**Does it slow checkout?** The send runs after JoomShopping saves the order, and a gateway timeout never blocks the order. Failures are logged.

## 8. Support

- Issues: [GitHub issues](https://github.com/whats360-api/whats360-joomshopping-plugin/issues)
- [Arabic guide](../guide-ar/README.md)
- Website: [affiegy.com/whats360-plugins](https://affiegy.com/whats360-plugins/)

## 9. License

GNU General Public License version 2 or later. See [LICENSE.txt](../LICENSE.txt).
