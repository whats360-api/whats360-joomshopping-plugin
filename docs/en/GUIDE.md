# Whats360 Order Alerts for JoomShopping Cart — user guide

Version **1.0.0** · Joomla 5.x and 6.x · PHP 8.1 or later (tested on 8.3) · GNU GPL v2 or later

Repository: https://github.com/whats360-api/whats360-joomshopping-plugin · Package: `pkg_whats360_js_alerts-1.0.0.zip`

العربية: [docs/ar/GUIDE.md](../ar/GUIDE.md) · Listing text: [docs/LISTING.md](../LISTING.md)

---

## 1. What it does and who it is for

Whats360 Order Alerts sends a WhatsApp message to the store owner when a JoomShopping order is created, confirmed, paid, shipped, completed, cancelled or refunded. The text is built from your own template, with placeholders for the order's values, and it leaves from your own Whats360 account.

It is for the shop owner who wants each order moment on their phone without opening the admin, and for the team that needs a record of what was sent, to which number, and what the gateway answered. The plugin listens to JoomShopping order events and never changes an order, a price or a status.

## 2. Requirements

| Requirement | Value |
|---|---|
| Joomla | 5.x or 6.x (tested on 6.2.2) |
| JoomShopping | JoomShopping 5.x (tested with 5.11.1) |
| PHP | 8.1 or later (tested on 8.3) |
| Whats360 account | Required: its API token and a connected device, or an Incoming webhook address in HookURL mode |
| Access | A Joomla administrator who can install extensions and enable plugins |

## 3. Installation, step by step

1. In the Joomla administrator open **System**, **Install**, **Extensions**.
2. On the **Upload Package File** tab, drag `pkg_whats360_js_alerts-1.0.0.zip` into the box, or press **Browse for file** and choose it, then install.
3. Joomla answers with the extensions it installed. Confirm they are all there under **System**, **Manage**, **Extensions**, searching for `whats360`.
4. Open **System**, **Manage**, **Plugins**, find the settings plugin and check its status is **Enabled**.
5. Open the settings screen: **System**, **Manage**, **Plugins**, filter for `Whats360`, open **System - Whats360 JS Alerts**.
6. Fill in the token and the device (or the HookURL), add at least one recipient number, write the message, switch on the events you want, and save.
7. Press **Send a test and show the answer** and read the answer.

The installer adds these pieces:

| Extension | Type | What it is |
|---|---|---|
| `plg_system_whats360js` | system plugin | The settings screen, the send path and the log |
| `plg_jshoppingorder_whats360jsb` | JoomShopping bridge | Listens to JoomShopping order events and hands them to the system plugin |
| `com_whats360js` | component | The message log screen under Components |

## 4. Every setting, and what it changes

Settings live on one screen. Each table below is one tab of that screen.

### Plugin tab: connection

The values that decide whether a message can leave the site.

| Setting | Type | Default | What it changes |
|---|---|---|---|
| How messages leave this site | list | Direct API | **Direct API** sends with the account token and the device name. **HookURL** posts to a receiving link you created in the dashboard and needs no token. |
| API token | password | empty | The access token from the dashboard. Stored hidden and never shown again on the screen. |
| Device | text | empty | The device name the dashboard shows, for example `whats360user`. |
| HookURL | URL | empty | HookURL mode only: the receiving link of an **Incoming** webhook in the dashboard. |
| HookURL secret | password | empty | Optional. Sent as the `X-Hook-Secret` header. |
| Recipient number(s) | textarea | empty | One or more numbers, one per line or separated by commas, international format, no `+`, no spaces, for example `201030741766`. `{customer_phone}` is allowed. |
| Send a test and show the answer | button | none | Sends one real message and shows the gateway's answer. It needs at least one recipient number: with none saved it answers *Add a recipient number first* and sends nothing. |

### Plugin tab: moments

One switch per order moment. On a fresh install created, confirmed and shipped are on; delivered, cancelled and refunded start off.

| Setting | Type | Default | What it changes |
|---|---|---|---|
| Send when an order is created | Yes / No | Yes | Sends when JoomShopping creates the order. |
| Send when an order is confirmed | Yes / No | Yes | Sends when the order moves to the confirmed status. |
| Send when an order is shipped | Yes / No | Yes | Sends when the order moves to shipped. |
| Send when an order is delivered | Yes / No | No | Sends when the order moves to delivered. |
| Send when an order is cancelled | Yes / No | No | Sends when the order is cancelled. |
| Send when an order is refunded | Yes / No | No | Sends when the order is refunded. |

### Templates tab

One box for every order moment and every language. A box left empty sends the text the package ships, shown greyed inside the box.

| Setting | Type | Default | What it changes |
|---|---|---|---|
| Messages | one box per moment and language | the text shipped with the package | The text sent for that moment in that language. Placeholders: `{order_number}`, `{customer_name}`, `{order_total}`, `{order_currency}`, `{order_status}`, `{order_date}`, `{items_count}`, `{payment_method}`, `{customer_phone}`, `{order_url}`, `{store_name}`, `{site_name}`. |

