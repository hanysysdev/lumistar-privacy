# Privacy Policy for Lumistar

Effective date: October 2, 2026
Last updated: December 18, 2026

Lumistar ("the app") is an IPTV player for Android phones, tablets and Google TV, for iPhone and iPad, and for Windows, macOS and Linux computers (Lumistar desktop, including the Microsoft Store version). This policy covers all of them and explains what the app does with your information. In short: we don't run servers that receive your data, we don't have accounts, and we don't use ads, tracking or analytics of our own.

## 1. What the app stores on your device

- **Your sources**: the server address, username and password of each Xtream Codes account, or the address of each M3U playlist and EPG guide you add.
- **Your library and activity**: favorites, watch progress, recently watched channels, recent searches, programme reminders and your settings.
- **Downloads**: movies and episodes you choose to download, saved in the app's own storage (on computers, in the folder you choose in Settings › Downloads).
- **Information about titles and channels**: posters, descriptions, ratings and logos the app looks up, kept as a cache.
- **App lock**: if you turn on the app lock, your PIN is stored on the device. Fingerprint or Face ID is checked by your device's system; the app never sees your biometric data.

This information stays on your device. We (the developer) never receive it. Uninstalling the app, or clearing its data, deletes it.

**Device backup.** On Android, the system's own backup (to your Google account) may include the app's data, including your sources, if backup is turned on in your device settings. On iPhone and iPad, iCloud or computer backups may include it in the same way. On computers, the data is kept in your user profile and is only included in backups you set up yourself. These backups are run by Google or Apple under their own terms.

## 2. Who the app connects to, and why

The app only connects to these services, and only to do what you ask:

| Service | Why | What it receives |
|---|---|---|
| **Your IPTV provider(s)** (the servers you add) | To sign in, load channels, the guide, movies and series, and play streams | Your username and password for that provider, and the requests for what you browse and watch |
| **TMDB** (themoviedb.org) | Posters, descriptions, cast, ratings, trailers and title logos | The names, years and IDs of titles in your catalog |
| **fanart.tv** | Title logos | The TMDB / TheTVDB ID of a title |
| **MDBList** (mdblist.com) | IMDb, Rotten Tomatoes and other ratings | The ID of a title |
| **iptv-org** and **Picons** public lists (hosted on GitHub) | Channel logos | Nothing about you; the app downloads the public lists |
| **YouTube** | Trailers you open: played in the app on phones, tablets and TV, opened in your web browser on computers | The trailer's video ID. YouTube's own privacy policy applies to playback |
| **Secure DNS: Cloudflare (1.1.1.1), Google (8.8.8.8), Quad9 (9.9.9.9), AdGuard and OpenDNS** | Only when your network's DNS fails to find your provider's server (the desktop app tries them in that order) | The name of your provider's server |
| **Connection check** (desktop only: Cloudflare, Google and Microsoft's connection test address) | To show when you're offline | Nothing about you; a connection is opened and closed |

These services see your device's IP address, as any internet service does. Your provider username and password are sent only to that provider.

If you add your own API keys for TMDB, fanart.tv or MDBList in Settings, they are stored on your device and sent only to that service.

## 3. Features that use your device's hardware

- **Camera**: used only to scan the QR code shown on your TV when you send your sources from your phone to your TV. The image is read on your device and isn't saved or uploaded. On Android, the QR reader is Google's ML Kit, which sends Google anonymous diagnostic data about the scanner (device model, app version, performance, errors), as Google describes in its ML Kit data disclosure.
- **Local network**: sending your sources from your phone to your TV happens directly between the two devices on your home network. It doesn't go through the internet or any server of ours. The transfer needs a one-time code shown on the TV and ends when it's done or expires.
- **Microphone / voice search**: when you tap the microphone, your phone's own speech service (Google on Android, Apple on iPhone and iPad) turns your speech into text. The app only receives the text.
- **Casting** (Chromecast, Google TV, AirPlay): the stream you cast, including its address, is sent to the device you choose on your network. On phones, tablets and TV, Google's Cast SDK sends Google anonymous usage and diagnostic data about casting, as Google describes in its Cast SDK data disclosure. The desktop app talks to the Chromecast directly on your network and uses no Google SDK.
- **Notifications**: used for download progress and programme reminders you set. They're created on your device.
- **Stream relay (desktop)**: when your network can't find your provider's server by name, the desktop app passes that provider's streams through a small relay inside the app, on your own computer (127.0.0.1), so the video player can reach them. Nothing is sent anywhere else.

## 4. What we don't do

- No ads, and no advertising IDs.
- No analytics or crash reporting of our own.
- No accounts or sign-in with us.
- We don't sell, rent or share your information. We don't receive it in the first place.

## 5. Content

Lumistar doesn't provide any channels, movies or series. All content comes from the providers you add, under your agreement with them.

## 6. Children

The app isn't directed at children under 13. We don't collect personal information from anyone, including children.

## 7. Your choices

- Delete a source in Settings › Sources to remove it and its data.
- Clear recent searches, favorites and downloads in the app.
- Clear the app's data (Android: Settings › Apps › Lumistar › Storage › Clear data) or uninstall the app to remove everything (Windows: Settings › Apps › Installed apps › Lumistar › Uninstall).
- Turn off the app lock, reminders or notifications at any time.

## 8. Changes

If this policy changes, the new version will be posted here with a new date.

## 9. Contact

hanysys.dev@gmail.com
