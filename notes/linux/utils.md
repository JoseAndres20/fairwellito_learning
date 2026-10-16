# Utils — buscar y filtrar en Linux para CTF

Comandos copy-paste para buscar flags, archivos y texto en varias carpetas, sin perderse en `/proc` ni en errores de permiso.

## 1. Buscar archivos por nombre (varias carpetas)

```bash
# Básico: flag en todo el sistema (sin errores)
find / -name "*flag*" 2>/dev/null

# Insensible a mayúsculas
find / -iname "*flag*" 2>/dev/null

# En varias carpetas a la vez
find /home /tmp /var/www /opt -name "*flag*" 2>/dev/null

# Por tipo: f=archivo, d=carpeta, l=symlink
find / -type f -name "*.txt" 2>/dev/null
find /var/www -type f -name "*.php" 2>/dev/null

# Por tamaño / fecha (útil si el reto dice "archivo creado hoy")
find /tmp -type f -size -100k 2>/dev/null
find /home -type f -mtime -1 2>/dev/null   # modificado últimas 24h
find / -type f -mmin -60 2>/dev/null       # últimos 60 min

# Por permisos (SUID, escribibles → privesc)
find / -perm -4000 -type f 2>/dev/null     # SUID
find / -writable -type f 2>/dev/null | head -20

# Excluir carpetas ruidosas
find / -path /proc -prune -o -path /sys -prune -o -type f -name "*flag*" -print 2>/dev/null
```

> Para webshell / RCE por URL:
> `?cmd=find+/+-name+*flag*+2>/dev/null`

## 2. Buscar texto dentro de archivos (`grep -R`)

```bash
# Recursivo en carpeta actual, con número de línea, sin importar mayúsculas
grep -Rin "flag" . 2>/dev/null

# En varias carpetas
grep -Rin "flag" /home /tmp /var/www 2>/dev/null

# Solo extensiones concretas
grep -Rin --include="*.php" --include="*.js" "password" /var/www 2>/dev/null

# Excluir carpetas / archivos
grep -Rin --exclude-dir=".git" --exclude-dir="node_modules" "api_key" . 2>/dev/null

# Regex típicas de CTF
grep -RhoE "FLAG\{[^}]+\}" . 2>/dev/null | sort -u
grep -RhoE "picoCTF\{[^}]+\}" . 2>/dev/null | sort -u
grep -RhoE "THM\{[^}]+\}" . 2>/dev/null | sort -u

# Palabras sospechosas en código / config
grep -RinE "password|passwd|secret|token|api[_-]?key|flag|todo|fixme" . 2>/dev/null

# Solo nombres de archivos que contienen algo (-l), o solo el match (-o)
grep -Rl "eval(" /var/www 2>/dev/null
grep -Rho "flag[a-z0-9_]*" . 2>/dev/null | sort -u

# Invertir: líneas que NO contienen algo
grep -Rv "^\s*#" config.php | grep -v "^\s*$"
```

## 3. Combinar `find + grep` (lo más potente)

```bash
# Buscar texto solo en archivos .php/.txt encontrados por find
find /var/www -type f \( -name "*.php" -o -name "*.txt" \) -exec grep -l "flag" {} \; 2>/dev/null

# Más rápido con xargs (respeta espacios en nombres)
find . -type f -name "*.js" -print0 2>/dev/null | xargs -0 grep -in "secret"

# Ver + filtrar: archivos modificados hoy con "pass" dentro
find /home -type f -mtime -1 2>/dev/null | xargs grep -l "pass" 2>/dev/null
```

## 4. Filtrar y ordenar resultados

```bash
# Quitar duplicados y ordenar
grep -Rh "flag" . 2>/dev/null | sort -u

# Contar ocurrencias
grep -R "flag" . 2>/dev/null | cut -d: -f1 | sort | uniq -c | sort -nr

# Quedarse con columna 1 (archivo) o 2 (línea)
grep -Rn "password" . 2>/dev/null | cut -d: -f1 | sort -u
grep -Rn "password" . 2>/dev/null | cut -d: -f2 | sort -un

# Top 20 archivos más grandes (dónde puede estar el dump)
find . -type f -exec du -h {} \; 2>/dev/null | sort -rh | head -20

# Limpiar salida: sin líneas vacías ni comentarios
grep -R "db_" . 2>/dev/null | grep -v "^\s*#" | grep -v "^\s*$" | head -30
```

## 5. `sort` — ordenar y quitar duplicados

