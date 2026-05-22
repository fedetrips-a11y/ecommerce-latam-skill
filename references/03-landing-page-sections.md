# FASE 3 — Landing Page Shopify (Secciones Modulares)

## Reglas Globales de Entrega

- **SIN {% schema %}** — Los snippets son archivos `.liquid` standalone sin schema blocks.
- Las variables editables se declaran con `{% assign %}` al inicio de cada snippet.
- **Mobile-first ultra-compacto:** padding máximo 28px, cards pequeñas, sliders en lugar de listas.
- **Estilo visual:** Leer `references/05-design-styles.md` ANTES de escribir código. Elegir estilo y declararlo en comentario.
- Cada sección se entrega **por separado** — nunca un bloque unificado.

## Principios de compacidad vertical (CRÍTICO)

| Elemento | Regla |
|----------|-------|
| Padding de sección | Máx. 28px vertical, 16-20px horizontal |
| Altura de imágenes en mobile | Máx. 200px |
| Listas de items | Slider horizontal o grid 2 columnas — nunca lista vertical larga |
| Pain points | Chips horizontales scrolleables |
| Beneficios | Grid 2×N compacto o slider corto |
| Textos de cuerpo | Font-size 12.5-13px, máx. 3 líneas sin expand |
| Gaps entre elementos | 7-10px máximo |
| Cards | Máx. 150-160px de altura en mobile |

## Estructura de cada snippet

```liquid
{% comment %} SECCIÓN: [Nombre] | ESTILO: [Estilo elegido] {% endcomment %}

{% comment %} === VARIABLES EDITABLES === {% endcomment %}
{% assign variable = "valor" %}

<style>
  /* Variables CSS del estilo — pegar desde 05-design-styles.md */
  /* Estilos de la sección */
</style>

<section><!-- HTML --></section>
<script>/* JS mínimo */</script>
```

---

## SECCIÓN 1 — FOTOS DE PRODUCTO (6 Prompts Nano Banana con TEXTOS embebidos)

> **Filosofía:** El 60% de los usuarios mobile NO LEE el contenido escrito de la LP. Solo deslizan las imágenes del gallery. Por eso las 6 imágenes deben **vender el producto completo** por sí solas: hook, transformación, beneficios, ingredientes, prueba social y garantía.

### Reglas críticas para los prompts

1. **Cada prompt incluye texto que va EN la imagen** (no solo la descripción visual)
2. **Especifica tipografía exacta** del mood (font family + peso + tamaño)
3. **Especifica posición exacta** de cada texto (top-left, center, bottom-right, etc.)
4. **Especifica color y tratamiento** de cada texto (color, peso, sombra si aplica)
5. **Jerarquía clara**: 1 texto principal grande + máx. 2-3 textos secundarios
6. **Mantén consistencia del mood en las 6 imágenes** — misma paleta, misma typography, mismo style

### Estructura de cada prompt

```
FOTO N — [Función en el funnel]

[1. ESCENA / COMPOSICIÓN visual]
[2. TEXTOS embebidos: qué dice, dónde va, qué fuente, qué tamaño, qué color]
[3. ELEMENTOS GRÁFICOS adicionales: badges, stickers, líneas, iconos]
[4. PALETA Y MOOD]
[5. SPECS técnicos: aspect ratio, calidad, lente]
```

---

### FOTO 1 — Hero Principal con Promesa de Marca

**Función en el funnel:** Captar atención y comunicar la promesa central en <2 segundos.

```
HERO IMAGE PROMPT — [Nombre del Producto]

ESCENA: Producto centrado, ligeramente rotado 15° a la derecha,
sobre fondo limpio [color del mood — ej: crema #FAF6F4 para Soft Luxury].
Sombra suave debajo del producto. Iluminación de estudio difusa desde
upper-left a 45°. Sutil reflejo del logo principal en la superficie.

TEXTOS EMBEBIDOS:

  TEXTO 1 (Headline principal — top-center, 80px desde arriba):
  "[PROMESA EN MÁX. 5 PALABRAS]"
  ej: "Blanquea mientras tomas tu café."
  • Tipografía: [Fraunces Italic 700] / [Playfair Display 700]
  • Tamaño: 48px en imagen 1080x1350
  • Color: [accent del mood, ej: #E11D48]
  • Tratamiento: ligero text-shadow 0 2px 8px rgba(0,0,0,0.05)

  TEXTO 2 (Subtítulo — debajo del headline, 16px gap):
  "[BENEFICIO QUE LO RESPALDA EN 6-8 PALABRAS]"
  ej: "Resultados visibles en 30 días, sin sensibilidad."
  • Tipografía: [Inter 400] italic
  • Tamaño: 18px
  • Color: ink-soft del mood (#5C5C5C)

  TEXTO 3 (Eyebrow — sobre el headline, 12px gap):
  "[CATEGORÍA O CLAIM CORTO]"
  ej: "BLANQUEAMIENTO DENTAL"
  • Tipografía: [Inter 700]
  • Tamaño: 11px UPPERCASE letterspacing 2.5px
  • Color: accent al 70% opacity

BADGES / STICKERS:

  Badge "BESTSELLER" — top-right corner, rotación -3deg:
  • Pill rounded, background accent
  • Texto blanco 11px Inter 800 uppercase
  • Sombra 3px 3px 0 ink

  Rating badge — bottom-left:
  • "★★★★★ 4.8" + "+312 clientas"
  • Pill cream con borde accent

  Trust badge — bottom-right:
  • Sello "GARANTÍA 30 DÍAS" tipo stamp
  • Color accent, transparency 80%, rotación -8deg

PALETA: [Tokens del mood elegido — declarar 3-4 hex exactos]

SPECS: Formato 4:5 vertical (1080x1350px).
8K hiper-realista. Lente 50mm equivalent. Depth of field shallow detrás del producto.
NO Comic Sans, NO emojis genéricos, NO clipart médico.
```

---

### FOTO 2 — Transformación Visual (Antes / Después implícito)

**Función:** Mostrar el cambio prometido SIN claims agresivos (Meta compliance).

```
TRANSFORMATION IMAGE PROMPT

ESCENA: Split-screen vertical 50/50.

LADO IZQUIERDO ("Antes"):
  Persona [perfil de la audiencia A1] en momento de inseguridad/incomodidad.
  Color grade: desaturado 30%, ligero tinte gris. Iluminación plana.
  Expresión: contenida, mirada esquiva o boca tapada con mano.

LADO DERECHO ("Después"):
  Misma persona en momento de confianza/alegría.
  Color grade: cálido vibrante, contrast +20%. Iluminación side natural.
  Expresión: sonrisa genuina, mirada directa o riéndose.

TEXTOS EMBEBIDOS:

  TEXTO 1 (Label izquierda — top-center):
  "ANTES"
  • Tipografía: [Inter 700] UPPERCASE letterspacing 3px
  • Tamaño: 22px
  • Color: ink-soft con fondo blanco semi-transparente pill

  TEXTO 2 (Label derecha — top-center):
  "DESPUÉS"
  • Mismas specs que TEXTO 1 pero color accent

  TEXTO 3 (Caption inferior — centrado bottom):
  "[BENEFICIO TANGIBLE EN 8-10 PALABRAS]"
  ej: "30 días de uso constante. Cero sensibilidad."
  • Tipografía: [Fraunces Italic 500]
  • Tamaño: 24px
  • Color: ink, fondo translúcido crema

  TEXTO 4 (Marker temporal — bottom-left y bottom-right):
  Izquierda: "DÍA 1"   Derecha: "DÍA 30"
  • Tipografía: [Inter Mono 600]
  • Tamaño: 14px
  • Color: accent

ELEMENTOS GRÁFICOS:
  Línea vertical fina (1px) accent al 40% opacity dividiendo el split.
  Mini-arrow → en el medio del split apuntando a la derecha.

PALETA: [Tokens del mood]

SPECS: Formato 4:5. 8K. Lente 35mm. Mismo modelo, misma ropa, mismo background — solo cambia el estado emocional. Compliance Meta: SIN marcas dentales visibles, SIN claims numéricos exagerados.
```

---

### FOTO 3 — Beneficios Anotados (Product Annotations)

**Función:** Comunicar 3-4 beneficios clave de forma visual al primer scroll.

```
BENEFITS ANNOTATED PROMPT

ESCENA: Producto en plano cenital (top-down) o 3/4 elevation,
sobre fondo del mood. Sutil shadow debajo. 4 elementos satelitales
(iconos minimalistas) flotando alrededor con líneas conectoras finas.

TEXTOS EMBEBIDOS:

  TEXTO PRINCIPAL (Title — top-center):
  "[TAGLINE BENEFITS — 4-6 palabras]"
  ej: "Diseñado para tu rutina real."
  • Tipografía: [Fraunces 700]
  • Tamaño: 36px
  • Color: ink

  CALLOUT 1 (Top-left con icon + texto):
  Icon: [pictograma minimalista del beneficio, ej: ☕]
  Texto: "Café-proof"
  Subtexto: "Sigue tu rutina diaria"
  • Tipografía título: [Inter 700], 16px, color ink
  • Tipografía subtexto: [Inter 400], 12px, color ink-soft

  CALLOUT 2 (Top-right):
  Icon: [⏱ o equivalente del mood]
  Texto: "30 segundos al día"
  Subtexto: "Sin tiras, sin geles"

  CALLOUT 3 (Bottom-left):
  Icon: [🌿 o equivalente]
  Texto: "Sin sensibilidad"
  Subtexto: "Aceites esenciales suaves"

  CALLOUT 4 (Bottom-right):
  Icon: [📅]
  Texto: "Resultados 30 días"
  Subtexto: "O reembolso 100%"

ELEMENTOS GRÁFICOS:
  Líneas conectoras finas (1px, accent al 30% opacity) desde cada
  callout hasta el producto, terminando en un pequeño círculo accent
  sobre el punto del producto correspondiente.

PALETA: [Tokens del mood]

SPECS: Formato 4:5. 8K. Composición airy con generoso whitespace.
Estilo Apple product page o Aēsop catalog.
```

---

### FOTO 4 — Ingredientes / Mecanismo Único (Cómo funciona)

**Función:** Educar sobre QUÉ hace al producto único / mecanismo diferenciador.

```
INGREDIENTS / MECHANISM PROMPT

ESCENA: 3-5 ingredientes principales del producto fotografiados
individualmente sobre fondo del mood, en composición tipo
"cuadrícula editorial" o "exploded view" alrededor del producto central.
Iluminación tipo Aēsop / By Far — soft light direccional.

TEXTOS EMBEBIDOS:

  TEXTO PRINCIPAL (Top — centered):
  "Cada gota contiene:" [o equivalente]
  • Tipografía: [Fraunces 600], italic
  • Tamaño: 28px
  • Color: ink

  POR CADA INGREDIENTE (Label + claim):
  Nombre ingrediente: "[Nombre]"
  • Tipografía: [Fraunces 700]
  • Tamaño: 18px
  • Color: accent

  Claim científico: "[Beneficio en 4-6 palabras]"
  • Tipografía: [Inter 400]
  • Tamaño: 12px
  • Color: ink-soft

  Concentración (opcional, si aplica): "12mg"
  • Tipografía: [Inter Mono 600]
  • Tamaño: 11px en pill background acento-tint

  TEXTO FOOTER (Bottom, centered):
  "[CLAIM CIENTÍFICO O DIFERENCIADOR]"
  ej: "Fórmula con respaldo clínico — 12 años de desarrollo"
  • Tipografía: [Inter 500]
  • Tamaño: 13px UPPERCASE letterspacing 1.5px
  • Color: ink-soft

PALETA: [Tokens del mood]

SPECS: Formato 4:5. 8K. Layout editorial estilo Vogue o Aēsop catalog.
Lente macro 60mm. Sin clipart, sin iconos de Material Design,
sin emojis. Si los ingredientes son naturales (hierbas, frutas) —
foto real de los ingredientes. Si son moléculas —
representación visual abstracta elegante (no esquemas químicos rígidos).
```

---

### FOTO 5 — Prueba Social (Testimonio Visual)

**Función:** Generar credibilidad con prueba real en el primer scroll.

