# Home Assistant Blueprints

Repositorio centralizado y versionado de blueprints de Home Assistant para reutilizar en las tres instalaciones (`3C`, `JRZ`, `PNLL`).

## Estructura

```text
blueprints/
├── README.md
├── CHANGELOG.md
└── automation/
    ├── iluminacion/
    │   ├── escenas_iluminacion.yaml
    │   └── modo_iluminacion.yaml
    ├── climatizacion/
    │   ├── escenas_climatizacion.yaml
    │   ├── modo_climatizacion.yaml
    │   └── presencia_climatizacion.yaml
    ├── mecanismos/
    │   └── mecanismo_luz.yaml
    ├── mandos/
    │   └── mando_ikea_styrbar.yaml
    ├── riego/
    │   └── riego_calendario.yaml
    └── sensores/
        ├── sensor_contacto_iluminacion.yaml
        ├── sensor_movimiento_iluminacion.yaml
        └── sensor_presencia_iluminacion.yaml
```

## Catálogo de Blueprints

| Blueprint | Ruta en HA | Versión | Descripción |
| :--- | :--- | :---: | :--- |
| Escenas de iluminación | `iluminacion/escenas_iluminacion.yaml` | `1.0.0` | Aplica temperatura de color (cálida, neutra, fría) o color por nombre desde un `input_select` y pasa el modo de iluminación a manual. |
| Modo de iluminación | `iluminacion/modo_iluminacion.yaml` | `1.0.0` | Apaga las luces al pasar el selector a modo `dormir` y permite acciones opcionales al cambiar a `manual` o `auto`. |
| Mecanismo de iluminación | `mecanismos/mecanismo_luz.yaml` | `1.0.0` | Conmuta (`light.toggle`) luces, grupos o áreas al recibir una pulsación en el sensor de acción de un mecanismo. |
| Modo de climatización | `climatizacion/modo_climatizacion.yaml` | `2.1.0` | Controla calefacción (solo calor) o climatización dual (calor/frío) en una sola automatización por estancia según `interruptor_calor` / `interruptor_frio`, con `hvac_mode` configurable (`heat`, `heat_cool`, `cool`…). |
| Escenas de climatización / calefacción | `climatizacion/escenas_climatizacion.yaml` | `2.1.0` | Aplica escenas (`viaje`, `ausencia`, `dormir`, `transito`, `estar`) en sistemas de solo calor o duales calor/frío con `hvac_mode` configurable (`heat`, `heat_cool`, `cool`…). |
| Presencia y climatización / calefacción | `climatizacion/presencia_climatizacion.yaml` | `1.0.0` | Apaga climatizadores al quedar la casa vacía (salvo `*_sin_nadie_en_casa`) y los re-enciende en `transito` al llegar alguien si el interruptor general está activo. |
| Mando IKEA STYRBAR | `mandos/mando_ikea_styrbar.yaml` | `1.0.0` | Controla luces, brillo continuo, escenas y modos (`manual`, `auto`, `dormir`) mediante entidades `event.*` estándar (`button.pressed` / `button.held`, sin `device_id`). |
| Riego programado por calendario | `riego/riego_calendario.yaml` | `1.0.0` | Abre y cierra un circuito de riego según eventos de calendario (`start`/`end`), con interruptor general, notificaciones opcionales y control de humedad opcional. |
| Sensor de contacto e iluminación | `sensores/sensor_contacto_iluminacion.yaml` | `1.1.0` | Enciende luces (solo si están apagadas) al abrir un sensor de contacto y las apaga tras el retardo de un `input_number` al cerrarlo (`mode: restart`), con filtro opcional de modo y elevación solar. |
| Sensor de movimiento e iluminación | `sensores/sensor_movimiento_iluminacion.yaml` | `1.1.0` | Enciende luces (solo si están apagadas) al detectar movimiento y las apaga tras el retardo de un `input_number` al despejarse (`mode: restart`), con filtro opcional de modo y elevación solar. |
| Sensor de presencia e iluminación | `sensores/sensor_presencia_iluminacion.yaml` | `1.1.0` | Enciende luces (solo si están apagadas) al detectar presencia y las apaga tras el retardo de un `input_number` al despejarse (`mode: restart`), con filtro opcional de modo y elevación solar. |

## Convenciones de versionado

- Se utiliza **versionado semántico** (`MAJOR.MINOR.PATCH`) con *tags* de Git (`v1.0.0`, `v1.1.0`, etc.) y registro en [CHANGELOG.md](./CHANGELOG.md).
- **Compatibilidad:** nunca se renombran ni eliminan claves de `input` existentes en versiones `MINOR`/`PATCH`. Cualquier nuevo `input` lleva un valor `default:` para no romper automatizaciones ya desplegadas.
- Cada blueprint incluye su `source_url` en `https://github.com/jmgutierrezm/ha-blueprints`, lo que permite importarlos y re-importarlos directamente desde la interfaz de Home Assistant en cualquiera de las tres instalaciones (`3C`, `JRZ`, `PNLL`).
