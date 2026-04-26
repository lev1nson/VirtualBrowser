# Flocktory — Design Reference

> Source: https://www.flocktory.com/ (homepage), captured 2026-04-26.
> Russian-language B2B/B2C marketing platform: gift showcase, lead generation,
> personalisation. The homepage doubles as a consumer-facing showcase of the
> "gift wall" that end-users see after a purchase on partner sites.

The site is bot-protected (Cloudflare/Yandex captcha), so this reference was
assembled from a reader-mode fetch plus the original CDN images on
`flocktory-site-uploads.storage.yandexcloud.net`.

---

## 1. Brand identity

- **Tone:** modern, friendly, slightly playful but business-credible.
- **Visual signature:** glossy 3D objects (translucent green glass, matte
  black, frosted velvet, brushed metal) floating over near-white backgrounds
  with a subtle dotted grid.
- **Mood:** "premium tech meets a gift box" — bright accent colour does the
  emotional lift, dark navy + white keeps it serious.

## 2. Colour palette

Approximate values reverse-engineered from the captured imagery:

| Role               | Hex         | Notes                                           |
| ------------------ | ----------- | ----------------------------------------------- |
| Accent / primary   | `#A4F300`   | Lime / electric green. Buttons, highlights, 3D glass material. |
| Accent secondary   | `#6E5BFF`   | Violet / indigo. CTAs, illustrations, cards.    |
| Surface dark       | `#1A1B26`   | Near-black navy. Dark sections, footer, dark cards. |
| Surface light      | `#F6F7F9`  | Page background.                                |
| Surface white      | `#FFFFFF`   | Cards, content blocks.                          |
| Text primary       | `#1A1B26`   | Headings.                                       |
| Text secondary     | `#5A5C66`   | Body / muted captions.                          |
| Divider / dots     | `#D9DCE2`   | Used for the dotted background grid.            |

Usage rule observed on the site: only **one** accent colour per section. Lime
green is dominant in hero / CTAs; violet supports illustrations and category
tiles; black sections are reserved for trust/stat blocks and the footer.

## 3. Typography

- Russian/Cyrillic-friendly geometric sans-serif (visually close to **Inter**,
  **Manrope** or a custom variant in that family).
- Heading weight: 700 (bold), tight tracking.
- Body weight: 400 / 500.
- Heading sizes step roughly: 56–72px (hero), 40–48px (section), 24–28px
  (sub-section), 16–18px (body), 14px (captions / tags).
- Line-height ~1.15 on display, ~1.4 on body.

## 4. Layout & grid

- Centered content column, **max-width ~1200–1280px**.
- Generous vertical rhythm — sections separated by 80–120px of whitespace.
- Subtle **dotted background pattern** (≈2px dots, ≈24px spacing) used in
  hero and on dark blocks for texture.
- Cards have rounded corners (`border-radius` ~16–24px) and very soft shadows
  (`0 8px 24px rgba(0,0,0,0.06)`).
- 8-up category grid arranged 4×2 on desktop, 2×4 on tablet, 1×8 on mobile.

## 5. Page structure (homepage, in order)

1. **Header** — logo left, nav center, "Войти" / cabinet button right.
2. **Hero — "Та самая витрина подарков"**
   "Сделано Flocktory с любовью." Lime gift + violet pillow + cursor mock-up
   of the offer cards (`assets/01-hero-cards.webp`).
3. **Category showcase — "Эти подарки можно получать каждый день"**
   8 categories, each a card with a 3D illustration + headline + paragraph:
   - Банки (`02-category-banks.webp`)
   - Образование (`03-category-education.webp`)
   - Красота (`04-category-beauty.webp`)
   - Фитнес (`05-category-fitness.webp`)
   - Медицина (`06-category-medicine.webp`)
   - Онлайн-сервисы (`07-category-online.webp`)
   - Одежда и обувь (`08-category-clothing.webp`)
   - Другое
4. **Trust strip** — large numbers, "это мы называем доверием".
5. **Support card** — "Нам важно, чтобы был доволен каждый" + contact CTA;
   uses a 3D pillow + bubble illustration.
6. **User reviews** — testimonial cards with avatar circles, name, source
   ("Отзыв с площадки Отзовик"), and quoted body.