```
SOCIAL PROOF IMAGE PROMPT

ESCENA: Retrato de cliente real (estilo UGC profesional, no stock
photo evidente) sosteniendo el producto o usándolo en contexto.
Iluminación natural window light. Background ligeramente desenfocado.
Estilo: tipo Glossier UGC pero más editorial.

TEXTOS EMBEBIDOS:

  TEXTO 1 (Quote — overlay sobre la imagen, posición top o bottom según composición):
  '"[Quote real de cliente en 8-15 palabras]"'
  ej: '"Tomo 3 cafés al día y mis dientes nunca se vieron mejor."'
  • Tipografía: [Fraunces Italic 500]
  • Tamaño: 26px
  • Color: blanco con sombra suave 0 2px 8px rgba(0,0,0,0.3)
  • Comilla decorativa: serif gigante 64px en accent, top-left del quote

  TEXTO 2 (Atribución — debajo del quote, 12px gap):
  "— [Nombre], [Ciudad]"
  • Tipografía: [Inter 600]
  • Tamaño: 14px
  • Color: blanco

  TEXTO 3 (Rating + badge — encima del quote):
  Stars: "★★★★★"
  Badge: "✓ Compra verificada"
  • Tipografía: [Inter 700]
  • Tamaño: 12px
  • Color: accent (stars), verde #15803d (badge)
  • Badge fondo: white pill rounded

ELEMENTOS GRÁFICOS:
  Sutil overlay gradient bottom oscuro 30% para legibilidad del texto.
  Marcador "Cliente real" en una esquina con sello/stamp.

PALETA: [Tokens del mood — pero foto principal en color natural]

SPECS: Formato 4:5. 8K. Lente 35mm.
Persona representativa del mercado objetivo (latina 28-38 si A1).
SIN look "stock photo" — debe verse auténtico, casi snapshot.
Wardrobe casual elevado consistente con NSE M+.
```

---

### FOTO 6 — Garantía + Risk Reversal (Closer Final)

**Función:** Eliminar el último freno antes de comprar — el riesgo percibido.

```
GUARANTEE / RISK REVERSAL PROMPT

ESCENA: Composición tipo flatlay con el producto + elementos
de "tranquilidad" (planta, taza, papel manuscrito).
Fondo del mood, iluminación cálida soft.
Alternativa: Producto centrado con un gran sello/stamp circular
de garantía sobre-impuesto en la esquina.

TEXTOS EMBEBIDOS:

  SELLO GARANTÍA (Centered o esquina, tipo stamp circular):
  "30 DÍAS"
  "100% GARANTÍA"
  "DEVOLUCIÓN"
  • Tipografía: [Fraunces 800] UPPERCASE
  • Tamaño: 32px (línea principal "30 DÍAS")
  • Subtextos: 11px
  • Color: accent
  • Diseño: círculo con borde doble accent, rotación -5deg,
    estilo sello vintage (textura sutil paper grain)

  TEXTO 1 (Promesa — centered):
  "[FRASE DE GARANTÍA FUERTE — máx. 10 palabras]"
  ej: "Si no ves resultados, te devolvemos el 100%."
  • Tipografía: [Fraunces 600] italic
  • Tamaño: 28px
  • Color: ink

  TEXTO 2 (Disclaimer — bottom small):
  "[CONDICIONES MÍNIMAS — en lenguaje humano, no legal]"
  ej: "Sin preguntas. Sin papeleo. Te quedas con los bonos."
  • Tipografía: [Inter 500]
  • Tamaño: 13px
  • Color: ink-soft

  TEXTO 3 (CTA visual — top):
  "PRUEBA SIN RIESGO"
  • Tipografía: [Inter 700] UPPERCASE letterspacing 2.5px
  • Tamaño: 11px (eyebrow style)
  • Color: accent

ELEMENTOS GRÁFICOS:
  Iconos pequeños de confianza alineados horizontalmente:
  🔒 Pago seguro · 🚚 Envío gratis · ↩️ Devolución fácil
  (Reemplazar emojis con SVG minimalistas del mood)

PALETA: [Tokens del mood]

SPECS: Formato 4:5. 8K. Lente 50mm.
Composición que transmita calma y certeza — no urgencia agresiva.
Estilo: tipo página final de catálogo Aēsop.
```

---

### Resumen del journey visual

```
SWIPE 1 (Hero)         → "Mira qué promete"
SWIPE 2 (Transformación)→ "Mira el cambio que genera"
SWIPE 3 (Beneficios)    → "Mira por qué funciona para mí"
SWIPE 4 (Ingredientes)  → "Mira qué lo hace único"
SWIPE 5 (Prueba social) → "Mira que a otros les funcionó"
SWIPE 6 (Garantía)      → "Mira que no arriesgo nada"
```

Un usuario que SOLO ve estas 6 imágenes debe poder tomar la decisión de compra completa.

### Checklist final por imagen

```
□ Texto principal en máx. 6 palabras
□ Tipografía declarada por nombre exacto (no "serif elegante")
□ Tamaño en px declarado por cada texto
□ Color en hex declarado por cada texto
□ Posición declarada (top-left, center, bottom-right, etc.)
□ Mood consistente con las otras 5 imágenes
□ Compliance Meta: sin claims absolutos ("cura", "100% efectivo")
□ Aspect ratio 4:5 vertical (1080x1350px) para gallery
□ Calidad 8K hiper-realista
□ Sin emojis genéricos — usar SVG/iconografía custom
```

---

## SECCIÓN 2 — ABOVE THE FOLD (Texto)

Formato: **texto plano estructurado**.

```
BADGE (pequeño, sobre el H1): [Credencial o gancho — máx. 5 palabras]
H1: [Nombre] — [Promesa directa, máx. 8 palabras]
BULLETS (máx. 3):
  ✓ [Beneficio transformación 1]
  ✓ [Diferenciador clave]
  ✓ [Objeción resuelta como beneficio]
FRASE: "De [punto A] a [punto B] — con [nombre producto]."
SOCIAL PROOF: ⭐⭐⭐⭐⭐ "[Testimonio corto]" — [Nombre, ciudad]
PRECIO: ~~$[Original]~~ → $[Oferta] | [Beneficio logístico]
CTA: "[Verbo orientado a resultado]"
```

---

## SECCIÓN 3 — PROBLEM AGITATION

Formato: **Prompt NB + Código Liquid** (separados)

### Prompt Nano Banana

```
"[Escena del dolor — persona, entorno, situación].
Expresión: [Estado negativo específico]. Colores: apagados, fríos.
Sin texto. Sin producto. Formato: 4:5 mobile. 8K hiper-realista."
```

### Código Liquid

```liquid
{% comment %} SECCIÓN: Problem Agitation | ESTILO: [nombre] {% endcomment %}
{% assign headline = "¿Te suena familiar?" %}
{% assign pain_1   = "Pain point 1" %}
{% assign pain_2   = "Pain point 2" %}
{% assign pain_3   = "Pain point 3" %}
{% assign pain_4   = "Pain point 4" %}
{% assign closing  = "Si alguna vez pensaste que había una mejor forma... la hay." %}
{% assign img_src  = "" %}

<style>
  /* === VARIABLES DEL ESTILO — reemplazar con bloque de 05-design-styles.md === */
  .pa{padding:24px 16px;background:var(--bg,#0d1b2a);color:var(--text-primary,#fff);font-family:var(--font-body-family,sans-serif)}
  .pa__h{font-size:20px;font-weight:800;text-align:center;margin:0 0 14px;line-height:1.2;letter-spacing:-.3px}
  .pa__img{width:100%;height:190px;object-fit:cover;border-radius:var(--radius,10px);display:block;margin-bottom:12px}
  .pa__ph{width:100%;height:170px;background:rgba(255,255,255,.05);border-radius:var(--radius,10px);border:2px dashed rgba(255,255,255,.1);display:flex;align-items:center;justify-content:center;color:rgba(255,255,255,.2);font-size:13px;margin-bottom:12px}
  .pa__chips{display:flex;gap:8px;overflow-x:auto;scroll-snap-type:x mandatory;-webkit-overflow-scrolling:touch;padding-bottom:8px;scrollbar-width:none;margin-bottom:12px}
  .pa__chips::-webkit-scrollbar{display:none}
  .pa__chip{flex:0 0 auto;scroll-snap-align:start;background:rgba(255,255,255,.07);border-left:3px solid var(--accent,#FF6B35);border-radius:8px;padding:10px 12px;font-size:12.5px;line-height:1.4;color:var(--text-secondary,#ccd);min-width:190px;max-width:250px}
  .pa__close{text-align:center;font-size:13px;font-weight:700;color:var(--accent,#FF6B35);padding:11px 13px;background:rgba(255,107,53,.1);border-radius:var(--radius,8px);line-height:1.4}
</style>

<section class="pa">
  <h2 class="pa__h">{{ headline }}</h2>
  {% if img_src != blank %}
    <img class="pa__img" src="{{ img_src }}" alt="Pain point" loading="lazy">
  {% else %}
    <div class="pa__ph">📷 Imagen / GIF del pain point</div>
  {% endif %}
  <div class="pa__chips">
    <div class="pa__chip">😤 {{ pain_1 }}</div>
    <div class="pa__chip">😤 {{ pain_2 }}</div>
    <div class="pa__chip">😤 {{ pain_3 }}</div>
    <div class="pa__chip">😤 {{ pain_4 }}</div>
  </div>
  <p class="pa__close">{{ closing }}</p>
</section>
```

---

## SECCIÓN 4 — CUSTOMER TRANSFORMATION + PROMESA DE VALOR

Formato: **Prompt NB + Código Liquid** (separados)

### Prompt Nano Banana

```
"[Persona en punto B — situación aspiracional visual]. Expresión: satisfacción genuina.
Colores: paleta cálida/vibrante del estilo. Sin texto. Sin producto directo. Formato: 4:5. 8K."
```

### Código Liquid

```liquid
{% comment %} SECCIÓN: Transformación | ESTILO: [nombre] {% endcomment %}
{% assign headline     = "Así cambia todo con [Producto]" %}
{% assign tab_before   = "😤 Antes" %}
{% assign tab_after    = "✅ Después" %}
{% assign before_items = "Problema A|Problema B|Problema C|Problema D" %}
{% assign after_items  = "Resultado A|Resultado B|Resultado C|Resultado D" %}
{% assign value_prop   = "Frase diferenciadora de la oferta" %}
{% assign cta_text     = "Quiero este cambio" %}
{% assign cta_url      = "#" %}
{% assign img_src      = "" %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .ct{padding:24px 16px;background:var(--bg,#fff);font-family:var(--font-body-family,sans-serif)}
  .ct__h{font-size:20px;font-weight:800;text-align:center;color:var(--text-primary,#111);margin:0 0 13px;line-height:1.2}
  .ct__img{width:100%;height:190px;object-fit:cover;border-radius:var(--radius,14px);display:block;margin-bottom:12px}
  .ct__ph{width:100%;height:170px;background:var(--bg-alt,#f5f5f5);border-radius:var(--radius,14px);border:2px dashed var(--border,#ddd);display:flex;align-items:center;justify-content:center;color:#aaa;font-size:13px;margin-bottom:12px}
  .ct__nav{display:flex;border-radius:var(--radius,8px);overflow:hidden;border:2px solid var(--text-primary,#111);margin-bottom:10px}
  .ct__btn{flex:1;padding:11px 8px;border:none;background:var(--bg-alt,#f5f5f5);font-size:13px;font-weight:700;cursor:pointer;color:var(--text-secondary,#666);transition:all .2s}
  .ct__btn.active{background:var(--text-primary,#111);color:var(--bg,#fff)}
  .ct__panel{display:none}.ct__panel.active{display:block}
  .ct__list{list-style:none;padding:0;margin:0;display:grid;grid-template-columns:1fr 1fr;gap:7px}
  .ct__item{padding:9px 10px;border-radius:7px;font-size:12px;line-height:1.4}
  .ct__list--b .ct__item{background:#fff5f0;border-left:3px solid #e74c3c;color:#333}
  .ct__list--b .ct__item::before{content:"✗ ";color:#e74c3c;font-weight:800}
  .ct__list--a .ct__item{background:#f0fff6;border-left:3px solid #27ae60;color:#333}
  .ct__list--a .ct__item::before{content:"✓ ";color:#27ae60;font-weight:800}
  .ct__vp{margin-top:12px;padding:12px 13px;background:var(--text-primary,#111);border-radius:var(--radius,10px);font-size:13.5px;font-weight:700;text-align:center;color:var(--bg,#fff);line-height:1.4}
  .ct__cta{display:block;width:100%;padding:15px;background:var(--accent,#FF6B35);color:#fff;text-align:center;text-decoration:none;border-radius:var(--radius,10px);font-size:15px;font-weight:800;margin-top:10px;box-shadow:var(--shadow,none)}
</style>

<section class="ct">
  <h2 class="ct__h">{{ headline }}</h2>
  {% if img_src != blank %}<img class="ct__img" src="{{ img_src }}" alt="Transformación" loading="lazy">
  {% else %}<div class="ct__ph">📷 Imagen / GIF de transformación</div>{% endif %}
  <div class="ct__nav">
    <button class="ct__btn active" data-tab="b">{{ tab_before }}</button>
    <button class="ct__btn" data-tab="a">{{ tab_after }}</button>
  </div>
  <div class="ct__panel active" id="ct-b">
    <ul class="ct__list ct__list--b">
      {% assign bi = before_items | split: '|' %}
      {% for i in bi %}{% if i != blank %}<li class="ct__item">{{ i | strip }}</li>{% endif %}{% endfor %}
    </ul>
  </div>
  <div class="ct__panel" id="ct-a">
    <ul class="ct__list ct__list--a">
      {% assign ai = after_items | split: '|' %}
      {% for i in ai %}{% if i != blank %}<li class="ct__item">{{ i | strip }}</li>{% endif %}{% endfor %}
    </ul>
  </div>
  {% if value_prop != blank %}<div class="ct__vp">{{ value_prop }}</div>{% endif %}
  <a class="ct__cta" href="{{ cta_url }}">{{ cta_text }}</a>
</section>

<script>
document.querySelectorAll('.ct__btn').forEach(b=>{b.addEventListener('click',function(){const p=this.closest('.ct');p.querySelectorAll('.ct__btn').forEach(x=>x.classList.remove('active'));p.querySelectorAll('.ct__panel').forEach(x=>x.classList.remove('active'));this.classList.add('active');p.querySelector('#ct-'+this.dataset.tab).classList.add('active')})});
</script>
```

