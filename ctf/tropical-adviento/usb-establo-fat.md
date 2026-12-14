---
title: "usb-establo-fat"
tags: [ctf, forense, esteganografia, fat, recuperacion]
reto: "Tropical Adviento 6 - usb_establo.img"
pieza: "07/24 - llegaron"
---

# Reto 6 — `usb_establo.img` (archivo borrado en FAT16)

| Dato | Valor |
|---|---|
| Categoría | Forense / Recuperación de archivos |
| Archivo | `usb_establo.img` (imagen de disco FAT16) |
| Flag | `TH{la_usb_recuerda_lo_borrado_67}` |
| Pieza | 07/24 → **"llegaron"** |

## Pasos

1. **Identificar el archivo**:

```bash
file usb_establo.img
strings -n 6 usb_establo.img | head -50
```

Confirma FAT16 con etiqueta de volumen "ESTABLO". `strings` deja ver nombres sospechosos: `?ISTA.TXT` y `?OTA.PNG`. El `?` es el byte `0xE5`, que en FAT marca un archivo **borrado**.

2. **Leer el sistema de archivos a mano** (Python):
   - Del sector de arranque: bytes por sector, sectores por cluster, sectores reservados, número de FATs, entradas de la raíz y sectores por FAT.
   - Calcular dónde empieza el directorio raíz y la zona de datos.
   - Recorrer las entradas de 32 bytes. Las que empiezan con `0xE5` están borradas, pero el cluster inicial, el tamaño y el nombre siguen ahí.

```python
import struct

d = open('usb_establo.img', 'rb').read()
bps     = struct.unpack('<H', d[11:13])[0]  # bytes por sector
spc     = d[13]                             # sectores por cluster
res     = struct.unpack('<H', d[14:16])[0]  # sectores reservados
nf      = d[16]                             # número de FATs
rootent = struct.unpack('<H', d[17:19])[0]  # entradas de la raíz
spf     = struct.unpack('<H', d[22:24])[0]  # sectores por FAT
```

3. **Recuperar el archivo borrado**:
   - En FAT, al borrar un archivo la cadena de clusters en la FAT se pone a cero. Ya no se puede seguir el hilo.
   - Pero el contenido del disco no se sobrescribe hasta que algo nuevo lo use.
   - `?OTA.PNG` (29768 bytes) estaba contiguo, así que basta leer `ceil(29768 / tamaño_cluster)` clusters desde el cluster inicial (9) y recortar al tamaño exacto.

```python
n = -(-29768 // cs)                       # redondeo hacia arriba
off = datoff + (9 - 2) * cs
b = d[off : off + n * cs][:29768]
open('nota.png', 'wb').write(b)
```

4. **Verificar**:

```bash
file nota.png   # PNG image data, 900x380, 8-bit/color RGB
```

La imagen era una "NOTA DE CARGA" con la flag en texto rojo.

## Resultado

```
TH{la_usb_recuerda_lo_borrado_67}
Pieza 07/24: llegaron
```

## Lección

> [!success]
> En FAT, borrar un archivo casi no lo borra: el nombre pasa a empezar con `0xE5` y la FAT pierde la cadena, pero los datos siguen en el disco. Si el archivo era contiguo, basta leer desde el cluster inicial.
