# SISTEMA DE MOOD BOARDS CURADOS (2026)

> Reemplazo del antiguo catálogo de 11 estilos genéricos. Aquí hay **8 moods curados** con referencias de marca reales, paletas tokenizadas, typeface pairings exactos y vocabulario decorativo específico. Cada mood tiene un anti-pattern explícito: qué NO usar.

---

## Cómo elegir el mood correcto (PROCESO OBLIGATORIO)

**ANTES de seleccionar, completa este check:**

1. ✅ ¿Leíste `06-brand-identity-discovery.md` y completaste el Brand Identity Brief?
2. ✅ ¿Identificaste el archetype de marca (Heroine, Caregiver, Lover, Sage, Outlaw, Magician, Creator, Ruler)?
3. ✅ ¿Hiciste WebFetch a 2-3 LPs de la competencia LATAM para saber qué NO copiar?
4. ✅ ¿El cliente tiene tienda existente? Si sí, ¿fetcheaste 1 página y extrajiste su sistema actual?

Si alguna respuesta es NO → vuelve a la Fase 1.5 antes de continuar.

---

## Matriz de Selección Mood × Archetype × Audiencia

| Mood | Archetype dominante | Audiencias que convierten | Categorías ideales |
|------|--------------------|-----------------------|--------------------|
| **1. Editorial Soft Luxury** | Lover, Sovereign | F 28-45 NSE M+, profesionales urbanas, novias | Skincare premium, suplementos femeninos, blanqueamiento dental, accesorios |
| **2. Clinical Premium** | Sage, Caregiver | F+M 30-55 NSE M+, escépticos, "ya probé de todo" | Salud hormonal, longevidad, suplementos clínicos, anti-age |
| **3. Maximalist Magazine** | Creator, Outlaw | F 22-35 NSE M+, fashion-forward, IG/TikTok activas | Cosmética viral, fashion, accesorios statement |
| **4. Sport Brutalism** | Hero, Warrior | M+F 22-40, fitness, runners, atletas amateurs | Suplementos deportivos, ropa fitness, recovery |
| **5. Warm Maternal** | Caregiver | F 26-40 madres y futuras madres | Maternidad, bebé, postparto, productos para mamás |
| **6. Tech Confidence** | Magician, Creator | M+F 20-32 Gen Z+millennials urbanos | Skincare hombre, gummies, sleep tech, gadgets bienestar |
| **7. Heritage Hispano** | Ruler, Sage | F+M 30-55 mercados MX/CO orgullosos de raíces | Productos artesanales, café, cosmética con ingredientes nativos |
| **8. Y2K Chaos Bonito** | Outlaw, Creator | F 16-26 ultra-online, TikTok primary | Belleza Gen Z, pestañas, nails, accesorios viral |

⚠️ **No mezclar más de 2 moods en una misma LP.** Generalmente 1 dominante + máx. 1 de apoyo para una sección puntual.

---

## MOOD 1 — EDITORIAL SOFT LUXURY

### Referencias de marca (mirar antes de codear)
- **Aēsop** (aesop.com/products) — minimalismo cálido, beige, serif refinado
- **Glossier early days** (glossier.com 2018-2020) — rosa pálido + serif romántico
- **Nécessaire** (necessaire.com) — soft pastels, comillas decorativas

### Paleta tokenizada (con nombres reales, no "color-1")

```css
--milk-tea: #FAF6F4;        /* fondo principal cálido */
--blush-soft: #FCEEEE;       /* card backgrounds, sections alternas */
--blush-mid: #F7E1DD;        /* hover states, borders sutiles */
--ink: #1A1A1A;              /* texto principal */
--ink-soft: #5C5C5C;         /* texto secundario, captions */
--accent: [BRAND COLOR];     /* del producto — el único color saturado */
--accent-tint: [ACCENT @ 10% opacity background];
```

### Typeface pairing (uno de estos dos)

