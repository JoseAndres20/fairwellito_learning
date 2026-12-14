---
title: "Linux - comandos esenciales"
tags: [linux, comandos, diagnostico]
estado: listo
---

# Linux — comandos esenciales

Chuleta de comandos por tarea. Si buscas permisos y find, mira `guia-permisos.md` y `comandos-find-flag.md`.

## Diagnóstico de rendimiento

| Comando | Función |
|---|---|
| `top` | Ver procesos, CPU y RAM. |
| `htop` | Igual que `top`, interactivo. |
| `free -h` | Ver RAM y swap. |
| `df -h` | Ver espacio en discos. |
| `df -i` | Ver inodos libres. |
| `du -sh /var/log` | Ver tamaño de una carpeta. |
| `uptime` | Tiempo encendido y carga. |
| `ps aux` | Listar procesos. |
| `vmstat 1` | Estadísticas de memoria y CPU. |
| `iostat -xz 1` | Rendimiento de discos (si está instalado). |
| `lsblk` | Listar discos y particiones. |

## Servicios y registros

| Comando | Función |
|---|---|
| `systemctl status nginx` | Ver estado del servicio. |
| `systemctl start nginx` | Iniciar servicio. |
| `systemctl stop nginx` | Detener servicio. |
| `systemctl restart nginx` | Reiniciar servicio. |
| `systemctl enable nginx` | Arrancar al inicio. |
| `systemctl --failed` | Ver servicios fallidos. |
| `journalctl -u nginx` | Ver registros del servicio. |
| `journalctl -u nginx -n 50` | Últimos 50 registros. |
| `journalctl -p err -b` | Errores desde el último arranque. |
| `tail -f archivo.log` | Ver un log en vivo. |
| `dmesg` | Mensajes del kernel. |

## Red y conectividad

| Comando | Función |
|---|---|
| `ip a` | Ver IPs e interfaces. |
| `ip r` | Ver tabla de rutas. |
| `ping 8.8.8.8` | Probar conectividad. |
| `ping google.com` | Probar DNS + conectividad. |
| `ss -tulnp` | Ver puertos escuchando. |
| `dig google.com` | Consultar DNS. |
| `nslookup google.com` | Consultar DNS. |
| `curl -I https://example.com` | Ver cabeceras HTTP. |
| `curl -v https://example.com` | Depurar HTTP/TLS. |
| `traceroute google.com` | Ver la ruta hasta el destino. |
| `hostname -I` | Ver las IPs del equipo. |

## Archivos, permisos y usuario

| Comando | Función |
|---|---|
| `ls -la` | Listar archivos con permisos. |
| `chmod 644 archivo` | Cambiar permisos. |
| `chown usuario:grupo archivo` | Cambiar dueño y grupo. |
| `grep "error" archivo.log` | Buscar texto. |
| `find /var/log -type f` | Buscar archivos. |
| `sudo -l` | Ver qué puedes ejecutar como root. |
| `whoami` | Ver el usuario actual. |
| `id` | Ver identidad y grupos. |

## Permisos en números

Lectura = 4, escritura = 2, ejecución = 1.

| Permiso | Resultado |
|---|---|
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `600` | `rw-------` |
| `777` | `rwxrwxrwx` (casi siempre inseguro) |
