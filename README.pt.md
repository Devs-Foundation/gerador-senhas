> 🌐 [English](README.en.md) · **Português** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [中文](README.zh.md)

# Gerador de Senhas — Dev's Foundation

Um **gerador de senhas seguro, num único ficheiro**, que corre 100% no teu browser. Funciona **offline** (basta abrir o ficheiro) e **online** (aloja em qualquer lado). Sem servidor, sem tracking.

<p align="center"><img src="preview.jpg" alt="Gerador de Senhas — Dev's Foundation" width="340"></p>

**Ao vivo:** https://devs-foundation.github.io/password-generator/

## Funcionalidades

- 🔒 **Aleatoriedade criptograficamente segura** — usa `crypto.getRandomValues`, nunca `Math.random`
- Sem viés de módulo (rejection sampling)
- Tamanho **8–64**; minúsculas / MAIÚSCULAS / números / símbolos; opção de evitar ambíguos (`I l 1 O 0`)
- Garante pelo menos um de cada tipo escolhido + baralhamento seguro (Fisher–Yates)
- Medidor de força (bits de entropia) · cópia com 1 clique
- **Interface em 6 línguas** (EN · PT · ES · FR · DE · ZH)
- **Zero servidor, zero tracking** — corre tudo no teu dispositivo

## Como usar

**Offline:** descarrega o `index.html` e abre-o em qualquer browser. Sem instalação, sem internet.

**Online:** é um único ficheiro estático — mete-o em qualquer alojamento e funciona.

## Licença

**Domínio Público** ([The Unlicense](LICENSE)) — livre para usar, adaptar e construir a partir dele.

---

Feito pela equipa **Dev's Foundation** · https://devs.foundation
