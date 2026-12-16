---
title: "python-forense"
tags: [python, forense, zlib, struct, pillow, audio]
---

# Python para forense

Librerías que se usaron en los retos del adviento. La mayoría ya vienen con Python; solo Pillow, numpy y scipy se instalan aparte.

## Qué instalar

```bash
pip install pillow numpy scipy
```

## `zlib` y `re` — streams comprimidos de un PDF

```python
import zlib, re, base64
d = open('archivo.pdf', 'rb').read()
m = re.search(rb'4 0 obj.*?stream\r?\n(.*?)endstream', d, re.S)
print(zlib.decompress(m.group(1)).decode('latin1'))
```

| Función | Para qué |
|---|---|
| `re.search(patrón, datos, re.S)` | Encontrar un objeto dentro del PDF (`re.S` hace que `.` cruce líneas) |
| `zlib.decompress(bytes)` | Descomprimir un stream FlateDecode |
| `base64.b32decode / b64decode` | Decodificar Base32 o Base64 |

## `struct` — leer datos binarios

```python
import struct
d = open('usb_establo.img', 'rb').read()
bps = struct.unpack('<H', d[11:13])[0]   # entero de 2 bytes, little-endian
```

| Formato | Tamaño | Tipo |
|---|---|---|
| `B` | 1 | entero sin signo |
| `H` | 2 | entero sin signo |
| `I` | 4 | entero sin signo |
| `<` | — | little-endian |

## `zipfile` — abrir zip cifrados a mano

```python
import zipfile
z = zipfile.ZipFile('caja_b.zip')
z.extractall(pwd=b'Cometa2412')
```

| Comando | Para qué |
|---|---|
| `zipfile.ZipFile(archivo)` | Abrir el zip |
| `.namelist()` | Listar contenidos sin extraer |
| `.extractall(pwd=b'...')` | Extraer con contraseña |
| `.read('nota.txt')` | Leer un archivo de dentro |

## Pillow — leer cuadros de un GIF

```python
from PIL import Image
im = Image.open('arbol.gif')
for i in range(im.n_frames):
    im.seek(i)
    f = im.convert('RGB')
    print(f.getpixel((96, 175)))
```

| Comando | Para qué |
|---|---|
| `Image.open()` | Abrir imagen o GIF |
| `im.n_frames` | Número de cuadros |
| `im.seek(i)` | Ir al cuadro `i` |
| `im.convert('RGB')` | Sacar píxeles RGB |
| `im.getpixel((x, y))` | Color de un píxel |

## `wave`, `numpy`, `scipy` — audio

```python
import numpy as np, wave

w = wave.open('radio_polo.wav')
x = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(float)
sr = w.getframerate()

# energía de una frecuencia en un tramo (Goertzel)
seg = x[:int(0.02 * sr)]
n = np.arange(len(seg))
mag = abs(np.sum(seg * np.exp(-2j * np.pi * 697 * n / sr)))
```

| Comando | Para qué |
|---|---|
| `wave.open()` | Leer un `.wav` |
| `getframes` / `readframes` | Cuántas muestras hay y leerlas |
| `getframerate` | Frecuencia de muestreo |
| `np.hanning(win)` | Ventana para suavizar el corte |
| `scipy.signal.spectrogram(x, sr)` | Generar espectrograma |

## Lección

> Antes de instalar algo, revisa si Python estándar alcanza: `zlib`, `struct`, `re`, `zipfile` y `wave` ya vienen. Solo para imágenes, espectrogramas y cálculo usas Pillow/numpy/scipy.