```bash
# Alfabético / numérico / reverso
sort archivo.txt
sort -n numeros.txt        # orden numérico (puertos, tamaños)
sort -nr numeros.txt       # numérico reverso (top primero)
sort -u lista.txt          # ordena + quita duplicados
sort -R lista.txt | head   # orden aleatorio (muestreo)

# CTF: flags únicas encontradas en varios archivos
grep -RhoE "FLAG\{[^}]+\}" . 2>/dev/null | sort -u

# CTF: top archivos con más menciones a "password"
grep -R "password" . 2>/dev/null | cut -d: -f1 | sort | uniq -c | sort -nr | head

# Ordenar por columna (ej: salida de du -h ya vista, o ps aux por MEM)
du -sh /tmp/* 2>/dev/null | sort -rh | head
ps aux --sort=-%mem | head -15
```

## 6. `head` y `tail` — ver principio / final sin abrir todo

```bash
head archivo.txt            # primeras 10 líneas
head -20 archivo.txt        # primeras 20
tail archivo.txt            # últimas 10 líneas
tail -50 /var/log/auth.log  # últimas 50

# Seguir un log en vivo (muy usado en CTF al explotar)
tail -f /var/log/apache2/access.log
tail -f /var/log/auth.log | grep -i "failed\|accepted"

# Combinado con pipes: previsualizar sin saturar la terminal
find / -type f -name "*.txt" 2>/dev/null | head -20
grep -Rin "secret" /var/www 2>/dev/null | head -30
grep -Rin "secret" /var/www 2>/dev/null | tail -30   # ver el final

# Todo menos las primeras N (ej: saltar cabecera CSV)
tail -n +2 reporte.csv      # desde la línea 2
```

## 7. `awk` — cortar columnas y filtrar

```bash
# Sintaxis: awk -F'delimitador' '{ print $columna }'
# $1=col1, $2=col2, $0=línea completa, NF=última columna

# Quedarse con el nombre de archivo de un grep -Rn (formato archivo:línea:texto)
grep -Rn "password" . 2>/dev/null | awk -F: '{ print $1 }' | sort -u

# Quedarse con IP + URL de un access.log (formato: IP - - [...] "GET /ruta ...")
awk '{ print $1, $7 }' /var/log/apache2/access.log | sort | uniq -c | sort -nr | head

# Filtrar por condición: solo líneas con "404" o "500"
awk '$9 == 404' /var/log/apache2/access.log | head
awk '$9 >= 400' /var/log/apache2/access.log | head

# Sumar / contar: total de bytes (columna 10 del access.log)
awk '{ suma += $10 } END { print suma }' /var/log/apache2/access.log

# CTF: extraer solo el valor de FLAG{...} de líneas ruidosas
grep -Rh "FLAG" . 2>/dev/null | awk -F'[{|}]' '{ print $2 }' | sort -u

# Cambiar delimitador (CSV con ; o :)
awk -F';' '{ print $1, $3 }' datos.csv | head
awk -F: '$3 == 0 { print $1 }' /etc/passwd   # usuarios con UID 0 (= root)
```

## 8. Binarios y archivos raros (reversing / forense)

```bash
# Strings + grep en binario
strings ./binario | grep -i "flag"
strings -n 8 ./ret | grep -E "pass|flag|/bin/sh"

# Qué tipo es realmente
file ./sospechoso
file /tmp/*

# Buscar QR / texto en imágenes (si tienes tools instaladas)
# ver ../..//tools/forense/README.md
zbarimg imagen.png 2>/dev/null
tesseract imagen.png stdout 2>/dev/null | grep -i flag
exiftool imagen.jpg | grep -i "comment\|flag"
```

## 9. Recetas CTF (copy-paste)

```bash
# 1) ¿Dónde hay flags?
find / -type f \( -iname "*flag*" -o -iname "*proof*" \) 2>/dev/null
grep -RhoE "(FLAG|flag)\{[^}]+\}" /home /tmp /var/www 2>/dev/null | sort -u

# 2) Web: ¿dónde están las configs con credenciales?
grep -Rin --include="*.php" --include="*.env" --include="*.config" -E "user|pass|db_|mysql" /var/www 2>/dev/null | head -40

# 3) Privesc rápido: SUID + sudo + cron
find / -perm -4000 -type f 2>/dev/null
sudo -l
cat /etc/crontab; ls -la /etc/cron* 2>/dev/null

# 4) Todo lo "interesante" modificado en la última hora
find /home /tmp /opt -type f -mmin -60 2>/dev/null
```

## Referencias

- [comandos-find-flag.md](./comandos-find-flag.md) — versión mínima solo `find`
- [guia-permisos.md](./guia-permisos.md) — permisos `755/644`, `id`, `2>/dev/null`
- [`tools/misc/grep/`](../../tools/misc/grep/README.md) — cheatsheet `grep`
