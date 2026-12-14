# Campus SkillSwap | Peer Tutoring Marketplace

A web-based peer-to-peer (P2P) student skill exchange and tutoring marketplace built with semantic HTML5, CSS3, and vanilla JavaScript. The platform enables university students to list skills they can teach, find peers to learn from, and schedule collaborative study sessions.

---

## Key Features

### 1. Interactive Peer Marketplace & Search
* **Real-Time Filtering:** Dynamically filter peer tutors by skill taught, desired learning subject, student name, or preferred availability slot (`Weekdays`, `Weekends`, or `Evenings`).
* **Exact Skill Matcher:** Prompt-based quick search to locate peers teaching a specific subject.
* **DOM Styling & Inspection:** Highlight top-rated mentors (rating $\ge 4.8$) directly via DOM CSS manipulation, and inspect underlying student JavaScript object properties (`for...in` and `typeof` inspection).

### 2. Student Profile Creation & Validation
* **Client-Side Form Validation:** Validates required fields, university email format via Regular Expressions, and student age bounds ($16\text{–}30$ years).
* **Live UI Feedback:** Real-time input focus highlighting, live name preview, and instant rendering of newly created profiles into the marketplace and tutor dropdowns.

### 3. Tutoring Session Scheduling & Management
* **Session Request System:** Schedule 1-on-1 online or campus library sessions with registered tutors, complete with live character counting for study goals.
* **Admin Dashboard:** Tracks live platform metrics (total registered peers, active session requests, and completed exchanges) alongside a request management table and DOM document diagnostics.

### 4. Weekly Timetable & Learning Utilities
* **Structured Schedule:** Responsive HTML table featuring `rowspan` and `colspan` layouts for open group study rooms.
* **Interactive Warmups:** Includes a JavaScript `switch`-based Skill Category Finder and a `while`-loop number guessing warmup.

---

## Tech Stack

* **HTML5:** Semantic structure (`<main>`, `<fieldset>`, `<details>`, `<summary>`, `<abbr>`), accessible forms, and structured tables.
* **CSS3:** Custom card layouts, hover transitions, focus animations, alternating table row styling, and status badges.
* **JavaScript (ES6):** DOM manipulation, event handling (`onkeyup`, `onchange`, `onfocus`, `onblur`, `onsubmit`), array/object iteration, regex validation, and dynamic UI state updates.

---

## Project Structure

```text
PEER-TUTORING-MARKETPLACE-PROJECT/
├── index.html        # Complete single-page application (HTML, internal CSS, and JS)
└── README.md         # Project documentation
