# Listing text — Whats360 Order Alerts for JoomShopping Cart

Copy-paste blocks for the directory pages. Nothing here is published automatically: paste a block into the page yourself, in the field the heading names.

| Block | Where it goes |
|---|---|
| Short description | The one-line summary a directory shows in search results and at the top of the page |
| Long description | The body of the listing page |
| Feature bullets | The feature list, under the long description |
| Directory fields | Version, licence, platform and links, for the submission form |

## English

### Short description

```text
WhatsApp order alerts for JoomShopping on Joomla 5 and 6: every new order, status change, shipment and cancellation sent to the store owner's phone through your own Whats360 account, with your own template.
```

### Long description

```text
Whats360 Order Alerts sends a WhatsApp message to the store owner when something happens to a JoomShopping order.

Seven moments, one switch each: created, confirmed, paid, shipped, completed, cancelled and refunded. On a fresh install created, confirmed and shipped are on, so a new store never messages about a moment its owner did not choose.

The message text is your own, with twelve placeholders for the order's values: order number, customer name, total, currency, status, date, item count, payment method, customer phone, order link, store name and site name. An example template:

```
New order #{order_number}
Customer: {customer_name}
Total: {order_total}
Status: {order_status}
Items: {items_count}
{order_url}
```

Two connection modes: **Direct API** with your account token and device name, or **HookURL** with a receiving link you create in the dashboard.

A read-only message log shows every attempt, to which number, and what the gateway answered.

An AI button writes the message template for one moment and one language with your own Google Gemini key; it never sends and never saves.

Nothing is sent twice: each order event is logged with its status, so a repeated save does not resend the same alert.

Requirements: Joomla 5 or 6, JoomShopping 5.x, PHP 8.1 or later, and a Whats360 account with a token and a device (or an Incoming webhook).
```

### Feature bullets

```text
* Seven order moments with one switch each: created, confirmed, paid, shipped, completed, cancelled, refunded
* Your own template with twelve placeholders, one text per moment and per language
* Two connection modes: Direct API (token and device) or HookURL
* Read-only message log with the gateway's answer for every attempt
* Duplicate protection: a repeated save does not resend the same alert
* AI button that writes the template with your own Google Gemini key and never sends
* Self-hosted update server, so Joomla shows new versions
* Works with status changes made in the administrator as well as from the storefront
* GPL-2.0-or-later, free
```

### Directory fields

| Field | Value |
|---|---|
| Extension name | Whats360 Order Alerts for JoomShopping Cart |
| Element | `pkg_whats360_js_alerts` |
| Version | 1.0.0 |
| Joomla | 5 and 6 |
| PHP | 8.1 or later |
| Store | JoomShopping 5.x |
| Licence | GNU GPL v2 or later |
| JED listing | 18385 — submitted 11 December 2026, pending screening |
| Support | https://whats360.live/user/tickets |

---

## العربية

### وصف قصير

```text
تنبيهات طلبات واتساب لجوم شوبينج على جوملا 5 و6: كل طلب جديد وتغيير حالة وشحن وإلغاء يصل إلى هاتف صاحب المتجر عبر حساب Whats360 الخاص بك، بقالبك أنت.
```

### وصف طويل

```text
ترسل الإضافة رسالة واتساب إلى صاحب المتجر عندما يحدث شيء لطلب في جوم شوبينج.

وسبع لحظات، لكل واحدة مفتاح: إنشاء، تأكيد، دفع، شحن، إتمام، إلغاء، استرجاع. وفي التثبيت الجديد تكون الإنشاء والتأكيد والشحن مفتوحة، فالمتجر الجديد لا يراسل عن لحظة لم يخترها صاحبها.

ونص الرسالة نصك أنت، وفيه اثنا عشر متغيرًا لقيم الطلب: رقم الطلب واسم العميل والإجمالي والعملة والحالة والتاريخ وعدد الأصناف وطريقة الدفع وهاتف العميل ورابط الطلب واسم المتجر واسم الموقع. مثال قالب:

```
New order #{order_number}
Customer: {customer_name}
Total: {order_total}
Status: {order_status}
Items: {items_count}
{order_url}
```

وطريقتان للاتصال: **Direct API** بتوكن حسابك واسم الجهاز، أو **HookURL** برابط استقبال تنشئه في لوحة التحكم.

وسجل رسائل للقراءة فقط يعرض كل محاولة وإلى أي رقم وماذا أجابت البوابة.

وزر الذكاء الاصطناعي يكتب قالب الرسالة للحظة واحدة ولغة واحدة بمفتاحك من Google Gemini، ولا يرسل ولا يحفظ.

ولا يُرسل شيء مرتين: كل حدث طلب يُسجّل بحالته، فإعادة الحفظ لا تعيد نفس التنبيه.

المتطلبات: جوملا 5 أو 6، وجوم شوبينج 5.x، و PHP 8.1 أو أحدث، وحساب Whats360 بتوكن وجهاز (أو ويبهوك داخلي).
```

### نقاط المزايا

```text
* سبع لحظات للطلب بمفتاح لكل واحدة: إنشاء وتأكيد ودفع وشحن وإتمام وإلغاء واسترجاع
* قالبك أنت باثني عشر متغيرًا، ونص لكل لحظة ولكل لغة
* طريقتان للاتصال: Direct API (توكن وجهاز) أو HookURL
* سجل رسائل للقراءة فقط بردّ البوابة لكل محاولة
* حماية من التكرار: إعادة الحفظ لا تعيد نفس التنبيه
* زر ذكاء اصطناعي يكتب القالب بمفتاحك من Google Gemini ولا يرسل
* خادم تحديثات خاص، فتعرض جوملا الإصدارات الجديدة
* يعمل مع تغييرات الحالة من لوحة التحكم ومن واجهة المتجر
* رخصة GPL-2.0-or-later، مجانية
```

### بيانات صفحة الدليل

| الحقل | القيمة |
|---|---|
| اسم الامتداد | Whats360 Order Alerts for JoomShopping Cart |
| العنصر | `pkg_whats360_js_alerts` |
| الإصدار | 1.0.0 |
| جوملا | 5 و6 |
| PHP | 8.1 أو أحدث |
| المتجر | جوم شوبينج 5.x |
| الرخصة | GNU GPL الإصدار 2 أو أحدث |
| صفحة JED | 18385 — أُرسلت في 11 ديسمبر 2026 وهي قيد الفحص |
| الدعم | https://whats360.live/user/tickets |
