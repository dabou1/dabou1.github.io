# Portfolio Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page static portfolio site for Abdulraheem Daboul (hero, about, skills, projects, experience, education, contact) matching `docs/superpowers/specs/2026-07-09-portfolio-website-design.md`, deployable to GitHub Pages.

**Architecture:** One `index.html` containing all seven sections in document order, one `styles.css`, one small `script.js` for mobile nav toggle / scroll-spy / scroll-reveal / footer year. No build step, no framework. All content is static and copied verbatim from the spec, so verification is manual: open the page in a browser and check specific rendered output and interactive behavior rather than running automated tests.

**Tech Stack:** Plain HTML5, CSS3 (custom properties, flexbox, grid), vanilla JS (`IntersectionObserver`). Google Fonts CDN for Inter + JetBrains Mono. GitHub Pages for hosting.

## Global Constraints

- No framework, no build tooling, no bundler — plain HTML/CSS/JS only.
- Palette: background `#FAFAF8`, text `#1A1A1A`, headings/navy `#0B2545`, accent `#0FA3A3`.
- Fonts: Inter (body/headings) via `--font-body`; JetBrains Mono (tech tags) via `--font-mono`.
- Max content width `1100px`.
- Mobile breakpoint at `768px` (nav collapses to hamburger below this width).
- Single scrolling page — no multi-page routing, no dark-mode toggle, no CMS/backend.
- No "View Code" link for MedSight (not in a public repo yet).
- All copy (bios, bullets, skill names, dates) must match the spec verbatim — do not paraphrase.
- Contact details: email `abooddaboul69@gmail.com`, LinkedIn `https://www.linkedin.com/in/abdulraheem-daboul-a926b9247`, GitHub `https://github.com/dabou1`, resume `assets/Abdulraheem_Daboul_CV.pdf`.

---

### Task 1: Project Scaffold

**Files:**
- Create: `index.html`
- Create: `styles.css`
- Create: `script.js`

**Interfaces:**
- Produces CSS custom properties: `--color-bg`, `--color-text`, `--color-navy`, `--color-accent`, `--font-body`, `--font-mono`, `--max-width`.
- Produces shared classes later tasks rely on: `.container`, `.btn`, `.btn-primary`, `.btn-secondary`, `.tag`, `.tag-mono`, `.tag-row`, `.card`, `.reveal`.
- Produces nav DOM structure: `header.site-header` > `.nav-container` > `a.nav-brand`, `button.nav-toggle`, `nav.nav-links` (with `<a href="#about">` etc.).
- Produces `script.js` stub with a `DOMContentLoaded` listener that later tasks append to.

- [ ] **Step 1: Write `index.html` skeleton with head, nav, and empty section placeholders**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Abdulraheem Daboul — AI &amp; Data-Focused Software Developer</title>
  <meta name="description" content="Portfolio of Abdulraheem Daboul, a Computer Science graduate building full-stack systems and AI-powered applications.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container nav-container">
      <a href="#hero" class="nav-brand">Abdulraheem Daboul</a>
      <button class="nav-toggle" aria-label="Toggle navigation" aria-expanded="false">
        <span></span><span></span><span></span>
      </button>
      <nav class="nav-links">
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#experience">Experience</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="hero" class="hero container"><!-- Task 2 --></section>
    <section id="about" class="container reveal"><!-- Task 3 --></section>
    <section id="skills" class="container reveal"><!-- Task 4 --></section>
    <section id="projects" class="container reveal"><!-- Task 5 --></section>
    <section id="experience" class="container reveal"><!-- Task 6 --></section>
    <section id="education" class="container reveal"><!-- Task 7 --></section>
  </main>

  <footer id="contact" class="container"><!-- Task 8 --></footer>

  <script src="script.js"></script>
</body>
</html>
```

- [ ] **Step 2: Write `styles.css` reset, variables, base typography, container, and nav styles**

```css
* { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --color-bg: #FAFAF8;
  --color-text: #1A1A1A;
  --color-navy: #0B2545;
  --color-accent: #0FA3A3;
  --font-body: 'Inter', system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;
  --max-width: 1100px;
}

html { scroll-behavior: smooth; }

body {
  font-family: var(--font-body);
  background: var(--color-bg);
  color: var(--color-text);
  line-height: 1.6;
}

.container { max-width: var(--max-width); margin: 0 auto; padding: 0 24px; }

h1, h2, h3 { color: var(--color-navy); line-height: 1.2; }
h2 { font-size: 2rem; margin-bottom: 32px; }
a { color: var(--color-accent); text-decoration: none; }
img { max-width: 100%; display: block; }
section { padding: 96px 0; }

