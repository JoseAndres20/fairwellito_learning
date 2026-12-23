---
title: "candado-vm-opcodes"
tags: [ctf, reversing, vm, xor, ensamblador, linux, x86-64]
reto: "Tropical Adviento 22 - candado"
pieza: "22/24 - saltarse"
---

# Reto 22 — `candado` (validador con máquina virtual)

| Dato | Valor |
|---|---|
| Categoría | Reverse Engineering |
| Técnica | Análisis de validador con VM de opcodes (XOR, suma, rotación, despacho por tabla) |
| Arquitectura | Linux x86-64 (ELF 64-bit, stripped) |
| Archivo | `candado` |
| Flag | `TH{vm_de_opcodes_de_escarcha_99}` |
| Pieza | 22/24 → **"saltarse"** |

## 1. Identificar el archivo

```bash
file candado
```

ELF 64-bit x86-64, **stripped** → sin nombres de funciones.

## 2. Buscar cadenas

```bash
strings -a candado
```

```text
Candado cerrado.
Llave del candado:
```

Pide una contraseña (llave).

## 3. Desensamblar

```bash
objdump -d -Mintel candado > candado.asm
```

La rutina de validación está en `0x1013860`. Comportamiento observado:

- Lee la entrada del usuario.
- Verifica que mida **16 caracteres**.
- Pasa los caracteres por una **máquina virtual** con tabla de despacho de opcodes.
- Dentro de la VM hace XOR, suma de bytes, rotación de bits y comparaciones.
- Compara el resultado transformado contra valores esperados.

Por eso buscar la contraseña con `strings` no sirve.

## 4. Recuperar la contraseña

Siguiendo la tabla de despacho y las transformaciones de la VM se reconstruye la entrada que valida:

```text
PuertaNorte_2412
```

Tiene exactamente 16 caracteres.

## 5. Validar localmente

```bash
echo 'PuertaNorte_2412' | ./candado
```

```text
Llave del candado: CANDADO ABIERTO - puerta norte de la cabana
TH{vm_de_opcodes_de_escarcha_99}
Pieza 22/24: saltarse
-- Los Traviesos ^^
```

## Chuleta de comandos

```bash
file candado                               # ver formato y si está stripped
strings -a candado                         # mensajes y pistas visibles
objdump -d -Mintel candado > candado.asm   # desensamblar a archivo
objdump -d -Mintel candado | less          # revisar la rutina de validación
grep -n "1013860" candado.asm              # ubicar la rutina de la VM

# Probar la llave recuperada
echo 'PuertaNorte_2412' | ./candado
```

## Resultado

```text
Contraseña: PuertaNorte_2412
Flag:       TH{vm_de_opcodes_de_escarcha_99}
Pieza:      22/24: saltarse
```

## Lección

> [!success]
> Un binario stripped no significa que no haya pistas: `strings` da el flujo (pide llave, 16 caracteres) y `objdump` muestra el validador. Si la comprobación pasa por una tabla de opcodes con XOR, sumas y rotaciones, es una VM de juguete: hay que seguir las instrucciones de la tabla en vez de intentar adivinar la contraseña.
