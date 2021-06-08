# Test mit Lernstick-Version 2021-03-20 (Debian 10)

| Gerätemodel          | MacBookPro 15" (2016)                   |
| -------------------- | --------------------------------------- |
| Eckdaten             | inkl. Touchbar                          |
| Markteinführung      | 2016                                    |
| Lernstick-Version    | 2021-03-20 (Debian 10)                  |
| Getestet             | 8.06.2021                               |
| Zuletzt aktualisiert | 8.06.2021                               |
| Fazit                | Status (in progress)                    |

### Checkliste (in Arbeit)

| Booten ab DVD                                                    | nicht getestet, wahrsch. nicht mögl., wegen USB-C only Anschlüssen |
| ---------------------------------------------------------------- | ------------------------------------------------------------------ |
| Booten ab USB                                                    | Ja - Alt-Taste gedrückt halten                                     |
| Booten ab SD-Karte                                               | nicht getestet                                                     |
| Touchpad (bewegen, klicken, drag\&drop, scrollen)                | Ja                                                                 |
| TouchBar                                                         | Ja (mit GNOME und Cinnamon getestet)                                     |
| Touchscreen                                                      | nicht vorhanden an MacBook Pro                                     |
| Netzwerkverbindung via Ethernet                                  | Ja - mit Thunderbolt/USB-C Adapter                                 |
| Netzwerkverbindung via WLAN                                      | Nein                                                               |
| Tonausgabe über Lautsprecher                                     | Nein - Alternativ: Bluetooth Lautsprecher geht!                    |
| Tonausgabe schaltet stumm, wenn Kopfhörer angesteckt werden      |                                                                    |
| Tonaufnahme via eingebautem Mikrofon (z. B. mit Audacity testen) | Nein                                                               |
| Tonaufnahme via Headset                                          | nicht getestet                                                     |
| Webcam (z. B. mit Cheese testen)                                 | Ja                                                               |
| Projektor (als Zweitbildschirm und auch gespiegelt)              | nicht getestet                                                     |
| 3D-Grafik (z. B. mit Extreme TuxRacer testen)                    | nicht getestet                                                     |
| Bluetooth-Adapter (z. B. Verbindung zum Smartphone testen)       | Ja, nur mit Bluetooth Lautsprecher getestet                        |
| Suspendieren                                                     | Ja, aber Verbindung zum USB Stick getrennt                         |
| Aufwachen nach Suspendieren (WLAN nochmals testen\!)             | Ja, aber Neustart zwingend erforderlich, weil USB getrennt         |
| Multimedia-Tasten (lauter, leiser, stumm)                        | Nein, hat aber vorher schonmal funktioniert (Version Debian 10)    |
| Anzeige Ladestand der Batterie                                   | Ja                                                                 |




# Test mit Lernstick-Version 2021-05-19 (Debian 11)

Achtung: TouchBar funktioniert nicht, anscheinend liegt das an Debian 11, 
welches zum aktuellen Zeitpunkt noch eine Vorabversion ist! 
(Datum: 2021-06-07)

| Gerätemodel          | MacBookPro 15" (2016)                   |
| -------------------- | --------------------------------------- |
| Eckdaten             | inkl. Touchbar                          |
| Markteinführung      | 2016                                    |
| Lernstick-Version    | 2021-05-19 (Debian 11)                  |
| Getestet             | 7.06.2021                               |
| Zuletzt aktualisiert | 7.06.2021                               |
| Fazit                | Status (fertig)                         |

### Checkliste

| Booten ab DVD                                                    | nicht getestet, wahrsch. nicht mögl., wegen USB-C only Anschlüssen |
| ---------------------------------------------------------------- | ------------------------------------------------------------------ |
| Booten ab USB                                                    | Ja - Alt-Taste gedrückt halten                                     |
| Booten ab SD-Karte                                               | nicht getestet                                                     |
| Touchpad (bewegen, klicken, drag\&drop, scrollen)                | Ja                                                                 |
| TouchBar                                                         | Nein (mit GNOME und Cinnamon getestet)                                                               |
| Touchscreen                                                      | nicht vorhanden an MacBook Pro                                     |
| Netzwerkverbindung via Ethernet                                  | Ja - mit Thunderbolt/USB-C Adapter                                 |
| Netzwerkverbindung via WLAN                                      | Nein                                                               |
| Tonausgabe über Lautsprecher                                     | Nein - Alternativ: Bluetooth Lautsprecher geht!                    |
| Tonausgabe schaltet stumm, wenn Kopfhörer angesteckt werden      |                                                                    |
| Tonaufnahme via eingebautem Mikrofon (z. B. mit Audacity testen) | Nein                                                               |
| Tonaufnahme via Headset                                          | nicht getestet                                                     |
| Webcam (z. B. mit Cheese testen)                                 | Nein                                                               |
| Projektor (als Zweitbildschirm und auch gespiegelt)              | nicht getestet                                                     |
| 3D-Grafik (z. B. mit Extreme TuxRacer testen)                    | nicht getestet                                                     |
| Bluetooth-Adapter (z. B. Verbindung zum Smartphone testen)       | Ja, nur mit Bluetooth Lautsprecher getestet                        |
| Suspendieren                                                     | Ja, aber Verbindung zum USB Stick getrennt                         |
| Aufwachen nach Suspendieren (WLAN nochmals testen\!)             | Ja, aber Neustart zwingend erforderlich, weil USB getrennt         |
| Multimedia-Tasten (lauter, leiser, stumm)                        | Nein, hat aber vorher schonmal funktioniert (Version Debian 10)    |
| Anzeige Ladestand der Batterie                                   | Ja                                                                 |

### Kommentare

Nach dem Start: 
Unter Gnome rechts oben das Tastaturlayout von ch auf de (Deutsch (Deutschland, Mac Spezial) umstellen,
dann geht auch das @ schreiben mit OPTION+L

Das MacBook startet, Treiber für Maus & Tastatur sind inzwischen
integriert. WLANs können gesucht werden, aber die Verbindung klappt nicht. 
(Getestet mit UniFi WLAN Access Point + OnePlus Nord Access Point mit 2,4 GHz getestet, 5GHz Hotspot wird nicht gefunden)
Internetzugang via per USB angeschlossene Hotspots (z.B. Telefon) funktioniert. 

Gerät hat nur Typ-C Ports, deshalb ist ein Adapter für den Live USB-Stick notwendig, wenn er kein integriertes USB-C hat. 
Ein Drucker, sowie andere USB-A Geräte können über einen Typ-C USB Hub angeschlossen werden.

Kopiert von [Kompatibel: Notebook Apple MacBookPro 15" 2017](https://github.com/imedias/lernstickAdvanced/wiki/Kompatibel:-Notebook-Apple-MacBookPro-15%22-2017)
> Bluetooth und das korrekte HiDPI Setting sollte theoretisch
> funktionieren: [-\> roadrunner2 @GitHub](https://gist.github.com/roadrunner2/1289542a748d9a104e7baec6a92f9cd7)
> 
> Rechtsklick ist rechts unten auf dem Trackpad. Im «Optimierungswerkzeug»
> kann dies auf "mit zwei Fingern" umgestellt werden.
