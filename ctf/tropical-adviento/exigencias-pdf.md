---
title: "exigencias-pdf"
tags: [ctf, forense, pdf, zlib, historial]
reto: "Tropical Adviento 9 - exigencias.pdf"
pieza: "15/24 - por"
---

# Reto 9 — `exigencias.pdf` (historial oculto en PDF)

| Dato | Valor |
|---|---|
| Categoría | Forense / PDF con actualización incremental |
| Archivo | `exigencias.pdf` |
| Flag | `TH{el_pdf_tiene_historial_97}` |
| Pieza | 15/24 → **"por"** |

## Pasos

1. **Detectar el historial oculto.** Un PDF editado sin reescribirse guarda la versión nueva encima de la vieja y cada versión cierra con `%%EOF`. Se cuentan las marcas:

```bash
grep -a -c "%%EOF" exigencias.pdf
```

Salió `2`: el archivo tiene una actualización incremental y conserva la versión original.

2. **Ubicar los objetos de contenido.** Al volcar el archivo como texto aparecen dos definiciones del objeto de página: la vieja apunta al objeto `4` y la nueva al objeto `7`.

3. **Descomprimir y comparar ambas versiones.** El contenido de texto de un PDF viaja comprimido con zlib:

```python
import zlib, re

d = open('exigencias.pdf', 'rb').read()
for n in [4, 7]:
    m = re.search((str(n) + r' 0 obj.*?stream\r?\n(.*?)endstream').encode(), d, re.S)
    print(f'--- objeto {n} ---')
    print(zlib.decompress(m.group(1)).decode('latin1'))
```

El objeto `4` (la versión tapada) tenía dos párrafos extra que la versión nueva ya no muestra:

```
Los esperamos desde los 3.400 metros, donde el aire es fino y el frío es de verdad.
kit: TH{el_pdf_tiene_historial_97}
Pieza 15/24: por
```

4. **Método oficial sin Python: cortar la primera versión.** Se busca el byte donde termina cada `%%EOF` y se recorta el archivo:

```bash
grep -a -b -o "%%EOF" exigencias.pdf      # bytes: 1270 y 2196
head -c 1276 exigencias.pdf > revision1.pdf
```

`revision1.pdf` es un PDF válido que contiene solo la primera versión, la que tiene la flag.

## Herramientas alternativas

| Herramienta | Qué pasó |
|---|---|
| `pdf-parser.py` (Didier Stevens) | No estaba instalado en Kali con ese nombre; no se pudo usar directo. |
| `qpdf --qdf` | No sirve para este caso: aplana el PDF y deja solo la última versión, justo la que hay que recuperar. |
| `exiftool` | No estaba instalado; además la flag no está en metadatos, está en el contenido de la página. |

## Resultado

```
TH{el_pdf_tiene_historial_97}
Pieza 15/24: por
```

## Lección

> [!success]
> Un PDF con varias marcas `%%EOF` guarda versiones anteriores. Si la primera versión interesa, se corta el archivo en el byte donde termina su `%%EOF` (`head -c`). Para leer el texto de un objeto, se descomprime su stream con `zlib` en Python. No confíes en `qpdf --qdf` para historial: deja solo la última versión.
