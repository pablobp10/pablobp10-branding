# Branding & Funding Template Pack

Plantilla generica y reutilizable para configurar **donaciones, patrocinio, licencias, .gitignore, estilo de README y elementos decorativos** en tus proyectos open source. Diseñada para copiar/adaptar en cualquier repo presente o futuro.

## Estructura

```
Branding/
├── README.md                     # Este archivo
├── .gitignore                    # Plantilla .gitignore multi-lenguaje
├── variables.md                  # Placeholders a reemplazar
├── github-sponsors/
│   ├── FUNDING.yml               # Archivo para .github/FUNDING.yml
│   ├── tiers.md                  # Tiers sugeridos
│   ├── README-snippet.md         # Snippet para README del proyecto
│   └── setup-checklist.md        # Pasos de configuracion
├── kofi/
│   ├── tiers.md
│   ├── README-snippet.md
│   └── setup-checklist.md
├── open-collective/
│   ├── tiers.md
│   ├── README-snippet.md
│   └── setup-checklist.md
├── licenses/
│   ├── README-licenses.md        # Guia de licencias y casos legales
│   ├── MIT.txt
│   ├── Apache-2.0.txt
│   ├── GPL-3.0.txt
│   ├── AGPL-3.0.txt
│   ├── BSD-3-Clause.txt
│   └── Unlicense.txt
├── assets/
│   ├── badges/README.md          # Coleccion de badges (shields.io)
│   └── graphics/README.md        # Graficas de seguimiento y decoracion
└── templates/
    ├── support-section.md        # Seccion "Support" para README
    ├── README-material.md        # Plantilla README estilo Material Design
    └── decorative-elements.md    # Elementos decorativos para README
```

## Como usar

1. Lee `variables.md` y define tus valores (usuario GitHub, nombre del proyecto, links, etc.).
2. Copia el contenido de cada `README-snippet.md` a tu proyecto y reemplaza los placeholders.
3. Copia `github-sponsors/FUNDING.yml` a `.github/FUNDING.yml` en tu repo.
4. Copia `.gitignore` a la raiz de tu repo y ajusta las secciones.
5. Elige una licencia de `licenses/` y copiala como `LICENSE`.
6. Usa `templates/README-material.md` como base para tu README.
7. Añade badges de `assets/badges/README.md` y graficas de `assets/graphics/README.md`.
8. Usa `templates/decorative-elements.md` para embellecer el README.
9. Sigue cada `setup-checklist.md` para activar las plataformas de funding.
10. Usa `templates/support-section.md` como seccion estandar de "Support".

## Placeholders comunes

Ver `variables.md` para la lista completa. Los mas usados:

- `{{GITHUB_USER}}` — tu usuario de GitHub
- `{{PROJECT_NAME}}` — nombre del proyecto
- `{{KOFI_USER}}` / `{{KOFI_URL}}` — Ko-fi
- `{{OC_SLUG}}` / `{{OC_URL}}` — Open Collective
- `{{PATREON_USER}}` — Patreon (opcional)
- `{{EMAIL}}` — email de contacto
- `{{WEBSITE}}` — sitio web (opcional)
- `{{YEAR}}` / `{{AUTHOR}}` — para licencias

## Notas

- Todas las plataformas son **complementarias**; no compiten. Cada persona/empresa elige donde aportar.
- Ninguna requiere ofrecer servicios adicionales.
- Los tiers sugeridos son orientativos; ajusta segun tu proyecto y audiencia.
- Revisa las politicas fiscales de cada plataforma segun tu pais.
- Las licencias incluyen guia de casos de uso y problemas legales en `licenses/README-licenses.md`.