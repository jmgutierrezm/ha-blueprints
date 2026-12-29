# Changelog

Todos los cambios relevantes en los blueprints de este repositorio se documentan aquí.

## [1.1.0] - 2026-12-29

### Añadido
- `automation/mecanismos/mecanismo_luz.yaml`: Blueprint reutilizable para mecanismos/interruptores de iluminación (`light.toggle` al recibir pulsación en `sensor.*_action`, con estado de pulsación personalizable y protección ante `unavailable`/`unknown`).

## [1.0.0] - 2026-12-29

### Añadido
- `automation/iluminacion/escenas_iluminacion.yaml`: Blueprint reutilizable de escenas de iluminación (sustituye a las automatizaciones *Escenas iluminación v2.0*).
  - Sintaxis moderna (`triggers`, `actions`, `action`, `color_temp_kelvin`).
  - Inputs agrupados en secciones (entidades de estancia, helpers globales y nombres de opción personalizables).
  - Protección ante transiciones `unavailable`/`unknown` en reinicios de Home Assistant.
