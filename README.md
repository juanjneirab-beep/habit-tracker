# Rastreador de Hábitos

Una aplicación web simple para llevar seguimiento de hábitos diarios, construida con HTML, CSS y JavaScript vanilla (sin dependencias ni build step).

## Uso

Abre `index.html` en tu navegador. No requiere instalación ni servidor.

## Funcionalidad

- Añadir nuevos hábitos.
- Marcar un hábito como completado en el día actual.
- Ver el historial de cada hábito en una cuadrícula estilo "contribuciones" (últimas 53 semanas).
- Ver la racha (streak) de días consecutivos completados.
- Eliminar hábitos.

## Almacenamiento

Todos los datos se guardan localmente en el navegador usando `localStorage`, bajo la clave `habit-tracker-data-v1`. No se envía ninguna información a un servidor.
