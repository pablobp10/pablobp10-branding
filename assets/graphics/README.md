# Tracking charts and decorative elements

Collection of widgets and charts to beautify your README and show project metrics.

## GitHub Readme Stats

```markdown
![Stats](https://github-readme-stats.vercel.app/api?username={{GITHUB_USER}}&show_icons=true&theme=transparent&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username={{GITHUB_USER}}&layout=compact&theme=transparent&hide_border=true)
```

Available themes: `transparent`, `dark`, `radical`, `merko`, `gruvbox`, `tokyonight`, `onedark`, `cobalt`, `synthwave`, `highcontrast`, `dracula`.

## GitHub Streak Stats

```markdown
![Streak](https://github-readme-streak-stats.herokuapp.com/?user={{GITHUB_USER}}&theme=transparent&hide_border=true)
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
![Skills](https://skillicons.dev/icons?i=python,rust,nodejs,docker,git,github,vscode&theme=auto)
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