# Strings

## 🧵 1. El comando `strings`

### ¿Para qué sirve?

Los archivos binarios (como imágenes, ejecutables, PDFs o audios) están llenos de caracteres extraños que rompen la terminal si intentas abrirlos normalmente. El comando `strings` limpia todo ese ruido y **extrae únicamente las palabras y cadenas de texto legibles** que están escondidas dentro de ese archivo.

#### Dar formato mas legible
```bash
strings domain(nombre del file) | less
strings -el  file 
srrings -eb  file

```


#### Filtrar urls
```bash
strings domain | grep -Eo "([a-zA-Z0-9-]+\.)+[a-zA-Z]{2,}"

```


### Ejemplos de comandos directos para el CTF:

-**Buscar la bandera directamente filtrando el formato:**
```Bash
strings archivo_sospechoso.png | grep -i "flag"

strings archivo.heapsnapshot | grep -oE "picoCTF\{[^}]+\}"
```


**Guardar todo el texto legible en un archivo para leerlo despacio en VS Code:**

```html
strings desafio.bin > texto_limpio.txt
```