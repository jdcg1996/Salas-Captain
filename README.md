# SALAS · Gestión C/D

Aplicación web estática complementaria para consultar los equipos C y D del C.D. Salas y llevar el control interno de entrenamientos y candidaturas por jornada.

## Funciones

- Resumen independiente para los equipos C y D.
- Plantilla con partidos, victorias, derrotas, puntos y asistencias a entrenamientos.
- Calendario de jornadas y actas disponibles en la aplicación SALAS.
- Registro de entrenamientos con fecha, descripción y jugadores apuntados.
- Registro de postulados por jornada y selección de quién jugará.
- Exportación e importación de una copia JSON de los datos de gestión.

## Uso

Sirve los archivos de esta carpeta con cualquier servidor estático (por ejemplo, Live Server en VS Code) y abre la dirección local que indique. `data.json` debe estar junto a `index.html` y `app.js`; al abrir `index.html` directamente como archivo, el navegador puede bloquear la carga de `data.json`.

La información deportiva incluida se extrajo del repositorio SALAS disponible en el equipo. Corresponde a una instantánea del 03/12/2026 de la temporada 2026/27. Los registros de entrenamientos y candidaturas se guardan en `localStorage` del navegador actual. La copia JSON permite trasladarlos manualmente, pero todavía no hay sincronización entre dispositivos ni usuarios.
