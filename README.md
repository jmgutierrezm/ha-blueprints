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
    │   └── modo_climatizacion.yaml
    ├── mecanismos/
    │   └── mecanismo_luz.yaml
    ├── mandos/
    └── sensores/
```

## Catálogo de Blueprints

| Blueprint | Ruta en HA | Versión | Descripción |
| :--- | :--- | :---: | :--- |
| Escenas de iluminación | `iluminacion/escenas_iluminacion.yaml` | `1.0.0` | Aplica temperatura de color (cálida, neutra, fría) o color por nombre desde un `input_select` y pasa el modo de iluminación a manual. |
| Modo de iluminación | `iluminacion/modo_iluminacion.yaml` | `1.0.0` | Apaga las luces al pasar el selector a modo `dormir` y permite acciones opcionales al cambiar a `manual` o `auto`. |
| Mecanismo de iluminación | `mecanismos/mecanismo_luz.yaml` | `1.0.0` | Conmuta (`light.toggle`) luces, grupos o áreas al recibir una pulsación en el sensor de acción de un mecanismo. |
| Modo de climatización | `climatizacion/modo_climatizacion.yaml` | `1.0.0` | Controla calefacción, bomba de calor o aire acondicionado según un selector de modo (`apagado`, `dormir`, `auto`, `manual`) y un interruptor general `input_boolean`. |
| Escenas de climatización / calefacción | `climatizacion/escenas_climatizacion.yaml` | `1.0.0` | Aplica temperaturas de consigna por escena (`viaje`, `ausencia`, `dormir`, `transito`, `estar`) en calefacción o climatización según un interruptor general `input_boolean`. |

## Convenciones de versionado

- Se utiliza **versionado semántico** (`MAJOR.MINOR.PATCH`) con *tags* de Git (`v1.0.0`, `v1.1.0`, etc.) y registro en [CHANGELOG.md](./CHANGELOG.md).
- **Compatibilidad:** nunca se renombran ni eliminan claves de `input` existentes en versiones `MINOR`/`PATCH`. Cualquier nuevo `input` lleva un valor `default:` para no romper automatizaciones ya desplegadas.
- Cuando publiques este repositorio en GitHub, añade `source_url` a cada blueprint para habilitar la re-importación directa desde la interfaz de Home Assistant en cualquiera de las tres instalaciones.
