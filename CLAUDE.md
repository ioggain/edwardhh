# Sitio web personal de Edward H. H. — www.edwardhh.com

**Omar Eduardo Hernández Hernández** · Chihuahua, México
Futurista, consultor de alta dirección y comunicador.

Este repositorio contiene **únicamente** su sitio personal. No es iogga, no es
EdwCorp, no es la app.

| Proyecto | Repositorio | Dirección |
|---|---|---|
| **Sitio personal de Edward** | `ioggain/edwardhh` ← *estás aquí* | www.edwardhh.com |
| Sitio de iogga | `ioggain/iogga` | www.iogga.com |
| App de iogga (PWA) | `ioggain/iogga-app` | iogga.com |
| EdwCorp | `ioggain/edwcorp` | — |

No copies aquí archivos de esos proyectos ni empujes ramas suyas a este
repositorio.

---

## Cómo está construido

Un solo archivo `index.html` con la estructura, los estilos y el JavaScript
dentro. Sin React, sin Node, sin compilación, sin tipografías externas. Se
publica con GitHub Pages desde la rama `main`.

- **Bilingüe.** Cada texto existe dos veces, marcado por idioma:
  `<span data-l="es">…</span><span data-l="en">…</span>`. El CSS oculta el
  idioma inactivo. **Al editar un texto hay que cambiar las dos versiones.**
- **Rutas por hash.** Cada sección es un `<div class="route" data-route="…">`
  y se navega con `#/conferencias`, `#/kungfu`, etc. Al agregar una ruta nueva
  hay que registrar su título en el objeto `TITLES` del JavaScript.
- **Revelado al hacer scroll.** La clase `rv` anima un elemento al entrar en
  pantalla. Se respeta `prefers-reduced-motion`.
- **Fotos** en `assets/`, en blanco y negro que vuelve a color al pasar el
  cursor. `build-single.py` genera una copia de un solo archivo con las
  imágenes incrustadas, para compartir por correo o WhatsApp.

## Secciones

Seis apartados, en este orden y con este peso deliberado:

| Ruta | Qué contiene | Peso |
|---|---|---|
| `#/inicio` | Portada, tesis, tríada del diferenciador, credenciales | — |
| `#/servicios` | Conferencias (catálogo de 70 temas), consultoría y docencia | 30 % |
| `#/ideas` | Tesis de la traducción, 3 ensayos de prospectiva, cuaderno de ideas | 30 % |
| `#/trayectoria` | Carrera, formación, certificaciones y principios de trabajo | 20 % |
| `#/proyectos` | iogga, EdwCorp, OMAH Kung Fu | 10 % |
| `#/raiz` | Fe, kung fu, música, plantas | 10 % |
| `#/contacto` | WhatsApp, correo, LinkedIn y formulario | — |

Los ensayos viven en rutas propias (`#/futuro/tres-relojes`,
`#/futuro/decada-atencion`, `#/futuro/regreso-del-oficio`) y regresan a
`#/ideas`.

**No volver a multiplicar los apartados.** Él pidió expresamente menos
secciones: su filosofía es que lo verdaderamente intuitivo no necesita manual.
Antes de crear una ruta nueva, buscar dónde encaja en las seis existentes.

## Tono y contenido

El sitio proyecta visión internacional, no currículum. Editorial y
cinematográfico: negro profundo, serif grande, latón como acento, verde jade
solo en Kung Fu. Nada de lenguaje motivacional ni de consultora genérica.

Su diferenciador declarado es **visión + experiencia + comunicación**, y su
tesis propia es **la teoría de los tres relojes** (la tecnología corre, la
organización camina, la persona respira).

### Regla de voz: humildad (obligatoria)

Él pidió expresamente que **no se note presunción en ningún texto**. La regla
es pasar del *yo hago* al *el oficio consiste en*:

- Los titulares van en **infinitivo**, no en primera persona:
  «Ejecutar, no sólo opinar», no «He ejecutado».
- Las capacidades se enuncian de forma **impersonal**: «se diseña», «ahí se
  aprende», «el oficio consiste en», «de ahí salen los seminarios».
- Nada de compararse con otros ni de descalificarlos: se dice «el oficio no
  consiste en repetir informes de consultoras», no «yo no repito informes».
