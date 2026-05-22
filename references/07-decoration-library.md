# BIBLIOTECA DE DECORACIONES

> Componentes de detalle que hacen que una página se vea **diseñada** en vez de **plantilla genérica**.
> Cada decoración aquí es copy-paste, con variantes por mood. Úsalas en las secciones de `03-landing-page-sections.md`.

---

## 1. EYEBROW LABELS (etiqueta sobre H2)

Las eyebrows son lo que separa una LP profesional de una genérica. Van ANTES de cada `<h2>` para dar contexto y jerarquía visual.

### Variante A — Editorial (Moods 1, 5, 7)
```liquid
<span style="display:block; text-align:center; font-family:'Inter',system-ui,sans-serif; font-size:11.5px; font-weight:700; text-transform:uppercase; letter-spacing:2.2px; color:var(--accent); margin-bottom:10px;">[Texto eyebrow]</span>
```

### Variante B — Clinical (Mood 2)
```liquid
<span style="display:inline-flex; align-items:center; gap:8px; font-family:'Inter Mono',monospace; font-size:11px; font-weight:600; text-transform:uppercase; letter-spacing:1.5px; color:var(--ink-soft); margin-bottom:14px;">
  <span style="width:24px; height:1px; background:var(--accent);"></span>
  [Texto eyebrow]
  <span style="width:24px; height:1px; background:var(--accent);"></span>
</span>
```

### Variante C — Editorial Magazine (Mood 3)
```liquid
<span style="display:block; font-family:'Editorial New',serif; font-style:italic; font-size:14px; color:var(--accent); margin-bottom:8px; letter-spacing:0.5px;">— [Texto eyebrow]</span>
```

### Variante D — Brutalism (Mood 4)
```liquid
<span style="display:inline-block; background:var(--accent); color:#fff; padding:6px 12px; font-family:'Helvetica Neue',sans-serif; font-size:11px; font-weight:900; text-transform:uppercase; letter-spacing:2px; margin-bottom:14px;">[Texto eyebrow]</span>
```

---

## 2. COMILLAS DECORATIVAS (para blockquotes / hooks emocionales)

### Variante A — Serif clásica grande (Mood 1)
```liquid
<blockquote style="position:relative; padding:22px 22px 22px 56px; background:var(--blush-soft); border-left:4px solid var(--accent); border-radius:14px;">
  <span style="position:absolute; left:14px; top:8px; font-family:'Playfair Display',Georgia,serif; font-size:56px; line-height:1; color:var(--accent); font-weight:700;">"</span>
  <p style="font-family:'Playfair Display',serif; font-style:italic; font-size:16px; line-height:1.55; color:var(--ink); margin:0;">[Texto del quote aquí]</p>
</blockquote>
```

### Variante B — Asimétrica con sombra (Mood 3, 6)
```liquid
<blockquote style="position:relative; padding:28px 24px; background:var(--card-bg); transform:rotate(-1deg); box-shadow:6px 6px 0 var(--accent);">
  <span style="font-family:'Editorial New',serif; font-size:64px; line-height:0.5; color:var(--accent); font-style:italic;">"</span>
  <p style="font-family:serif; font-size:18px; line-height:1.5; margin:0;">[Texto]</p>
</blockquote>
```

### Variante C — Stamp tipográfico (Mood 4)
```liquid
<blockquote style="border:3px solid #000; padding:24px; background:#fff; transform:rotate(0deg);">
  <p style="font-family:'Helvetica Neue Condensed',sans-serif; font-weight:900; font-size:24px; text-transform:uppercase; margin:0; line-height:1.1;">"[Texto en caps stamp]"</p>
  <span style="display:block; margin-top:8px; font-size:11px; font-weight:600; text-transform:uppercase;">— [Autor]</span>
</blockquote>
```

---

## 3. CHECKMARKS / BULLETS (lista de beneficios)

### Variante A — Círculo relleno (Mood 1, 5)
```liquid
<ul style="list-style:none; padding:0; display:flex; flex-direction:column; gap:12px;">
  <li style="display:flex; align-items:flex-start; gap:12px; font-size:15px; line-height:1.4; color:var(--ink); font-weight:500;">
    <span style="flex-shrink:0; width:24px; height:24px; border-radius:50%; background:var(--accent); color:#fff; display:flex; align-items:center; justify-content:center; font-size:13px; font-weight:900; margin-top:1px;">✓</span>
    <span>[Beneficio]</span>
  </li>
</ul>
```

