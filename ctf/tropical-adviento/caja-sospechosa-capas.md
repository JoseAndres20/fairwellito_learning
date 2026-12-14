---
title: "caja-sospechosa-capas"
tags: [ctf, forense, archivos, zip, fuerza-bruta]
reto: "Tropical Adviento 7 - caja_sospechosa.zip"
pieza: "08/24 - a"
---

# Reto 7 — `caja_sospechosa.zip` (archivos anidados)

| Dato | Valor |
|---|---|
| Categoría | Forense / Archivos comprimidos |
| Archivo | `caja_sospechosa.zip` |
| Flag | `TH{los_renos_abren_todas_las_cajas_93}` |
| Pieza | 08/24 → **"a"** |

## Pasos

1. **Mirar antes de extraer**:

```bash
unzip -lv caja_sospechosa.zip
zipinfo -v caja_sospechosa.zip | grep -iE "encrypt|comment"
```

Un solo archivo, `regalo`, sin cifrar.

2. **Pelar capas.** Identificar cada una con `file` y elegir la herramienta:

| Capa | `file` dice | Herramienta |
|---|---|---|
| `regalo` | gzip | `zcat regalo > l1` |
| `l1` | tar | `tar -xf l1 -C carpeta` |
| `lazo` | bzip2 | `bzcat lazo > l2` |
| `l2` | xz | `xzcat l2 > l3` |
| `l3` | tar | `tar -xf l3 -C u` |

Al final aparecen `nota.txt` y `caja_a.zip`.

3. **Leer la pista de contraseña**:

```bash
cat u/nota.txt
```

```
Para no olvidarme (y que no me regañe el jefe):

todas las claves son nombres de renos + 2412.
Con mayúscula al inicio, como se escriben los nombres.
La primera es la del reno más famoso, el de la nariz que alumbra.

-- Los Traviesos
```

4. **Abrir el primer zip cifrado**:

```bash
unzip -P Rodolfo2412 caja_a.zip -d a
cat a/renos.txt
```

Da la lista de 9 renos (diccionario para la siguiente capa) y un `caja_b.zip` cifrado.

5. **Probar la segunda clave**:

```python
import zipfile

names = ["Rodolfo", "Bromista", "Bailarín", "Pompón", "Juguetón",
         "Cometa", "Cupido", "Trueno", "Relámpago"]

z = zipfile.ZipFile("a/caja_b.zip")
for n in names:
    pw = (n + "2412").encode()
    try:
        z.extractall(pwd=pw)
        print("Clave encontrada:", pw)
        break
    except Exception:
        pass
```

Funciona con `Cometa2412`.

6. **Leer el archivo final**:

```bash
cat premio.txt
```

## Resultado

```
TH{los_renos_abren_todas_las_cajas_93}
Pieza 08/24: a
```

## Atajo

- **binwalk -e** extrae capas anidadas de forma recursiva:

```bash
binwalk -e caja_sospechosa.zip
```

- **CyberChef** con la receta `Magic` sirve para *identificar* los formatos interiores (gzip, bzip2, xz). No abre los zip cifrados: para eso usa `unzip -P` o el script de arriba.

```bash
# Ver qué hay dentro sin extraer
unzip -l caja_sospechosa.zip

# Probar una clave
unzip -P Rodolfo2412 caja_a.zip -d a
```

## Lección

> [!success]
> Nunca asumas el formato por la extensión. Corre `file` en cada capa antes de elegir la herramienta. Y si hay una lista de candidatos, prueba con un script en vez de a mano.
