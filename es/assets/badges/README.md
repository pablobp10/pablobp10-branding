# Badges / Shields — Coleccion de badges decorativos

Badges generados con [shields.io](https://shields.io). Copia y adapta a tu README.

## Badges de estado

```markdown
![Build](https://img.shields.io/github/actions/workflow/status/{{PROJECT_REPO}}/ci.yml?style=for-the-badge&label=build)
![Tests](https://img.shields.io/badge/tests-passing-brightgreen?style=for-the-badge)
![Coverage](https://img.shields.io/codecov/c/github/{{PROJECT_REPO}}?style=for-the-badge)
![Version](https://img.shields.io/github/v/release/{{PROJECT_REPO}}?style=for-the-badge)
```

## Badges de informacion

```markdown
![License](https://img.shields.io/github/license/{{PROJECT_REPO}}?style=for-the-badge)
![Language](https://img.shields.io/github/languages/top/{{PROJECT_REPO}}?style=for-the-badge)
![Last Commit](https://img.shields.io/github/last-commit/{{PROJECT_REPO}}?style=for-the-badge)
![Issues](https://img.shields.io/github/issues/{{PROJECT_REPO}}?style=for-the-badge)
![PRs](https://img.shields.io/github/issues-pr/{{PROJECT_REPO}}?style=for-the-badge)
```

## Badges de comunidad

```markdown
![Stars](https://img.shields.io/github/stars/{{PROJECT_REPO}}?style=social)
![Forks](https://img.shields.io/github/forks/{{PROJECT_REPO}}?style=social)
![Watchers](https://img.shields.io/github/watchers/{{PROJECT_REPO}}?style=social)
![Followers](https://img.shields.io/github/followers/{{GITHUB_USER}}?style=social)
```

## Badges de sponsor / funding

```markdown
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/{{GITHUB_USER}})
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)]({{KOFI_URL}})
[![Open Collective](https://img.shields.io/badge/Open%20Collective-Support-7fadf2?style=for-the-badge&logo=opencollective&logoColor=white)]({{OC_URL}})
```

## Badges de tecnologia (ejemplos)

```markdown
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-stable-dea584?style=for-the-badge&logo=rust&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)
```

## Tips

- Usa `style=for-the-badge` para look Material/bold.
- Usa `style=flat-square` para look minimalista.
- Usa `style=social` para contadores con icono de GitHub.
- Shields.io soporta logos de Simple Icons (`logo=github`).
- Para dark/light: los badges de shields.io se adaptan bien; evita colores muy claros en texto.