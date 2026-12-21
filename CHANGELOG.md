# Changelog

## [1.0.5] - 2026-12-20

Tested on Zen Cart 2.0.2, 2.1.1 and 2.2.3, which are now in the manifest's list of supported versions. Nothing changes on the storefront, in the emails or in the settings.

### Changed

- The author name is now myZenCartZone.com (dbltoe), in place of My Zen Cart Host (dbltoe): in the manifest (the Author line in Plugin Manager) and in the README's byline and License statement.
- The manifest now carries the plugin's Plugins Library ID, so Plugin Manager can show when a newer version is available.

Upgrading: put the v1.0.5 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager. Your settings, records, scheduler key and link secret are kept.

## [1.0.4] - 2026-11-27

On Zen Cart 2.1 and later nothing changes on the storefront, in the emails or in the settings.

### Fixed

- **Zen Cart 2.0.x: the storefront failed with the plugin installed.** Every storefront page answered HTTP 500 (`Class "AbandonedCartsCartObserver" not found` in the debug log), because Zen Cart 2.0.x never loaded the cart observer's file. The admin was not affected. Every earlier version, 1.0.0 through 1.0.3, has this fault on Zen Cart 2.0.x; Zen Cart 2.1 and later were never affected.

### Changed

- **readme.html is replaced by README.md.** The ReadMe button in Plugin Manager opens it inside the admin, for superusers only, in its own window (`index.php?cmd=abandoned_carts_readme`); it is no longer a public file under `zc_plugins/`. The same README.md is at the root of the download.

Upgrading: put the v1.0.4 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager. Your settings, records, scheduler key and link secret are kept.

## [1.0.3] - 2026-10-27

Plugin Manager only. Nothing changes on the storefront, in the emails or in the settings.

### Changed

- New Settings button in Plugin Manager. Once the plugin is installed, its info panel has a Settings button that opens Configuration > Abandoned Carts directly. It isn't shown before Install or after Uninstall, and it works on every supported release (v1.5.8 through v3.0.0): the installer saves the panel again at Install, Upgrade and Uninstall, because v1.5.8, v2.0 and v2.1 otherwise keep the panel they saw first.
- The buttons are one row: ReadMe | Settings | Forum Thread | GitHub. "Read Me" is now "ReadMe" and "Forum Support Thread" is now "Forum Thread". The buttons are a little narrower (8px side padding, 4px gaps), so all four fit on one line from a 1366px-wide window up and the Author line stays where it was.

## [1.0.2] - 2026-10-05

### Added

- Ask Guests Before Reminding? (off by default). When on, One Page Checkout shows a guest an "Email me a reminder if I leave items in my cart." checkbox in the contact block, never ticked for them, drawn by a script at `NOTIFY_FOOTER_END` and posted with OPC's own guest Save. Only a guest who ticks it is recorded and reminded; unticking and saving again deletes their record. With E-Mail Only Newsletter Subscribers? on, the tick is the guest's consent. Wording: `ABANDONED_CARTS_OPT_IN_LABEL`.
- Every reminder says "This email is an advertisement from (store)." above the unsubscribe line, CAN-SPAM's ad disclosure (`ABANDONED_CARTS_EMAIL_AD_NOTICE`).
- The readme's law section covers Australia (Spam Act 2003) beside the EU, UK and Canada.

### Changed

- Nothing is kept about a shopper the settings say can't be emailed. With E-Mail Guests? off, a guest's email and cart were still recorded (never emailed); now they aren't. Likewise a customer who isn't subscribed under E-Mail Only Newsletter Subscribers?. A record the settings rule out by send time (a setting changed since) is deleted with its history, not marked Not Emailed; the scheduler report counts these as "Deleted, not to be emailed under your settings".
- The cart table gains `opted_in`, added on upgrade.

Thanks to mprough for the review in the support thread.

## [1.0.1] - 2026-10-05

### Changed

- Plugin Manager's info box links the Abandoned Carts support thread on the Zen Cart forum, and so does the readme's Support section, with the GitHub repository beside it.

### Fixed

- The readme said Abandoned Carts Pro puts its coupon in the last reminder. Pro puts it in the reminder you choose (Coupon in Reminder Number).

Nothing else changed: no code, settings, data or emails. Upgrade in Plugin Manager: upload the v1.0.1 folder beside v1.0.0, click Upgrade, then Upgrade again on the confirmation screen.

## [1.0.0] - 2026-10-05

First release.

- Records a cart once the shopper can be emailed: a customer with an account, or a One Page Checkout guest who saved their contact details (OPC 2.3.6 through 2.7.0). Anonymous carts are never stored.
- One automatic reminder per cart, a set number of hours after the last cart change, sent by a scheduler (`main_page=abandoned_carts_cron&key=...`) from a cron job or an outside cron service.
- Before each send: too old, unsubscribed, ordered since (any payment path), guest and newsletter-only settings, minimum value, and a wait while the shopper is still browsing.
- Return to Your Cart link that restores the exact cart; one-click unsubscribe (link and RFC 8058 headers); postal address on every email; HTML for guests.
- Customers > Abandoned Carts with the scheduler's health, a 30-day summary, every cart's items and history, and Stop Reminders.
- Records purged after Keep Cart Records days; uninstall keeps or deletes the data as you choose, and keeps the scheduler key and link secret with it.
- Preview Email definition for the reminder.
- Hooks for Abandoned Carts Pro: up to three reminders, step wording, a coupon (`NOTIFY_ABANDONED_CARTS_BEFORE_COMPOSE`, `NOTIFY_ABANDONED_CARTS_SCHEDULER_END`).

[1.0.5]: https://github.com/dbltoe/Abandoned_Carts/releases/tag/v1.0.5
[1.0.4]: https://github.com/dbltoe/Abandoned_Carts/releases/tag/v1.0.4
[1.0.3]: https://github.com/dbltoe/Abandoned_Carts/releases/tag/v1.0.3
[1.0.2]: https://github.com/dbltoe/Abandoned_Carts/releases/tag/v1.0.2
[1.0.1]: https://github.com/dbltoe/Abandoned_Carts/releases/tag/v1.0.1
[1.0.0]: https://github.com/dbltoe/Abandoned_Carts/releases/tag/v1.0.0
