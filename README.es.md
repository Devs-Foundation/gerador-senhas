> 🌐 [English](README.en.md) · [Português](README.pt.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [中文](README.zh.md)

# Generador de Contraseñas — Dev's Foundation

Un **generador de contraseñas seguro, de un solo archivo**, que funciona 100% en tu navegador. Funciona **sin conexión** (solo abre el archivo) y **en línea** (alójalo donde quieras). Sin servidor, sin seguimiento.

<p align="center"><img src="preview.jpg" alt="Generador de Contraseñas — Dev's Foundation" width="340"></p>

**En vivo:** https://devs-foundation.github.io/password-generator/

## Características

- 🔒 **Aleatoriedad criptográficamente segura** — usa `crypto.getRandomValues`, nunca `Math.random`
- Sin sesgo de módulo (rejection sampling)
- Longitud **8–64**; minúsculas / MAYÚSCULAS / números / símbolos; opción de evitar ambiguos (`I l 1 O 0`)
- Garantiza al menos uno de cada tipo elegido + barajado seguro (Fisher–Yates)
- Medidor de fuerza (bits de entropía) · copiar con 1 clic
- **Interfaz en 6 idiomas** (EN · PT · ES · FR · DE · ZH)
- **Sin servidor, sin seguimiento** — todo funciona en tu dispositivo

## Cómo usar

**Sin conexión:** descarga `index.html` y ábrelo en cualquier navegador. Sin instalación, sin internet.

**En línea:** es un único archivo estático — súbelo a cualquier host y ya funciona.

## Licencia

**Dominio Público** ([The Unlicense](LICENSE)) — libre para usar, adaptar y ampliar.

---

Hecho por el equipo **Dev's Foundation** · https://devs.foundation
