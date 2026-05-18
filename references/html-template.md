# Feynman HTML Template

For dashboard mode. Uses LeadGrow design system tokens.
Design system: `C:\Users\mitch\Everything_CC\design-system\`
Brand tokens: `design-system/src/config/brand.ts`
Font: Alexandria. Accent: `#EB8B4B`. Background: dark brown. Cards: cream.

If the target page already uses the design system (rendered via `bun render.ts`), use CSS variables directly.
If it's a standalone HTML block, use the inline styles below.

---

## Component Markup

```html
<div class="feynman-concept" style="
  font-family: 'Alexandria', 'Georgia', serif;
  background: #1a1008;
  border: 1px solid #3d2b10;
  border-radius: 12px;
  padding: 28px 32px;
  max-width: 680px;
  color: #f0e8d8;
">

  <!-- Header -->
  <div style="margin-bottom: 20px;">
    <span style="
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: #EB8B4B;
      font-weight: 600;
    ">Concept</span>
    <h3 style="
      margin: 4px 0 0;
      font-size: 22px;
      font-weight: 700;
      color: #f5ede0;
    ">{CONCEPT_NAME}</h3>
  </div>

  <!-- Surface: one-sentence definition -->
  <div style="margin-bottom: 20px;">
    <p style="
      font-size: 16px;
      line-height: 1.6;
      color: #e0d4c0;
      margin: 0;
      font-style: italic;
    ">{ONE_SENTENCE_DEFINITION}</p>
  </div>

  <!-- Mechanism -->
  <div style="
    background: #251808;
    border-left: 3px solid #EB8B4B;
    border-radius: 0 8px 8px 0;
    padding: 16px 20px;
    margin-bottom: 16px;
  ">
    <h4 style="
      margin: 0 0 8px;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: #EB8B4B;
    ">How it works</h4>
    <p style="margin: 0; font-size: 15px; line-height: 1.65; color: #d8ccb8;">{MECHANISM}</p>
  </div>

  <!-- Implication -->
  <div style="
    background: #251808;
    border-left: 3px solid #6b9e6b;
    border-radius: 0 8px 8px 0;
    padding: 16px 20px;
    margin-bottom: 16px;
  ">
    <h4 style="
      margin: 0 0 8px;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: #6b9e6b;
    ">Why it matters</h4>
    <p style="margin: 0; font-size: 15px; line-height: 1.65; color: #d8ccb8;">{IMPLICATION}</p>
  </div>

  <!-- Analogy callout -->
  <div style="
    display: flex;
    gap: 12px;
    align-items: flex-start;
    background: #1f1508;
    border: 1px dashed #4a3318;
    border-radius: 8px;
    padding: 14px 18px;
  ">
    <span style="font-size: 20px; line-height: 1;">💡</span>
    <div>
      <span style="
        font-size: 10px;
        text-transform: uppercase;
        letter-spacing: 0.1em;
        color: #8a7055;
        display: block;
        margin-bottom: 4px;
      ">Think of it like</span>
      <p style="margin: 0; font-size: 14px; line-height: 1.6; color: #c8bca8; font-style: italic;">{ANALOGY}</p>
    </div>
  </div>

</div>
```

---

## Depth Variants

### Novice audience
- Surface: plain language, no jargon
- Mechanism: use everyday verbs ("it tracks / it checks / it routes")
- Analogy: everyday object (stoplight, bank account, shopping cart)

### Practitioner audience
- Surface: include category label ("a type of X")
- Mechanism: include one technical term, define it inline
- Analogy: professional context (team workflow, project milestone, scorecard)

### Expert audience
- Surface: precise technical definition
- Mechanism: include tradeoffs or edge cases
- Analogy: adjacent system or architecture pattern — skip if obvious

---

## Multi-concept page

If embedding multiple concept explainers on one page, wrap in a grid:

```html
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 20px;">
  <!-- feynman-concept blocks here -->
</div>
```
