# ⚙️ WEROAD_OS — Brand, UX & Design System
**Clasificación:** Confidencial / Core Architecture · **Nivel:** Experto
**Objetivo:** Sistematizar el "caos controlado" de WeRoad en un framework replicable — para UI, código y prompting de IA — que se pueda **portar a cualquier proyecto propio** (Celestina Viajera, TripCash, lo que venga) manteniendo la misma lógica de negocio y psicología de usuario, con piel visual distinta.

**Metodología de esta versión:** completado a partir de (1) los tokens que ya tenías definidos, y (2) auditoría visual real de weroad.es con muestreo de color a nivel de píxel, sobre estas pantallas: homepage, ficha de viaje (Sri Lanka 360°), **listado de turnos/fechas** (Nápoles Weekend) y **flujo de checkout — paso "Reserva base"** (Nápoles Weekend). Todo lo que viene de esa auditoría está marcado `✅ CONFIRMADO`. Lo que es estimación visual (radios, sombras, spacing exacto) está marcado `〜 ESTIMADO` porque no tengo acceso al CSS real. Nada está inventado sin marcar, como manda tu propia regla de oro.

**v1.1 — añadido:** patrón de fila de turno (clave para Celestina Viajera), stepper de checkout, counter input, checkbox de opción/suplemento, callout legal amarillo (nuevo, distinto del teal), sidebar de resumen de pedido, estado de botón deshabilitado, header "modo checkout" despojado, y un tercer color funcional (azul de enlace informativo) que no estaba documentado.

---

## 0. FILOSOFÍA DEL SISTEMA

WeRoad no vende viajes de catálogo. Vende **honestidad + pertenencia + FOMO sano**. Todo el sistema visual está al servicio de tres tensiones que hay que resolver en cada pantalla:

1. **Confianza rápida** — el usuario tiene que creerse el precio, la nota y el testimonio en 2 segundos (por eso el diseño no adorna: subraya).
2. **Fricción cero para pagar, fricción real para entender** — el checkout es invisible; el contenido (itinerario, incluido/no incluido, bote) es denso a propósito.
3. **Prueba social constante, nunca genérica** — no hay un solo módulo de la home sin una cara, una edad, una cifra o una estrella real.

Esto no es un moodboard. Es una **capa de leyes de comportamiento** + una **capa de tokens visuales**. Cuando adaptes esto a otro proyecto, las leyes de comportamiento viajan siempre contigo; los tokens visuales son la parte que puedes "reskinnear".

---

## 1. 🧮 DESIGN TOKENS

### 1.1 Color System

```css
/* NÚCLEO — ✅ confirmado por muestreo de píxel en banner, CTA, corazón activo */
--wr-core-black:      #121212;   /* fondo footer real medido: #151515, redondea a tu token */
--wr-accent-coral:    #FF4757;   /* EXACTO — banner, CTA primario, wishlist activo, precio tachado no, badge urgencia */
--wr-bg-canvas:       #F8F9FA;   /* fondo base fuera de tarjetas */
--wr-white:           #FFFFFF;   /* tarjetas, fondo de bloques de contenido */
--wr-ui-border:       #E0E0E0;   /* líneas de separación, bordes de card sutiles */
--wr-text-body:       #333333;

/* SECUNDARIO — ✅ confirmado, es el hallazgo importante que faltaba en tu doc */
--wr-accent-teal:     #4A7C82;   /* precio "Desde X€", % descuento, ribbon "Novedades", texto de confianza */
--wr-teal-pale-bg:    #F1FAF9;   /* fondo de cajas informativas (ej. "este itinerario tiene 2 versiones") */
--wr-teal-pill-bg:    #E8F4F8;   /* fondo de pill de descuento junto al precio */

/* FUNCIONAL */
--wr-success-check:   #1B8A5A;   /* checks de "qué está incluido" */
--wr-danger-x:        #E24B4B;   /* cruces de "qué no está incluido" */
--wr-trustpilot-green:#00B67A;   /* SOLO para estrellas de Trustpilot — no es tuyo, es del proveedor, no lo reutilices en tu propia UI */
--wr-info-bg-blue:    #E8F2FB;   /* 〜 estimado — fondo de sección FAQ, azul muy pálido */
--wr-link-blue:       #5488F6;   /* ✅ confirmado — NUEVO. Enlaces informativos con implicación de dinero/logística: "Reserva con 0€. Se cargarán 100€ al confirmarse", "¿En qué consiste?". Distinto del teal: el teal es "dato de confianza cerrado", el azul es "esto es un enlace, hay más info si tocas aquí". */

/* CALLOUT LEGAL / COBERTURA — ✅ confirmado, NUEVO, tercer tipo de caja informativa */
--wr-callout-legal-bg:     #FCF7EF;   /* crema muy pálido */
--wr-callout-legal-border: #F0DFC4;   /* 〜 estimado, borde sutil a juego */

/* ESTADOS DE PRECIO */
--wr-price-strike:    #9AA0A6;   /* precio tachado (antes del descuento) */

/* ESTADOS DE TURNO/DISPONIBILIDAD — ✅ confirmado en listado de fechas */
--wr-status-disponible-icon: #4A7CFF;  /* icono calendario azul, check "Disponible" */
--wr-status-confirmado-icon: #68C158;  /* icono pulgar arriba verde, "Confirmado" */
--wr-month-pill-bg:   #262626;   /* separador de mes en el listado de turnos, casi negro */

/* ESTADO DESHABILITADO */
--wr-disabled-bg:     #BDBDBD;   /* botón CTA deshabilitado hasta que el form es válido */
--wr-disabled-text:   #FFFFFF;
```

