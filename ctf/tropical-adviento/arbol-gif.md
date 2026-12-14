---
title: "arbol-gif"
tags: [ctf, forense, esteganografia, navidad]
reto: "Tropical Adviento 1 - arbol.gif"
pieza: "05/24 - los"
---

# Reto 1 — `arbol.gif` (esteganografía en GIF)

| Dato | Valor |
|---|---|
| Categoría | Forense / Esteganografía |
| Archivo | `arbol.gif` |
| Flag | `TH{luces_en_binario_73}` |
| Pieza | 05/24 → **"los"** |

## Objetivo

Un GIF animado de un árbol de Navidad con una guirnalda de 8 luces. El contador en pantalla decía "cuadro 01/64": 64 cuadros en total.

## Pistas

- 64 cuadros → 64 caracteres de un mensaje.
- 8 luces por cuadro → 8 bits = 1 byte.
- La primera luz siempre estaba apagada → ASCII, donde el bit más alto vale 0.

## Pasos

1. Abrir el GIF con Pillow.
2. Recorrer los 64 cuadros con `im.seek(i)`.
3. Leer el color de cada una de las 8 luces.
4. Comparar contra el color de "apagado" (gris oscuro `(60,60,66)`): apagada = `0`, otro color = `1`.
5. Unir los 8 bits y convertir a carácter con `chr(int(bits, 2))`.

## Script

```python
from PIL import Image

im = Image.open('arbol.gif')
xs = [96, 136, 178, 219, 259, 300, 341, 382]  # posición X de cada luz
y = 175                                       # fila de las luces
apagado = (60, 60, 66)

msg = ''
for i in range(im.n_frames):
    im.seek(i)
    f = im.convert('RGB')
    bits = ''.join('0' if f.getpixel((x, y)) == apagado else '1' for x in xs)
    msg += chr(int(bits, 2))

print(msg)
```

## Resultado

```
KRAMPUS ESTUVO AQUI | TH{luces_en_binario_73} | Pieza 05/24: los
```

## Con CyberChef (sin programar)

CyberChef no lee GIF animados. Hay que sacar los bits a mano; el resto lo hace CyberChef.

1. Abrir **ezgif.com/split** y subir `arbol.gif`. Descarga un zip con los 64 cuadros.
2. Abrir cada cuadro y anotar la guirnalda de izquierda a derecha: `1` si la luz está encendida, `0` si está apagada.
   Cada cuadro da 8 bits, o sea un carácter. 64 cuadros dan 64 caracteres.
3. Pegar los 64×8 bits seguidos en CyberChef, como una sola línea.
4. Receta: **`From Binary`**.
   - *Delimiter:* `None`.
   - *Byte length:* `8`.
5. La salida es el mensaje: `KRAMPUS ESTUVO AQUI | TH{...} | Pieza 05/24: los`.

> [!tip]
> Si el texto sale con caracteres raros, revisa el orden: la primera luz siempre va apagada (bit alto en 0, como todo ASCII imprimible).

## Lección

> [!success]
> Si un GIF o una imagen repite elementos binarios (luces, celdas) en cada cuadro y son 7-8, sospechar ASCII en binario.