- **Fraunces 600/700 (títulos) + Inter 400/500 (body)** — recomendado por defecto
- **Playfair Display 700 + Manrope 400** — alternativa más romántica

Cargar via Google Fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,700&family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
```

### Vocabulario decorativo (SÍ usar)
- ✅ Eyebrow labels uppercase letterspaced 2.2-2.5px en accent color
- ✅ Comilla decorativa serif gigante 48-56px en accent, posición top-left de blockquotes
- ✅ Checkmarks ✓ en círculo relleno accent + texto blanco (no en outline)
- ✅ Italic serif para gancho emocional ("una sola frase italic en medio de párrafo sans")
- ✅ Border-radius generoso (14-20px) y asimétrico ocasional (24px 8px 24px 8px)
- ✅ Shadows muy suaves (`0 4px 16px rgba(brand,0.06)`)

### Anti-patterns (NO usar)
- ❌ Gradientes púrpura/rosa neón
- ❌ Bordes negros gruesos brutalistas
- ❌ Iconos de Material Design
- ❌ Tipografía Comic Sans / cualquier scrap-y
- ❌ Backgrounds 100% blancos (siempre crema #FAF6F4)
- ❌ Emojis genéricos en todos los headers (☕💧🌿) — usar máx. 1-2 simbólicos

---

## MOOD 2 — CLINICAL PREMIUM

### Referencias
- **Ritual** (ritual.com) — azul navy + crema + transparencia radical
- **Hims/Hers** (forhims.com) — clinical green + warm cream
- **Cymbiotika** — packaging negro mate + dorado

### Paleta

```css
--clinical-cream: #F5F1EB;
--clinical-bone: #FFFFFF;
--clinical-navy: #1B2845;
--clinical-sage: #6B7F5E;
--accent: [BRAND COLOR — usually green or navy];
--ink: #0F1419;
--ink-soft: #5A6171;
```

### Typeface pairing
- **Söhne 500/700 + Söhne 400** (premium, pero pagado)
- **Inter Display 600 + Inter 400** (gratis, casi igual de bueno)
- **Tiempos Headline + Tiempos Text** (alternativa serif)

### Vocabulario decorativo
- ✅ Datos numéricos LARGES ("93%", "12mg", "30 días") en serif bold
- ✅ Líneas finas (1px) como dividers de sección
- ✅ Pictogramas técnicos lineales (no iconos llenos)
- ✅ Tablas comparativas como armas principales (ver Sección 14 — Comparison Table)
- ✅ Disclaimers científicos visibles ("clínicamente comprobado en estudio doble ciego, n=247")
- ✅ Badge de certificaciones (GMP, FDA-registered, vegano, etc.) en grid limpio

### Anti-patterns
- ❌ Comillas decorativas grandes (es para Mood 1)
- ❌ Italic serif emocional
- ❌ Rosado, blush, pastel
- ❌ Emojis (jamás)

---

## MOOD 3 — MAXIMALIST MAGAZINE

### Referencias
- **By Far** (byfar.com)
- **Heretic** (hereticparfums.com)
- **Hommegirls** (hommegirls.com)

### Paleta

```css
--cream-warm: #F8F1E8;
--off-black: #1A1715;
--burnt-sienna: #C2532E;
--mustard: #D4A24C;
--accent: [VIVID BRAND COLOR];
--shadow-warm: #E8DFD3;
```

### Typeface pairing
- **Editorial New 700 + Söhne 500** (premium)
- **Cormorant Garamond 700 + Inter 500** (gratis)
- Letterspacing exagerado en headlines: `letter-spacing: -1.5px` en serif grandes

### Vocabulario decorativo
- ✅ Layouts asimétricos — H1 a la izquierda, body a la derecha
- ✅ Numeración 01., 02., 03. de secciones (estilo revista)
- ✅ Tipografía como elemento gráfico (rotaciones sutiles -2deg, escalas grandes 80-120px)
- ✅ Reglas horizontales gruesas (3-4px) en colores cálidos
- ✅ Captions tipo print ("FIG. 1 — Imagen del producto")

### Anti-patterns
- ❌ Iconografía estandarizada
- ❌ Cards perfectamente cuadradas con border-radius idéntico
- ❌ Grids 100% simétricos

---

## MOOD 4 — SPORT BRUTALISM

### Referencias
- **Bandit Running** (banditrunning.com)
- **Tracksmith** — más editorial deportivo
- **Goorin Bros / Carhartt WIP** en categoría apparel

### Paleta

```css
--blackout: #0A0A0A;
--bone: #F4F1EC;
--neon-shock: #FF3D00;  /* o el accent de marca */
--steel: #6B7280;
--accent: [BRAND COLOR vivo];
```

### Typeface pairing
- **Helvetica Neue 900 + Inter Mono 400** — para datos
- **Druk Wide 800 + Söhne Mono 400**
- **Anton 800 + Inter Mono** (gratis)

### Vocabulario decorativo
- ✅ Tipografía CONDENSED EXTRA-BOLD para headlines
- ✅ Stats grandes (tiempos, números, métricas)
- ✅ Backgrounds negros + accent screaming
- ✅ Borders rectos sin radius (`border-radius: 0`)
- ✅ Sombras offset duras (`4px 4px 0 #000`)
- ✅ Pictogramas técnicos / running graphics

