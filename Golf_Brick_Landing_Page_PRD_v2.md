# PRD: Golf Brick Landing Page (v2)
## Vibe-Coding Prompt — Copy this entire document into Claude Code

---

## PROJECT OVERVIEW

Build a premium, high-converting direct-response landing page for the Golf Brick — a golf alignment and swing training aid. This is a long-form sales page modeled after the best direct-response patterns in the golf training aid space. The page drives to "Buy Now" links on Mercado Libre (LATAM) and Amazon (US/Global). The page must support Spanish and English with a language toggle.

## TARGET AUDIENCE

- Amateur golfers (15-30 handicap) in Latin America and the US
- Golfers who slice, come over the top, or struggle with consistency
- Age 30-65, willing to spend $100-200 on training aids
- They've seen ads on Golf Channel Latin America and clicked through
- LATAM golfers often have limited access to quality instruction and training aids — position this as "pro-level training, accessible to you"

## TECH STACK

- Single HTML file (HTML + CSS + JS, no frameworks)
- Tailwind CSS via CDN
- Vanilla JavaScript for language toggle and interactions
- No build tools, no npm — must work as a static file
- Host on Vercel or Netlify (free tier)

## DESIGN DIRECTION

- **Premium, luxury golf aesthetic** — dark greens (#1B5E20), blacks (#111), whites, gold accents (#C5A55A)
- **Mobile-first** (most traffic from Golf Channel ads will be phone users)
- **Core Web Vitals optimized** — lazy load images, minimal JS, no layout shift
- **Direct-response long-form sales page** — NOT a brochure site. This page tells a story, builds desire, handles objections, and closes the sale
- **Typography:** Clean sans-serif for body, bold serif or display font for headlines. High contrast. Generous whitespace.
- Study these references for tone: high-end golf brand sites (Titleist, TaylorMade) crossed with direct-response energy (long-form, benefit-driven, testimonial-heavy)

## CRITICAL PERSUASION PRINCIPLES TO FOLLOW

1. **One simple hook that a golfer gets instantly.** The Blue Brick uses "Don't hit the stick." Your page needs an equally simple, memorable concept that captures the product's core value in one phrase.
2. **Problem → Pain → Agitation → Solution arc.** Don't jump to features. First make the golfer FEEL the frustration of their current game, THEN introduce the fix.
3. **Specific numbers create believability.** Use exact angles, exact handicap drops, exact scores. "Shot 77 after years stuck at 83" beats "improved my game" every time.
4. **Testimonials do the heavy lifting.** Real names, specific results, specific courses/rounds. Testimonials should feel like stories, not blurbs.
5. **Price anchoring.** Show the full/retail price, then reveal "your price." Frame it against the cost of a single golf lesson ($75-150).
6. **Risk reversal.** Money-back guarantee removes the purchase barrier. Make it prominent and unconditional.
7. **Multiple CTAs throughout.** Don't make them scroll to the bottom. Place buy buttons after every major section.
8. **Scarcity/urgency.** Limited stock, introductory pricing, or "before we offer to the general public" framing.

---

## PAGE STRUCTURE (top to bottom)

### SECTION 0: STICKY HEADER
- Minimal: Logo left, language toggle right (🇺🇸 EN / 🇪🇸 ES)
- On scroll: becomes sticky with subtle shadow
- Optional: slim banner at very top "Free Shipping on Orders Over $X" / "Envío Gratis en Pedidos Mayores a $X"

### SECTION 1: HERO — THE HOOK
- Full-width hero with product in-use image (dark, cinematic, range or course setting)
- **Pre-headline** (small, above main headline):
  - EN: "The training aid that fixes your over-the-top swing in just one practice session..."
  - ES: "El accesorio de entrenamiento que corrige tu swing por encima en una sola sesión de práctica..."
- **Main headline** (large, bold, commanding):
  - EN: "Goodbye Slice. Hello Pure Ball Striking."
  - ES: "Adiós Slice. Hola al Golpe Puro."
- **Sub-headline** (1-2 sentences, benefit-packed):
  - EN: "This 11-in-1 training aid forces you onto the same downswing angle as the pros — for flush contact, consistent ball flight, and lower scores. No guesswork. No complicated swing thoughts."
  - ES: "Este accesorio de entrenamiento 11-en-1 te obliga a realizar el mismo ángulo de bajada que los profesionales — para un contacto sólido, vuelo de bola consistente y scores más bajos. Sin adivinanzas. Sin pensamientos complicados."
- **Primary CTA button:** Gold/green accent, large, prominent
  - EN: "Get Yours Now — Limited Stock"
  - ES: "Consigue el Tuyo — Stock Limitado"
- **Trust strip** below CTA: 3 inline badges
  - "60-Day Money-Back Guarantee" / "Garantía de 60 Días"
  - "Free Shipping" / "Envío Gratis"  
  - "Used by 250K+ Golfers" / "Usado por más de 250K Golfistas"

### SECTION 2: THE PROBLEM — FEEL THE PAIN
- **Section headline:**
  - EN: "A Steep, Over-the-Top Swing is Destroying Your Game"
  - ES: "Un Swing Empinado por Encima Está Destruyendo tu Juego"
- **Narrative copy** (conversational, empathetic tone — NOT bullet points):
  - Describe the frustration: You aim straight, the ball goes right. You try to fix it by swinging left, now it still slices but starts further left. You lose distance. You lose accuracy. Worst of all, you lose the JOY of playing.
  - Use second person ("you") throughout
  - EN example: "Most amateur golfers start by hitting the ball off to the right. They try to correct by coming over the top — swinging to the left so they don't slice as badly. Sadly, the ball usually still slices... it just moves left a little more first, AND you've lost a whole lot of speed. Worst of all, the inconsistent contact takes all the joy out of playing."
  - ES: Translate with same emotional weight, adapted for LATAM golf culture
- **Visual:** Animated GIF or illustration showing the over-the-top swing path vs. the correct shallow path
- **Transition line** (bold, standalone):
  - EN: "But if you can shallow the club... everything changes."
  - ES: "Pero si logras hacer shallow con el palo... todo cambia."

### SECTION 3: THE SOLUTION — INTRODUCE THE PRODUCT
- **Section headline:**
  - EN: "Meet the Golf Brick: The 11-in-1 Training Aid That Teaches Your Body Directly"
  - ES: "Conoce el Golf Brick: El Accesorio 11-en-1 Que Enseña a tu Cuerpo Directamente"
- **Key concept explanation:** Constraints-led learning. Don't explain with jargon — show it simply:
  - EN: "Instead of listening to instructions and trying to translate them into body movements... the Brick teaches your body DIRECTLY what to do. Place the stick. Swing. If you hit the stick, you're too steep. If you don't — congratulations, you've got a pro-quality downswing. It's that simple."
  - ES: Adapt with same clarity
- **Large product image** — the Brick with sticks inserted, on a mat/range
- **Specific numbers that build credibility:**
  - "All pros swing at or just under a 60° plane coming down with a 6-iron"
  - "A driver requires a 45° plane"
  - "The Golf Brick has specific slots calibrated to each club type"

### SECTION 4: HOW IT WORKS — 3 SIMPLE STEPS
- Clean visual layout: 3 columns on desktop, stacked on mobile
- **Step 1:** "Choose the slot for your club" — image of the brick showing labeled slots
  - EN: "11 precision slots for every club in your bag — from sand wedge to driver"
  - ES: "11 ranuras de precisión para cada palo — desde sand wedge hasta driver"
- **Step 2:** "Insert the alignment stick" — detail image
  - EN: "The stick becomes your constraint — your instant swing coach"
  - ES: "La varilla se convierte en tu restricción — tu coach de swing instantáneo"
- **Step 3:** "Swing — and don't hit the stick!" — action image
  - EN: "If you clear it, you're swinging like a pro. If you hit it, adjust and try again. Results in ONE swing."
  - ES: "Si la pasas sin tocarla, estás haciendo un swing de profesional. Si la tocas, ajusta e intenta de nuevo. Resultados en UN solo swing."
- **CTA button** after this section (same style as hero)

### SECTION 5: THE 11-IN-1 FEATURE SHOWCASE
- **Section headline:**
  - EN: "One Tool. Eleven Ways to Transform Your Game."
  - ES: "Una Herramienta. Once Formas de Transformar tu Juego."
- **Grid layout** (2 columns desktop, 1 column mobile): Each feature gets an icon + name + one-line description:
  1. Shallowing — Wedge (groove the perfect wedge plane)
  2. Shallowing — Iron (6-iron angle like the pros)
  3. Shallowing — Driver (45° for maximum distance)
  4. Inside Swing Path (stop coming over the top)
  5. Wedge Launch Angle (dial in your short game)
  6. Forward Shaft Lean (compress the ball like a pro)
  7. Square Divots (consistent turf interaction)
  8. Angle of Attack (downward strike with irons)
  9. Alignment — Feet (perfect setup every time)
  10. Alignment — Clubface (aim where you want to go)
  11. Putting Path (build a square, repeatable stroke)
- **Closing line:**
  - EN: "If that's all it did, we'd be proud. But when you throw in all 11 features... there's nothing else like it."
  - ES: "Si eso fuera todo, estaríamos orgullosos. Pero cuando sumas las 11 funciones... no hay nada como esto."

### SECTION 6: SOCIAL PROOF — TESTIMONIALS
- **Section headline:**
  - EN: "Don't Take Our Word For It — Hear From Golfers Like You"
  - ES: "No Nos Creas a Nosotros — Escucha a Golfistas Como Tú"
- **4-5 testimonial cards** in a carousel (mobile) or grid (desktop)
- Each card has: Quote icon, testimonial text, name, handicap change or specific result, star rating
- **Use testimonials that tell mini-stories with specific details:**
  - Mention specific scores, courses, handicap drops
  - Example structure: "I was stuck at [X]. After one session with the Brick, I [specific result]. I can't recommend it enough."
- Write ORIGINAL testimonial content for both languages that follows this pattern. Do NOT copy anyone else's testimonials.
- **After testimonials:** "Join 250,000+ golfers who've improved with constraints-led training"

### SECTION 7: THE INSTRUCTOR / CREDIBILITY SECTION
- **Section headline:**
  - EN: "Designed With Pro-Level Precision"
  - ES: "Diseñado con Precisión de Nivel Profesional"
- Brief copy about the product's design heritage: based on biomechanics research, studying pro swing data, calibrated to exact angles
- Credibility badges: "Based on analysis of 1M+ pro swing data points" / years of development / tested by X golfers
- **Keep this section SHORT** — 3-4 lines max. The product should sell itself.

### SECTION 8: WHAT'S INCLUDED
- **Visual layout:** Product box contents spread out, clean product photography style
- List of what ships:
  - The Golf Brick (weighted base with 11 precision slots)
  - 2 collapsible alignment sticks
  - QR code for free companion drill video series
  - Quick start guide
- **Bonus framing:**
  - EN: "BONUS: Free Companion Video Series — drill walkthroughs for all 11 features"
  - ES: "BONUS: Serie de Videos Complementarios Gratis — instrucciones de ejercicios para las 11 funciones"

### SECTION 9: PRICE & PRIMARY PURCHASE SECTION
- **This is the main conversion zone — design it to stand out visually**
- Dark background section with gold/green accents
- **Price anchoring:**
  - Show crossed-out "retail" price
  - Show "YOUR PRICE" in large, bold text
  - Frame it: "Less than the cost of a single golf lesson" / "Menos que el costo de una sola clase de golf"
- **Two CTA buttons side by side:**
  - 🛒 "Buy on Mercado Libre" (green button — for LATAM)
  - 🛒 "Buy on Amazon" (gold button — for US/Global)
  - Each links to respective product listing
  - Append UTM params from the original ad click
- **Country detection hint:** Use `navigator.language` to auto-highlight the most relevant button (es-* → Mercado Libre first, en-* → Amazon first). Show both regardless.
- **Trust badges row:** 60-day guarantee seal, secure payment icon, shipping icon
- **Guarantee text:**
  - EN: "Try it for 60 days. If you're not thrilled with the results, send it back for a full refund. No questions asked. It either transforms your swing — or it's free."
  - ES: "Pruébalo por 60 días. Si no estás encantado con los resultados, devuélvelo para un reembolso completo. Sin preguntas. O transforma tu swing — o es gratis."

### SECTION 10: FAQ ACCORDION
- Clean expand/collapse behavior (vanilla JS)
- **Questions (both languages):**
  1. "How long before I see results?" / "¿Cuánto tiempo para ver resultados?"
     - Answer: "One swing. You'll know immediately if you're shallowing correctly. One practice session to start building muscle memory."
  2. "Does it work with any alignment sticks?" / "¿Funciona con cualquier varilla de alineación?"
     - Answer: "Yes. Two collapsible sticks are included, but it's compatible with any standard alignment sticks."
  3. "Can I use it indoors?" / "¿Puedo usarlo en interiores?"
     - Answer: "Absolutely. Practice in your backyard, garage, or living room — no balls required for most drills."
  4. "What skill level is it for?" / "¿Para qué nivel de juego es?"
     - Answer: "Every level. From beginners learning the fundamentals to single-digit handicappers fine-tuning their path."
  5. "How heavy is it? Can I bring it to the range?" / "¿Cuánto pesa? ¿Puedo llevarlo al campo de práctica?"
     - Answer: "The weighted base keeps it stable during use. It fits in your bag or trunk — designed for range and home use."
  6. "Do you ship to my country?" / "¿Hacen envíos a mi país?"
     - Answer: "We ship throughout Latin America via Mercado Libre and worldwide via Amazon. Select your region at checkout."

### SECTION 11: FINAL CTA — LAST CHANCE
- **Urgency framing:**
  - EN: "Limited introductory stock available. Don't wait — prices will increase when the next batch arrives."
  - ES: "Stock introductorio limitado. No esperes — los precios aumentarán cuando llegue el siguiente lote."
- Repeat both buy buttons (Mercado Libre + Amazon)
- Repeat guarantee badge

### SECTION 12: FOOTER
- Minimal and clean
- Logo, social links (Instagram, YouTube if applicable), contact email
- "Official distributor for Latin America" badge if applicable
- Copyright, privacy policy link
- Small print: "This site is not affiliated with [any specific brand]. [Your company name] is an authorized distributor."

---

## LANGUAGE TOGGLE IMPLEMENTATION

```javascript
// All translatable text uses data attributes:
// <span data-en="Buy Now" data-es="Comprar Ahora">Buy Now</span>
//
// Toggle function switches ALL elements simultaneously
// Persist preference in URL param (?lang=es) for ad deep-linking
// Default behavior:
//   1. Check URL param (?lang=es or ?lang=en)
//   2. If no param, check navigator.language
//   3. If starts with "es", default to Spanish
//   4. Otherwise default to English
//
// Toggle button in header updates URL param without page reload
// Store preference in a JS variable (NO localStorage — not supported in artifacts)
```

## PERFORMANCE REQUIREMENTS

- Lighthouse score: 90+ on all four metrics
- LCP under 2.5 seconds
- CLS: 0 (set explicit width/height on ALL images)
- All images: WebP format with jpg fallback, lazy loaded below the fold
- Hero image: eager loaded (not lazy) for fast LCP
- Tailwind via CDN (no purging needed for single page)
- Total page weight: under 1MB
- Fonts: Use system font stack or a single Google Font (max 2 weights)
- No render-blocking resources

## IMAGE ASSET CHECKLIST

Create all images with Nano Banana / fal.ai at these specs. Use this naming convention
so find-and-replace is easy:

| Filename | Description | Dimensions | Loading |
|----------|------------|------------|---------|
| hero-brick-action.webp | Brick in use on driving range, cinematic lighting | 1200x800 | eager |
| problem-over-top-swing.webp | Illustration/diagram of over-the-top swing path | 800x600 | lazy |
| solution-shallow-swing.webp | Illustration/diagram of correct shallow path | 800x600 | lazy |
| product-front.webp | Product straight-on, clean white/dark background | 800x800 | lazy |
| product-angles.webp | Product from multiple angles or with sticks inserted | 1000x600 | lazy |
| step1-choose-slot.webp | Close-up of brick showing labeled slots | 600x400 | lazy |
| step2-insert-stick.webp | Hand inserting alignment stick into brick | 600x400 | lazy |
| step3-swing.webp | Golfer mid-swing with brick and stick visible | 600x400 | lazy |
| feature-icon-shallow.svg | Icon for shallowing feature | 64x64 | inline |
| feature-icon-path.svg | Icon for swing path feature | 64x64 | inline |
| feature-icon-alignment.svg | Icon for alignment feature | 64x64 | inline |
| feature-icon-putting.svg | Icon for putting feature | 64x64 | inline |
| feature-icon-wedge.svg | Icon for wedge/launch feature | 64x64 | inline |
| feature-icon-divot.svg | Icon for divot/attack angle feature | 64x64 | inline |
| whats-included.webp | Product unboxed: brick + sticks + guide laid out | 1000x600 | lazy |
| guarantee-badge.svg | 60-day money-back guarantee seal | 200x200 | lazy |
| testimonial-stars.svg | 5-star rating graphic | 120x24 | inline |
| logo.svg | Your brand logo | 200x60 | eager |

Place all assets in an `/assets/` folder. For initial build, use placeholder
divs with correct aspect ratios and background colors so layout is stable
before real images are added:

```html
<!-- Placeholder pattern until real assets are ready -->
<div class="bg-green-900/20 flex items-center justify-center text-green-700/50 text-sm"
     style="aspect-ratio: 3/2; width: 100%;">
  hero-brick-action.webp (1200x800)
</div>
```

## TRACKING & ANALYTICS

```html
<!-- GA4 placeholder — add your measurement ID -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>

<!-- UTM preservation: When user clicks Buy Now, append original UTM params -->
<!-- Read UTMs from window.location.search on page load, store in variable -->
<!-- Append to Mercado Libre / Amazon URLs on click -->

<!-- Click tracking on all CTA buttons -->
<!-- gtag('event', 'click', { event_category: 'CTA', event_label: 'hero_buy_now' }); -->
```

## DELIVERABLES

1. Single `index.html` file with all CSS/JS inline or via CDN
2. The image asset checklist above as a separate markdown file for reference
3. A `README.md` with:
   - Deployment instructions for Vercel (drag and drop)
   - How to update Mercado Libre / Amazon URLs
   - How to swap placeholder images for real assets
   - How to add GA4 tracking ID

## WHAT TO AVOID

- No cookie banners or popups (keep it clean)
- No heavy animations or parallax (performance killer on mobile)
- No generic stock photo aesthetic — this should feel premium and golf-specific
- No "lorem ipsum" — write real, compelling copy in both languages
- No over-engineering — single static HTML file, that's it
- No copying of any competitor's testimonials or proprietary copy
- No mention of specific competitor brand names on the page itself
- No localStorage or sessionStorage (not supported in all environments)
