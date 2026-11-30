# Licencias — Guia de uso y casos legales

Plantillas de licencias open source comunes. Copia el archivo correspondiente a `LICENSE` en tu repo y reemplaza `{{YEAR}}` y `{{AUTHOR}}`.

## Comparativa rapida

| Licencia | Tipo | Comercial | Compartir codigo | Patentes | Ideal para |
|---|---|---|---|---|---|
| MIT | Permisiva | Si | No | No | Librerias, apps, maxima adopcion |
| Apache 2.0 | Permisiva | Si | No | Si | Proyectos con patentes, empresas |
| BSD 3-Clause | Permisiva | Si | No | No | Similar a MIT |
| GPL v3 | Copyleft fuerte | Si (cond.) | Si (derivados) | Si | Proteger que derivados sigan abiertos |
| AGPL v3 | Copyleft fuerte (SaaS) | Si (cond.) | Si (incl. SaaS) | Si | Servicios web / SaaS |
| LGPL v3 | Copyleft debil | Si | Solo libreria | Si | Librerias enlazadas |
| MPL 2.0 | Copyleft por archivo | Si | Solo archivos modificados | Si | Codigo mixto |
| Unlicense | Dominio publico | Si | No | No | Renuncia total de derechos |
| CC0 | Dominio publico | Si | No | No | Datos, contenido, no codigo |
| Sin licencia | All Rights Reserved | No | N/A | N/A | Codigo visible pero no usable |

## Casos de uso y problemas legales

### MIT
- **Caso**: la gran mayoria de proyectos. Maxima simplicidad y adopcion.
- **Problema**: otros pueden usar tu codigo en productos propietarios sin compartir cambios.

### Apache 2.0
- **Caso**: proyectos empresariales o con patentes. Protege contra demandas de patentes.
- **Problema**: mas larga; requiere documentar cambios. Incompatible con GPL v2 (compatible con GPL v3).

### GPL v3
- **Caso**: garantizar que derivados y mejoras sigan siendo open source.
- **Problema**: "viralidad" — cualquier software derivado distribuido debe ser GPL. Puede asustar a empresas.

### AGPL v3
- **Caso**: SaaS y servicios web. Cierra el loophole de GPL.
- **Problema**: muy restrictiva para empresas. Muchas compañias prohiben AGPL internamente.

### BSD 3-Clause
- **Caso**: similar a MIT, con clausula de no-endorsement.
- **Problema**: la clausula impide usar tu nombre para promocionar derivados sin permiso.

### Unlicense / CC0
- **Caso**: renunciar a todos los derechos. Maxima libertad para otros.
- **Problema**: en algunas jurisdicciones no se puede renunciar a derechos de autor (moral rights). CC0 es mas robusto legalmente. Algunas empresas prefieren licencias explicitas (MIT) sobre dominio publico.

### Sin licencia (All Rights Reserved)
- **Caso**: codigo visible pero no usable por otros.
- **Problema**: GitHub permite ver el codigo, pero legalmente nadie puede copiarlo ni usarlo. Genera confusion; muchos asumen que "publico en GitHub = open source".

### Problemas legales comunes (aplican a todas)

1. **No incluir licencia**: el codigo queda con todos los derechos reservados. Otros no pueden usarlo legalmente.
2. **Mezclar licencias incompatibles**: combinar GPL con codigo propietario o MIT con AGPL puede crear conflictos.
3. **Contribuciones sin CLA**: si aceptas PRs sin acuerdo de licencia, puedes tener problemas para cambiar de licencia despues.
4. **Dependencias con licencias restrictivas**: tu proyecto hereda restricciones de sus dependencias.
5. **Cambiar de licencia**: requiere permiso de todos los contribuidores (a menos que tengas CLA).
6. **Uso de codigo de terceros**: copiar codigo sin atribucion viola licencias y puede ser plagio.

### Recomendaciones

- Siempre incluye un archivo `LICENSE`.
- Elige la licencia ANTES de aceptar contribuciones.
- Usa un CLA si planeas cambiar de licencia en el futuro.
- Revisa las licencias de tus dependencias.
- Para dudas legales serias, consulta un abogado especializado en propiedad intelectual.