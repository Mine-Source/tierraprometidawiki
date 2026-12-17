# Tierra Prometida Wiki

Documentación del servidor **Tierra Prometida**, construida con [Zensical](https://zensical.org/) y publicada mediante GitHub Pages.

Sitio previsto: **https://wiki.tierraprometida.info/**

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

El workflow `.github/workflows/docs.yml` compila y publica la documentación en GitHub Pages al actualizar el contenido de `docs/` o `zensical.toml`. También se puede ejecutar manualmente desde **Actions → Deploy documentation → Run workflow**.

Antes de la primera publicación, abre **Settings → Pages → Build and deployment → Source** y selecciona **GitHub Actions**.

## Dominio personalizado

El dominio oficial de esta wiki es `wiki.tierraprometida.info`.

1. En **Settings → Pages → Custom domain**, introduce `wiki.tierraprometida.info` y guarda.
2. En Cloudflare, en la zona DNS de `tierraprometida.info`, crea este registro:

   | Campo | Valor |
   | --- | --- |
   | Type | CNAME |
   | Name | `wiki` |
   | Target | `mine-source.github.io` |
   | Proxy status | DNS only (nube gris) |

3. Espera a que GitHub valide el DNS y activa **Enforce HTTPS** cuando esté disponible.

**Importante:** esta wiki se publica con un workflow de GitHub Actions. En este método GitHub ignora los archivos `CNAME`; el dominio personalizado se registra en **Settings → Pages**. No configures registros para `minesource.group`: esta wiki usa exclusivamente `wiki.tierraprometida.info`.

## Estructura

- `docs/`: páginas Markdown de la wiki.
- `zensical.toml`: configuración, navegación y tema.
- `.github/workflows/docs.yml`: compilación y despliegue.

## Editar contenido

Edita los archivos Markdown dentro de `docs/`. Mantén la información concreta del servidor verificada y actualiza la navegación en `zensical.toml` cuando añadas secciones nuevas.
