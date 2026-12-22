# Week 2 CSS Assignment — Styled Portfolio Website

## Project overview

**Project name:** Deepak Bansal — Styled Portfolio  
**Objective:** Create a compact, responsive personal portfolio that demonstrates core CSS styling and layout concepts.

This is a new, standalone assignment project. It uses selected profile information and the portrait image from the original portfolio ZIP as reference material. It does not modify or replace the original portfolio.

The page introduces Deepak Bansal, summarises three current education programmes, groups selected skills and presents three personal, academic or internship-related projects. Internship work that is still in progress is labelled accurately.

## CSS concepts used

- **CSS (Cascading Style Sheets):** controls the presentation of the HTML page, including colours, spacing, typography and layout.
- **External stylesheet:** `index.html` loads `style.css` with a `<link rel="stylesheet">` element. The styling is kept outside the HTML.
- **Selectors:** element selectors (`body`, `h1`, `a`), class selectors (`.hero`, `.skill-card`, `.button`) and ID selectors (`#home:target`, plus section IDs used as navigation targets).
- **Pseudo-classes:** `:hover` styles links, buttons and cards when the pointer is over them; `:checked` opens the mobile navigation; `:target` demonstrates an ID-based target state.
- **CSS properties:** examples include `color`, `background`, `font-family`, `border`, `margin`, `padding`, `border-radius`, `box-shadow` and `transition`.
- **Box model:** cards and buttons use content, padding, borders and margins. `box-sizing: border-box` makes element sizing easier to reason about.
- **Positioning:** the header is `fixed`; the hero and portrait wrappers use `relative`; the floating note, portrait index and decorative elements use `absolute`; normal content remains in the default `static` flow.
- **Flexbox:** used for the navigation, buttons, tag groups, footer and alignment rows.
- **CSS Grid:** used for the hero, education, skills, project and contact layouts.
- **Responsive design and media queries:** tablet and mobile rules change the number of columns, navigation presentation, spacing and typography at `900px` and `680px`.
- **Fonts and colours:** DM Sans and Manrope are requested from Google Fonts, with system font fallbacks. CSS custom properties define a consistent teal, soft mint, warm gold and charcoal palette.
- **Backgrounds:** layered gradients and solid background colours create visual separation between sections.
- **Hover effects and transitions:** buttons, links and cards respond with colour, border, shadow or small movement transitions.

## Design decisions

- **Colour scheme:** deep teal communicates clarity and trust; mint gives the page a calm, light surface; warm gold is used sparingly as a supporting accent. Dark ink text maintains readable contrast.
- **Typography:** Manrope is used for headings and DM Sans for body text. Both have common sans-serif fallbacks.
- **Layout:** a two-column hero introduces the profile; card grids organise education, skills and projects; a clear contact panel closes the page.
- **Spacing:** a consistent centred container, generous section padding and card padding create a predictable visual rhythm.
- **Navigation:** a fixed header keeps section links available. On small screens, a CSS checkbox/label pattern reveals the navigation without JavaScript.
- **Responsive approach:** desktop grids collapse to two columns on tablet and a single column on mobile. Images scale within their containers.

## Setup instructions

1. Download and extract `Week-2-CSS-Assignment.zip`.
2. Open the extracted `Week-2-CSS-Assignment` folder in Visual Studio Code.
3. Confirm that `index.html`, `style.css`, `images/` and `screenshots/` are in the project root.
4. Open `index.html` in a browser. Alternatively, use the VS Code Live Server extension and choose **Open with Live Server**.
5. An internet connection is needed for the optional Google Fonts request. The page has local system-font fallbacks and does not require a build step.

## Code structure

```text
Week-2-CSS-Assignment/
├── index.html       # Semantic page structure and portfolio content
├── style.css        # External stylesheet, layout, responsive rules and effects
├── README.md        # Project notes, CSS explanations and testing evidence
├── images/
│   └── deepak.webp  # Portrait image reused from the supplied portfolio ZIP
└── screenshots/
    ├── desktop.png  # Captured desktop view, when browser capture is available
    └── mobile.png   # Captured mobile view, when browser capture is available
```

