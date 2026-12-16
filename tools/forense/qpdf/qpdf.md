---
title: "qpdf"
tags: [forense, pdf, qpdf]
---

# qpdf

`qpdf` revisa, repara y reescribe PDFs desde la terminal. Sirve para ver la estructura de un PDF y para dejarlo "plano" en un solo archivo.

## Comandos básicos

```bash
qpdf --check exigencias.pdf          # revisar errores de estructura
qpdf --show-npages exigencias.pdf    # contar páginas
qpdf --show-object=4 exigencias.pdf  # ver un objeto concreto
qpdf exigencias.pdf salida.pdf       # copiar / reescribir el PDF
qpdf --qdf exigencias.pdf legible.pdf  # dejar el PDF legible y con streams sin comprimir
```

| Opción | Para qué |
|---|---|
| `--check` | Ver si el PDF está dañado o avisa de problemas |
| `--show-object=N` | Mirar un objeto por su número |
| `--qdf` | Reescritura legible: descomprime streams y ordena la estructura |
| `--decrypt` | Quitar una contraseña que ya conoces |

## Cuidado con el historial

`qpdf --qdf` **aplana** el PDF. Se queda solo con la última versión y descarta las actualizaciones incrementales. Si un reto esconde datos en el historial (varias marcas `%%EOF`), `qpdf` no sirve para recuperarlos.

Para el historial usa:

```bash
grep -a -c "%%EOF" archivo.pdf          # contar versiones
grep -a -b -o "%%EOF" archivo.pdf       # byte donde termina cada versión
head -c <bytes> archivo.pdf > v1.pdf    # cortar la primera versión
```

## Lección

> `--qdf` es cómodo para leer la *última* versión de un PDF. Si el reto habla de historial, no lo uses: corta el archivo en el byte del primer `%%EOF`.