### Variante B — Outline circle (Mood 2)
```liquid
<ul style="list-style:none; padding:0; display:flex; flex-direction:column; gap:14px;">
  <li style="display:flex; align-items:flex-start; gap:14px; font-size:15px; line-height:1.5;">
    <span style="flex-shrink:0; width:22px; height:22px; border-radius:50%; border:2px solid var(--accent); color:var(--accent); display:flex; align-items:center; justify-content:center; font-size:11px; font-weight:800; margin-top:2px;">✓</span>
    <span>[Beneficio]</span>
  </li>
</ul>
```

### Variante C — Asterisk magazine (Mood 3)
```liquid
<ul style="list-style:none; padding:0; display:flex; flex-direction:column; gap:14px;">
  <li style="display:flex; align-items:flex-start; gap:12px; font-family:serif; font-size:17px; line-height:1.4;">
    <span style="flex-shrink:0; color:var(--accent); font-size:24px; line-height:1; margin-top:-2px;">✦</span>
    <span>[Beneficio]</span>
  </li>
</ul>
```

### Variante D — Stamp manuscrito (Mood 7)
```liquid
<ul style="list-style:none; padding:0; display:flex; flex-direction:column; gap:14px;">
  <li style="display:flex; align-items:flex-start; gap:14px; font-size:15px; line-height:1.5;">
    <span style="flex-shrink:0; color:var(--accent); font-size:20px; line-height:1; margin-top:-2px;">✱</span>
    <span>[Beneficio]</span>
  </li>
</ul>
```

---

## 4. SECTION DIVIDERS

Para separar visualmente secciones SIN usar el clásico `<hr>` aburrido.

### Variante A — Línea con dot central (Mood 1, 2)
```liquid
<div style="display:flex; align-items:center; justify-content:center; gap:14px; margin:32px 0;">
  <span style="flex:1; max-width:80px; height:1px; background:var(--border);"></span>
  <span style="width:6px; height:6px; border-radius:50%; background:var(--accent);"></span>
  <span style="flex:1; max-width:80px; height:1px; background:var(--border);"></span>
</div>
```

### Variante B — Triple asterisk (Mood 3, 5)
```liquid
<div style="text-align:center; margin:36px 0; font-family:serif; font-size:18px; color:var(--accent); letter-spacing:8px;">✦ ✦ ✦</div>
```

### Variante C — Línea wavy (Mood 5)
```liquid
<div style="margin:32px auto; width:120px; height:8px;">
  <svg viewBox="0 0 120 8" xmlns="http://www.w3.org/2000/svg">
    <path d="M0 4 Q15 0, 30 4 T60 4 T90 4 T120 4" fill="none" stroke="var(--accent)" stroke-width="1.5"/>
  </svg>
</div>
```

### Variante D — Slash brutalism (Mood 4)
```liquid
<div style="margin:32px 0; padding:8px 0; background:var(--accent); height:4px;"></div>
```

---

## 5. STATS BIG (números grandes para "Statistics Section")

### Variante A — Serif premium (Mood 1, 2)
```liquid
<div style="text-align:center;">
  <div style="font-family:'Fraunces',serif; font-size:64px; font-weight:800; color:var(--accent); line-height:1; letter-spacing:-2px;">93%</div>
  <p style="font-family:'Inter',sans-serif; font-size:13px; color:var(--ink-soft); margin-top:8px; line-height:1.4; max-width:200px; margin-left:auto; margin-right:auto;">[Descripción del stat]</p>
</div>
```

### Variante B — Condensed brutal (Mood 4)
```liquid
<div style="text-align:left;">
  <div style="font-family:'Anton',sans-serif; font-size:96px; font-weight:900; color:var(--accent); line-height:0.9; letter-spacing:-3px;">12kg</div>
  <p style="font-family:'Inter Mono',monospace; font-size:11px; text-transform:uppercase; letter-spacing:1.5px; color:var(--ink-soft); margin-top:6px;">[STAT LABEL]</p>
</div>
```

---

## 6. NUMERAL DECORATIVO (numerar secciones tipo revista)

### Variante A — Editorial (Mood 3)
```liquid
<span style="display:block; font-family:'Editorial New',serif; font-size:13px; font-weight:600; color:var(--accent); letter-spacing:3px; margin-bottom:8px;">01 / 06</span>
```

### Variante B — Big numeral apartado (Mood 1, 5)
```liquid
<div style="display:flex; gap:24px; align-items:flex-start;">
  <span style="font-family:'Fraunces',serif; font-size:96px; font-weight:800; color:var(--accent); line-height:0.8; letter-spacing:-4px; flex-shrink:0;">01</span>
  <div>
    <h3 style="font-family:serif; font-size:20px; margin:0 0 8px;">[Título]</h3>
    <p style="font-size:14px; color:var(--ink-soft); margin:0;">[Descripción]</p>
  </div>
</div>
```