**Regla de oro de color que no estaba en tu versión anterior:** el rosa/coral **no se usa para precios ni para "todo va bien"**. Se reserva exclusivamente para *acción/conversión/urgencia real* (CTA de reservar, banner de descuento, corazón de favorito activo). El teal es el color de "esto es un dato de confianza, tranquilo". Si mezclas los dos roles, rompes la jerarquía psicológica que hace que el rosa siga funcionando como disparador de acción y no se queme por sobreuso.

### 1.2 Tipografía (Escala Modular Poppins)

```css
--wr-font-family:     'Poppins', sans-serif;

--wr-font-h1:         800 (ExtraBold), 32px/1.1, letter-spacing: -1px;   /* titulares hero */
--wr-font-h2:         700 (Bold), 24px/1.2;                              /* headers de sección, en negro — NO en rosa por defecto (ver 1.1) */
--wr-font-h3:         700 (Bold), 18-20px/1.3;                           /* títulos de card */
--wr-font-p:          400 (Regular), 16px/1.5, color: var(--wr-text-body);
--wr-font-small:      400 (Regular), 13-14px/1.4, color: #666;           /* metadatos: días, fechas, notas */
--wr-font-price:      700 (Bold/SemiBold), 16px, color: var(--wr-accent-teal);
--wr-font-badge:      600 (SemiBold), 12-13px, uppercase opcional;
```

✅ Confirmado en vivo: los H2 de sección ("¿Por qué WeRoad?", "Itinerario", "Qué está incluido") van **siempre en negro**, nunca en rosa — corrige tu nota anterior de "H2 en color rosa", no es así en producción actual.

### 1.3 Spacing & Radius 〜 ESTIMADO (visual, no DevTools)

```css
--wr-radius-card:     14-16px;    /* imágenes de card, contenedores de feature */
--wr-radius-pill:     999px;      /* botones CTA, chips, badges, avatares */
--wr-radius-input:    12px;       /* buscador */
--wr-space-section:   64-96px vertical entre secciones grandes */
--wr-space-card-gap:  16-20px horizontal entre cards de un carrusel */
--wr-shadow-card:     0 2px 8px rgba(0,0,0,0.06);   /* sombra sutil, casi imperceptible */
--wr-shadow-float:    0 4px 16px rgba(0,0,0,0.10);  /* buscador flotante sobre hero, card de precio sticky */
```

---

## 2. 🧠 UX PSICOLÓGICO: "LA INTERFAZ DEL PEAJE"

El usuario de WeRoad odia la fricción al pagar, pero **necesita la fricción en el contenido** para creérselo. Esto ya lo tenías. Aquí está el resto del modelo, con evidencia real de la web:

### 2.1 Regla de la Honestidad Brutal (Anti-Catálogo)
Si el día 4 incluye un madrugón, la UI no lo esconde. Se destaca. ✅ Confirmado en la ficha de Sri Lanka: la sección "Qué no está incluido" usa cruces rojas explícitas y frases secas ("todos los extras que quieras comprar y que consigas meter en la mochila") — no hay eufemismo. Lo mismo en la home, la FAQ "¿El vuelo está incluido?" responde con un NO directo en la primera línea, y luego explica el porqué como ventaja, no como excusa.

