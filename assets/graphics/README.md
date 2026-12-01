# Tracking charts and decorative elements

Collection of widgets and charts to beautify your README and show project metrics.

## GitHub Profile Summary Cards (alternative to github-readme-stats, which may be down)

```markdown
![Profile Details](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username={{GITHUB_USER}}&theme=github_dark)
![Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username={{GITHUB_USER}}&theme=github_dark)
![Repos per Language](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username={{GITHUB_USER}}&theme=github_dark)
![Most Commit Language](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username={{GITHUB_USER}}&theme=github_dark)
```

Available themes: `github`, `github_dark`, `solarized_dark`, `solarized_light`, `dracula`, `monokai`, `vue`, `vue_dark`, `nord_dark`, `one_dark`.

## GitHub Streak Stats

```markdown
![Streak](https://streak-stats.demolab.com/?user={{GITHUB_USER}}&hide_border=true)
```

## Activity Graph

```markdown
![Activity](https://github-readme-activity-graph.vercel.app/graph?username={{GITHUB_USER}}&theme=github-compact&hide_border=true)
```

## Trophies

```markdown
![Trophies](https://github-profile-trophy.vercel.app/?username={{GITHUB_USER}}&theme=flat&no-frame=true&row=1&column=6)
```

## Visitor counter

```markdown
![Visitors](https://visitor-badge.laobi.icu/badge?page_id={{PROJECT_REPO}})
```

## Decorative dividers

```markdown
---
<!-- or -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%"/>
</div>
```

## Capsule Render (banners)

```markdown
<!-- Animated header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=200&section=header&text={{PROJECT_NAME}}&fontSize=50&fontColor=ffffff&animation=fadeIn" width="100%"/>

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=100&section=footer" width="100%"/>
```

## Typing SVG (animated text)

```markdown
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=667EEA&width=435&lines={{PROJECT_NAME}};Open+Source;Made+with+love" alt="Typing SVG" />
```

## Skillicons (technology icons)

```markdown
![Skills](https://skillicons.dev/icons?i=python,rust,nodejs,docker,git,github,vscode)
```

## Social proof (contributors)

```markdown
![Contributors](https://contrib.rocks/image?repo={{PROJECT_REPO}})
```

## Tips for Dark/Light

- Use `theme=transparent` in github-readme-stats to adapt to background.
- Shields.io adapts automatically.
- Capsule-render: choose colors with good contrast in both themes.
- Skillicons: use `&theme=auto` to adapt.
- Always test your README in both light and dark mode before publishing.