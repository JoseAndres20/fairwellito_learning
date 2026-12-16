---
title: "powershell-encodedcommand"
tags: [forense, malware, windows, powershell, base64]
---

# PowerShell `-EncodedCommand`

Las tareas programadas y accesos directos de Windows suelen esconder scripts con `powershell -EncodedCommand <base64>`. Ese texto es el script en **UTF-16LE** codificado en Base64. Decodificarlo es el primer paso para analizar un malware.

## Con CyberChef

1. Copiar el valor del argumento `-EncodedCommand`.
2. Receta:
   - **From Base64** (`A-Za-z0-9+/=`).
   - **Decode text** → `UTF-16LE (1200)`.

## Con Python

```python
import base64
b64 = '<valor>'
print(base64.b64decode(b64).decode('utf-16le'))
```

## Con PowerShell (en Windows)

```powershell
$b = '<valor>'
[Text.Encoding]::Unicode.GetString([Convert]::FromBase64String($b))
```

## Dónde buscarlo

```bash
grep -RiE "encodedcommand|-enc " tareas/*.xml
```

En una tarea programada, revisar el campo `<Arguments>` de `<Exec>`. También puede venir con el alias `-enc`.

## Pistas dentro del script

- `Get-ScheduledTask` / `StartBoundary`: claves derivadas de fechas o nombres.
- `FromBase64String` + bucle `-bxor`: XOR con clave repetida.
- `Invoke-WebRequest`: dominio o IP de C2.
- `Restart-Service` / `Set-Content`: qué modifica el malware.

## Lección

> Un `-EncodedCommand` no es cifrado, solo ofuscación. Base64 + UTF-16LE lo deja legible en segundos y muestra toda la lógica del malware.
