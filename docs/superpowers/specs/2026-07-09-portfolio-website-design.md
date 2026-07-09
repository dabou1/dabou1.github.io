# Portfolio Website — Design Spec

**Date:** 2026-07-09
**Owner:** Abdulraheem Daboul

## Purpose

A single-page personal portfolio site for Abdulraheem Daboul, a fresh Computer
Science graduate targeting Software Development / AI / Data Analyst
internships and entry-level roles. Primary audience is recruiters and hiring
managers. The site should establish credibility quickly: prior experience,
technical skills, a flagship project, and a clear path to resume/contact.

## Audience & Goal

- **Audience:** recruiters and hiring managers.
- **Goal:** convince them to read the resume / reach out, via a fast,
  credible, easy-to-scan page.
- **Target roles:** Software Development, AI, Data Analyst internships/entry
  roles (per CV title: "AI & Data Analyst Intern | Software Developer Intern
  | Computer Science Graduate").

## Tech Approach

Plain HTML/CSS/JS — no framework, no build step.

- `index.html` — single page, all sections.
- `styles.css` — one stylesheet.
- `script.js` — small: mobile nav toggle, active-nav-link-on-scroll,
  smooth scroll, scroll-reveal fade/slide-in.
- `/assets` — resume PDF, profile photo, MedSight screenshots, any icons.

**Why:** the content is static and doesn't need client-side state or
routing. Plain HTML/CSS/JS loads instantly and deploys to GitHub Pages with
zero configuration — appropriate for a resume-adjacent site whose main job
is to load fast and look polished.

**Hosting:** GitHub Pages.

## Site Structure

Single scrolling page with a sticky top nav (links jump/smooth-scroll to
sections). Section order:

1. **Hero**
2. **About / Characteristics**
3. **Skills**
4. **Projects**
5. **Experience**
6. **Education & Certifications**
7. **Contact / Footer**

Nav collapses to a hamburger menu below ~768px.

## Section Content

### 1. Hero

- Name: **Abdulraheem Daboul**
- Title/tagline: "AI & Data-Focused Software Developer"
- One-line pitch, e.g.: "Computer Science graduate building full-stack
  systems and AI-powered applications."
- CTA buttons: **Resume (download)**, **GitHub**, **LinkedIn**
- Profile photo (to be provided by user before launch — placeholder until
  then)

### 2. About / Characteristics

- Short bio adapted from the CV's Professional Profile paragraph:
  > Fresh Computer Science graduate with hands-on project experience across
  > AI model integration, backend API development, databases, and full-stack
  > web systems. Built MedSight, a medical AI graduation project connecting
  > deep learning models to a role-based web platform for diagnosis
  > workflows. Completed an 8-week IT internship at AlMamlaka TV, gaining
  > exposure to enterprise systems, Active Directory, virtualization, and
  > monitoring.
- Characteristics/traits shown as a row of tags: **Communication, Teamwork,
  Problem Solving, Adaptability, Fast Learning**.
- Languages: Arabic (Native), English (Fluent) — small line item here or in
  the footer.

### 3. Skills

Grouped pill/tag rows:

- **Programming:** Python, Java, C, SQL, JavaScript, PHP
- **AI & Data:** Machine Learning, Deep Learning, Image Classification,
  Model Evaluation, Federated Learning Basics, Explainable AI, Data Cleaning
  & Preparation, Basic Statistics
- **Web & Backend:** Flask, REST APIs, React, Vite, Tailwind CSS, HTML, CSS,
  WordPress
- **Databases:** PostgreSQL, MySQL, SQLAlchemy, pgAdmin
- **Cloud & Data Platforms:** AWS Cloud Foundations, AWS Data Engineering,
  Microsoft Azure Data Fundamentals
- **IT & Systems:** Active Directory, Group Policy (GPO), VMware Workstation,
  Windows 11 Deployment, File Server Concepts (FSRM), PRTG, Nagios
- **Developer Tools:** VS Code, Visual Studio, Eclipse, Android Studio

### 4. Projects

**Flagship — MedSight (large featured card):**

- **Name:** MedSight — AI-Powered Medical Disease Detection System
  (Graduation Project)
- **Summary:** Full-stack medical AI system for automated disease detection,
  patient workflows, and diagnosis reporting.
- **Bullets:**
  - Integrated Python deep learning models with Flask backend APIs for image
    upload, prediction requests, diagnosis results, and report generation.
  - Supported multiple AI specializations: eye disease, brain tumor, blood
    cancer, and chest cancer detection.
  - Built role-based dashboards (Admin, Doctor, Nurse, Patient) with patient
    management, reports, and diagnosis history.
  - Used PostgreSQL and SQLAlchemy to manage users, patients, diagnosis
    reports, and model metrics.
  - Applied federated learning and Explainable AI concepts for
    privacy-aware collaboration and interpretability.
- **Tech tags:** Python, Flask, React, Vite, Tailwind CSS, PostgreSQL,
  SQLAlchemy, PyTorch, JWT Authentication
- **Images:** screenshot gallery/carousel using the provided UI shots —
  login screen, Doctor diagnosis workspace, Explainable AI overlay modal,
  Admin dashboard + model test metrics, Nurse patient records, Patient
  reports view. (Files to be added to `/assets/medsight/` before launch.)
- No live repo link yet (not currently in a public GitHub repo) — omit the
  "View Code" button for this project, or link to GitHub profile generally.

**Additional projects (compact cards, no images needed):**

1. Java reservation system — OOP concepts (classes, encapsulation,
   inheritance, application logic).
2. Full-stack website — HTML, CSS, JavaScript, PHP, MySQL, CRUD operations.
3. Console-based C games (Hangman, Guess the Number) — core programming
   fundamentals.
4. Team-based university projects — event planning and product ideation.

### 5. Experience

Two-entry timeline, most recent first:

**AlMamlaka TV — IT Department Intern** — Jul 2025 – Sep 2025, Amman, Jordan
- Worked with Active Directory (OUs, users, groups, domain joining,
  delegated admin tasks).
- Configured Group Policy Objects for password policies, access
  restrictions, and mapped drives/printers.
- Gained hands-on experience with VMware Workstation, Windows Sandbox, VM
  creation, cloning, and snapshots.
- Practiced Windows 11 deployment: BIOS updates, formatting, driver
  installation, hardware verification.
- Supported file/print server concepts including NTFS permissions, shared
  folders, and FSRM quotas.
- Used PRTG and Nagios to monitor device status, alerts, and network/system
  performance trends.

**Work and Travel Program — USA, Front Desk / Cashier** — Jun 2024 – Sep 2024
- Worked in a customer-facing role in a fast-paced international
  environment for four months.
- Strengthened English communication, teamwork, adaptability, and time
  management skills.

(Shown briefly relative to the IT internship — fewer bullets, smaller
visual weight.)

### 6. Education & Certifications

**Bachelor of Computer Science** — Applied Science Private University,
Amman, Jordan (2026)

Certifications:
- IBM SkillsBuild — Artificial Intelligence Fundamentals (2026)
- Microsoft Certified — Azure Data Fundamentals (2026)
- AWS Academy Graduate — Data Engineering (40 hrs, 2026) & Cloud
  Foundations (20 hrs, 2026)
- Cisco Networking Academy — Data Analytics Essentials (2026)
- LinkedIn Learning — What Is Generative AI? (2026)
- Google/Coursera — Foundations: Data, Data, Everywhere (2024)

### 7. Contact / Footer

- Email: abooddaboul69@gmail.com
- LinkedIn: https://www.linkedin.com/in/abdulraheem-daboul-a926b9247
- GitHub: https://github.com/dabou1
- Resume: downloadable PDF button (`/assets/Abdulraheem_Daboul_CV.pdf`)
- Copyright line.

## Visual Design System

- **Direction:** light, clean, technical-editorial. Recruiter-safe with a
  restrained technical accent (not full dark-mode/terminal styling).
- **Palette:**
  - Background: off-white `#FAFAF8`
  - Text: near-black ink `#1A1A1A`
  - Headings/accent structure: deep navy `#0B2545`
  - Accent (links, buttons, tag highlights, hover states): teal `#0FA3A3`
- **Typography:**
  - Body/headings: clean humanist sans (Inter or system-ui stack)
  - Tech-stack tags/small labels: monospace (JetBrains Mono), used sparingly
- **Layout:**
  - Max content width ~1100px
  - Card-based project/skill blocks, soft shadows, subtle border-radius
  - No gradients, no heavy visual effects
- **Motion:**
  - Subtle fade/slide-in on scroll per section
  - Smooth-scroll nav
  - Hover lift on cards/buttons
- **Responsive:**
  - Mobile-first
  - Nav collapses to hamburger menu below ~768px
  - Project cards stack to a single column on small screens

## Assets (in place)

All assets are saved under `/assets`:

- Profile photo: `assets/Profile.png`
- Resume PDF: `assets/Abdulraheem_Daboul_CV.pdf`
- MedSight screenshots: `assets/medsight/` —
  `login.png` (login screen), `docDash.png` (doctor diagnosis workspace),
  `Result.png` (diagnosis result), `XAI.png` (Explainable AI overlay),
  `admin.png` (admin dashboard), `adminAdd.png` (admin add-user modal),
  `modelResults.png` / `modelResults2.png` (model test metrics, local vs.
  federated), `nurse.png` / `nurse2.png` / `nurse3.png` (nurse patient
  records / add patient), `patient.png` / `patientPDF.png` (patient reports
  view).

## Out of Scope (for this version)

- Multi-page routing / separate URLs per section
- Dark mode toggle
- CMS or dynamic backend of any kind
- Blog or additional content types beyond what's listed above
- Live "View Code" link for MedSight (not in a public repo yet)
