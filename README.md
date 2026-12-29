# Silky

Web app for learning to code with blocks by controlling **Silky**, an educational four-legged robot based on the ESP32 (Sesame firmware).

Built with Vue 3, TypeScript, Vite and Blockly.

![Block editor](doc/img/editor.png)

## Features

- **Block editor:** movements, poses, faces, loops, conditionals, variables and functions. Programs can be saved, imported and exported.
- **Simulation mode:** programs run without the robot connected.
- **Step-by-step execution:** runs one block at a time and highlights the current one.
- **Robot faces:** catalog of the animations on the OLED screen.
- **Connection:** link status, latency and command log over WiFi.
- **Challenges and score:** screens for the course challenges. They show sample data for now.

The app and the detailed documentation are in Spanish.

## Requirements

- Node.js 22.22.2 or later in the 22 series, 24.15 or later in the 24 series, or 26 and up, with npm
- Git

Only for the physical robot:

- Arduino IDE with ESP32 board support
- `ESP32Servo`, `Adafruit GFX` and `Adafruit SSD1306` libraries
- Robot with an ESP32, eight servos and a 128×64 SSD1306 OLED screen

## App installation

```bash
git clone https://github.com/EDMG115/Silky-App.git
cd Silky-App/Silky
npm install
npm run dev
```

Open <http://localhost:5173>.

## Firmware installation

1. Open `code/sesame-firmware-main/sesame-firmware-main.ino` in Arduino IDE.
2. Install the libraries listed in the requirements.
3. Check that the I2C and servo pins match your board. The defaults are for the Distro Board V1 (SDA 21, SCL 22).
4. Select the board and port, then upload.

## Connecting to the robot

1. Turn on the robot. It creates the WiFi network `Silky-Controller` (password `carrier04`).
2. Connect the computer to that network.
3. Run `npm run dev`. The app tries to connect to `192.168.4.1`. If it cannot, go to **Conexión** and click **Conectar**.

The firmware does not send CORS headers. In development, the Vite proxy (`/robot`) works around this. Without the proxy, the app runs in *blind mode*: it sends commands but cannot read the robot's status.

Serve the app over **http**: an https page cannot talk to the robot.

| Robot route | Use |
|---|---|
| `GET /api/status` | Current status |
| `POST /api/command` | Send a movement or a face |

## Scripts

Run them from `Silky/`:

| Command | Action |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Type check and production build |
| `npm run preview` | Preview of the build |
| `node scripts/extract-faces.mjs` | Regenerates the faces from `face-bitmaps.h` |

## Structure

```text
Silky-App/
├── Silky/                  # Web app
│   ├── src/views/          # Screens
│   ├── src/components/     # Components
│   ├── src/lib/            # Robot, faces and Blockly blocks
│   └── scripts/            # Face extraction
├── code/                   # Robot firmware
└── doc/                    # Documentation and screenshots
```

## Documentation

- [Using the app](doc/uso.md): screens, blocks and common problems
- [Robot](doc/robot.md): pins, connection, API and faces
- [Development](doc/desarrollo.md): how the code works, checks and pending work

## Author

Edwin David Morales Guevara ([EDMG115](https://github.com/EDMG115))
