## Write-up: `empaquetado`

**Categoría:** Reversing  
**Flag:** `TH{los_programas_tambien_se_comprimen_91}`

### 1. Reconocimiento

```
file empaquetado
```

Resultado: ELF 64-bit, estático, _no section header_. Eso ya es raro.

```
strings empaquetado | head
```

Aparece `UPX!`, así que el binario está empaquetado con UPX. Por eso `strings` no mostraba nada útil, y los números que salían (`123456789`, `2727`, `21309`) eran basura.

### 2. Desempaquetar

```
upx -d empaquetado
```

El tamaño pasa de 160912 a 357786 bytes. Ahora el binario está completo y conserva los símbolos.

### 3. Buscar funciones interesantes

```
nm empaquetado | grep -i -E 'codigo|flag'
```

```
0000000001013640 T verificar_codigo
0000000001013670 T mostrar_flag
0000000001047a80 d flag_cifrada
```

Con esto se ve la estructura: `main` pide un código, `verificar_codigo` lo valida y, si es correcto, `mostrar_flag` descifra `flag_cifrada` y la imprime.

### 4. Analizar `verificar_codigo`

```
objdump -d -M intel empaquetado | grep -A12 '<verificar_codigo>:'
```

Las instrucciones clave:

```
imul rax, [rbp-8], 0x7
add  rax, 0x539
movabs rcx, 0x89621231f0843af1
cmp  rax, rcx
```

Es decir:

`código × 7 + 0x539 == 0x89621231f0843af1` (aritmética de 64 bits)

### 5. Despejar el código

Se multiplica por el inverso de 7 módulo 2⁶⁴:

python

```python
M = 1 << 64
t = 0x89621231f0843af1
codigo = ((t - 0x539) * pow(7, -1, M)) % M
print(codigo)   # 1414213562373095048
```

### 6. Obtener la flag

```
./empaquetado
Introduce el código de acceso: 1414213562373095048
Acceso concedido: TH{los_programas_tambien_se_comprimen_91}
```

### Extra: cómo funciona `mostrar_flag`

La flag se guarda cifrada con XOR. La clave son los 8 bytes del código, repetidos: `clave[i] = (código >> ((i & 7) * 8)) & 0xff`. Por eso solo sale la flag correcta con el código correcto.

### Resumen

UPX escondía el contenido → `upx -d` → `nm` mostró las funciones → `objdump` mostró la ecuación → se despejó el código → se ejecutó el binario con él.