# Plantilla — Nota / Cheatsheet

Copia este archivo al crear una nota nueva. Funciona en **Obsidian y GitHub**.

```markdown
---
title: "titulo-corto"
tags: [ctf, web, sqli]
plataforma: fluid / tryhackme / hackthebox / burp-academy
estado: borrador / listo
---

# Título claro

## Objetivo

Qué quieres lograr en 1-2 líneas.

## Pasos

1. Reconocimiento: ...
2. Explotación: ...
3. Evidencia: `![descripcion](img/nombre.png)`

## Comandos

```bash
# ejemplo
nmap -sV -sC 10.10.10.10
```

## Flag / Lección

- Flag: `FLAG{...}` (solo si es público / CTF)
- Qué aprendiste.

## Referencias

- [Nombre](https://url)
```

## Reglas del repo

- Nombre de archivo: `kebab-case.md` minúsculas, sin espacios ni tildes.
- Imágenes: `img/nombre-descriptivo.png` + referencia `![](img/nombre.png)`. Nada de `![[Pasted image]]`.
- Código siempre con lenguaje: `bash`, `python`, `php`, `js`, `html`, `sql`.
- Un tema = una carpeta. Si es SQLi, enlaza a `notes/sqli/` y `tools/exploitation/sql/`.
