> 🌐 [English](README.en.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [中文](README.zh.md)

# Passwort-Generator — Dev's Foundation

Ein **sicherer Passwort-Generator in einer einzigen Datei**, der zu 100% in deinem Browser läuft. Funktioniert **offline** (Datei öffnen) und **online** (überall hosten). Kein Server, kein Tracking.

<p align="center"><img src="preview.jpg" alt="Passwort-Generator — Dev's Foundation" width="340"></p>

**Live:** https://devs-foundation.github.io/password-generator/

## Funktionen

- 🔒 **Kryptografisch sichere Zufälligkeit** — nutzt `crypto.getRandomValues`, nie `Math.random`
- Kein Modulo-Bias (Rejection Sampling)
- Länge **8–64**; Klein- / GROSSBUCHSTABEN / Ziffern / Symbole; Option, mehrdeutige zu vermeiden (`I l 1 O 0`)
- Garantiert mindestens eines jedes gewählten Typs + sicheres Mischen (Fisher–Yates)
- Stärkeanzeige (Bit Entropie) · Kopieren mit 1 Klick
- **Oberfläche in 6 Sprachen** (EN · PT · ES · FR · DE · ZH)
- **Kein Server, kein Tracking** — alles läuft auf deinem Gerät

## Verwendung

**Offline:** lade `index.html` herunter und öffne sie in einem Browser. Keine Installation, kein Internet nötig.

**Online:** es ist eine einzige statische Datei — auf einen beliebigen Host legen, fertig.

## Lizenz

**Gemeinfrei** ([The Unlicense](LICENSE)) — frei zu nutzen, anzupassen und darauf aufzubauen.

---

Erstellt vom **Dev's Foundation**-Team · https://devs.foundation
