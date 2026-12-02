# EASA Web Logbook

[Web Logbook](https://github.com/vsimakhin/web-logbook) by Vladimir Simakhin, with cloud sync added in
[felipefc10/web-logbook](https://github.com/felipefc10/web-logbook/tree/sync): this add-on and the Android app
keep the same logbook through Firebase Firestore. Either side works offline; changes go out when it is back online.

## Data

The logbook lives in this add-on's config folder (`/addon_configs/<id>_easa_logbook/`), so Home Assistant
backups include it. On the first start the add-on copies `web-logbook.sql` and the HTTPS certificate from the
old location `/share/easa_web_logbook/` (that copy is left untouched). Without an old certificate it creates
a self-signed one for `homeassistant` and `homeassistant.local`, plus the addresses in **Extra certificate
addresses** (put the Home Assistant LAN IP there if you open it by IP).

## Sync

1. Fill in the Firebase options (API key and project ID from the Firebase project, and the Google client of
   type "TVs and Limited Input devices") and restart the add-on.
2. Open the web interface, go to **Settings** and press **Sign in with Google**. Enter the code shown at the
   Google address, with the same Google account as the phone.

Edits made on two devices before they synced show as a conflict on both. The newer edit stays in the
logbook; the Cloud sync part of Settings shows both versions so you can keep the other one.

Before its first sync the add-on saves a copy of the database next to it (`web-logbook.sql.pre-sync-*.sql`).
