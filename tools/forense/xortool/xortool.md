---
title: "xortool"
tags: [cripto, xor, forense, ctf]
---

# xortool

Adivina la longitud de una clave XOR y propone la clave, probando por frecuencia de bytes. Es lo primero que se corre cuando un archivo no abre y sospechas XOR.

## Instalar

```bash
pipx install xortool
# o
pip install xortool
```

## Uso básico

```bash
xortool archivo.bin
```

Devuelve una tabla de longitudes de clave probables con un porcentaje. Mira las primeras: suelen ser la correcta.

```bash
xortool -l 9 archivo.bin        # probar solo longitud 9
xortool -c 00 archivo.bin       # el byte más común del original es 0x00
xortool -b archivo.bin          # el original era texto plano (ASCII)
xortool -x archivo.bin          # la entrada ya está en hexadecimal
```

Opciones que importan:

| Opción | Para qué |
|---|---|
| `-l N` | Longitud de clave fija |
| `-c XX` | Byte más frecuente esperado (`00` en imágenes, `20` en texto) |
| `-b` | Original de texto plano |
| `-m N` | Tamaño máximo de clave a probar (por defecto 256) |
| `-o` | Carpeta de salida |

## Resultado

Deja una carpeta `xortool_out/` con:

- `key.txt`: la clave propuesta (en hexadecimal).
- un archivo de salida por cada clave probada.

```bash
cat xortool_out/0_key.txt
file xortool_out/0_archivo.bin     # ¿es un PNG, un PDF, texto?
```

Si el `file` da el formato esperado, la clave era buena. Descifra completo:

```python
key = bytes.fromhex(open('xortool_out/0_key.txt').read().strip())
d = open('archivo.bin', 'rb').read()
open('salida.bin', 'wb').write(bytes(b ^ key[i % len(key)] for i, b in enumerate(d)))
```

## Cuando no hay clave conocida

- Binario (imagen, PDF, ejecutable): `-c 00`.
- Texto: `-b`.
- Ataque de texto plano conocido: si sabes los primeros bytes del original (una firma PNG, `%PDF`), compara a mano para sacar los primeros bytes de la clave.

```bash
# clave[i] = cifrado[i] XOR original[i]  (en los primeros bytes)
xxd archivo.bin | head -2
```

> [!tip]
> Si el nombre del archivo insinúa el formato (`nota_png.xor`), ya tienes el texto plano conocido y no hace falta adivinar.

## Lección

> Primero la longitud, después la clave. Con `-c 00` en binarios y `-b` en texto, `xortool` casi siempre acierta.
