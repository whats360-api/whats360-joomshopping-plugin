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
   - `Whats360 Order Alerts for JoomShopping - system` (settings, sending and the log screen)
   - `Whats360 Order Alerts for JoomShopping - bridge` (the JoomShopping listener)
   - `Whats360 Order Alerts for JoomShopping` (com_whats360js, the message log)

Uninstalling removes all three and drops the log table.

## 2. Connect the plugin

1. In the Whats360 dashboard open **Developers** and copy the **Access Token**. The device name is the one the dashboard shows for the phone that should receive the alerts.
2. In Joomla open **System → Manage → Plugins**, filter for `Whats360`, and open **Whats360 Order Alerts for JoomShopping - system**.

| Field | Value |
| --- | --- |
| How messages leave this site | **Direct API** (account token + device) or **HookURL** (a receiving link you created) |
| API token | The access token from the dashboard. It is stored hidden and is never shown again on the screen. |
| Device | The device name the dashboard shows, for example `whats360user` |
| HookURL | HookURL mode only: the receiving link of an **Incoming** webhook in the dashboard |
| HookURL secret | Optional. Sent as the `X-Hook-Secret` header. |
| Recipient number(s) | One or more numbers, one per line or separated by commas, international format, no `+`, no spaces, e.g. `201030741766`. `{customer_phone}` is allowed. |
| Messages | One box for every order moment and every language. A box you leave empty sends the text the package ships, shown greyed inside the box. |
| AI drafts | Optional, on its own tab. Turn it on, paste your own Google Gemini key, and press **Write a draft** to fill one message box. It never sends a message and never saves the form. |
| Send when an order is created / confirmed / shipped / delivered / cancelled / refunded | **Yes** or **No**, one switch per moment |

On a fresh install **created**, **confirmed** and **shipped** are already **Yes**. **Delivered**, **cancelled** and **refunded** start at **No**, so a new install never messages about a moment the owner did not choose.

Click **Save**, then make sure the plugin is enabled.

### Write a draft with AI

AI drafts are off by default. On the **AI drafts** tab set **AI drafts** to **Yes**, paste your own key from Google AI Studio, pick a model, and press **Save**.

Then, still on that tab, pick the order moment, the tone and the language. The line under the three boxes names the box the draft will fill, for example *Order created - ar-EG*, and that is the box the alert is sent from. Press **Write a draft**: the text goes into that box on the **Templates** tab, the screen switches there and opens it, and you read it and change it before saving.

A box that already holds text is never replaced silently: the screen says so and asks first. If Google returns no text, the screen says the draft failed and nothing is written.

## 3. Test it

In the plugin settings click **Send a test and show the answer**. It needs at least one recipient number: with none saved it answers *Add a recipient number first* and sends nothing. A reply carrying the service's own body means the setup works, and the attempt appears in the log like every other send.

## 4. Placeholders

| Placeholder | Replaced with |
| --- | --- |
| `{order_number}` | JoomShopping order number |
| `{customer_name}` | Customer name (a language fallback when the order has none) |
| `{order_total}` | Order total with its currency, two decimals |
| `{order_currency}` | Currency code only |
| `{order_status}` | Status name as the shop shows it |
| `{order_date}` | Order date in the site's date format |
| `{items_count}` | Number of items in the order |
| `{payment_method}` | Payment method name |
| `{customer_phone}` | Customer phone from the order |
| `{order_url}` | Link to the order |
| `{store_name}` | Store name from Joomla global config |
| `{site_name}` | Same as `{store_name}` (kept for older templates) |

Example:

```
New order #{order_number}
Customer: {customer_name}
Total: {order_total}
Status: {order_status}
Items: {items_count}
{order_url}
```

## 5. Statuses

JoomShopping's statuses map to the six alert moments:

| JoomShopping status | Alert moment |
| --- | --- |
| New order, before any status is set | created |
| Pending | no alert (there is no switch for it) |
| Confirmed, Paid | confirmed |
| Shipped | shipped |
| Complete, Delivered | delivered |
| Cancelled | cancelled |
| Refunded | refunded |

A shop that renamed its statuses is still matched by the words it uses (English, German or Arabic). A status the plugin cannot place writes a skipped row that says so, instead of sending the wrong message.

## 6. Updates

The package registers its own update server, so new versions appear under **System → Update**:

`https://whats360-api.github.io/whats360-joomshopping-plugin/updates.xml`

If a new version does not show up, open **System → Update → Update Sites**, select *Whats360 Order Alerts for JoomShopping*, click **Purge Cache**, then **Find Updates**.

## 7. Troubleshooting

**Nothing arrives.**
1. The system plugin is enabled and the token and device are saved (or the HookURL is).
2. The recipient number is in international format, no `+` or spaces.
3. **Components → Whats360 Order Alerts → Message log** lists every attempt, newest first. The reason column says why nothing was sent; the response column holds the service's own answer.
4. The switch for that moment is set to **Yes**.

**Duplicate messages.** Check the bridge plugin is enabled once, and that the same moment is not switched on in more than one alert plugin.

**Do customers see the messages?** No. They go to the recipient number you configure.

**Does it slow checkout?** The send runs after JoomShopping saves the order, and a gateway timeout never blocks the order. Failures are logged.

## 8. Support

- Issues: [GitHub issues](https://github.com/whats360-api/whats360-joomshopping-plugin/issues)
- [Arabic guide](../guide-ar/README.md)
- Website: [affiegy.com/whats360-plugins](https://affiegy.com/whats360-plugins/)

## 9. License

GNU General Public License version 2 or later. See [LICENSE.txt](../LICENSE.txt).
