# Learning Roadmap

Built for existing footing: comfortable in Java/Python (beginner level), comfortable in the Linux terminal and VS Code/Vim, no prior React/JS-web experience. Ordered to front-load the parts that reuse existing strengths (plain logic, terminal work) and delay the genuinely new paradigm (React's component model) until the vocabulary needed to learn it (core JS syntax) is already in place.

## Step 0 — Environment check
One-liner: confirm Node.js and npm are installed and working from the terminal; this is plumbing, not a concept to study.
Resource: nodejs.org download page, then verify with `node -v` and `npm -v`.

## Step 1 — Modern JavaScript fundamentals
One-liner: learn variables, functions, arrow functions, arrays/objects, and especially `array.map()` / `array.filter()` and destructuring — these appear in nearly every line of React code.
Resource: javascript.info — chapters "Code structure" through "Arrow functions", then the Array methods chapter.

## Step 2 — Just enough HTML/CSS
One-liner: learn to structure a single-page layout (divs, flexbox) and animate safely using only transform/opacity, which directly protects against the layout-thrashing jank risk identified in the Research Findings document.
Resource: MDN "Learn web development – Core" — the CSS layout (flexbox) and CSS animation sections.

## Step 3 — Design the ranking algorithm in isolation
One-liner: write and test the binary-insertion pairwise-ranking logic as a plain function with fake data, before touching any UI — pure logic, plays directly to existing Python/Java strength.
Resource: none needed — this is custom algorithm design (see Algorithm Specification document for the full logic to implement).

## Step 4 — React fundamentals
One-liner: learn components, JSX, props, `useState`, rendering lists with `.map()` and keys, and handling click events.
Resource: react.dev/learn ("Quick Start" page), then the official Tic-Tac-Toe tutorial at react.dev/learn/tutorial-tic-tac-toe for hands-on practice with state and lists.

## Step 5 — Project setup with Vite
One-liner: set up the actual project using Vite (not Next.js) — a bare React app with zero routing/server complexity, matching what this app actually needs.
Resource: vite.dev/guide — `npm create vite@latest` with the React template.

## Step 6 — Wire the algorithm into the UI
One-liner: connect the Step 3 algorithm to the Step 4 components — this is where "add/remove/reorder tasks" becomes a real working screen.
Resource: none — integration work using Steps 3–5.

## Step 7 — Persistent local storage
One-liner: add IndexedDB so tasks survive closing the app, without blocking the UI thread (the async-by-design point from the Research Findings document).
Resource: MDN "IndexedDB API" — the "Using IndexedDB" guide.

## Step 8 — Make it installable (PWA manifest)
One-liner: add a web app manifest (icon, name, colors) so Android offers "Add to Home Screen."
Resource: web.dev "Learn PWA" — the Installation chapter.

## Step 9 — Offline support (service worker)
One-liner: add a service worker for offline support and correct cache-versioning, to avoid the stale-content flash identified in the Research Findings document.
Resource: MDN "CycleTracker" tutorial, Service Workers chapter — a full novice-level PWA build walkthrough closely matching this project's shape.

## Step 10 — Real-device testing
One-liner: test and debug on the actual Android phone via Chrome remote debugging, not just desktop Chrome, to catch touch-target and real-device performance issues early.
Resource: Microsoft Edge/Chrome DevTools guide to debugging a PWA (applies identically to Chrome on Android).

## Step 11 — Optional, later: Web Share Target API
One-liner: let other apps "share to" the task app for instant capture — the payoff step for the organ-like feeling.
Resource: MDN Progressive Web Apps reference (capabilities section).

## Why this order rather than the more common "HTML → React" jump
Most people learning React skip straight from basic HTML to React and get stuck, not because React itself is hard, but because they don't yet know the plain JavaScript array methods and destructuring syntax React leans on constantly — every React tutorial ends up teaching two things at once. Step 1 is inserted specifically to prevent that. Step 3 is placed before any UI work so the one genuinely novel, unvalidated part of this whole project (the ranking algorithm's design) gets tested in isolation, in a comfortable language, before it's tangled up with new UI syntax.