---

## SECCIÓN 5 — CARRUSEL SOCIAL PROOF (Video)

Formato: **Código Liquid únicamente**

```liquid
{% comment %} SECCIÓN: Carrusel Social Proof | ESTILO: [nombre] {% endcomment %}
{% assign headline = "Lo que dicen quienes ya lo tienen" %}
{% comment %}
  Editar directamente el array de cards abajo.
  Formato de cada línea: Nombre||thumb_url|video_url|Cita|Badge
  Si no tienes thumb_url o video_url, déjalo vacío.
{% endcomment %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .sp{padding:22px 0 18px;background:var(--bg-alt,#f4f7fb);overflow:hidden;font-family:var(--font-body-family,sans-serif)}
  .sp__hd{font-size:19px;font-weight:800;text-align:center;color:var(--text-primary,#111);margin:0 16px 12px;line-height:1.25}
  .sp__track{display:flex;gap:10px;overflow-x:auto;scroll-snap-type:x mandatory;-webkit-overflow-scrolling:touch;padding:0 16px 10px;scrollbar-width:none}
  .sp__track::-webkit-scrollbar{display:none}
  .sp__card{flex:0 0 68vw;max-width:230px;background:var(--card-bg,#fff);border-radius:var(--radius,13px);overflow:hidden;scroll-snap-align:start;box-shadow:var(--shadow,0 2px 10px rgba(0,0,0,.08))}
  .sp__vw{position:relative;width:100%;padding-top:120%;background:#111;cursor:pointer}
  .sp__thumb{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
  .sp__ph{position:absolute;inset:0;background:#1e1e1e;display:flex;align-items:center;justify-content:center;color:#555;font-size:11px}
  .sp__play{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:40px;height:40px;background:rgba(255,255,255,.92);border-radius:50%;display:flex;align-items:center;justify-content:center;pointer-events:none}
  .sp__play svg{width:14px;height:14px;margin-left:3px}
  .sp__vid{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;display:none}
  .sp__body{padding:10px 11px}
  .sp__stars{color:#f39c12;font-size:11px;margin-bottom:4px}
  .sp__quote{font-size:12px;color:var(--text-secondary,#555);line-height:1.5;font-style:italic;margin-bottom:7px}
  .sp__foot{display:flex;align-items:center;justify-content:space-between}
  .sp__name{font-size:12px;font-weight:800;color:var(--text-primary,#111)}
  .sp__badge{font-size:9.5px;color:#27ae60;font-weight:700;background:#e8f5e9;padding:2px 7px;border-radius:20px}
  .sp__dots{display:flex;justify-content:center;gap:5px;margin-top:10px}
  .sp__dot{width:5px;height:5px;border-radius:50%;background:var(--border,#ddd);transition:background .2s}
  .sp__dot.active{background:var(--accent,#111)}
</style>

<section class="sp">
  <h2 class="sp__hd">{{ headline }}</h2>
  <div class="sp__track" id="spT">

    {% comment %} CARD 1 {% endcomment %}
    <div class="sp__card">
      <div class="sp__vw" data-vid="">
        <div class="sp__ph">📷 Miniatura</div>
        <div class="sp__play"><svg viewBox="0 0 24 24" fill="#111"><polygon points="5,3 19,12 5,21"/></svg></div>
      </div>
      <div class="sp__body">
        <div class="sp__stars">⭐⭐⭐⭐⭐</div>
        <p class="sp__quote">"Cita del testimonio aquí."</p>
        <div class="sp__foot"><span class="sp__name">Nombre</span><span class="sp__badge">✔ Verificado</span></div>
      </div>
    </div>

    {% comment %} CARD 2 {% endcomment %}
    <div class="sp__card">
      <div class="sp__vw" data-vid="">
        <div class="sp__ph">📷 Miniatura</div>
        <div class="sp__play"><svg viewBox="0 0 24 24" fill="#111"><polygon points="5,3 19,12 5,21"/></svg></div>
      </div>
      <div class="sp__body">
        <div class="sp__stars">⭐⭐⭐⭐⭐</div>
        <p class="sp__quote">"Cita del testimonio aquí."</p>
        <div class="sp__foot"><span class="sp__name">Nombre</span><span class="sp__badge">✔ Verificado</span></div>
      </div>
    </div>

    {% comment %} CARD 3 {% endcomment %}
    <div class="sp__card">
      <div class="sp__vw" data-vid="">
        <div class="sp__ph">📷 Miniatura</div>
        <div class="sp__play"><svg viewBox="0 0 24 24" fill="#111"><polygon points="5,3 19,12 5,21"/></svg></div>
      </div>
      <div class="sp__body">
        <div class="sp__stars">⭐⭐⭐⭐⭐</div>
        <p class="sp__quote">"Cita del testimonio aquí."</p>
        <div class="sp__foot"><span class="sp__name">Nombre</span><span class="sp__badge">✔ Verificado</span></div>
      </div>
    </div>

    {% comment %} Duplica una CARD para agregar más reseñas de video {% endcomment %}

  </div>
  <div class="sp__dots" id="spD">
    <div class="sp__dot active"></div>
    <div class="sp__dot"></div>
    <div class="sp__dot"></div>
  </div>
</section>

<script>
(function(){
  document.querySelectorAll('.sp__vw').forEach(w=>{
    w.addEventListener('click',function(){
      const vid=this.dataset.vid;
      if(!vid)return;
      const v=document.createElement('video');
      v.className='sp__vid';v.src=vid;v.playsinline=true;v.autoplay=true;
      this.querySelector('.sp__ph, .sp__thumb') && (this.querySelector('.sp__ph, .sp__thumb').style.display='none');
      this.querySelector('.sp__play').style.opacity='0';
      this.appendChild(v);
    });
  });
  const t=document.getElementById('spT'),dots=document.querySelectorAll('#spD .sp__dot');
  if(t&&dots.length)t.addEventListener('scroll',()=>{const i=Math.round(t.scrollLeft/t.clientWidth);dots.forEach((d,j)=>d.classList.toggle('active',i===j))});
})();
</script>
```

> **Para agregar thumbnail:** Agrega un `<img class="sp__thumb" src="URL" loading="lazy">` dentro del `.sp__vw` antes del `.sp__ph`.
> **Para agregar video:** Cambia `data-vid=""` a `data-vid="URL_del_video.mp4"`.

---

## SECCIÓN 6 — HIGHLIGHT BENEFITS

Formato: **Prompt NB + Código Liquid** (separados)

### Prompt Nano Banana

```
"[Infografía/composición] de beneficios para e-commerce. Estilo: [del estilo elegido].
Producto + iconos de beneficio + claims clave. Paleta: [colores del estilo]. Formato: 4:5. 8K."
```

### Código Liquid — Grid 2×3

```liquid
{% comment %} SECCIÓN: Highlight Benefits | ESTILO: [nombre] {% endcomment %}
{% assign headline         = "¿Por qué [Producto] es diferente?" %}
{% assign img_src          = "" %}
{% assign b1_icon = "📡" %} {% assign b1_title = "Beneficio 1" %} {% assign b1_desc = "Descripción corta." %}
{% assign b2_icon = "💰" %} {% assign b2_title = "Beneficio 2" %} {% assign b2_desc = "Descripción corta." %}
{% assign b3_icon = "⚡" %} {% assign b3_title = "Beneficio 3" %} {% assign b3_desc = "Descripción corta." %}
{% assign b4_icon = "⚽" %} {% assign b4_title = "Beneficio 4" %} {% assign b4_desc = "Descripción corta." %}
{% assign b5_icon = "📺" %} {% assign b5_title = "Beneficio 5" %} {% assign b5_desc = "Descripción corta." %}
{% assign b6_icon = "🧲" %} {% assign b6_title = "Beneficio 6" %} {% assign b6_desc = "Descripción corta." %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .hb{padding:24px 16px;background:var(--bg,#0d1b2a);font-family:var(--font-body-family,sans-serif)}
  .hb__h{font-size:20px;font-weight:800;text-align:center;color:var(--text-primary,#fff);margin:0 0 13px;line-height:1.2}
  .hb__img{width:100%;height:180px;object-fit:cover;border-radius:var(--radius,12px);display:block;margin-bottom:12px}
  .hb__ph{width:100%;height:160px;background:rgba(255,255,255,.05);border-radius:var(--radius,12px);border:2px dashed rgba(255,255,255,.1);display:flex;align-items:center;justify-content:center;color:rgba(255,255,255,.2);font-size:13px;margin-bottom:12px}
  .hb__grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
  .hb__card{background:var(--card-bg,rgba(255,255,255,.06));border-radius:var(--radius,11px);padding:12px 11px;border-top:2px solid var(--accent,#FF6B35)}
  .hb__ico{font-size:20px;margin-bottom:5px}
  .hb__t{font-size:12.5px;font-weight:800;color:var(--text-primary,#fff);margin-bottom:3px;line-height:1.2}
  .hb__d{font-size:11px;color:var(--text-secondary,#8899bb);line-height:1.45}
</style>

<section class="hb">
  <h2 class="hb__h">{{ headline }}</h2>
  {% if img_src != blank %}<img class="hb__img" src="{{ img_src }}" alt="Beneficios" loading="lazy">
  {% else %}<div class="hb__ph">📷 Infografía de beneficios</div>{% endif %}
  <div class="hb__grid">
    <div class="hb__card"><div class="hb__ico">{{ b1_icon }}</div><div class="hb__t">{{ b1_title }}</div><div class="hb__d">{{ b1_desc }}</div></div>
    <div class="hb__card"><div class="hb__ico">{{ b2_icon }}</div><div class="hb__t">{{ b2_title }}</div><div class="hb__d">{{ b2_desc }}</div></div>
    <div class="hb__card"><div class="hb__ico">{{ b3_icon }}</div><div class="hb__t">{{ b3_title }}</div><div class="hb__d">{{ b3_desc }}</div></div>
    <div class="hb__card"><div class="hb__ico">{{ b4_icon }}</div><div class="hb__t">{{ b4_title }}</div><div class="hb__d">{{ b4_desc }}</div></div>
    <div class="hb__card"><div class="hb__ico">{{ b5_icon }}</div><div class="hb__t">{{ b5_title }}</div><div class="hb__d">{{ b5_desc }}</div></div>
    <div class="hb__card"><div class="hb__ico">{{ b6_icon }}</div><div class="hb__t">{{ b6_title }}</div><div class="hb__d">{{ b6_desc }}</div></div>
  </div>
</section>
```

---

## SECCIÓN 7 — RECOMENDACIÓN PROFESIONAL

Formato: **Prompt NB + Código Liquid** (separados)

**Tipo de experto por nicho:** médico/nutriólogo (suplementos) · dermatólogo (skincare) · técnico/ingeniero (tecnología) · entrenador certificado (fitness) · veterinario (mascotas) · psicólogo (bienestar)

### Prompt Nano Banana

```
"Retrato profesional de [tipo experto]. [Edad, apariencia, vestimenta profesional específica].
Entorno: [Lugar del nicho, desenfocado]. Expresión: confiable, accesible.
Iluminación: estudio suave. Sin texto. Formato: 1:1. 8K hiper-realista."
```

### Código Liquid

