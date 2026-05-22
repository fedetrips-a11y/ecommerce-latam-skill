# E-Commerce LATAM Skill (v2)

Skill completo de Claude para desarrollo de producto e-commerce en LATAM con marketing de respuesta directa. Diseñado para Shopify + Meta Ads.

## Qué hace

Toma cualquier producto (foto, link, o descripción) y construye:

1. **Análisis de audiencias** con scoring de conversión
2. **Brand Identity Discovery** (archetype + audit + benchmark competitivo) — *Fase obligatoria*
3. **Oferta irresistible** (bundle, bonos, garantía, USP)
4. **Landing page Shopify completa** (20 secciones disponibles, Liquid copy-paste)
5. **Creativos para Meta Ads** (videos + estáticos + UGC)

## Lo nuevo en v2

- ✨ **6 fotos del above-the-fold con textos embebidos** (tipografía + posición + color + jerarquía explícitos en cada prompt)
- 🎨 **8 moods curados** con marcas de referencia reales (Aēsop, Ritual, Bandit Running, Glossier, Hims, Mexa, etc.) — reemplaza los 11 estilos genéricos
- 🔍 **Fase 1.5 Brand Discovery** obligatoria — previene outputs genéricos
- 📚 **Biblioteca de decoraciones** — eyebrows, comillas decorativas, checkmarks, dividers, badges, buttons (4 variantes por mood)
- 🧱 **10 secciones nuevas** inspiradas en LPs top 2026 (Nuflos, Hims, Ritual): countdown bar, trust badges, statistics, ingredients deep-dive, journey timeline, comparison table, 5 reasons cards, bundle pricing tiers, guarantee badge, newsletter

## Estructura

```
ecommerce-latam/
├── SKILL.md                              # Master del skill
└── references/
    ├── 01-audience-research.md           # Fase 1
    ├── 02-offer-development.md           # Fase 2
    ├── 03-landing-page-sections.md       # Fase 3 (20 secciones)
    ├── 04-ad-creative.md                 # Fase 4
    ├── 05-design-styles.md               # 8 moods curados
    ├── 06-brand-identity-discovery.md    # Fase 1.5 OBLIGATORIA
    └── 07-decoration-library.md          # Vocabulario decorativo
```

## Instalación

### Opción A — Skill local en proyecto Claude Code

```bash
cd tu-proyecto/
mkdir -p .claude/skills
cd .claude/skills
git clone https://github.com/TU-USUARIO/ecommerce-latam-skill ecommerce-latam
```

Reinicia Claude Code y el skill estará disponible.

### Opción B — Skill global

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/TU-USUARIO/ecommerce-latam-skill ecommerce-latam
```

### Opción C — Cowork plugin / Anthropic Skills Marketplace

Sube el contenido a `developer.anthropic.com → Skills` o publícalo como plugin.

## Uso

Una vez instalado, invócalo así en cualquier conversación:

```
/ecommerce-latam

Producto: [URL o descripción]
Mercado: México
Precio objetivo: [$]
```

Claude ejecutará las 4 fases en orden.

## Cuándo se activa automáticamente

El skill se invoca cuando mencionas palabras como:
- "landing page", "product page", "Shopify"
- "audiencia objetivo", "oferta", "bundle"
- "creativos", "Meta Ads", "UGC"
- "LATAM", "México", "Colombia"
- O cuando compartes una foto/link de producto

## Mercados soportados

- 🇲🇽 México (default)
- 🇨🇴 Colombia
- 🇬🇹 Guatemala
- 🇪🇸 España
- Cualquier mercado hispanohablante

## Licencia

MIT. Libre uso personal y comercial.

## Créditos

Sistema desarrollado por iteración sobre el skill original `anthropic-skills:ecommerce-latam` con mejoras de:
- Análisis de LPs top 2026 (Nuflos, Hims, Ritual, Aēsop, By Far, Glossier, Bandit, Mexa)
- Frameworks de Brand Archetypes (Mark & Pearson)
- Sistemas de diseño LATAM 2026
