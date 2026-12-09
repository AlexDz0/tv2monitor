# TV2Monitor Privacy Policy

Last updated: 9 December 2026

TV2Monitor is published by Alexandre Dzodzuashvili. For support and privacy questions, use https://github.com/AlexDz0/tv2monitor/issues. Issues are public: do not post pairing keys, private network details, notification contents or other personal information there.

## Settings and TV connections

TV2Monitor stores its settings, chosen rules, TV details, the pairing token supplied by your TV, and a diagnostic log in its own app-data folder on your PC. TV details can include its name, model, IP and MAC addresses, input and picture settings. Pairing information is used to authenticate connections to your TV on your local network.

The app does not upload those settings, pairing tokens or logs to the publisher. If you choose to attach a log or screenshot to a support request, the information in that attachment is shared with the support service and, for a public GitHub issue, other visitors. Review attachments before sharing them.

## Devices, programs and input

To run the rules you configure, the app checks connected devices and running programs. Details you select for a rule are saved locally with your settings: device names and Windows identifiers, device kind, program names and executable paths. The local log can record when configured rules or shortcuts run.

Keyboard and mouse input is used to match your configured shortcuts, measure inactivity and dismiss the screensaver. TV2Monitor does not send this input, device or program information to the publisher or weather provider.

## Windows notifications

Showing Windows notifications is optional and requires your permission through Windows. When enabled, the screensaver reads recent notification app names, titles and text from Windows and displays them on your screen. Anyone who can see that screen can see the displayed information.

TV2Monitor does not save notification contents to its settings or logs, and does not upload them. You can turn notification display off in the app or revoke notification-listener access in Windows.

## Optional weather

Weather is off until you enable it and accept the weather terms in the app. The Store edition obtains forecasts from MET Norway, the Norwegian Meteorological Institute.

The app looks up the city you type using a city list bundled on your PC. Its request to MET Norway contains that city's coordinates, truncated to at most four decimal places; it does not send the city name. This is the location of the selected city, not a reading from your device's GPS.

Requests also identify TV2Monitor, its version and the publisher's public support URL. Like other direct internet requests, MET Norway receives your public IP address. Its access logs can contain that IP address and the requested coordinates. MET Norway's terms and privacy information are available at https://docs.api.met.no/doc/TermsOfService.html.

The last forecast and refresh information are cached in the app's local data folder. Requests respect the provider's cache instructions and normally refresh no more often than approximately every three hours, with a randomized delay. Turning weather off stops further weather requests.

Weather data is credited to MET Norway. Offline city data is derived from GeoNames. Their licences and attribution are included in the app's third-party notices.

## Microsoft Store trial and purchase

The Store edition uses the Microsoft Store licence to determine whether your seven-day trial is active, has expired, or has been replaced by a purchased licence. Trial eligibility, expiry, ownership and purchases are handled through Windows and the Microsoft Store. Removing or reinstalling the app does not create a new Store trial.

TV2Monitor reads the licence state needed to enable its features. Purchase and payment details are handled by Microsoft; the app does not send payment details or Microsoft account information to the publisher. Microsoft's own Store privacy and account terms apply to those services.

## Turning the TV on before Windows sign-in

If you enable wake at Windows start, the app writes a limited wake list below C:\ProgramData\OledLink, in folders for this package and your Windows account. The list includes selected TV names, IP and MAC addresses, last-off times and wake timing settings. It contains no TV pairing token, notification text or weather data.

The included Windows LocalService reads that list at PC start to send wake traffic on your local network, and writes a small status file. These files are accessible to your Windows account, administrators and the service as permitted by their Windows permissions.

## Removing data and uninstalling

You can remove configured TVs and rules in the app. Removing the app through Windows removes the package, its service and its per-user app-data folder, including locally stored settings, pairing information, logs and weather cache. Microsoft Store ownership and trial records belong to Microsoft and are not erased by uninstalling TV2Monitor.

The limited wake list and status files under C:\ProgramData\OledLink are outside the package's app-data folder and can remain after uninstall. To remove them, remove only this TV2Monitor package/account's folder after uninstall, using administrator permissions if required. Other packages or Windows accounts can have their own folders under the same OledLink parent folder; leave those alone.

## Changes

Updates to this policy will be published at the same privacy-policy address with a revised date.
