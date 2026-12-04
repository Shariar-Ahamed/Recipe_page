<table>
  <tr>
    <td width="38%" align="center">
      <img src="./images/image-omelette.jpeg" alt="Simple Omelette Recipe" width="100%" style="border-radius: 12px;" />
    </td>
    <td width="62%" valign="middle">
      <h1>🍳 Simple Omelette — Recipe Page</h1>
      <p>
        A clean, typography-driven culinary recipe card built as a solution to the
        <a href="https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm"><strong>Frontend Mentor Recipe Page Challenge</strong></a>,
        crafted with semantic HTML5 and modern CSS3 custom properties.
      </p>
      <p>
        <a href="https://shariar-ahamed.github.io/Recipe_page/">
          <img src="https://img.shields.io/badge/Live_Demo-Visit_Site-854632?style=flat&logo=githubpages&logoColor=white" alt="Live Demo" />
        </a>
        <img src="https://img.shields.io/badge/HTML5-Semantic-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5" />
        <img src="https://img.shields.io/badge/CSS3-Custom_Properties-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3" />
        <img src="https://img.shields.io/badge/Fonts-Young_Serif_%26_Outfit-7B284F?style=flat&logo=googlefonts&logoColor=white" alt="Typography" />
      </p>
    </td>
  </tr>
</table>

---

## 🖼️ Visual Showcase

<table>
  <thead>
    <tr>
      <th width="68%">🖥️ Desktop View</th>
      <th width="32%">📱 Mobile View</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <img src="./Desktop-view.png" alt="Recipe Page Desktop Preview" width="100%" />
      </td>
      <td align="center" valign="top">
        <img src="./Mobile_Phone_view.png" alt="Recipe Page Mobile Preview" width="100%" />
      </td>
    </tr>
  </tbody>
</table>

---

## 🎨 Design System & Typography

The layout follows a warm editorial cookbook aesthetic built with CSS custom properties (`:root`):

| Element | Implementation |
| :--- | :--- |
| **Display Headings** | `Young Serif` (serif) — warm, classic editorial hierarchy |
| **Body & Metadata** | `Outfit` (sans-serif) — crisp readability for ingredients & steps |
| **Color Palette** | Warm Stone (`hsl(30, 54%, 90%)`), Terracotta Brown (`#854632`), Soft Rose (`hsl(330, 100%, 98%)`), Deep Rose (`hsl(332, 51%, 32%)`) |
| **Card Layout** | Centered Flexbox container with `30px` rounded corners and structured section dividers |

---

## ⚙️ Technical Highlights

- **CSS Counters (`counter-reset` / `counter-increment`):** Custom terracotta-colored numbered steps in the *Instructions* section via `::before` pseudo-elements.
- **Custom List Markers:** Styled circular (`•`) and square (`■`) bullet accents matching the recipe color system.
- **Structured Nutrition Table:** Semantic HTML `<table>` with clean row dividers and right-aligned highlighted macro values (`Calories`, `Carbs`, `Protein`, `Fat`).
- **Zero-Dependency Build:** Lightweight pure HTML5 & CSS3 with Google Fonts preconnect optimization.

---

## 📁 Project Structure

```text
Recipe_page/
├── images/
│   ├── favicon-32x32.png       # Browser tab favicon
│   └── image-omelette.jpeg     # Recipe hero photography
├── Desktop-view.png            # Desktop preview screenshot
├── Mobile_Phone_view.png       # Mobile preview screenshot
├── index.html                  # Semantic recipe card markup
├── style.css                   # Variables, typography & layout styles
└── README.md                   # Documentation
```

---

## 🚀 Run Locally

```bash
# Clone the repository
git clone https://github.com/Shariar-Ahamed/Recipe_page.git
cd Recipe_page

# Open index.html in your preferred browser
```

---

## 🔗 Links & Author

- **Live Preview:** [shariar-ahamed.github.io/Recipe_page](https://shariar-ahamed.github.io/Recipe_page/)
- **Challenge:** [Frontend Mentor — Recipe Page](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm)
- **Frontend Mentor:** [@sharierahmed11](https://www.frontendmentor.io/profile/sharierahmed11)
- **GitHub:** [@Shariar-Ahamed](https://github.com/Shariar-Ahamed)
