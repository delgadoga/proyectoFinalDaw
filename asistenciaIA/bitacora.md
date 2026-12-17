# Bitácora del trabajo de los agentes

Una fila por trabajo. Las más recientes, abajo. Si no sabes algo: «pendiente».
**Revisión humana** = tú has leído y comprobado el resultado (no solo lo ha ejecutado el agente).
Esta bitácora **hace de declaración de uso de IA** del módulo.

| Fecha | Agente y modelo | Qué pedí | Qué acepté o cambié | Dónde quedó | Revisión humana |
|---|---|---|---|---|---|
| 2026-11-24 | `Claude Code` · `Sonnet 5.5 (medio)` | «Redacta la tabla de obligaciones con enlace a cada norma, el glosario y el hueco del SOTA» | Abrí y leí yo cada norma para poner `leído`, revisé los enlaces y decidí el guion de 6 fases con despliegue | `docs/01-analisis.md` (apartados 5, 7 y 8) y `docs/01b-sota.md` (apartado 5) | sí |
| 2026-11-24 | `documentador` con `opencode/deepseek-v4.1-flash-free` | «Valida la estructura de la semana 1» (skill `validar-estructura-semanal`), dos veces: la segunda tras corregir los ficheros | Acepté el resultado con su `fichero:línea` (primera pasada: mínimo no cumplía; segunda: mínimo y completo cumplen). Los arreglos los hice yo a mano: enlace en `docs/01b-sota.md:28` y fechas 2026-11-18 en `docs/01-analisis.md:7-15`. No cambié nada de lo que propuso el agente | `docs/01b-sota.md` y `docs/01-analisis.md` (validados, sin cambios del agente); esta fila en `asistenciaIA/bitacora.md` | sí |

## Desde 2026-11-24 (formato simplificado)

| Fecha | Agente y modelo | Qué se pidió y qué decidí yo | Dónde quedó |
|---|---|---|---|
| 2026-11-24 | `pendiente` | Pedí pasar la tabla de empresas a 7 columnas (Tamaño, Forma, Ámbito, Servicio, Fuente con fecha y Estado); la tabla la redactó la IA y quedó con esas columnas | `docs/01-analisis.md` (apartado 1) y el enlace de la hoja de cálculo en `docs/01b-sota.md` (apartado 2) |
| 2026-11-26 | `documentador` · `opencode/deepseek-v4.1-flash-free` | «Paso 8, el hueco del SOTA»: reescribió una línea para reconocer que Metricool y Planable son más completas para agencias grandes; decidí dejarlo dicho así | `docs/01b-sota.md` (apartado 5) |
| 2026-12-06 | Claude · Opus 5.5 | Pedí revisar el paso 5 y el guion. La IA propuso las medidas de los objetivos, la matriz y la tabla de 7 fases; yo decidí agruparlos en 4 objetivos y que RF-06 y RF-07 no condicionen las medidas | `docs/01-analisis.md` (apartados 4 y 7) |
| 2026-12-08 | Claude · Opus 5.5 | La IA me propuso las fuentes del D1 y corrigió mis frases; yo leí las 6 fuentes y elegí Laravel con mis motivos (D2) | `docs/02-diseno.md` (apartados 1 y 2) |
| 2026-12-08 | Claude · Opus 5.5 | Le pedí ayuda para redactar el apartado 3 (partes), el 4 (objetivos y alcance) y el contexto 8.1; el contenido y las decisiones son míos | `docs/02-diseno.md` (apartados 3, 4 y 8.1) |
| 2026-12-08 | Claude · Opus 5.5 | Le pedí ayuda a la Ia para hacerme un cuestionario de negocio de mi app para adyudarme con la coherencia de mis requisitos. A medida que avanzo se me ocurren mejoras y la Ia me ayuda a mantener un proyecto coherente. Redactó los requisitos a partir de mis respuestas los cuales aprobé; yo decidí las reglas (alta del cliente por el CM, tandas, 1 ronda de cambios, paquete mensual, avisos, cancelación a los 3 días laborables), qué queda como ampliación y el servicio de correo del diagrama | `docs/02-diseno.md` (apartados 3, 4 y 8.1), `docs/01-analisis.md` (requisitos, matriz, guion y glosario) |
| 2026-12-17 | OpenCode · `opencode/big-pickle` | Pedí que revisara el estado del proyecto y propusiera el siguiente paso. Decidí cerrar primero la semana 4: commit de las tablas nuevas y del apartado 5; el push y el Pull Request los hago yo | `docs/02-diseno.md` (apartado 5, sin el bloque «Guía»), esta fila en `asistenciaIA/bitacora.md` |
| 2026-12-17 | Claude · Opus 5.5 | Le pedí revisar los pendientes de los correos del tutor y ayuda con D7 a D12. Me sugirió ver el convenio de consultoría y TIC, y me ayudó con la redacción de las tablas y los diagramas a partir de mis consignas; yo elegí el grupo D nivel 3 para mi precio por hora, leí la fuente, decidí que Gemini no entra en el proyecto, que el alojamiento lo pagaría con mis ahorros y aprobé las entidades, las pantallas y los umbrales de calidad | `docs/02-diseno.md` (apartados 5 a 9) |