**Patrón de escritura:** dato duro primero, framing positivo después. Nunca al revés.

### 2.2 Prueba Social Nunca Genérica
✅ Confirmado: cero testimonios anónimos. Cada cita lleva nombre + edad ("Gloria, 28"), o nombre + fecha + nº de opiniones Trustpilot visible siempre en el header de la sección de reviews (4.7/5 · 18.724 opiniones). El contador "Más de 300.000 WeRoaders" aparece repetido en al menos 2 puntos distintos de la home — la cifra se repite porque es el ancla de confianza más fuerte que tienen.

**Aplica a Celestina Viajera:** por eso tu regla de "el contador público sale SOLO de tu tabla interested_destinations, nunca de WeRoad" es exactamente esta misma ley — la cifra tiene que ser tuya y verificable, no prestada.

### 2.3 Carga Cognitiva Reducida + Jerarquía de Color de Botón
✅ Confirmado: hay dos niveles de CTA, no uno:
- **CTA primario (rosa, pill, sólido):** "Salidas y Precios", el buscador. Una sola acción por pantalla que mueve dinero o reserva.
- **CTA secundario (negro, pill, sólido):** "Lee todas las FAQ". Acción de exploración, no de conversión.
- **CTA terciario (outline, texto):** "Comparar", "Compartir", "Mostrar menos". Utilidad, cero jerarquía visual.

Nunca hay dos botones rosas compitiendo en la misma vista. Si tienes dos acciones importantes, una es rosa y la otra es negra — así el ojo no duda.

### 2.4 El Sistema de "Confianza sin Bloqueo" (Reserva sin preocupaciones)
✅ Confirmado: un grid de 4 tarjetas (Reserva con 0€ / Cambios gratis / Máxima Flexibilidad / Paga a plazos) reduce la ansiedad de "me la voy a jugar con esta gente" justo antes de la FAQ y el testimonio — es decir, se coloca deliberadamente como **puente entre "quiero" y "me fío"**. Una de las 4 tarjetas lleva una cinta diagonal ("¡Novedades!") en teal oscuro para señalar que algo cambió recientemente sin gritarlo en rosa (el rosa se guarda para conversión, ¿recuerdas la 2.3?).

**Regla replicable:** cualquier página que pida un compromiso (reservar, pagar el bote, unirse a un turno) necesita este bloque de "por si te preocupa X" justo antes del cierre — no al principio, porque antes no hay ansiedad que calmar.

### 2.5 El Dot-Scale de Encaje ("¿Este viaje es para mí?")
✅ Confirmado, es un patrón que no tenías documentado y es de los más fuertes de la web: en vez de texto, cada viaje se puntúa con escalas de puntos (●●●○○) en ejes como *Fiesta y Nightlife*, *Relax*, *Esfuerzo físico*, *Naturaleza y aventura*. Es autoevaluación honesta sin adjetivos — el usuario decide si encaja, WeRoad no se lo vende con humo.

**Aplicación directa a tu negocio:** esto es oro para Celestina Viajera. En vez de escribir "viaje intenso" o "viaje relajado" en las cards, podrías usar el mismo dot-scale (esfuerzo físico, ritmo, social) — es más honesto, más rápido de leer, y es exactamente la voz WR que ya adoptaste.

### 2.6 Fricción Informativa con Caja Suave (no con negrita agresiva)
✅ Confirmado: cuando hay una excepción o nota importante dentro de un bloque largo de texto (ej. "este itinerario tiene dos versiones, verano e invierno"), no se pone en rojo ni en mayúsculas — se mete en una caja de fondo teal pálido (`--wr-teal-pale-bg`), sin borde, con el texto clave en negrita dentro del párrafo. Es fricción informativa sin ansiedad.

**Distinto de tu badge neobrutalista `⏰ 04:00 AM - DOLOR NECESARIO`:** ese patrón (fondo negro, texto blanco) SÍ existe en la marca, pero está reservado para cosas que duelen de verdad (madrugones, tramos duros), no para matices informativos. No confundir los dos niveles de fricción: **caja teal pálida = "ojo, dato importante"**, **badge negro = "esto va a doler, pero es el peaje"**.

---