```liquid
{% comment %} SECCIÓN: Recomendación Profesional | ESTILO: [nombre] {% endcomment %}
{% assign label         = "Respaldado por expertos" %}
{% assign expert_photo  = "" %}
{% assign expert_name   = "Dr(a). [Nombre]" %}
{% assign expert_title  = "Especialista en [área]" %}
{% assign expert_cred   = "Cédula / Certificación: [número]" %}
{% assign expert_quote  = "Cita del profesional aquí. Específica y creíble." %}
{% assign companion_img = "" %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .ex{padding:24px 16px;background:var(--bg-alt,#f4f7fb);font-family:var(--font-body-family,sans-serif)}
  .ex__lbl{display:flex;align-items:center;justify-content:center;gap:6px;font-size:10px;font-weight:800;text-transform:uppercase;letter-spacing:1.2px;color:var(--accent,#0d5499);margin-bottom:13px}
  .ex__lbl::before,.ex__lbl::after{content:'';flex:1;height:1px;background:var(--border,#c0ccd8)}
  .ex__card{background:var(--card-bg,#fff);border-radius:var(--radius,14px);overflow:hidden;box-shadow:var(--shadow,0 2px 14px rgba(0,0,0,.08))}
  .ex__top{display:flex}
  .ex__photo{width:105px;height:135px;object-fit:cover;object-position:top;flex-shrink:0}
  .ex__photo-ph{width:105px;height:135px;background:#e8eef5;display:flex;align-items:center;justify-content:center;color:#aaa;font-size:11px;flex-shrink:0}
  .ex__info{padding:12px 12px;display:flex;flex-direction:column;justify-content:center;gap:2px}
  .ex__badge{display:inline-flex;align-items:center;gap:3px;background:#e8f5e9;color:#2e7d32;font-size:9.5px;font-weight:700;padding:2px 7px;border-radius:20px;width:fit-content;margin-bottom:4px}
  .ex__name{font-size:13.5px;font-weight:800;color:var(--text-primary,#0d1b2a)}
  .ex__title{font-size:11px;color:var(--accent,#0d5499);font-weight:700}
  .ex__cred{font-size:9.5px;color:var(--text-secondary,#8899aa)}
  .ex__quote{padding:11px 13px;font-size:12.5px;color:var(--text-secondary,#444);line-height:1.55;font-style:italic;border-top:1px solid var(--border,#eef2f8);background:var(--bg-alt,#f8faff)}
  .ex__comp{width:100%;height:110px;object-fit:cover;display:block}
  .ex__comp-ph{width:100%;height:90px;background:var(--bg-alt,#f0f4f8);display:flex;align-items:center;justify-content:center;color:var(--text-secondary,#aaa);font-size:11px;border-top:2px dashed var(--border,#ddd)}
</style>

<section class="ex">
  <div class="ex__lbl">{{ label }}</div>
  <div class="ex__card">
    <div class="ex__top">
      {% if expert_photo != blank %}<img class="ex__photo" src="{{ expert_photo }}" alt="{{ expert_name }}" loading="lazy">
      {% else %}<div class="ex__photo-ph">📷 Foto</div>{% endif %}
      <div class="ex__info">
        <div class="ex__badge">✔ Verificado</div>
        <div class="ex__name">{{ expert_name }}</div>
        <div class="ex__title">{{ expert_title }}</div>
        <div class="ex__cred">{{ expert_cred }}</div>
      </div>
    </div>
    <div class="ex__quote">"{{ expert_quote }}"</div>
    {% if companion_img != blank %}<img class="ex__comp" src="{{ companion_img }}" alt="Referencia" loading="lazy">
    {% else %}<div class="ex__comp-ph">📷 Imagen complementaria (estudios, certificado, demo)</div>{% endif %}
  </div>
</section>
```

---

## SECCIÓN 8 — RECORDACIÓN DE OFERTA

Formato: **Prompt NB + Código Liquid** (separados)

### Prompt Nano Banana

```
"Flatlay del bundle completo. Fondo: [color del estilo]. Elementos: producto + bonos + props de marca.
Composición abundante pero limpia. Alto valor percibido. Sin texto. Formato: 1:1. 8K."
```

### Código Liquid — Con countdown

```liquid
{% comment %} SECCIÓN: Recordación de Oferta | ESTILO: [nombre] {% endcomment %}
{% assign headline      = "No dejes ir esta oportunidad" %}
{% assign offer_img     = "" %}
{% assign orig_price    = "$1,299" %}
{% assign sale_price    = "$790" %}
{% assign savings_text  = "Ahorras $509 + envío gratis" %}
{% assign urgency_label = "Oferta especial por tiempo limitado" %}
{% assign includes      = "Producto principal|Bono 1|Bono 2|Envío gratis|Garantía 30 días" %}
{% assign cta_text      = "Sí, quiero aprovechar esto →" %}
{% assign cta_url       = "#" %}
{% assign guarantee     = "✅ 30 días de garantía — sin preguntas" %}
{% assign sub_cta       = "Paga al recibir · Sin contratos · Envío gratis" %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .or{padding:24px 16px;background:var(--bg,#0d1b2a);color:var(--text-primary,#fff);font-family:var(--font-body-family,sans-serif)}
  .or__h{font-size:21px;font-weight:800;text-align:center;margin:0 0 13px;line-height:1.2;letter-spacing:-.3px}
  .or__img{width:100%;height:190px;object-fit:cover;border-radius:var(--radius,13px);display:block;margin-bottom:12px}
  .or__ph{width:100%;height:170px;background:rgba(255,255,255,.05);border-radius:var(--radius,13px);border:2px dashed rgba(255,255,255,.1);display:flex;align-items:center;justify-content:center;color:rgba(255,255,255,.2);font-size:13px;margin-bottom:12px}
  .or__price{text-align:center;margin-bottom:10px}
  .or__orig{font-size:13px;color:rgba(255,255,255,.4);text-decoration:line-through;margin-bottom:2px}
  .or__sale{font-size:38px;font-weight:900;line-height:1;letter-spacing:-1px}
  .or__save{display:inline-block;margin-top:5px;background:#27ae60;color:#fff;padding:4px 11px;border-radius:20px;font-size:11.5px;font-weight:800}
  .or__cd{background:rgba(255,255,255,.06);border-radius:var(--radius,10px);padding:10px 13px;margin-bottom:10px}
  .or__cd-lbl{font-size:9.5px;text-transform:uppercase;letter-spacing:1px;color:rgba(255,255,255,.4);font-weight:700;text-align:center;margin-bottom:7px}
  .or__timer{display:flex;justify-content:center;gap:5px}
  .or__tu{display:flex;flex-direction:column;align-items:center;gap:2px}
  .or__tn{background:rgba(0,0,0,.3);color:var(--accent,#FF6B35);font-size:22px;font-weight:900;width:44px;height:44px;display:flex;align-items:center;justify-content:center;border-radius:7px;font-variant-numeric:tabular-nums}
  .or__ts{color:var(--accent,#FF6B35);font-size:20px;font-weight:900;align-self:flex-start;margin-top:11px}
  .or__tl{font-size:9px;color:rgba(255,255,255,.3);text-transform:uppercase;letter-spacing:.5px}
  .or__inc{background:rgba(255,255,255,.05);border-radius:var(--radius,10px);padding:11px 12px;margin-bottom:10px}
  .or__inc-lbl{font-size:9.5px;text-transform:uppercase;letter-spacing:1px;color:rgba(255,255,255,.35);font-weight:700;margin-bottom:7px}
  .or__inc-grid{display:grid;grid-template-columns:1fr 1fr;gap:5px}
  .or__inc-item{font-size:11.5px;color:rgba(255,255,255,.7);padding:5px 7px;background:rgba(255,255,255,.04);border-radius:5px}
  .or__inc-item::before{content:"✓ ";color:#27ae60;font-weight:800}
  .or__cta{display:block;width:100%;padding:16px;background:var(--accent,#FF6B35);color:#fff;text-align:center;text-decoration:none;border-radius:var(--radius,11px);font-size:15.5px;font-weight:900;margin-bottom:9px;animation:orP 2.5s ease-in-out infinite}
  @keyframes orP{0%,100%{box-shadow:0 4px 18px rgba(255,107,53,.35)}50%{box-shadow:0 4px 28px rgba(255,107,53,.6)}}
  .or__sub{text-align:center;font-size:11px;color:rgba(255,255,255,.35);line-height:1.5}
</style>

<section class="or">
  <h2 class="or__h">{{ headline }}</h2>
  {% if offer_img != blank %}<img class="or__img" src="{{ offer_img }}" alt="Bundle" loading="lazy">
  {% else %}<div class="or__ph">📷 Imagen del bundle / flatlay</div>{% endif %}
  <div class="or__price">
    {% if orig_price != blank %}<div class="or__orig">Antes: {{ orig_price }}</div>{% endif %}
    <div class="or__sale">{{ sale_price }}</div>
    {% if savings_text != blank %}<span class="or__save">✅ {{ savings_text }}</span>{% endif %}
  </div>
  <div class="or__cd">
    <div class="or__cd-lbl">⏱ {{ urgency_label }}</div>
    <div class="or__timer">
      <div class="or__tu"><div class="or__tn" id="orH">11</div><div class="or__tl">Hrs</div></div>
      <div class="or__ts">:</div>
      <div class="or__tu"><div class="or__tn" id="orM">47</div><div class="or__tl">Min</div></div>
      <div class="or__ts">:</div>
      <div class="or__tu"><div class="or__tn" id="orS">33</div><div class="or__tl">Seg</div></div>
    </div>
  </div>
  {% assign inc = includes | split: '|' %}
  <div class="or__inc">
    <div class="or__inc-lbl">Tu pedido incluye</div>
    <div class="or__inc-grid">
      {% for item in inc %}{% if item != blank %}<div class="or__inc-item">{{ item | strip }}</div>{% endif %}{% endfor %}
    </div>
  </div>
  <a class="or__cta" href="{{ cta_url }}">{{ cta_text }}</a>
  <p class="or__sub">{{ guarantee }}<br>{{ sub_cta }}</p>
</section>

<script>
(function(){
  const k='orEnd2';let e=parseInt(localStorage.getItem(k));
  if(!e||e<Date.now()){e=Date.now()+(11*3600+47*60+33)*1000;localStorage.setItem(k,e);}
  function p(n){return String(n).padStart(2,'0')}
  function t(){const d=Math.max(0,e-Date.now());document.getElementById('orH').textContent=p(Math.floor(d/3600000));document.getElementById('orM').textContent=p(Math.floor(d%3600000/60000));document.getElementById('orS').textContent=p(Math.floor(d%60000/1000));if(d>0)setTimeout(t,1000)}
  t();
})();
</script>
```

---

## SECCIÓN 9 — FAQ

Formato: **Código Liquid únicamente**

```liquid
{% comment %} SECCIÓN: FAQ | ESTILO: [nombre] {% endcomment %}
{% assign headline    = "Preguntas frecuentes" %}
{% assign subheadline = "Todo lo que necesitas saber antes de ordenar" %}
{% assign q1 = "Pregunta 1" %} {% assign a1 = "Respuesta 1." %}
{% assign q2 = "Pregunta 2" %} {% assign a2 = "Respuesta 2." %}
{% assign q3 = "Pregunta 3" %} {% assign a3 = "Respuesta 3." %}
{% assign q4 = "Pregunta 4" %} {% assign a4 = "Respuesta 4." %}
{% assign q5 = "Pregunta 5" %} {% assign a5 = "Respuesta 5." %}
{% assign q6 = "Pregunta 6" %} {% assign a6 = "Respuesta 6." %}
{% assign q7 = "Pregunta 7" %} {% assign a7 = "Respuesta 7." %}
{% assign q8 = "Pregunta 8" %} {% assign a8 = "Respuesta 8." %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .fq{padding:24px 16px;background:var(--bg,#fff);font-family:var(--font-body-family,sans-serif)}
  .fq__h{font-size:20px;font-weight:800;text-align:center;color:var(--text-primary,#111);margin:0 0 3px}
  .fq__sub{font-size:12.5px;text-align:center;color:var(--text-secondary,#888);margin-bottom:14px}
  .fq__list{display:flex;flex-direction:column;gap:6px}
  .fq__item{border:1.5px solid var(--border,#e8e8e8);border-radius:var(--radius,9px);overflow:hidden;transition:border-color .2s}
  .fq__item.open{border-color:var(--accent,#111)}
  .fq__btn{width:100%;padding:12px 13px;background:var(--card-bg,#fff);border:none;text-align:left;display:flex;justify-content:space-between;align-items:center;cursor:pointer;font-size:13px;font-weight:700;color:var(--text-primary,#111);line-height:1.3;gap:10px}
  .fq__ico{flex-shrink:0;width:21px;height:21px;border-radius:50%;background:var(--bg-alt,#f0f0f0);display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:900;color:var(--text-primary,#555);transition:all .22s}
  .fq__item.open .fq__ico{background:var(--accent,#111);color:var(--bg,#fff);transform:rotate(45deg)}
  .fq__body{max-height:0;overflow:hidden;transition:max-height .3s ease}
  .fq__item.open .fq__body{max-height:400px}
  .fq__ans{padding:11px 13px;font-size:12.5px;color:var(--text-secondary,#555);line-height:1.6;border-top:1px solid var(--border,#f0f0f0)}
</style>

{% assign _qs = q1 | append: '^^^' | append: q2 | append: '^^^' | append: q3 | append: '^^^' | append: q4 | append: '^^^' | append: q5 | append: '^^^' | append: q6 | append: '^^^' | append: q7 | append: '^^^' | append: q8 | split: '^^^' %}
{% assign _as = a1 | append: '^^^' | append: a2 | append: '^^^' | append: a3 | append: '^^^' | append: a4 | append: '^^^' | append: a5 | append: '^^^' | append: a6 | append: '^^^' | append: a7 | append: '^^^' | append: a8 | split: '^^^' %}

<section class="fq">
  <h2 class="fq__h">{{ headline }}</h2>
  {% if subheadline != blank %}<p class="fq__sub">{{ subheadline }}</p>{% endif %}
  <div class="fq__list">
    {% for q in _qs %}
      {% if q != blank %}
        <div class="fq__item">
          <button class="fq__btn"><span>{{ q | strip }}</span><span class="fq__ico">+</span></button>
          <div class="fq__body"><div class="fq__ans">{{ _as[forloop.index0] | strip }}</div></div>
        </div>
      {% endif %}
    {% endfor %}
  </div>
</section>

<script>
document.querySelectorAll('.fq__btn').forEach(b=>{b.addEventListener('click',function(){const i=this.closest('.fq__item'),o=i.classList.contains('open');document.querySelectorAll('.fq__item').forEach(x=>x.classList.remove('open'));if(!o)i.classList.add('open')})});
</script>
```

