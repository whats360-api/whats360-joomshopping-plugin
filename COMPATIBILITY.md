# Compatibility

| Component | Supported | Notes |
| --- | --- | --- |
| Joomla | 5.x, 6.x | Namespaced Joomla APIs only, no legacy `JText`/`JFactory`/`JHtml` calls. Update feed targets `(5\.|6\.)`. |
| PHP | 8.1 or newer | Typed properties and constructor promotion are used. |
| JoomShopping | 5.x (tested 5.11.1) | Listens to `onAfterCreateOrderFull`, `onOrderCreateAndSetStatus`, `onAfterChangeOrderStatus`, `onAfterChangeOrderStatusAdmin`, `onBeforeJshopOrderSaveOrderHistory`. |
| Joomla 3 / 4 | Not supported | JoomShopping itself no longer ships a J4 build; the plugin uses J5-style service providers. |
| HikaShop / J2Commerce / Phoca Cart | Not applicable | This package is the JoomShopping build only. |

Tested on Joomla 6.2.2, PHP 8.3, MariaDB 10.11, JoomShopping 5.11.1.