### AI drafts tab

Optional. It fills one message box and stops: it never sends and never saves the form.

| Setting | Type | Default | What it changes |
|---|---|---|---|
| AI drafts | Yes / No | No | Turns on the **Write a draft** button. |
| Google Gemini API key | password | empty | Your own key from Google AI Studio. Used only when you press the button. |
| Moment, tone and language | lists | the first moment, friendly, the site language | Choose which moment's box the draft fills, in which tone and which language. The line under the boxes names the box it will fill, for example *Order created - ar-EG*. |
| Write a draft | button | none | Writes the draft into that moment's box, switches to the Templates tab and opens it for you to read and edit. A box that already holds text is never replaced silently: the screen says so and asks first. |

### Placeholders

| Placeholder | Replaced with |
|---|---|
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
| `{site_name}` | Same as `{store_name}`, kept for older templates |

Example:

```
New order #{order_number}
Customer: {customer_name}
Total: {order_total}
Status: {order_status}
Items: {items_count}
{order_url}
```

### Statuses

JoomShopping's statuses map to the six alert moments:

| JoomShopping status | Alert moment |
|---|---|
| New order, before any status is set | created |
| Pending | no alert (there is no switch for it) |
| Confirmed, Paid | confirmed |
| Shipped | shipped |
| Complete, Delivered | delivered |
| Cancelled | cancelled |
| Refunded | refunded |

A shop that renamed its statuses is still matched by the words it uses (English, German or Arabic). A status the plugin cannot place writes a skipped row that says so, instead of sending the wrong message.

## 5. Connecting WhatsApp

Three things have to be true before a message can go out: a Whats360 account with a token, a device on that account that is connected to a phone, and at least one recipient number. This section does them in order.

1. Sign in at https://whats360.live/user/ and copy the **API token** from the account. Treat it like a password: anyone who has it can send from your account.
2. Open the settings screen: **System**, **Manage**, **Plugins**, filter for `Whats360`, open **System - Whats360 JS Alerts**.
3. Leave **Service address** at its default and **How messages leave this site** on **Direct API**.
4. Paste the token into **API token**. The box is blank on load even when a token is saved; the line under it says whether a value is stored. Leave it empty to keep the saved one.
5. Type the device into **Device**. It is the device the dashboard shows for the phone that should send; a device has to be connected to a phone once, with the pairing code in the dashboard, and after that it stays connected.
6. Add the numbers that receive the alert in **Recipients**, one per line or separated by commas, with the country code and no leading zero (for example `201030741766`). `{customer_phone}` on a line of its own adds the number on the order.
7. Press **Save**, then press **Send a test and show the answer**. The answer is the service's own reply: `success: true` and a `chat_jid` means it went out. The test costs one message on your plan and is logged like any other send.
8. If you would rather not keep a token on the site, use HookURL mode instead: create an **Incoming** webhook in the dashboard, paste its link into **HookURL**, set its **Field Mapping** to the top-level fields `phone`, `message` and `name`, and put `{{message_field}}` in its **WhatsApp auto reply** box. A link with no webhook behind it answers 200 and sends nothing.

### The business number

Messages leave from the WhatsApp number of the **device** you saved, not from a number the plugin invents, so the recipient sees a line they may already know: the shop's own number. The plugin never changes the number and never asks a customer to message you; it only sends from the device. To send from a different number, create and connect a second device on the account, paste its value into **Device**, and save. One site sends from one device at a time.

### One real order, end to end

1. Switch on one event only: **order created**. Leave the other five off so the test is unambiguous.
2. Place one small real order from the storefront, not from the administrator's order screen, the first time.
3. Watch the phone behind the device. The message should arrive within seconds, with the order number and the total filled in.
4. Open **Components**, **Whats360 Alerts**, **Log**. The newest row should read `sent` with a 2xx HTTP code, the exact text that went out and the service's answer.
5. Change the order's status to a moment you switched on, and confirm the matching event wrote its own row.
6. Fire the same event again, or save the order twice: the second row must be `skipped` with the reason that says it was already sent. That is the duplicate guard proving itself.

## 6. Five-minute test checklist

Run this before you tell anyone the shop is live. Each line is something you can see for yourself; tick it only when you have seen it.

| # | Check | What you should see |
|---|---|---|
| 1 | The package is installed and the plugins are enabled | **System**, **Manage**, **Plugins** shows the Whats360 plugins with a green tick |
| 2 | The token is saved | The line under the token box says a value is saved |
| 3 | A device is saved, and it is connected | **Device** holds a value and the dashboard shows the device connected |
| 4 | At least one recipient is a full international number | **Recipients** holds a number with its country code and no leading zero |
| 5 | Only the events you want are on | The switches match what the shop should announce |
| 6 | The test button answers with the service's own reply | **Send a test and show the answer** shows `success: true` and the number it went to |
| 7 | The test message arrived on the phone | One real message, in the language you expect |
| 8 | One real order produced one message | The phone received it with the order number and total |
| 9 | The log row says `sent` | **Components**, **Whats360 Alerts**, **Log**, newest row: `sent`, HTTP 2xx |
| 10 | A repeat of the same event did not send twice | A `skipped` row whose reason says it was already sent |

