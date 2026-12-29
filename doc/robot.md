# Robot

[← Volver al README](../README.md)

El firmware está en `code/sesame-firmware-main/`. El archivo `code/sesame-firmware-main.rar` contiene el mismo código comprimido.

## Pines

Valores activos en `sesame-firmware-main.ino`, para la Distro Board V1:

| Conexión | Pines |
|---|---|
| Pantalla OLED (I2C, dirección `0x3C`) | SDA 21, SCL 22 |
| Servos, en el orden R1, R2, L1, L2, R4, R3, L3, L4 | 15, 2, 23, 19, 4, 16, 17, 18 |

El mismo archivo incluye, comentados, los pines de las Distro Board V2 y V3 y de la Lolin S2 Mini. Si usas otra placa, cambia tanto los pines de I2C como los de los servos.

## Red

| Dato | Valor |
|---|---|
| Red WiFi | `Silky-Controller` |
| Contraseña | `carrier04` |
| Dirección | `192.168.4.1`, puerto 80 |

Si cambias la red o la contraseña en el firmware, cámbialas también en `ROBOT_AP`, en `Silky/src/lib/robot.ts`: la app muestra esos datos en pantalla.

## API

**`GET /api/status`** devuelve el estado:

```json
{"currentCommand":"","currentFace":"idle","networkConnected":false,"apIP":"192.168.4.1"}
```

**`POST /api/command`** recibe un movimiento, una pose, una cara o `stop`:

```json
{"command":"forward"}
{"face":"happy"}
```

| Tipo | Valores de `command` |
|---|---|
| Movimientos, hasta recibir `stop` | `forward`, `backward`, `left`, `right` |
| Poses, terminan solas | `wave`, `dance`, `swim`, `point`, `pushup`, `bow`, `cute`, `freaky`, `worm`, `shake`, `shrug`, `dead`, `crab`, `stand`, `rest` |

`stop` detiene los movimientos. Una pose ya iniciada continúa hasta terminar.

## Modos de conexión

| Cómo se abre la app | Resultado |
|---|---|
| `npm run dev` | El proxy de Vite permite enviar comandos y leer el estado |
| `npm run preview` u otro servidor http | Modo a ciegas: envía comandos y estima cuánto dura cada pose |
| https | No funciona: el navegador bloquea la comunicación con el robot |

## Cambiar las caras

Las caras son mapas de bits de 128×64 en `face-bitmaps.h`. Si las modificas:

1. Sube de nuevo el firmware al robot.
2. Desde `Silky/`, ejecuta `node scripts/extract-faces.mjs` para actualizar la app.

`stand` y `default` no tienen dibujo propio en el firmware.
