---
title: "photorec"
tags: [forense, recuperacion, fat, disco]
---

# photorec

Recupera archivos borrados de una imagen de disco, una USB o una partición. Ignora el sistema de archivos: busca las firmas de cada formato (PNG, JPG, ZIP, PDF) dentro de los datos y guarda lo que encuentra.

Viene junto con `testdisk`.

```bash
apt-get install -y testdisk
```

## Modo interactivo

```bash
photorec imagen.img
```

1. Elegir el disco o la imagen.
2. Elegir la partición.
3. Elegir el tipo de tabla (`Intel` para FAT/NTFS, `None` si no sabes).
4. Elegir dónde guardar los recuperados (nunca en el mismo disco).
5. Elegir qué formatos buscar.

## Modo automático (sin preguntas)

```bash
photorec /log /d recuperados /cmd imagen.img search
```

- `/d` carpeta de salida.
- `fileopt` activa o desactiva formatos:

```bash
# Solo PNG y JPG
photorec /log /d recuperados /cmd imagen.img "fileopt,png,jpg" search
```

## Ver qué hay dentro antes

```bash
file imagen.img
mmls imagen.img               # si es una imagen de disco completa
fls -r -p imagen.img          # lista archivos, incluso borrados (sleuthkit)
```

`fls` muestra los borrados con un `*` delante. Con eso ya sabes el nombre y el tamaño antes de recuperar.

## Relación con FAT

En FAT, al borrar un archivo:

- el primer byte del nombre pasa a `0xE5`;
- la cadena de clusters en la FAT se pone a cero;
- los datos siguen en el disco hasta que algo nuevo los use.

Si el archivo era contiguo y conoces el cluster inicial, se puede reconstruir leyendo desde ahí. Es lo que hace a mano la nota `ctf/tropical-adviento/usb-establo-fat.md`.

## Lección

> `photorec` no restaura nombres ni carpetas: devuelve archivos con nombre nuevo. Si necesitas el nombre original, usa `fls` o parsea el sistema de archivos.
