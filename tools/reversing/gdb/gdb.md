# Gdb

## Writeup: Secure Password Database - picoCTF

### Descripción del Reto

> _"I made a new password authentication program that even shows you the password you entered saved in the database!"_
> 
> - Categoría: Reverse Engineering | Dificultad: Medium | 200 pts

---

### Herramientas Utilizadas

|Herramienta|Propósito|
|---|---|
|**Ghidra**|Decompilar el binario para leer el código fuente|
|**GDB**|Debugger para inspeccionar registros en tiempo de ejecución|
|**netcat (nc)**|Conectarse al servidor del reto|
|**Python**|Convertir bytes a caracteres ASCII|

---

### ¿Qué es GDB?

**GDB (GNU Debugger)** es una herramienta que permite ejecutar un programa y "pausarlo" en puntos específicos para inspeccionar su estado interno.

#### Comandos clave usados en este reto:

### Cómo verlo tú mismo

```bash
#Desamblarfunciones
gdb ./vuln

info functions

(gdb) disassemble main
```

Las primeras 3 líneas siempre son esas. De ahí sacas:

```bash
push %rbp      → +8 bytes al offset
sub $0xN,%rsp  → N = tamaño del buffer (convertir hex a decimal)
offset = N + 8
```


### En la terminal directo
```zsh
printf "%d\n" 0x20
# resultado: 32
```
### En Python
```zsh
python3 -c "print(0x20)"
# resultado: 32
```

```bash
(gdb) print 0x20
# resultado: 32

run <<< $(python3 -c "from pwn import *; print(cyclic(200).decode())")

info reg rbp

rbp = result   ← "maaa"

#EN la terminal
python3 -c "from pwn import *; print(cyclic_find(result))"

# resultado: 32 → buf = 32 bytes, offset = 32+8 = 40




```

```bash
gdb ./system.out          # Cargar el binario en GDB

break hash                # Poner un breakpoint en la función "hash"
                          # El programa se PAUSA aquí automáticamente

run                       # Ejecutar el programa




finish                    # Ejecutar hasta que la función actual termine
                          # y regresar a la función que la llamó

info reg                  # Ver todos los registros del CPU en ese momento
                          # RAX contiene el VALOR DE RETORNO de la función
```

#### ¿Qué es un Breakpoint?

Es como un semáforo en rojo puesto en una línea de código. Cuando el programa llega ahí, se detiene y podemos inspeccionar memoria, variables y registros.

---

### Análisis del Binario (Ghidra)

Al decompilar con Ghidra encontramos la función `main` del challenge **Secure Password Database**:

```bash
// El programa:
// 1. Pide una contraseña
// 2. Pide cuántos bytes tiene
// 3. Llama a hash(password, length) 
// 4. Muestra el hash
// 5. Pide que ingreses el hash para autenticarte
```

El hash mostrado siempre contenía estos bytes misteriosos:

```
105 85 98 104 56 49 33 106 42 104 110 33 -86
```

---

### Proceso de Solución

#### Paso 1 — Observar el comportamiento

Con cualquier input y longitud 90, el hash siempre mostraba los **mismos bytes al final**:

```
... 105 85 98 104 56 49 33 106 42 104 110 33 -86 ...
```

Esto indicaba que esos bytes eran **constantes en memoria** (la contraseña real almacenada).

#### Paso 2 — Convertir bytes a texto (Python)


https://www.duplichecker.com/ascii-to-text.php

```python
raw = [105, 85, 98, 104, 56, 49, 33, 106, 42, 104, 110, 33, 170]
# -86 en signed = 170 en unsigned
print(''.join(chr(b) for b in raw))
# Output: iUbh81!j*hn!ª
```

#### Paso 3 — Encontrar el hash real con GDB

```bash
gdb ./system.out
(gdb) break hash        # Pausar cuando se ejecute la función hash
(gdb) run               # Correr el programa
# [ingresar contraseña: 12, longitud: 90]
(gdb) finish            # Dejar que hash() termine
(gdb) info reg          # Ver registros — RAX tiene el valor de retorno
```

Output clave:

```
rax  0xd3770d6251b31be2  -3209081493549540382
```

El registro **RAX** contiene el valor de retorno de `hash()` — que es exactamente el número que el programa pide para autenticarte.

#### Paso 4 — Autenticarse con el hash real

bash

```bash
nc candy-mountain.picoctf.net 59463

Please set a password for your account: 12
How many bytes in length is your password? 90
[muestra el hash en bytes...]
Enter your hash to access your account!
-3209081493549540382        # ← valor de RAX obtenido con GDB
```

#### Resultado

```
picoCTF{d0nt_trust_us3rs}
```

---

### ¿Por qué funcionó?

El programa calculaba un hash del input del usuario y lo comparaba con la contraseña almacenada. El error de diseño fue que:

1. **Mostraba el hash en pantalla** (filtraba información)
2. El **valor de retorno de `hash()`** quedaba expuesto en el registro `RAX`, accesible con GDB
3. Con ese valor podíamos **pasar la autenticación** directamente sin conocer la contraseña original

> **Lección:** Nunca mostrar hashes o valores criptográficos al usuario. Un debugger puede capturar cualquier valor en memoria o registros del CPU.

---

### Flag

```
picoCTF{d0nt_trust_us3rs}
```