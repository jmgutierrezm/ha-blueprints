# Changelog

Todos los cambios relevantes en los blueprints de este repositorio se documentan aquí.

## [2.8.0] - 2027-01-02

### Añadido
- `automation/climatizacion/presencia_climatizacion.yaml` (`v1.0.0`): Blueprint reutilizable de presencia para calefacción y climatización dual (calor/frío). Apaga los climatizadores al quedar la casa vacía (actualizando opcionalmente los selectores de escena a `ausencia`), los vuelve a encender en `transito` al llegar alguien si el interruptor general está activo, y respeta los interruptores `*_sin_nadie_en_casa`.

## [2.7.0] - 2026-12-30

### Mejorado (retrocompatible)
- `automation/sensores/sensor_contacto_iluminacion.yaml`, `sensor_movimiento_iluminacion.yaml` y `sensor_presencia_iluminacion.yaml` (`v1.1.0`): añadida condición nativa `light.is_off` (`behavior: all`) sobre el `target` de luces para que solo se ejecute `light.turn_on` si las luces están apagadas (mantiene la cancelación del retardo de apagado gracias a `mode: restart`).

## [2.6.0] - 2026-12-30

### Mejorado (retrocompatible)
- `automation/climatizacion/modo_climatizacion.yaml` y `automation/climatizacion/escenas_climatizacion.yaml` (`v2.1.0`): añadidos inputs opcionales `hvac_mode_calor` (defecto `heat`) y `hvac_mode_frio` (defecto `cool`) para soportar termostatos como Tuya que requieren `heat_cool`.

## [2.5.0] - 2026-12-30

### Añadido
- `automation/riego/riego_calendario.yaml`: Blueprint reutilizable de riego programado por calendario (triggers nativos `calendar` `start`/`end`, interruptor general `input_boolean`, notificaciones opcionales al abrir/cerrar circuito y control opcional de humedad de tierra).

## [2.4.1] - 2026-12-30

### Cambiado
- Añadido `source_url` de GitHub (`https://github.com/jmgutierrezm/ha-blueprints`) en los 9 blueprints para habilitar importación y re-importación directa desde cualquier instalación de Home Assistant.

## [2.4.0] - 2026-12-29

### Añadido
- `automation/sensores/sensor_presencia_iluminacion.yaml`: Blueprint dedicado para sensores de presencia/ocupación con retardo de apagado comandado por `input_number` (`mode: restart`), filtro opcional de modo (`auto`) y elevación solar.

## [2.3.0] - 2026-12-29

### Añadido
- `automation/sensores/sensor_movimiento_iluminacion.yaml`: Blueprint reutilizable para sensores de movimiento/ocupación/presencia que enciende luces al detectar y apaga tras un `delay` comandado por `input_number` al despejarse (`mode: restart`), con filtro opcional de modo (`auto`) y elevación solar.

## [2.2.0] - 2026-12-29

### Añadido
- `automation/sensores/sensor_contacto_iluminacion.yaml`: Blueprint reutilizable para sensores de contacto (puerta/ventana/apertura) que enciende luces al abrir y apaga tras un `delay` comandado por `input_number` al cerrar (`mode: restart`), con filtro opcional de modo de iluminación (`auto`) y elevación solar.

## [2.1.0] - 2026-12-29

### Añadido
- `automation/mandos/mando_ikea_styrbar.yaml`: Blueprint reutilizable para mandos IKEA STYRBAR (E2001/E2002) basado en entidades `event.*` estándar (`button.pressed` / `button.held`, HA 2026.12+, sin `device_id`) con regulación continua de brillo, cambio de escenas y modos de iluminación.

## [2.0.0] - 2026-12-29

### Cambiado (Breaking)
- `automation/climatizacion/modo_climatizacion.yaml` y `automation/climatizacion/escenas_climatizacion.yaml`: sustituidos `interruptor_general` + `hvac_mode` por dos interruptores opcionales (`interruptor_calor` e `interruptor_frio`). Esto permite unificar aire acondicionado (`cool`) y bomba de calor (`heat`) en una sola automatización por estancia, manteniendo la compatibilidad con sistemas de solo calor (Tado).

## [1.4.0] - 2026-12-29

### Añadido
- `automation/climatizacion/escenas_climatizacion.yaml`: Blueprint unificado para escenas de calefacción y climatización (`viaje`, `ausencia`, `dormir`, `transito`, `estar`) con `hvac_mode` seleccionable (`heat`/`cool`), interruptor general `input_boolean` y helpers de temperatura por estancia.

## [1.3.0] - 2026-12-29

### Añadido
- `automation/iluminacion/modo_iluminacion.yaml`: Blueprint reutilizable de modo de iluminación (apaga luces en `dormir`, soporta acciones opcionales para `manual`/`auto` y protege ante reinicios `unavailable`/`unknown`).

## [1.2.0] - 2026-12-29

### Añadido
- `automation/climatizacion/modo_climatizacion.yaml`: Blueprint unificado para modos de climatización (calefacción Tado, aire acondicionado y bomba de calor Daikin/AirZone) con selector de `hvac_mode`, interruptor general `input_boolean` y helpers de temperatura por estancia.

## [1.1.0] - 2026-12-29

### Añadido
- `automation/mecanismos/mecanismo_luz.yaml`: Blueprint reutilizable para mecanismos/interruptores de iluminación (`light.toggle` al recibir pulsación en `sensor.*_action`, con estado de pulsación personalizable y protección ante `unavailable`/`unknown`).

## [1.0.0] - 2026-12-29

### Añadido
- `automation/iluminacion/escenas_iluminacion.yaml`: Blueprint reutilizable de escenas de iluminación (sustituye a las automatizaciones *Escenas iluminación v2.0*).
  - Sintaxis moderna (`triggers`, `actions`, `action`, `color_temp_kelvin`).
  - Inputs agrupados en secciones (entidades de estancia, helpers globales y nombres de opción personalizables).
  - Protección ante transiciones `unavailable`/`unknown` en reinicios de Home Assistant.
