# Changelog

## 0.10.2-beta.1

- The guest page is built on the Home Assistant 2026.12.3 frontend.

## 0.10.1-beta.1

- The guest page is built on the Home Assistant 2026.12.1 frontend.

## 0.10.0-beta.11

- The guest page is built on the Home Assistant 2026.12.0 frontend.

## 0.10.0-beta.10

- Pictures from Home Assistant's media folder (`media-source://media_source/local/…`) show on guest dashboards. Before, guests got an empty card.

## 0.10.0-beta.9

- The guest page is built on the Home Assistant 2026.12.0b2 frontend, meant for that Home Assistant beta; on an older Home Assistant some cards may not work.
- The guest page fits the screen on phones again; since 0.10.0-beta.7 it was shown at desktop width and looked tiny.

## 0.10.0-beta.8

- Guests see the release notes of update entities again on Home Assistant 2026.12.
- The new timer list card works for guests: they see the timers of a timer list on their dashboard and can start, pause, cancel and change them.
- Cards and badges that take their entities from the energy settings are hidden from guests and listed as issues on the admin page, as energy cards already were: the power, water and gas Sankey cards, the power sources graph, the power, water and gas total badges and the home summary card for energy. Before, guests saw them empty.

## 0.10.0-beta.7

- The guest page is built on the Home Assistant 2026.12.0b2 frontend, meant for that Home Assistant beta; on an older Home Assistant some cards may not work.

## 0.10.0-beta.6

- The guest page is built on the Home Assistant 2026.11.0 frontend.

## 0.10.0-beta.5

- The guest page is built on the Home Assistant 2026.11.0b0 frontend, meant for that Home Assistant beta; on an older Home Assistant some cards may not work.

## 0.10.0-beta.4

- A guest's companion app logins have their own view on the Guests tab
  ("Companion apps"), with the app version and when each device signed in.
  "Sign out" asks first and says what happens: the app on that device has
  to sign in again, the guest account stays.

## 0.10.0-beta.3

- On a phone the Guests tab of the admin page is a list like the Dashboards
  tab: tap a guest to see its details and buttons.
- Copying a login link works when the admin page is opened over plain http,
  and the link button shows a check mark once the link is copied.

## 0.10.0-beta.2

- The guest page is built on the Home Assistant 2026.10.4 frontend.
- Login links now sign guests in on the guest page.

## 0.10.0-beta.1

First beta of the coming 0.10.0. It includes everything from the 0.9.0 betas.

- Guests can get a login link on the Guests tab: it signs them in without
  username and password, as often as needed, while the account is active.
  "New link" or "Remove link" stops the old one. Turn it into a QR code with
  any QR tool. The link needs a guest page update that follows in a later
  beta; until then it opens the normal login.
- "Switch off automatically" on a guest switches the account off at a date
  and time you pick, for example after a babysitting evening. The guest is
  signed out right then.

## 0.9.0-beta.4

- The guest page is built on the Home Assistant 2026.10.1 frontend.

## 0.9.0-beta.3

- The guest page is built on the Home Assistant 2026.10.1 frontend.

## 0.9.0-beta.2

- Camera pictures, live streams and media player covers now show in the
  companion app too.
- The dashboard's menu in the companion app has "App settings", which opens
  the app's own settings, for example to switch to another server.

## 0.9.0-beta.1

First beta, the coming 0.9.0. It runs beside the stable app: own guests,
dashboards and Home Assistant user, guest port 3124 (Configuration tab).

- Guests can use the Home Assistant companion app. Switch on "Allow the
  companion app" on the Settings tab: guests then add Guest Assistant as a
  server in the app, sign in with their guest account and see their
  dashboard there. Sensors, location and notifications from the app are not
  used. It is off by default, because Guest Assistant then answers the app
  like a Home Assistant server would.
- Widgets, device controls and watch faces of the app can be allowed per
  dashboard (Dashboards tab, "Widgets in the companion app"). They only
  offer the entities of that dashboard.
- "Show in the app's server list on this network" announces Guest Assistant
  on the local network, so the app lists it under the app name. The
  Settings tab also shows a link that opens the app with Guest Assistant
  filled in.
- The Guests tab lists the phones a guest signed in with the app on; each
  one can be signed out there.
- The app uses host networking, which announcing on the local network
  needs. The guest port is set on the Configuration tab ("Guest port")
  instead of under "Network".
- A port that is already in use no longer crashes the app: the admin page
  and a notification in Home Assistant say which port and how to change it.

