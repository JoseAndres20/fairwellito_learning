---
title: "taller-pcap-dns"
tags: [ctf, forense, red, dns, exfiltracion]
reto: "Tropical Adviento 3 - taller.pcap"
pieza: "12/24 - red"
---

# Reto 3 — `taller.pcap` (túnel DNS)

| Dato | Valor |
|---|---|
| Categoría | Forense de red / Exfiltración de datos |
| Archivo | `taller.pcap` / `taller_1.pcap` (796 paquetes) |
| Flag | `TH{susurros_por_dns_57}` |
| Pieza | 12/24 → **"red"** |

## Objetivo

Captura de red con tráfico TCP/UDP normal y DNS. Encontrar lo que se exfiltró.

## Pasos

1. Contar las consultas DNS por dominio base.
2. Un dominio, `traviesos-c2.lat`, tenía **264 consultas**. Los demás eran normales (google.com 52, microsoft.com 20).
3. Ese volumen es la firma de un **túnel DNS**: datos dentro de subdominios, porque el DNS casi nunca se bloquea.
4. Mirar la forma del subdominio:

```
050-cyxejtsbe5bewibuqe.x.traviesos-c2.lat
077-xhiibpjbswy5tforuw.x.traviesos-c2.lat
```

- `050-`, `077-` = número de secuencia (DNS no garantiza orden).
- Cuerpo en minúsculas y dígitos 2-7 = **Base32** sin padding.
- `.x` = etiqueta separadora.

5. Ordenar por número de secuencia, unir los fragmentos y decodificar Base32.

## Script

```python
from scapy.all import rdpcap, DNS
import base64

pkts = rdpcap('taller.pcap')
subs, vistos = [], set()
for p in pkts:
    if p.hasLayer(DNS) and p[DNS].qd:
        qname = p[DNS].qd.qname.decode(errors='ignore').rstrip('.')
        if qname.endswith('traviesos-c2.lat') and qname not in vistos:
            vistos.add(qname)
            subs.append(qname[:-len('traviesos-c2.lat')].rstrip('.'))

piezas = []
for s in subs:
    num, resto = s.split('-', 1)
    piezas.append((int(num), resto.split('.')[0]))
piezas.sort()

payload = ''.join(d for _, d in piezas).upper()
payload += '=' * ((-len(payload)) % 8)
open('extraido.pdf', 'wb').write(base64.b32decode(payload))
```

## Solo con tshark

```bash
tshark -r taller.pcap -Y "dns.flags.response==0 && dns.qry.name contains \"traviesos-c2.lat\"" -T fields -e dns.qry.name \
  | sort -u \
  | sed -E 's/\.traviesos-c2\.lat\.*$//; s/^([0-9]+)-(.*)\.x$/\1 \2/' \
  | sort -n -k1,1 \
  | awk '{printf "%s", $2}' \
  | tr 'a-z' 'A-Z' \
  | base32 -d > extraido.pdf
```

## Resultado

El payload empezaba con `%PDF-1.4`: era un **PDF completo** exfiltrado byte a byte.

```
MAPA DE RUTA - NOCHEBUENA Polo Norte
<- aqui: el istmo
Entrega: carga grande, roja, barbuda.
kit: TH{susurros_por_dns_57}
Pieza 12/24: red -- Los Traviesos
```

## Con CyberChef (sin programar)

1. **Wireshark**: filtro `dns.qry.name contains "traviesos-c2.lat"`.
2. Copiar las consultas. O exportar: `File → Export Packet Dissections → As CSV` y quedarte con la columna de nombres.
3. Dejar una lista de nombres por línea, sin repetidos y ordenada por el número de secuencia:

```
050-cyxejtsbe5bewibuqe.x.traviesos-c2.lat
077-xhiibpjbswy5tforuw.x.traviesos-c2.lat
```

4. Pegar la lista en CyberChef. Receta:
   - **`Regular expression`**: *Regex* `^(\d+)-([a-z2-7]+)\.x\..*$`, *Output format* `$2`.
     Esto deja solo el trozo Base32 de cada línea y respeta el orden de la lista.
   - **`To Upper case`**: Base32 en mayúsculas.
   - **`From Base32`**: *Remove non-alphabet chars* activado.
5. La salida empieza con `%PDF-1.4`. Usa el botón de descarga de CyberChef y guarda el archivo como `extraido.pdf`, luego ábrelo.

> [!tip]
> Si ordenas con la hoja de cálculo, cuida que el número de secuencia sea el orden. Los fragmentos llegan desordenados.

### Si quieres ordenar dentro de CyberChef

Usa *Output format* `$1 $2` (número y cuerpo separados por un espacio), luego **`Sort`** con *Automatic (numeric or alphabetic)*: los números están rellenados con ceros, así que el orden alfabético es el numérico. Después **`Find / Replace`** con regex `^\d+ ` y *Replace* vacío.

## Lección

> [!success]
> Muchas consultas a un dominio desconocido, con subdominios aleatorios y un prefijo numérico, es un túnel DNS. El alfabeto usado (a-z, 2-7) dice que la codificación es Base32.
