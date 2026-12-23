# Tropical Adviento — Taller de Santa

Serie de retos navideños. Cada reto esconde una flag `TH{...}` y una palabra de una frase de 24 piezas.

Cada reto está en su propio archivo.

## Retos

| # | Archivo | Categoría | Flag |
|---|---|---|---|
| 1 | [arbol-gif.md](./arbol-gif.md) | Esteganografía en GIF | `TH{luces_en_binario_73}` |
| 2 | [radio-polo-dtmf.md](./radio-polo-dtmf.md) | Audio / DTMF | `TH{tonos_del_villancico_59}` |
| 3 | [taller-pcap-dns.md](./taller-pcap-dns.md) | Red / túnel DNS | `TH{susurros_por_dns_57}` |
| 4 | [triage-alumbrado.md](./triage-alumbrado.md) | Malware / tarea programada | `TH{la_hora_del_alumbrado_72}` |
| 5 | [prueba-de-vida-xor.md](./prueba-de-vida-xor.md) | Cripto / XOR repetido | `TH{rescate_sin_pagar_65}` |
| 6 | [usb-establo-fat.md](./usb-establo-fat.md) | FAT16 / archivo borrado | `TH{la_usb_recuerda_lo_borrado_67}` |
| 7 | [caja-sospechosa-capas.md](./caja-sospechosa-capas.md) | Archivos anidados + zip cifrado | `TH{los_renos_abren_todas_las_cajas_93}` |
| 8 | [muneco-parlante-java.md](./muneco-parlante-java.md) | Reversing Java / XOR | `TH{el_muneco_llama_a_casa_63}` |
| 9 | [exigencias-pdf.md](./exigencias-pdf.md) | Forense PDF / historial incremental | `TH{el_pdf_tiene_historial_97}` |
| 19 | [servidor-reparto-tar.md](./servidor-reparto-tar.md) | Forense en capas / Base64 → Gzip → XOR | `TH{persistencia_con_llave_ajena_94}` |
| 20 | [api-turnos-mass-assignment.md](./api-turnos-mass-assignment.md) | Web / API — Mass Assignment | `TH{asignacion_masiva_te_hace_jefe_98}` |
| 21 | [maquina-de-carbon.md](./maquina-de-carbon.md) | Reversing / Pwn — buffer overflow + puntero a función | Pendiente (remoto `:9018`) |
| 22 | [candado-vm-opcodes.md](./candado-vm-opcodes.md) | Reversing — validador con VM de opcodes | `TH{vm_de_opcodes_de_escarcha_99}` |

## Piezas de la frase

| Pieza | Palabra |
|---|---|
| 05/24 | los |
| 07/24 | llegaron |
| 08/24 | a |
| 09/24 | tiempo |
| 10/24 | y |
| 12/24 | red |
| 13/24 | queda |
| 14/24 | cuidada |
| 15/24 | por |
| 19/24 | pero |
| 20/24 | seguro |
| 22/24 | saltarse |

Total: 12 de 24 piezas. Faltan 01-04, 06, 11, 16-18, 21 y 23-24.

## Pistas sueltas de la serie

- `KRAMPUS ESTUVO AQUI`
- "Nos vemos donde hace frío en el trópico"
- "Los relojes de la cabaña marcan UTC-6: allá no hay horario de verano"
- "cobija, agua dulce, niebla y robles"
- Dominio C2 en tres retos: `traviesos-c2.lat` / `203.0.113.66:443` (también aparece en `beacon.conf` del reto 19)
- Llave SSH intrusa: `krampus@cabana-buenavista` (reto 19) — el nombre del host es la clave XOR
- Guardia del 24 a medianoche vacía: "así se fugaron" (reto 20)
- Candado abierto: "puerta norte de la cabana" (reto 22) — la llave es `PuertaNorte_2412`
- Frase armada hasta ahora: "…los … llegaron a tiempo y … red … queda cuidada por… pero … seguro… saltarse…"

## Herramientas usadas

