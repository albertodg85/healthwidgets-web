# CONTEXTO — healthwidgets-web

> Documento de contexto del repositorio, escrito el 13/12/2026 a partir del estado de `main`.

## Qué es

La **web pública de la app iOS Health Widgets** (repo `HealthWidgets`). Contiene las páginas legales y de soporte que piden las tiendas de apps. Es HTML estático, sin build ni dependencias.

Publicada con GitHub Pages en **https://albertodg85.github.io/healthwidgets-web/**.

> ⚠️ Este repo tiene que seguir siendo **público**: con el plan gratuito de GitHub, un repo privado no puede publicar en GitHub Pages, y la URL de privacidad debe funcionar para el App Store.

## Contenido

| Español | Inglés | Qué es |
|---|---|---|
| `index.html` | `index-en.html` | Portada |
| `privacidad.html` | `privacidad-en.html` | Política de privacidad |
| `terminos.html` | `terminos-en.html` | Términos de uso |
| `soporte.html` | `soporte-en.html` | Soporte |
| `style.css` | | Estilos compartidos |

## Cómo se publica

GitHub Pages despliega `main` automáticamente (workflow `pages-build-deployment`). Para probar en local basta con abrir los `.html` en el navegador.

## Trabajo pendiente

La rama `claude/apple-health-calories-dip3wi` (12/11/2026, 2 commits sin PR) aún no está en `main`:
- Añade `aviso-legal.html` y `aviso-legal-en.html`.
- Explica el **registro de comidas** en privacidad, términos, soporte e inicio.

Va ligada a la rama del mismo nombre en el repo `HealthWidgets`. **Ojo:** después de esa rama, la rama `mejoras-auditoria` de `HealthWidgets` (17/11/2026) **retiró el registro manual de comidas** y pasó a leer la nutrición de Apple Salud. Antes de fusionar, hay que revisar que los textos legales describan lo que hace la versión final de la app.

## Estado

- 1 commit en `main` (11/11/2026). Sin CI propio aparte del despliegue de Pages.
