# Robbie Lens Portfolio - AI Coding Agent Instructions

## Project Overview
Static photography portfolio website for "Robbie Lens" featuring a photographer's portfolio, services, and contact information. Three-page HTML/CSS site with responsive layout using flexbox.

**Key Files:**
- `Workspace/Accueil.htm` - Homepage with hero section, recent projects, and contact form
- `Workspace/A_propos.html` - About page with services and pricing table
- `Workspace/Portfolio.html` - Portfolio gallery (landscapes & portraits)
- `Workspace/style.css` - Centralized styling (441 lines, single stylesheet)
- `Images/` - Organized by category (ImgLogo, ImgAccueil, ImgPortfolio, LastImg)

## Architecture & Path Conventions

### Directory Structure
```
Workspace/          → All HTML files
Images/
  ├─ ImgLogo/      → Logo and social icons
  ├─ ImgAccueil/   → Homepage hero images
  ├─ ImgPortfolio/ → Landscape photos (paysage1-9.jpg)
  └─ LastImg/      → Portrait photos (portrait1-6.jpg)
```

### Path Patterns
- **Links between pages:** Use relative paths like `../Workspace/Accueil.htm`
- **Image references:** Use `../Images/[category]/[filename]` pattern
- **CSS import:** All pages link to `../Workspace/style.css` (centralized styling)

## HTML Patterns

### Page Structure Template
Every page follows this structure:
```html
<header>
  <img src="../Images/ImgLogo/logo.png" alt="">
  <div class="c1">
    <a href="../Workspace/Accueil.htm">Accueil</a>
    <a href="../Workspace/A_propos.html">A propos</a>
    <a href="../Workspace/Portfolio.html">Portfolio</a>
  </div>
</header>
<nav>...</nav>
<main>...</main>
<footer>
  <img src="../Images/ImgLogo/logo.png" alt="">
  <div class="c5">
    <!-- Social links -->
  </div>
</footer>
```

### Gallery Markup Pattern (Portfolio.html)
- Image groups use `.un` container with `.uno` (25% width), `.dos` (50% width), or `.ret` (35% width) divs
- Each image wrapped in `<a target="_blank">` for fullscreen viewing
- All images must have `title` attribute for hover tooltips

## CSS Conventions

### Color Scheme
- **Primary accent:** `#6790d6` (blue, used for titles and buttons)
- **Dark background:** `#1f2039` (used for nav, footer, and alternate sections)
- **Button hover:** `#357ABD` (darker blue)
- **White text:** Used over dark backgrounds

### Common Class Patterns
- **Layout containers:** `.container1`, `.greatc`, `.CONTAINER` use flexbox (column-default)
- **Text classes:** `.first_p`, `.first_2`, `.first_3` (section titles with specific sizes/colors)
- **Gallery:** `.res`, `.un`, `.uno`, `.dos`, `.ret` (nested flex for responsive grids)
- **Buttons:** `.btn-ancre` (blue button with shadow, scales on hover)

### Responsive Image Handling
- Images use `width: 95-97%` and fixed `height` (e.g., 200px, 180px)
- **Hover effect:** `transform: scale(1.05)` with 0.3s transition
- **Opacity effect:** Global `img:hover { opacity: 0.8 }`

## Common Tasks

### Adding Portfolio Images
1. Place image in appropriate `Images/` subfolder
2. In Portfolio.html, follow existing gallery pattern: 
   - For 3-column landscape galleries: use `.uno` class (25% width)
   - For 2-column portrait galleries: use `.ret` class (35% width)
3. Wrap in `<a href="[image path]" target="_blank">` for lightbox effect
4. Include `title` attribute for tooltip

### Modifying Contact Forms
- Forms split into fieldsets within `.septz1` containers
- Use standard HTML5 input types (email, text, textarea)
- Submit button styled with `input[type="submit"]` selector (blue background, scale animation)

### Typography
- Google Font: "Manrope" (wght 200-800) imported in Accueil.htm
- Font sizes: `.first_p` (50px, blue), regular `p` (20px, colored by context)
- All text links styled as `.c1` (navigation) or `.btn-ancre` (CTAs)

## Important Notes
- **Mixed extensions:** `.htm` (Accueil) and `.html` (other pages) - maintain consistency per file
- **Excess spacing:** Portfolio.html contains 16 `<br>` tags before footer (may need cleanup)
- **Flex layout:** No CSS grid used; all layouts built with flexbox (column/row switching)
- **Form action:** Forms have empty `action=""` attributes (frontend only currently)
