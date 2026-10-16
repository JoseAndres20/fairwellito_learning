# 🧠 fairwellito_learning

**Repositorio público** de aprendizaje en **Ciberseguridad**. Funciona en **Obsidian y GitHub**: enlaces `[texto](./ruta)` + imágenes `![](img/...)` relativas.

---

## 🎯 Propósito

Cuaderno digital, práctico y ordenado:

- 🧪 **CTFs:** writeups (`ctf/`)
- 🧩 **Labs:** máquinas por plataforma (`labs/`)
- 🛠️ **Herramientas:** cheatsheets copy-paste (`tools/`)
- 📝 **Apuntes:** teoría de curso por tema (`notes/`)
- ⚙️ **Scripts:** automatización (`scripts/`)

Finalidad educativa y ética, en entornos autorizados.

> 💡 **Uso:** Obsidian como vault o VSCode. Todas las imágenes usan `img/` + ruta relativa, así se ven en los dos.

---

## ⚠️ Aviso

Repo **público, solo lectura** para visitantes.

- ❌ Sin credenciales, claves ni datos sensibles
- ✅ Contenido educativo y ético
- ✅ Labs en entornos controlados

---

## 📂 Estructura

```
fairwellito_learning/
├── README.md
├── templates/plantilla-nota.md
├── ctf/
│   ├── fluid/ (12) · pwnedcr/ · web/ · forense/ · reversing/ · logs/
├── labs/
│   ├── tryhackme/ · hackthebox/ · burp-suite/ · brunner/ · cylabs/ · hackrocks/
├── tools/
│   ├── scanning/ · exploitation/ · web/ · crypto/
│   ├── forense/ · reversing/ · misc/ · osint/
├── notes/
│   ├── linux/ · sqli/ (class-01→17) · xss/ · csrf/ · curl/ · forense/
└── scripts/web/webrecon.sh
```

Cada carpeta tiene su `README.md` índice. Empieza por `ctf/README.md`, `labs/README.md`, `tools/README.md`, `notes/README.md`.

---

## 🚀 Cómo usar

```bash
git clone https://github.com/JoseAndres20/fairwellito_learning.git
cd fairwellito_learning
code .
```

- Nueva nota: copia `templates/plantilla-nota.md`.
- Nombre: `kebab-case.md` minúsculas, sin espacios/tildes.
- Imagen: guarda en `img/` junto a la nota y referencia `![](img/nombre.png)`.

---

## 🧭 Navegación

| Carpeta | Contenido |
|---|---|
| [`ctf/`](./ctf/README.md) | Writeups CTF |
| [`ctf/fluid/`](./ctf/fluid/README.md) | Fluid Attacks (12) |
| [`ctf/pwnedcr/`](./ctf/pwnedcr/README.md) | PWNEDCR |
| [`ctf/web/`](./ctf/web/README.md) | Web JWT / code review |
| [`labs/`](./labs/README.md) | Labs por plataforma |
| [`labs/tryhackme/`](./labs/tryhackme/README.md) | TryHackMe |
| [`labs/hackthebox/`](./labs/hackthebox/README.md) | HackTheBox |
| [`labs/burp-suite/`](./labs/burp-suite/README.md) | Burp Academy SQLi |
| [`labs/brunner/`](./labs/brunner/README.md) | Brunner OSINT + web |
| [`labs/cylabs/`](./labs/cylabs/README.md) | CyLabs |
| [`labs/hackrocks/`](./labs/hackrocks/README.md) | HackRocks |
| [`tools/`](./tools/README.md) | Cheatsheets |
| [`tools/scanning/`](./tools/scanning/README.md) | nmap, gobuster, nikto, dirsearch, fuzz |
| [`tools/exploitation/`](./tools/exploitation/README.md) | sqli, xss, hydra, john, wpscan, shell |
| [`tools/exploitation/sql/`](./tools/exploitation/sql/README.md) | SQLi consolidado — ver también `notes/sqli/` |
| [`tools/web/`](./tools/web/README.md) | jwt, cookies, flask, burp |
| [`tools/crypto/`](./tools/crypto/README.md) | rot13, a1z26, cripto |
| [`tools/forense/`](./tools/forense/README.md) | exiftool, binwalk, steghide, tesseract |
| [`tools/reversing/`](./tools/reversing/README.md) | gdb, ghidra, strings, zsteg |
| [`tools/misc/`](./tools/misc/README.md) | proxychains, grep, git, bypass |
| [`tools/osint/`](./tools/osint/README.md) | OSINT |
| [`notes/`](./notes/README.md) | Apuntes por tema |
| [`notes/sqli/`](./notes/sqli/README.md) | Curso SQLi class-01→17 |
| [`notes/xss/`](./notes/xss/README.md) | Curso XSS |
| [`notes/linux/`](./notes/linux/README.md) | Linux permisos + find |
| [`scripts/`](./scripts/README.md) | `webrecon.sh` |
| [`templates/`](./templates/plantilla-nota.md) | Plantilla nota nueva |

Dónde buscar qué:

- **SQLi:** `notes/sqli/` (teoría) → `tools/exploitation/sql/` (payloads) → `labs/burp-suite/` (práctica)
- **XSS:** `notes/xss/` → `tools/exploitation/xss/`
- **JWT/cookies:** `tools/web/jwt-tokens.md`, `tools/web/flask-cookies-edit.md`, `ctf/web/web-code-jwt.md`
- **Linux:** `notes/linux/`

---

## 👨‍💻 Autor

**José Andrés Acuña Rodríguez** — _"Bl4ckbash"_  
Estudiante de Ingeniería en TI – UTN Costa Rica

---

## 📜 Licencia

Educativo y personal. Libre para consulta y referencia con fines de aprendizaje.

---

**Última actualización:** Octubre 2026
