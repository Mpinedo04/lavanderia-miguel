# Informe de cambios — Rayo Washing (`lavanderia-miguel`)

**Fecha:** 1 de diciembre de 2026  
**Estado:** Verificado en local y publicado en `main`.

---

## 1. Bugs y errores solucionados

### Navegación, anclas y comportamiento responsive
- **Ancla `#inicio` sobre cabecera fija (`index.html`, `styles.css`):** `id="inicio"` estaba colocado en `<header class="site-header">` (`position: fixed`), impidiendo que pulsar el logo devolviera la página al principio en varios navegadores. Se ha movido `id="inicio"` a `<section class="hero" id="inicio">` con `#inicio { scroll-margin-top: 0; }`.
- **Teléfono oculto en móvil en el hero (`styles.css`):** en `@media (max-width: 560px)`, la regla `.hero-status > :last-child { display: none; }` ocultaba precisamente el enlace directo de llamada `tel:+34670607756`. Ahora se muestra en una fila completa inferior (`grid-column: 1 / -1`) con el texto *"Llamar ahora"* destacado en `--bolt`.
- **Brecha sin botón de WhatsApp entre `561px` y `820px` y solapamiento en el footer (`styles.css`):** al ocultarse `.header-cta` en `<= 820px`, el botón flotante `.mobile-whatsapp` no aparecía hasta `<= 560px` y además tapaba los enlaces legales del footer. Se ha activado `.mobile-whatsapp` desde `<= 820px` y se ha añadido `padding-bottom: 84px` en `.site-footer` para dejar margen limpio.
- **Descripciones de tarifas ocultas en móvil/tablet (`styles.css`):** `.price-line > p { display: none; }` ocultaba el uso recomendado de cada lavadora en `<= 820px`. Se ha reestructurado `.price-line` en una rejilla compacta de 2 filas para mantener siempre visibles las descripciones (*Ropa del día a día*, *Mantas y cargas medias*, *Edredones y cargas grandes*, *Mantas, camas y toallas*).
- **Regla CSS duplicada en `.dryer-offer` (`styles.css`):** se han unificado los dos bloques consecutivos de `.dryer-offer` dentro de `@media (max-width: 560px)`.

### Internacionalización (ES / EN / CA)
- **Subtítulo del header sin traducir (`index.html`, `script.js`):** `<small>Autobugaderia · Abrera</small>` quedaba fijo en catalán independientemente del idioma elegido. Ahora usa `data-i18n="brand.tagline"` (*Autoservicio · Abrera* / *Self-service · Abrera* / *Autobugaderia · Abrera*).
- **Botón del cartel de secado sin traducir (`index.html`, `script.js`):** `.dryer-poster-btn` ahora traduce `aria-label`, `data-lightbox-alt` y su nueva etiqueta visible en ES, EN y CA.
- **Traducción errónea en inglés (`script.js`):** *"local climatizado"* se traducía como *"heated space / heated premises"* (calefactado), contradiciendo *"air conditioning"*. Corregido a *"air-conditioned space / premises / waiting area"*.
- **Concordancia en catalán (`script.js`):** corregido `"Eixuga més. Esperes menys."` → `"Eixuga més. Espera menys."`.
- **Sincronización de metadatos y visor al cambiar idioma (`script.js`):** `applyLang()` actualiza ahora también `og:title`, `og:description`, `twitter:title`, `twitter:description` y, si el lightbox está abierto, refresca al instante su `alt` y pie de foto.

### Accesibilidad, lightbox, menú móvil y formulario
- **Lightbox accesible y sin recarga espuria (`index.html`, `script.js`):**
  - Añadidos `role="dialog"`, `aria-modal="true"` y `aria-label` localizado al contenedor `.lightbox`.
  - Sustituido `lightboxImage.src = ""` por `lightboxImage.removeAttribute("src")` al cerrar (evita peticiones fantasma a la URL actual).
  - Restauración automática del foco al botón que abrió el visor al cerrarlo y trampa de teclado (`Tab` / `Shift+Tab`) dentro del modal.
- **Menú móvil inaccesible al estar cerrado (`index.html`, `styles.css`, `script.js`):**
  - Añadido `aria-controls="main-nav"`, `visibility: hidden` en CSS y gestión dinámica de `mainNav.inert` en `<= 820px` para evitar tabular sobre enlaces invisibles.
  - Cierre automático al hacer clic fuera de la cabecera/menú, al ampliar la ventana por encima de `820px`, y devolución del foco al botón hamburguesa al pulsar `Escape`.
- **Formulario de WhatsApp resistente a bloqueadores de pop-ups (`index.html`, `script.js`):**
  - Comprueba el retorno de `window.open(...)`; si el navegador bloquea la ventana emergente, muestra un aviso claro acompañado siempre de un botón/enlace directo (*"Abrir WhatsApp"*) para abrirlo manualmente sin perder el texto.
  - Limpia el formulario tras abrirse correctamente y añade atributos `autocomplete` (`name` y `tel`).

### SEO, páginas legales y limpieza de marcado
- **Twitter Cards y dimensiones Open Graph (`index.html`):** añadidas las etiquetas `twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:image:alt`, `og:image:width` y `og:image:height` (documentadas en el `README.md` pero ausentes en el HTML).
- **Orden y tamaño correcto de favicons (`index.html`, `aviso-legal.html`, `privacidad.html`):** declarado primero `assets/favicon.svg?v=2` (`type="image/svg+xml"`) y después `assets/favicon.png?v=2` (`type="image/png" sizes="64x64"`), regenerando `favicon.png` a `64×64` directamente desde el nuevo SVG.
- **Páginas legales sincronizadas (`aviso-legal.html`, `privacidad.html`):** actualizadas a `styles.css?v=27` (antes `v=23`), `rayo-washing-brand-mark.svg?v=4`, subtítulo coherente en español (*Autoservicio · Abrera*) y `meta name="description"`.
- **Eliminación de `<picture>` redundantes (`index.html`, `styles.css`):** retirados los wrappers `<picture>` sin `<source>` en el hero y la foto principal del local.

