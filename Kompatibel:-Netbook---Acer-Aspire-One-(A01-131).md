| Gerätemodel          | Aspire one 1-131 (A01-131-C3UH, 106C-1.08)                                                           |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| Eckdaten             | Intel Celeron N3050 (Dual core, 2 Threads @ 1.6 GHz) 64 bit, 2 GB RAM, 32 GB SSD, 11,6 Zoll Monitor, |
| Markteinführung      | CPU Q1/2015, Notebook 11.2015                                                                        |
| Lernstick-Version    | 2017-03-16 (Debian 8, 32 Bit)                                                                        |
| Getestet             | 2018-01                                                                                              |
| Zuletzt aktualisiert | 2018-03-07                                                                                           |
| Fazit                | Grundsätzlich funktioniert. Siehe UEFI-Einstellungen.                                                |

### Checkliste

| Booten ab DVD                                                    | Kein eingebautes Laufwerk, externer USB-Laufwerk ? |
| ---------------------------------------------------------------- | -------------------------------------------------- |
| Booten ab USB                                                    | Ja, mit korrekter UEFI-Einstellungen               |
| Booten ab SD-Karte                                               | (nicht getestet)                                   |
| Touchpad (bewegen, klicken, drag\&drop, scrollen)                |                                                    |
| Touchscreen                                                      | \-                                                 |
| Netzwerkverbindung via Ethernet                                  | \-                                                 |
| Netzwerkverbindung via WLAN                                      | Ja                                                 |
| Tonausgabe über Lautsprecher                                     | Ja                                                 |
| Tonausgabe schaltet stumm, wenn Kopfhörer angesteckt werden      |                                                    |
| Tonaufnahme via eingebautem Mikrofon (z. B. mit Audacity testen) |                                                    |
| Tonaufnahme via Headset                                          |                                                    |
| Webcam (z. B. mit Cheese testen)                                 |                                                    |
| Projektor (als Zweitbildschirm und auch gespiegelt)              |                                                    |
| 3D-Grafik (z. B. mit Extreme TuxRacer testen)                    |                                                    |
| Bluetooth-Adapter (z. B. Verbindung zum Smartphone testen)       |                                                    |
| Suspendieren                                                     |                                                    |
| Aufwachen nach Suspendieren (WLAN nochmals testen\!)             |                                                    |
| Multimedia-Tasten (Start/Stop, vorwaerts, rueckwaerts)           |                                                    |
| Anzeige Ladestand der Batterie                                   | Ja                                                 |

#### UEFI-Einstellungen

  - Security \> Set Supervisor Password: setzen(\!)
  - Boot \> Boot Mode: UEFI
  - Boot \> Secure boot: Enabled
  - Boot \> Priority order: USB CDROM zu oberst
  - Security \> Erase all SecureBoot settings
  - Security \> Restore SecureBoot factory
