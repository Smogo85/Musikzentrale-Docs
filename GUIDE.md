[Musikzentrale](README.md) / English · [Deutsch](HANDBUCH.md) · [Feedback](FEEDBACK.md#english)

# Using Musikzentrale

Musikzentrale runs locally in a Docker container on a network-attached storage device (NAS). Open it in a browser on a phone, tablet or computer. The NAS manages rooms, schedules and the media library. AfterTouch provides the local SoundTouch service in this setup. Internet radio, new podcast episodes, Amazon Music and Alexa need internet access. Available features depend on the speaker model and configured services.

The screenshots show the German interface. This guide keeps the German button labels so you can find them on screen.

## Play your first station

**First browser connection** · Open Musikzentrale over HTTPS on your home network. Stop if a certificate warning appears. Name the browser and ask the person managing the system to approve it. Music access is enough for playback. **Auch private Funktionen erlauben** (allow private features too) is needed for announcements, schedules and changing presets, among other tasks.

**Existing system** · When moving from 3.9 to 4.0, use the update feature and reload the page. Rooms, presets, schedules, device approvals and Alexa pairing carry over. An existing Android app 1.5 installation continues to work with valid approval at the same address with the same certificate.

**New household** · Use the separate Windows setup wizard only for a first installation. The introduction is available in German and English. The main interface is in German.

**Pair Android app 4.1.1** · This update is optional. Install it over the existing app. Upgrading from 1.5 also requires a one-time scan.

1. On a PC on your home network, open **Geräte → Mobilgerät hinzufügen** (devices → add mobile device). Use the phone camera to scan the download code under **Android-App installieren**. Only use an installer you trust.
2. Name the phone. **Nur Musik** (music only) is enough for playback. **Private Funktionen** (private features) adds announcements, doorbell history and schedules. Choose **Verwaltung** (administration) only on your own phone with a screen lock. Anyone holding that unlocked, QR-paired phone can approve other devices without re-entering the code. **Anzeige übernehmen** (copy display settings) is off by default. It copies your room, theme and full-screen view once. Existing settings for the same system take priority.
3. Select **Verbindungscode erstellen** (create pairing code) and leave the dialog open. In the app, select **QR-Code scannen** to scan this second code. It works once and expires after five minutes. Keep it private.
4. Select **Fertig** (done) on the PC. As of 4.0.2, this opens **Geräte → Gekoppelte Geräte** (devices → paired devices). The list shows approved phones and browsers, even when offline. If you lose a phone, select **Freigabe entziehen** (revoke access) for that entry.

**Check access** · **Online** means the app or browser contacted the system in the last 50 seconds. A phone can still be on Wi-Fi but appear **Offline** when the app is in the background. **Zuletzt verbunden** shows the last contact.

**Change permissions** · From an administrator device, open **Geräte → Gekoppelte Geräte**, select the entry and choose **Bearbeiten** (edit). Change the name or role, select **Speichern** (save) and confirm any role change. Pairing and the expiry date stay the same. To change your own role, use a second administrator device.

**Start the radio**

1. Open Musikzentrale on your trusted home network. Wait for **Verbunden** (connected).
2. Select the speaker's room card. Check the room name in the player and start with the volume low.
3. Find a station under **Internetradio**. Tap the result once to play it.
4. Use **Klang** for sound settings. The icon to its right opens the full-screen player.

**Mein Zuhause** (my home) · Tap the greeting or room name between the player and presets. **Für dich** (for you) suggests items for the room and time of day. With no listening history, it starts with the Bose buttons. **Im Haus** (around the house) lists rooms playing audio first. Tap a room to open its player.

**Grundriss** (floor plan) · Select **Anordnen** (arrange) to move speakers. Use **Eigenes Bild** (custom image) to select a PNG, JPG or WebP file up to 10 MB. The image and positions stay in this browser or app and are excluded from NAS backups. **Raster** (grid) resets positions. **Bild entfernen** (remove image) deletes the local copy. Select **Fertig** (done) to finish.

**Move playback** · Swipe from the playing room to the destination on the floor plan or select **Mitnehmen**. Check the room and volume before confirming. For internet radio with a known station ID and tracks from the NAS library, the destination speaker must be ungrouped, in standby, unmuted and set above zero volume. A track may restart from the beginning.

**Android widget** · Install the optional update from **Updates** over the existing app and open it once. Press and hold an empty area on the Android home screen and choose **Widgets → Musikzentrale → Mein Zuhause**. Tap the room name to cycle through reachable rooms. **−** and **+** adjust volume in steps of five. Tap the circular arrow to refresh. Anyone who can see your home screen may see room names and track titles.

**Favourites** · Tap the star to add the station to shared favourites.

**Six buttons and 18 room favourites** · Under **Presets**, **Bose** shows the selected speaker’s six buttons. **Radio**, **Amazon** and **Eigene** (custom) each offer six more slots per room on the NAS. Tap a page name or swipe across the tiles. The extra pages, history and editing require private features or administrator access.

**Fill a slot** · Tap the plus sign on an empty slot and choose a source. Type at least two characters in internet radio or Amazon Music. Suggestions appear after a brief pause, even while the phone keyboard is suggesting words. Tap the six dots next to the play button on a result, then choose a page and slot. This lets you save a station as a room favourite without changing a Bose button.

**Edit and protect a slot** · Tap the pencil or press and hold a tile, then release it. You can rename, move, copy or delete the entry. When using **In anderen Raum kopieren** (copy to another room), check the destination room and button before saving. Display names apply only in Musikzentrale. **Platz sperren** (lock slot) protects the assignment within Musikzentrale. Other apps and the speaker’s own buttons can still change it. Select **Sperre aufheben** (unlock) to allow edits again.

**Zuletzt gehört** (recently played) lists up to 16 distinct items per room started through Musikzentrale with private access. The app suggests saving frequently played items you haven’t saved yet.

**Drag directly onto a Bose button** · Select the room first. In Musikzentrale, drag a radio station or Amazon Music result by the dotted handle next to the play button onto one of the six Bose buttons. If the presets are off screen, a bar with all six slots appears. An empty slot fills immediately. The app asks before replacing an entry or moving a track that is already saved.

**Reorder Bose presets** · On a phone, briefly hold a filled preset and drag it to the target. On a computer, drag with the mouse or focus a preset and press **Alt + Left/Right Arrow**. Two filled slots swap contents. Moving to an empty slot frees the original one. Release outside the presets to cancel.

**Rückgängig** (undo) is available for twelve seconds after saving or reordering on the Bose page. If someone else has changed the presets since then, the newer assignment stays in place. Changes require private features or administrator access and affect everyone using that speaker. Check any schedules that refer to a preset number afterwards.

**Quick access and full screen** · Swipe up on the mini-player handle to open presets. Tap the handle to expand the player. In full screen, swipe sideways on the track display or artwork to switch between assigned Bose buttons. Swipe beside the artwork to change the view. Hold an arrow to preview the next entry. The room selector shows the source and volume. The sleep timer shows how much time is left.

**Display** · Tap the sliders icon and choose **Kompakt** (compact), **Normal** or **Große Cover** (large artwork). The choice is saved for this browser or app. Administrators can also open **Preset-Sicherungen** (preset backups) here. Restoring a preset snapshot restores the Bose buttons. The extra pages are included in a full NAS backup.

## Track display and history

**What’s playing?** For supported radio stations, **Läuft jetzt** (now playing) shows the artist, track and artwork when available. Open **Verlauf** (history) for up to ten previous tracks from the station. Tap the magnifying glass beside a song to look it up on Amazon Music. The radio keeps playing while you search. Tap the star on an identified track or in the history. Open **Mein Zuhause → Radio-Titel** to find your bookmarks and use the magnifying glass to search by title and artist.

**On the speaker itself** · Select a single SoundTouch speaker with a display. Start a supported station from **Internetradio** or a preset configured for track information. The speaker can show **artist – track** below the station name again. Check **Gerätedisplay** to see whether the speaker has confirmed the text or a track change.

The player and the speaker may show different information depending on the model and the station’s data. If details are missing, the station name remains visible. If the connection fails, try **Ohne Titel starten** (start without track information) when offered.

**Second radio line** · On SoundTouch 20, 30 and Portable, use **Geräte → Bose Audio → Display** to swap the artist and track order, show the track alone or choose **Nur Sender** (station only). For supported stations streamed through the NAS, the change takes effect on the next track information request.

## Amazon Music

**From radio to a specific song** · Select Amazon Music under **Läuft jetzt** or tap the magnifying glass in **Verlauf**. The search already includes the artist and track. Check the selected room and tap a result to request playback.

**Search by name** · Type at least two characters and pause for up to eight suggestions with artwork. Only **Suchen** (search) or the Enter key updates the results shared in Sonn. **Aktualisieren** reloads that list.

**Save a track for later** · Drag a result onto a preset by its dotted handle. Tap the handle if you prefer to select a slot from a list. For albums and playlists, choose **In Sonn öffnen** (open in Sonn).

The experimental integration requires a configured Sonn connection and an Amazon Music account with access to the track. A preset stores a reference to the track, not a copy of the music.

## Alexa

**How loud is it?** A separately configured German Alexa skill can read and change the volume of an active speaker. Open the skill and name the room you want to control.

| German example after opening the skill | Result starting at 20 |
| --- | --- |
| “Erhöhe die Lautstärke im Studio um vierzig Prozent.” | Increase **by** 40% to reach 28. |
| “Stelle die Lautstärke im Studio auf vierzig Prozent.” | Set the volume **to** 40%. |
| “Mach die Musik im Studio halb so laut.” | Halve the volume to reach 10. |

Replace “Studio” with your configured room name. Voice commands are in German. Each starts at the same volume. A separate Matter bridge can also make configured stations and devices available to Alexa routines. Text commands in the Alexa simulator started a station, changed the volume and put the speaker in standby. Voice recognition on a physical Echo still needs testing.

## Play together or move between rooms

| Goal | Steps |
| --- | --- |
| Listen in two rooms | Start playback in the first room. Open **Gruppe** and choose **Hinzufügen** beside a second room in standby. Check both volumes first. |
| Move playback to another room | Choose **Mitnehmen**, then select a room in standby with mute turned off. The destination keeps its own volume within its configured limit. |
| Reuse a combination | Open **Gruppe → Gespeicherte Gruppen & Szenen**. A radio scene saves the station along with your choice of rooms. |

**Mitnehmen** works with internet radio, tracks from your own library and podcasts. The first speaker switches to standby once the destination confirms playback. For podcasts, Musikzentrale tries to resume at the same position. The rest of the queue stays in the first room. This feature is unavailable for active groups, Bluetooth, TV and external music services.

**Reselect the TV input** · When a SoundTouch 300 is playing TV audio on its own, use **Fernsehton teilen** (share TV audio) to reselect the TV input. The soundbar briefly switches to HDMI 1 and back. The display confirms the input. Recovery from an actual audio dropout still needs testing.

**Bose Audio** · With private or administrator access, open **Geräte → Bose Audio** and select a room. The available controls depend on the speaker and its accessories. For a Wireless Link, adjust the sound on the amplifier.

1. Open **Klang** (sound), adjust a control and choose **Klang übernehmen** (apply). Wait for the speaker to confirm the settings.
2. Choose **Aktuellen Klang speichern** (save current sound) and enter a name. The NAS stores up to twelve profiles per speaker or stereo pair. Deleting a profile leaves the current sound unchanged.
3. For quiet listening, try **Loudness · Leise hören**. It manually boosts bass and treble where available. It does not adapt to later volume changes.

**Abgleich** (timing) · On a single speaker in standby, choose **Räume synchronisieren** to keep rooms in sync. For TV, **Hauptraum bevorzugen** may improve lip sync in the main room. Other rooms may hear the sound slightly later.

**Gruppenschutz** (group protection) · Start internet radio in the main room and add individual rooms. Choose **Gruppenschutz aktivieren** to let the controller try to reconnect a speaker that returns in standby after a brief network outage. Protection lasts for this session only, up to six hours. Turn it off before deliberately powering down a speaker.

## Music and podcasts

**Meine Musik** searches by track, artist or album. Choose **Neu einlesen** to rescan for new files. Under **Podcasts**, add a public RSS or Atom feed. Everyone using the system can see subscriptions, so leave out private feed links.

Tap **+** to add an item to the queue. Tap **▶** in the catalogue to play it immediately. Each room has its own queue. A stereo pair shares one queue. Disconnect an active multiroom group before playing from the catalogue.

**Spotify Connect** · Select a room and check the device name under **Mediathek → Spotify Connect** (library → Spotify Connect). “Connect erreichbar” only confirms that the speaker responded. Tap **Spotify öffnen** (open Spotify), start playback there and select the same room using the device icon. Sign in through Spotify.

Use **+ Link** to name and save a copied Spotify link. Everyone using the system can see these favourites. Each room has six shortcuts that open links in Spotify and leave the speaker’s preset buttons unchanged. Announcements and doorbells skip rooms playing Spotify. Device discovery has been verified. Track information and playback controls still need testing with a signed-in Spotify account, as does opening links on an Android device.

**AirPlay** · Open **Mediathek → AirPlay** (library → AirPlay) and tap **Neu prüfen** (scan again). Tapping a room only changes the view. Start music on an iPhone, iPad or Mac on the same home network. In the Apple device’s AirPlay menu, select one speaker or several compatible AirPlay 2 speakers. To end streaming, switch back to the Apple device’s own speakers in that menu.

Audio goes directly to the speakers. Musikzentrale needs no Apple sign-in. Available track details, artwork and controls depend on the music app and speaker. Device discovery has been verified. The AirPlay version shown is an estimate. Listening tests and synchronised playback across rooms are still pending.

**Doorbells and announcements** · Rooms reporting AirPlay as their source are skipped even when playback is paused. Include another room playing internet radio so you can hear the chime or announcement.

## Announcements

Open **Szenen → Durchsage an Räume** or **Gruppe → Durchsage an Räume**. Choose one of eight German announcements or select **+ Eigener Text** to write up to 200 characters, about 24 seconds of speech.

- **Klar · NAS ohne PC** is the default for new messages. With Piper set up, the NAS generates up to 22 seconds of speech. Leave the editor open until the message is ready. Everyone using the system can access up to 25 custom announcements.
- Saved announcements keep their voice. To change it, edit the message, select a new voice and save again. **Gerätestimme · ohne PC** is an alternative if Klar is unavailable. Only **Hedda · Originalstimme** requires a configured Windows PC with a signed-in user to generate speech.
- **Hier anhören** previews the message only on your phone or computer. **Ansage speichern** saves it for users with private access. Keep private details out of announcements.
- Select individual speakers playing internet radio. To include speakers in standby, enable **Auch aus Standby wecken**. Check the volume and select **In … ansagen** to play the message.

Groups, stereo pairs, muted speakers and other sources are skipped. Rooms may start slightly apart. Afterwards, Musikzentrale tries to resume live radio or restore standby. If you see a warning, check the source and volume in that room.

**Doorbells** · Open **Szenen → Türklingeln** (scenes → doorbells) and choose one of the two doorbells. Set the rooms, volume, chime and announcement separately for each. Set **Klingellautstärke** (doorbell volume) from 1 to 100% for each door. It applies to all rooms selected for that door. New profiles start at 45%. Saved settings are preserved. Lower room limits take priority. Regular announcements remain capped at 30%. Enable **Auch aus Standby wecken** only if you want that doorbell to wake sleeping speakers.

Select **Speichern** (save) before **Klingel testen** (test doorbell). The test can play through the selected speakers. It uses saved settings and respects quiet hours. If you hear nothing, check **Klingelprotokoll** (doorbell log) to see if the doorbell was disabled, quiet hours were active or a repeat was suppressed. After normal playback ends, the speakers return to their previous radio volume or standby. The percentage in the log shows the restored volume.

**Klingelprotokoll** (doorbell history) shows up to 40 events from both doors over the past seven days. Events can still be recorded when sound is disabled. After confirmation, **Verlauf löschen** (clear history) removes the history for both doors. Settings and older backups are preserved.

**Quiet startup** · If a quiet speaker jumps up to 10 percent on waking, Musikzentrale tries once to restore the previous volume within the room limit. Manual changes take priority. The adjustment skips groups, muted speakers and active announcements.

**Sanfter Übergang** (radio fade) · Under **Geräte → Bose Audio → Klang**, you can fade down the radio in a single room before a regular announcement. Switching sources causes a brief pause. Once the station is playing steadily again, the volume gradually returns. Check the level after any manual intervention. Doorbells are unaffected.

## Schedules and troubleshooting

- **Zeiten** opens alarms and sleep timers. The NAS runs schedules even when the browser is closed.
- **Profile** saves sound settings. Set volume limits separately under **Automatik**.
- **Missing room** · Go to **Geräte → Diagnose & Sicherungen → Netzwerk**. Green indicates successful checks, orange means at least one check failed and grey means no data. Select **Geräte → Gerät hinzufügen → Im Heimnetz suchen** to search again.
- **Missing track title** · Stations sometimes stop supplying current track details. Check whether audio continues and whether another station displays titles.

**Check for problems** · With private features or administrator access, open **Geräte → Diagnose & Sicherungen → Betrieb** (devices → diagnostics and backups → operations). **Störungen** shows warnings. **Alle** includes retries and recovery. If radio playback drops out, the system tries to reconnect. For some stations in a single room, it can try another stream for the same programme. Speaker presets stay unchanged.

**Android alerts** · In app 4.1.1, open **Betrieb**, select **Meldungen auf diesem Handy einrichten** (set up alerts on this phone) and allow notifications. This optional connection needs a reachable NAS and uses no external push service. It consumes battery power. Android may delay alerts in battery saver mode. Select **Beenden** (stop) in the persistent notification to switch alerts off.

**Update im Standby** (update in standby) · Under **Betrieb**, administrators can schedule an available package for a specific time in Berlin. Starting then, the system checks for 30 minutes whether all visible managed speakers report standby. The update requires a successful backup and a final check. If no suitable window opens, the request expires. Select **Planung aufheben** to cancel. Future packages need separate approval.

**Add a speaker** · Remove the speaker from any group or stereo pair, then put it in standby. Open **Geräte → Gerät hinzufügen → Im Heimnetz suchen** (devices → add device → search the home network). Scanning leaves the speaker unchanged. You can simply add it or, with administrator approval, choose **Gerät hinzufügen und vollständig einrichten** (add device and complete setup).

Review all six buttons in the preview. You can check and repair station presets, copy another room’s presets, apply a saved template or clear all slots. Empty slots can replace existing presets too. Confirm only after reviewing the changes. Musikzentrale backs up the presets. Switching servers may restart the speaker. Leave power and network connected.

**Ohne Ton prüfen** (check without audio) checks what the device reports. Play a station to find out whether its stream works. Setup with unchanged presets was verified on a speaker. Copying, applying templates and clearing slots were tested in simulation.

**Additional rooms in Alexa** · During setup, you can select **Raumnamen und Radiotasten für Alexa freigeben** (share the room name and radio presets with Alexa). For an existing speaker, choose **Nur für Alexa freigeben** (share with Alexa only) under **Einrichtung und Preset-Vorlagen** (setup and preset templates). You can revoke this additional access in the same menu. If new switches are missing, run device discovery in Alexa.

The Matter bridge reports “Automatische Aufnahme aktiv” (automatic onboarding active). This confirms that the bridge is ready. Adding and removing an additional room has only been tested in simulation. The separate voice skill is unchanged.

[Changes and roadmap](CHANGELOG.md) · [Ask a question or report a problem](FEEDBACK.md#english)
