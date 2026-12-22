<p align="center"><img src="bilder/symbol.png" width="160" alt="Divinus Capture"></p>

# Divinus Capture

Divinus Capture nimmt deine Spiele auf. Es läuft leise im Hintergrund und hält die letzten Minuten bereit. Drückst du die Taste, wird daraus ein Clip.

- **Replay:** speichert auf Tastendruck die letzten Sekunden oder Minuten, bis zu einer halben Stunde.
- **Aufnahme:** nimmt so lange auf, wie du willst.
- **Screenshots:** vom ganzen Bildschirm, vom Fenster oder von einem Bereich, den du aufziehst.
- **Mediathek:** alle Clips und Bilder an einem Ort, nach Spiel sortiert, mit Favoriten.
- **Editor:** Clips kürzen und für Discord klein genug speichern.

Alles bleibt auf deinem PC. Kein Konto, keine Cloud, kein Abo.

## Download

**[Divinus Capture herunterladen](https://github.com/konare-dev/divinus-capture/releases/latest/download/DivinusCapture-win-Setup.exe)**

Setup starten, fertig. Das Programm installiert sich ohne Adminrechte für deinen Benutzer und legt eine Verknüpfung auf den Desktop und ins Startmenü. Updates kommen von selbst: Es lädt sie im Hintergrund und spielt sie beim nächsten Start ein. Deine Einstellungen und Clips bleiben dabei erhalten.

Ältere Versionen und die Änderungen stehen unter [Releases](https://github.com/konare-dev/divinus-capture/releases).

## Voraussetzungen

- Windows 10 oder 11, 64 Bit
- Grafikkarte von NVIDIA, AMD oder Intel

Getestet ist bisher nur NVIDIA. AMD und Intel sollten laufen, konnte ich aber noch nicht prüfen. Wenn du so eine Karte hast, sag mir gern Bescheid, ob alles klappt.

## „Der Computer wurde durch Windows geschützt“

Diese Meldung kann beim ersten Start des Setups kommen. Klick auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

Der Grund: Windows kennt Programme nur, wenn sie mit einem gekauften Zertifikat signiert sind. Das kostet jedes Jahr Geld, darum ist Divinus Capture nicht signiert. Mit dem Programm selbst hat die Meldung nichts zu tun.

## Fehler gefunden?

Schreib mir auf Discord: **konare**

Am besten mit dem Fehlerprotokoll. Das findest du in Divinus Capture unter Einstellungen, Über, „Fehlerprotokoll speichern“. Es legt eine ZIP-Datei auf deinen Desktop, ohne Clips und ohne persönliche Daten.

## Lizenzen

Divinus Capture nutzt FFmpeg (LGPL) und die Schriften Cinzel, Inter und Rajdhani (Open Font License). Die Lizenztexte liegen nach der Installation im Ordner `Lizenzen` des Programms. Den Quellcode der verwendeten FFmpeg-Version (n8.1.3-35-gf1acb0a266) findest du [hier](https://github.com/FFmpeg/FFmpeg/tree/f1acb0a2666c78d92688f4c3d2803a132f5590f6), die Bauanleitung des Builds bei [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds).