---

## SECCIÓN 10 — RESEÑAS ESCRITAS

Formato: **Código Liquid únicamente**

```liquid
{% comment %} SECCIÓN: Reseñas | ESTILO: [nombre] {% endcomment %}
{% assign headline       = "Lo que dicen nuestros clientes" %}
{% assign rating_summary = "4.8 de 5 — Basado en 1,247 reseñas verificadas" %}
{% assign initial_show   = 4 %}

{% comment %}
  RESEÑAS — una por línea, formato:
  Nombre|Estrellas(1-5)|Ciudad|Fecha|Título|Texto de reseña|Badge
  
  Generar 25 reseñas reales-sounding del mercado objetivo.
  Distribución: 80% de 5 estrellas, 15% de 4, 5% de 4.9 → promedio 4.8
  Lenguaje coloquial local (MX/CO/GT según mercado). Variadas en extensión.
{% endcomment %}

{% assign _rv = "
Nombre 1|5|Ciudad, Estado|Hace 2 días|Título genuino|Texto de reseña específico y creíble que menciona un detalle concreto del producto.|✅ Compra verificada
Nombre 2|5|Ciudad, Estado|Hace 4 días|Título genuino|Texto de reseña específico y creíble que menciona un detalle concreto del producto.|✅ Compra verificada
Nombre 3|4|Ciudad, Estado|Hace 1 semana|Título genuino|Texto de reseña específico y creíble que menciona un detalle concreto del producto.|✅ Compra verificada
" | split: "
" %}
{% comment %} ↑ Reemplaza con las 25 reseñas reales generadas para el producto {% endcomment %}

<style>
  /* === VARIABLES DEL ESTILO === */
  .rv{padding:24px 16px;background:var(--bg-alt,#f4f7fb);font-family:var(--font-body-family,sans-serif)}
  .rv__h{font-size:20px;font-weight:800;text-align:center;margin:0 0 3px;color:var(--text-primary,#111)}
  .rv__sum{font-size:12px;text-align:center;color:var(--text-secondary,#888);margin-bottom:4px}
  .rv__stars{text-align:center;font-size:20px;margin-bottom:14px}
  .rv__grid{display:flex;flex-direction:column;gap:8px}
  .rv__card{background:var(--card-bg,#fff);border-radius:var(--radius,11px);padding:12px 13px;box-shadow:var(--shadow,0 1px 6px rgba(0,0,0,.06))}
  .rv__card.hidden{display:none}
  .rv__top{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:4px;gap:7px}
  .rv__author{font-size:13px;font-weight:800;color:var(--text-primary,#111)}
  .rv__badge{font-size:9px;color:#2e7d32;font-weight:700;background:#e8f5e9;padding:2px 6px;border-radius:20px;white-space:nowrap;flex-shrink:0}
  .rv__rating{font-size:11px;margin-bottom:3px}
  .rv__title{font-size:12.5px;font-weight:800;color:var(--text-primary,#111);margin-bottom:3px;line-height:1.2}
  .rv__body{font-size:12px;color:var(--text-secondary,#555);line-height:1.55}
  .rv__meta{font-size:10px;color:#aabbcc;margin-top:6px}
  .rv__more{display:block;width:100%;padding:12px;background:transparent;border:2px solid var(--text-primary,#111);border-radius:var(--radius,9px);font-size:13px;font-weight:800;color:var(--text-primary,#111);cursor:pointer;margin-top:12px;text-align:center;transition:all .2s}
  .rv__more:hover{background:var(--text-primary,#111);color:var(--bg,#fff)}
</style>

{% assign _count = 0 %}
<section class="rv">
  <h2 class="rv__h">{{ headline }}</h2>
  <p class="rv__sum">{{ rating_summary }}</p>
  <div class="rv__stars">⭐⭐⭐⭐⭐</div>
  <div class="rv__grid" id="rvG">
    {% for row in _rv %}
      {% assign r = row | strip %}
      {% if r != blank %}
        {% assign p = r | split: '|' %}
        {% if p.size >= 7 %}
          {% assign _count = _count | plus: 1 %}
          <div class="rv__card{% if _count > initial_show %} hidden{% endif %}">
            <div class="rv__top"><span class="rv__author">{{ p[0] }}</span><span class="rv__badge">✔ {{ p[6] }}</span></div>
            <div class="rv__rating">{% assign st = p[1] | times: 1 %}{% for i in (1..st) %}⭐{% endfor %}</div>
            <div class="rv__title">{{ p[4] }}</div>
            <div class="rv__body">{{ p[5] }}</div>
            <div class="rv__meta">{{ p[2] }} · {{ p[3] }}</div>
          </div>
        {% endif %}
      {% endif %}
    {% endfor %}
  </div>
  <button class="rv__more" id="rvBtn">Ver más opiniones</button>
</section>

<script>
(function(){
  const btn=document.getElementById('rvBtn'),grid=document.getElementById('rvG');
  let exp=false,init={{ initial_show }};
  btn.addEventListener('click',function(){
    if(!exp){grid.querySelectorAll('.rv__card.hidden').forEach(c=>c.classList.remove('hidden'));btn.textContent='Ver menos';exp=true;}
    else{let i=0;grid.querySelectorAll('.rv__card').forEach(c=>{i++;if(i>init)c.classList.add('hidden')});btn.textContent='Ver más opiniones';exp=false;}
  });
})();
</script>
```

---

## Checklist pre-entrega por sección

```
□ Sin {% schema %} en el código
□ Variables con {% assign %} al inicio — editables directamente
□ Estilo declarado en comentario inicial
□ Variables CSS del estilo pegadas (o placeholder indicado)
□ Imágenes: placeholder visible cuando img_src = ""
□ Padding vertical ≤ 28px
□ Sin listas verticales largas — grid 2col o chips horizontales
□ Font-size cuerpo ≤ 13px
□ JS mínimo, autoejecutable, sin dependencias externas
□ Verificado mentalmente en 390px de ancho
```

---

# SECCIONES AVANZADAS (11-20)

> Nuevas secciones inspiradas en LPs LATAM/US top de 2026 (Nuflos, Hims, Ritual, By Far).
> Estas son secciones de **alto impacto** que se usan cuando el cliente quiere una LP larga (12-18 secciones) tipo product-page-as-funnel.

---

## SECCIÓN 11 — PRE-HEADER COUNTDOWN BAR

Banner top de página con urgencia. Va arriba de todo, antes del header.

```liquid
{% comment %} SECCIÓN: Pre-header Countdown | MOOD: [nombre] {% endcomment %}
{% assign banner_eyebrow = "OFERTA POR TIEMPO LIMITADO" %}
{% assign banner_text = "Compra ahora y ahorra hasta 51%" %}
{% assign banner_hours = 23 %}
{% assign banner_mins = 47 %}

<style>
  .phc{background:var(--accent,#E11D48);color:#fff;padding:8px 16px;text-align:center;font-family:'Inter',sans-serif;display:flex;align-items:center;justify-content:center;gap:12px;flex-wrap:wrap;font-size:12.5px;font-weight:600}
  .phc__lbl{font-weight:800;text-transform:uppercase;letter-spacing:1.2px;font-size:10.5px;opacity:.9}
  .phc__txt{font-weight:700}
  .phc__timer{display:inline-flex;align-items:center;gap:4px;font-variant-numeric:tabular-nums;background:rgba(0,0,0,.18);padding:3px 10px;border-radius:6px}
  .phc__n{font-weight:900;font-size:13px}
  .phc__u{font-size:9.5px;opacity:.75;margin-left:1px}
  .phc__sep{opacity:.5}
</style>

<div class="phc">
  <span class="phc__lbl">⏰ {{ banner_eyebrow }}</span>
  <span class="phc__txt">{{ banner_text }}</span>
  <span class="phc__timer">
    <span class="phc__n" data-phc-h>{{ banner_hours }}</span><span class="phc__u">h</span>
    <span class="phc__sep">:</span>
    <span class="phc__n" data-phc-m>{{ banner_mins }}</span><span class="phc__u">m</span>
    <span class="phc__sep">:</span>
    <span class="phc__n" data-phc-s>00</span><span class="phc__u">s</span>
  </span>
</div>

<script>
(function(){
  var k='phcEnd',e=parseInt(localStorage.getItem(k)||'0',10);
  if(!e||e<Date.now()){e=Date.now()+({{ banner_hours }}*3600+{{ banner_mins }}*60)*1000;localStorage.setItem(k,e);}
  function p(n){return String(n).padStart(2,'0');}
  function t(){var d=Math.max(0,e-Date.now());var h=Math.floor(d/3600000),m=Math.floor(d%3600000/60000),s=Math.floor(d%60000/1000);
    var eh=document.querySelector('[data-phc-h]');if(eh)eh.textContent=p(h);
    var em=document.querySelector('[data-phc-m]');if(em)em.textContent=p(m);
    var es=document.querySelector('[data-phc-s]');if(es)es.textContent=p(s);
    if(d>0)setTimeout(t,1000);}
  t();
})();
</script>
```

---

## SECCIÓN 12 — TRUST BADGES CONSTELLATION

Constelación de certificaciones / claims de confianza. Estilo: badges en grid 3-5 col + checkmarks list.

```liquid
{% comment %} SECCIÓN: Trust Badges | MOOD: [nombre] {% endcomment %}
{% assign tb_eyebrow = "Confianza basada en hechos" %}
{% assign tb_headline = "Calidad sin atajos" %}
{% assign tb_badge1 = "Fórmula con respaldo clínico|🔬" %}
{% assign tb_badge2 = "Probado por terceros|🔒" %}
{% assign tb_badge3 = "Instalaciones GMP|📋" %}
{% assign tb_badge4 = "Apto vegano|🌱" %}
{% assign tb_badge5 = "Sin saborizantes artificiales|✓" %}
{% assign tb_claims = "Sin alcohol|Sin azúcar añadida|Libre de gluten|Sin aditivos artificiales|Cruelty-free|Hecho en México" %}

<style>
  .tb{padding:36px 18px;background:var(--bg-alt,#FAF6F4);font-family:'Inter',sans-serif;text-align:center}
  .tb__eb{display:block;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .tb__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);margin:0 0 22px;letter-spacing:-.5px}
  .tb__grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;max-width:720px;margin:0 auto 22px}
  .tb__card{background:#fff;border-radius:12px;padding:18px 12px;box-shadow:0 2px 10px rgba(0,0,0,.04);display:flex;flex-direction:column;align-items:center;gap:8px}
  .tb__ico{font-size:24px;width:44px;height:44px;border-radius:50%;background:var(--accent-tint,#FCEEEE);color:var(--accent,#E11D48);display:flex;align-items:center;justify-content:center}
  .tb__t{font-size:12.5px;font-weight:700;color:var(--ink,#1A1A1A);line-height:1.3}
  .tb__claims{display:flex;flex-wrap:wrap;justify-content:center;gap:8px 14px;max-width:640px;margin:0 auto}
  .tb__claim{font-size:12.5px;color:var(--ink-soft,#5A5A5A);display:inline-flex;align-items:center;gap:6px}
  .tb__claim::before{content:'✓';color:#15803d;font-weight:900}
  @media(min-width:760px){.tb__grid{grid-template-columns:repeat(5,1fr);gap:10px}.tb__h{font-size:34px}}
</style>

<section class="tb">
  <span class="tb__eb">{{ tb_eyebrow }}</span>
  <h2 class="tb__h">{{ tb_headline }}</h2>
  <div class="tb__grid">
    {% assign _bs = tb_badge1 | append: '^^' | append: tb_badge2 | append: '^^' | append: tb_badge3 | append: '^^' | append: tb_badge4 | append: '^^' | append: tb_badge5 | split: '^^' %}
    {% for b in _bs %}
      {% assign p = b | split: '|' %}
      <div class="tb__card">
        <div class="tb__ico">{{ p[1] }}</div>
        <div class="tb__t">{{ p[0] }}</div>
      </div>
    {% endfor %}
  </div>
  <div class="tb__claims">
    {% assign _cs = tb_claims | split: '|' %}
    {% for c in _cs %}<span class="tb__claim">{{ c | strip }}</span>{% endfor %}
  </div>
</section>
```

