# Digiato Replica

A pixel-perfect front-end replica of Digiato's website, built purely with **HTML5** and **CSS3** as a training project to master advanced layout techniques, responsive design, and RTL UI development.

> **⚠️ Disclaimer:** This project is created **strictly for learning purposes**. I have no affiliation with Digiato and hold deep respect for their team and platform. This is not intended for commercial use or to infringe on any copyrights.

---

## 📸 Overview

This replica captures the look and feel of an older version of Digiato — a leading Persian tech news website — demonstrating proficiency in semantic HTML, advanced CSS layouts, responsive design, and RTL web development.

---

## 🛠️ Tech Stack

- **HTML5** — Semantic structure
- **CSS3** — No frameworks, no preprocessors, pure CSS

---

## 📋 Skills Demonstrated

### 1. HTML5 & Semantic Structure
A complete, well-structured page using:
- `<header>`, `<nav>`, `<main>`, `<section>`
- Article-like card structures, lists, links
- Images with proper accessibility attributes (`alt`, `loading`, etc.)

### 2. CSS Flexbox & Advanced Layout
Extensive use of Flexbox throughout the project:
- `display: flex`, `flex-direction`, `justify-content`, `align-items`
- `flex-wrap`, flex sizing, and deeply nested flex layouts
- Navigation, card grids, and page sections all rely on Flexbox

### 3. Responsive Web Design & Media Queries
Multiple distinct breakpoints with meaningful layout restructuring:

| Breakpoint | Changes |
|---|---|
| `≤ 1200px` | Width adjustments, spacing tweaks |
| `≤ 1088px` | Layout shifts, reorganized sections |
| `≤ 750px` | Desktop nav hidden, mobile layout fully activated |
| `≤ 388px` | ads removed |

At smaller screens, the UI isn't just "shrunk" — it's genuinely restructured.

### 4. CSS Positioning & Layering
- `relative`, `absolute`, `fixed`, `sticky`
- `top`, `right`, `left`, `bottom`, `z-index`
- Sticky navigation, fixed feedback button, absolute overlays

### 5. CSS Interactive States & Hover Effects
All interactivity is pure CSS — **no JavaScript**:
- Navigation dropdowns on hover
- Search bar expansion
- Color transitions on links and buttons
- Image zoom on hover
- Menu animations

### 6. CSS Transitions & Animations
- `transition` on multiple properties
- `transform: scale()` for image hover effects
- Smooth pseudo-element animations

### 7. CSS Pseudo-elements & Visual Effects
- `::before` and `::after` used extensively
- Generated content for decorative elements
- Gradients, menu indicators, section title decorators
- Hero section heavily relies on pseudo-elements

### 8. Advanced CSS Styling & Visual Composition
- Linear/radial gradients and overlays
- `box-shadow` for depth
- `object-fit` and `object-position` for image cropping
- `border-radius`, `opacity`, visual hierarchy
- Layered gradient overlays on hero images

### 9. RTL & Persian UI Development
The entire project is built for right-to-left layout:
- `direction: rtl;` set globally
- Persian font (**IranSansXV**) used throughout
- HTML lang declared as `fa-IR`
- All layout logic accounts for RTL flow

### 10. Responsive Navigation & Mobile UI
A dedicated mobile navigation system — not just a shrunken desktop nav:
- Hamburger menu with full mobile nav structure
- Mobile profile section
- Navigation categories
- Social links section
- Mobile-specific layout and spacing

---

## ⚙️ Setup & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rohamlikescoding/DigiatoReplica.git
   ```

2. **⚠️ Important — FontAwesome Setup:**
   
   The FontAwesome font package is **not included** in this repository due to file size and licensing distribution terms. Without it, icons will appear as junk characters.

   **To fix this:**
   - Download FontAwesome for free from [fontawesome.com](https://fontawesome.com/)
   - Place the FontAwesome `fonts ` folder inside:
     ```
     DigiatoReplica/
     └── fonts/
         |──/fontawesome/
             ├── fontawesome-webfont.eot
             ├── fontawesome-webfont.svg
             ├── fontawesome-webfont.ttf
             ├── fontawesome-webfont.woff
             └── fontawesome-webfont.woff2
     ```

3. **Open `index.html` in your browser.**

   That's it — no build tools, no npm, no server required.
   Or you can use vs code 'live server' extension 

---

## 📁 Project Structure

```
DigiatoReplica/
├── index.html
├── style/
├── fonts/            ← Place FontAwesome files here
│   └── (fontawesome files)
└── images/
    └── (project images)
```

---

## 📝 Notes

- This was originally written in **2024** to match Digiato's design at that time.
- The site's design has likely evolved since — this is a **snapshot**, not a live mirror.
- **Zero JavaScript** — everything is achieved with HTML and CSS alone.
- Built as a deliberate practice project to reinforce front-end fundamentals without relying on frameworks.

---

## 📄 License

This project is for **educational purposes only**. All original design, content, and branding belong to [Digiato](https://digiato.com/). The code itself is available for reference and learning.

---
