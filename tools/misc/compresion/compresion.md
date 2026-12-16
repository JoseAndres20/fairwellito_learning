---
title: "compresion"
tags: [misc, archivos, zip, tar, gzip, bzip2, xz]
---

# Compresión y archivos

Comandos para identificar y abrir archivos comprimidos o empaquetados. Muy usados en retos de capas anidadas.

## Identificar primero

```bash
file regalo            # dice el formato real, no confíes en la extensión
```

## ZIP

```bash
unzip -l caja.zip              # listar sin extraer
unzip -lv caja.zip             # listar con detalles y cifrado
unzip caja.zip -d carpeta/     # extraer en una carpeta
unzip -P clave caja.zip -d a/  # extraer con contraseña
zipinfo -v caja.zip            # ver metadatos completos (cifrado, comentario)
```

## TAR

```bash
tar -tf archivo.tar            # listar contenido
tar -xf archivo.tar -C carpeta/  # extraer en carpeta
```

## gzip, bzip2, xz

```bash
zcat regalo > l1       # descomprimir gzip a stdout
bzcat lazo > l2        # descomprimir bzip2 a stdout
xzcat l2 > l3          # descomprimir xz a stdout
```

| Comando | Para qué |
|---|---|
| `zcat` | gzip |
| `bzcat` | bzip2 |
| `xzcat` | xz |
| `gunzip` / `bunzip2` / `unxz` | descomprimir dejando archivo |

## Rutina para capas anidadas

```bash
file regalo
zcat regalo > l1
file l1
tar -xf l1 -C carpeta
file carpeta/*
```

Repetir con cada capa hasta llegar a los archivos finales. `binwalk -e` puede hacerlo automático.

## Lección

> Corre `file` en cada capa antes de elegir el comando. Una extensión miente; la cabecera no.
