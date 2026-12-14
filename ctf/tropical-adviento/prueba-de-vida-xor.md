---
title: "prueba-de-vida-xor"
tags: [ctf, forense, cripto, xor, vigenere]
reto: "Tropical Adviento 5 - prueba_de_vida_png.carbon"
pieza: "14/24 - cuidada"
---

# Reto 5 — `prueba_de_vida_png.carbon` (XOR de clave repetida)

| Dato | Valor |
|---|---|
| Categoría | Criptografía / Esteganografía |
| Archivos | `NOTA_RESCATE.txt`, `prueba_de_vida_png.carbon` |
| Flag | `TH{rescate_sin_pagar_65}` |
| Pieza | 14/24 → **"cuidada"** |

## Objetivo

Una nota de rescate dice que el archivo está cifrado con "un cifrado de 9 letras". Hay que recuperarlo.

## Pasos

1. **La pista**: la nota da la longitud exacta de la clave (9 letras). Eso apunta a un cifrado de clave repetida: Vigenère o XOR repetido.

2. **Ver los bytes crudos**:

```bash
xxd prueba_de_vida_png.carbon | head
```

Se ven pedazos de texto como `CARB`, `BONIT`, `ABONIP`. En XOR, si el byte original es `0x00`, el byte cifrado es la clave tal cual. Los binarios tienen muchos ceros, así que la clave se filtra ahí.

3. **El nombre del archivo es la pista del formato real**: `prueba_de_vida_**png**.carbon` → el original era un PNG.

4. **Ataque de texto plano conocido**: todo PNG empieza con la firma fija `89 50 4E 47 0D 0A 1A 0A` y el inicio del chunk IHDR `00 00 00 0D 49 48 44 52`. Comparar esos bytes contra el inicio del archivo cifrado:

```
clave[i] = cifrado[i] XOR texto_plano_conocido[i]
```

Resultado: `C A R B O N I T O C A R B O N I` → período 9, clave **`CARBONITO`**.

5. **Confirmar con xortool**:

```bash
pipx install xortool
xortool prueba_de_vida_png.carbon
xortool -l 9 -c 00 prueba_de_vida_png.carbon
```

Detectó longitud 9 como la más probable. El `-c 00` dice que el byte más común del original es `0x00`, típico de imágenes.

6. **Descifrar todo**:

```python
key = b'CARBONITO'
data = open('prueba_de_vida_png.carbon', 'rb').read()
out = bytes(b ^ key[i % len(key)] for i, b in enumerate(data))
open('prueba_de_vida.png', 'wb').write(out)
```

`file prueba_de_vida.png` confirmó: `PNG image data, 960 x 540`.

## Resultado

La imagen mostraba el texto:

```
PRUEBA DE VIDA
cobija, agua dulce, niebla y robles

TH{rescate_sin_pagar_65}

Pieza 14/24: cuidada
-- Los Traviesos ^^
```

## Con CyberChef (sin programar)

Este reto es el más corto por esta vía: la clave ya la tenemos.

1. Abrir **CyberChef** y usar *Open file* con `prueba_de_vida_png.carbon`.
2. Receta:
   - **`XOR`**: *Key* `CARBONITO`, *Key format* `UTF8`, *Scheme* `Standard`.
     La casilla *Null preserving* queda apagada.
   - **`Render Image`**: sirve para ver el resultado si los bytes son una imagen. Si no carga, descarga el archivo.
3. Usar el botón de descarga y guardar como `prueba_de_vida.png`. Abrir con el visor de imágenes.

> [!tip]
> Si no conocieras la clave: `From Hex` sobre el inicio cifrado + `XOR` a mano contra la firma `89504E470D0A1A0A` para sacar los primeros bytes de la clave, y repetir hasta ver el patrón.

## Lección

> [!success]
> Si el reto da la longitud de la clave y el nombre del archivo insinúa el formato real, un ataque de texto plano conocido resuelve el XOR: comparar los primeros bytes cifrados con el encabezado estándar de ese formato. `xortool` automatiza la longitud y la clave usando el byte más frecuente esperado.
