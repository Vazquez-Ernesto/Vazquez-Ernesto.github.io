# Vazquez-Ernesto.github.io

Sitio personal de GitHub Pages. Hoy sirve para dos cosas:

1. **`/.well-known/assetlinks.json`** — Android lo busca en la **raíz** del dominio para confirmar que la app
   de Google Play (TWA) y la web de [My Days](https://vazquez-ernesto.github.io/My-days-and-your-days/) son
   del mismo dueño. Con eso la app se abre sin barra de dirección.
   Hoy está vacío (`[]`): se completa con el *package name* y las huellas SHA-256 (la de PWABuilder y la de
   **Play Console → Configuración → Integridad de la app**). Guía completa:
   [`docs/GOOGLE-PLAY.md`](https://github.com/Vazquez-Ernesto/My-days-and-your-days/blob/main/docs/GOOGLE-PLAY.md).
2. **`/`** redirige a My Days.

`.nojekyll` es obligatorio: sin él, GitHub Pages ignora las carpetas que empiezan con punto (`.well-known`).

Probar la verificación:
https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://vazquez-ernesto.github.io&relation=delegate_permission/common.handle_all_urls