## 3. 🧩 LIBRERÍA DE COMPONENTES (patrones reales, no inventados)

### 3.1 Destination Card (el componente más repetido de toda la web)
```
┌─────────────────────────┐
│ [imagen 4:3, radius 14] │ ♡ (círculo blanco, esquina sup. dcha)
│  6 días        ★ 4.7    │ ← overlay inferior-izq sobre la imagen, pill translúcida
└─────────────────────────┘
Título en 2 líneas máx, bold, negro
Desde 709 € ~~749 €~~  [-5%]   ← precio en teal, tachado gris, badge % en pill azul pálido
```
Estado "favorito activo" = corazón relleno en `--wr-accent-coral`.
Uso: cualquier grid de "viajes/turnos disponibles" en Celestina Viajera debería clonar exactamente esta estructura — ya la reconoce el ojo de cualquier persona en tu red que haya mirado WeRoad alguna vez.

### 3.2 Feature Grid con Ribbon
4 columnas, fondo blanco, borde `--wr-ui-border` muy sutil, icono lineal negro arriba, título bold, descripción en gris. Una tarjeta puede llevar una cinta diagonal `--wr-accent-teal` oscuro en la esquina superior derecha para señalar novedad — nunca rosa.

### 3.3 Info Callout Box
Fondo `--wr-teal-pale-bg`, sin borde, radius suave, texto normal con negrita en la frase clave, puede llevar un link subrayado dentro del mismo párrafo. Para "dato importante que no es una alerta".

### 3.4 Checklist Incluido / No Incluido
- Incluido: grid 2 columnas, icono + check verde + texto con negritas en palabras clave + a veces link subrayado a detalle (ej. límites del seguro).
- No incluido: 1 columna, cruz roja + texto seco, sin adornos.
- Ambos cierran con un botón pill outline "Mostrar todos los N incluidos" / "Mostrar menos".

### 3.5 Fondo Común / Bote — patrón de redacción, no de tabla
✅ Confirmado: en la ficha de viaje, el bote NO se explica con tabla. Se explica en un párrafo corrido con negritas en los datos duros ("actividades y servicios no incluidas que **TODOS los miembros del grupo acuerden**", "rondará los **250€**", "**podría ser necesario incrementarlo**"). Guárdalo para cara al cliente (Guía Pax); tu Tabla Maestra interna sigue siendo tabla porque es una herramienta operativa, no un texto de venta — no lo confundas.

### 3.6 FAQ Accordion
Fondo de sección azul pálido (`--wr-info-bg-blue`), items en pills blancas redondeadas apiladas con separación, solo la pregunta visible en negrita hasta abrir. Cierra con CTA negro "Lee todas las FAQ" + cluster de 2-3 avatares circulares + "¿Tienes alguna duda? Contáctanos" en link subrayado.

### 3.7 Sticky Price Card (ficha de viaje)
Card blanca flotante con sombra `--wr-shadow-float`, título repetido, duración, precio con tachado + badge % teal, CTA rosa grande "Salidas y Precios", corazón outline al lado, línea de confianza pequeña debajo ("Reserva con 0€ · Cambio gratis · Pagos sin intereses") — repite el bloque 2.4 en miniatura, pegado a la decisión de compra. Nunca separes la reafirmación de confianza del botón de conversión.

### 3.9 Fila de Turno / Fecha (el componente que más te interesa para Celestina Viajera)
✅ Confirmado en el listado de turnos de "Nápoles Weekend". Estructura exacta:

```
[Separador de mes — pill negra full-width, texto blanco]  "Diciembre 2026"

┌───────────────────────────────────────────────────────────────────────┐
│ 05    📅 05 dic 2026 ──→ 07 dic 2026 ↗   [icono estado] Disponible ⓘ   Total  299€ -5%   [Ver turno]│
│ DIC   sábado              lunes                                        284 € ⓘ           │
│       (fecha grande,      Reserva con 0€. Se cargarán                                     │
│        bold, 2 líneas)    automáticamente 100€ al confirmarse. (link azul)                │
│                                                                          [Avísame] [Guardar]│
│       👥 Edad abierta ⓘ                                                                    │
└───────────────────────────────────────────────────────────────────────┘
   ↳ si el turno ya tiene gente apuntada: franja gris clara pegada abajo de la card,
     con avatar(es) circulares + "1 WeRoader ⌄" — esto es el contador de interesados/confirmados
     que en tu sistema equivale a interested_people / interested_destinations.
```

