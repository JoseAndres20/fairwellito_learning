# Gobuster basic

## Comando básico (búsqueda de directorios)
```python 
gobuster dir -u http://10.129.164.169:8443/login/ -w /usr/share/wordlists/dirb/common.txt -t 50 -o gobuster_dir.txt


gobuster dir -u https://dumb-factor-authentication-2db2a35c2312f289-global.challs.brunnerne.xyz -w /usr/share/wordlists/dirb/common.txt -x .txt,.php,.docx,.zip

.DS_Store   //De algo de destock
.htaccess   //De apache
sitemap.xml


gobuster dir -u http://10.129.164.169:8443 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 50 -x php,txt,json,html --exclude-length 0

```

```bash
gobuster dir -u http://10.129.164.169:8443/login/
 -w /usr/share/wordlists/dirb/common.txt -t 50 -o gobuster_dir.txt --exclude-length 75002

```
## Command Fuzzin ruta

```bash
gobuster dir \
  -u  http://bicho.dl/wp-content/ \
  -w /usr/share/dirbuster/wordlists/directory-list-2.3-medium.txt \
  -t 20 \
  --add-slash \
  -b 403,404 \
  -x .php,.html,.txt \
  -o gobuster_wpcontent.out
```

```html
Desglose de los parámetros

gobuster dir → modo directory/file brute-force.

-u http://bicho.dl/wp-content/ → URL objetivo base donde se prueba cada entrada de la lista.

-w /usr/share/seclists/.../directory-list-2.3-medium.txt → wordlist que contiene nombres posibles de directorios/archivos.

-t 20 → usa 20 hilos (más rápido pero más carga en el servidor).

-add-slash (normalmente --add-slash) → añade una barra final a las entradas cuando prueba, lo ayuda a detectar directorios (vs archivos).

-b 403,404 → ignora/excluye resultados cuyo código HTTP sea 403 o 404 (para no mostrar ruido).

-x .php,.html,.txt → prueba las entradas con esas extensiones además del nombre puro (ej. admin.php, index.html, readme.txt).

```


```bash
gobuster dir -u http://amiable-citadel.picoctf.net:63333/ -w /usr/share/dirbuster/wordlists/directory-list-2.3-medium.txt -t 20 -x .log,.txt,.env,.bak,.old,.backup,.sql,.conf,.zip,.tar.gz -b 403,404 -o gobuster_files.out
```


```bash
dirsearch -u http://23.21.237.126

```


```bash
gobuster dir -u http://amiable-citadel.picoctf.net:63333/ -w /usr/share/wordlists/dirb/common.txt

//mas por encima

gobuster dir -u http://amiable-citadel.picoctf.net:63333/ -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
```