.site-header {
  position: sticky;
  top: 0;
  background: var(--color-bg);
  border-bottom: 1px solid rgba(11, 37, 69, 0.08);
  z-index: 100;
}
.nav-container { display: flex; align-items: center; justify-content: space-between; height: 72px; }
.nav-brand { font-weight: 700; color: var(--color-navy); font-size: 1.1rem; }
.nav-links { display: flex; gap: 32px; }
.nav-links a {
  color: var(--color-text);
  font-weight: 500;
  padding: 4px 0;
  border-bottom: 2px solid transparent;
  transition: border-color 0.2s ease, color 0.2s ease;
}
.nav-links a:hover, .nav-links a.active {
  color: var(--color-accent);
  border-bottom-color: var(--color-accent);
}
.nav-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  flex-direction: column;
  gap: 5px;
  padding: 8px;
}
.nav-toggle span { width: 24px; height: 2px; background: var(--color-navy); display: block; }

@media (max-width: 768px) {
  .nav-toggle { display: flex; }
  .nav-links {
    position: absolute;
    top: 72px;
    left: 0;
    right: 0;
    background: var(--color-bg);
    flex-direction: column;
    gap: 0;
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease;
    border-bottom: 1px solid rgba(11, 37, 69, 0.08);
  }
  .nav-links.open { max-height: 320px; }
  .nav-links a { padding: 16px 24px; width: 100%; border-bottom: 1px solid rgba(11, 37, 69, 0.05); }
}

