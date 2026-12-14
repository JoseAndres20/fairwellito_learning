---
title: "wireshark-tshark"
tags: [forense, red, pcap, wireshark, tshark]
---

# Wireshark / tshark

Wireshark abre el `.pcap` con interfaz. `tshark` hace lo mismo en la terminal y se puede encadenar con `grep`, `sort` y `awk`.

## Abrir el pcap

```bash
wireshark captura.pcap          # interfaz
tshark -r captura.pcap | head   # terminal
```

## Estadísticas rápidas

```bash
# Cuántos paquetes por protocolo
tshark -r captura.pcap -q -z io,phs

# Conversaciones (quién habla con quién y cuánto)
tshark -r captura.pcap -q -z conv,ip

# Consultas DNS: los dominios más repetidos
tshark -r captura.pcap -Y dns -T fields -e dns.qry.name | sort | uniq -c | sort -rn
```

> [!tip]
> Un dominio con cientos de consultas y los demás con decenas es exfiltración o túnel DNS. Mira la nota de red de `ctf/tropical-adviento/taller-pcap-dns.md`.

## Filtros de visualización (los que más se usan)

| Filtro | Qué muestra |
|---|---|
| `http` | Tráfico HTTP |
| `http.request.method == "POST"` | Solo peticiones POST |
| `http contains "flag"` | Paquetes con esa palabra |
| `dns` | Todo el DNS |
| `dns.qry.name contains "dominio.com"` | Consultas a un dominio |
| `tcp.port == 80` | Puerto 80 |
| `ip.addr == 10.10.10.5` | Ese host |
| `ftp` / `telnet` | Credenciales en texto plano |

## Seguir un flujo (reconstruir una conversación)

```bash
# Ver una conversación TCP completa
tshark -r captura.pcap -q -z follow,tcp,ascii,0

# Sacar los datos de un flujo a un archivo
tshark -r captura.pcap -z follow,tcp,raw,0 -q > flujo.txt
```

En la interfaz: clic derecho en un paquete → **Follow → TCP / HTTP / UDP Stream**.

## Exportar objetos

En la interfaz: **File → Export Objects → HTTP**. Descarga los archivos que pasaron por la red.

```bash
# Lo mismo en terminal: nombres de archivos pedidos por HTTP
tshark -r captura.pcap -Y http.request -T fields -e http.host -e http.request.uri
```

## Exportar campos a CSV

```bash
tshark -r captura.pcap -T fields -e frame.number -e ip.src -e ip.dst -e _ws.col.Protocol \
  -E header=y -E separator=, > paquetes.csv
```

## Arreglar un pcap de clave TLS

```bash
# Con el secreto de sesión (SSLKEYLOGFILE)
tshark -r captura.pcap -o tls.keylog_file:claves.log
```

## Lección

> Empieza siempre por las estadísticas (`-z io,phs`, `-z conv,ip`). Ahí se ve el protocolo raro sin leer paquete por paquete.
