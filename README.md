# Tierra Prometida Wiki

Documentación del servidor **Tierra Prometida**, construida con [Zensical](https://zensical.org/) y publicada mediante GitHub Pages.

Sitio oficial: **https://wiki.tierraprometida.info/**

## Desarrollo local

Requisitos: Python 3.11 o posterior y pip.

Crea y activa un entorno virtual:

```bash
python -m venv .venv
```

En Windows:

```powershell
.venv\Scripts\activate
python -m pip install -r requirements.txt
zensical serve
```

En macOS o Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical serve
```

Para generar el sitio:

```bash
zensical build --clean
```

El resultado se genera en `site/`.

## Publicación

El workflow `.github/workflows/docs.yml` compila y publica la documentación en GitHub Pages al actualizar `docs/`, `zensical.toml` o `requirements.txt`. También se puede ejecutar manualmente desde **Actions → Deploy documentation → Run workflow**.

En **Settings → Pages → Build and deployment → Source**, selecciona **GitHub Actions**.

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

**Importante:** esta wiki se publica con GitHub Actions. El dominio personalizado se registra en **Settings → Pages**; no se configura mediante un archivo `CNAME` en este método.

## Funciones de documentación

La configuración activa tema claro/oscuro automático, navegación avanzada, búsqueda, tarjetas sociales, versión Markdown para asistentes y motores de búsqueda (`llms.txt`), feed RSS, imágenes ampliables, optimización de imágenes, minificación y acceso sin conexión.

Zensical se fija en `requirements.txt`. Dependabot revisa semanalmente las dependencias de Python y GitHub Actions.

## Estructura

- `docs/`: páginas Markdown de la wiki.
- `zensical.toml`: configuración, navegación y tema.
- `requirements.txt`: versión de Zensical.
- `.github/workflows/docs.yml`: compilación y despliegue.

## Editar contenido

Edita los archivos Markdown dentro de `docs/`. Mantén la información concreta del servidor verificada y actualiza la navegación en `zensical.toml` cuando añadas secciones nuevas.
