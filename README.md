# Bedroom Studio Planner

A single-file web app for planning a home recording setup in a bedroom. It has three parts: a gear inventory, a patch-cable planner, and a room acoustics model. Open `index.html` in any modern browser. There is no build step, no server and no account.

The interface is available in English and Chinese; switch languages from the **⋯** menu.

![Overview](docs/overview.png)

## Features

### Overview
- Shows the state of your gear, the current patch and the room score.
- Generates a **pre-session checklist** from the current wiring (for example: turn on +48V, switch a channel to INST, prepare a 3.5 → 6.35 mm adapter).
- Lists what to do next.

### Gear
- Keep an inventory of devices with category, status (owned / planned / to confirm / in repair / lent out), price, purchase date, serial number and notes.
- Each device has its ports: direction, connector (XLR, combo, TRS, TS, 3.5 mm, USB, MIDI), signal type (mic, instrument, line, phones, USB, MIDI, pedal), balancing and +48V phantom power.

### Patching
![Patching](docs/patching.png)

- Drag-and-drop patch canvas: drag from one port to another to connect them.
- While you drag, compatible ports light up green, ports that work with a caveat turn yellow, and impossible ones are dimmed.
- Every cable is checked automatically. The check catches:
  - level mismatches (line into mic, instrument into line, and so on)
  - missing phantom power
  - adapters you'll need
  - unbalanced runs
  - USB or MIDI connected to audio ports
- Generates a cable list with lengths, which you can copy to the clipboard.
- Scenes keep different setups (vocals, guitar, bass DI, …).
- **Smart wiring plans** build several complete setups from the gear you own, score them, and turn any plan into a scene.

### Room acoustics
![Room acoustics](docs/room-acoustics.png)

- **Floor plan editor:**
  - Draw any room shape, with exact wall lengths if you like, and scale it proportionally.
  - Drag in furniture, doors, windows and treatment. Items snap to walls and corners.
  - Resize, rotate and duplicate items.
- **Acoustic analysis:**
  - Room modes, with a Bonello check.
  - Modelled low-frequency response at the listening seat, plus a bass heat map.
  - First-reflection points on the walls, ceiling and desk.
  - Speaker-boundary interference.
  - RT60 per octave band (Eyring formula), compared with a target.
- **Suggestions with one-click fixes:**
  - Move the seat to the 38 % position.
  - Place the speakers in an equilateral triangle.
  - Put a panel on each reflection point.
  - Add bass traps and a ceiling cloud.
- **Best layout:** tries every wall as the front wall with different speaker spacings and distances, and ranks the options. Only the desk, speakers and seat move; your other furniture stays put.

### Recording spots and 3D
![Recording spots](docs/recording-spots.png)

- **Recording spots:** a map of where a microphone recording (vocals or acoustic instruments) is likely to sound best. Each of the top three spots comes with the direction to face and the reasons it was chosen.
- **First-person 3D view** of the room ([three.js](https://threejs.org/), loaded from cdnjs on demand):
  - Walk around, or switch to the overview camera.
  - Jump straight to the listening seat or a recording spot.
  - Show the recording map or the bass heat map on the floor.

![3D view](docs/3d-view.png)

## Usage

1. Download or clone the repository and open `index.html` in a browser.
2. Replace the sample data with your own gear and room.
3. Click **Save**. When the page runs as a normal web page, your data is stored in that browser's `localStorage`.
4. Use **⋯ → Backup & restore** to export a JSON backup or restore one, for example to move to another computer.

To host it, enable GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch, root folder). The app is a single static file.

## How the acoustics are estimated

The acoustic numbers are estimates meant to guide decisions; they are not measurements.

- **Low-frequency behaviour:** a modal-sum model of a rectangular room. Rooms that aren't rectangular use their bounding rectangle.
- **Reverb:** the Eyring formula with typical published absorption coefficients.
- **Reflections:** the image-source method in plan view.

Check the result with a measurement microphone and [REW](https://www.roomeqwizard.com/) before you buy treatment.

## Project structure

```
index.html   the whole app: markup, styles, script and translations
docs/        screenshots for this README
```

The embedded `<script type="application/json" id="studio-data">` block holds saved data. In this repository it is `null`, so the app starts with sample data.
