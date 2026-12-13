# BrightPath Academy — Online Course & Coaching Platform

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-111318?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-C8F04B?style=flat-square)

A dark, editorial online-course and coaching platform built as a single self-contained web app. BrightPath Academy presents a complete learning product — marketing home page, searchable course catalogue, course detail and lesson player, scored quiz, student dashboard, and 1-to-1 coaching booking — with state that persists in the browser.

> Portfolio demo project. Course, learner and pricing data shown in the interface is sample content created for demonstration.

## Live demo

GitHub Pages link to be added after publish.

To publish: repository **Settings → Pages → Build and deployment → Deploy from a branch**, select the `main` branch and the root folder, then add the generated Pages URL here and in the repository About section.

## Screenshots

### Home

![BrightPath Academy home page](screenshots/01-home.png)

### Course catalogue

![BrightPath Academy course catalogue with search and filters](screenshots/02-courses.png)

### Course detail and lesson player

![BrightPath Academy learn page with curriculum and lesson player](screenshots/03-learn.png)

### Student dashboard

![BrightPath Academy student dashboard and progress console](screenshots/04-dashboard.png)

### Mobile home

<img src="screenshots/05-mobile-home.png" alt="BrightPath Academy mobile home page" width="320">

## Features

### Home

- Editorial dark hero with course search that jumps into the catalogue with results
- Coded student-console preview with course progress, study chart and live-class card
- Animated learner, course, rating and completion statistics
- Numbered category index that filters the catalogue by track
- Featured courses, learning process, coaching, testimonials, pricing and FAQ sections
- Monthly/yearly pricing toggle with prices and billing notes updated in place
- Newsletter form with validation and success state

### Course catalogue

- 9 courses across Web Design, WordPress, Freelancing, Marketing, Business and Data
- Live search across course titles, skills and instructors
- Track, level and sort controls that work together, with a live result count
- Sort by popularity, rating, price low to high, and price high to low
- Course rows with code, level, rating, lesson count, duration, students and pricing
- Wishlist toggles and enrolment actions persisted in `localStorage`
- Clear empty state with a reset-filters action

### Course detail and learning

- Featured course: **WordPress Website Mastery** — 42 lessons across 5 modules
- Curriculum accordion with lesson durations, preview lessons and completion states
- Lesson player panel with play/pause state and progress bar
- **Mark complete** advances the lesson and synchronises progress across the hero console, dashboard and certificates
- Interactive 4-question quiz with answer checking, score, feedback, retake and saved best score
- Star-filtered reviews, instructor profile and syllabus outcomes
- Live certificate preview — typing a name updates the certificate, header and avatar
- Validated checkout modal; successful enrolment updates the course and dashboard state

### Dashboard and coaching

- Student console with overall progress ring, enrolled courses and completed-lesson count
- My Courses rows with per-course progress and continue actions
- Weekly study chart, achievement badges and a live-class countdown
- 1-to-1 coaching booking with coach, date, time and topic validation
- Booking confirmation with reference number, saved and shown in the dashboard
- Certificates section and profile settings that update the greeting and certificate name

### Interface and engineering

- Four distinct views in one app: Home, Courses, Learn, Dashboard
- Click-driven navigation with active states and a working mobile menu
- Persistent state with `localStorage` for enrolment, wishlist, lesson completion, quiz score, booking and profile
- Fully responsive layout checked at mobile, tablet and desktop widths
- Accessible labels on interactive controls and keyboard-friendly buttons and forms
- No build step and no framework dependency — open the file and it runs

## Tech stack

| Area | Technology |
| --- | --- |
| Markup | HTML5, semantic sections |
| Styling | CSS3, custom properties, grid and flexbox layouts |
| Behaviour | Vanilla JavaScript, DOM rendering, event delegation |
| State | Browser `localStorage` |
| Typography | Instrument Sans, Instrument Serif, IBM Plex Mono |
| Assets | Illustrations inlined into the exported HTML as data URIs |

## Design system

BrightPath uses a disciplined dark system rather than a generic course-template look:

| Token | Value | Use |
| --- | --- | --- |
| Background | `#0A0B0D` | Page surface |
| Panel | `#111318` | Console, catalogue and dashboard panels |
| Text | `#F2F3ED` | Primary off-white text |
| Muted text | `#9BA1A6` | Secondary copy and metadata |
| Accent | `#C8F04B` | Electric lime for CTAs, progress and highlights |
| Border | `#23262B` | Thin rules and panel outlines |

- **Headlines:** Instrument Sans, tight tracking, large editorial sizes
- **Accent words:** Instrument Serif italic, used sparingly in headlines
- **Labels and data:** IBM Plex Mono for course codes, counts and metadata
- **Corners:** Sharp 0–2px throughout — ruled rows, index tables and data panels instead of rounded card blocks

## Pages

| View | Purpose |
| --- | --- |
| Home | Brand story, search, categories, featured courses, coaching, pricing |
| Courses | Searchable, filterable and sortable course catalogue |
| Learn | Course detail, curriculum, lesson player, quiz, certificate, checkout |
| Dashboard | Progress console, enrolled courses, coaching booking, certificates |

## Run locally

No installation or build step is required.

```bash
git clone <repository-url>
cd brightpath-academy
```

Then either open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000` in your browser.

## Project structure

```text
brightpath-academy/
├── index.html          # Complete self-contained app: markup, styles,
│                       # JavaScript and inlined illustration assets
├── README.md           # Project documentation
├── LICENSE             # MIT licence
├── .gitignore
└── screenshots/
    ├── 01-home.png
    ├── 02-courses.png
    ├── 03-learn.png
    ├── 04-dashboard.png
    └── 05-mobile-home.png
```

The application is intentionally delivered as one self-contained `index.html`. Its illustration assets are inlined as data URIs, so the page renders correctly from a local file, any static host, or GitHub Pages without asset-path configuration. Web fonts are loaded from Google Fonts with system-font fallbacks.

## Author

**Kinza L.** — WordPress Developer specialising in Elementor, WooCommerce and SEO.

- Top Rated on Upwork
- 100% Job Success
- Services: WordPress websites, Elementor design, WooCommerce stores, landing pages, redesign and migration, speed optimisation and technical SEO

Built as a portfolio demonstration of front-end design and interactive product development.

## Licence

Released under the [MIT License](LICENSE).