---

## SECCIÓN 13 — STATISTICS (4 métricas grandes)

Validación con números. 4 stats en porcentaje o número grande.

```liquid
{% comment %} SECCIÓN: Statistics | MOOD: [nombre] {% endcomment %}
{% assign st_eyebrow = "Lo que dicen los datos" %}
{% assign st_headline = "Resultados que se sienten" %}
{% assign st_n1 = "93%" %}{% assign st_d1 = "Afirmaron sentirse menos hinchadas después de 2+ semanas" %}
{% assign st_n2 = "88%" %}{% assign st_d2 = "Notaron mejora en energía y claridad mental" %}
{% assign st_n3 = "96%" %}{% assign st_d3 = "Recomendarían el producto a una amiga" %}
{% assign st_n4 = "84%" %}{% assign st_d4 = "Afirmaron que funcionó cuando nada más dio resultado" %}
{% assign st_footnote = "Encuesta interna a 312 clientas mexicanas, octubre 2025" %}

<style>
  .st{padding:40px 18px;background:var(--bg,#fff);font-family:'Inter',sans-serif;text-align:center}
  .st__eb{display:block;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .st__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);margin:0 0 26px;letter-spacing:-.5px}
  .st__grid{display:grid;grid-template-columns:repeat(2,1fr);gap:24px 14px;max-width:680px;margin:0 auto 18px}
  .st__item{padding:6px}
  .st__n{font-family:'Fraunces',serif;font-size:54px;font-weight:800;color:var(--accent,#E11D48);line-height:.95;letter-spacing:-2px;margin-bottom:8px}
  .st__d{font-size:12.5px;color:var(--ink-soft,#5A5A5A);line-height:1.45;max-width:200px;margin:0 auto}
  .st__foot{font-size:10.5px;color:var(--ink-mute,#A0A0A0);font-style:italic;margin-top:14px}
  @media(min-width:760px){.st__grid{grid-template-columns:repeat(4,1fr)}.st__n{font-size:72px}.st__h{font-size:36px}}
</style>

<section class="st">
  <span class="st__eb">{{ st_eyebrow }}</span>
  <h2 class="st__h">{{ st_headline }}</h2>
  <div class="st__grid">
    <div class="st__item"><div class="st__n">{{ st_n1 }}</div><p class="st__d">{{ st_d1 }}</p></div>
    <div class="st__item"><div class="st__n">{{ st_n2 }}</div><p class="st__d">{{ st_d2 }}</p></div>
    <div class="st__item"><div class="st__n">{{ st_n3 }}</div><p class="st__d">{{ st_d3 }}</p></div>
    <div class="st__item"><div class="st__n">{{ st_n4 }}</div><p class="st__d">{{ st_d4 }}</p></div>
  </div>
  <p class="st__foot">{{ st_footnote }}</p>
</section>
```

---

## SECCIÓN 14 — INGREDIENTS DEEP-DIVE

Educar sobre componentes/ingredientes. 4 ingredientes con foto + nombre + beneficio.

```liquid
{% comment %} SECCIÓN: Ingredients Deep-Dive | MOOD: [nombre] {% endcomment %}
{% assign ig_eyebrow = "Cada ingrediente con propósito" %}
{% assign ig_headline = "La fórmula por dentro" %}
{% assign ig_sub = "Componentes con respaldo científico, dosificados con precisión." %}
{% assign ig1_name = "Peróxido de Hidrógeno" %}{% assign ig1_img = "" %}{% assign ig1_desc = "Agente blanqueador suave. Penetra el esmalte para eliminar manchas profundas." %}{% assign ig1_dose = "1.5%" %}
{% assign ig2_name = "Mentol Natural" %}{% assign ig2_img = "" %}{% assign ig2_desc = "Refresca y protege las encías durante el proceso de blanqueamiento." %}{% assign ig2_dose = "0.3%" %}
{% assign ig3_name = "Aceite de Eucalipto" %}{% assign ig3_img = "" %}{% assign ig3_desc = "Antibacterial natural que combate la placa y previene sensibilidad." %}{% assign ig3_dose = "0.2%" %}
{% assign ig4_name = "Glicerina Vegetal" %}{% assign ig4_img = "" %}{% assign ig4_desc = "Hidratante que protege la mucosa oral, hace la fórmula apta para uso diario." %}{% assign ig4_dose = "" %}

<style>
  .ig{padding:42px 18px;background:var(--bg-alt,#FAF6F4);font-family:'Inter',sans-serif}
  .ig__eb{display:block;text-align:center;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .ig__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);text-align:center;margin:0 0 8px;letter-spacing:-.5px}
  .ig__sub{font-family:'Fraunces',serif;font-style:italic;font-size:15px;color:var(--ink-soft,#5A5A5A);text-align:center;margin:0 auto 24px;max-width:480px}
  .ig__grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;max-width:720px;margin:0 auto}
  .ig__card{background:#fff;border-radius:14px;padding:16px;box-shadow:0 2px 10px rgba(0,0,0,.04)}
  .ig__img{width:100%;height:120px;object-fit:cover;border-radius:10px;margin-bottom:12px}
  .ig__ph{width:100%;height:120px;background:var(--accent-tint,#FCEEEE);border-radius:10px;margin-bottom:12px;display:flex;align-items:center;justify-content:center;color:var(--accent,#E11D48);font-family:'Fraunces',serif;font-style:italic;font-size:13px}
  .ig__name{font-family:'Fraunces',serif;font-weight:700;font-size:16px;color:var(--ink,#1A1A1A);margin:0 0 4px;line-height:1.2}
  .ig__dose{display:inline-block;background:var(--accent-tint,#FCEEEE);color:var(--accent,#E11D48);font-family:'Inter Mono',monospace;font-size:10.5px;font-weight:700;padding:2px 8px;border-radius:6px;margin-bottom:6px}
  .ig__desc{font-size:12px;color:var(--ink-soft,#5A5A5A);line-height:1.5;margin:0}
  @media(min-width:760px){.ig__grid{grid-template-columns:repeat(4,1fr)}.ig__h{font-size:34px}.ig__img,.ig__ph{height:160px}}
</style>

<section class="ig">
  <span class="ig__eb">{{ ig_eyebrow }}</span>
  <h2 class="ig__h">{{ ig_headline }}</h2>
  <p class="ig__sub">{{ ig_sub }}</p>
  <div class="ig__grid">
    <div class="ig__card">
      {% if ig1_img != blank %}<img class="ig__img" src="{{ ig1_img }}" alt="{{ ig1_name }}" loading="lazy">{% else %}<div class="ig__ph">Foto ingrediente</div>{% endif %}
      <h3 class="ig__name">{{ ig1_name }}</h3>
      {% if ig1_dose != blank %}<span class="ig__dose">{{ ig1_dose }}</span>{% endif %}
      <p class="ig__desc">{{ ig1_desc }}</p>
    </div>
    <div class="ig__card">
      {% if ig2_img != blank %}<img class="ig__img" src="{{ ig2_img }}" alt="{{ ig2_name }}" loading="lazy">{% else %}<div class="ig__ph">Foto ingrediente</div>{% endif %}
      <h3 class="ig__name">{{ ig2_name }}</h3>
      {% if ig2_dose != blank %}<span class="ig__dose">{{ ig2_dose }}</span>{% endif %}
      <p class="ig__desc">{{ ig2_desc }}</p>
    </div>
    <div class="ig__card">
      {% if ig3_img != blank %}<img class="ig__img" src="{{ ig3_img }}" alt="{{ ig3_name }}" loading="lazy">{% else %}<div class="ig__ph">Foto ingrediente</div>{% endif %}
      <h3 class="ig__name">{{ ig3_name }}</h3>
      {% if ig3_dose != blank %}<span class="ig__dose">{{ ig3_dose }}</span>{% endif %}
      <p class="ig__desc">{{ ig3_desc }}</p>
    </div>
    <div class="ig__card">
      {% if ig4_img != blank %}<img class="ig__img" src="{{ ig4_img }}" alt="{{ ig4_name }}" loading="lazy">{% else %}<div class="ig__ph">Foto ingrediente</div>{% endif %}
      <h3 class="ig__name">{{ ig4_name }}</h3>
      {% if ig4_dose != blank %}<span class="ig__dose">{{ ig4_dose }}</span>{% endif %}
      <p class="ig__desc">{{ ig4_desc }}</p>
    </div>
  </div>
</section>
```

---

## SECCIÓN 15 — PRODUCT JOURNEY TIMELINE (semana 1, 2, 3, 4+)

Establece expectativas temporales realistas. Crítico para reducir churn en producto recurrente.

```liquid
{% comment %} SECCIÓN: Product Journey | MOOD: [nombre] {% endcomment %}
{% assign pj_eyebrow = "Tu viaje, semana a semana" %}
{% assign pj_headline = "Qué esperar y cuándo" %}
{% assign pj_w1_title = "El alivio empieza" %}{% assign pj_w1_desc = "Notas que tu sonrisa se ve un poco más limpia. Cero sensibilidad. La rutina se vuelve hábito." %}
{% assign pj_w2_title = "El cambio se siente" %}{% assign pj_w2_desc = "Friends y familia empiezan a preguntar si te hiciste algo. Más confianza al sonreír." %}
{% assign pj_w3_title = "Los resultados visibles" %}{% assign pj_w3_desc = "Diferencia clara comparada con foto del día 1. Ya no piensas dos veces antes de reírte fuerte." %}
{% assign pj_w4_title = "Mantenimiento a largo plazo" %}{% assign pj_w4_desc = "Resultados consolidados. Una botella al mes para mantener la sonrisa que ganaste." %}
{% assign pj_cta = "Iniciar mi viaje →" %}
{% assign pj_cta_url = "#" %}

<style>
  .pj{padding:42px 18px;background:var(--bg,#fff);font-family:'Inter',sans-serif}
  .pj__eb{display:block;text-align:center;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .pj__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);text-align:center;margin:0 0 26px;letter-spacing:-.5px}
  .pj__timeline{max-width:580px;margin:0 auto;position:relative}
  .pj__timeline::before{content:'';position:absolute;left:24px;top:24px;bottom:24px;width:2px;background:var(--accent-tint,#FCEEEE)}
  .pj__step{display:flex;gap:18px;margin-bottom:24px;position:relative}
  .pj__num{flex-shrink:0;width:50px;height:50px;border-radius:50%;background:var(--accent,#E11D48);color:#fff;display:flex;align-items:center;justify-content:center;font-family:'Fraunces',serif;font-weight:800;font-size:18px;line-height:1;position:relative;z-index:1;box-shadow:0 4px 14px rgba(225,29,72,.2)}
  .pj__content{flex:1;padding-top:4px}
  .pj__t{font-family:'Fraunces',serif;font-weight:700;font-size:17px;color:var(--ink,#1A1A1A);margin:0 0 4px;line-height:1.2}
  .pj__d{font-size:13px;color:var(--ink-soft,#5A5A5A);line-height:1.55;margin:0}
  .pj__cta{display:block;width:100%;max-width:380px;margin:14px auto 0;padding:16px;background:var(--accent,#E11D48);color:#fff;text-align:center;text-decoration:none;border-radius:12px;font-size:15px;font-weight:800;box-shadow:0 4px 18px rgba(225,29,72,.32)}
  @media(min-width:760px){.pj__h{font-size:34px}.pj__num{width:60px;height:60px;font-size:22px}.pj__t{font-size:19px}.pj__d{font-size:14px}}
</style>

<section class="pj">
  <span class="pj__eb">{{ pj_eyebrow }}</span>
  <h2 class="pj__h">{{ pj_headline }}</h2>
  <div class="pj__timeline">
    <div class="pj__step"><div class="pj__num">S1</div><div class="pj__content"><h3 class="pj__t">{{ pj_w1_title }}</h3><p class="pj__d">{{ pj_w1_desc }}</p></div></div>
    <div class="pj__step"><div class="pj__num">S2</div><div class="pj__content"><h3 class="pj__t">{{ pj_w2_title }}</h3><p class="pj__d">{{ pj_w2_desc }}</p></div></div>
    <div class="pj__step"><div class="pj__num">S3</div><div class="pj__content"><h3 class="pj__t">{{ pj_w3_title }}</h3><p class="pj__d">{{ pj_w3_desc }}</p></div></div>
    <div class="pj__step"><div class="pj__num">4+</div><div class="pj__content"><h3 class="pj__t">{{ pj_w4_title }}</h3><p class="pj__d">{{ pj_w4_desc }}</p></div></div>
  </div>
  <a class="pj__cta" href="{{ pj_cta_url }}">{{ pj_cta }}</a>
</section>
```

