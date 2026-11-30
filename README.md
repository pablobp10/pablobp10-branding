# Branding & Funding Template Pack

Generic and reusable templates to configure **donations, sponsorship, licenses, .gitignore, README styling and decorative elements** in your open source projects. Designed to copy/adapt in any repo, present or future.

> 🌍 **Languages:** [English](README.md) · [Español](es/README.md)

## Structure

```
Branding/
├── README.md                     # This file
├── .gitignore                    # Multi-language .gitignore template
├── variables.md                  # Placeholders to replace
├── github-sponsors/
│   ├── FUNDING.yml               # File for .github/FUNDING.yml
│   ├── tiers.md                  # Suggested tiers
│   ├── README-snippet.md         # Snippet for project README
│   └── setup-checklist.md        # Setup steps
├── kofi/
│   ├── tiers.md
│   ├── README-snippet.md
│   └── setup-checklist.md
├── open-collective/
│   ├── tiers.md
│   ├── README-snippet.md
│   └── setup-checklist.md
├── licenses/
│   ├── README-licenses.md        # License guide and legal cases
│   ├── MIT.txt
│   ├── Apache-2.0.txt
│   ├── GPL-3.0.txt
│   ├── AGPL-3.0.txt
│   ├── BSD-3-Clause.txt
│   └── Unlicense.txt
├── assets/
│   ├── badges/README.md          # Badge collection (shields.io)
│   └── graphics/README.md        # Tracking charts and decoration
└── templates/
    ├── support-section.md        # "Support" section for README
    ├── README-material.md        # README template (Material Design style)
    └── decorative-elements.md    # Decorative elements for README
```

## How to use

1. Read `variables.md` and define your values (GitHub user, project name, links, etc.).
2. Copy the content of each `README-snippet.md` to your project and replace placeholders.
3. Copy `github-sponsors/FUNDING.yml` to `.github/FUNDING.yml` in your repo.
4. Copy `.gitignore` to your repo root and adjust sections.
5. Choose a license from `licenses/` and copy it as `LICENSE`.
6. Use `templates/README-material.md` as the base for your README.
7. Add badges from `assets/badges/README.md` and charts from `assets/graphics/README.md`.
8. Use `templates/decorative-elements.md` to beautify your README.
9. Follow each `setup-checklist.md` to activate funding platforms.
10. Use `templates/support-section.md` as the standard "Support" section.

## Common placeholders

See `variables.md` for the full list. Most used:

- `{{GITHUB_USER}}` — your GitHub user
- `{{PROJECT_NAME}}` — project name
- `{{KOFI_USER}}` / `{{KOFI_URL}}` — Ko-fi
- `{{OC_SLUG}}` / `{{OC_URL}}` — Open Collective
- `{{PATREON_USER}}` — Patreon (optional)
- `{{EMAIL}}` — contact email
- `{{WEBSITE}}` — website (optional)
- `{{YEAR}}` / `{{AUTHOR}}` — for licenses

## Notes

- All platforms are **complementary**; they don't compete. Each person/company chooses where to contribute.
- None require offering additional services.
- Suggested tiers are indicative; adjust to your project and audience.
- Review fiscal policies of each platform according to your country.
- Licenses include a guide with use cases and legal issues in `licenses/README-licenses.md`.