[Musikzentrale](README.md) / Deutsch · [English](GUIDE.md) · [Feedback](FEEDBACK.md#deutsch)

# Musikzentrale im Alltag

Die Musikzentrale läuft lokal in einem Docker-Container auf einem Netzwerkspeicher (NAS). Du öffnest sie im Browser auf Handy, Tablet oder PC. Die NAS verwaltet Räume, Zeitpläne und Mediathek. In der beschriebenen Anlage übernimmt AfterTouch den lokalen SoundTouch-Dienst. Internetradio, neue Podcastfolgen, Amazon Music und Alexa benötigen Internet. Welche Funktionen verfügbar sind, hängt vom Modell und den eingerichteten Diensten ab.

## Den ersten Sender hören

**Erster Zugriff im Browser** · Öffne die Musikzentrale im Heimnetz über HTTPS. Bei einer Zertifikatswarnung brich ab. Gib dem Browser einen Namen. Lass das Gerät von der Person freigeben, die die Anlage verwaltet. Für die Wiedergabe reicht die Musikfreigabe. **Auch private Funktionen erlauben** ist unter anderem für Durchsagen, Zeitpläne und Änderungen an den Stationstasten nötig.

**Bestehende Anlage** · Nutze beim Wechsel von 3.9 auf 4.0 die Update-Funktion und lade die Seite neu. Räume, Stationstasten, Zeitpläne, Freigaben und die Alexa-Kopplung bleiben erhalten. Die eingerichtete Android-App 1.5 funktioniert mit gültiger Freigabe an derselben Adresse und mit demselben Zertifikat weiter.

**Neuer Haushalt** · Der separate Windows-Assistent ist nur für die Erstinstallation vorgesehen. Die Einführung ist auf Deutsch und Englisch verfügbar, die Bedienoberfläche auf Deutsch.

**Android-App 4.1.1 koppeln** · Das Update ist freiwillig. Installiere es über die vorhandene App. Auch beim Wechsel von 1.5 ist ein einmaliger Scan nötig.

1. Öffne am PC im eigenen Heimnetz **Geräte → Mobilgerät hinzufügen**. Der Code unter **Android-App installieren** dient dem Download mit der Handykamera. Verwende nur eine vertrauenswürdige Installationsdatei.
2. Gib dem Handy einen Namen. **Nur Musik** reicht für die Wiedergabe. **Private Funktionen** erlaubt zusätzlich Ansagen, Klingelverlauf und Zeitpläne. Wähle **Verwaltung** nur auf einem eigenen Handy mit Bildschirmsperre. Wer das per QR-Code gekoppelte Handy im entsperrten Zustand nutzt, kann weitere Geräte ohne erneute Codeeingabe freigeben. **Anzeige übernehmen** ist standardmäßig aus. Auf Wunsch kopierst du Raumwahl, Design und Vollbildansicht einmalig. Bereits gespeicherte Einstellungen für dieselbe Anlage haben Vorrang.
3. Wähle **Verbindungscode erstellen** und lass den Dialog offen. Scanne diesen zweiten Code in der App über **QR-Code scannen**. Er gilt fünf Minuten und nur einmal. Teile ihn mit niemandem.
4. Wähle am PC **Fertig**. Ab 4.0.2 öffnet sich **Geräte → Gekoppelte Geräte**. Die Liste zeigt gültige Zugriffe für Handys und Browser, auch wenn sie gerade offline sind. Bei Verlust eines Handys wähle für den passenden Eintrag **Freigabe entziehen**.

**Zugriff prüfen** · **Online** bedeutet, dass die App oder der Browser in den letzten 50 Sekunden Kontakt zur Anlage hatte. Ein Handy kann im WLAN bleiben und trotzdem **Offline** anzeigen, wenn die App im Hintergrund ist. Unter **Zuletzt verbunden** siehst du den letzten Kontakt.

**Berechtigung ändern** · Wähle mit Verwaltungsrechten unter **Geräte → Gekoppelte Geräte** den Eintrag und dann **Bearbeiten**. Ändere den Namen oder die Rolle, wähle **Speichern** und bestätige einen Rollenwechsel. Kopplung und Ablaufdatum bleiben erhalten. Die eigene Rolle kannst du nur von einem zweiten Gerät mit Verwaltungsrechten ändern.

**Radio starten**

1. Öffne die Musikzentrale im vertrauten Heimnetz und warte auf **Verbunden**.
2. Tippe auf die Raumkarte deines Lautsprechers. Prüfe den Raumnamen im Player und stelle eine niedrige Lautstärke ein.
3. Suche unter **Internetradio** nach einem Sender. Ein kurzer Tipp auf den Treffer startet die Wiedergabe.
4. Über **Klang** erreichst du die Einstellungen für den Lautsprecher. Das Symbol rechts daneben öffnet das Vollbild.

**Mein Zuhause** · Tippe zwischen Player und Presets auf die Begrüßung oder den Raumnamen. Unter **Für dich** findest du Vorschläge passend zu Raum und Tageszeit. Ohne Verlauf dienen die Bose-Tasten als Ausgangspunkt. **Im Haus** zeigt spielende Räume zuerst. Tippe auf einen Raum, um seinen Player zu öffnen.

**Grundriss** · Verschiebe die Lautsprecher unter **Anordnen**. Mit **Eigenes Bild** kannst du eine PNG-, JPG- oder WebP-Datei bis 10 MB auswählen. Bild und Positionen werden nur in diesem Browser oder dieser App gespeichert. Die NAS-Sicherung enthält sie nicht. **Raster** setzt die Positionen zurück. **Bild entfernen** löscht die lokale Bildkopie. Schließe mit **Fertig** ab.

**Musik mitnehmen** · Wische auf dem Grundriss vom spielenden Raum zum Ziel oder wähle **Mitnehmen**. Prüfe vor dem Bestätigen Raum und Lautstärke. Das funktioniert mit Internetradio bei bekannter Senderkennung und mit Musik aus der NAS-Mediathek. Wähle einen einzelnen Lautsprecher im Standby. Er muss ungestummt und lauter als null eingestellt sein. Ein Titel kann im Ziel von vorn beginnen.

**Android-Widget** · Installiere das freiwillige Update unter **Updates** über die vorhandene App und öffne sie einmal. Halte auf dem Android-Startbildschirm eine freie Stelle gedrückt und wähle **Widgets → Musikzentrale → Mein Zuhause**. Der Raumname wechselt zum nächsten erreichbaren Raum. Mit **−** und **+** regelst du die Lautstärke in Fünferschritten. Der Kreispfeil aktualisiert die Anzeige. Bedenke, dass andere auf dem Startbildschirm Raumnamen und Titel sehen können.

**Favoriten** · Der Stern fügt den Sender zu den gemeinsamen Favoriten hinzu.

**Sechs Tasten und 18 Raumfavoriten** · Unter **Presets** zeigt **Bose** die sechs Tasten des gewählten Lautsprechers. **Radio**, **Amazon** und **Eigene** bieten je sechs weitere Plätze pro Raum auf der NAS. Tippe auf den Seitennamen oder wische seitlich über die Kacheln. Für diese Zusatzseiten, den Verlauf und Änderungen brauchst du private Funktionen oder Verwaltungsrechte.

**Einen Platz belegen** · Tippe auf das Plus eines freien Platzes und wähle eine Quelle. Gib bei Internetradio oder Amazon Music mindestens zwei Zeichen ein. Nach einer kurzen Pause erscheinen Vorschläge, auch während die Handytastatur noch Wörter vorschlägt. Tippe beim Treffer auf die sechs Punkte neben dem Abspielpfeil und wähle Seite und Platz. So kannst du einen Sender als Raumfavorit speichern, ohne eine Bose-Taste zu ändern.

**Bearbeiten und schützen** · Tippe auf den Stift oder halte eine Kachel gedrückt und lass sie los. Du kannst den Eintrag umbenennen, verschieben, kopieren oder löschen. Prüfe bei **In anderen Raum kopieren** den Zielraum und die Taste vor dem Speichern. Der Anzeigename gilt nur in der Musikzentrale. **Platz sperren** schützt die Belegung innerhalb der Musikzentrale. Andere Apps und die Tasten am Lautsprecher können sie weiterhin ändern. Mit **Sperre aufheben** gibst du den Platz wieder frei.

**Zuletzt gehört** zeigt pro Raum bis zu 16 verschiedene Einträge, die über die Musikzentrale mit privater Freigabe gestartet wurden. Häufig gewählte, noch ungespeicherte Einträge schlägt die App zum Speichern vor.

**Direkt auf eine Bose-Taste ziehen** · Wähle zuerst den Raum. Ziehe einen Radiosender oder einen Amazon-Music-Treffer in der Musikzentrale am Punktegriff neben dem Abspielpfeil auf eine der sechs Bose-Tasten. Sind die Tasten außerhalb des Bildes, erscheint eine Leiste mit allen sechs Plätzen. Ein freier Platz wird direkt belegt. Vor dem Ersetzen oder Verschieben eines schon gespeicherten Titels fragt die App nach.

**Bose-Tasten sortieren** · Halte am Handy eine belegte Taste kurz fest und ziehe sie auf das Ziel. Am PC ziehst du mit der Maus oder drückst auf einer fokussierten Taste **Alt + Pfeil links/rechts**. Zwei belegte Tasten tauschen ihre Inhalte. Bei einem freien Ziel wird der bisherige Platz frei. Lass außerhalb der Tasten los, um abzubrechen.

**Rückgängig** ist nach dem Speichern oder Sortieren auf der Bose-Seite zwölf Sekunden verfügbar. Hat inzwischen jemand die Belegung geändert, bleibt der neuere Stand erhalten. Änderungen erfordern private Funktionen oder Verwaltungsrechte und gelten für alle, die diesen Lautsprecher nutzen. Prüfe danach Zeitpläne, die eine Tastennummer verwenden.

**Schnellzugriff und Vollbild** · Wische am Griff des Mini-Players nach oben, um die Presets zu öffnen. Ein Tipp auf den Griff vergrößert den Player. Wische im Vollbild seitlich über die Titelanzeige oder das Cover, um zwischen belegten Bose-Tasten zu wechseln. Wische neben dem Cover, um die Ansicht zu wechseln. Halte einen Pfeil gedrückt, um den nächsten Eintrag vorab zu sehen. Über die Raumwahl siehst du Quelle und Lautstärke. Der Einschlaftimer zeigt die verbleibende Zeit an.

**Darstellung** · Wähle am Reglersymbol **Kompakt**, **Normal** oder **Große Cover**. Die Auswahl gilt für diesen Browser oder diese App. Mit Verwaltungsrechten findest du hier auch die **Preset-Sicherungen**. Ein einzelner Presetstand stellt die Bose-Tasten wieder her. Die Zusatzseiten sind Teil der vollständigen NAS-Sicherung.

## Titelanzeige und Verlauf

**Welches Lied läuft gerade?** Bei unterstützten Radiosendern zeigt **Läuft jetzt** Interpret, Titel und, falls verfügbar, das Cover. Unter **Verlauf** findest du bis zu zehn vorherige Titel des Senders. Tippe auf die Lupe neben einem Lied, um es in Amazon Music zu suchen. Das Radio läuft während der Suche weiter. Tippe beim erkannten Titel oder im Verlauf auf den Stern. Unter **Mein Zuhause → Radio-Titel** findest du deine Merkliste und kannst mit der Lupe nach Titel und Interpret suchen.

**Direkt am Lautsprecher** · Wähle einen einzelnen SoundTouch mit Display und starte einen unterstützten Sender über **Internetradio** oder eine passend eingerichtete Stationstaste. Unter dem Sendernamen kann wieder **Interpret – Titel** erscheinen. Die Zeile **Gerätedisplay** zeigt, ob der Lautsprecher den Text oder einen Titelwechsel bestätigt hat.

Die Anzeige im Player und die am Gerät können voneinander abweichen. Sie hängen von den Senderdaten und vom Modell ab. Bei fehlenden Daten bleibt der Sendername sichtbar. Scheitert der Verbindungsaufbau, kannst du **Ohne Titel starten** wählen, falls angeboten.

**Zweite Radiozeile** · Auf SoundTouch 20, 30 und Portable kannst du unter **Geräte → Bose Audio → Display** die Reihenfolge von Interpret und Titel ändern, nur den Titel anzeigen oder **Nur Sender** wählen. Die Änderung greift bei unterstützten Radiosendern über die NAS ab der nächsten Titelabfrage.

## Amazon Music

**Vom Radio zum Wunschtitel** · Öffne bei **Läuft jetzt** die Amazon-Music-Suche oder nutze die Lupe im **Verlauf**. Interpret und Titel sind bereits eingetragen. Prüfe den ausgewählten Raum und tippe auf den passenden Treffer, um die Wiedergabe anzufordern.

**Selbst suchen** · Gib mindestens zwei Zeichen ein. Nach einer kurzen Pause erscheinen bis zu acht Vorschläge mit Cover. Erst **Suchen** oder die Eingabetaste aktualisiert die gemeinsame Trefferliste in Sonn. **Aktualisieren** lädt diese Liste neu.

**Für später merken** · Ziehe einen Treffer am Punktegriff auf eine Stationstaste. Tippe auf den Griff, wenn du den Platz lieber aus einer Liste wählen möchtest. Für Alben und Playlists wähle **In Sonn öffnen**.

Die Anbindung über Sonn ist experimentell. Sie setzt eine eingerichtete Sonn-Verbindung und einen Amazon-Music-Zugang voraus, der den gewünschten Titel abspielen darf. Eine gespeicherte Taste verweist auf den Titel und enthält keine Kopie der Musik.

## Alexa

**Wie laut ist es gerade?** Der separat eingerichtete deutsche Alexa-Skill kann die Lautstärke eines aktiven Lautsprechers abfragen und ändern. Öffne den Skill und nenne den gewünschten Raum.

| Beispiel nach dem Öffnen | Ergebnis bei Startwert 20 |
| --- | --- |
| „Erhöhe die Lautstärke im Studio um vierzig Prozent.“ | Der Wert steigt um 8 auf 28. |
| „Stelle die Lautstärke im Studio auf vierzig Prozent.“ | Der Wert wechselt auf 40. |
| „Mach die Musik im Studio halb so laut.“ | Der Wert sinkt auf 10. |

Ersetze „Studio“ durch deinen eingerichteten Raumnamen. Die Befehle gelten einzeln. Über die zusätzliche Matter-Brücke lassen sich auch eingerichtete Sender und Geräte in Alexa-Routinen einbinden. Im Alexa-Simulator ließen sich per Texteingabe ein Sender starten, die Lautstärke ändern und der Lautsprecher in Standby schalten. Der Sprachtest am Echo steht noch aus.

## Räume verbinden oder wechseln

| Ziel | So geht es |
| --- | --- |
| In zwei Räumen dasselbe hören | Starte im ersten Raum die Musik. Öffne **Gruppe** und wähle beim zweiten Raum im Standby **Hinzufügen**. Prüfe vorher beide Lautstärken. |
| Die Musik in den nächsten Raum mitnehmen | Wähle **Mitnehmen** und einen Raum im Standby, dessen Ton eingeschaltet ist. Der Zielraum behält seine eigene Lautstärke innerhalb der gesetzten Grenze. |
| Eine Kombination wiederverwenden | Öffne **Gruppe → Gespeicherte Gruppen & Szenen**. Eine Radioszene merkt sich neben den Räumen auch den Sender. |

**Mitnehmen** funktioniert mit Internetradio, eigenen Titeln der Mediathek und Podcasts. Die Zentrale wartet auf den bestätigten Start im Ziel, bevor sie den bisherigen Raum in Standby schaltet. Bei Podcasts versucht sie, die Abspielposition zu übernehmen. Die übrige Warteschlange bleibt im ersten Raum. Bei aktiven Gruppen, Bluetooth, TV und externen Musikdiensten steht die Übergabe nicht zur Verfügung.

**TV-Eingang erneut wählen** · Wenn eine SoundTouch 300 allein TV-Ton wiedergibt, kannst du unter **Fernsehton teilen** den TV-Eingang erneut wählen. Die Soundbar schaltet kurz auf HDMI 1 und zurück. Die Anzeige bestätigt den Eingang. Ob der Ton nach einem Ausfall wiederkommt, ist noch offen.

**Bose Audio** · Öffne mit privater Freigabe oder Verwaltungsrechten **Geräte → Bose Audio** und wähle den Raum. Welche Regler erscheinen, hängt vom Lautsprecher und seinem Zubehör ab. Beim Wireless Link stellst du den Klang am Verstärker ein.

1. Wähle **Klang**, ändere einen Regler und tippe auf **Klang übernehmen**. Warte auf die Bestätigung des Geräts.
2. Wähle **Aktuellen Klang speichern** und vergib einen Namen. Auf der NAS ist Platz für zwölf Profile je Einzelgerät oder Stereopaar. Wenn du ein Profil löschst, bleibt der aktuelle Klang erhalten.
3. Für leise Musik kannst du **Loudness · Leise hören** wählen. Das Profil hebt verfügbare Bässe und Höhen manuell an. Es passt sich späteren Lautstärkeänderungen nicht automatisch an.

**Abgleich** · Wähle am einzelnen Lautsprecher im Standby **Räume synchronisieren**, wenn der Ton überall gleichzeitig ankommen soll. Für Fernsehton kann **Hauptraum bevorzugen** besser zum Bild passen. Andere Räume können dann etwas später zu hören sein.

**Gruppenschutz** · Starte Internetradio im Hauptraum und füge einzelne Räume hinzu. Mit **Gruppenschutz aktivieren** darf die Zentrale nach einem kurzen Netzausfall versuchen, einen zurückgekehrten Lautsprecher aus dem Standby wieder einzubinden. Der Schutz gilt nur für diese Sitzung und höchstens sechs Stunden. Beende ihn vor einem geplanten Abschalten.

## Musik und Podcasts

**Meine Musik** durchsucht Titel, Interpreten und Alben. Wähle **Neu einlesen**, wenn neue Dateien fehlen. Unter **Podcasts** kannst du öffentliche RSS- oder Atom-Feeds hinzufügen. Verwende keine persönlichen Abolinks, da alle Nutzer der Anlage die Abos sehen.

Mit **+** hängst du einen Eintrag an die Warteschlange an. **▶** im Katalog startet die Auswahl sofort. Jeder Raum hat eine eigene Warteschlange. Ein Stereopaar teilt sich eine Liste. Löse vor dem Start aus dem Katalog eine bestehende Multiroom-Gruppe.

**Spotify Connect** · Wähle einen Raum und prüfe unter **Mediathek → Spotify Connect** den Gerätenamen. „Connect erreichbar“ bestätigt nur, dass der Lautsprecher antwortet. Tippe auf **Spotify öffnen**, starte dort die Musik und wähle über das Gerätesymbol denselben Raum. Die Anmeldung bleibt bei Spotify.

Unter **+ Link** kannst du einen kopierten Spotify-Link benennen und speichern. Alle Nutzer der Anlage sehen die Favoriten. Die sechs Schnellzugriffe pro Raum öffnen Links in Spotify und lassen die Stationstasten am Lautsprecher unverändert. Bei Spotify-Wiedergabe überspringen Durchsagen und Klingeln den Raum. Die Geräteerkennung ist bestätigt. Titelanzeige und Steuerung mit einem angemeldeten Spotify-Konto sowie die Linkübergabe auf einem Android-Gerät müssen noch erprobt werden.

**AirPlay** · Öffne **Mediathek → AirPlay** und tippe auf **Neu prüfen**. Ein Tipp auf einen Raum wechselt nur die Ansicht. Starte die Musik auf dem iPhone, iPad oder Mac im selben Heimnetz. Wähle im AirPlay-Menü des Apple-Geräts einen Lautsprecher oder mehrere geeignete AirPlay-2-Geräte. Zum Beenden wählst du dort wieder die eigenen Lautsprecher des Apple-Geräts.

Die Musik geht direkt an die Lautsprecher. Die Musikzentrale braucht dafür keine Apple-Anmeldung. Welche Titelinformationen, Cover und Tasten verfügbar sind, hängt von der Musik-App und dem Lautsprecher ab. Die Gerätesuche ist bestätigt. Die Versionsangabe ist eine Einschätzung. Der Hörtest und die synchrone Wiedergabe in mehreren Räumen stehen noch aus.

**Wichtig für Türklingeln und Durchsagen** · Solange ein Raum AirPlay als Quelle meldet, wird er auch bei pausierter Musik übersprungen. Wähle dafür zusätzlich einen Raum mit laufendem Internetradio.

## Durchsagen

Öffne **Szenen → Durchsage an Räume** oder **Gruppe → Durchsage an Räume**. Wähle eine der acht deutschen Vorlagen oder erstelle mit **+ Eigener Text** eine Ansage mit bis zu 200 Zeichen und rund 24 Sekunden Länge.

- **Klar · NAS ohne PC** ist bei neuen Ansagen vorausgewählt. Mit eingerichtetem Piper-Dienst erstellt die NAS aus deinem Text bis zu 22 Sekunden Sprache. Lass den Editor geöffnet, bis die Ansage fertig ist. Bis zu 25 eigene Ansagen stehen allen Nutzern der Anlage zur Verfügung.
- Gespeicherte Ansagen behalten ihre Stimme. Zur Umstellung bearbeite die Ansage, wähle die neue Stimme und speichere erneut. **Gerätestimme · ohne PC** ist eine Alternative, wenn „Klar“ ausfällt. Nur **Hedda · Originalstimme** benötigt zum Erstellen den eingerichteten Windows-PC mit angemeldetem Benutzer.
- **Hier anhören** spielt die Vorschau nur auf deinem Handy oder PC ab. **Ansage speichern** macht die Ansage für alle mit privater Freigabe zugänglich. Verzichte auf vertrauliche Texte.
- Wähle einzelne Lautsprecher mit laufendem Internetradio aus. Für ruhende Geräte aktiviere **Auch aus Standby wecken**. Prüfe die Lautstärke und starte die Durchsage mit **In … ansagen**.

Gruppen, Stereopaare, stummgeschaltete Geräte und andere Quellen werden übersprungen. Die Räume können leicht zeitversetzt starten. Nach der Ansage versucht die Zentrale, das Radio wiederzugeben oder den vorherigen Standby wiederherzustellen. Prüfe bei einer Warnung Quelle und Lautstärke im jeweiligen Raum.

**Türklingeln** · Öffne **Szenen → Türklingeln** und wähle eine der beiden Klingeln. Lege für jede einzeln Räume, Lautstärke, Klingelton und Durchsage fest. Die **Klingellautstärke** lässt sich für jede Tür von 1 bis 100 % einstellen und gilt für alle dort ausgewählten Räume. Neue Profile starten bei 45 %. Gespeicherte Werte bleiben erhalten. Niedrigere Raumgrenzen haben Vorrang. Gewöhnliche Durchsagen bleiben auf 30 % begrenzt. Aktiviere **Auch aus Standby wecken** nur für eine Klingel, die ruhende Lautsprecher einschalten soll.

Wähle zuerst **Speichern** und dann **Klingel testen**. Der Test kann in den ausgewählten Räumen hörbar sein. Er verwendet die gespeicherten Werte und beachtet die Ruhezeit. Bleibt es still, prüfe im **Klingelprotokoll**, ob die Klingel deaktiviert war, die Ruhezeit galt oder eine Wiederholung unterdrückt wurde. Nach regulärem Abschluss kehren die Lautsprecher zum vorherigen Radiopegel oder in den Standby zurück. Der Prozentwert im Protokoll zeigt den wiederhergestellten Pegel.

**Klingelprotokoll** · Die Liste zeigt bis zu 40 Meldungen beider Türen aus den letzten sieben Tagen. Auch bei ausgeschalteter Ausgabe können Einträge entstehen. **Verlauf löschen** entfernt nach Bestätigung den Verlauf beider Türen. Einstellungen und frühere Sicherungen bleiben erhalten.

**Leise einschalten** · Springt die Lautstärke eines leise eingestellten Lautsprechers beim Aufwachen auf 10 Prozent, versucht die Zentrale einmal, den vorherigen Pegel innerhalb der Raumgrenze wiederherzustellen. Manuelle Änderungen haben Vorrang. Bei Gruppen, Stummschaltung oder laufenden Durchsagen greift die Korrektur nicht ein.

**Sanfter Übergang** · Unter **Geräte → Bose Audio → Klang** kannst du das Radio in einem Einzelraum vor einer normalen Durchsage leiser werden lassen. Beim Quellenwechsel gibt es eine kurze Pause. Sobald der Sender wieder stabil läuft, steigt die Lautstärke schrittweise. Nach einem manuellen Eingriff prüfe den Pegel. Türklingeln bleiben unverändert.

## Automatik und Hilfe

- **Zeiten** öffnet Wecker und Einschlaftimer. Die NAS führt Zeitpläne auch bei geschlossenem Browser aus.
- **Profile** speichert Klangeinstellungen. Grenzen für die Lautstärke legst du getrennt unter **Automatik** fest.
- **Ein Raum fehlt** · Unter **Geräte → Diagnose & Sicherungen → Netzwerk** zeigt Grün erfolgreiche Messungen, Orange mindestens einen Ausfall und Grau fehlende Daten. Mit **Geräte → Gerät hinzufügen → Im Heimnetz suchen** kannst du erneut suchen.
- **Ein Titel fehlt** · Manche Sender liefern zeitweise keine aktuellen Titelinformationen. Prüfe, ob der Ton weiterläuft und ob ein anderer Sender Titel anzeigt.

**Störungen prüfen** · Öffne mit privaten Funktionen oder Verwaltungsrechten **Geräte → Diagnose & Sicherungen → Betrieb**. **Störungen** zeigt Warnungen, **Alle** auch erneute Startversuche und die Rückkehr zum Normalbetrieb. Bei einem Radioabbruch versucht die Zentrale, die Verbindung wiederherzustellen. Bei einigen Sendern kann sie in einem Einzelraum einen anderen Übertragungsweg für dasselbe Programm nutzen. Die Stationstasten bleiben unverändert.

**Android-Meldungen** · Wähle in der App 4.1.1 unter **Betrieb** die Option **Meldungen auf diesem Handy einrichten** und erlaube Benachrichtigungen. Die freiwillige Verbindung braucht eine erreichbare NAS und arbeitet ohne externen Push-Dienst. Sie verbraucht Akku. Android kann Meldungen im Energiesparmodus verzögern. Über **Beenden** im dauerhaften Hinweis schaltest du sie aus.

**Update im Standby** · Mit Verwaltungsrechten kannst du unter **Betrieb** ein bereitgestelltes Paket für eine Uhrzeit in Berlin einplanen. Die Zentrale prüft ab dann 30 Minuten lang, ob alle sichtbaren verwalteten Lautsprecher Standby melden. Sie startet das Update erst nach erfolgreicher Sicherung und erneuter Prüfung. Fehlt ein geeignetes Zeitfenster, verfällt der Auftrag. **Planung aufheben** bricht die Planung ab. Spätere Pakete brauchen eine eigene Freigabe.

**Lautsprecher hinzufügen** · Löse den Lautsprecher zuerst aus einer Gruppe oder einem Stereopaar und schalte ihn dann in Standby. Öffne **Geräte → Gerät hinzufügen → Im Heimnetz suchen**. Die Suche allein ändert nichts am Lautsprecher. Du kannst ihn einfach aufnehmen oder mit Verwaltungsfreigabe **Gerät hinzufügen und vollständig einrichten** wählen.

Prüfe in der Vorschau alle sechs Tasten. Du kannst die Sender prüfen und reparieren, die Belegung eines anderen Raums kopieren, eine gespeicherte Vorlage nutzen oder alle Plätze leeren. Auch freie Plätze können vorhandene Belegungen ersetzen. Bestätige erst nach der Prüfung. Die Zentrale sichert die Belegung. Ein Serverwechsel kann den Lautsprecher neu starten. Lass Strom und Netzwerk angeschlossen.

**Ohne Ton prüfen** kontrolliert die Gerätemeldungen. Ob ein Sender spielt, zeigt erst eine Hörprobe. Die Einrichtung mit unveränderter Belegung wurde am Gerät geprüft. Kopieren, Vorlagen und Leeren wurden simuliert.

**Weitere Räume für Alexa** · Wähle bei der Einrichtung optional **Raumnamen und Radiotasten für Alexa freigeben**. Bei einem bereits eingerichteten Lautsprecher findest du **Nur für Alexa freigeben** unter **Einrichtung und Preset-Vorlagen**. Dort kannst du die zusätzliche Freigabe wieder entfernen. Falls neue Schalter fehlen, starte in Alexa die Gerätesuche.

Die Matter-Brücke meldet „Automatische Aufnahme aktiv“. Das bestätigt die Bereitschaft der Brücke. Das Hinzufügen und Entfernen eines weiteren Raums wurde bisher nur simuliert. Der separate Sprach-Skill bleibt unverändert.

[Änderungen und Ausblick](CHANGELOG.md) · [Frage stellen oder Fehler melden](FEEDBACK.md#deutsch)
