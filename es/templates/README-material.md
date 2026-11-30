# Plantilla README — Estilo Material Design (Dark/Light aware)

GitHub renderiza Markdown; para lograr look "Material" usamos badges (shields.io), tablas con bordes, emojis como iconos y separadores. Shields.io soporta `?style=for-the-badge` y colores. Para dark/light, GitHub adapta algunos elementos; usa badges con `logoColor` y fondos neutros.

---

## Plantilla (copia y adapta)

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

## 📋 Tabla de contenidos

- [Sobre el proyecto](#sobre-el-proyecto)
- [Caracteristicas](#caracteristicas)
- [Instalacion](#instalacion)
- [Uso](#uso)
- [Roadmap](#roadmap)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
- [Soporte](#soporte)

---

## 🎯 Sobre el proyecto

{{DESCRIPTION}}

---

## ✨ Caracteristicas

| Feature | Descripcion |
|---|---|
| 🚀 **Rapido** | Descripcion breve |
| 🔒 **Seguro** | Descripcion breve |
| 🎨 **Personalizable** | Descripcion breve |
| 📦 **Modular** | Descripcion breve |

---

## 📥 Instalacion

```bash
# Ejemplo
git clone https://github.com/{{PROJECT_REPO}}.git
cd {{PROJECT_NAME}}
```

---

## 🚀 Uso

```bash
# Ejemplo de uso
{{PROJECT_NAME}} --help
```

---

## 🗺️ Roadmap

- [x] Feature inicial
- [ ] Feature proxima
- [ ] Mejora futura

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor abre un issue o PR.

---

## 📄 Licencia

Distribuido bajo licencia **MIT**. Ver `LICENSE` para mas informacion.

---

## 💖 Soporte

<!-- Pega aqui templates/support-section.md -->

---

<div align="center">

**{{PROJECT_NAME}}** — Hecho con ❤️

[![Stars](https://img.shields.io/github/stars/{{PROJECT_REPO}}?style=social)](https://github.com/{{PROJECT_REPO}}/stargazers)
[![Forks](https://img.shields.io/github/forks/{{PROJECT_REPO}}?style=social)](https://github.com/{{PROJECT_REPO}}/network/members)
[![Issues](https://img.shields.io/github/issues/{{PROJECT_REPO}}?style=social)](https://github.com/{{PROJECT_REPO}}/issues)

</div>
```

---

## Tips para Dark/Light mode

- GitHub cambia el fondo segun el tema del usuario. Usa badges con fondos transparentes o neutros.
- Evita imagenes con fondo blanco fijo; prefiere SVG o PNG con transparencia.
- Shields.io: usa `?style=for-the-badge` y colores que funcionen en ambos temas (azul, verde, morado).
- Para graficas, usa `https://github-readme-stats.vercel.app` con `&theme=transparent` o `&theme=dark`/`light` automatico.
- Puedes usar `<picture>` con `media="(prefers-color-scheme: dark)"` para logos distintos por tema.

## Elementos decorativos recomendados

- Badges de estado (build, coverage, version).
- Graficas de stats (github-readme-stats).
- Separadores con `---`.
- Tablas para features.
- Emojis como iconos de seccion.
- Footer con social buttons.