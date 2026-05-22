# FASE 4 — Sistema de Creativos para Meta Ads

## Objetivo
Diseñar el sistema completo de creativos de video y gráficos para Meta Ads, calibrado para la audiencia definida. Cubrir los 3 niveles del funnel: TOFU (conciencia), MOFU (consideración) y BOFU (conversión).

---

## PARTE 1 — FORMATOS DE VIDEO DISPONIBLES

Selecciona los 5 formatos más adecuados para el producto y audiencia. Justifica cada selección.

### Catálogo de Formatos

| Formato | Descripción | Mejor para | Duración ideal |
|---------|-------------|------------|----------------|
| **POV** | Cámara subjetiva, "tú eres el personaje" | Productos lifestyle, experienciales | 15-30s |
| **UGC Reseña** | Cliente real hablando a cámara | Productos de salud/bienestar, alta desconfianza | 30-60s |
| **Storytime** | Narrativa de problema → transformación | Productos con transformación emocional profunda | 45-90s |
| **Green Screen** | Personaje con fondo informativo | Educación de producto, claims con contexto visual | 15-45s |
| **B-rolls + Voz en off** | Imágenes lifestyle con narración IA | Productos estéticos, aspiracionales | 15-30s |
| **Talking Head Experto** | Médico/profesional explicando | Suplementos, skincare con claims clínicos | 30-60s |
| **Unboxing/Reveal** | Apertura de paquete + primera impresión | Productos con packaging atractivo | 20-40s |
| **Reacción/Comparación** | Comparar con alternativa o antes/después | Productos en categoría competida | 20-45s |
| **Day in my life** | Integración del producto en rutina diaria | Productos de uso diario | 45-90s |
| **Texto animado** | Sin persona, solo texto + imágenes IA | BOFU, retargeting | 10-20s |
| **Tutorial/Demo** | Paso a paso de cómo usar el producto | Productos complejos o multi-paso | 30-60s |
| **Testimonio entrevista** | Q&A estilo documental | Alta sofisticación de mercado | 45-90s |

---

## PARTE 2 — 10 IDEAS DE CONTENIDO TOFU (IA-ejecutable)

Para cada idea, entrega:

```
IDEA [N]: [Nombre del concepto]

FORMATO: [Tipo de video del catálogo]
HOOK (primeras 3 segundos): "[Texto o acción exacta de apertura]"
NARRATIVA: [Estructura en 3-5 puntos de qué pasa en el video]
HERRAMIENTA IA SUGERIDA: [HeyGen / ElevenLabs / Runway / CapCut / Pika / Kling]
INSTRUCCIONES DE PRODUCCIÓN:
  - Avatar/persona: [Descripción si aplica]
  - Voz: [Tono, ritmo, acento si aplica — para ElevenLabs]
  - B-rolls: [Qué imágenes/clips se necesitan — para Runway/Kling]
  - Subtítulos: [Estilo — grande, CapCut style, emoji intercalado]
ÁNGULO PSICOLÓGICO: [Qué mecanismo de persuasión activa — curiosidad, miedo, esperanza, etc.]
AUDIENCIA ESPECÍFICA: [A qué microsegmento dentro de tu audiencia principal]
```

### Distribución recomendada de las 10 ideas:

- 3 ideas de **curiosidad / problema** (sin mencionar el producto)
- 3 ideas de **transformación / solución** (presentando el producto)
- 2 ideas de **credibilidad / educación** (mecanismo del producto)
- 2 ideas de **social proof / relatable** (testimonios UGC-style)

---

## PARTE 3 — 5 PROMPTS NANO BANANA MOFU + BOFU (Estáticos)

### MOFU (Middle of Funnel) — 3 prompts
Objetivo: Consideración. La persona ya sabe que tiene el problema, ahora está evaluando.
Estilo: Informativo + aspiracional. Producto visible + beneficio clave.

```
PROMPT MOFU [N]:
"[Descripción detallada de la pieza gráfica].
Elementos: [Qué debe aparecer — producto, persona, claim, dato].
Estilo: [Estética coherente con el perfil de audiencia definido].
Copy en imagen (si aplica): [Texto corto que irá en la imagen — máx. 8 palabras].
Formato: 1:1 o 4:5 para feed Instagram/Facebook.
Mood: [Adjetivo emocional de la pieza].
Calidad: 8K, hiper-realista, fotografía comercial de alto valor."
```

### BOFU (Bottom of Funnel) — 2 prompts
Objetivo: Conversión directa. Urgencia + oferta visible.
Estilo: Directo, oferta prominente, CTA visual.