| Herramienta | Para qué | Nota |
|---|---|---|
| Python + Pillow | Leer cuadros de GIF | [python-forense](../../tools/misc/python-forense/python-forense.md) |
| Python + numpy/scipy/wave | Espectrogramas y DTMF | [python-forense](../../tools/misc/python-forense/python-forense.md) |
| Python + zlib/re | Descomprimir streams de PDF | [python-forense](../../tools/misc/python-forense/python-forense.md) |
| Python + struct | Parsear FAT16 a mano | [python-forense](../../tools/misc/python-forense/python-forense.md) |
| Python + zipfile | Abrir zips cifrados por script | [python-forense](../../tools/misc/python-forense/python-forense.md) |
| Python + scapy | Leer y filtrar `.pcap` | — |
| tshark / Wireshark | Ver tráfico de red | [wireshark](../../tools/forense/wireshark/wireshark-tshark.md) |
| CyberChef | Base32/Base64, XOR, hex, binario | [cyberchef](../../tools/misc/cyberchef/cyberchef.md) |
| xortool | Longitud y valor de clave XOR | [xortool](../../tools/forense/xortool/xortool.md) |
| javap (JDK) | Bytecode de un `.jar` | [javap](../../tools/reversing/javap/javap.md) |
| binwalk | Extraer capas anidadas | [binwalk](../../tools/forense/binwalk/binwalk.md) |
| photorec | Recuperar archivos borrados | [photorec](../../tools/forense/photorec/photorec.md) |
| Audacity | Ver espectrogramas (GUI) | [audacity](../../tools/forense/audacity/audacity.md) |
| sox | Espectrograma por terminal | [sox](../../tools/forense/sox/sox.md) |
| unzip / zipinfo / tar | Abrir y listar zips y tar | [compresion](../../tools/misc/compresion/compresion.md) |
| zcat / bzcat / xzcat | Descomprimir gzip, bzip2 y xz | [compresion](../../tools/misc/compresion/compresion.md) |
| file | Identificar el formato real de un archivo | [compresion](../../tools/misc/compresion/compresion.md) |
| xxd | Ver bytes en hexadecimal | [xxd](../../tools/misc/xxd/xxd.md) |
| grep / head | Contar y cortar versiones de un PDF | [grep](../../tools/misc/grep/grep-command.md) |
| sed / awk / sort / tr / base32 | Filtrar, ordenar y decodificar texto | [shell-texto](../../tools/misc/shell-texto/shell-texto.md) |
| qpdf | Revisar PDF (no sirve para historial) | [qpdf](../../tools/forense/qpdf/qpdf.md) |
| pdf-parser.py | Ver objetos y streams de un PDF | [pdf-parser](../../tools/forense/pdf-parser/pdf-parser.md) |
| exiftool | Metadatos (no se usó: no tenía la flag) | [exiftool](../../tools/forense/exiftool/exiftool.md) |
| PowerShell -EncodedCommand | Decodificar el script oculto de una tarea | [powershell-encodedcommand](../../tools/forense/powershell-encodedcommand/powershell-encodedcommand.md) |
| ezgif.com/split | Separar un GIF en cuadros (online) | [ezgif](../../tools/misc/ezgif/ezgif.md) |
| Python + zlib | Descomprimir streams de un PDF | — |
| grep -a -b -o / head -c | Contar y cortar versiones de un PDF por byte | — |
| curl | Probar endpoints de la API (GET/POST con `-X`, `-H`, `-d`) | [curl](../../notes/curl/curl.md) |
| file / nm / objdump | Identificar, listar símbolos y desensamblar ELF (Intel) | — |
| strings | Buscar cadenas legibles en binarios | [strings](../../tools/reversing/strings/strings.md) |
| Python + struct | Empaquetar direcciones little-endian (`<Q`) para el payload | [python-forense](../../tools/misc/python-forense/python-forense.md) |
| nc (netcat) | Enviar payload binario al servicio remoto | — |

> Imágenes en `img/` con ruta relativa — visibles en Obsidian y GitHub.
