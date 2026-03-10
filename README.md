# Ender 3 V3 SE - Macro DESTRABAR_BLTOUCH

Macro de Klipper para ayudar a destrabar el pin de BLTouch/CRTouch en Ender 3 V3 SE.

## Incluye

- Calienta hotend a 200C por defecto.
- Activa ventilador al 100%.
- Hace `G28 X` al iniciar.
- Aplica vibracion controlada en eje X para ayudar a liberar el pin.
- Ejecuta comandos `BLTOUCH_DEBUG` antes y despues del movimiento.

## Archivo

- `DESTRABAR_BLTOUCH.cfg`

## Instalacion

1. Copia `DESTRABAR_BLTOUCH.cfg` a tu carpeta de macros de Klipper.
2. Incluyelo en tu configuracion (o usa `macros/*.cfg`).
3. Reinicia Klipper.

## Uso

```gcode
DESTRABAR_BLTOUCH
```

Con parametros:

```gcode
DESTRABAR_BLTOUCH TARGET=200 CYCLES=40 AMP=8 FEED=900
```

Notas:

- `FEED` esta en mm/min (900 = 15 mm/s).
- El macro limita amplitud para mantenerse dentro del rango X.

## CAD de referencia CR Touch

- https://cults3d.com/es/modelo-3d/herramientas/cr-touch-fusion-360

## Licencia

MIT