**Reglas de estado que aplican directo a tu lógica de Alerta A / Alerta B:**
- **Disponible** (aún no confirmado): icono calendario **azul** (`--wr-status-disponible-icon`), texto "Disponible", y debajo el aviso en **azul enlace** sobre cómo se cobra la reserva (0€ ahora, 100€ al confirmarse). Esto es honestidad financiera *antes* de que tú pidas nada — corresponde exactamente a tu jerarquía "TBD hasta que esté confirmado".
- **Confirmado**: icono **pulgar arriba verde** (`--wr-status-confirmado-icon`), y aparece el rango de edad real del grupo ("Edad 25-35") en vez de "Edad abierta" — la confirmación desbloquea información más precisa, nunca al revés.
- Cada fila lleva **3 acciones, jerarquía clara**: CTA primario rosa "Ver turno" (ancho fijo, domina), y dos secundarios en outline del mismo tamaño entre sí — "Avísame" (campana, watchlist) y "Guardar" (corazón, favorito). Nunca hay un cuarto botón; si necesitas más acciones, van dentro de la ficha del turno, no en la fila.
- El precio repite el patrón ya documentado en 3.1: tachado gris + badge % + cifra final en **teal**, nunca en rosa.

**Traducción directa a tu portal:** esta es literalmente la estructura que necesitas para las filas de turno en modo *fecha cerrada* — el badge de tres tiers que ya tenías decidido a nivel de fila (no de card) encaja aquí sin fricción: Disponible = azul, Confirmado = verde, y tu tercer estado (Alerta A "sin coordinador todavía") podría heredar un icono en tu color de acción/urgencia para diferenciarlo del resto.

### 3.10 Checkout Stepper
✅ Confirmado. Barra de 4 pasos ("Reserva base · Detalles Viajeros · Datos de la cuenta · Pago") con un punto encima de cada label:
- Paso activo: punto **coral relleno**, label en **negro bold**, línea inferior de esa zona ligeramente marcada.
- Pasos futuros: punto gris hueco pequeño, label en gris, sin peso.
- No hay checkmarks en pasos completados en esta captura — es lineal, no retrocede visualmente. Si añades esa señal en tu propio flujo (ej. TripCash), un check verde discreto es coherente con el resto del sistema (3.4).

### 3.11 Counter Input (Stepper de cantidad)
✅ Confirmado, para "¿Cuántas personas viajan?": círculo outline en **teal** con `−` / `+`, número grande bold centrado entre ambos, label superior en mayúsculas pequeñas con icono de persona ("MUJER" / "HOMBRE"). El botón `−` se ve deshabilitado (gris muy claro) cuando el valor está en 0 — no desaparece, se apaga. Debajo del título de la pregunta, un link de texto pequeño subrayado ("Por qué preguntamos el género") ofrece contexto opcional sin obligar a leerlo — mismo patrón que "¿En qué consiste?" en 3.12.

### 3.12 Checkbox de Opción / Suplemento
✅ Confirmado, dos variantes en la misma pantalla:
- **Incluido (gratis):** checkbox cuadrado outline + título bold + descripción en gris debajo, sin precio a la derecha porque no cuesta nada extra ("No tengo problema con que mi habitación sea mixta", "Sí, ayudadme con el vuelo (es gratis)").
- **De pago (suplemento):** mismo checkbox + título + descripción + link teal "¿En qué consiste?" + precio en bold negro alineado a la derecha ("+ 59 €", "+ 299 €").

La diferencia visual entre "esto es gratis" y "esto cuesta" es solo la presencia o no del precio a la derecha — no hay badge, no hay color distinto. Es deliberadamente austero: no dramatiza el upsell.

### 3.13 Callout Legal / de Cobertura (nuevo tercer tipo de caja)
✅ Confirmado — no lo tenías documentado y es distinto del callout teal de la sección 3.3:

| | Callout teal (3.3) | Callout legal (nuevo) |
|---|---|---|
| Fondo | `--wr-teal-pale-bg` | `--wr-callout-legal-bg` (crema) |
| Uso | Matiz de contenido/itinerario ("este viaje tiene 2 versiones") | Cobertura, seguros, condiciones legales que el usuario debe saber pero no elegir |
| Tono | Informativo neutro | Ligeramente más formal — es la letra pequeña importante, no un tip |

