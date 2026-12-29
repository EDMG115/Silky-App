# Uso de la app

[← Volver al README](../README.md)

## Pantallas

| Pantalla | Para qué sirve |
|---|---|
| Editor de bloques | Crear y ejecutar programas |
| Retos | Ver los nueve retos del curso |
| Caras | Ver las caras del robot y ponerlas en la pantalla OLED |
| Puntuación | Ver puntos, nivel e insignias |
| Conexión | Conectar el robot, medir la latencia y ver el registro |

Retos y Puntuación muestran **datos de ejemplo**: todavía no registran el avance real.

![Pantalla de retos](img/retos.png)

## Crear un programa

1. Arrastra los bloques desde la paleta y conéctalos debajo de **▶ al iniciar**. Los bloques sueltos no se ejecutan.
2. Pulsa **Ejecutar**. Con el robot conectado, los bloques se envían por WiFi; sin él, el programa corre en simulación.
3. Pulsa **Paso** para avanzar un bloque a la vez, o **Detener** para parar en cualquier momento.

![Editor de bloques](img/editor.png)

El programa se guarda solo en el navegador. Usa **Exportar** para guardarlo como archivo `.json` e **Importar** para abrirlo en otro equipo. Si el archivo no es válido, se conserva el programa que tenías.

## Bloques

| Categoría | Bloques |
|---|---|
| Eventos | al iniciar |
| Movimiento | caminar, girar, hacer una pose, ponerse de pie o descansar, esperar, detener |
| Cara | mostrar cara |
| Sensores | segundos desde el inicio |
| Condiciones | si, si / si no, comparar, y / o, no, verdadero / falso |
| Ciclos | repetir, mientras / hasta |
| Números | número, operaciones, número aleatorio |
| Texto | texto |
| Variables | crear, establecer y cambiar variables |
| Funciones | definir y llamar funciones, con o sin parámetros |

Caminar, girar y esperar admiten 60 segundos como máximo por bloque.

## Caras

![Catálogo de caras](img/caras.png)

El robot solo muestra las caras incluidas en su firmware. No puede recibir imágenes ni texto.

## Problemas comunes

| Problema | Solución |
|---|---|
| Aparece «Sin robot» | Conecta la computadora a la red `Silky-Controller` y pulsa **Conectar** |
| Aparece «Modo a ciegas» | Abre la app con `npm run dev` para poder leer el estado del robot |
| Pide agregar «▶ al iniciar» | Añade ese bloque y conecta los demás debajo |
| No hay internet | Es normal: la red del robot no tiene. La app funciona sin internet |
