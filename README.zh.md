> 🌐 [English](README.en.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **中文**

# 密码生成器 — Dev's Foundation

一个**安全的单文件密码生成器**，100% 在你的浏览器中运行。可**离线**使用（直接打开文件）也可**在线**使用（部署到任何地方）。无服务器，无追踪。

<p align="center"><img src="preview.jpg" alt="密码生成器 — Dev's Foundation" width="340"></p>

**在线:** https://devs-foundation.github.io/password-generator/

## 功能

- 🔒 **加密级安全随机** — 使用 `crypto.getRandomValues`，绝不使用 `Math.random`
- 无取模偏差（拒绝采样）
- 长度 **8–64**；小写 / 大写 / 数字 / 符号；可选避免易混字符（`I l 1 O 0`）
- 保证每种所选类型至少一个 + 安全洗牌（Fisher–Yates）
- 强度指示（熵位）· 一键复制
- **6 种语言界面**（EN · PT · ES · FR · DE · ZH）
- **无服务器，无追踪** —— 一切都在你的设备上运行

## 如何使用

**离线：** 下载 `index.html` 并在任意浏览器中打开。无需安装，无需联网。

**在线：** 它是单个静态文件 —— 放到任意主机上即可运行。

## 许可证

**公有领域**（[The Unlicense](LICENSE)）—— 可自由使用、修改与再创作。

---

由 **Dev's Foundation** 团队打造 · https://devs.foundation
