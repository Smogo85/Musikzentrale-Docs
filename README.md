![Musikzentrale für Bose SoundTouch · Player and full-screen view](musikzentrale.png)

**[Deutsch · Handbuch](HANDBUCH.md)**  ·  **[English · User guide](GUIDE.md)**  ·  [Versionen / Changes](CHANGELOG.md)  ·  [Feedback](FEEDBACK.md)

# Musikzentrale

**Deutsch** · Starte einen Radiosender in einem Raum, lass ihn in einem zweiten mitspielen oder nimm einen Podcast beim Raumwechsel mit. Die Musikzentrale läuft lokal in Docker auf einer NAS und steuert kompatible Bose SoundTouch-Lautsprecher im Heimnetz.

**English** · Start a radio station in one room, add a second speaker or take a podcast with you when you move. Musikzentrale runs locally in Docker on a NAS and controls compatible Bose SoundTouch speakers on your home network.

| [Player](player.png) | [Vollbild · Full screen](fullscreen.png) | [Gruppe · Group](group.png) |
| :---: | :---: | :---: |
| ![Raum, Titel und Lautstärke · Room, track and volume](player.png) | ![Vinylansicht · Vinyl view](fullscreen.png) | ![Räume hinzufügen · Add rooms](group.png) |

*Die Bilder zeigen erfundene Beispieldaten. The screenshots use fictional demo data.*

## Projektprofil · Project profile

| Kriterium · Criterion | Deutsch | English |
| --- | --- | --- |
| Projekt · Project | Musikzentrale 4.2.0 für Bose SoundTouch, unabhängige Weboberfläche zur Musiksteuerung | Musikzentrale 4.2.0 for Bose SoundTouch, an independent web controller |
| Betrieb · Hosting | Lokaler Docker-Container auf einer NAS im Heimnetz. HTTPS mit Freigabe je Browser oder App. Android-App 4.1.1 mit QR-Kopplung, Widget und lokalen Meldungen. Geführte Lautsprechereinrichtung mit Preset-Vorschau. | Self-hosted Docker container on a NAS on the home network. HTTPS with approval per browser or app. Android app 4.1.1 supports QR pairing, a widget and local alerts. Guided speaker setup with a preset preview. |
| AfterTouch | Separater Dienst für die Lautsprecher. Die Musikzentrale ergänzt AfterTouch in dieser Installation um die gemeinsame Bedienung. | Separate service for the speakers. Musikzentrale complements AfterTouch in this installation with a common control interface. |
| Audio · Playback | Internetradio, sechs per Ziehen sortierbare Stationstasten, 18 zusätzliche Favoriten pro Raum, Mediathek, Podcasts, Warteschlangen, Spotify Connect mit Link-Favoriten und AirPlay-Gerätesuche | Internet radio, six presets with drag-and-drop sorting, 18 extra favourites per room, library, podcasts, queues, Spotify Connect with saved links and AirPlay device discovery |
| Räume · Multiroom | Raumübersicht mit Grundriss, Klangprofile, Gruppen mit optionalem Schutz, Szenen, Raumwechsel, Wecker und Einschlaftimer | Room overview with floor plan, sound profiles, groups with optional reconnection, scenes, room transfer, alarms and sleep timers |
| Anzeige · Display | Titel, Interpret, Cover und Verlauf im Player. Titel am Gerät je nach Modell und Sender. | Track, artist, artwork and history in the player. Speaker display support varies by model and station. |
| Alexa | Deutscher Skill für Raumlautstärke, Matter-Brücke für Geräte und Sender. Sprachtest am Echo offen. | German skill for room volume, Matter bridge for devices and stations. Echo voice test pending. |
| Amazon Music | Experimentell über Sonn. Suche und Titel-Presets erfordern Zugriff auf den jeweiligen Titel. | Experimental via Sonn. Search and track presets require access to the track. |
| Durchsagen · Announcements | Lokale Sprachausgabe mit Piper auf der NAS und zwei getrennt einstellbare Türklingeln mit Ruhezeiten | Local speech generation with Piper on the NAS and two doorbells with independent settings and quiet hours |
| Internet | Internetradio, externe Titeldaten, neue Podcastfolgen, Spotify, Amazon Music und Alexa benötigen Internet. | Internet radio, external metadata, new podcast episodes, Spotify, Amazon Music and Alexa need internet access. |
| Verfügbarkeit · Availability | Öffentlich sind Handbuch, Website und Beispieldaten. App-Quellcode privat, kein Installationspaket. | Public documentation, website and demo data. Private application source, no installer. |

## Deine Erfahrung zählt · Share your experience

**Was sollte beim Raumwechsel passieren?** Soll die Musik im ersten Raum weiterspielen oder nur im nächsten zu hören sein? Erzähl uns, wie du deine Lautsprecher im Alltag nutzt. Du kannst auch mitreden, wenn du die App selbst nicht nutzt.

**What should happen when you move rooms?** Should your music keep playing in the first room or follow you to the next one? Tell us how you use your speakers. You can contribute even if you don't use the app.

| Deutsch | English |
| --- | --- |
| [Ideen und Fragen diskutieren](https://github.com/Smogo85/Musikzentrale-Docs/discussions) | [Discuss ideas and questions](https://github.com/Smogo85/Musikzentrale-Docs/discussions) |
| [Einen Fehler melden](FEEDBACK.md#deutsch) | [Report a problem](FEEDBACK.md#english) |
| [Offene Fragen zur Weiterentwicklung](CHANGELOG.md#ausblick) | [Questions for the roadmap](CHANGELOG.md#roadmap) |

**Nur Dokumentation** · Dieses unabhängige Projekt ist keine offizielle Bose-App. Hier gibt es keine Installationspakete oder Quelltexte. Bitte veröffentliche keine privaten Daten.

**Documentation only** · This is an independent project with no affiliation to Bose. This repository provides no installers or source code. Please keep private information out of public posts.
