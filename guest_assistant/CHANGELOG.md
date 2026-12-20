# Changelog

## 0.10.3

- The guest page is built on the Home Assistant 2026.12.3 frontend.

## 0.10.2

- The guest page is built on the Home Assistant 2026.12.1 frontend.

## 0.10.1

- The guest page is built on the Home Assistant 2026.12.0 frontend.

## 0.10.0

Everything from the 0.9.0 and 0.10.0 betas comes to the stable app.

**Before you update:** the app now uses host networking, so the guest port
is set on the Configuration tab under "Guest port" instead of under
"Network". It stays 3123. If you had changed it under "Network", set your
port again under "Guest port" after the update and restart the app,
otherwise guests find the guest page on 3123.

- The guest page is built on the Home Assistant 2026.12.0 frontend.
- Guests can use the Home Assistant companion app. Switch on "Allow the
  companion app" on the Settings tab: guests then add Guest Assistant as a
  server in the app, sign in with their guest account and see their
  dashboard there, including camera pictures, live streams and media
  player covers. Sensors, location and notifications from the app are not
  used. It is off by default, because Guest Assistant then answers the app
  like a Home Assistant server would.
- Widgets, device controls and watch faces of the app can be allowed per
  dashboard (Dashboards tab, "Widgets in the companion app"). They only
  offer the entities of that dashboard.
- "Show in the app's server list on this network" announces Guest Assistant
  on the local network, so the app lists it under the app name. The
  Settings tab also shows a link that opens the app with Guest Assistant
  filled in.
- A guest's companion app logins have their own view on the Guests tab
  ("Companion apps"), with the app version and when each device signed in.
  "Sign out" asks first: the app on that device has to sign in again, the
  guest account stays.
- Guests can get a login link on the Guests tab: it signs them in without
  username and password, as often as needed, while the account is active.
  "New link" or "Remove link" stops the old one. Turn it into a QR code with
  any QR tool.
- "Switch off automatically" on a guest switches the account off at a date
  and time you pick, for example after a babysitting evening. The guest is
  signed out right then.
- On a phone the Guests tab of the admin page is a list like the Dashboards
  tab: tap a guest to see its details and buttons. Copying a login link
  works when the admin page is opened over plain http too.
- Guests see the release notes of update entities again, and the new timer
  list card works for them: they can start, pause, cancel and change the
  timers on their dashboard.
- Cards and badges that take their entities from the energy settings are
  hidden from guests and listed as issues on the admin page, as energy cards
  already were: the power, water and gas Sankey cards, the power sources
  graph, the power, water and gas total badges and the home summary card for
  energy. Before, guests saw them empty.
- Pictures from Home Assistant's media folder
  (`media-source://media_source/local/…`) show on guest dashboards. Before,
  guests got an empty card.
- A port that is already in use no longer crashes the app: the admin page
  and a notification in Home Assistant say which port and how to change it.

## 0.8.4

- The guest page is built on the Home Assistant 2026.11.3 frontend.

## 0.8.3

- The guest page is built on the Home Assistant 2026.11.1 frontend.

## 0.8.2

- The guest page is built on the Home Assistant 2026.10.2 frontend.

## 0.8.1

- The guest page is built on the Home Assistant 2026.10.1 frontend.

## 0.8.0

- Guests can add the guest page to their home screen as an app, with the
  Guest Assistant icon. On Android and desktop this needs the guest port
  behind HTTPS; on an iPhone it is Share → "Add to Home Screen". The app
  also opens when Guest Assistant is out of reach and reconnects on its own.
- New "App name" on the Settings tab: the name under the app's icon. Set it
  before guests install the app; an iPhone keeps the name it was added with.
- After an update, open guest pages and installed apps reload onto the new
  version on their own. Pages opened before 0.8.0 need one manual reload.
  The guests' settings dialog shows the version.
- Browsers keep the guest page's files and only download them again when
  they change, so the page loads faster.
- Map cards on guest dashboards get the map worker they need again; the
  guest page was missing it since 0.7.1.

## 0.7.2

- Guests now open port 3123 instead of 3001. Check the port on the
  Configuration tab under "Network" and update the links you gave out.

## 0.7.1

- The guest page is built on the Home Assistant 2026.10 frontend.

## 0.7.0

Changes from a security review:

- Guests only see the services they may call. The entity registry they get
  no longer contains unique IDs, which are often MAC addresses or serial
  numbers.
- Images of rows, badges and picture elements are checked like those of
  picture cards. Media players only play media that an action on the
  dashboard plays.
- Visibility conditions only tell guests true or false, never the error
  text of a template.
- Each guest connection is limited in how many commands, subscriptions and
  pending requests it can have.
- Signing out ends the tokens and connections of that device.
- The guest page is sent with a Content-Security-Policy.
- Session cookies are marked secure behind a reverse proxy that sends
  `X-Forwarded-Proto: https`.
- The app runs as an unprivileged user, and only that user can read its
  data.
- Standalone: wrong setup codes are throttled and a code expires after an
  hour; the admin page shows the address you sign in at before sending you
  to Home Assistant.
- Switching to another Home Assistant revokes Guest Assistant's token in the
  old one.

Fixes:

- The Run button in a script's more-info dialog works for guests.
- Update entities show their release notes. Media players no longer offer
  media browsing, which guests cannot use.
- Guests see an error instead of an endless spinner when their dashboard
  does not finish loading.

## 0.6.2

- Cards that cannot be checked, such as custom cards or templates outside
  markdown cards, are hidden from guests instead of rejecting the whole
  dashboard. The admin page lists them as issues and Home Assistant notifies
  you. Only dashboards generated by a strategy are still rejected.
- New Guest Assistant logo and icon.

## 0.6.1

- The "Add dashboard" dialog no longer gets stuck after adding a dashboard.

## 0.6.0

- Cards, badges and sections with visibility conditions work for guests.
- Install the app from this repository; new versions are released
  automatically.

## 0.5.0

- First release as a Home Assistant app.