---

## 7. BADGES / PILL TAGS

### Variante A — Pill cream (Mood 1)
```liquid
<span style="display:inline-flex; align-items:center; gap:6px; background:var(--blush-soft); color:var(--ink); padding:6px 14px; border-radius:100px; font-family:'Inter',sans-serif; font-size:12px; font-weight:600;">
  <span style="color:var(--accent);">★★★★★</span>
  4.8 · +312 clientas
</span>
```

### Variante B — Credential badge (Mood 2)
```liquid
<span style="display:inline-flex; align-items:center; gap:6px; background:#F0F9F4; color:#15803d; padding:5px 12px; border-radius:6px; font-family:'Inter',sans-serif; font-size:11px; font-weight:700; text-transform:uppercase; letter-spacing:0.8px;">
  <span style="font-size:13px;">✓</span>
  GMP Certificado
</span>
```

### Variante C — Sticker tilted (Mood 6, 8)
```liquid
<span style="display:inline-block; background:var(--accent); color:#fff; padding:8px 14px; border-radius:6px; font-family:sans-serif; font-size:12px; font-weight:800; transform:rotate(-3deg); box-shadow:3px 3px 0 var(--ink);">¡SOLD OUT!</span>
```

---

## 8. CARD STYLES

### Variante A — Soft elevated (Mood 1, 5)
```css
.card {
  background: var(--card-bg);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.06);
  transition: transform .25s, box-shadow .25s;
}
.card:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,0,0,0.10); }
```

### Variante B — Clinical clean (Mood 2)
```css
.card {
  background: #fff;
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 24px;
}
```

### Variante C — Magazine asymmetric (Mood 3)
```css
.card {
  background: var(--card-bg);
  border-radius: 24px 8px 24px 8px;
  padding: 28px;
  box-shadow: 6px 6px 0 var(--accent-tint);
}
```

### Variante D — Brutal sharp (Mood 4)
```css
.card {
  background: #fff;
  border: 3px solid #000;
  border-radius: 0;
  padding: 20px;
  box-shadow: 4px 4px 0 #000;
}
```

---

## 9. BUTTON STYLES

### Variante A — Soft luxury CTA (Mood 1)
```liquid
<a href="#" style="display:block; width:100%; padding:18px; background:var(--accent); color:#fff; text-align:center; text-decoration:none; border-radius:14px; font-family:'Inter',sans-serif; font-size:16px; font-weight:800; letter-spacing:0.3px; box-shadow:0 6px 22px rgba(225,29,72,0.32); transition:transform .15s, box-shadow .15s;">
  [Texto del CTA]
</a>
```

### Variante B — Clinical pill (Mood 2)
```liquid
<a href="#" style="display:inline-block; padding:14px 32px; background:var(--accent); color:#fff; border-radius:100px; font-family:'Inter',sans-serif; font-size:14px; font-weight:600; text-decoration:none;">[CTA]</a>
```

### Variante C — Brutalism (Mood 4)
```liquid
<a href="#" style="display:inline-block; padding:18px 32px; background:var(--accent); color:#fff; border:3px solid #000; border-radius:0; font-family:'Helvetica Neue',sans-serif; font-size:16px; font-weight:900; text-decoration:none; text-transform:uppercase; letter-spacing:1px; box-shadow:6px 6px 0 #000;">[CTA →]</a>
```

---

## 10. TEXTURE OVERLAYS (sutil texture en backgrounds)

### Grain (todas las moods premium)
```css
.section::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)' opacity='0.4'/%3E%3C/svg%3E");
  opacity: 0.03;
  pointer-events: none;
  mix-blend-mode: multiply;
}
```

### Paper texture (Mood 7)
```css
.section {
  background-image: linear-gradient(var(--cream), var(--cream)), url('paper-texture.jpg');
  background-blend-mode: multiply;
  background-size: cover;
}
```

---

## CHECKLIST DE USO

Al construir cada sección, asegúrate de incluir AL MENOS:

```
□ 1 eyebrow label sobre el H2 (de las variantes A/B/C/D según mood)
□ 1 decoración consistente con el mood elegido (comilla, asterisk, etc.)
□ Checkmarks/bullets del estilo del mood (no genéricos)
□ Cards del estilo del mood
□ Botón CTA del estilo del mood
□ Section divider entre cada bloque grande
```

**NO uses una decoración que no esté en este archivo.** Si necesitas algo nuevo, propón una nueva variante y agrégala aquí primero.