---

## SECCIÓN 16 — COMPARISON TABLE (Nosotros vs Otros)

Tabla comparativa para diferenciar de competencia. Arma poderosa para mercados saturados.

```liquid
{% comment %} SECCIÓN: Comparison Table | MOOD: [nombre] {% endcomment %}
{% assign ct_eyebrow = "La diferencia importa" %}
{% assign ct_headline = "Nosotros vs el resto" %}
{% assign ct_brand_name = "iD Whitening" %}
{% assign ct_others_name = "Otras marcas" %}
{% assign ct_row1 = "Resultados visibles en 30 días|✓|✗" %}
{% assign ct_row2 = "Sin sensibilidad — fórmula con peróxido suave|✓|✗" %}
{% assign ct_row3 = "Garantía 30 días o reembolso 100%|✓|✗" %}
{% assign ct_row4 = "Sin tiras pegajosas ni geles|✓|✗" %}
{% assign ct_row5 = "Café-proof: diseñado para tu rutina|✓|✗" %}
{% assign ct_row6 = "Aceites esenciales que protegen encías|✓|✗" %}
{% assign ct_row7 = "Mecanismo único iD con respaldo clínico|✓|✗" %}

<style>
  .cmp{padding:42px 18px;background:var(--bg-alt,#FAF6F4);font-family:'Inter',sans-serif}
  .cmp__eb{display:block;text-align:center;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .cmp__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);text-align:center;margin:0 0 22px;letter-spacing:-.5px}
  .cmp__table{background:#fff;border-radius:14px;overflow:hidden;box-shadow:0 4px 18px rgba(0,0,0,.06);max-width:680px;margin:0 auto}
  .cmp__head{display:grid;grid-template-columns:1.4fr .8fr .8fr;background:var(--ink,#1A1A1A);color:#fff}
  .cmp__head-cell{padding:14px 12px;text-align:center;font-size:12.5px;font-weight:800;text-transform:uppercase;letter-spacing:1px}
  .cmp__head-cell:first-child{text-align:left}
  .cmp__brand{color:var(--accent,#E11D48)}
  .cmp__row{display:grid;grid-template-columns:1.4fr .8fr .8fr;border-top:1px solid var(--border,#f0e8e4)}
  .cmp__cell{padding:14px 12px;font-size:13px;display:flex;align-items:center;line-height:1.4}
  .cmp__cell--label{font-weight:500;color:var(--ink,#1A1A1A)}
  .cmp__cell--check{justify-content:center;font-size:18px;font-weight:900}
  .cmp__cell--yes{color:#15803d;background:#f0fdf4}
  .cmp__cell--no{color:#a0a0a0;background:#fafafa}
  @media(min-width:760px){.cmp__h{font-size:34px}.cmp__cell{font-size:14px;padding:16px}}
</style>

<section class="cmp">
  <span class="cmp__eb">{{ ct_eyebrow }}</span>
  <h2 class="cmp__h">{{ ct_headline }}</h2>
  <div class="cmp__table">
    <div class="cmp__head">
      <div class="cmp__head-cell">Característica</div>
      <div class="cmp__head-cell cmp__brand">{{ ct_brand_name }}</div>
      <div class="cmp__head-cell">{{ ct_others_name }}</div>
    </div>
    {% assign _rows = ct_row1 | append: '^^' | append: ct_row2 | append: '^^' | append: ct_row3 | append: '^^' | append: ct_row4 | append: '^^' | append: ct_row5 | append: '^^' | append: ct_row6 | append: '^^' | append: ct_row7 | split: '^^' %}
    {% for row in _rows %}
      {% assign p = row | split: '|' %}
      <div class="cmp__row">
        <div class="cmp__cell cmp__cell--label">{{ p[0] }}</div>
        <div class="cmp__cell cmp__cell--check cmp__cell--yes">{{ p[1] }}</div>
        <div class="cmp__cell cmp__cell--check cmp__cell--no">{{ p[2] }}</div>
      </div>
    {% endfor %}
  </div>
</section>
```

---

## SECCIÓN 17 — REASONS CARDS (5 razones para elegirnos)

5 argumentos de venta diferenciadores en cards con imagen.

```liquid
{% comment %} SECCIÓN: Reasons Cards | MOOD: [nombre] {% endcomment %}
{% assign rc_eyebrow = "5 razones para elegirnos" %}
{% assign rc_headline = "Por qué no es solo otro enjuague" %}
{% assign rc_1_t = "Mecanismo iD único" %}{% assign rc_1_d = "Combinación patentada de peróxido suave + aceites esenciales. No es genérico." %}{% assign rc_1_img = "" %}
{% assign rc_2_t = "Diseñado para tu vida real" %}{% assign rc_2_d = "Café, té, vino — no tienes que dejar nada. La fórmula trabaja con tu rutina." %}{% assign rc_2_img = "" %}
{% assign rc_3_t = "Cero sensibilidad" %}{% assign rc_3_d = "El 96% de usuarias confirma cero molestias vs. tiras tradicionales." %}{% assign rc_3_img = "" %}
{% assign rc_4_t = "Resultados con datos" %}{% assign rc_4_d = "30 días promedio para cambio visible. Documentado en 312 clientas mexicanas." %}{% assign rc_4_img = "" %}
{% assign rc_5_t = "Garantía total" %}{% assign rc_5_d = "Si no funciona, te devolvemos el 100%. El riesgo es nuestro, no tuyo." %}{% assign rc_5_img = "" %}
{% assign rc_cta = "Probar sin riesgo →" %}
{% assign rc_cta_url = "#" %}

<style>
  .rc{padding:42px 18px;background:var(--bg,#fff);font-family:'Inter',sans-serif}
  .rc__eb{display:block;text-align:center;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .rc__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);text-align:center;margin:0 0 26px;letter-spacing:-.5px}
  .rc__list{display:flex;flex-direction:column;gap:18px;max-width:640px;margin:0 auto}
  .rc__card{display:flex;gap:18px;align-items:flex-start;background:var(--bg-alt,#FAF6F4);border-radius:14px;padding:18px;box-shadow:0 2px 10px rgba(0,0,0,.04)}
  .rc__num{flex-shrink:0;width:44px;height:44px;border-radius:50%;background:var(--accent,#E11D48);color:#fff;display:flex;align-items:center;justify-content:center;font-family:'Fraunces',serif;font-weight:800;font-size:18px;line-height:1}
  .rc__body{flex:1}
  .rc__t{font-family:'Fraunces',serif;font-weight:700;font-size:16px;color:var(--ink,#1A1A1A);margin:0 0 4px;line-height:1.25}
  .rc__d{font-size:13px;color:var(--ink-soft,#5A5A5A);line-height:1.55;margin:0}
  .rc__cta{display:block;width:100%;max-width:380px;margin:24px auto 0;padding:16px;background:var(--accent,#E11D48);color:#fff;text-align:center;text-decoration:none;border-radius:12px;font-size:15px;font-weight:800;box-shadow:0 4px 18px rgba(225,29,72,.32)}
  @media(min-width:760px){.rc__h{font-size:34px}.rc__t{font-size:18px}.rc__d{font-size:14px}}
</style>

<section class="rc">
  <span class="rc__eb">{{ rc_eyebrow }}</span>
  <h2 class="rc__h">{{ rc_headline }}</h2>
  <div class="rc__list">
    <div class="rc__card"><div class="rc__num">01</div><div class="rc__body"><h3 class="rc__t">{{ rc_1_t }}</h3><p class="rc__d">{{ rc_1_d }}</p></div></div>
    <div class="rc__card"><div class="rc__num">02</div><div class="rc__body"><h3 class="rc__t">{{ rc_2_t }}</h3><p class="rc__d">{{ rc_2_d }}</p></div></div>
    <div class="rc__card"><div class="rc__num">03</div><div class="rc__body"><h3 class="rc__t">{{ rc_3_t }}</h3><p class="rc__d">{{ rc_3_d }}</p></div></div>
    <div class="rc__card"><div class="rc__num">04</div><div class="rc__body"><h3 class="rc__t">{{ rc_4_t }}</h3><p class="rc__d">{{ rc_4_d }}</p></div></div>
    <div class="rc__card"><div class="rc__num">05</div><div class="rc__body"><h3 class="rc__t">{{ rc_5_t }}</h3><p class="rc__d">{{ rc_5_d }}</p></div></div>
  </div>
  <a class="rc__cta" href="{{ rc_cta_url }}">{{ rc_cta }}</a>
</section>
```

---

## SECCIÓN 18 — BUNDLE PRICING TIERS (1x / 2x / 3x)

3 opciones de compra con descuentos progresivos. Pieza CRÍTICA — donde realmente se vende.