.btn {
  display: inline-block;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
  transition: transform 0.15s ease, background 0.15s ease;
}
.btn-primary { background: var(--color-accent); color: #fff; }
.btn-primary:hover { transform: translateY(-2px); background: #0c8c8c; }
.btn-secondary { border: 1px solid var(--color-accent); color: var(--color-accent); }
.btn-secondary:hover { transform: translateY(-2px); background: rgba(15, 163, 163, 0.08); }

.tag-row { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.tag { background: rgba(11, 37, 69, 0.06); color: var(--color-navy); padding: 6px 14px; border-radius: 999px; font-size: 0.85rem; }
.tag-mono { font-family: var(--font-mono); }

.card { background: #fff; border-radius: 12px; padding: 32px; box-shadow: 0 4px 20px rgba(11, 37, 69, 0.06); }

.reveal { opacity: 0; transform: translateY(16px); transition: opacity 0.6s ease, transform 0.6s ease; }
.reveal.visible { opacity: 1; transform: none; }
```

- [ ] **Step 3: Write `script.js` stub**

```js
document.addEventListener('DOMContentLoaded', () => {
  // Behavior added in Task 9
});
```

- [ ] **Step 4: Verify scaffold renders**

Open `index.html` directly in a browser (double-click the file, or run `python -m http.server 8000` from the project root and visit `http://localhost:8000`).

Expected:
- Browser tab title reads "Abdulraheem Daboul — AI & Data-Focused Software Developer".
- A sticky nav bar is visible at the top with "Abdulraheem Daboul" on the left and 6 links (About, Skills, Projects, Experience, Education, Contact) on the right.
- Page background is off-white, not pure white.
- Resizing the browser below ~768px wide hides the 6 nav links and shows a 3-line hamburger icon instead (it won't open yet — that's Task 9).

- [ ] **Step 5: Commit**

```bash
git add index.html styles.css script.js
git commit -m "Scaffold portfolio site: base HTML, CSS variables, sticky nav"
```

---

### Task 2: Hero Section

**Files:**
- Modify: `index.html` (replace `<section id="hero" class="hero container"><!-- Task 2 --></section>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Consumes: `.container`, `.btn`, `.btn-primary`, `.btn-secondary` from Task 1.
- Produces: `.hero`, `.hero-text`, `.eyebrow`, `.hero-tagline`, `.hero-pitch`, `.hero-ctas`, `.hero-photo` classes (not reused elsewhere).

- [ ] **Step 1: Replace the hero section placeholder in `index.html`**

```html
<section id="hero" class="hero container">
  <div class="hero-text">
    <p class="eyebrow">Hello, I'm</p>
    <h1>Abdulraheem Daboul</h1>
    <p class="hero-tagline">AI &amp; Data-Focused Software Developer</p>
    <p class="hero-pitch">Computer Science graduate building full-stack systems and AI-powered applications.</p>
    <div class="hero-ctas">
      <a class="btn btn-primary" href="assets/Abdulraheem_Daboul_CV.pdf" download>Download Resume</a>
      <a class="btn btn-secondary" href="https://github.com/dabou1" target="_blank" rel="noopener">GitHub</a>
      <a class="btn btn-secondary" href="https://www.linkedin.com/in/abdulraheem-daboul-a926b9247" target="_blank" rel="noopener">LinkedIn</a>
    </div>
  </div>
  <div class="hero-photo">
    <img src="assets/Profile.png" alt="Portrait of Abdulraheem Daboul">
  </div>
</section>
```

- [ ] **Step 2: Append hero styles to `styles.css`**

```css
.hero { display: flex; align-items: center; gap: 48px; padding-top: 64px; padding-bottom: 96px; }
.hero-text { flex: 1; }
.eyebrow { color: var(--color-accent); font-weight: 600; text-transform: uppercase; letter-spacing: 0.08em; font-size: 0.85rem; margin-bottom: 8px; }
.hero-text h1 { font-size: 3rem; margin-bottom: 8px; }
.hero-tagline { font-size: 1.25rem; color: var(--color-navy); margin-bottom: 16px; }
.hero-pitch { max-width: 480px; margin-bottom: 32px; }
.hero-ctas { display: flex; gap: 16px; flex-wrap: wrap; }
.hero-photo { flex-shrink: 0; }
.hero-photo img { width: 280px; height: 280px; object-fit: cover; border-radius: 50%; box-shadow: 0 8px 32px rgba(11, 37, 69, 0.15); }

@media (max-width: 768px) {
  .hero { flex-direction: column-reverse; text-align: center; padding-top: 32px; }
  .hero-photo img { width: 200px; height: 200px; }
  .hero-ctas { justify-content: center; }
}
```

- [ ] **Step 3: Verify in browser**

Reload `index.html`.

Expected:
- Hero shows "Hello, I'm" above "Abdulraheem Daboul", the tagline "AI & Data-Focused Software Developer", the one-line pitch, a circular photo of Profile.png, and 3 buttons.
- "Download Resume" button, when clicked, downloads `Abdulraheem_Daboul_CV.pdf` (does not navigate away).
- "GitHub" button opens `https://github.com/dabou1` in a new tab.
- "LinkedIn" button opens `https://www.linkedin.com/in/abdulraheem-daboul-a926b9247` in a new tab.
- At a narrow width (resize below 768px), photo moves above the text and buttons/text center-align.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add hero section"
```

---

### Task 3: About / Characteristics Section

**Files:**
- Modify: `index.html` (replace `<section id="about" class="container reveal"><!-- Task 3 --></section>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Consumes: `.tag`, `.tag-row` from Task 1.
- Produces: `.about-bio`, `.languages` classes.

- [ ] **Step 1: Replace the about section placeholder in `index.html`**

```html
<section id="about" class="container reveal">
  <h2>About</h2>
  <p class="about-bio">Fresh Computer Science graduate with hands-on project experience across AI model integration, backend API development, databases, and full-stack web systems. Built MedSight, a medical AI graduation project connecting deep learning models to a role-based web platform for diagnosis workflows. Completed an 8-week IT internship at AlMamlaka TV, gaining exposure to enterprise systems, Active Directory, virtualization, and monitoring.</p>
  <div class="tag-row">
    <span class="tag">Communication</span>
    <span class="tag">Teamwork</span>
    <span class="tag">Problem Solving</span>
    <span class="tag">Adaptability</span>
    <span class="tag">Fast Learning</span>
  </div>
  <p class="languages">Languages: Arabic (Native), English (Fluent)</p>
</section>
```

- [ ] **Step 2: Append about styles to `styles.css`**

```css
.about-bio { max-width: 720px; margin-bottom: 24px; font-size: 1.05rem; }
.languages { margin-top: 16px; color: rgba(26, 26, 26, 0.7); font-size: 0.9rem; }
```

- [ ] **Step 3: Verify in browser**

Reload `index.html` and scroll to the About section.

Expected:
- Heading "About" appears.
- Bio paragraph matches the text above verbatim.
- 5 pill-shaped tags render in a row (wrapping on narrow screens): Communication, Teamwork, Problem Solving, Adaptability, Fast Learning.
- Languages line appears below the tags.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add about/characteristics section"
```

---

### Task 4: Skills Section

**Files:**
- Modify: `index.html` (replace `<section id="skills" class="container reveal"><!-- Task 4 --></section>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Consumes: `.tag`, `.tag-mono`, `.tag-row` from Task 1.
- Produces: `.skill-group` class.

- [ ] **Step 1: Replace the skills section placeholder in `index.html`**

```html
<section id="skills" class="container reveal">
  <h2>Skills</h2>
  <div class="skill-group">
    <h3>Programming</h3>
    <div class="tag-row">
      <span class="tag tag-mono">Python</span>
      <span class="tag tag-mono">Java</span>
      <span class="tag tag-mono">C</span>
      <span class="tag tag-mono">SQL</span>
      <span class="tag tag-mono">JavaScript</span>
      <span class="tag tag-mono">PHP</span>
    </div>
  </div>
  <div class="skill-group">
    <h3>AI &amp; Data</h3>
    <div class="tag-row">
      <span class="tag tag-mono">Machine Learning</span>
      <span class="tag tag-mono">Deep Learning</span>
      <span class="tag tag-mono">Image Classification</span>
      <span class="tag tag-mono">Model Evaluation</span>
      <span class="tag tag-mono">Federated Learning Basics</span>
      <span class="tag tag-mono">Explainable AI</span>
      <span class="tag tag-mono">Data Cleaning &amp; Preparation</span>
      <span class="tag tag-mono">Basic Statistics</span>
    </div>
  </div>
  <div class="skill-group">
    <h3>Web &amp; Backend</h3>
    <div class="tag-row">
      <span class="tag tag-mono">Flask</span>
      <span class="tag tag-mono">REST APIs</span>
      <span class="tag tag-mono">React</span>
      <span class="tag tag-mono">Vite</span>
      <span class="tag tag-mono">Tailwind CSS</span>
      <span class="tag tag-mono">HTML</span>
      <span class="tag tag-mono">CSS</span>
      <span class="tag tag-mono">WordPress</span>
    </div>
  </div>
  <div class="skill-group">
    <h3>Databases</h3>
    <div class="tag-row">
      <span class="tag tag-mono">PostgreSQL</span>
      <span class="tag tag-mono">MySQL</span>
      <span class="tag tag-mono">SQLAlchemy</span>
      <span class="tag tag-mono">pgAdmin</span>
    </div>
  </div>
  <div class="skill-group">
    <h3>Cloud &amp; Data Platforms</h3>
    <div class="tag-row">
      <span class="tag tag-mono">AWS Cloud Foundations</span>
      <span class="tag tag-mono">AWS Data Engineering</span>
      <span class="tag tag-mono">Microsoft Azure Data Fundamentals</span>
    </div>
  </div>
  <div class="skill-group">
    <h3>IT &amp; Systems</h3>
    <div class="tag-row">
      <span class="tag tag-mono">Active Directory</span>
      <span class="tag tag-mono">Group Policy (GPO)</span>
      <span class="tag tag-mono">VMware Workstation</span>
      <span class="tag tag-mono">Windows 11 Deployment</span>
      <span class="tag tag-mono">File Server Concepts (FSRM)</span>
      <span class="tag tag-mono">PRTG</span>
      <span class="tag tag-mono">Nagios</span>
    </div>
  </div>
  <div class="skill-group">
    <h3>Developer Tools</h3>
    <div class="tag-row">
      <span class="tag tag-mono">VS Code</span>
      <span class="tag tag-mono">Visual Studio</span>
      <span class="tag tag-mono">Eclipse</span>
      <span class="tag tag-mono">Android Studio</span>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Append skills styles to `styles.css`**

```css
.skill-group { margin-bottom: 32px; }
.skill-group h3 { font-size: 1.1rem; margin-bottom: 4px; }
```

- [ ] **Step 3: Verify in browser**

Reload `index.html` and scroll to the Skills section.

Expected:
- 7 category headings render in this order: Programming, AI & Data, Web & Backend, Databases, Cloud & Data Platforms, IT & Systems, Developer Tools.
- Each category shows its tags in monospace font, visually distinct from the About section's tags (which use the body font).
- Tag rows wrap cleanly on a narrow browser width with no horizontal overflow.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add skills section"
```

---

### Task 5: Projects Section

**Files:**
- Modify: `index.html` (replace `<section id="projects" class="container reveal"><!-- Task 5 --></section>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Consumes: `.card`, `.tag`, `.tag-mono`, `.tag-row` from Task 1; `assets/medsight/*.png` files (already on disk per spec).
- Produces: `.project-featured`, `.project-featured-header`, `.project-subtitle`, `.project-summary`, `.project-bullets`, `.gallery`, `.project-grid`, `.project-card` classes.

- [ ] **Step 1: Replace the projects section placeholder in `index.html`**

```html
<section id="projects" class="container reveal">
  <h2>Projects</h2>
  <article class="project-featured card">
    <div class="project-featured-header">
      <h3>MedSight</h3>
      <p class="project-subtitle">AI-Powered Medical Disease Detection System &mdash; Graduation Project</p>
    </div>
    <p class="project-summary">Full-stack medical AI system for automated disease detection, patient workflows, and diagnosis reporting.</p>
    <ul class="project-bullets">
      <li>Integrated Python deep learning models with Flask backend APIs for image upload, prediction requests, diagnosis results, and report generation.</li>
      <li>Supported multiple AI specializations: eye disease, brain tumor, blood cancer, and chest cancer detection.</li>
      <li>Built role-based dashboards (Admin, Doctor, Nurse, Patient) with patient management, reports, and diagnosis history.</li>
      <li>Used PostgreSQL and SQLAlchemy to manage users, patients, diagnosis reports, and model metrics.</li>
      <li>Applied federated learning and Explainable AI concepts for privacy-aware collaboration and interpretability.</li>
    </ul>
    <div class="tag-row">
      <span class="tag tag-mono">Python</span>
      <span class="tag tag-mono">Flask</span>
      <span class="tag tag-mono">React</span>
      <span class="tag tag-mono">Vite</span>
      <span class="tag tag-mono">Tailwind CSS</span>
      <span class="tag tag-mono">PostgreSQL</span>
      <span class="tag tag-mono">SQLAlchemy</span>
      <span class="tag tag-mono">PyTorch</span>
      <span class="tag tag-mono">JWT Authentication</span>
    </div>
    <div class="gallery">
      <img src="assets/medsight/login.png" alt="MedSight login screen" loading="lazy">
      <img src="assets/medsight/docDash.png" alt="Doctor diagnosis workspace with patient selection and image upload" loading="lazy">
      <img src="assets/medsight/Result.png" alt="Diagnosis result with confidence score and recommendations" loading="lazy">
      <img src="assets/medsight/XAI.png" alt="Explainable AI overlay highlighting scan regions" loading="lazy">
      <img src="assets/medsight/admin.png" alt="Admin dashboard with user management" loading="lazy">
      <img src="assets/medsight/adminAdd.png" alt="Admin add-user modal with role-based email logic" loading="lazy">
      <img src="assets/medsight/modelResults.png" alt="Local AI model test metrics" loading="lazy">
      <img src="assets/medsight/modelResults2.png" alt="Federated AI model test metrics" loading="lazy">
      <img src="assets/medsight/nurse.png" alt="Nurse patient records view" loading="lazy">
      <img src="assets/medsight/nurse2.png" alt="Nurse add-patient form" loading="lazy">
      <img src="assets/medsight/nurse3.png" alt="Nurse dashboard overview" loading="lazy">
      <img src="assets/medsight/patient.png" alt="Patient medical reports view" loading="lazy">
      <img src="assets/medsight/patientPDF.png" alt="Patient shared report detail" loading="lazy">
    </div>
  </article>
  <div class="project-grid">
    <article class="card project-card">
      <h3>Java Reservation System</h3>
      <p>Console-based reservation system built with core OOP concepts: classes, encapsulation, inheritance, and application logic.</p>
      <div class="tag-row"><span class="tag tag-mono">Java</span><span class="tag tag-mono">OOP</span></div>
    </article>
    <article class="card project-card">
      <h3>Full-Stack CRUD Website</h3>
      <p>Full-stack website with HTML, CSS, JavaScript, PHP, and MySQL, including full CRUD operations.</p>
      <div class="tag-row"><span class="tag tag-mono">HTML</span><span class="tag tag-mono">CSS</span><span class="tag tag-mono">JavaScript</span><span class="tag tag-mono">PHP</span><span class="tag tag-mono">MySQL</span></div>
    </article>
    <article class="card project-card">
      <h3>Console-Based C Games</h3>
      <p>Hangman and Guess the Number, built in C to strengthen core programming fundamentals.</p>
      <div class="tag-row"><span class="tag tag-mono">C</span></div>
    </article>
    <article class="card project-card">
      <h3>University Team Projects</h3>
      <p>Team-based university projects on event planning and product ideation.</p>
      <div class="tag-row"><span class="tag tag-mono">Teamwork</span><span class="tag tag-mono">Product Ideation</span></div>
    </article>
  </div>
</section>
```

- [ ] **Step 2: Append project styles to `styles.css`**

```css
.project-featured { margin-bottom: 40px; }
.project-featured-header { margin-bottom: 8px; }
.project-subtitle { color: rgba(26, 26, 26, 0.6); font-style: italic; margin-bottom: 16px; }
.project-summary { margin-bottom: 16px; font-weight: 500; }
.project-bullets { margin: 0 0 20px 20px; }
.project-bullets li { margin-bottom: 8px; }
.gallery {
  display: flex;
  gap: 16px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  padding: 20px 0 8px;
  margin-top: 24px;
}
.gallery img {
  flex: 0 0 auto;
  width: 320px;
  border-radius: 8px;
  scroll-snap-align: start;
  box-shadow: 0 4px 16px rgba(11, 37, 69, 0.1);
}
.project-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; margin-top: 32px; }
.project-card h3 { font-size: 1.1rem; margin-bottom: 8px; }
.project-card p { margin-bottom: 12px; color: rgba(26, 26, 26, 0.75); }

@media (max-width: 768px) {
  .project-grid { grid-template-columns: 1fr; }
}
```

- [ ] **Step 3: Verify in browser**

Reload `index.html` and scroll to the Projects section.

Expected:
- MedSight card renders first, full-width, with title, subtitle, summary, 5 bullets, 9 monospace tech tags, and a horizontally-scrollable strip of 13 images.
- Dragging/scrolling the image strip horizontally snaps each image into place; no broken image icons (confirms all 13 `assets/medsight/*.png` paths resolve).
- Below MedSight, 4 smaller project cards render in a 2-column grid (Java Reservation System, Full-Stack CRUD Website, Console-Based C Games, University Team Projects).
- At a narrow width (below 768px), the 4 cards stack into a single column.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add projects section with MedSight gallery and smaller project cards"
```

---

### Task 6: Experience Section

**Files:**
- Modify: `index.html` (replace `<section id="experience" class="container reveal"><!-- Task 6 --></section>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Produces: `.timeline`, `.timeline-item`, `.timeline-item-compact`, `.timeline-header`, `.timeline-meta` classes.

- [ ] **Step 1: Replace the experience section placeholder in `index.html`**

```html
<section id="experience" class="container reveal">
  <h2>Experience</h2>
  <div class="timeline">
    <article class="timeline-item">
      <div class="timeline-header">
        <h3>IT Department Intern &mdash; AlMamlaka TV</h3>
        <p class="timeline-meta">Jul 2025 &ndash; Sep 2025 &middot; Amman, Jordan</p>
      </div>
      <ul>
        <li>Worked with Active Directory (OUs, users, groups, domain joining, delegated admin tasks).</li>
        <li>Configured Group Policy Objects for password policies, access restrictions, and mapped drives/printers.</li>
        <li>Gained hands-on experience with VMware Workstation, Windows Sandbox, VM creation, cloning, and snapshots.</li>
        <li>Practiced Windows 11 deployment: BIOS updates, formatting, driver installation, hardware verification.</li>
        <li>Supported file/print server concepts including NTFS permissions, shared folders, and FSRM quotas.</li>
        <li>Used PRTG and Nagios to monitor device status, alerts, and network/system performance trends.</li>
      </ul>
    </article>
    <article class="timeline-item timeline-item-compact">
      <div class="timeline-header">
        <h3>Front Desk / Cashier &mdash; Work and Travel Program, USA</h3>
        <p class="timeline-meta">Jun 2024 &ndash; Sep 2024</p>
      </div>
      <ul>
        <li>Worked in a customer-facing role in a fast-paced international environment for four months.</li>
        <li>Strengthened English communication, teamwork, adaptability, and time management skills.</li>
      </ul>
    </article>
  </div>
</section>
```

- [ ] **Step 2: Append experience styles to `styles.css`**

```css
.timeline-item { border-left: 3px solid var(--color-accent); padding-left: 24px; margin-bottom: 40px; }
.timeline-header h3 { font-size: 1.2rem; margin-bottom: 4px; }
.timeline-meta { color: rgba(26, 26, 26, 0.6); font-size: 0.9rem; margin-bottom: 12px; }
.timeline-item ul { margin-left: 20px; }
.timeline-item li { margin-bottom: 6px; }
.timeline-item-compact { opacity: 0.85; }
```

- [ ] **Step 3: Verify in browser**

Reload `index.html` and scroll to the Experience section.

Expected:
- AlMamlaka TV entry renders first with all 6 bullets, a left accent border, and the date/location line "Jul 2025 – Sep 2025 · Amman, Jordan".
- Work and Travel entry renders below it with 2 bullets, visually lighter (slightly faded via `opacity: 0.85`) than the AlMamlaka entry.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add experience timeline section"
```

---

### Task 7: Education & Certifications Section

**Files:**
- Modify: `index.html` (replace `<section id="education" class="container reveal"><!-- Task 7 --></section>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Consumes: `.card`, `.timeline-meta` from earlier tasks.
- Produces: `.education-card`, `.cert-list` classes.

- [ ] **Step 1: Replace the education section placeholder in `index.html`**

```html
<section id="education" class="container reveal">
  <h2>Education &amp; Certifications</h2>
  <div class="card education-card">
    <h3>Bachelor of Computer Science</h3>
    <p class="timeline-meta">Applied Science Private University, Amman, Jordan &middot; 2026</p>
  </div>
  <ul class="cert-list">
    <li>IBM SkillsBuild &mdash; Artificial Intelligence Fundamentals (2026)</li>
    <li>Microsoft Certified &mdash; Azure Data Fundamentals (2026)</li>
    <li>AWS Academy Graduate &mdash; Data Engineering (40 hrs, 2026) &amp; Cloud Foundations (20 hrs, 2026)</li>
    <li>Cisco Networking Academy &mdash; Data Analytics Essentials (2026)</li>
    <li>LinkedIn Learning &mdash; What Is Generative AI? (2026)</li>
    <li>Google/Coursera &mdash; Foundations: Data, Data, Everywhere (2024)</li>
  </ul>
</section>
```

- [ ] **Step 2: Append education styles to `styles.css`**

```css
.education-card { margin-bottom: 24px; }
.cert-list { margin-left: 20px; }
.cert-list li { margin-bottom: 10px; }
```

- [ ] **Step 3: Verify in browser**

Reload `index.html` and scroll to the Education & Certifications section.

Expected:
- Degree card shows "Bachelor of Computer Science" and "Applied Science Private University, Amman, Jordan · 2026".
- 6 certifications list below it in the exact order given above.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add education and certifications section"
```

---

### Task 8: Contact / Footer Section

**Files:**
- Modify: `index.html` (replace `<footer id="contact" class="container"><!-- Task 8 --></footer>`)
- Modify: `styles.css` (append)

**Interfaces:**
- Consumes: `.btn`, `.btn-primary` from Task 1.
- Produces: `.contact-links`, `.copyright` classes, and `<span id="year">` element that Task 9's JS fills in.

- [ ] **Step 1: Replace the footer placeholder in `index.html`**

```html
<footer id="contact" class="container">
  <h2>Contact</h2>
  <div class="contact-links">
    <a href="mailto:abooddaboul69@gmail.com">abooddaboul69@gmail.com</a>
    <a href="https://www.linkedin.com/in/abdulraheem-daboul-a926b9247" target="_blank" rel="noopener">LinkedIn</a>
    <a href="https://github.com/dabou1" target="_blank" rel="noopener">GitHub</a>
    <a class="btn btn-primary" href="assets/Abdulraheem_Daboul_CV.pdf" download>Download Resume</a>
  </div>
  <p class="copyright">&copy; <span id="year"></span> Abdulraheem Daboul</p>
</footer>
```

- [ ] **Step 2: Append footer styles to `styles.css`**

```css
footer { padding: 96px 0 48px; text-align: center; }
.contact-links { display: flex; justify-content: center; gap: 24px; flex-wrap: wrap; margin: 24px 0 32px; align-items: center; }
.copyright { color: rgba(26, 26, 26, 0.5); font-size: 0.85rem; }
```

- [ ] **Step 3: Verify in browser**

Reload `index.html` and scroll to the bottom.

Expected:
- "Contact" heading, followed by email/LinkedIn/GitHub links and a "Download Resume" button, all centered.
- Copyright line renders as "© Abdulraheem Daboul" (the year span is empty until Task 9 fills it in via JS — that's expected at this point).
- Clicking the email link opens the default mail client addressed to `abooddaboul69@gmail.com`.

- [ ] **Step 4: Commit**

```bash
git add index.html styles.css
git commit -m "Add contact/footer section"
```

---

### Task 9: JS Interactivity

**Files:**
- Modify: `script.js` (replace stub body)

**Interfaces:**
- Consumes: `.nav-toggle`, `.nav-links`, section/footer `id` attributes, `.reveal` class, `#year` element — all produced in Tasks 1–8.
- Produces: no new DOM/CSS hooks for later tasks (this is the last content task before polish).

- [ ] **Step 1: Replace `script.js` stub with full interactivity**

```js
document.addEventListener('DOMContentLoaded', () => {
  const navToggle = document.querySelector('.nav-toggle');
  const navLinks = document.querySelector('.nav-links');

  navToggle.addEventListener('click', () => {
    const isOpen = navLinks.classList.toggle('open');
    navToggle.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
  });

  navLinks.querySelectorAll('a').forEach((link) => {
    link.addEventListener('click', () => {
      navLinks.classList.remove('open');
      navToggle.setAttribute('aria-expanded', 'false');
    });
  });

  const navLinkMap = new Map();
  navLinks.querySelectorAll('a').forEach((link) => {
    navLinkMap.set(link.getAttribute('href').slice(1), link);
  });

  const navObserver = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      const link = navLinkMap.get(entry.target.id);
      if (!link) return;
      if (entry.isIntersecting) {
        navLinks.querySelectorAll('a').forEach((a) => a.classList.remove('active'));
        link.classList.add('active');
      }
    });
  }, { rootMargin: '-40% 0px -55% 0px', threshold: 0 });

  document.querySelectorAll('section[id], footer[id]').forEach((section) => {
    navObserver.observe(section);
  });

  const revealObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });

  document.querySelectorAll('.reveal').forEach((el) => revealObserver.observe(el));

  const yearEl = document.getElementById('year');
  if (yearEl) yearEl.textContent = new Date().getFullYear();
});
```

- [ ] **Step 2: Verify mobile nav toggle**

Reload `index.html`, resize the browser below 768px wide.

Expected:
- Clicking the hamburger icon expands the nav links list below the header.
- Clicking any link in the expanded menu scrolls to that section and closes the menu automatically.

- [ ] **Step 3: Verify scroll-spy active link**

At full desktop width, scroll slowly down the page.

Expected:
- The nav link corresponding to the section currently in view gains the `active` class (visually: teal text and underline) as you scroll past About, Skills, Projects, Experience, Education, Contact.

- [ ] **Step 4: Verify scroll-reveal animation**

Reload the page and scroll down slowly.

Expected:
- Each section (About, Skills, Projects, Experience, Education) fades in and slides up slightly the first time it enters the viewport, rather than being visible immediately on load. The Hero section is visible immediately (it is not marked `.reveal`).

- [ ] **Step 5: Verify footer year**

Look at the footer.

Expected:
- The copyright line now reads "© 2026 Abdulraheem Daboul" (or whatever the current year is), no longer blank.

- [ ] **Step 6: Commit**

```bash
git add script.js
git commit -m "Add nav toggle, scroll-spy, scroll-reveal, and dynamic footer year"
```

---

### Task 10: Responsive Polish Pass

**Files:**
- Modify: `styles.css` (targeted fixes only, no new sections)

**Interfaces:**
- Consumes: all classes from Tasks 1–9. Produces nothing new — this task only fixes issues found during verification.

- [ ] **Step 1: Check each breakpoint in the browser devtools responsive mode**

Test at these widths: 375px (small phone), 768px (tablet/nav breakpoint), 1024px (small laptop), 1440px (desktop).

At each width, check:
- No horizontal scrollbar on the page itself (the MedSight `.gallery` is allowed to scroll horizontally within its own container — that's by design).
- Hero text/photo layout is readable, no overlapping elements.
- Skills tag rows wrap without cutting off text.
- Project grid is 2-column above 768px, 1-column at/below it.
- Nav hamburger appears at/below 768px, full nav links above it.

- [ ] **Step 2: Fix any issues found**

If the page body scrolls horizontally, add this safeguard to `styles.css` (append if not already effectively covered):

```css
body { overflow-x: hidden; }
```

If any other specific overlap/wrapping issue is found during Step 1, fix it directly in the relevant existing CSS rule from the section task that introduced it — do not add new one-off classes.

- [ ] **Step 3: Re-verify the fixed breakpoint(s)**

Repeat Step 1's checklist at the specific width(s) where issues were found, confirming they're resolved.

- [ ] **Step 4: Commit**

```bash
git add styles.css
git commit -m "Fix responsive layout issues found in cross-breakpoint review"
```

(If Step 1 finds no issues at any breakpoint, skip Steps 2–4 — nothing to commit.)

---

### Task 11: GitHub Pages Deployment Prep

**Files:**
- Create: `README.md`
- Create: `.gitignore`

**Interfaces:**
- None — this is the final packaging task, not consumed by anything else.

- [ ] **Step 1: Create `.gitignore`**

```
.DS_Store
Thumbs.db
```

- [ ] **Step 2: Create `README.md`**

```markdown
# Abdulraheem Daboul — Portfolio

Single-page personal portfolio site. Plain HTML/CSS/JS, no build step.

## Local preview

Open `index.html` directly in a browser, or serve it locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment (GitHub Pages)

1. Push this repository to GitHub.
2. In the repo's Settings → Pages, set the source to the `main` branch, root folder.
3. The site will be published at `https://<username>.github.io/<repo-name>/`.
```

- [ ] **Step 3: Verify files**

Confirm `README.md` and `.gitignore` exist at the project root and `README.md` renders correctly as markdown (view it in an editor's markdown preview or on GitHub after pushing).

- [ ] **Step 4: Commit**

```bash
git add README.md .gitignore
git commit -m "Add README and gitignore for GitHub Pages deployment"
```

- [ ] **Step 5: Push and enable GitHub Pages (manual — requires your confirmation)**

This step is **not** run automatically as part of plan execution. When you're ready to go live:

1. Create a new repository on GitHub (or choose an existing one).
2. Confirm with the assistant before running: `git remote add origin <your-repo-url>`, `git push -u origin master` (rename to `main` first with `git branch -m master main` if you want to match GitHub's default).
3. Enable GitHub Pages in the repo's Settings → Pages as described in `README.md`.

Pushing to a remote and creating a public-facing site are visible, hard-to-reverse actions — do this deliberately when you're ready, not as an automatic last step of the plan.

---

## Post-Plan Checklist

- [ ] All 7 sections render with the correct content from the spec.
- [ ] Mobile nav, scroll-spy, and scroll-reveal all work as verified in Task 9.
- [ ] No horizontal page scroll at any tested breakpoint.
- [ ] Resume download, GitHub link, LinkedIn link, and email link all work.
- [ ] Ready to push to GitHub and enable Pages whenever you choose (Task 11, Step 5).
