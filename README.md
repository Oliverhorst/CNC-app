# CNC Drawing App

🇩🇪 [Deutsche Version](README.de.md)

Draw in the browser – generate G-code – mill with a DIY GRBL router. Everything lives in **a single HTML file**: no installation, no server. Works on PC, tablet and phone (machine control over USB needs Chrome/Edge on a PC or Android).

![Drawing](docs/01-zeichnen.png)

## Features

- **Drawing:** line, angle, freehand, radius, polygon, rectangle, circle, text, gear, relief from a grayscale image; snapping, dimensions, undo/redo
- **Milling:** tool list, depth/step-down, pockets, climb/conventional milling, spindle M3/M5, preview incl. 3D view and milled-board simulation
- **G-code:** copy it or save it as `.nc` (you are asked for the file name)
- **Projects:** save/load as `.cncjson` (you are asked for the file name)
- **Machine (GRBL 1.1 over Web Serial / USB):** jog, set zero, send a job with progress, pause/stop, tool-change dialog, surfacing the spoilboard, GRBL settings
- **Several parts on one board:** load parts from the drawing or from G-code files, drag them, **rotate them in 15° steps** and **arrange them automatically**
- German/English switch, light/dark theme follows the system

![Machine – Jog](docs/02-maschine-steuern.png)

## New in version 4.0

- **Rotate parts** (↺ / ↻, 15° steps) in the Machine dialog, "Job" page. When sending or saving, the G-code is rotated mathematically (arcs included).
- **Arrange with rotation:** with "Rotate when arranging" ticked, the app tries different orientations (0° / 90°) and orders and picks the layout that uses the least board height – so more parts fit on one board. Parts you rotated to a free angle (e.g. 45°) keep their angle. *Mind the grain:* untick the box if parts must not be turned.
- **Save G-code as `.nc`** with a file-name prompt, also when saving a job.
- New colour scheme (light and dark).

![Arrange](docs/03-anordnen.png)

## Usage

1. Open `CNC-Zeichen-App.html` in your browser (double-click is enough).
2. Draw, select a contour, set up **Mill** (Fräsen).
3. **G-Code** → copy or *Save (.nc)*, or send it **To machine**.
4. In the **Machine** dialog: pick the baud rate (usually 115200), **Connect**, choose the port, set zero, **Start job**.

Full manual: the **Help** button inside the app.

## Requirements

| Feature | Browser |
|---|---|
| Drawing, generating/saving G-code | any current browser |
| Machine over USB (Web Serial) | Chrome / Edge (PC, Android), page opened via `https://` or `file://` |

Tested with GRBL 1.1 on a self-built router (USB serial, e.g. CH340).

## Safety

Milling is dangerous. Keep an emergency stop within reach, clamp the workpiece securely and never leave the machine unattended. Check the G-code in the preview and do a dry run in the air first. Use at your own risk.

## License

To be decided (e.g. MIT).
