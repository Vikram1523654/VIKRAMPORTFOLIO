# ROLE
You are a senior front-end developer and visual designer. Build a complete, working portfolio website for the person below. Deliver full code, not mockups or snippets.

# PERSON AND GOAL
Vikram R: MCA student (in progress), BCA graduate, college Rover/Scout leader, based in Attur / Salem, Tamil Nadu. Languages: English, Tamil.
Targeting entry-level roles in Global Capability Centers (GCCs), data analytics, and software/web development.
A recruiter must understand who he is, what he built, and how to contact him within 30 seconds.

# STACK
- Plain HTML, CSS, vanilla JavaScript. Static, no build step, no backend, deployable on GitHub Pages.
- Files: index.html, styles.css, script.js, data.js (all editable content), README.md.
- No UI kits, templates, jQuery, or heavy animation or 3D libraries.

# DESIGN CONCEPT: "THE ARCHIVE DESK"
Inspired by the mood of the OBSCURA interactive studio website (Dribbble, by Bato): deep shadows, analog texture, contact sheets, an old CRT computer. Make an original design. Do not copy its assets, branding, or layout. Translate the mood into a calm technical archive:
- Hero: a dimly lit desk scene drawn in CSS/SVG with 4 clickable objects: CRT monitor (Projects), index-card box (Skills), Scout logbook (Scouting), manuscript (Research). Each has a visible text label and is a real link.
- Projects: a contact-sheet grid of numbered frames. Selecting one expands its technical notes.
- CRT monitor: shows a short, static, terminal-style profile summary.
- Dark theme = "darkroom" (near-black, warm off-white text, one amber accent). Light theme = "paper dossier". Toggle remembers the choice and respects the system setting.
- Typography: serif headings, clean sans body, monospace for labels. Load Noto Serif Tamil / Noto Sans Tamil, set lang="ta" on Tamil text, never letter-space Tamil.
- Restraint: subtle grain and scanlines only. No flashing or continuous flicker, no sound, no scroll-jacking, no custom cursor, no loading screen. Honor prefers-reduced-motion.
- All text and navigation must be usable without touching the desk scene.

# VOICE
Direct, grounded, zero fluff. No "rockstar", "ninja", "passionate", "guru".

# NAVIGATION
Hero, Projects, Skills, Scouting, Research, Resume/Contact.

# CONTENT

## 1. Hero
- Name: Vikram R
- Headline: MCA Student | Software, Data & Web Foundations | Rover Scout Leader
- Write a 2-sentence positioning statement: structured training readiness, debugging discipline, community leadership.
- Buttons: View Technical Projects, View/Download CV [CV_LINK], GitHub/Contact.
- Metadata strip: Location, Education, Languages.

## 2. Projects
Filters: All, Web & DB, Data & AI, Java/Systems.
Each card: Problem, Stack, Architecture/Role, Status badge, Evidence type (Live code / Screenshots / Report / Demo), Repo and Demo placeholders.
Summaries are max 3 lines; DB schema and methodology go in expandable notes.
1. Bank & Library Management System (BLMS / blmsdb_v2): PHP, MySQL, CRUD, relational schema, guide-demo readiness.
2. Wedding Web Project: PHP, MySQL, front-end web build.
3. Hotel Management System: academic project report and system flow.
4. Data Science & Analytics Lab Works: Python, NumPy, Pandas, SciPy, Matplotlib/Seaborn, K-Means, ARIMA. Coursework highlights: Big Data (HDFS, Apache Hive), Computer Vision (segmentation, Harris corner, SIFT).
5. Core Java Foundations: internship report and OOP implementations.
6. AI for Earth Observation (NPTEL/SWAYAM): course completion summary.

Allowed badges only: "Deployed", "Academic / Demo", "In Progress", "Report / Deck". Never mark anything "Deployed" without a real URL. Show badges as text, not color alone.

## 3. Scouting, Rovering & Campus Leadership
- Rover Crew participation and event execution: tree plantation, water conservation, campus rallies/seminars, IQAC/IKS wellness workshops.
- Digital wellbeing facilitation (WAGGGS Surf Smart 2.0 sessions) and JOTA-JOTI participation.
- Poster/certificate editing and event documentation workflows.

## 4. Research, Writing & Cultural Work
- Bilingual/Tamil academic writing referencing Sangam and post-Sangam works (Thirukkural, Silappatikaram).
- Multi-disciplinary Tamil research paper.
- 30-slide Sangam flora research deck/document with citations, historical context, locations.
Do not invent quotations, verses, or citations.

## 5. Skills (grouped by depth: "Used in projects", "Coursework", "Familiar")
- Languages & Web: PHP, MySQL, Python, Django, Java (Core), SQL, HTML/CSS/JS.
- Data & Systems: Pandas, NumPy, SciPy, Matplotlib, Seaborn, NoSQL/Firestore basics, Linux dual-boot and shell scripting, Windows troubleshooting.
- Tools & Ops: Git/GitHub, MS Office (Excel, Word with Unicode Tamil, PowerPoint), data recovery familiarity.
Place a skill in "Used in projects" only if a project above lists it. No percentage bars or star ratings.

## 6. How to Verify
List the items to be supplied: GitHub and live URLs, BCA/MCA transcripts, certificate IDs, 2 references (academic guide, Rover/Scout leader). Do not publish reference phone numbers or emails; say "available on request".

## 7. Contact
- Email with copy button [EMAIL], GitHub [GITHUB_URL], LinkedIn [LINKEDIN_URL].
- Form (name, email, organisation, message) that opens a prefilled mailto link. Say clearly that it opens the visitor's email app.
- Note for GCC/campus recruiters: interview availability [AVAILABILITY] and which demos are ready [DEMO_STATUS].

# QUALITY REQUIREMENTS
- Designed for desktop/laptop first (1366x768 and up), fully responsive down to 360px. No app-style bottom bars or swipe gimmicks.
- Semantic HTML, skip link, visible focus states, full keyboard use, WCAG AA contrast in both themes.
- Fast: SVG/CSS visuals, lazy-loaded images, minimal JavaScript. Core content readable with JavaScript off (so put it in index.html; use data.js only for project details and links).
- Print stylesheet: a separate clean resume layout, white background, black text, 1-2 A4 pages, no desk scene, filters, or form.
- SEO basics: title, meta description, Open Graph tags.

# HONESTY RULES
Do not invent metrics, placements, testimonials, dates, marks, features, schemas, URLs, or certificate IDs. Where information is missing, show a clearly marked [TODO] and list every one in the README.

# PROCESS
1. Briefly state the design plan (colors, fonts, layout).
2. Output every file in full.
3. End with the [TODO] list and a test checklist: keyboard, both themes, Tamil rendering, print preview, 1366x768, mobile.
