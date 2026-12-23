# Sacra Bibbia — web de la app

Página de presentación, política de privacidad y ayuda de la app **Sacra Bibbia** (la edición
en italiano) para Android e iOS, publicada con GitHub Pages:

- Presentación: https://aruxo02.github.io/bibliawebIT/
- Política de privacidad: https://aruxo02.github.io/bibliawebIT/privacy.html
- Ayuda (URL de asistencia): https://aruxo02.github.io/bibliawebIT/aiuto.html
- Ficha para las tiendas: https://aruxo02.github.io/bibliawebIT/tienda/

La web está en italiano. Sigue la misma estructura que
[biblia-jerusalen](https://github.com/aruxo02/biblia-jerusalen), la de la app en español.

## Qué hay

| Ruta | Contenido |
| --- | --- |
| `index.html` | Presentación de la app |
| `privacy.html` | Informativa sulla privacy (la que piden Google Play y App Store) |
| `aiuto.html` | Preguntas frecuentes y contacto |
| `404.html` | Página de «no existe» |
| `tienda/` | Textos para copiar, respuestas a los cuestionarios, icono, gráfico destacado y capturas |
| `css/`, `fuentes/`, `img/` | Estilos, letras (Literata e Inter, licencia OFL) e imágenes |

Es HTML estático, sin dependencias ni compilación: se edita el fichero y GitHub Pages lo
publica en un minuto.

## Activar GitHub Pages (una sola vez)

Ahora `main` solo tiene una página «Prossimamente». Primero, lleva este contenido a `main`
(fusiona en `main` la rama `claude/web-inicial`). Después: Settings → Pages → Build and
deployment → Source: **Deploy from a branch** → Branch: **main** y carpeta **/ (root)** → Save.

La app enlaza `https://aruxo02.github.io/bibliawebIT/privacy.html` (Impostazioni › Sostieni la
manutenzione); el nombre del fichero y las mayúsculas de `bibliawebIT` no deben cambiar. Si se
renombra el repositorio, hay que cambiar también `PRIVACY_URL` en `app/config/apoyo.tsx`.

## Capturas

Hechas con la app en italiano (4.4.4), en su versión web, con Playwright: región **Italia**,
domingo **17 de enero de 2027** (II domingo del Tiempo Ordinario, ciclo B), por la tarde, sin
red. Ninguna muestra Esperienze ni Suggerimenti: la versión web no llega al servidor y no se
ponen textos inventados como si fueran de usuarios reales.

| Carpeta | Tamaño | Ficheros |
| --- | --- | --- |
| `img/capturas/` | 430 × 932 (.webp) | las nueve de abajo |
| `tienda/google-play/capturas/` | 1080 × 1920 (.png) | las nueve (Google Play admite 8: deja fuera la última) |
| `tienda/app-store/iphone-6.9/` | 1290 × 2796 (.png) | las nueve |
| `tienda/app-store/ipad-13/` | 2064 × 2752 (.png) | las nueve |

Orden: `01-inicio`, `02-biblia` (Juan 1), `03-versiculo` (Jn 1,14 con sus paralelos),
`04-laudes`, `05-lecturas`, `06-rosario`, `07-comparar` (Mt 4,18-22 y Mc 1,16-20), `08-mapa`,
`09-utilidades`. Las de Google Play se hicieron con 432 de ancho (×2,5) para que «Impostazioni»
quepa en la barra de abajo.

Falta el vídeo del servicio en primer plano (campana del silencio) que pide Google Play, grabado
con la app en italiano: ver `tienda/`.

## El nombre

La app se llama **Sacra Bibbia**. El texto es la Biblia de Antonio Martini (de dominio
público), no la *Bibbia di Gerusalemme* de EDB, que tiene derechos: la web y la ficha no usan
ese título ni «Gerusalemme». Solo el identificador del paquete
(`com.lopezotero.bibbiadigerusalemme`) lo lleva, y se ve en la dirección de la ficha de Google
Play; si se quiere otro, hay que cambiarlo antes de subir el primer .aab, porque después ya no
se puede.

## Cuando la app esté publicada

En `index.html`, cambia los dos botones «Prossimamente» por los enlaces de Google Play y del
App Store (hay un comentario justo encima que indica cómo).

Contacto: López Otero · moilopote@gmail.com
