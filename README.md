# Better Notifications

A Thunderbird add-on that replaces the built-in new mail alerts with notifications you switch on or off per account and per folder.

Made for mailboxes you only connect to look into now and then while someone else takes care of them.

## Features

- Notifications per account, with an inherit, on or off override per folder
- Several messages arriving in one folder at once become one grouped notification (the threshold is configurable)
- Clicking a notification opens the message, or the folder for a grouped one
- Junk, trash, drafts, sent, archives, templates and outbox never notify

## Install

Requires Thunderbird 142 or newer.

1. Download `better-notifications.xpi` from the [GitHub releases](https://github.com/muuvmuuv/Thunderbird-Better-Notifications/releases).
2. In Thunderbird, open Add-ons and Themes, open the gear menu, choose “Install Add-on From File…”, and pick the file.
3. Turn off Thunderbird’s own alerts, or every message notifies twice: Settings › General › Email notifications, untick “Show an alert for new emails” and the sound option.

On macOS, notifications also need to be allowed for Thunderbird under System Settings › Notifications.

## Settings

Open the add-on’s options in Add-ons and Themes.

- **Notify by default**: applies to accounts you have not switched on or off yourself.
- **Group into one notification**: how many messages a folder must receive at once to get a single notification.
- Per account, **Notify**, plus **Notifications per folder** for overrides on single folders.

Every change applies right away.

## Privacy

The add-on uses the `accountsRead`, `messagesRead`, `notifications` and `storage` permissions, makes no network requests and collects no data.

## Limitations

- Local Folders do not report new mail, so POP accounts that use the global inbox do not notify.
- Notifications have no action buttons (mark as read, delete), because the add-on API does not support them.
- Settings are tied to Thunderbird’s internal account IDs. After recreating an account or switching profiles, set it up again.
- The unread count on the app icon always covers every account. Leaving accounts out of it would need an Experiment API, which Thunderbird is phasing out on the release channel.

## Development

- Load the add-on from source: Tools › Developer Tools › Debug Add-ons › Load Temporary Add-on, then pick `manifest.json`.
- Run the tests with `node --test`.
- To release, bump `version` in `manifest.json`, add its section to `CHANGELOG.md`, commit, then tag and push `v<version>`. The release workflow checks that tag and version match, runs the tests and attaches `better-notifications.xpi` to a GitHub release.
- Listing texts for addons.thunderbird.net are in `STORE.md`.

## License

[EUPL-1.2](LICENSE)
