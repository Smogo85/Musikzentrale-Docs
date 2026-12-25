[Musikzentrale](README.md) / English · [Deutsch](HANDBUCH.md) · [Feedback](FEEDBACK.md#english)

# Using Musikzentrale

This guide describes a system that is already set up. The controls run in a browser. A service on a network storage device (NAS) manages rooms, schedules and the media library. Internet radio and new podcast episodes need an internet connection. Available inputs and sound settings depend on your speaker model.

The screenshots show the German interface. This guide keeps the German button labels so you can find them on screen.

## Play your first station

1. Open Musikzentrale on your trusted home network. Wait for **Verbunden** (connected).
2. Select the speaker's room card. Check the room name in the player and start with the volume low.
3. Find a station under **Internetradio**. Tap the result once to play it.
4. Use **Klang** for sound settings. The icon to its right opens the full-screen player.

**Save a station** · Tap the star to add the station to shared favourites. To assign it to one of the selected speaker's six preset buttons, press and hold the search result or right-click it on a computer. Check the current assignment before choosing **Speichern** (save) or **Ersetzen** (replace).

## Play together or move between rooms

| Goal | Steps |
| --- | --- |
| Listen in two rooms | Start playback in the first room. Open **Gruppe** and choose **Hinzufügen** beside a second room in standby. Check both volumes first. |
| Move playback to another room | Choose **Mitnehmen**, then select a room in standby with mute turned off. The destination keeps its own volume within its configured limit. |
| Reuse a combination | Open **Gruppe → Gespeicherte Gruppen & Szenen**. A radio scene saves the station along with your choice of rooms. |

**Mitnehmen** works with internet radio, tracks from your own library and podcasts. The first speaker switches to standby once the destination confirms playback. For podcasts, Musikzentrale tries to resume at the same position. The rest of the queue stays in the first room. This feature is unavailable for active groups, Bluetooth, TV and external music services.

## Music and podcasts

**Meine Musik** searches by track, artist or album. Choose **Neu einlesen** to rescan for new files. Under **Podcasts**, add a public RSS or Atom feed. Everyone using the system can see subscriptions, so leave out private feed links.

Tap **+** to add an item to the queue. Tap **▶** in the catalogue to play it immediately. Each room has its own queue. A stereo pair shares one queue. Disconnect an active multiroom group before playing from the catalogue.

**Amazon Music with Sonn** · If Sonn is set up, type at least two characters and pause for suggestions. Tap a track to select it. Only **Suchen** (search) or the Enter key updates the shared results in Sonn. You can browse suggestions without changing anyone else's search.

## Announcements

Open **Szenen → Durchsage an Räume** or **Gruppe → Durchsage an Räume**. Choose one of eight German announcements or select **+ Eigener Text** to write up to 200 characters, about 24 seconds of speech.

- **Hedda · Originalstimme** requires the configured Windows PC to be on the home network with a user signed in when generating speech. Choose **Gerätestimme · ohne PC** to use the device voice instead. Saved announcements play even when the PC is off.
- **Hier anhören** previews the message only on your phone or computer. **Ansage speichern** saves it for everyone using the system. Keep private details out of announcements.
- Select individual speakers playing internet radio. To include speakers in standby, enable **Auch aus Standby wecken**. Check the volume and select **In … ansagen** to play the message.

Groups, stereo pairs, muted speakers and other sources are skipped. Rooms may start slightly apart. Afterwards, Musikzentrale tries to resume live radio or restore standby. If you see a warning, check the source and volume in that room.

## Schedules and troubleshooting

- **Zeiten** opens alarms and sleep timers. The NAS runs schedules even when the browser is closed.
- **Profile** saves sound settings. Set volume limits separately under **Automatik**.
- **Missing room** · Go to **Geräte → Diagnose & Sicherungen → Netzwerk**. Green indicates successful checks, orange means at least one check failed and grey means no data. Select **Geräte → Geräte suchen** to search again.
- **Missing track title** · Stations sometimes stop supplying current track details. Check whether audio continues and whether another station displays titles.

[Changes and roadmap](CHANGELOG.md) · [Ask a question or report a problem](FEEDBACK.md#english)