```
PROMPT BOFU [N]:
"[Descripción de la pieza de conversión].
Elementos: [Producto + precio/oferta + elemento de urgencia visual].
Fondo: [Color de la marca, fondo limpio para que destaque la oferta].
Copy en imagen: [Texto de oferta corto — ej. '3x2 solo hoy'].
Estilo: Bold, directo, copy visible y legible.
Formato: 1:1 para feed + versión 9:16 para stories.
Calidad: 8K, fotografía comercial."
```

---

## PARTE 4 — ESTRUCTURA DE CAMPAÑA META ADS RECOMENDADA

### Arquitectura de Campañas

```
CAMPAÑA 1 — TOFU (Awareness/Traffic)
├── Objetivo: Awareness o Traffic
├── Audiencia: Broad + intereses de nicho del producto
├── Creativos: Videos TOFU (ideas 1-10)
└── Presupuesto sugerido: 40-50% del budget total

CAMPAÑA 2 — MOFU (Engagement/Lead)
├── Objetivo: Engagement o Lead Generation
├── Audiencia: Retargeting de video views (25%, 50%, 75%)
├── Creativos: Piezas gráficas MOFU + videos de transformación
└── Presupuesto sugerido: 30-35% del budget total

CAMPAÑA 3 — BOFU (Conversion)
├── Objetivo: Conversions (Purchase)
├── Audiencia: Add to cart, page viewers, LC Lookalike
├── Creativos: Piezas BOFU + testimonios + oferta con urgencia
└── Presupuesto sugerido: 20-25% del budget total
```

### Copy para Ads — Fórmulas por nivel de funnel

**TOFU — Fórmula: Problema + Identificación**
```
[Emoción fuerte] + [Situación específica que vive la audiencia]
Sin mention del producto. Terminar con pregunta o CTA a contenido.

Ejemplo:
"Si te despiertas más cansada de lo que te dormiste... esto es para ti 👇"
```

**MOFU — Fórmula: Mecanismo + Prueba**
```
[Lo que descubriste] + [Por qué funciona diferente] + [Evidencia]
Mencionar el producto. Link a landing page.

Ejemplo:
"La razón por la que los suplementos hormonales no te habían funcionado (y qué hace diferente el Inositol 40:1) ↓"
```

**BOFU — Fórmula: Oferta + Urgencia + Garantía**
```
[Nombre + claim] + [Precio con descuento] + [Garantía] + [CTA directo]

Ejemplo:
"Inositol Pro ya ayudó a +3,000 mujeres con SOP a regular su ciclo. 
Hoy 30% OFF en el bundle de 2 meses + guía de alimentación hormonal de regalo.
Garantía de 30 días. Sin riesgo. 👇"
```

---

## GUÍA DE PRODUCCIÓN CON IA

### HeyGen
- Usar para: Talking head, UGC sintético, experto a cámara
- Instrucciones clave: Elegir avatar latinoamericano, voz en español neutro o del mercado objetivo, activar subtítulos automáticos
- Tip: Grabar en landscape y recortar a 9:16 para stories

### ElevenLabs
- Usar para: Voz en off de b-rolls, narración de storytime
- Instrucciones clave: Usar voz en español con acento del país objetivo (MX, CO), ritmo medio-rápido, emocional en los hooks
- Tip: Exportar MP3 y agregar en CapCut sobre los clips

### Runway / Kling / Pika
- Usar para: B-rolls de lifestyle, animaciones de producto, transiciones
- Instrucciones clave: Prompt en inglés para mejores resultados, especificar movimiento de cámara, duración 3-5 segundos por clip
- Tip: Generar 3-4 clips y elegir el mejor

### CapCut / DaVinci Resolve
- Usar para: Edición final, subtítulos, efectos, música
- Instrucciones clave: Subtítulos en color llamativo (amarillo o blanco con sombra), fuente bold, emojis integrados
- Tip: Usar plantillas de CapCut viral como base y adaptar

### Nano Banana
- Usar para: Todas las piezas gráficas estáticas de LP y Ads
- Instrucciones clave: Siempre especificar formato (1:1, 4:5, 9:16), calidad 8K, hiper-realista
- Tip: Ser muy específico en colores, props y mood para consistencia visual

---

## CHECKLIST PRE-LANZAMIENTO DE CREATIVOS

```
□ Hook probado — ¿Los primeros 3 segundos detienen el scroll?
□ Subtítulos visibles en mobile sin sonido
□ CTA claro en el video y en el copy del ad
□ Cumplimiento Meta — Sin claims absolutos de salud
□ Ratio correcto — 1:1 para feed, 9:16 para stories/reels
□ Miniatura del video es el frame más llamativo
□ Copy del ad < 125 palabras para no cortarse en mobile
□ URL de destino tracking pixel activado
□ Audiencias segmentadas correctamente por nivel de funnel
□ Presupuesto distribuido según estructura de campaña
```
