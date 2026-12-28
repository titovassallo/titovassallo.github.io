# Sitio de Tito Vassallo

Sitio estático hecho con Hugo, sin tema externo. Probado con Hugo 0.172.1 (requiere 0.146 o superior).

## Ver en local

```bash
hugo server -D    # -D muestra también los borradores
```

## Publicar

Cada push a `main` compila y publica en https://titovassallo.github.io mediante `.github/workflows/hugo.yaml`.
Requisito único: en el repo, Settings > Pages > Source: GitHub Actions.

## Dónde está cada cosa

| Qué | Dónde |
| --- | --- |
| Entradas de bitácora | `content/bitacora/*.md` |
| Proyectos (aparecen en el inicio) | `content/proyectos/*.md` |
| Texto "Sobre Tito" | `content/_index.md` |
| Correo y LinkedIn | `hugo.toml`, sección `[params]` |
| Retrato | `static/img/tito.jpg` (proporción 4:5; si no existe, no se muestra) |
| Textos del inicio (enfoque, territorio, aula viva) | `layouts/home.html` |
| Colores y tipografía | `static/css/site.css` |

## Borradores

Todo lo que tenga `draft: true` no se publica. Las tres entradas y el proyecto incluidos son
plantillas con marcadores entre corchetes: completar y cambiar a `draft: false`.
La sección Proyectos se oculta sola mientras no haya proyectos publicados.

## Nueva entrada

```bash
hugo new bitacora/titulo-de-la-entrada.md
```

O desde el editor web (Pages CMS, https://app.pagescms.org), configurado en `.pages.yml`.
