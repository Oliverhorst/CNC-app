# CNC-Zeichen-App

🇬🇧 [English version](README.md)

Zeichnen im Browser – G-Code erzeugen – mit einem DIY-GRBL-Router fräsen. Alles in **einer einzigen HTML-Datei**, ohne Installation und ohne Server. Läuft auf PC, Tablet und Handy (Maschinensteuerung per USB nur mit Chrome/Edge am PC oder Android).

![Zeichnen](docs/01-zeichnen.png)

## Funktionen

- **Zeichnen:** Linie, Winkel, Freihand, Radius, Vieleck, Viereck, Kreis, Text, Zahnrad, Relief aus Graustufenbild; Fang, Maße, Undo/Redo
- **Fräsen:** Werkzeugliste, Tiefe/Zustellung, Taschen, Gleich-/Gegenlauf, Spindel M3/M5, Vorschau inkl. 3D-Ansicht und Fräsbild-Simulation
- **G-Code:** kopieren oder als `.nc` speichern (Dateiname wird abgefragt)
- **Projekte:** speichern/laden als `.cncjson` (Dateiname wird abgefragt)
- **Maschine (GRBL 1.1 über Web Serial / USB):** Verfahren (Jog), Nullpunkt setzen, Auftrag senden mit Fortschritt, Pause/Stopp, Werkzeugwechsel-Dialog, Opferplatte planfräsen, GRBL-Einstellungen
- **Mehrere Teile auf einer Platte:** Teile aus Zeichnung oder G-Code-Dateien laden, per Maus verschieben, **in 15°-Schritten drehen** und automatisch **anordnen**
- Deutsch/Englisch umschaltbar, Hell/Dunkel automatisch

![Maschine – Steuern](docs/02-maschine-steuern.png)

## Neu in Version 4.0

- **Teile drehen** (↺ / ↻, 15°-Schritte) im Maschinen-Dialog, Seite „Auftrag“. Beim Senden bzw. Speichern wird der G-Code mathematisch mitgedreht (inkl. Kreisbögen).
- **Anordnen mit Drehen:** Mit dem Haken „Beim Anordnen drehen“ probiert die App Ausrichtungen (0° / 90°) und Reihenfolgen durch und wählt die Variante mit der kleinsten belegten Plattenhöhe – so passen mehr Teile auf eine Platte. Teile mit frei eingestelltem Winkel (z. B. 45°) behalten ihren Winkel. *Maserung beachten:* Haken entfernen, wenn Teile nicht gedreht werden dürfen.
- **G-Code als `.nc` speichern** mit Namensabfrage, ebenso beim Speichern eines Auftrags.
- Überarbeitete Farbgebung (Hell- und Dunkelmodus).

![Anordnen](docs/03-anordnen.png)

## Benutzung

1. `CNC-Zeichen-App.html` im Browser öffnen (Doppelklick genügt).
2. Zeichnen, Kontur wählen, **Fräsen** einstellen.
3. **G-Code** → kopieren oder *Speichern (.nc)*, oder **An Maschine** übergeben.
4. Im Dialog **Maschine**: Baudrate (meist 115200) wählen, **Verbinden**, Port auswählen, Nullpunkt setzen, **Auftrag starten**.

Ausführliche Anleitung: Schaltfläche **Hilfe** in der App.

## Voraussetzungen

| Funktion | Browser |
|---|---|
| Zeichnen, G-Code erzeugen/speichern | alle aktuellen Browser |
| Maschine per USB (Web Serial) | Chrome / Edge (PC, Android), Datei per `https://` oder `file://` |

Getestet mit GRBL 1.1 auf einem selbstgebauten Router (USB-Seriell, z. B. CH340).

## Sicherheit

Fräsen ist gefährlich. Not-Aus bereithalten, Werkstück sicher spannen, Maschine nie unbeaufsichtigt laufen lassen. G-Code vor dem ersten Lauf in der Vorschau prüfen und „Luftschnitt“ (Z angehoben) testen. Nutzung auf eigene Gefahr.

## Lizenz

Noch festzulegen (z. B. MIT).
