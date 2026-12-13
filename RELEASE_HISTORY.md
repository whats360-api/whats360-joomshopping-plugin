# Release history

The release record for Whats360 Order Alerts for JoomShopping. Newest first. This record is never rewritten: a new version is added at the top, and an older entry is corrected only when a fact in it was wrong, with the correction stated.

| Version | Release date | Package | SHA-256 | What was run |
|---|---|---|---|---|
| 1.0.0 | December 10, 2026 | `pkg_whats360_js_alerts-1.0.0.zip` (151,106 bytes) | `03a9bd73daf5592c486a6aa3aa9b5d930603da9c5502b87c2120ac678d918e144` | Joomla 6.2.2 and 6.1.2 with JoomShopping 5.11.x: clean install, real order, alert sent, HTTP 200 with message id `3EB01D9CAD431FF2C61471` (order 00000008). Joomla 5.4.7 with JoomShopping 5.11.1: real order 00000001, alert sent, HTTP 200 with message id `3EB07B1A53FBD457887FCA`, template `default order_created/en`. Clean uninstall and reinstall from the same package. |

## Language-only package for JED review, 1.0.0

- Package: `pkg_whats360_js_alerts-1.0.0-langfix.zip`, 150,904 bytes, SHA-256 `9e7cf409f7602cd5f8527b1ac5e3346b51f048d49d14ca8634a9fde11cac8448`.
- What changed: one line, `packages/plg_system_whats360js-1.0.0.zip` -> `whats360js/language/en-GB/en-GB.plg_system_whats360js.ini` line 194. `PLG_SYSTEM_WHATS360JS_VAR_CUSTOMER_NAME` had unescaped double quotes around the word there; they are now single quotes, so Joomla reads the whole sentence. No PHP, XML, JS or manifest byte changed, the Arabic and Arabic-Egypt language files are untouched, and the version stays 1.0.0.
- JED Checker 3.4.0 on this exact file: Language files green (one finding before the fix), and green on license tag, XML manifests, XML file references, JEXEC security, PHP compatibility, security issues, error_reporting(0), base64 and JAMSS. Still flagged, exactly as in the released 1.0.0: PHP headers missing GPL notice 33, Update Server Requirement 1, Joomla Framework deprecated and unsafe 1.
- Not run on this build: install, order scenarios, store test, clean install and live receipt. The practical tests recorded in the table above belong to the released 1.0.0 build, not to this hash. The clean-install test was only partly possible then: the empty-database half was blocked by the single-database hosting account, and it is not claimed for either build.
- Download: a separate asset on the existing v1.0.0 release, `pkg_whats360_js_alerts-1.0.0-langfix.zip`, https://github.com/whats360-api/whats360-joomshopping-plugin/releases/download/v1.0.0/pkg_whats360_js_alerts-1.0.0-langfix.zip . The original asset `pkg_whats360_js_alerts-1.0.0.zip` stays at 151,106 bytes, SHA-256 `03a9bd73daf5592c486a6aa3aa9b5d930603da9c5502b87c2120ac678d918e144`; no tag was added and the update feed is unchanged.
- JED: listing 18385 is pending review. This package is the language-only build prepared for that review; the version stays 1.0.0.

## Joomla Extensions Directory

- Listing 18385, submitted 11 December 2026 as **Whats360 Order Alerts for JoomShopping Cart**, version 1.0.0, category JoomShopping extensions, free direct download, GPLv2 or later, compatibility J5 and J6 only, Update System declared.
- Status at submission: pending screening. Page: https://extensions.joomla.org/extension/extension-specific/joomshopping-extensions/whats360-order-alerts-for-joomshopping-cart/
- Status on 13 December 2026, read from the JED account: pending review. The listing carries version 1.0.0.
- The name carries "JoomShopping Cart" because JED's name check refuses "Whats360 Order Alerts for JoomShopping": a record with that exact name exists in JED's database, unpublished and not visible on this account.
- The submitted package is the release asset byte for byte (151,106 bytes, SHA-256 `03a9bd73daf5592c486a6aa3aa9b5d930603da9c5502b87c2120ac678d918e144`). The logo uploaded to the listing is the Whats360 mark at 1200 x 525, the same image the published HikaShop listing uses.

## Feed line

- Update feed targetplatform, as served by https://whats360-api.github.io/whats360-joomshopping-plugin/updates.xml: `<targetplatform name="joomla" version="(5\.|6\.)" />`
- The feed covers Joomla 5 and 6. The versions actually exercised with a real order are 6.2.2, 6.1.2 and 5.4.7.