Ejemplo real: "Seguro médico y de equipaje incluido" — título bold, párrafo con un link subrayado ("Encontrarás más información aquí") y una frase de excepción al final ("Si por cualquier motivo deseas aumentar tu nivel de cobertura..."). Mismo patrón de redacción que el bote (3.5): dato duro, luego la puerta de salida para quien necesite más.

**Aplicación a tu Guía Pax:** el seguro médico y las condiciones de cancelación de tus propias fichas deberían ir en este callout crema, no en el teal — así el usuario aprende a distinguir "esto es un tip" de "esto es letra importante" solo por el color, sin tener que leer todo.

### 3.14 Sidebar de Resumen de Pedido (checkout)
✅ Confirmado, dos cards apiladas + bloque de ayuda, todo sticky a la derecha del formulario:
1. **Card "Tu viaje":** label pequeño gris "TU VIAJE", título bold, precio grande debajo, separador, luego fechas de ida/vuelta en 2 columnas ("DE" / "A") con ciudad, y el badge de estado (📅 DISPONIBLE) igual que en 3.9 pero sin icono de color, en gris.
2. **Card de confianza:** lista vertical de 3 líneas con icono + texto, sin bordes internos, replica el bloque 2.4 en miniatura (Cambio viaje gratis · Reserva con 0€ · Pagos sin intereses).
3. **Bloque de ayuda:** fuera de cualquier card, centrado, "¿Necesitas ayuda?" + link teal "Pregunta a un experto".

**Regla:** en cualquier flujo de pago/checkout de tus propios proyectos (TripCash, Celestina Viajera si algún día cobra), replica esta jerarquía de 3 bloques — resumen con precio, reafirmación de confianza, salida de emergencia a soporte humano. Nunca mezcles los tres en una sola card.

### 3.15 Header "Modo Checkout"
✅ Confirmado: en el flujo de pago desaparece la navegación completa (Fechas/Destinos/Tipos de viaje/Ofertas...). Solo queda: logo + selector de moneda (EUR) + botón outline "Contáctanos". Cero distracciones, cero tentación de irse a otra pantalla. Aplica igual a cualquier flujo de conversión tuyo: cuando el usuario ya decidió, el header dejar de vender y pasa a "acompañar".

### 3.16 Estado Deshabilitado
✅ Confirmado: el CTA "Continúa" pasa a gris sólido (`--wr-disabled-bg`) con texto blanco cuando el formulario no es válido (0 personas seleccionadas). No se oculta, no se quita opacidad parcial — cambia de color por completo a un gris neutro que no compite con nada. Aplica a cualquier botón primario tuyo: el estado deshabilitado nunca es "rosa apagado", es un gris que deja claro que ahora mismo no es una opción de acción.

### 3.17 Breadcrumb + Metadata Row
`🏠 > Viajes > Asia > Sri Lanka` en gris con chevrons, debajo el H1, debajo una fila con duración · noches · estrellas Trustpilot (verdes, no coral) + nº opiniones, alineado a la derecha "Comparar" y "Compartir" en outline.

---

## 4. 🗣️ VOZ Y CONTENIDO (cómo se conecta con el diseño)

Esto ya lo tenías en tu Archivo 3 del proyecto Cordi — aquí solo lo que el diseño confirma que se respeta al pie de la letra:

- **Titulares de sección son preguntas directas o afirmaciones cortas**: "¿Por qué WeRoad?", "¿Este viaje es para mí?", "Reserva sin preocupaciones". Nunca "Descubre nuestra propuesta de valor" ni nada corporativo.
- **El dato duro va en negrita dentro de la frase**, no en tabla, cuando el contenido es cara al cliente.
- **Las cifras se repiten** (300.000 WeRoaders, 4.7/5) porque repetir un ancla de confianza no cansa, refuerza.
- **Nunca "mágico", "inolvidable", "conectar"** — se confirma: ni una sola vez aparece en toda la home ni en la ficha de viaje auditadas.

---

## 5. 🪄 CAPA DE ADAPTACIÓN MÁGICA (para portar esto a otros proyectos)

Esta es la pieza que faltaba para que el sistema sea realmente reutilizable. La idea: **separa lo que es LEY de comportamiento (viaja siempre) de lo que es SKIN visual (se reemplaza por proyecto)**.

