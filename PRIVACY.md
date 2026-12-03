# Privacy Policy

**Effective date:** December 3, 2026

This Privacy Policy explains how Nimora ("Nimora," "we," or "the app") handles information in the Windows app, Android app, and Nimora server.

Nimora is a launcher for websites that stream or provide anime. Nimora does not require you to create a Nimora account.

## Information Nimora collects

### Random installation identifier

Nimora creates a random identifier for each installation:

- The Windows app stores it in the Windows user profile.
- The Android app stores it in app preferences.

The identifier is used only to count distinct app installations. It is not connected to your name, email address, MAC address, Discord account, or other Nimora account.

Once per app launch, Nimora sends this identifier and a platform label (`windows` or `android`) to the Nimora server.

The server converts the identifier to a SHA-256 hash before saving it. It does not save the original identifier. The server keeps separate hashes for the current server-local calendar day and month, then resets those lists at the next day or month boundary.

Reinstalling the app generally creates a new identifier and may be counted as a new installation.

### Country estimates

When the server receives a new installation report for a day or month, it may use the network IP address associated with that connection to estimate the installation's country.

The IP address is sent over HTTPS to **ipwho.is**. Nimora does not save the IP address in its own usage or incident files. ipwho.is processes the lookup under its own privacy policy:

- https://ipwho.is/

The server saves only:

- A two-letter country code, or `UNKNOWN` if a lookup is unavailable.
- Aggregate counts for Windows, Android, and combined installations.

Nimora does not save or display a user's precise location or IP address.

Your hosting provider or a reverse proxy may keep ordinary network and server access logs outside Nimora's usage database. Nimora does not control those logs.

### Website incident reports

If a website fails to load, fails an HTTP check, times out, or stops responding, Nimora may report:

- The selected language
- The website URL
- A failure category or HTTP status code

Reports are limited to configured Nimora websites. Nimora does not include the content of visited pages or any account details in an incident report.

Incident reports are saved on the Nimora server in `incidents.json` for the app administrator. The server retains up to the latest 100 reports. Duplicate reports for the same language and website are limited to one per minute. Administrators can clear the incident list.

### App settings and cached data

Nimora stores some preferences and cached data locally on your device.

Depending on the app version and platform, this can include:

- Your selected language
- Menu or background preferences
- A random installation identifier
- A cached copy of the available website and language list
- Cached Discord Rich Presence settings
- Browser cookies and website session data
- Browser cache and downloaded website content
- uBlock Origin extension files
- Settings and data needed to move browser data safely during an app update

This local data remains on your device until you remove the app, clear app data, or manually delete the relevant files. Browser data is managed by the browser component and may include cookies or information set by the websites you visit.

On Windows, some data may use legacy `%LOCALAPPDATA%\AniHub` or `%APPDATA%\AniHub` folders for compatibility with existing installations.

On Android, app preferences are used for local settings and the installation identifier. Android app backups are disabled by the app manifest.

## Server configuration and announcements

The server stores:

- The website and language catalog
- Discord Rich Presence settings
- Announcements
- Daily and monthly installation statistics
- Website incident reports

The server may receive your app version when you request announcements, so a version-specific announcement can be returned. It does not create a Nimora user profile from that version.

An administrator may configure a Discord webhook notification for language, website, and announcement changes. The webhook receives administrator-side change information, not your installation identifier or browsing history.

The webhook URL is kept on the server and is not returned to clients.

## Websites you open

When you choose a website in Nimora, that website receives the normal network information and browser information sent by the website's own server, such as an IP address, browser type, and cookies or requests required for its operation.

This Privacy Policy does not govern third-party websites. Their own terms and privacy policies apply. Nimora does not control what a website collects, stores, or shares.

Both versions of Nimora are intended to open HTTPS websites.

Nimora does not collect or save:

- Your watch history
- Your search history
- Website form data
- Passwords you enter on websites
- Anime you select
- The content of pages you view

A website or its embedded player may collect that information independently. Nimora may preserve browser cookies or session data locally so that a website can remember a session.

## Discord Rich Presence

The Windows app can connect to a locally running Discord desktop client and show the configured Nimora activity. It communicates with Discord through a local Windows named pipe, not through Nimora's server.

The presence configuration may include a title, status, image text, and optional buttons. Discord may display that activity to users according to Discord's settings and privacy policies.

Use the Nimora menu to turn Discord Rich Presence off or change the configuration if those controls are available in your app version.

Discord Privacy Policy:

- https://discord.com/privacy

## Advertising and content blocking

Nimora uses strict tracking prevention in the Windows browser and may block known advertising domains.

The Windows app can download uBlock Origin from GitHub on first use, verify its checksum, and install it in WebView2. uBlock Origin may receive normal requests to update filter lists and to perform ad and tracker blocking. Nimora also reduces speculative DNS requests and blocks unsupported popup or overlay behavior.

uBlock Origin Project:

- https://github.com/gorhill/uBlock

GitHub may process normal network and download information under its own privacy policy.

These protections reduce some tracking and unwanted requests, but they do not stop all third-party collection and do not replace antivirus or device security software.

## Update checks

Nimora checks for updates through the configured update service. The default update source is a GitHub release repository.

An update request sends normal network information to the update provider, including your network IP address and technical request data. The app may send the app version and receive available release packages. Nimora does not send your browsing history or installation identifier as part of the update request.

GitHub processes update downloads according to its own privacy policy:

- https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement

## Permissions

The Android app declares internet access and allows HTTPS traffic only. It does not request location, contacts, microphone, camera, phone, or SMS permissions.

The Windows app uses network access to communicate with its server, the update source, websites, and optional external services described above. It may access local files when you choose a background image or when it stores app, browser, and extension data.

## Data retention and deletion

- Random installation identifiers remain locally until app data is removed or the app is uninstalled.
- Installation hash and aggregate country data reset on the server at daily and monthly boundaries.
- Cached catalogs and browser data remain locally until cleared or deleted.
- Website incident reports are limited to the latest 100 entries and can be deleted by the administrator.
- Announcements and configuration remain until an administrator changes or deletes them.

To remove local Windows data, uninstall Nimora and delete relevant `%LOCALAPPDATA%\AniHub` and `%APPDATA%\AniHub` folders if they contain data you no longer want. Be aware that deleting browser data may also sign you out of websites.

To remove local Android data, clear the app's storage or uninstall it.

Server-side data is controlled by the person or organization operating the Nimora server. If you self-host Nimora, you are responsible for configuring retention, access controls, backups, and deletion.

## Security

Nimora uses HTTPS for its configured server connection and for supported HTTPS websites where the website itself uses HTTPS.

No system can guarantee absolute security. If you operate a Nimora server, use strong administrator credentials, keep TLS certificates and server software updated, restrict access to server data, and use a trusted hosting environment.

## Children

Nimora is not designed to knowingly collect personal information from children. The app has no account system and should not be used to collect private information from a child. Website content and age restrictions are controlled by the websites themselves.

## Changes to this policy

We may update this policy when the app or server changes. The effective date at the top will indicate the latest revision. Material changes should be reviewed before continuing to use Nimora.

## Contact

For privacy questions or requests about data stored for your use of Nimora, contact the app developer directly:

- **Discord username:** `tempmistaelon`
- **Nimora Discord server:** https://discord.gg/2qyV6uFGXd

You can also open a privacy or data-request issue in the Nimora GitHub repository. Please do not post private or sensitive information in a public issue.
