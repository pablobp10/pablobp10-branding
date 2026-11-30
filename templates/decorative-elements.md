# Decorative elements for README

Collection of HTML/Markdown elements to beautify your README.

## Dividers

```markdown
---
<!-- or -->
***
<!-- or -->
<div align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6b914685.gif" width="100%">
</div>
```

## Collapsible sections

```markdown
<details>
<summary>📋 Click to see more details</summary>

Hidden content that expands on click.

- Item 1
- Item 2
- Item 3

</details>
```

## Alerts / Callouts (GitHub)

```markdown
> [!NOTE]
> Useful information users should know.

> [!TIP]
> Helpful advice for doing things better or easier.

> [!IMPORTANT]
> Key information users need to know.

> [!WARNING]
> Urgent info requiring immediate attention.

> [!CAUTION]
> Risks or negative consequences of certain actions.
```

## Cards (tables with borders)

```markdown
| 🎯 Feature | Description | Status |
|---|---|---|
| Fast | Description | ✅ |
| Secure | Description | ✅ |
| Scalable | Description | 🔄 |
```

## Inline badges

```markdown
![Version](https://img.shields.io/badge/v-1.0.0-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-active-brightgreen)
```

## Aligned image

```markdown
<div align="center">
  <img src="{{IMAGE_URL}}" alt="Description" width="60%" />
</div>

<div align="right">
  <img src="{{IMAGE_URL}}" alt="Description" width="40%" />
</div>
```

## Side-by-side logos

```markdown
<p align="center">
  <a href="https://github.com/{{GITHUB_USER}}">
    <img src="https://skillicons.dev/icons?i=python,rust,docker&theme=auto" />
  </a>
</p>
```

## Table of contents with anchors

```markdown
## 📋 Table of contents

- [About the project](#about-the-project)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
```

## Social footer

```markdown
<div align="center">

[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://twitter.com/{{TWITTER_USER}})
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/{{LINKEDIN_USER}})
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:{{EMAIL}})

</div>
```

## Styled quote

```markdown
> "The best code is the code you don't have to write."
> — Anonymous
```

## Progress bar (simulated)

```markdown
![Progress](https://img.shields.io/badge/Progress-75%25-blue?style=for-the-badge)
```

## Tips

- Use `<details>` to keep the README clean.
- GitHub supports basic HTML in README (div, img, p, a, details, summary).
- Avoid external JavaScript or CSS (GitHub blocks them for security).
- Test in both light and dark mode before publishing.
- Use emojis moderately to maintain professionalism.