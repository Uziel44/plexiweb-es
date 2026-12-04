# Plexiweb (es.plexiweb.app)

Landing page de Plexiweb para vender webs, con precios en USD. Sitio estático (HTML/CSS/JS), sin build y sin backend.

Es la versión internacional en español de la web argentina (`web.plexi.com.ar`): trato de tú, sin referencias a un país concreto, precios en USD, textos legales genéricos y banner de cookies con consentimiento previo. Se publica con GitHub Pages desde la rama `main` (el dominio está en `CNAME`).

## Estructura

```
index.html          punto de entrada
aviso-legal.html    aviso legal
privacidad.html     política de privacidad y cookies
terminos.html       términos y condiciones
css/style.css       estilos
css/legal.css       estilos de las páginas legales
js/script.js        carrusel/parallax, menú, banner de cookies (carga GTM solo con consentimiento)
assets/             logo, fondos y capturas del portfolio
```

## Antes de publicar: pendientes

Busca estos marcadores y sustitúyelos (`grep -rn "legal-dato" .`):

| Marcador | Dónde | Qué poner |
|---|---|---|
| `<span class="legal-dato">…` | `aviso-legal.html`, `privacidad.html`, `terminos.html` | Titular, identificación fiscal, domicilio, email, país y ciudad de jurisdicción, datos de registro si es una sociedad |
| `GTM_ID = ''` | `js/script.js` → `initCookieBanner()` | ID de tu contenedor de Google Tag Manager. Vacío = no se carga analítica |
| `assets/og-image.png` | `index.html` (Open Graph) | Imagen 1200×630 del hero (regenerar si cambia el texto) |

Los textos legales son una plantilla de partida, no asesoría legal: conviene que los revise un profesional.

## Previsualizar en local

```bash
npx serve .
# o
python -m http.server 8000
```

## Cookies

Google Tag Manager no está en el `<head>`: `js/script.js` lo inyecta solo si la persona acepta la analítica. La elección se guarda en `localStorage` (`plexiweb-es-cookie-consent`) y caduca a los 24 meses. "Aceptar" y "Rechazar" tienen el mismo peso visual y la analítica parte desactivada.

## Agregar un proyecto al portfolio

Añade otra `<a class="portfolio-card">` dentro de cualquier `.portfolio-col` de `index.html` (imagen en `assets/home/`). No hace falta tocar CSS ni JS.
