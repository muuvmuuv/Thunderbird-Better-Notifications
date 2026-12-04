# Changelog

## 0.3.0 – 2026-12-04

- Removed the “Badge” checkbox per account. Leaving accounts out of the unread count on the app icon needs an Experiment API, and Thunderbird 161 ships a switch that disables every add-on with one, notifications included.
- Works with every Thunderbird from 142 on, without an upper limit, because the add-on no longer relies on Thunderbird internals.
- No longer asks for full access.

## 0.2.2 – 2026-10-28

- Declares Thunderbird 159 as the newest version it was tested with, because the badge filter relies on Thunderbird internals.

## 0.2.1 – 2026-10-28

First release.

- Notifications for new mail per account, with an inherit, on or off override per folder
- One grouped notification when several messages arrive in a folder at once, with a configurable threshold
- Clicking a notification opens the message, or the folder for a grouped one
- A “Badge” checkbox per account decides whether its unread mail counts on the app icon
- Requires Thunderbird 142 or newer