- Los logros se enuncian como **hechos verificables**, no como méritos:
  fechas, instituciones, grados, cargos. El dato habla solo.
- **Excepción:** en los ensayos de `#/futuro/*` y en la sección «La raíz» la
  primera persona sí es natural, porque ahí escribe y confiesa, no se vende.

Antes de dar por buena una frase nueva, leerla en voz alta: si suena a que
está presumiendo, se reescribe.

La sección «La raíz» declara su fe cristiana como algo que **une y no separa**.
Al tocarla, mantener ese tono: firme, sin predicar, sin excluir a nadie.

Distinción que él pide sostener siempre: **religión** con minúscula es lo que
construyó el hombre (estructuras, marcas, denominaciones, sucursales);
**Religión** con mayúscula es la del amor, definida en Santiago 1:27. Pertenece
a una comunidad cristiana sin nombre, sin bandera y sin sucursales, en Chihuahua
y en México, en comunión con una iglesia en Chile y con hermanos en Argentina,
Miami y otros países. No mencionar denominaciones ni figuras públicas.

**Kung Fu:** el linaje que aparece en `#/kungfu` es real y verificable
(Ed Parker y James Wing Woo → James Ibrao → Ever Chaparro Mendoza →
Dr. José Guadalupe Becerril López → Edward). No inventar grados ni fechas.
Instagram del proyecto: https://www.instagram.com/omahkungfu/

## Marca

El logotipo es un monograma de dos **H** giradas 45° y entrelazadas
(Hernández Hernández), acompañado del wordmark «edwardhh».

- `assets/logo-edwardhh.png` — lockup completo. Va en la barra superior y
  lleva al inicio. **Decisión del cliente:** en el sitio se usa el logotipo
  completo, sin texto al lado.
- `assets/logo-simbolo.png` — sólo el símbolo, blanco sobre transparente.
- `assets/favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`,
  `icon-512.png` — el símbolo montado sobre un cuadro oscuro redondeado,
  porque siendo blanco desaparecería en pestañas de tema claro.

El nombre sigue estando en el `<title>`, en el `alt` del logotipo y en los
encabezados, así que retirarlo de la barra no le quita señal a los buscadores.

## Formulario de contacto

El botón «Enviar mensaje» del formulario (`#/contacto`) ya no abre el
cliente de correo del visitante: envía los datos por `fetch` (POST,
`mode: "no-cors"`) a un **Google Apps Script** desplegado como aplicación
web, que:

1. Agrega una fila a la hoja de Google **«Contactos edwardhh.com»** (vive
   en el Drive personal del cliente, no en este repositorio).
2. Manda un correo con los datos ya formateados a `edward@edwardhh.com`.

Campos del formulario: nombre, empresa, necesidad (obligatorios) y correo,
WhatsApp (**opcionales**, marcados así en la propia etiqueta). No hay campo
de fecha ni de ciudad — se quitaron porque no aplican a todas las opciones
del menú «¿Qué necesita?» (un ensayo de fe no tiene fecha de evento).

Botones: **«Enviar»** (estilo `.btn` primario) es la opción principal y
manda al Apps Script. **«Enviar por WhatsApp»** (`.btn wa`, verde) es el
complemento, a la derecha — abre WhatsApp con el mismo contenido.

La URL del servicio está escrita directamente en `index.html`
(constante `SHEETS_URL`, dentro del `<script>` final). Es la URL pública de
implementación de Apps Script — no es un secreto que deba ocultarse, pero
si el cliente la redespliega desde Google (nueva versión del script), hay
que actualizar esa constante con la URL nueva.

Si la conexión falla (sin internet, el script se borra, etc.), el botón
cae de vuelta a abrir `mailto:edward@edwardhh.com` con el mensaje ya
redactado — igual que se comportaba antes. El botón de WhatsApp no cambió.

**No hay backend propio.** El sitio sigue siendo estático; Apps Script es
la única pieza que vive fuera de este repositorio, y es del cliente, no
nuestra — no se puede probar su envío real desde una sesión sin salida a
internet; se verifica interceptando la llamada de red con Playwright.

## Datos de contacto

