# Guia permisos

### Ver los grupos en los que esta el ususario
```bash
id
```
### Para ver si existen diferentes archivos 
```bash
which
```
### Hacer que no muestre errores  el file  devnull es como un basurero
```bash
2>/dev/null

```
### Para ejecutar programas desde la terminal sin que debendan de ella
```bash
 diswon
```

Aquí hay una lista de los permisos más comunes para los archivos:

|   |   |   |
|---|---|---|
|**Valor**|**Valor Numérico**|**Explicación**|
|**-rw——-**|**600**|El propietario puede leer y escribir.|
|**-rw-r–r–**|**644**|El propietario puede leer y escribir, el grupo y otros pueden leer.|
|**-rw-rw-rw-**|**666**|El propietario, el grupo y otros pueden leer y escribir.|
|**-rwx——**|**700**|El propietario puede leer, escribir y ejecutar, el grupo y otros no pueden hacer nada con el archivo.|
|**-rwx–x–x**|**711**|El propietario puede leer, escribir y ejecutar, el grupo y otros pueden ejecutar.|
|**-rwxr-xr-x**|**755**|El propietario puede leer, escribir y ejecutar, el grupo y otros pueden leer y ejecutar.|
|**-rwxrwxrwx**|**777**|EL propietario, el grupo y otros pueden leer, escribir y ejecutar.|

Permisos comunes para directorios:

|   |   |   |
|---|---|---|
|**Valor**|**Valor Numérico**|**Explicación**|
|**drwx——**|**700**|Solo el propietario puede leer y escribir en este directorio.|
|**drwxr-xr-x**|**755**|El propietario, el grupo y otros pueden leer el directorio, pero solo el propietario puede cambiar su contenido.|


|   |   |   |
|---|---|---|
|**Permission**|**Symbolic value**|**Octal value**|
|No hay permiso|---|0|
|Ejecutar|--x|1|
|Escriba|-w-|2|
|Escribir y ejecutar|-wx|3|
|Leer|r--|4|
|Leer y ejecutar|r-x|5|
|Leer y escribir|rw-|6|
|Leer, escribir, ejecutar|rwx|7|