---
title: "servidor-reparto-tar"
tags: [ctf, forense, esteganografia, base64, gzip, xor, systemd]
reto: "Tropical Adviento 19 - servidor_reparto_tar.gz"
pieza: "19/24 - pero"
---

# Reto 19 — `servidor_reparto_tar.gz` (forense en capas)

| Dato | Valor |
|---|---|
| Categoría | Esteganografía / Forense |
| Técnica | Codificación anidada (tar.gz → base64 → gzip → XOR) + correlación de pistas |
| Archivo | `servidor_reparto_tar.gz` |
| Flag | `TH{persistencia_con_llave_ajena_94}` |
| Pieza | 19/24 → **"pero"** |

## Pasos

1. **Descomprimir el archivo.** Es un `tar.gz` (primero gzip, luego tar):

```bash
gunzip -k servidor_reparto_tar.gz      # gzip -> tar
tar -xf servidor_reparto_tar -C out    # tar -> carpetas
```

Estructura resultante:

```
servidor_reparto/
  etc/passwd
  etc/systemd/system/rutas-sync.service
  etc/systemd/system/rutas-sync.timer
  usr/local/sbin/rutas-sync.sh
  var/log/syslog
  var/spool/cron/crontabs/reparto
  home/reparto/.ssh/authorized_keys
```

2. **Revisar los archivos y reconstruir la historia.**

| Archivo | Qué aporta |
|---|---|
| `rutas-sync.service` / `.timer` | Persistencia vía systemd timer (corre cada 10 min) |
| `rutas-sync.sh` | Script con un blob base64 embebido que se decodifica y descomprime a `beacon.conf` |
| `authorized_keys` | Dos llaves SSH: `reparto@taller` (legítima) y `krampus@cabana-buenavista` (intrusa — pista del "elfo temporal") |

En `rutas-sync.sh` aparece el patrón:

```bash
cat <<'B64' | base64 -d | gunzip > "$CONF"
<...blob...>
B64
```

3. **Decodificar el blob (Base64 → Gzip).**

Receta CyberChef:

```
Input:  blob base64 del script
Recipe: From Base64 → Gunzip
Output: beacon.conf
```

Resultado:

```ini
c2_host = traviesos-c2.lat
c2_ip = 203.0.113.66
intervalo = 600
zona = CENTROAMERICA
nota = <base64 cifrado XOR>
```

4. **Descifrar la nota (Base64 → XOR).**

La pista dice: *"la clave es el nombre del host de la llave, lo que va después de la @, sin usuario ni @"*. Hay dos candidatos: `taller` y `cabana-buenavista`.

Receta CyberChef:

```
Input:  valor de nota = ...
Recipe: From Base64 → XOR
        Key: cabana-buenavista
        Key type: UTF8
Output: texto plano
```

- `taller` → basura.
- `cabana-buenavista` → texto limpio.

Esto confirma que la llave correcta era la intrusa (`krampus@cabana-buenavista`).

## Resultado

```
TH{persistencia_con_llave_ajena_94}
Pieza 19/24: pero
```

## Lección

> [!success]
> El nombre de usuario de una llave SSH no es la pista: el host sí. Cuando haya varios candidatos, pruébalos todos; el que devuelve texto legible es la clave real. Además, el C2 (`traviesos-c2.lat` / `203.0.113.66`) coincide con el de otros retos de la serie.
