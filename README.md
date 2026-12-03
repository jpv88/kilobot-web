# Kilobot · Web para GitHub Pages

Inicio, soporte y privacidad en español e inglés, con la misma estructura que la web de Last Loot. HTML y CSS estáticos, sin JavaScript, formularios, fuentes externas, analítica, publicidad ni cookies.

Contacto: **Jared Pérez Vega · jared.perez.vega@icloud.com** (el mismo buzón que Last Loot y Forshore).

## Publicar

1. Crea en GitHub el repositorio **público** **`jpv88/kilobot-web`** (el nombre importa: es la dirección que va en App Store Connect).
2. Sube **el contenido de esta carpeta** (`Website/`), con `index.html` en la raíz del repositorio. Conserva `en/`, `assets/` y `.nojekyll`. No subas el proyecto iOS.
3. En el repositorio, **Settings → Pages → Build and deployment → Deploy from a branch**, rama **main**, carpeta **/(root)**, y **Save**.
4. Cuando GitHub termine (un par de minutos), abre las seis direcciones desde el iPhone (también en modo oscuro) y prueba el cambio de idioma.

## Direcciones para App Store Connect

| Uso | Español | Inglés |
|---|---|---|
| Portada (Marketing URL, opcional) | https://jpv88.github.io/kilobot-web/ | https://jpv88.github.io/kilobot-web/en/index.html |
| Soporte (Support URL) | https://jpv88.github.io/kilobot-web/soporte.html | https://jpv88.github.io/kilobot-web/en/support.html |
| Privacidad (Privacy Policy URL) | https://jpv88.github.io/kilobot-web/privacidad.html | https://jpv88.github.io/kilobot-web/en/privacy.html |

En App Store Connect, la ficha en español usa las de la izquierda; las otras ocho, las inglesas.

## Mantener

Los textos están en `Scripts/build_website.py`; el diseño, también ahí (`CSS`, la paleta del juego, con modo oscuro). Para regenerar: `python3 Scripts/build_website.py`. El icono es el de la app, a 512 px.

- **Cuando Apple apruebe la app:** pon su Apple ID (App Store Connect → App Information → Apple ID) en `APP_STORE_ID`, regenera y vuelve a subir. La portada pasa de «En el App Store el 22 de diciembre» a un enlace a la tienda.
- **Si cambia lo que la app guarda o envía** (p. ej. iCloud o el récord de Game Center por cuenta de la 2.6), cambia también la política (y su fecha, `UPDATED`) y las respuestas de privacidad de App Store Connect.

La política describe: el guardado solo en el dispositivo (progreso, partida a medias, avisos vistos, ajustes y la copia de la compra), la compra con la App Store, Game Center opcional (la ronda del récord del infinito, enviada sola si hay sesión o con «Enviar récord», y qué ronda se envió con cada cuenta), el correo de soporte y los registros de GitHub Pages.