### Anti-patterns
- ❌ Serif clásicas
- ❌ Pasteles
- ❌ Cards redondeadas
- ❌ Cualquier "soft luxury"

---

## MOOD 5 — WARM MATERNAL

### Referencias
- **Frida Mom** (fridamom.com)
- **Lalo** (meetlalo.com)
- **Bobbie Baby**

### Paleta

```css
--cream-bébé: #FFF9F2;
--rose-dust: #E8C2BE;
--terracotta-soft: #D4886B;
--sage-warm: #A8B4A0;
--ink-brown: #3C2E2A;
--accent: [BRAND COLOR];
```

### Typeface pairing
- **Tiempos Text + Söhne Buch**
- **Lora 600 + Inter 400** (gratis)
- **Recoleta 600 + DM Sans 400** (gratis)

### Vocabulario decorativo
- ✅ Ilustraciones hand-drawn sutiles
- ✅ Bordes orgánicos / ligeramente irregulares (border-radius asimétrico)
- ✅ Texturas de papel suave
- ✅ Iconos custom soft (no Material Design)
- ✅ Mucho whitespace, tipografía respira
- ✅ Voz tierna ("estamos contigo en esto", no "compra ya")

### Anti-patterns
- ❌ Urgencia agresiva (countdowns brillando, "SOLO QUEDAN 3!")
- ❌ Colores neón
- ❌ Vocabulario hyper-direct

---

## MOOD 6 — TECH CONFIDENCE

### Referencias
- **Tula Skincare** (tula.com)
- **Topicals** (topicals.com)
- **Lumin Skin** (luminskin.com)

### Paleta

```css
--off-white: #F5F5F0;
--electric-mint: #5EEAD4;
--deep-purple: #4C1D95;
--graphite: #1F2937;
--accent: [vivid brand];
```

### Typeface pairing
- **PP Editorial New + Söhne Buch** (premium)
- **Migra 700 + Inter 400** (free editorial-tech)
- **General Sans 700 + General Sans 400** (gratis, all-in-one)

### Vocabulario decorativo
- ✅ Stickers / badges con personalidad ("ICED OUT", "NO BS")
- ✅ Gradientes sutiles en buttons y eyebrows
- ✅ Glassmorphism puntual (no en toda la página)
- ✅ Iconografía playful pero limpia
- ✅ Datos hiper-específicos ("0.5% retinal", "pH 5.5")

### Anti-patterns
- ❌ Tipografía serif clásica
- ❌ Beige/cream tradicional
- ❌ Layouts simétricos aburridos

---

## MOOD 7 — HERITAGE HISPANO

### Referencias
- **Mexa** (mexa.mx)
- **Tierra del Sol** (artesanal MX)
- **Pez Limón / Loose Leaves**

