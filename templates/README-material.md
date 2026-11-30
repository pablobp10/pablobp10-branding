# README Template — Material Design Style (Dark/Light aware)

GitHub renders Markdown; to achieve a "Material" look we use badges (shields.io), tables with borders, emojis as icons and separators. Shields.io supports `?style=for-the-badge` and colors. For dark/light, GitHub adapts some elements; use badges with `logoColor` and neutral backgrounds.

---

## Template (copy and adapt)

```markdown
<div align="center">

# {{PROJECT_NAME}}

![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Version](https://img.shields.io/badge/version-1.0.0-informational?style=for-the-badge)

**{{PROJECT_TAGLINE}}**

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/{{GITHUB_USER}})
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)]({{KOFI_URL}})
[![Open Collective](https://img.shields.io/badge/Open%20Collective-Support-7fadf2?style=for-the-badge&logo=opencollective&logoColor=white)]({{OC_URL}})

</div>

---

## 📋 Table of contents

- [About the project](#about-the-project)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

---

## 🎯 About the project

{{DESCRIPTION}}

---

## ✨ Features

| Feature | Description |
|---|---|
| 🚀 **Fast** | Brief description |
| 🔒 **Secure** | Brief description |
| 🎨 **Customizable** | Brief description |
| 📦 **Modular** | Brief description |

---

## 📥 Installation

```bash
# Example
git clone https://github.com/{{PROJECT_REPO}}.git
cd {{PROJECT_NAME}}
```

---

## 🚀 Usage

```bash
# Usage example
{{PROJECT_NAME}} --help
```

---

## 🗺️ Roadmap

- [x] Initial feature
- [ ] Next feature
- [ ] Future improvement

---

## 🤝 Contributing

Contributions are welcome. Please open an issue or PR.

---

## 📄 License

Distributed under **MIT** license. See `LICENSE` for more information.

---

## 💖 Support

<!-- Paste templates/support-section.md here -->

---

<div align="center">

**{{PROJECT_NAME}}** — Made with ❤️

[![Stars](https://img.shields.io/github/stars/{{PROJECT_REPO}}?style=social)](https://github.com/{{PROJECT_REPO}}/stargazers)
[![Forks](https://img.shields.io/github/forks/{{PROJECT_REPO}}?style=social)](https://github.com/{{PROJECT_REPO}}/network/members)
[![Issues](https://img.shields.io/github/issues/{{PROJECT_REPO}}?style=social)](https://github.com/{{PROJECT_REPO}}/issues)

</div>
```

---

## Tips for Dark/Light mode

- GitHub changes the background based on the user's theme. Use badges with transparent or neutral backgrounds.
- Avoid images with fixed white background; prefer SVG or PNG with transparency.
- Shields.io: use `?style=for-the-badge` and colors that work in both themes (blue, green, purple).
- For charts, use `https://github-readme-stats.vercel.app` with `&theme=transparent` or auto `&theme=dark`/`light`.
- You can use `<picture>` with `media="(prefers-color-scheme: dark)"` for different logos per theme.

## Recommended decorative elements

- Status badges (build, coverage, version).
- Stats charts (github-readme-stats).
- Separators with `---`.
- Tables for features.
- Emojis as section icons.
- Footer with social buttons.