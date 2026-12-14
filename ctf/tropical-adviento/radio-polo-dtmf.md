---
title: "radio-polo-dtmf"
tags: [ctf, forense, esteganografia, audio, dtmf]
reto: "Tropical Adviento 2 - radio_polo.wav"
pieza: "10/24 - y"
---

# Reto 2 — `radio_polo.wav` (DTMF oculto en audio)

| Dato | Valor |
|---|---|
| Categoría | Forense / Esteganografía en audio |
| Archivo | `radio_polo.wav` (54 s) |
| Flag | `TH{tonos_del_villancico_59}` |
| Pieza | 10/24 → **"y"** |

## Objetivo

Un WAV de 54 segundos con un villancico de fondo. Hay que encontrar la flag escondida.

## Pasos

1. Generar un espectrograma con `scipy.signal.spectrogram`.
2. Ver dos capas de frecuencia:
   - Melodía grave y lenta (< 400 Hz): la música, señuelo.
   - Tonos rápidos entre 700–1500 Hz, solo entre los segundos 3 y 51.
3. Esas frecuencias (697, 770, 852, 941, 1209, 1336, 1477, 1633 Hz) son la tabla **DTMF** del teclado telefónico.
4. Cortar el audio en ventanas de 20 ms y medir la energía de cada frecuencia con Goertzel.
5. La fila y la columna de mayor energía dan la tecla.
6. Unir teclas repetidas (cada tecla dura ~80 ms).

## Script

```python
import numpy as np, wave

w = wave.open('radio_polo.wav')
x = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(float)
sr = w.getframerate()

bajas, altas = [697, 770, 852, 941], [1209, 1336, 1477, 1633]
teclas = [['1','2','3','A'], ['4','5','6','B'],
          ['7','8','9','C'], ['*','0','#','D']]

def mag(seg, f):
    n = np.arange(len(seg))
    return abs(np.sum(seg * np.exp(-2j * np.pi * f * n / sr)))

win = int(0.02 * sr)
lista = []
for i in range(0, len(x) - win, win):
    seg = x[i:i+win] * np.hanning(win)
    L = [mag(seg, f) for f in bajas]
    H = [mag(seg, f) for f in altas]
    l, h = int(np.argmax(L)), int(np.argmax(H))
    total = np.sum(abs(np.fft.rfft(seg)))
    ok = L[l] > 0.08 * total and H[h] > 0.08 * total
    lista.append(teclas[l][h] if ok else '.')

# colapsar repeticiones y pasar grupos de 3 dígitos a ASCII
```

## Resultado

Secuencia cruda: dígitos separados por `*`, cada grupo de 3 es un código ASCII decimal.

```
#078*111*115*032*...*121#
```

```
Nos vemos donde hace frio en el tropico | TH{tonos_del_villancico_59} | Pieza 10/24: y
```

## Con CyberChef (sin programar)

CyberChef no sabe leer audio. Solo decodifica el texto que sale del DTMF.

1. Abrir el WAV en **Audacity** → menú de pista → *Spectrogram*. Se ven las bandas fijas de 700–1500 Hz: eso confirma DTMF.
2. Pasar el audio por un decodificador DTMF online. Copia la secuencia de dígitos.
   Debe tener la forma `#078*111*115*...#`: grupos de 3 dígitos separados por `*`.
3. Pegar la secuencia en CyberChef. Receta:
   - **`Find / Replace`**: *Find* `*`, *Replace with* ` ` (un espacio).
   - **`From Decimal`**: *Delimiter* `Space`.
4. La salida es el mensaje en texto: `Nos vemos donde hace frio en el tropico...`

> [!tip]
> Cada grupo de 3 dígitos es un código ASCII decimal. `078` = `N`, `111` = `o`, `115` = `s`, `032` = espacio.

## Lección

> [!success]
> Un espectrograma con bandas horizontales fijas y repetitivas suele ser DTMF, morse u otro tono de identificación. Comparar las frecuencias con la tabla DTMF lo confirma rápido.
