# Sell Easy · Sitio web

Sitio estático (HTML + CSS + JS, sin build ni dependencias) de Sell Easy: agentes de IA para marcas de moda y retail. Diseñado por Mera Vuelta Studio.

## Estructura

```
index.html            Página completa (secciones con ids: #agentes, #espacio, #inventario, #planes, #recursos, #contacto…)
assets/css/styles.css Estilos (tokens de color en :root; tema claro vía html[data-theme="light"])
assets/js/main.js     Interacciones: chat del hero, espacio de trabajo, vinilo, planes, idioma ES/EN, tema, WhatsApp
assets/img/           Imágenes (lobos, logos, fotos de prendas, avatares)
```

## Probar en local

Usa un servidor local (los logos usan `mask-image`, que no carga abriendo el archivo con doble clic):

```bash
python3 -m http.server 8000   # o: npx serve
# abrir http://localhost:8000
```

## Publicar

Cualquier hosting estático sirve; no hay paso de compilación.
- **Vercel / Netlify:** importar el repo, framework "Other", directorio raíz `/`, sin build command.
- **GitHub Pages:** Settings → Pages → rama `main`, carpeta `/ (root)`. (Ya incluye `.nojekyll`.)

## Cosas que editar (en `assets/js/main.js` e `index.html`)

| Qué | Dónde |
|---|---|
| Enlace de Calendly (activa la tarjeta de agendar) | `var CAL='';` en `main.js` |
| Número de WhatsApp (573103572368) | buscar `wa.me/` en `index.html` |
| Instagram | `@selleasy.ia`, `@built.bybros`; el footer apunta a `instagram.com/selleasy.ai` (revisar cuál es el correcto) |
| Enlaces `href="#"` (legales, artículos, login) | `index.html`: son placeholders hasta definir destino |
| Textos EN | diccionario `D` (ES→EN, coincidencia exacta del texto) en `main.js`; todo texto nuevo en español necesita su par EN |
| Fotos de prendas del panel | clases `.gi-*` en `styles.css` (son fotos de ejemplo; reemplazar por propias si el origen no es libre) |

## Notas

- Fuentes desde Google Fonts (Plus Jakarta Sans, Inter, JetBrains Mono).
- Idioma y tema se guardan en `localStorage` (`se-theme`).
- Todos los datos del espacio de trabajo son ilustrativos ("Mi marca").
- Pendiente de diseño: lobo de Logística en alta resolución, página de artículo y destinos de los botones.
