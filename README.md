# 🟢 Ben 10 — Alien Universe Fan Site

A fully responsive, single-page fan website for the **Ben 10** franchise built with pure HTML, CSS, and JavaScript. No frameworks, no build tools — just open `index.html` and it runs.

---

## 📁 Project Structure

```
ben10-site/
├── index.html          # The entire site — all CSS and JS included
└── images/
    ├── logo.png
    ├── alien1.png       # Hero slider aliens (6 total)
    ├── alien2.png
    ├── alien3.png
    ├── alien4.png
    ├── alien5.png
    ├── alien6.png
    ├── slider1.png      # Showcase section aliens (6 total)
    ├── slider2.png
    ├── slider3.png
    ├── slider4.png
    ├── slider5.png
    ├── slider6.png
    ├── gwen.png         # Gwen Tennyson character image
    ├── ben-omnitrix.jpg # Ben Tennyson character image
    ├── ben-wallpaper.jpg# Ben 10 Alien Force team wallpaper
    ├── kevin.jpg        # Kevin Levin character image
    └── team.jpeg        # Team together image
```

> ⚠️ The `index.html` and `images/` folder **must stay together** in the same directory for images to load correctly.

---

## 🚀 How to Run

### Locally
1. Download and unzip `ben10-site.zip`
2. Open the `ben10-site/` folder
3. Double-click `index.html`

That's it — no server, no install, no terminal needed.

### Deploy Online
The site is static HTML and works on any hosting platform:

| Platform | Steps |
|----------|-------|
| **GitHub Pages** | Push the folder to a repo → Settings → Pages → Deploy from branch |
| **Netlify** | Drag and drop the `ben10-site/` folder onto [netlify.com/drop](https://app.netlify.com/drop) |
| **Vercel** | `vercel deploy` from the folder, or import the GitHub repo |
| **Any web host** | Upload both `index.html` and the `images/` folder via FTP |

---

## 🎨 Sections

| Section | Description |
|---------|-------------|
| **Navbar** | Fixed top nav with logo, smooth-scroll links (Aliens · About · Contact), and mobile hamburger menu |
| **Hero** | Auto-scrolling alien card strip with drag-to-explore support |
| **Alien Showcase** | Interactive slider with 6 alien profiles — click arrows or dots to browse, keyboard ← → supported |
| **Meet the Team** | Character profiles for Gwen Tennyson, Ben Tennyson, and Kevin 11 / Kevin Levin with images and power descriptions |
| **About Ben 10** | Six-card franchise info grid covering origin, aliens, series timeline, legacy, characters, and cultural impact |
| **Contact** | Clickable cards linking to Gmail, LinkedIn, Linktree, and GitHub |
| **Footer** | Simple footer with nav links back to key sections |

---

## ⚙️ Tech Stack

- **HTML5** — semantic structure
- **CSS3** — custom properties, flexbox, grid, keyframe animations, media queries
- **Vanilla JavaScript** — slider logic, auto-scroll, particle effects, mobile menu
- **Google Fonts** — Orbitron (display) + Rajdhani (body)
- No libraries, no frameworks, no dependencies

---

## 📱 Responsive Breakpoints

| Breakpoint | Behaviour |
|------------|-----------|
| `> 1024px` | Full desktop layout — side-by-side character blocks, 3-column about grid |
| `≤ 1024px` | Tablet — character blocks stack vertically, 2-column about grid |
| `≤ 600px` | Mobile — single column everything, smaller cards, compact navbar |

---

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary green | `#00ff88` |
| Background | `#000000` |
| Gwen accent | `#c84bff` |
| Kevin accent | `#4db8ff` |
| Display font | Orbitron |
| Body font | Rajdhani |

---

## ✏️ Customisation

**Change nav links** — edit the `<ul class="nav-links">` block in the navbar and the matching `<div class="mobile-menu">` block.

**Add/remove aliens from the hero strip** — edit the `heroAliens` array in the `<script>` section:
```js
const heroAliens = [
  { img: 'images/alien1.png', name: 'Alien Name' },
  // add more here
];
```

**Add/remove aliens from the showcase** — edit the `showcaseAliens` array with `name`, `img`, `tags`, `background`, and `description` fields.

**Change contact links** — find the `<section class="contact-section">` block and update the `href` attributes on each `.contact-card`.

**Swap character images** — replace the files in the `images/` folder with the same filenames, or update the `src` attributes in the character section HTML.

---

## 📬 Contact

| Platform | Link |
|----------|------|
| Gmail | musharibramzan950@gmail.com |
| LinkedIn | [musharib-ramzan-6609a739b](https://www.linkedin.com/in/musharib-ramzan-6609a739b) |
| Linktree | [linktr.ee/Musharib_](https://linktr.ee/Musharib_) |
| GitHub | [musharibramzan950-bit](https://github.com/musharibramzan950-bit) |

---

*Built with the power of the Omnitrix ⌚*