### 5.1 Capa LEY (no se toca, sea cual sea el proyecto)
1. Un solo color de "acción/conversión", nunca dos compitiendo en la misma vista.
2. Un segundo color reservado para "dato de confianza" (precio, badge, nota positiva) — distinto del color de acción.
3. Prueba social siempre con nombre/cifra real, nunca genérica.
4. Bloque de "por si te preocupa X" antes de cualquier cierre/CTA de compromiso.
5. Fricción informativa en caja de fondo suave, sin borde, con negrita inline — no en alertas agresivas.
6. Dato duro primero, framing positivo después, en cualquier texto de FAQ o exclusión.
7. Card de "cosa navegable" siempre con: imagen, overlay de metadato mínimo (duración/rating), título corto, precio o dato clave debajo — nunca descripción larga en la card.

### 5.2 Capa SKIN (esto es lo que cambia por proyecto)
| Token | WeRoad (base) | Celestina Viajera | TripCash |
|---|---|---|---|
| Color acción | `#FF4757` coral | mantener coral WR (es tu marca dentro de WR) | mantener coral WR |
| Color confianza | `#4A7C82` teal | `#1B4D4A` teal oscuro + `#E8A33D` dorado (tu capa postal) | por definir — sugerencia: mismo teal WR para no romper reconocimiento |
| Tipografía display | Poppins ExtraBold | Fraunces italic (para el layer personal, no para UI funcional) | Poppins (mantener legibilidad de app operativa) |
| Fondo canvas | `#F8F9FA` | `#1B4D4A` (invertido, estética carta/correspondencia) | `#F8F9FA` |
| Radius | 14-16px | mantener — es lo que da la sensación "app seria" | mantener |

**Cómo se usa esta tabla en la práctica:** cuando le des instrucciones a Lovable para cualquier pantalla nueva, dile primero qué fila de la capa LEY aplica (ej. "esto es un bloque de conversión, necesita el color de acción y solo uno") y luego qué SKIN toca (ej. "en Celestina Viajera el color de acción sigue siendo el coral WR, pero el fondo de sección es el teal oscuro"). Eso es lo que hace que "se adapte mágicamente": no es magia, es que separaste la decisión de comportamiento de la decisión de piel, y Lovable/Claude solo tiene que resolver una cosa a la vez.

### 5.3 Prompt corto para reutilizar este sistema en otro proyecto
Cuando abras una conversación nueva para Celestina Viajera, TripCash o lo que venga, puedes arrancar así:

```
Usa WEROAD_OS.md como sistema de diseño base (capa LEY, sección 5.1).
Piel de este proyecto: [nombre del proyecto].
Color de acción: [hex]. Color de confianza: [hex]. Tipografía display: [fuente].
Resto de tokens (radius, spacing, sombras): heredados de WEROAD_OS sin cambios.
```

---

## 6. 📌 PENDIENTES / A VERIFICAR

- [x] ~~Flujo de checkout~~ — cubierto (paso "Reserva base": stepper, counter, checkboxes, callout legal, sidebar de resumen). Quedan sin auditar los pasos "Detalles Viajeros", "Datos de la cuenta" y "Pago" — si me pasas esas capturas, cierro el flujo entero.
- [x] ~~Listado de turnos/fechas~~ — cubierto (3.9), es el componente más directamente aplicable a Celestina Viajera de todo el sistema.
- [ ] Confirmar en DevTools los valores exactos de `border-radius` y `box-shadow` si en algún momento necesitas pixel-perfect (ahora mismo son estimación visual).
- [ ] Sigue sin auditar: login/área privada del usuario ("Mis reservas"), estados de error de formulario (validación fallida, campo requerido vacío marcado en rojo), estado vacío (sin resultados de búsqueda), y el tratamiento fotográfico real (estilo de foto, crop, filtro) — este último sigue siendo el hueco más grande para que algo "se sienta" WR y no solo "se vea" WR.
- [ ] El dot-scale (sección 2.5) es el componente con más potencial para Celestina Viajera y no está construido en Lovable todavía — candidato claro para próxima sesión.
- [ ] Nuevo candidato a construir ya en Celestina Viajera: el patrón de fila de turno completo (3.9), incluyendo la franja de "N interesados" con avatares — encaja perfecto con tu tabla `interested_people`.

---

*Fin del documento. Ley de siempre: si un dato no está confirmado arriba, no lo uses como si lo estuviera — actualiza este archivo, no lo parchees de memoria.*
