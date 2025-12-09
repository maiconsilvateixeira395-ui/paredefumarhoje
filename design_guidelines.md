# Design Guidelines: "Pare de Fumar Hoje" Sales Landing Page

## Design Approach
**Reference-Based + Custom**: High-converting sales page inspired by modern dark-themed landing pages (like Apple product launches, high-end SaaS products) with aggressive psychological persuasion elements.

## Core Visual Identity

### Color Palette
- **Primary Background**: Pure black (#000000)
- **Primary Accent**: Electric neon green (#00FF00) for CTAs, highlights, and interactive elements
- **Text Colors**: White (#FFFFFF) for headlines, light gray (#CCCCCC) for body text
- **Alert/Problem State**: Deep dark red with red neon border for negative comparison items
- **Success State**: Neon green borders and checkmarks for positive comparison items

### Typography
- **Headline Font**: Bold, modern sans-serif (Inter, Poppins, or similar)
- **Hero Title**: Extra large, white, multi-line format with neon green accent line
- **Section Titles**: Large, white, centered
- **Body Text**: Clean, readable, light gray
- **CTAs**: Bold, uppercase, white text on neon green

## Layout System
**Spacing**: Use Tailwind units of 4, 8, 12, 16, 20, 24, 32 for consistent vertical rhythm

## Page Structure

### Section 1: Hero (Full Viewport Height)
**Layout**: Two-column split (40/60 or 50/50)

**Left Column**:
- Small logo/slogan (top-left, neon green)
- Main headline (3 lines, large bold white text):
  - "CHEGA DE SE PRENDER."
  - "CONQUISTE SUA LIBERDADE."
  - Smaller neon green line: "O Método Que Já Ajudou [Number] Pessoas a Pararem de Fumar Para Sempre"
- Subtitle (white/light gray): Credibility statement with specific benefits and timeline
- Primary CTA button: Large, rounded corners, neon green gradient, text: "SIM! EU QUERO ME LIBERTAR AGORA"
- Trust badge below CTA (small, neon green): "Pagamento 100% Seguro. Acesso Imediato."

**Right Column**:
- High-quality hero image showing aspirational transformation (person breathing deeply, horizon, natural setting with subtle neon green glow effect)
- Image should have high contrast against black background

### Section 2: Comparison Grid (Problem vs. Solution)
**Layout**: Centered, full-width section with dark background

- Section title (centered, white): "Qual Caminho Você Vai Escolher?"
- Subtitle (centered, neon green): "A Diferença Entre Viver Preso ou Viver Plenamente"
- 3x2 grid (two columns):
  
**Left Column (Problem State)**:
- 3 dark cards with red neon borders
- Each card: Icon (sick lung/chains/burning money) + Title "VIDA PRESENTE" + Description + Red X symbol
- Cards emphasize: Health risk, addiction/anxiety, financial waste

**Right Column (Solution State)**:
- 3 cards with neon green borders
- Each card: Icon (healthy lung/meditation/savings) + Title "NOVA VIDA" + Description + Green checkmark
- Cards emphasize: Energy/vitality, peace/wellbeing, financial savings

- CTA button below grid (neon green): "QUERO ESSA LIBERDADE! MEU GUIA AGORA"

### Section 3: Pricing Cards
**Layout**: Two-column centered cards on dark background

- Section title (white): "Não Perca Mais Tempo. Sua Melhor Oferta Está Aqui!"
- Subtitle (neon green): "Escolha Sua Jornada Para Uma Vida Sem Cigarro"

**Left Card (Highlighted - Best Offer)**:
- Neon green banner on top: "MELHOR OFERTA"
- Dark background with subtle border
- Title, subtitle, itemized list (4 items including 2 bonuses) in neon green
- Crossed-out price in gray
- Large neon green price: "POR APENAS R$ 97,00"
- Installment text below
- Prominent neon green gradient CTA button
- Security text below

**Right Card (Basic Offer)**:
- Slightly lighter dark background, less prominent
- Same structure but fewer items (no bonuses)
- Lower price point
- Gray CTA button with neon green border (less prominent)

## Component Library

### Buttons
- **Primary CTA**: Rounded corners, neon green gradient background, white bold uppercase text, generous padding, subtle glow effect
- **Secondary CTA**: Dark gray background, neon green border, white text
- **Hover States**: Brightness increase, subtle scale transform

### Cards
- Dark backgrounds (near-black)
- Rounded corners (moderate radius)
- Border styles: Red neon for problems, green neon for solutions, subtle gray for pricing
- Internal padding: generous (p-8)

### Icons
Use Heroicons or Font Awesome for:
- Lung icons (healthy/unhealthy)
- Chain/freedom symbols
- Money/savings icons
- Checkmarks and X symbols

## Images
**Hero Image** (Required):
- High-quality lifestyle photography
- Subject: Person in aspirational pose (breathing deeply, confident expression)
- Setting: Natural environment (open sky, green landscape)
- Treatment: Professional color grading with subtle neon green accent glow
- Placement: Right side of hero section, 50-60% width
- Style: Photorealistic with high contrast against black background

## Animations
- Minimal, strategic use only
- Subtle CTA button pulse/glow on hover
- Smooth scroll reveals for sections (fade-up)
- No distracting scroll effects

## Special Effects
- Subtle neon glow on green elements
- High contrast throughout
- Premium, luxurious feel with clean lines
- Photorealistic or high-quality 3D illustration style for visuals