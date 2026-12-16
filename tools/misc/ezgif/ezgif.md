---
title: "ezgif"
tags: [misc, gif, online, esteganografia]
---

# ezgif.com/split

Sitio web que separa un GIF animado en cuadros PNG. Útil cuando no quieres programar y el GIF esconde datos por cuadro (luces, colores, bits).

## Pasos

1. Abrir `https://ezgif.com/split`.
2. Subir el GIF (`arbol.gif`).
3. Pulsar **Split!**.
4. Descargar el ZIP con los cuadros (`Download frames as ZIP`).
5. Abrir cada cuadro y leer el dato (por ejemplo, luces encendidas = `1`, apagadas = `0`).

## Alternativa con Python

```python
from PIL import Image
im = Image.open('arbol.gif')
im.save(f'cuadro_{i}.png')  # dentro del bucle con im.seek(i)
```

## Cuándo usarlo

- El GIF tiene pocos cuadros y el dato está a la vista (colores, luces, posiciones).
- No tienes Pillow instalado o estás en un equipo sin terminal.

## Lección

> Separar el GIF en cuadros hace visible el patrón. Luego cada cuadro se lee a mano y se pasa a CyberChef (`From Binary`, `From Hex`, etc.).
