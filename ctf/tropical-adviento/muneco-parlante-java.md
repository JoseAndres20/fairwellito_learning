---
title: "muneco-parlante-java"
tags: [ctf, reversing, java, xor, esteganografia]
reto: "Tropical Adviento 8 - MunecoParlante.jar"
pieza: "09/24 - tiempo"
---

# Reto 8 — `MunecoParlante.jar` (clase Java oculta con XOR)

| Dato | Valor |
|---|---|
| Categoría | Reversing / Ofuscación XOR |
| Archivo | `MunecoParlante.jar` |
| Flag | `TH{el_muneco_llama_a_casa_63}` |
| Pieza | 09/24 → **"tiempo"** |

## Pasos

1. **Listar el jar**:

```bash
unzip -l MunecoParlante.jar
```

`MANIFEST.MF`, `Config.class`, `MunecoParlante.class`.

2. **Decompilar el bytecode.** Hace falta el JDK completo, no solo el JRE:

```bash
apt-get install -y openjdk-21-jdk-headless
javap -c -p polo/taller/juguetes/Config.class
javap -c -p polo/taller/juguetes/MunecoParlante.class
```

3. **Encontrar la lógica oculta.** `MunecoParlante.main()` solo imprime frases al azar y nunca llama a `Config`. Pero `Config.class` existe y guarda un array de strings en hexadecimal, más un método `cargar()` que los decodifica.

La clave está en el bytecode: la instrucción `ixor` (el opcode de XOR en la JVM) y `irem` (resto, para repetir la clave en ciclo):

```
81: aload_0        // array de la clave
85: arraylength
86: irem           // j % longitud_clave
87: baload         // key[j % longitud]
88: ixor           // dato XOR clave
```

La clave estaba a la vista como constante de texto: `ldc #9 // String jojojo_navidad`.

4. **Repetir el algoritmo en Python**:

```python
key = "jojojo_navidad".encode("utf-8")
datos = [
    "095d575d5a5c715e4f4758574f525c555e5b59",
    "0200191b571b2d0f171f0c170e17470c5841060e2b",
    "1000040e504f1c2b2f223b2b20292f3d232c2b",
    "04001e0e504f3a02411b1ca7d00109004a1d0f1f301c1517490700000b4f040009073a4e00560a0512054a42474f26002c4e3504081208011900194f3431",
    "3e27110a0630321b0f130a0b3e08060e070e350e000d0005083b575717",
    "3a060f150b4f6f574e445d5e4110030a071f05",
]

for d in datos:
    n = len(d) // 2
    b = bytearray(n)
    for j in range(n):
        v = int(d[2*j:2*j+2], 16)      # From Hex
        b[j] = v ^ key[j % len(key)]    # XOR cíclico
    print(bytes(b).decode("utf-8", errors="replace"))
```

## Con CyberChef (sin programar)

Una vez extraída la clave del bytecode, aquí no hace falta Python.

1. Abrir el `.class` con `javap -c -p` y buscar dos cosas:
   - la constante de texto de la clave: `String jojojo_navidad`;
   - las cadenas hexadecimales que guarda la clase.
2. Pegar **una** de las cadenas en CyberChef. Receta:
   - **`From Hex`**: *Delimiter* `Auto`.
   - **`XOR`**: *Key* `jojojo_navidad`, *Key format* `UTF8`, *Scheme* `Standard`.
     La clave se repite en ciclo sola.
3. Leer la salida. Repetir con las otras cadenas y unir los textos en orden.

> [!tip]
> Cada cadena es una línea del mensaje final. Si una sale con caracteres raros, es que ese trozo está cifrado con otro offset o la clave cambió.

### Repetir la receta sin reescribirla

En CyberChef, guarda la receta con *Save recipe* y usa el botón de la flecha en `From Hex` para cambiar la entrada rápido.

## Resultado

```
c2=203.0.113.66:443
host=traviesos-c2.lat
zona: CENTROAMERICA
nota: el muñeco reporta cada noche a casa -- Los Traviesos ^^
TH{el_muneco_llama_a_casa_63}
Pieza 09/24: tiempo
```

La IP `203.0.113.0/24` es un rango reservado para documentación: es ficticia. El dominio C2 es el mismo de los retos de red y de malware.

## Lección

> [!success]
> En un `.jar`, revisar todas las clases, no solo la del `main`. `javap -c -p` muestra las constantes de texto y las instrucciones. Un `ixor` con `irem` es XOR con clave repetida.