- Calendly `https://calendly.com/eduardohh` — para quien prefiere agendar
  sin escribir. Enlazado en cuatro lugares:
  1. Botón «Agendar una conversación» de la portada (antes solo llevaba a
     `#/contacto`, ahora abre Calendly de verdad).
  2. Línea propia en «Directo» (`#/contacto`), entre WhatsApp y Correo.
  3. Tercer botón del formulario de contacto, junto a «Enviar» y «Enviar
     por WhatsApp» (estilo `.btn ghost`, flecha ↗ de salida).
  4. Tarjeta ancha (`grid-column:1/-1`) al final de «Programas» en
     `#/servicios`, como «Sesión de consultoría · 1 hora» — la entrada de
     bajo compromiso frente a los tres programas de meses.
- WhatsApp **+52 614 216 8738** → `wa.me/526142168738`
- Correo `edward@edwardhh.com` — cuenta real en Zoho Mail, activa desde
  agosto de 2026. Alias pendientes de crear en Zoho: `agenda@`, `hola@`.
- LinkedIn `/omareduardohh`

## Antes de dar por terminado un cambio

Revisar que las dos versiones de idioma quedaron iguales de actualizadas, que
no hay imágenes rotas y que no aparece desbordamiento horizontal en móvil.

## Trayectoria: "ver más"

Las cinco entradas más antiguas del stack de carrera (CENALTEC, Jabil
Academy, Lightbourn Research, La Salle, NASA/Conecta/CANACO/Coparmex)
viven dentro de `<div id="cvMore" hidden>` y se revelan con el botón
`#cvMoreBtn`. El div lleva su propio `display:grid; gap:...` igual al de
`.stack`, porque envolverlas les habría quitado el espaciado del padre.
Al abrir, el JS agrega `.in` a mano a los `.rv` internos (nunca los vio el
IntersectionObserver por estar `hidden`).

Si se agrega una entrada nueva y reciente (como la de UTCH · Docente de
maestría, 2026), va **antes** de este bloque, en la parte siempre visible.

## Aplicaciones con IA

Dentro de `#/proyectos`, tras OMAH Kung Fu: tres tarjetas sin logo ni
enlace (Process Studio, KABED, Control Tower) — aplicaciones construidas
con inteligencia artificial, más pequeñas que iogga/EdwCorp/OMAH y sin
foto todavía. Si alguna consigue una URL pública, se le agrega un
`btn-row` como a las demás.

## SEO técnico

`favicon.ico` (multi-resolución, generado desde `assets/icon-512.png`) vive
en la raíz para que cualquier crawler u herramienta que lo busque por
convención lo encuentre, además de los `<link rel="icon">` en el `<head>`.
Si el símbolo de marca cambia, hay que regenerar este archivo también, no
solo los PNG de `assets/`.

El `Person` en JSON-LD lleva `worksFor` (Axys Global, UTCH, iogga, EdwCorp)
y un `knowsAbout` amplio a propósito, con los términos por los que se
quiere aparecer en buscadores: conferencista, consultoría, gestión de
proyectos, kung fu, defensa personal, automatización de procesos. Si se
agrega un rol o proyecto nuevo de peso, conviene sumarlo también aquí, no
solo en el texto visible.

`robots.txt` y `sitemap.xml` viven en la raíz. El sitemap lista **una sola
URL**, la raíz (`https://www.edwardhh.com/`) — no una por sección. Es
deliberado, no un descuido: el sitio navega por rutas de hash
(`#/servicios`, `#/contacto`...), y un fragmento después de `#` nunca llega
al servidor ni lo indexa Google como página aparte. Poner `#/servicios` en
el sitemap no serviría de nada. Si algún día se necesita que cada sección
tenga su propia URL indexable, hay que migrar de rutas de hash a rutas
reales (History API + páginas de respaldo en el servidor), lo cual es un
cambio de arquitectura, no un ajuste del sitemap.

Al actualizar contenido de forma importante, conviene refrescar la fecha
`<lastmod>` de `sitemap.xml`.

## Dominio

El sitio se publica hoy en `ioggain.github.io/edwardhh/`. Para conectar
**www.edwardhh.com** hay que crear un archivo `CNAME` en la raíz con ese
dominio (el contenido está guardado en `CNAME.txt`) y apuntar el registro
CNAME de `www` a `ioggain.github.io` en GoDaddy.
