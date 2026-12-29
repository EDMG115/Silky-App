# Silky

App web para aprender a programar con bloques controlando **Silky**, un robot educativo basado en ESP32 (firmware Sesame).

Está hecha con **Vue 3**, **TypeScript**, **Vite** y **Blockly**.

## Características

- **Editor de bloques:** movimientos, poses, caras, ciclos, condicionales, variables y funciones. Permite guardar, importar y exportar programas.
- **Modo simulación:** los programas se pueden ejecutar sin el robot conectado.
- **Caras del robot:** catálogo de las animaciones de la pantalla OLED.
- **Retos y puntuación:** seguimiento del avance del curso.
- **Conexión:** estado del enlace, latencia y registro de comandos por WiFi.

## Requisitos

- Node.js `^22.18.0` o `>=24.12.0`, con npm
- Git

Solo para usar el robot físico:

- Arduino IDE con el soporte de placas ESP32
- Bibliotecas `ESP32Servo`, `Adafruit GFX` y `Adafruit SSD1306`
- Robot con ESP32, servomotores y pantalla OLED SSD1306 de 128×64

## Instalación de la app

```bash
git clone https://github.com/EDMG115/Silky_App.git
cd Silky_App/Silky
npm install
npm run dev
```

Abre `http://localhost:5173`.

## Instalación del firmware

1. Abre `code/sesame-firmware-main/sesame-firmware-main.ino` en Arduino IDE.
2. Instala las bibliotecas indicadas en los requisitos.
3. Revisa que los pines I2C correspondan a tu placa (por defecto, SDA 21 y SCL 22).
4. Selecciona la placa y el puerto, y sube el programa.

## Conexión con el robot

1. Enciende el robot. Creará la red WiFi `Silky-Controller` (clave `carrier04`).
2. Conecta la computadora a esa red.
3. Ejecuta `npm run dev`. La app intenta conectarse a `192.168.4.1`; si no lo logra, entra a **Conexión** y pulsa **Conectar**.

El firmware no envía cabeceras CORS. En desarrollo, el proxy de Vite (`/robot`) resuelve esto. Sin el proxy, la app funciona en *modo a ciegas*: envía los comandos, pero no puede leer el estado del robot.

Sirve la app por **http**: una página https no puede comunicarse con el robot.

| Ruta del robot | Uso |
|---|---|
| `GET /api/status` | Estado actual |
| `POST /api/command` | Enviar un movimiento o una cara |

## Scripts

| Comando | Acción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Revisión de tipos y compilación |
| `npm run preview` | Vista previa de la compilación |
| `node scripts/extract-faces.mjs` | Regenera las caras a partir de `face-bitmaps.h` |

## Estructura

```text
Silky_App/
├── Silky/                  # App web
│   ├── src/views/          # Pantallas
│   ├── src/components/     # Componentes
│   └── src/lib/            # Robot, caras y bloques de Blockly
└── code/                   # Firmware del robot
```

## Autor

**Edwin David Morales Guevara** ([EDMG115](https://github.com/EDMG115))
