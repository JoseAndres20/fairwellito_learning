# 🧠 fairwellito_learning

**Repositorio público** de aprendizaje en **Ciberseguridad**. Funciona en **Obsidian y GitHub**: enlaces `[texto](./ruta)` + imágenes `![](img/...)` relativas.

---

## 🔎 Búsqueda rápida

| Si buscas... | Ve a |
|---|---|
| Teoría y pasos de SQLi | [`notes/sqli/`](./notes/sqli/README.md) (class-01 → 17) |
| Payloads SQLi listos | [`tools/exploitation/sql/`](./tools/exploitation/sql/README.md) |
| XSS: payloads por contexto | [`notes/xss/`](./notes/xss/README.md) → [`tools/exploitation/xss/`](./tools/exploitation/xss/README.md) |
| JWT, cookies, Jinja, Burp | [`tools/web/`](./tools/web/README.md) |
| Comandos de Linux | [`notes/linux/`](./notes/linux/README.md) |
| Escanear una máquina | [`tools/scanning/`](./tools/scanning/README.md) |
| Imagen, audio, QR, ZIP | [`tools/forense/`](./tools/forense/README.md) |
| Un `.pcap` o un volcado de memoria | [`tools/forense/wireshark/`](./tools/forense/wireshark/wireshark-tshark.md) · [`tools/forense/volatility/`](./tools/forense/volatility/volatility.md) |
| Decodificar Base64, Base32, XOR, hex | [`tools/misc/cyberchef/`](./tools/misc/cyberchef/cyberchef.md) |
| Un `.jar` o bytecode Java | [`tools/reversing/javap/`](./tools/reversing/javap/javap.md) |
| Serie navideña "Los Traviesos" | [`ctf/tropical-adviento/`](./ctf/tropical-adviento/README.md) |
| Un writeup de CTF | [`ctf/`](./ctf/README.md) |
| Una máquina o lab | [`labs/`](./labs/README.md) |

---

## 🎯 Propósito

Cuaderno digital, práctico y ordenado:

- 🧪 **CTFs:** writeups (`ctf/`)
- 🧩 **Labs:** máquinas por plataforma (`labs/`)
- 🛠️ **Herramientas:** cheatsheets copy-paste (`tools/`)
- 📝 **Apuntes:** teoría de curso por tema (`notes/`)
- ⚙️ **Scripts:** automatización (`scripts/`)

Finalidad educativa y ética, en entornos autorizados.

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
│   ├── fluid/ · pwnedcr/ · web/ · forense/ · reversing/ · logs/
│   ├── tropical-adviento/  (serie navideña, 9 retos)
├── labs/
│   ├── tryhackme/ · hackthebox/ · burp-suite/ · brunner/ · cylabs/ · hackrocks/
├── tools/
│   ├── scanning/ · exploitation/ · web/ · crypto/
│   ├── forense/ · reversing/ · misc/ · osint/
├── notes/
│   ├── linux/ · sqli/ (class-01→17) · xss/ · csrf/ · curl/
│   ├── forense/ · reversing/ · cloud/
└── scripts/web/webrecon.sh
```

Cada carpeta tiene su `README.md` índice. Los índices llevan una tabla con **archivo + descripción** corta.

---

## 🚀 Cómo usar

```bash
git clone https://github.com/JoseAndres20/fairwellito_learning.git
cd fairwellito_learning
code .
```

- Nueva nota: copia `templates/plantilla-nota.md`.
- Nombre: `kebab-case.md` en minúsculas, sin espacios ni tildes.
- Imagen: guárdala en `img/` junto a la nota y referencia `![](img/nombre.png)`.

---

## 🧭 Navegación

| Carpeta | Contenido |
|---|---|
| [`ctf/`](./ctf/README.md) | Writeups CTF |
| [`ctf/fluid/`](./ctf/fluid/README.md) | Fluid Attacks (12) |
| [`ctf/pwnedcr/`](./ctf/pwnedcr/README.md) | PWNEDCR |
| [`ctf/tropical-adviento/`](./ctf/tropical-adviento/README.md) | Serie navideña (9) |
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
| [`tools/web/`](./tools/web/README.md) | jwt, cookies, jinja, burp |
| [`tools/crypto/`](./tools/crypto/README.md) | rot13, a1z26, cripto |
| [`tools/forense/`](./tools/forense/README.md) | exiftool, binwalk, steghide, tesseract, wireshark, xortool, photorec, volatility |
| [`tools/reversing/`](./tools/reversing/README.md) | gdb, ghidra, strings, zsteg |
| [`tools/misc/`](./tools/misc/README.md) | proxychains, grep, git, bypass |
| [`tools/osint/`](./tools/osint/README.md) | OSINT |
| [`notes/`](./notes/README.md) | Apuntes por tema |
| [`notes/sqli/`](./notes/sqli/README.md) | Curso SQLi class-01→17 |
| [`notes/xss/`](./notes/xss/README.md) | Curso XSS |
| [`notes/linux/`](./notes/linux/README.md) | Linux: comandos, permisos, find |
| [`notes/cloud/`](./notes/cloud/README.md) | AWS básico |
| [`notes/reversing/`](./notes/reversing/README.md) | Reversing: UPX y strings |
| [`scripts/`](./scripts/README.md) | `webrecon.sh` |
| [`templates/`](./templates/plantilla-nota.md) | Plantilla de nota nueva |

---

## 👨‍💻 Autor

**José Andrés Acuña Rodríguez** — _"Bl4ckbash"_
Estudiante de Ingeniería en TI – UTN Costa Rica

---

## 📜 Licencia

Educativo y personal. Libre para consulta y referencia con fines de aprendizaje.

---

**Última actualización:** Diciembre 2026
