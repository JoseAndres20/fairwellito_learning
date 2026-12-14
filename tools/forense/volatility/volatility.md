---
title: "volatility"
tags: [forense, memoria, ram, malware]
---

# Volatility

Analiza un volcado de memoria (`.raw`, `.mem`, `.dmp`, `memdump.mem`). Sirve para sacar procesos, conexiones, comandos y a veces la flag de una máquina apagada.

Hay dos ramas: `volatility2` (Python 2) y `volatility3` (Python 3). Los comandos cambian. Los ejemplos usan la 3.

```bash
pipx install volatility3
# el comando queda como: vol
```

## Identificar el perfil

En la 3 no hace falta: detecta el sistema solo.

```bash
vol -f memoria.raw banners        # SO y versión
```

En la 2 sí:

```bash
volatility -f memoria.raw imageinfo
```

## Plugins que más se usan (volatility3)

| Comando | Qué muestra |
|---|---|
| `vol -f mem.raw windows.pslist` | Procesos en ejecución |
| `vol -f mem.raw windows.pstree` | Procesos en árbol (ver padre e hijo) |
| `vol -f mem.raw windows.cmdline` | Línea de comandos de cada proceso |
| `vol -f mem.raw windows.netscan` | Conexiones de red |
| `vol -f mem.raw windows.malfind` | Zonas de memoria sospechosas |
| `vol -f mem.raw windows.hashdump` | Hashes de contraseñas |
| `vol -f mem.raw windows.filescan` | Archivos abiertos en memoria |
| `vol -f mem.raw windows.dumpfiles --physaddr 0x...` | Extraer un archivo |

```bash
vol -f memoria.raw windows.pslist | grep -iE "powershell|cmd|temp"
```

## Buscar la flag en la memoria

```bash
# Texto plano
strings memoria.raw | grep -i "TH{"

# Con contexto: el proceso que lo tenía
vol -f memoria.raw windows.cmdline
vol -f memoria.raw windows.netscan | grep -i establec
```

## Extraer un proceso

```bash
vol -f memoria.raw windows.pslist --pid 1234 --dump
```

Deja un `.dmp` del proceso. Con `strings` sobre ese archivo suele aparecer lo que el proceso tenía en memoria.

## Flujo típico en un CTF

1. `banners` para saber el SO.
2. `pslist` / `pstree`: buscar procesos raros.
3. `cmdline`: ver qué se ejecutó.
4. `netscan`: ver a dónde se conectó.
5. `filescan` + `dumpfiles`: sacar el archivo que importa.

## Lección

> La memoria guarda lo que el disco no tiene: contraseñas en claro, comandos, claves. Empieza por `pslist` y `cmdline`; casi siempre el intruso se ve ahí.
