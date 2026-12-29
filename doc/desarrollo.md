# Desarrollo

[← Volver al README](../README.md)

Todos los comandos se ejecutan desde `Silky/`. El proyecto usa **npm**: no agregues archivos de bloqueo de otros gestores.

## Módulos

| Archivo | Función |
|---|---|
| `src/lib/robot.ts` | Comunicación con el robot: estado, comandos, latencia y registro |
| `src/lib/blockly/silky-blocks.ts` | Tema, bloques, paleta y generador de código |
| `src/lib/blockly/runtime.ts` | Ejecuta el programa, con robot o en simulación |
| `src/lib/faces.ts` | Catálogo de caras |
| `src/lib/firmware-faces.ts` | Mapas de bits de las caras. Se genera, no se edita |
| `src/lib/oled.ts` | Formato de imagen de la pantalla OLED |
| `src/lib/pixel-art.ts` | Dibujo del robot y animación de inicio |
| `src/lib/session.ts` | Menú y datos de ejemplo del estudiante |

## De los bloques al robot

1. `compileWorkspace()` convierte los bloques en JavaScript asíncrono.
2. Cada bloque del robot se traduce a una llamada, como `await robot.move("forward", 2)`.
3. `createRunner()` ejecuta ese código. Con conexión envía peticiones al robot; sin ella solo espera el tiempo equivalente.
4. Al caminar o girar siempre se envía `stop` al final, también si la orden falla o se detiene el programa.

## Agregar un bloque

1. Defínelo en `defineBlocksWithJsonArray`, en `silky-blocks.ts`.
2. Añade su generador en `gen.forBlock`.
3. Agrégalo a `toolbox`.
4. Si necesita una acción nueva, créala en `api`, en `runtime.ts`.

## Datos guardados en el navegador

| Clave de `localStorage` | Contenido |
|---|---|
| `silky.programa.v1` | Programa actual |
| `silky.robot.host` | Dirección del robot |
| `silky.caras.v1` | Imágenes de versiones anteriores |

## Antes de subir cambios

```bash
npm run build
```

Revisa los tipos y compila. No detecta errores que solo aparecen al usar la app, así que abre también el editor y ejecuta el programa de ejemplo. Esto es importante al actualizar Blockly, cuya API cambia entre versiones.

El proyecto no tiene pruebas automáticas.

## Pendiente

- **Retos y Puntuación** muestran datos fijos. «Exportar JSON» y «Reiniciar progreso» no hacen nada.
- **Reto 09** pide mostrar una imagen propia, pero el firmware no puede recibir imágenes y ese bloque ya no está en la paleta.
- **Código sin uso:** `FaceCanvas.vue`, `oled-silky.png` y las funciones para guardar imágenes en `faces.ts` y `oled.ts`.