If a line fails, read the log first: the row names the reason in words. Section 8 maps the usual reasons to a fix.

## 7. FAQ

**Which order events does the bridge listen to?**

`onAfterCreateOrderFull`, `onOrderCreateAndSetStatus`, `onAfterChangeOrderStatus`, `onAfterChangeOrderStatusAdmin` and `onBeforeJshopOrderSaveOrderHistory`. That is how a status change made in the administrator fires the same alert as one made by the customer.

**Does it work on Joomla 4?**

No. JoomShopping itself no longer ships a Joomla 4 build, and the plugin uses J5-style service providers. Joomla 5 and 6 are the supported versions.

**Will a customer see these messages?**

No, unless you put `{customer_phone}` in the recipients. Messages go to the recipient numbers you configure, normally the store owner's.

**Which store does this work with?**

This package is the JoomShopping build. It reads JoomShopping order events only; the other stores in the family have their own packages.

**Do I need a token?**

In Direct API mode, yes: the token and the device. In HookURL mode you need an Incoming webhook instead and no token at all.

**What is the difference between Direct API and HookURL?**

Direct API sends straight to the Whats360 service with your token and device. HookURL posts to an Incoming webhook you created in the dashboard; it needs no token, but it needs the webhook, its field mapping and its auto reply set correctly.

**Can the same order send twice?**

No. The plugin remembers what it sent for each order, event and number, and a repeat is written to the log as `skipped` instead of sending a second copy.

**Does it slow the checkout down?**

The send happens after the store has finished saving the order, and a service that hangs cannot cancel the order: the store has already stored it. A failure is written to the log and nothing else.

**Does the plugin change anything in the store?**

No. It reads order events and order values and sends a message. It never changes an order, a price, a status or a customer record.

**Is the token safe?**

It is stored in the extension parameters, never written to the log, and stripped out of any service answer before the row is saved.

**How does the site get a new version?**

The package declares a Joomla update server, so new versions appear under **System**, **Update**, **Extensions** like any other extension.

## 8. Troubleshooting

Start at the log: **Components**, **Whats360 Alerts**, **Log**

| What you see | What it means | The fix |
|---|---|---|
| Nothing arrived, and the log has no row at all | The event switch is off, or the plugin is disabled | Turn the switch on; check the plugin's status under **System**, **Manage**, **Plugins** |
| A `skipped` row says the token or the device is empty | A setting the send needs is empty | Fill the token and the device on the settings screen and save |
| A `skipped` row says no recipient number is set | **Recipients** is empty | Add at least one number with its country code |
| A `skipped` row says the number is not valid | A local number with a leading zero, or fewer than eight digits | Use the international form, for example 201012345678 |
| A `skipped` row says the message was already sent | The duplicate guard doing its job | Nothing to do |
| `failed` with HTTP 401 or 403 | The service refused the token | Copy the current token from the dashboard, paste it, save, test |
| `failed` with HTTP 429 | A rate or plan limit was reached | Wait, and check the plan in the account |
| `failed` with HTTP 404 | Usually a wrong service address, or a device that does not exist on the account | Check both |
| `failed` with HTTP 0 | The request never completed: no outbound HTTPS, a firewall or DNS on the server | Ask the host to allow outbound HTTPS to whats360.live |
| `failed` with HTTP 5xx | A problem on the service side | The message was not sent; the next firing of that event tries again |
| The test says the link answered but nothing arrived | A receiving link with no Incoming webhook behind it answers 200 and sends nothing | Check the webhook exists, its field mapping is `phone`, `message` and `name`, and its auto reply holds `{{message_field}}` |
| The AI button does nothing | AI drafts are off, no Gemini key is saved, or Google refused the request | Read the sentence it shows; the rest of the plugin keeps working either way |

## 9. Notes for this version

This is the first release, 1.0.0. The JED listing 18385 was submitted on 11 December 2026 and is pending screening; until it is approved, the release on this repository is the only place the package is published. The package registers its own update server, so a site that installs 1.0.0 is offered later versions under **System**, **Update**.

## 10. Support and licence

Whats360 Order Alerts for JoomShopping Cart is free software under the GNU General Public License, version 2 or later, with no warranty. Using it means using the Whats360 service, which has its own plan, terms and refund policy.

- Account and dashboard: https://whats360.live/user/
- Open a ticket: https://whats360.live/user/tickets
- WhatsApp support: 201030741766 ([start a chat](https://wa.me/201030741766))
- Terms: https://affiegy.com/whats360-terms/
- Privacy policy: https://whats360.live/privacy

Download: https://github.com/whats360-api/whats360-joomshopping-plugin/releases/latest

Update feed: https://whats360-api.github.io/whats360-joomshopping-plugin/updates.xml
