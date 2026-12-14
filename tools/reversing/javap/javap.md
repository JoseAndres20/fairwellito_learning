---
title: "javap"
tags: [reversing, java, bytecode, jar]
---

# javap

`javap` viene con el JDK y muestra el bytecode de una clase `.class`. No es un decompilador: no devuelve el código fuente Java, pero sí enseña las instrucciones, las constantes de texto y las firmas de los métodos.

> Hace falta el **JDK** completo, no el JRE.

```bash
apt-get install -y openjdk-21-jdk-headless   # Debian / Ubuntu
dnf install java-21-openjdk-devel            # Fedora
```

## Usar con un jar

```bash
unzip -l programa.jar          # listar clases
unzip programa.jar -d out/     # extraer
```

```bash
javap -c -p out/polo/taller/Config.class
```

| Opción | Qué hace |
|---|---|
| `-c` | Muestra las instrucciones (bytecode) de cada método |
| `-p` | Incluye métodos y campos `private` |
| `-constants` | Muestra los valores de `static final` |
| `-s` | Firmas de tipos |

## Leer la salida

```text
ldc   #9    // String jojojo_navidad
```

`ldc` carga una constante. El comentario da el valor real: aquí la clave de un XOR.

```text
aload_0
arraylength
irem        // j % longitud_clave
baload      // key[j % longitud]
ixor        // dato XOR clave
```

- `ixor` = XOR de dos enteros.
- `irem` antes de `ixor` = la clave se repite en ciclo.

Con estas dos instrucciones ya sabes el algoritmo y la clave. Replica el XOR en Python o en CyberChef.

## Sacar las constantes rápido

```bash
javap -c -p Clase.class | grep -o 'String .*'
strings Clase.class | grep -E '.{6,}'
```

## Otras herramientas para `.class` / `.jar`

| Herramienta | Para qué |
|---|---|
| [jd-gui](https://java-decompiler.github.io/) | Pseudo-código Java, con interfaz |
| `CFR` (`cfr.jar`) | Decompilador por línea de comandos |
| `procyon` | Otro decompilador |
| jadx | APK y también `.jar` |

```bash
java -jar cfr.jar Clase.class
```

## Lección

> Si `main()` no usa todo lo que hay en el jar, mira las otras clases. El trabajo suele estar ahí.