## Technical details

### HTML structure

The document uses semantic `header`, `nav`, `main`, `section`, `article` and `footer` elements. The navigation links point to the matching section IDs: `home`, `about`, `education`, `skills`, `projects` and `contact`. The portrait includes descriptive alternative text.

### CSS selectors and layout

- Element selectors: `body`, `img`, `h1`, `h2`, `a`
- Class selectors: `.container`, `.hero-grid`, `.education-card`, `.skill-card`, `.project-card`
- ID selector example: `#home:target`
- Pseudo-classes: `a:hover`, `.button:hover`, `.info-card:hover`, `.menu-toggle:checked`
- Flexbox: `.nav-wrap`, `.main-nav`, `.hero-actions`, `.footer-wrap`
- Grid: `.hero-grid`, `.education-grid`, `.skills-grid`, `.projects-grid`, `.contact-panel`

### Breakpoints

- `max-width: 900px`: tablet layout; hero columns tighten, skill cards use two columns.
- `max-width: 680px`: mobile layout; navigation becomes a collapsible menu, grids stack and spacing is reduced.
- `prefers-reduced-motion: reduce`: reduces transitions and disables smooth scrolling for visitors who request less motion.

### Styling methods

The stylesheet begins with CSS custom properties in `:root`, followed by base styles, component styles and media queries. `box-sizing: border-box` is applied globally. No CSS framework or JavaScript library is required.

## Visual documentation

The `screenshots/` folder contains full-page browser captures of the rendered project at desktop (1440px wide) and mobile (390px wide) viewports. The captures were produced in Chromium from the supplied HTML, CSS and local portrait image. Google Fonts may use their system fallbacks in an offline environment.

## Testing evidence

The project was checked using the checklist below. Only checks actually performed should be marked complete.

- [x] Desktop layout rendered in Chromium at 1440px viewport width.
- [x] Mobile layout rendered in Chromium at 390px viewport width.
- [x] Navigation links point to existing section IDs.
- [x] Mobile menu opens when its menu control is selected.
- [ ] Verify menu closes after selecting a section link on the submission browser (a small script is included for this).
- [x] Portrait image loads (browser reported a non-zero natural image width).
- [x] No horizontal overflow at 390px viewport width.
- [x] External stylesheet file exists and is linked from `index.html`.
- [ ] Tablet layout still needs a separate manual review at the target device/browser.
- [ ] Email link and LinkedIn destination should be opened manually on the submission device.
- [ ] Hover effects should be reviewed manually with a mouse.
- [ ] To visually confirm CSS loading, temporarily disable `style.css` in browser developer tools and compare.

## Assignment requirement mapping

| Requirement | Where demonstrated |
|---|---|
| External CSS file | `index.html` links `style.css` |
| Element, class and ID selectors | Base styles, component classes and `#home:target` |
| Pseudo-classes | `:hover`, `:checked`, `:target` |
| Colour, background, font, border, margin, padding | Throughout `style.css` |
| CSS box model | Global `box-sizing` and padded/bordered cards |
| Static, relative, absolute and fixed positioning | Normal flow, `.hero`, `.floating-note`, `.site-header` |
| Custom fonts and colour scheme | Google Fonts link and `:root` variables |
| Background colours and images | Section backgrounds, gradients and portrait image |
| Flexbox or CSS Grid | Navigation/action rows and content grids |
| Hover effects and transitions | Buttons, links and cards |
| Responsive navigation | Checkbox-controlled mobile menu |
| Media queries | 900px and 680px breakpoints |
| Alignment and centering | `.container`, grid alignment and flex alignment |

## Academic-use note

This is a learning assignment and a compact personal portfolio. Education entries are shown as **pursuing** based on the supplied portfolio. Some listed skills represent academic learning or foundational exposure rather than professional certification.
