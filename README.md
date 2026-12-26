# Week 2: Style It with CSS (Responsive Portfolio)

Responsive, mobile-friendly Personal Portfolio built with semantic **HTML5** and **CSS3** (`style.css`) for **YuvaIntern — Web Development Winter Internship (Week 2)**.

## Key CSS Features
- **Colour Scheme & Google Fonts:** Custom CSS variables (`--primary: #0284c7`, `--navy-900: #0f172a`) paired with `Plus Jakarta Sans` and `Inter`.
- **Flexbox & CSS Grid:** 3 side-by-side project cards on desktop (`grid-template-columns: repeat(3, minmax(0, 1fr))`), Flexbox header, About section, and footer.
- **Hover Transitions:** Interactive hover states on nav pills, CTA buttons, skill tags, and project cards.
- **Responsive Media Queries:** `@media (max-width: 900px)`, `@media (max-width: 768px)`, and `@media (max-width: 480px)` stack cards cleanly into a single column across mobile viewports (`390px` and `360px` tested).

## Files
- `index.html` — Portfolio structure linked to `style.css` and Google Fonts
- `style.css` — Full responsive stylesheet
- `images/` — Local SVG visuals
- `screenshot-desktop.png`, `screenshot-mobile-390.png`, `screenshot-mobile-360.png` — Verified desktop & mobile captures
- `Week2_CSS_Portfolio_Report.docx` — Word report with desktop/mobile screenshots and `style.css` code