```liquid
{% comment %} SECCIÓN: Bundle Pricing | MOOD: [nombre] {% endcomment %}
{% assign bp_eyebrow = "Elige tu plan" %}
{% assign bp_headline = "Cuanto más, mejor ahorras" %}
{% assign bp_sub = "Tratamiento de 30 / 60 / 90 días. Mismo producto, mejor precio por botella." %}

{% assign bp_o1_name = "Starter" %}{% assign bp_o1_bottles = "1 botella" %}{% assign bp_o1_orig = "$499" %}{% assign bp_o1_sale = "$399" %}{% assign bp_o1_unit = "$399 por botella" %}{% assign bp_o1_save = "Ahorras $100" %}{% assign bp_o1_badge = "" %}
{% assign bp_o2_name = "Tratamiento Completo" %}{% assign bp_o2_bottles = "2 botellas" %}{% assign bp_o2_orig = "$998" %}{% assign bp_o2_sale = "$699" %}{% assign bp_o2_unit = "$349 por botella" %}{% assign bp_o2_save = "Ahorras $299" %}{% assign bp_o2_badge = "MÁS VENDIDO" %}
{% assign bp_o3_name = "Protocolo Pro" %}{% assign bp_o3_bottles = "3 botellas" %}{% assign bp_o3_orig = "$1,497" %}{% assign bp_o3_sale = "$899" %}{% assign bp_o3_unit = "$299 por botella" %}{% assign bp_o3_save = "Ahorras $598" %}{% assign bp_o3_badge = "MEJOR VALOR" %}

{% assign bp_cta = "Agregar al carrito" %}
{% assign bp_guarantee = "✓ Garantía 30 días o reembolso 100%" %}

<style>
  .bp{padding:42px 18px;background:var(--bg-alt,#FAF6F4);font-family:'Inter',sans-serif}
  .bp__eb{display:block;text-align:center;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .bp__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);text-align:center;margin:0 0 8px;letter-spacing:-.5px}
  .bp__sub{font-family:'Fraunces',serif;font-style:italic;font-size:14px;color:var(--ink-soft,#5A5A5A);text-align:center;margin:0 auto 24px;max-width:480px}
  .bp__grid{display:flex;flex-direction:column;gap:14px;max-width:380px;margin:0 auto}
  .bp__card{position:relative;background:#fff;border-radius:14px;padding:20px 18px;box-shadow:0 4px 16px rgba(0,0,0,.06);border:2px solid transparent;transition:all .2s;cursor:pointer}
  .bp__card:hover{border-color:var(--accent,#E11D48);transform:translateY(-2px)}
  .bp__card--featured{border-color:var(--accent,#E11D48);background:linear-gradient(180deg,#fff 0%,#FCEEEE 100%)}
  .bp__badge{position:absolute;top:-10px;left:50%;transform:translateX(-50%);background:var(--accent,#E11D48);color:#fff;font-size:10.5px;font-weight:800;letter-spacing:1.5px;padding:5px 12px;border-radius:20px;white-space:nowrap}
  .bp__top{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
  .bp__name{font-family:'Fraunces',serif;font-weight:700;font-size:17px;color:var(--ink,#1A1A1A)}
  .bp__bottles{font-size:12px;color:var(--ink-soft,#5A5A5A);background:var(--bg-alt,#FAF6F4);padding:3px 9px;border-radius:6px;font-weight:600}
  .bp__price{display:flex;align-items:baseline;gap:8px;margin-bottom:4px}
  .bp__sale{font-family:'Fraunces',serif;font-size:32px;font-weight:800;color:var(--accent,#E11D48);line-height:1;letter-spacing:-1px}
  .bp__orig{font-size:14px;color:var(--ink-mute,#A0A0A0);text-decoration:line-through}
  .bp__unit{font-size:11.5px;color:var(--ink-soft,#5A5A5A);margin-bottom:8px}
  .bp__save{display:inline-block;background:#f0fdf4;color:#15803d;font-size:11px;font-weight:700;padding:3px 9px;border-radius:6px;margin-bottom:14px}
  .bp__btn{display:block;width:100%;padding:14px;background:var(--ink,#1A1A1A);color:#fff;text-align:center;text-decoration:none;border-radius:10px;font-size:14px;font-weight:800;letter-spacing:.3px;transition:background .2s}
  .bp__card--featured .bp__btn{background:var(--accent,#E11D48);box-shadow:0 4px 18px rgba(225,29,72,.32)}
  .bp__btn:hover{background:var(--accent,#E11D48)}
  .bp__guarantee{text-align:center;font-size:12.5px;color:#15803d;font-weight:600;margin-top:18px}
  @media(min-width:760px){.bp__grid{flex-direction:row;max-width:920px;align-items:flex-end}.bp__card{flex:1}.bp__card--featured{transform:scale(1.05)}.bp__h{font-size:36px}}
</style>

<section class="bp">
  <span class="bp__eb">{{ bp_eyebrow }}</span>
  <h2 class="bp__h">{{ bp_headline }}</h2>
  <p class="bp__sub">{{ bp_sub }}</p>
  <div class="bp__grid">
    <div class="bp__card">
      {% if bp_o1_badge != blank %}<span class="bp__badge">{{ bp_o1_badge }}</span>{% endif %}
      <div class="bp__top"><span class="bp__name">{{ bp_o1_name }}</span><span class="bp__bottles">{{ bp_o1_bottles }}</span></div>
      <div class="bp__price"><span class="bp__sale">{{ bp_o1_sale }}</span><span class="bp__orig">{{ bp_o1_orig }}</span></div>
      <div class="bp__unit">{{ bp_o1_unit }}</div>
      <span class="bp__save">{{ bp_o1_save }}</span>
      <a class="bp__btn" href="#">{{ bp_cta }}</a>
    </div>
    <div class="bp__card bp__card--featured">
      {% if bp_o2_badge != blank %}<span class="bp__badge">{{ bp_o2_badge }}</span>{% endif %}
      <div class="bp__top"><span class="bp__name">{{ bp_o2_name }}</span><span class="bp__bottles">{{ bp_o2_bottles }}</span></div>
      <div class="bp__price"><span class="bp__sale">{{ bp_o2_sale }}</span><span class="bp__orig">{{ bp_o2_orig }}</span></div>
      <div class="bp__unit">{{ bp_o2_unit }}</div>
      <span class="bp__save">{{ bp_o2_save }}</span>
      <a class="bp__btn" href="#">{{ bp_cta }}</a>
    </div>
    <div class="bp__card">
      {% if bp_o3_badge != blank %}<span class="bp__badge">{{ bp_o3_badge }}</span>{% endif %}
      <div class="bp__top"><span class="bp__name">{{ bp_o3_name }}</span><span class="bp__bottles">{{ bp_o3_bottles }}</span></div>
      <div class="bp__price"><span class="bp__sale">{{ bp_o3_sale }}</span><span class="bp__orig">{{ bp_o3_orig }}</span></div>
      <div class="bp__unit">{{ bp_o3_unit }}</div>
      <span class="bp__save">{{ bp_o3_save }}</span>
      <a class="bp__btn" href="#">{{ bp_cta }}</a>
    </div>
  </div>
  <p class="bp__guarantee">{{ bp_guarantee }}</p>
</section>
```

---

## SECCIÓN 19 — GUARANTEE BADGE DEDICADO

Sello de garantía visualmente prominente + descripción de risk reversal.

```liquid
{% comment %} SECCIÓN: Guarantee Badge | MOOD: [nombre] {% endcomment %}
{% assign gb_eyebrow = "Sin riesgo para ti" %}
{% assign gb_headline = "Garantía 30 días o reembolso 100%" %}
{% assign gb_desc = "Pruébalo 30 días siguiendo el protocolo. Si no ves resultados notables, mándanos un email y te devolvemos el 100% del dinero en 48 horas. Sin preguntas. Sin papeleo. Te quedas con los bonos digitales." %}
{% assign gb_steps = "Pídelo hoy|Pruébalo 30 días|Si no funciona, te reembolsamos al 100%" %}

<style>
  .gb{padding:48px 18px;background:var(--bg,#fff);font-family:'Inter',sans-serif}
  .gb__inner{max-width:680px;margin:0 auto;display:flex;flex-direction:column;align-items:center;text-align:center;gap:18px}
  .gb__eb{display:block;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48)}
  .gb__stamp{width:160px;height:160px;border-radius:50%;border:3px solid var(--accent,#E11D48);display:flex;flex-direction:column;align-items:center;justify-content:center;color:var(--accent,#E11D48);transform:rotate(-5deg);font-family:'Fraunces',serif;position:relative;background:radial-gradient(circle,#fff 60%,transparent 100%)}
  .gb__stamp::before{content:'';position:absolute;inset:6px;border:1px solid var(--accent,#E11D48);border-radius:50%;opacity:.4}
  .gb__stamp-n{font-size:42px;font-weight:800;line-height:1;letter-spacing:-1px}
  .gb__stamp-u{font-size:14px;font-weight:600;text-transform:uppercase;letter-spacing:2px;margin-top:2px}
  .gb__stamp-s{font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:1.5px;margin-top:4px}
  .gb__h{font-family:'Fraunces','Playfair Display',serif;font-size:26px;font-weight:700;color:var(--ink,#1A1A1A);margin:0;line-height:1.2;letter-spacing:-.5px}
  .gb__desc{font-size:14px;color:var(--ink-soft,#5A5A5A);line-height:1.6;max-width:540px;margin:0}
  .gb__steps{display:grid;grid-template-columns:1fr;gap:8px;width:100%;max-width:400px;margin-top:8px}
  .gb__step{background:var(--bg-alt,#FAF6F4);padding:12px 14px;border-radius:10px;font-size:13px;font-weight:600;color:var(--ink,#1A1A1A);display:flex;align-items:center;gap:10px;text-align:left}
  .gb__step-n{flex-shrink:0;width:24px;height:24px;border-radius:50%;background:var(--accent,#E11D48);color:#fff;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:800}
  @media(min-width:760px){.gb__h{font-size:32px}.gb__stamp{width:200px;height:200px}.gb__stamp-n{font-size:52px}.gb__steps{grid-template-columns:repeat(3,1fr)}}
</style>

<section class="gb">
  <div class="gb__inner">
    <span class="gb__eb">{{ gb_eyebrow }}</span>
    <div class="gb__stamp">
      <span class="gb__stamp-n">30</span>
      <span class="gb__stamp-u">DÍAS</span>
      <span class="gb__stamp-s">GARANTÍA</span>
    </div>
    <h2 class="gb__h">{{ gb_headline }}</h2>
    <p class="gb__desc">{{ gb_desc }}</p>
    {% assign _steps = gb_steps | split: '|' %}
    <div class="gb__steps">
      {% for s in _steps %}
        <div class="gb__step"><span class="gb__step-n">{{ forloop.index }}</span><span>{{ s | strip }}</span></div>
      {% endfor %}
    </div>
  </div>
</section>
```

---

## SECCIÓN 20 — NEWSLETTER SIGNUP

Capture de email para clientes que no compran inmediatamente.

```liquid
{% comment %} SECCIÓN: Newsletter | MOOD: [nombre] {% endcomment %}
{% assign nl_eyebrow = "Únete a la comunidad" %}
{% assign nl_headline = "Tips, ofertas y novedades" %}
{% assign nl_desc = "Recibe 10% de descuento en tu primera compra + protocolo gratis de hábitos para mantener tu sonrisa." %}
{% assign nl_btn = "Quiero mi 10% off" %}
{% assign nl_form_action = "/contact#contact_form" %}

<style>
  .nl{padding:42px 18px;background:var(--bg-alt,#FAF6F4);font-family:'Inter',sans-serif;text-align:center}
  .nl__inner{max-width:520px;margin:0 auto}
  .nl__eb{display:block;font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:2.2px;color:var(--accent,#E11D48);margin-bottom:10px}
  .nl__h{font-family:'Fraunces','Playfair Display',serif;font-size:28px;font-weight:700;color:var(--ink,#1A1A1A);margin:0 0 10px;letter-spacing:-.5px}
  .nl__d{font-size:14px;color:var(--ink-soft,#5A5A5A);line-height:1.55;margin:0 0 22px}
  .nl__form{display:flex;flex-direction:column;gap:10px;max-width:380px;margin:0 auto}
  .nl__input{padding:14px 16px;background:#fff;border:1.5px solid var(--border,#f0e8e4);border-radius:12px;font-size:14px;font-family:inherit;color:var(--ink,#1A1A1A);outline:none;transition:border-color .2s}
  .nl__input:focus{border-color:var(--accent,#E11D48)}
  .nl__btn{padding:15px;background:var(--accent,#E11D48);color:#fff;border:none;border-radius:12px;font-size:14.5px;font-weight:800;cursor:pointer;letter-spacing:.3px;font-family:inherit;box-shadow:0 4px 14px rgba(225,29,72,.25);transition:transform .15s}
  .nl__btn:hover{transform:translateY(-1px)}
  .nl__legal{font-size:10.5px;color:var(--ink-mute,#A0A0A0);margin-top:12px;line-height:1.45}
  @media(min-width:760px){.nl__h{font-size:34px}.nl__form{flex-direction:row}.nl__input{flex:1}}
</style>

<section class="nl">
  <div class="nl__inner">
    <span class="nl__eb">{{ nl_eyebrow }}</span>
    <h2 class="nl__h">{{ nl_headline }}</h2>
    <p class="nl__d">{{ nl_desc }}</p>
    <form class="nl__form" action="{{ nl_form_action }}" method="post">
      <input type="hidden" name="form_type" value="customer">
      <input type="hidden" name="utf8" value="✓">
      <input type="hidden" name="contact[tags]" value="newsletter">
      <input class="nl__input" type="email" name="contact[email]" placeholder="Tu email" required>
      <button class="nl__btn" type="submit">{{ nl_btn }}</button>
    </form>
    <p class="nl__legal">Al suscribirte aceptas recibir emails de marketing. Puedes darte de baja en cualquier momento.</p>
  </div>
</section>
```

---

## ORDEN RECOMENDADO PARA LP LARGA (12-18 secciones)

```
1.  Pre-header Countdown Bar              (Sección 11)
2.  Above the fold (Title + Rating)       (Sección 2 — bloque custom)
3.  Trust Badges Constellation            (Sección 12)
4.  Problem Agitation                     (Sección 3)
5.  Customer Transformation               (Sección 4)
6.  Statistics                            (Sección 13)
7.  Highlight Benefits                    (Sección 6)
8.  Ingredients Deep-Dive                 (Sección 14)
9.  Product Journey Timeline              (Sección 15)
10. Expert Recommendation                 (Sección 7)
11. Comparison Table                      (Sección 16)
12. 5 Reasons Cards                       (Sección 17)
13. Social Proof Carousel                 (Sección 5)
14. Bundle Pricing Tiers                  (Sección 18)
15. Guarantee Badge                       (Sección 19)
16. FAQ                                   (Sección 9)
17. Written Reviews                       (Sección 10)
18. Newsletter Signup                     (Sección 20)
```

Para LP corta tipo product page premium (6-8 secciones):
```
1. Above the fold (con custom liquid blocks)
2. Trust Badges
3. Highlight Benefits
4. Ingredients
5. Bundle Pricing
6. Guarantee
7. FAQ
8. Reviews
```