---

## 2. Mejoras de estilo y UX aplicadas

- **Animaciones `.reveal` escalonadas (`styles.css`):** activadas las reglas `[data-reveal-delay="1/2/3"]` (`70ms`, `140ms`, `210ms`) que ya asignaba `script.js` pero faltaban en CSS, respetando `prefers-reduced-motion`.
- **Lightbox mejorado (`index.html`, `styles.css`, `script.js`):**
  - Transición suave de entrada/salida con `opacity`, `visibility` y escala (`0.96 → 1`).
  - Pie de foto discreto (`.lightbox-caption`) debajo de cada imagen con su descripción traducida.
  - Estado `:hover` / `:focus-visible` en el botón *Cerrar* y flechas compactas (`40×40 px`) visibles también en móvil cuando hay galería, para dejar claro que se puede deslizar o avanzar.
- **Etiqueta visual en la miniatura del cartel de secado (`index.html`, `styles.css`):** añadida la banda amarilla *"Ver cartel"* sobre `.dryer-poster-btn` y estado `:focus-visible` visible para indicar que se puede ampliar.
- **Foco accesible en inputs del formulario (`styles.css`):** añadido resplandor inferior en `--aqua` y anillo `:focus-visible` claro para navegación con teclado.

---

## 3. Nuevos SVG optimizados y regenerados

Todos los SVG han sido validados como XML estricto, con IDs únicos por archivo y versionados con cache-busting (`?v=2`, `?v=3`, `?v=4`):

| Archivo | Antes | Después | Mejoras principales |
| --- | ---: | ---: | --- |
| `assets/favicon.svg` | 20,5 KB | **4,8 KB (-77 %)** | Basado fielmente en tu estilo original (sin contenedor, 3 olas + rayo 3D rojo/amarillo), pero en `viewBox="0 0 64 64"` sin margen muerto `-20px`, sin 14 KB de metadatos C2PA y sin trazos que asomen por detrás del rayo. |
| `assets/favicon.png` | 597 B | **6,4 KB (64×64)** | Regenerado nítido a `64×64` RGBA desde el nuevo `favicon.svg`. |
| `assets/icons/rayo-washing-brand-mark.svg` | 20,5 KB | **10,6 KB (-48 %)** | Fiel a tu emblema eléctrico original: sin metadatos C2PA, encuadre ampliado (`-4 -2 136 134`), relleno rojo 3D íntegro sobre el contorno negro, chispas visibles tanto en fondo oscuro como claro, animación ligera sin `filter: drop-shadow` y soporte `@media (prefers-reduced-motion: reduce)`. |
| `assets/icons/washing-machine.svg` | 5,3 KB | **11,6 KB** | Ilustración profesional para tarjeta blanca: cajetín de detergente, display LED `O₃`, tambor perforado con palas, tirador cromado visible y cesta con ropa doblada. |
| `assets/icons/dryer.svg` | 5,3 KB | **9,8 KB** | Diseñada para la tarjeta oscura `#09141f`: aura cálida, contornos metálicos legibles sobre oscuro, display `20'`, rejilla inferior de ventilación, doble flujo de aire caliente y cesta con toallas mullidas. |
| `assets/icons/pet-washer.svg` | 5,5 KB | **11,5 KB** | Diseñada para la tarjeta amarilla `#f4df18`: reemplaza el ECG médico del display por huella + `60°`, almohadilla anatómica en el tambor, cama mullida con hueso y botella detergente *Pet Care*. |

---

## 4. Nota sobre archivos de respaldo en `assets/real/`

Al revisar el historial de Git se comprobó que el commit `959942e` (*«Restaura las imágenes de los carteles — Se conservan los archivos en assets/real aunque ya no se muestren en la web»*) conservó deliberadamente `rayo-washing-cartel-horario.{jpg,webp}` y `rayo-washing-cartel-precios.{jpg,webp}`. Por precaución **no se han borrado** ni tampoco el original `nuevoprecio_tiempo_secadora.png` (1,8 MB). Si más adelante decides eliminarlos para aligerar el repositorio, avísame antes de subir los cambios.

---

## 5. Verificaciones ejecutadas en local

- `node --check script.js` → sin errores de sintaxis.
- Validación XML de los 5 SVG (`xml.etree.ElementTree`) → todos válidos y renderizados visualmente con `rsvg-convert`.
- Comprobación automática de traducciones: las **119 claves `data-i18n*`** de `index.html` existen en los diccionarios `es`, `en` y `ca`.
- Balanceo de llaves en `styles.css` → 431 bloques balanceados sin errores.
- Comprobación de todas las rutas locales `assets/...` en `index.html`, `aviso-legal.html` y `privacidad.html` → 100 % existentes.

### Cómo probarlo en local antes de subir a GitHub

```bash
cd /home/mpinedo/.gemini/antigravity/brain/b88cedfa-85e3-4100-bf04-fb7da94d49b1/scratch/lavanderia-miguel
python3 -m http.server 8080
```

Y abrir `http://localhost:8080` en el navegador (o probar también en modo responsive móvil/tablet a `375px`, `700px` y `1280px`).
