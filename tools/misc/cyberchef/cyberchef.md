---
title: "cyberchef"
tags: [herramientas, codificacion, ctf, cripto]
---

# CyberChef

Herramienta web con operaciones encadenadas ("recetas"). Corre en el navegador, no sube archivos a ningún servidor.

- URL: <https://gchq.github.io/CyberChef/>
- Alternativa: descargar el HTML y abrirlo sin internet.

## Cómo se usa

1. Escribir o cargar el dato en **Input** (hay botón *Open file*).
2. Arrastrar operaciones a la columna **Recipe**.
3. Cada operación se configura en su panel y se puede quitar o reordenar.
4. El resultado aparece en **Output**. Ahí hay botones para copiar o descargar.

## Recetas que cubren casi todo

### Texto en Base64

- `From Base64` (para decodificar) o `To Base64` (para codificar).

```bash
# Equivalente en terminal
echo 'SG9sYQ==' | base64 -d
```

### Base32 (sin o con padding)

- `From Base32`.
- Casi siempre hay que poner antes `To Upper case`: Base32 solo usa mayúsculas.

### Hexadecimal

- `From Hex` → bytes. *Delimiter* `Auto` acepta espacios, `0x` o nada.

### Números decimales a texto

- `From Decimal` con *Delimiter* `Space`.
- Cada número es un código ASCII: `78` = `N`, `111` = `o`.

### Binario a texto

- `From Binary` con *Byte length* `8`, *Delimiter* `None`.

### XOR con clave

- `XOR`: *Key* en texto, *Key format* `UTF8`, *Scheme* `Standard`.
- La clave se repite en ciclo sola. Si el archivo tenía ceros, la clave se ve en los bytes repetidos.

### Archivos: ver una imagen

- `Render Image` después de descifrar, para comprobar que los bytes son un PNG o JPG.
- Si no carga, descargar con el botón de *Save output* y abrir con el visor.

### Magic (adivinar)

- Receta `Magic`: prueba muchas operaciones y propone la que da texto legible.
- Sirve para identificar formatos interiores. No abre zip con contraseña.

## Ajustes útiles

| Opción | Para qué |
|---|---|
| *Auto Bake* | El resultado se recalcula solo al cambiar algo |
| *Save recipe* | Guarda la receta en un archivo o en el enlace |
| *Load recipe* | Recupera una receta guardada |
| *Breakpoint* | Ver los datos intermedios entre operaciones |

## Lección

> Una receta es una cadena: cada operación recibe la salida de la anterior. Si algo falla, pon un *breakpoint* entre operaciones y mira el dato intermedio.
