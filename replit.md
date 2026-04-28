# Programadores para la Paz – Semana 2 Día 5

## Overview
Static educational website containing a community participation form ("Formulario Participa"), an accessibility checklist, and a responsible verification reflection. Written in plain HTML and CSS.

## Project structure
- `semana2/` — main site files
  - `index.html` — the participation form
  - `styles.css` — styling
  - `checklist-accesibilidad.txt` — accessibility checklist
  - `reflexion-verificacion.txt` — verification reflection
- `instrucciones/` — activity instructions

## Replit setup
- Workflow `Start application` serves the `semana2/` folder via Python's built-in HTTP server on port 5000, bound to `0.0.0.0`.
- Command: `python3 -m http.server 5000 --bind 0.0.0.0 --directory semana2`
- Deployment target: `autoscale` (static-style serving via the same command).
