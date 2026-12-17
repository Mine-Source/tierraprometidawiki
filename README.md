# Tierra Prometida Wiki

Documentación del servidor **Tierra Prometida**, construida con [Zensical](https://zensical.org/) y publicada mediante GitHub Pages.

## Desarrollo local

Requisitos: Python 3.10 o posterior y pip.

```bash
python -m venv .venv
```

En Windows:

```powershell
.venv\Scripts\activate
pip install zensical
zensical serve
```

En macOS o Linux:

```bash
source .venv/bin/activate
pip install zensical
zensical serve
```

Abre la dirección local que indique Zensical. Para generar el sitio:

```bash
zensical build --clean
```

El resultado se genera en `site/`.

## Publicación

El workflow `.github/workflows/docs.yml` compila y publica la documentación en GitHub Pages cada vez que se actualiza `main`.

En el repositorio, configura **Settings → Pages → Build and deployment → Source → GitHub Actions**.

## Dominio personalizado

El dominio previsto es `wiki.minesource.group`. Para activarlo:

1. En **Settings → Pages**, introduce `wiki.minesource.group` en **Custom domain** y guarda.
2. En Cloudflare, crea un registro **CNAME**: nombre `wiki`, destino `mine-source.github.io`.
3. Deja el registro como **DNS only** mientras GitHub valida el dominio.
4. Cuando GitHub lo permita, activa **Enforce HTTPS**.

El dominio requiere que el DNS y la opción Custom domain se configuren desde sus respectivos paneles. El workflow de GitHub Actions no puede realizar esos cambios por sí solo.

## Estructura

- `docs/`: páginas Markdown de la wiki.
- `zensical.toml`: configuración, navegación y tema.
- `.github/workflows/docs.yml`: compilación y despliegue.

## Editar contenido

Edita los archivos Markdown dentro de `docs/`. Mantén la información concreta del servidor verificada y actualiza la navegación en `zensical.toml` cuando añadas secciones nuevas.