7. **Cases & blog carousel** — horizontally scrolling cards with thumbnail +
   title (e.g. "Кейс Video-Shoper: +10,7%…", "Что такое NPS?", "CAC в
   маркетинге", "Прибыль выше, а расходы ниже…").
8. **Careers — "Карьера во Flocktory"** — collage of team photos + skill
   tag-cloud listing open vacancies (Product Manager Triggers, Senior Data
   Engineer, CISO, …).
9. **Footer** — dark navy, tag links, contacts, requisites.

## 6. Components

### Buttons
- Primary: lime green (`#A4F300`), dark text, pill (`border-radius: 999px`),
  height ~52px, padding 16/28, font-weight 600.
- Secondary: white background, 1px dark border or no border with shadow.
- Ghost: text + chevron, no background.

### Cards
- White, `border-radius: 20px`, shadow `0 8px 24px rgba(0,0,0,0.06)`.
- Inner padding 32–40px desktop, 20–24px mobile.
- Illustration top, heading, paragraph, optional link.

### "Offer row" (hero mock-up)
- White pill rows with left icon chip + center text + right gift-icon.
- Stacked with slight vertical overlap and offset to look like a list scroll.
- Floating cursor pointer (violet) hovers one row to suggest interactivity.

### Testimonial card
- White card, avatar 56px circle, name (bold), source link (muted),
  quoted body.

### Category tile
- White rounded card; left side text (H3 + paragraph); right side
  3D illustration that bleeds slightly outside the card.

### Tag chip
- Light gray pill, `padding: 6/14`, `border-radius: 999px`, body text.
- Used heavily in the careers tag-cloud.

## 7. Imagery / illustration system

All hero and category images are 3D renders with a recognisable language:

- Backdrop: white/very light gray + dotted grid; no harsh shadows.
- Materials: **translucent lime-green glass**, **matte black with green
  edge-glow**, **frosted velvet purple**, **brushed/chromed silver**.
- A few floating **green/black/white pixel cubes** scatter around the main
  object, suggesting motion and "data".
- Each category illustration uses a metaphor object (book + glasses for
  education, dumbbell + basketball for fitness, credit card + coin for
  banking, …).

See `assets/` for the captured images.

## 8. Motion / interaction (inferred)

- Subtle **parallax** on hero illustrations on scroll.
- Cards lift on hover (translateY ~-4px + shadow grow).
- Carousels for cases/blog (drag + arrow buttons).
- Lazy-loaded webp imagery; image CDN at
  `flocktory-site-uploads.storage.yandexcloud.net`.

## 9. Voice & copy (RU)

- Short, warm, second-person plural ("вам", "выбирайте").
- Headlines are statements, not slogans:
  - «Та самая витрина подарков»
  - «Эти подарки можно получать каждый день»
  - «Нам важно, чтобы был доволен каждый»
- Section sub-headings double as a one-line value prop.

## 10. Design tokens (suggested CSS starter)

```css
:root {
  --color-bg:        #F6F7F9;
  --color-surface:   #FFFFFF;
  --color-dark:      #1A1B26;
  --color-text:      #1A1B26;
  --color-muted:     #5A5C66;
  --color-divider:   #D9DCE2;

  --color-accent:    #A4F300; /* lime */
  --color-accent-2:  #6E5BFF; /* violet */

  --radius-card:     20px;
  --radius-pill:     999px;

  --shadow-card:     0 8px 24px rgba(0,0,0,0.06);
  --shadow-card-hover: 0 14px 32px rgba(0,0,0,0.10);

  --container:       1200px;
  --section-gap:     112px;

  --font-sans:       'Inter', 'Manrope', system-ui, -apple-system, sans-serif;
  --fw-regular:      400;
  --fw-medium:       500;
  --fw-bold:         700;
}
```

## 11. Source URLs (for future re-capture)

- Homepage: https://www.flocktory.com/
- Image CDN root: https://flocktory-site-uploads.storage.yandexcloud.net/
- Reader-mode fallback: https://r.jina.ai/https://www.flocktory.com/

The raw markdown captured on 2026-04-26 is saved alongside this file as
`source-2026-04-26.md`.
