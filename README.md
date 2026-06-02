<![CDATA[<div align="center">

# 🍔 Tappy Food

### _Crave it. Tap it. Devour it._

**A production-ready food delivery landing page built with pure HTML & CSS**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-✅-green?style=for-the-badge)

</div>

---

## 📖 What is this?

**Tappy Food** is a fully designed, single-page food delivery application landing page. It showcases modern CSS techniques — grid layouts, custom properties, responsive breakpoints, micro-animations, and a strict design-token system — all without a single line of JavaScript or any CSS framework.

> 💡 This project was built as a **CSS Selectors** exercise demonstrating the practical use of universal, element, class, ID, pseudo-class, and attribute selectors in a real-world scenario.

---

## 🎨 Design System — "Street Food"

The entire page follows the **Street Food** design language: _night-market neon on butcher paper._

### 🖌️ Philosophy

| Principle | Rule |
|---|---|
| 🔴 **Single Accent** | Only `Tertiary` red drives interaction — one CTA per screen |
| 📐 **Flat Design** | Zero gradients. The system is flat on purpose |
| 🫧 **Negative Space** | `Neutral` cream carries the composition — white space is a feature |
| 🚫 **No Mixing** | Never combine the red accent with alternate accent colors |

### 🎨 Color Palette

| Token | Hex | Swatch | Usage |
|---|---|---|---|
| **Primary** | `#1A0F05` | ![#1A0F05](https://via.placeholder.com/16/1A0F05/1A0F05.png) | Headlines, core text |
| **Secondary** | `#7A6A54` | ![#7A6A54](https://via.placeholder.com/16/7A6A54/7A6A54.png) | Borders, captions, metadata |
| **Tertiary** | `#F23C3C` | ![#F23C3C](https://via.placeholder.com/16/F23C3C/F23C3C.png) | CTAs, interaction — _reserve it!_ |
| **Neutral** | `#F5E9CF` | ![#F5E9CF](https://via.placeholder.com/16/F5E9CF/F5E9CF.png) | Page background (butcher paper) |
| **Surface** | `#FCF3DC` | ![#FCF3DC](https://via.placeholder.com/16/FCF3DC/FCF3DC.png) | Cards, elevated containers |
| **On-Primary** | `#FCF3DC` | ![#FCF3DC](https://via.placeholder.com/16/FCF3DC/FCF3DC.png) | Text on dark/accent backgrounds |

### ✍️ Typography

| Role | Font Family | Size | Weight | Notes |
|---|---|---|---|---|
| **Display** | Bowlby One | `4.5rem` | 400 | Hero headlines — chunky slab |
| **H1** | Bowlby One | `2.4rem` | 400 | Section headings |
| **Body** | DM Sans | `1rem` | 400 | Paragraph text, line-height `1.55` |
| **Label** | DM Sans | `0.78rem` | 700 | Tags, categories, uppercase, tracked `0.06em` |

> 🔗 Both fonts are loaded from [Google Fonts](https://fonts.google.com/) via CDN — no local font files required.

### 📐 Spacing & Rounding

| Token | Value | Used For |
|---|---|---|
| `--space-sm` | `8px` | Tight gaps, icon padding |
| `--space-md` | `16px` | Standard content gaps |
| `--space-lg` | `32px` | Section padding, outer margins |
| `--rounded-sm` | `4px` | Badges, labels |
| `--rounded-md` | `8px` | Buttons, form inputs |
| `--rounded-lg` | `14px` | Cards, images, containers |

---

## 🏗️ Page Structure

```
🏠 Home (Hero)
│   ├── Brand tagline & display headline
│   ├── CTA buttons (Order Now / View Offers)
│   ├── Stats bar (2M+ orders, 500+ restaurants, 4.9★)
│   └── Hero food photography
│
📝 About
│   ├── Restaurant interior image
│   ├── Story text
│   └── Feature highlights (⚡ Fast, 🍳 Chef Crafted, 💰 Best Prices)
│
🔥 Best Sellers
│   └── 4× Food cards (image, badge, rating, price, Add to Cart)
│
🍽️ Best Restaurants
│   └── 4× Restaurant cards (image, cuisine tag, per-couple pricing)
│
🏆 Top Rated
│   └── 4× Ranked list items (avatar, name, cuisine, star rating)
│
📬 Contact
│   ├── Contact info (address, phone, email)
│   └── Styled contact form
│
📎 Footer
    ├── Brand tagline
    ├── Quick Links / Legal links
    ├── Social media icons
    └── Copyright
```

---

## 🖼️ Images

All images are **real, high-quality photographs** sourced from [Unsplash](https://unsplash.com/) — no placeholders!

| Section | What You'll See |
|---|---|
| 🏠 Hero | Beautifully arranged gourmet food platter |
| 📝 About | Elegant restaurant interior with warm lighting |
| 🍕 Best Sellers | Margherita pizza, sushi platter, garden salad, chocolate cake |
| 🍽️ Restaurants | Bistro interior, sushi counter, Neapolitan pizza, gourmet burger |
| 🏆 Top Rated | Circular avatars — salad bowl, tacos, noodles, pastries |

> Images are loaded with `w=500-800` and `q=90` parameters for **crisp, high-resolution** rendering.

---

## 🧩 CSS Selectors Showcase

This project is also a **practical demonstration** of every major CSS selector type:

| Selector Type | Examples in Code |
|---|---|
| `*` Universal | Global reset (`margin`, `padding`, `box-sizing`) |
| Element / Tag | `body`, `header`, `footer`, `h1`, `p`, `img`, `button` |
| `.class` | `.card`, `.btn-primary`, `.hero-title`, `.label-tag` |
| `#id` | `#home`, `#about`, `#contact`, `#name`, `#email` |
| Pseudo-class | `:hover`, `:focus` on buttons, links, cards, inputs |
| Pseudo-element | `::placeholder`, `::-webkit-scrollbar` |
| Combinator | `.card:hover .card-img` (descendant on hover state) |
| Attribute | `input[type="text"]` implied via semantic HTML |

---

## 📱 Responsive Breakpoints

The design adapts gracefully across all screen sizes:

| Breakpoint | Behavior |
|---|---|
| `> 1024px` | Full desktop — two-column hero, side-by-side grids |
| `768px – 1024px` | Tablet — slightly reduced hero text, tighter gaps |
| `480px – 768px` | Mobile — single column, stacked hero, hidden nav CTA |
| `< 480px` | Small mobile — vertical buttons, compact stats, single-col footer |

---

## 📂 File Structure

```
📁 CSS Selectors/
├── 📄 index.html      → Page markup (semantic HTML5)
├── 🎨 styles.css      → All styling (design tokens + responsive)
└── 📖 README.md       → You are here! 👋
```

---

## 🚀 How to Run

1. Navigate to the `CSS Selectors` folder
2. Open `index.html` in any modern browser
3. That's it — no build tools, no dependencies, no server needed! ✨

```bash
# Or use VS Code Live Server
# Right-click index.html → "Open with Live Server"
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| **Markup** | HTML5 (semantic elements) |
| **Styling** | Vanilla CSS3 (custom properties, grid, flexbox) |
| **Fonts** | Google Fonts CDN (Bowlby One + DM Sans) |
| **Images** | Unsplash (high-res, direct URLs) |
| **Icons** | Icons8 (social media) |
| **Frameworks** | None — zero dependencies 🎯 |

---

## 🎯 Design Do's & Don'ts

| ✅ Do | ❌ Don't |
|---|---|
| Use Tertiary red for **one action** per screen | Introduce gradients — the system is flat |
| Let Neutral cream carry the layout | Mix red accent with other accent colors |
| Use Bowlby One only for **display headings** | Use Bowlby One for body text |
| Keep labels uppercase + tracked | Skip letter-spacing on small labels |
| Embrace generous white space | Cram content — negative space is a feature |

---

<div align="center">

Made with ❤️ and 🌮 by **Tappy Food Team**

_"Good food should be accessible, quick, and hassle-free."_

</div>
]]>