### Paleta

```css
--barro: #C2876A;
--cal: #F4ECDC;
--obsidiana: #2D2622;
--verde-nopal: #6B7F5E;
--accent: [BRAND COLOR];
```

### Typeface pairing
- **Domaine Display + Söhne**
- **Recoleta + Manrope** (gratis)
- **Lora + Karla** (gratis)

### Vocabulario decorativo
- ✅ Patrones geométricos mexicanos sutiles (chevron, talavera abstracta)
- ✅ Voz cálida y orgullosa ("hecho en [pueblo]", "receta de [región]")
- ✅ Storytelling de ingredientes nativos
- ✅ Tipografía con personalidad serif cálida
- ✅ Texturas de papel / tela

### Anti-patterns
- ❌ Caricaturas hispanic (sombreros, cactus emoji, etc.)
- ❌ Estética "Frida Kahlo" pop
- ❌ Spanglish forzado

---

## MOOD 8 — Y2K CHAOS BONITO

### Referencias
- **Glamnetic** (glamnetic.com)
- **Edas** (edasla.com)
- **Olive & June** (early Y2K vibes)

### Paleta

```css
--hyper-pink: #FF3DA8;
--lime-acid: #C7F465;
--purple-electric: #8B5CF6;
--silver-chrome: #C0C0C0;
--black-glossy: #0A0A0A;
```

### Typeface pairing
- **Migra Italic 800 + Inter 400**
- **PP Neue Bit + Inter Tight** (digital chunky)
- **Bagoss + GT Walsheim** (premium)

### Vocabulario decorativo
- ✅ Stickers, sparkles, asteriscos ✦ ⋆ ✧
- ✅ Tipografía italic chunky
- ✅ Gradientes holo / chrome
- ✅ Cards rotadas (-3deg, 2deg)
- ✅ Voz coloquial Gen Z ("literal", "real shit", "no cap")

### Anti-patterns
- ❌ Cualquier serif clásica
- ❌ Paletas tierra
- ❌ Voz formal/corporativa

---

## INSTRUCCIONES DE APLICACIÓN

### Al declarar el mood al usuario:
```
"Para [Producto] con audiencia [X] uso **MOOD [N] — [Nombre]**.
Referencia visual: [marca real].
Paleta: [3 colores clave].
Typeface: [pairing exacto].
Diferenciador vs competencia: [qué hago que no hacen ellos]."
```

### Al inicio de CADA sección Liquid:
```liquid
{% comment %}
  SECCIÓN: [Nombre]
  MOOD: [Mood N — Nombre]
  PALETA: [tokens del mood]
  TYPEFACE: [pairing]
{% endcomment %}
```

### NO HACER:
- Mezclar tokens de moods diferentes en el mismo sitio
- Cambiar typefaces entre secciones (debe ser CONSISTENTE)
- Usar el "Mood 1" por default si no analizaste la marca

---

## REFERENCIA RÁPIDA: ¿Qué mood elegir si la audiencia es...?

| Audiencia | Mood recomendado |
|-----------|------------------|
| Mujer profesional 28-45 (carrera, NSE M+) | Mood 1 Editorial Soft Luxury |
| Mujer/Hombre escéptico 35-55 ("ya probé todo") | Mood 2 Clinical Premium |
| Mujer 22-32 fashion / IG | Mood 3 Maximalist Magazine |
| Hombre fitness / runner | Mood 4 Sport Brutalism |
| Madre 26-40 / postparto | Mood 5 Warm Maternal |
| Hombre 20-32 (skincare, sleep tech, gummies) | Mood 6 Tech Confidence |
| Mercado MX/CO orgulloso de raíces | Mood 7 Heritage Hispano |
| Mujer 16-26 TikTok primary | Mood 8 Y2K Chaos Bonito |

Si la audiencia no encaja claramente en una de estas: **vuelve a Fase 1** y refina la audiencia hasta que encaje. No inventes un mood mixto.
