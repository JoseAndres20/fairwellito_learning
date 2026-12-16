---
title: "shell-texto"
tags: [misc, shell, sed, awk, sort, base32]
---

# Texto en la shell

Comandos para filtrar, ordenar y transformar texto. Sirven para procesar la salida de otras herramientas sin escribir un script.

## `head` — recortar por bytes o líneas

```bash
head -c 1276 exigencias.pdf > revision1.pdf   # primeros 1276 bytes
head -n 20 lista.txt                          # primeras 20 líneas
```

## `sed` — reemplazar con expresiones regulares

```bash
sed -E 's/\.traviesos-c2\.lat\.*$//' archivo.txt   # quitar el dominio al final
sed -E 's/^([0-9]+)-(.*)\.x$/\1 \2/' archivo.txt   # "050-abc.x" -> "050 abc"
sed -n '10,20p' archivo.txt                        # mostrar líneas 10 a 20
```

## `awk` — quedarse con columnas

```bash
awk '{print $2}' archivo.txt          # imprimir la segunda columna
awk '{printf "%s", $2}' archivo.txt   # imprimir sin salto de línea
```

## `sort` — ordenar

```bash
sort -u archivo.txt       # ordenar y quitar repetidos
sort -n -k1,1 archivo.txt # ordenar numérico por la primera columna
```

## `tr` — cambiar caracteres

```bash
tr 'a-z' 'A-Z' < archivo.txt   # pasar a mayúsculas
```

## `base32` — decodificar

```bash
base32 -d archivo.b32 > salida.pdf
```

## Ejemplo completo (túnel DNS)

```bash
tshark -r taller.pcap -Y 'dns.flags.response==0 && dns.qry.name contains "traviesos-c2.lat"' \
  -T fields -e dns.qry.name \
  | sort -u \
  | sed -E 's/\.traviesos-c2\.lat\.*$//; s/^([0-9]+)-(.*)\.x$/\1 \2/' \
  | sort -n -k1,1 \
  | awk '{printf "%s", $2}' \
  | tr 'a-z' 'A-Z' \
  | base32 -d > extraido.pdf
```

Cada comando hace una cosa: filtrar, quitar repetidos, separar número y cuerpo, ordenar, unir, unir en una línea, pasar a mayúsculas y decodificar.

## Lección

> Encadena comandos pequeños con `|`. Prueba cada tramo antes de juntar la tubería completa.
