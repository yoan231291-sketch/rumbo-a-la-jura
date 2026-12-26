# Rumbo a la Jura

Juego en español para estudiar el examen de ciudadanía de EE. UU. (versión 2025, 128 preguntas).

**Abrir la app:** https://yoan231291-sketch.github.io/rumbo-a-la-jura/

## Cómo está hecha

- `index.html`: toda la app (diseño, juego y preguntas). No necesita servidor, cuentas ni instalación.
- `sw.js`: permite abrirla sin internet después de la primera visita.
- `icon.png` y `og.png`: icono e imagen del enlace.

El progreso se guarda solo en el teléfono de quien juega. Nada se envía a este repositorio.

## Mantenimiento

- Cada pregunta es una línea en `const Q=[...]` dentro de `index.html`.
- Las respuestas que cambian son la 23, 29, 30, 38, 39, 57 y 61. Revísalas en https://www.uscis.gov/citizenship/testupdates
- La 30 (Speaker de la Cámara) vence el 3 de enero de 2027. Desde ese día la app pide el nombre nuevo, hasta que se actualice aquí.
- Funcionarios revisados el 26 de diciembre de 2026, para Indiana.

## Fuente

Preguntas y respuestas: USCIS, documento M-1778 (09/25). Las traducciones, trucos y pronunciación son propios. Esta app no es de USCIS ni da consejo legal.
