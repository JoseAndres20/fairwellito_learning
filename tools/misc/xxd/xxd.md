---
title: "xxd"
tags: [misc, hex, bytes, forense]
---

# xxd

Muestra un archivo en hexadecimal y ASCII. Sirve para ver cabeceras, comparar bytes cifrados con una firma conocida y confirmar formatos.

## Comandos básicos

```bash
xxd archivo.bin | head            # primeras líneas en hex + texto
xxd -l 64 archivo.bin             # primeros 64 bytes
xxd -p archivo.bin                # solo hexadecimal, sin ASCII
xxd -r -p hex.txt > salida.bin    # reconstruir desde hexadecimal
```

| Opción | Para qué |
|---|---|
| `-l N` | Leer solo N bytes |
| `-p` | Salida hexadecimal continua |
| `-r` | Revertir: hex a binario |
| `-s N` | Empezar en el byte N |

## Uso en CTF

Comparar un archivo cifrado con una firma conocida (ataque de texto plano):

```bash
# Firma PNG: 89 50 4E 47 0D 0A 1A 0A
xxd prueba_de_vida_png.carbon | head -2
```

```text
clave[i] = cifrado[i] XOR texto_plano_conocido[i]
```

Ver bytes exactos de una marca en un PDF:

```bash
grep -a -b -o "%%EOF" exigencias.pdf
xxd -s 1260 -l 32 exigencias.pdf
```

## Lección

> Si sospechas cifrado XOR o quieres confirmar un formato, mira los primeros bytes con `xxd`. La cabecera delata el archivo real.
