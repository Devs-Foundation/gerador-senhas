> 🌐 [English](README.en.md) · [Português](README.pt.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [中文](README.zh.md)

# Générateur de mots de passe — Dev's Foundation

Un **générateur de mots de passe sécurisé, en un seul fichier**, qui fonctionne 100% dans ton navigateur. Fonctionne **hors ligne** (ouvre le fichier) et **en ligne** (héberge-le n importe où). Sans serveur, sans traçage.

<p align="center"><img src="preview.jpg" alt="Générateur de mots de passe — Dev's Foundation" width="340"></p>

**En ligne:** https://devs-foundation.github.io/password-generator/

## Fonctionnalités

- 🔒 **Aléa cryptographiquement sûr** — utilise `crypto.getRandomValues`, jamais `Math.random`
- Sans biais de modulo (rejection sampling)
- Longueur **8–64** ; minuscules / MAJUSCULES / chiffres / symboles ; option d éviter les ambigus (`I l 1 O 0`)
- Garantit au moins un de chaque type choisi + mélange sécurisé (Fisher–Yates)
- Indicateur de force (bits d entropie) · copie en 1 clic
- **Interface en 6 langues** (EN · PT · ES · FR · DE · ZH)
- **Sans serveur, sans traçage** — tout fonctionne sur ton appareil

## Comment l utiliser

**Hors ligne :** télécharge `index.html` et ouvre-le dans un navigateur. Sans installation, sans internet.

**En ligne :** c est un unique fichier statique — dépose-le sur n importe quel hébergeur, ça marche.

## Licence

**Domaine public** ([The Unlicense](LICENSE)) — libre d usage, d adaptation et de réutilisation.

---

Réalisé par l équipe **Dev's Foundation** · https://devs.foundation
