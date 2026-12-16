---
title: "pdf-parser.py"
tags: [forense, pdf, didier-stevens]
---

# pdf-parser.py

`pdf-parser.py` es un script de Didier Stevens para listar y leer los objetos de un PDF desde la terminal. No siempre viene instalado; en Kali suele estar aparte.

## Instalar

```bash
sudo apt install pdf-parser        # si está en el repositorio
# o descargarlo del repositorio de Didier Stevens
wget https://raw.githubusercontent.com/DidierStevens/DidierStevensSuite/master/pdf-parser.py
python3 pdf-parser.py --help
```

## Comandos básicos

```bash
pdf-parser.py exigencias.pdf                 # listar todos los objetos
pdf-parser.py -o 4 exigencias.pdf            # mostrar el objeto 4
pdf-parser.py -s /Text exigencias.pdf        # buscar objetos que contengan /Text
pdf-parser.py -f exigencias.pdf              # ver el contenido de los streams
pdf-parser.py -d 4 exigencias.pdf > obj4.bin # volcar el stream del objeto 4 a un archivo
```

| Opción | Para qué |
|---|---|
| `-o N` | Ver un objeto por número |
| `-s texto` | Filtrar objetos que contengan ese texto |
| `-f` | Incluir el contenido de los streams |
| `-d N` | Volcar los datos del stream del objeto N |

## Si no está instalado

Se puede hacer lo mismo con Python estándar y `zlib`:

```python
import zlib, re
d = open('exigencias.pdf', 'rb').read()
m = re.search(rb'4 0 obj.*?stream\r?\n(.*?)endstream', d, re.S)
print(zlib.decompress(m.group(1)).decode('latin1'))
```

## Lección

> `pdf-parser.py` muestra objetos rápido. Si el PDF tiene varias versiones, revisa también las versiones viejas: la primera definición del objeto puede cargar datos que la última ya no muestra.
