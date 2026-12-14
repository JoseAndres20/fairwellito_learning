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

Total: 8 de 24 piezas. Faltan 01-04, 06, 11 y 15-24.

## Pistas sueltas de la serie

- `KRAMPUS ESTUVO AQUI`
- "Nos vemos donde hace frío en el trópico"
- "Los relojes de la cabaña marcan UTC-6: allá no hay horario de verano"
- "cobija, agua dulce, niebla y robles"
- Dominio C2 en tres retos: `traviesos-c2.lat` / `203.0.113.66:443`
- Frase armada hasta ahora: "…los … llegaron a tiempo y … red … queda cuidada…"

## Herramientas usadas

| Herramienta | Para qué | Nota |
|---|---|---|
| Python + Pillow | Leer cuadros de GIF | — |
| Python + numpy/scipy | Espectrogramas y DTMF | — |
| Python + scapy | Leer y filtrar `.pcap` | — |
| tshark / Wireshark | Ver tráfico de red | [wireshark](../../tools/forense/wireshark/wireshark-tshark.md) |
| CyberChef | Base32/Base64, XOR, hex | [cyberchef](../../tools/misc/cyberchef/cyberchef.md) |
| xortool | Longitud y valor de clave XOR | [xortool](../../tools/forense/xortool/xortool.md) |
| javap (JDK) | Bytecode de un `.jar` | [javap](../../tools/reversing/javap/javap.md) |
| binwalk | Extraer capas anidadas | [binwalk](../../tools/forense/binwalk/binwalk.md) |
| photorec | Recuperar archivos borrados | [photorec](../../tools/forense/photorec/photorec.md) |
| Audacity / sox | Ver espectrogramas | [sox](../../tools/forense/sox/sox.md) |
| unzip / zipinfo | Ver y abrir zips cifrados | — |
| xxd | Ver bytes en hexadecimal | — |
| Python + struct | Parsear FAT16 a mano | — |

> Imágenes en `img/` con ruta relativa — visibles en Obsidian y GitHub.
