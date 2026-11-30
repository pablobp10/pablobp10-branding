# Elementos decorativos para README

Coleccion de elementos HTML/Markdown para embellecer tu README.

## Divisores

```markdown
---
<!-- o -->
***
<!-- o -->
<div align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6b914685.gif" width="100%">
</div>
```

## Secciones colapsables

```markdown
<details>
<summary>📋 Click para ver mas detalles</summary>

Contenido oculto que se expande al hacer click.

- Item 1
- Item 2
- Item 3

</details>
```

## Alertas / Callouts (GitHub)

```markdown
> [!NOTE]
> Informacion util que los usuarios deben conocer.

> [!TIP]
> Consejo util para hacer las cosas mejor o mas facil.

> [!IMPORTANT]
> Informacion clave que los usuarios deben conocer.

> [!WARNING]
> Informacion urgente que requiere atencion inmediata.

> [!CAUTION]
> Riesgos o consecuencias negativas de ciertas acciones.
```

## Cards (tablas con bordes)

```markdown
| 🎯 Feature | Descripcion | Estado |
|---|---|---|
| Rapido | Descripcion | ✅ |
| Seguro | Descripcion | ✅ |
| Escalable | Descripcion | 🔄 |
```

## Badges en linea

```markdown
![Version](https://img.shields.io/badge/v-1.0.0-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-active-brightgreen)
```

## Imagen con alineacion

```markdown
<div align="center">
  <img src="{{IMAGE_URL}}" alt="Descripcion" width="60%" />
</div>

<div align="right">
  <img src="{{IMAGE_URL}}" alt="Descripcion" width="40%" />
</div>
```

## Logos lado a lado

```markdown
<p align="center">
  <a href="https://github.com/{{GITHUB_USER}}">
    <img src="https://skillicons.dev/icons?i=python,rust,docker&theme=auto" />
  </a>
</p>
```

## Tabla de contenidos con anclas

```markdown
## 📋 Tabla de contenidos

- [Sobre el proyecto](#sobre-el-proyecto)
- [Instalacion](#instalacion)
- [Uso](#uso)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
```

## Footer con redes sociales

```markdown
<div align="center">

[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://twitter.com/{{TWITTER_USER}})
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/{{LINKEDIN_USER}})
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:{{EMAIL}})

</div>
```

## Cita / Quote estilizada

```markdown
> "El mejor codigo es el que no tienes que escribir."
> — Anonimo
```

## Progress bar (simulado)

```markdown
![Progress](https://img.shields.io/badge/Progress-75%25-blue?style=for-the-badge)
```

## Tips

- Usa `<details>` para mantener el README limpio.
- GitHub soporta HTML basico en README (div, img, p, a, details, summary).
- Evita JavaScript o CSS externo (GitHub lo bloquea por seguridad).
- Prueba en modo claro y oscuro antes de publicar.
- Usa emojis con moderacion para mantener profesionalismo.