# Graficas de seguimiento y elementos decorativos

Coleccion de widgets y graficas para embellecer tu README y mostrar metricas del proyecto.

## GitHub Readme Stats

```markdown
![Stats](https://github-readme-stats.vercel.app/api?username={{GITHUB_USER}}&show_icons=true&theme=transparent&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username={{GITHUB_USER}}&layout=compact&theme=transparent&hide_border=true)
```

Temas disponibles: `transparent`, `dark`, `radical`, `merko`, `gruvbox`, `tokyonight`, `onedark`, `cobalt`, `synthwave`, `highcontrast`, `dracula`.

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

## Contador de visitas

```markdown
![Visitors](https://visitor-badge.laobi.icu/badge?page_id={{PROJECT_REPO}})
```

## Separadores decorativos

```markdown
---
<!-- o -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%"/>
</div>
```

## Capsule Render (banners)

```markdown
<!-- Header animado -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=200&section=header&text={{PROJECT_NAME}}&fontSize=50&fontColor=ffffff&animation=fadeIn" width="100%"/>

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=100&section=footer" width="100%"/>
```

## Typing SVG (texto animado)

```markdown
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=667EEA&width=435&lines={{PROJECT_NAME}};Open+Source;Made+with+love" alt="Typing SVG" />
```

## Skillicons (iconos de tecnologias)

```markdown
![Skills](https://skillicons.dev/icons?i=python,rust,nodejs,docker,git,github,vscode&theme=auto)
```

## Social proof (contributors)

```markdown
![Contributors](https://contrib.rocks/image?repo={{PROJECT_REPO}})
```

## Tips para Dark/Light

- Usa `theme=transparent` en github-readme-stats para que se adapte al fondo.
- Shields.io se adapta automaticamente.
- Capsule-render: elige colores con buen contraste en ambos temas.
- Skillicons: usa `&theme=auto` para adaptarse.
- Siempre prueba tu README en modo claro y oscuro antes de publicar.