# Project Overview: The Organ-Like Task App

## Core premise

A mobile task planning and prioritization app, built for personal use, designed so that adding and prioritizing tasks feels effortless enough to be an extension of the body rather than a tool that has to be operated. The central design constraint throughout every decision below is: remove moments where the interface asks the user to stop and be told something, evaluate something, or negotiate with itself, unless that moment is genuinely irreversible and therefore earns the interruption.

## Platform decision

**Chosen: Progressive Web App (PWA), installed on Android via Chrome.**

Reasoning: Android treats PWAs as close to first-class citizens (installable home-screen icon, offline support via service worker, push notifications, Web Share Target API for share-to-app capture). This is a meaningfully better position than iOS, where PWAs are limited. Native Android (Kotlin/Compose) was considered and deprioritized for v1 because the interaction model (the ranking algorithm) is the genuinely unvalidated part of this project, not the platform, and a cheap, fast-iterating stack minimizes the cost of being wrong on the part that actually needs validating. If a true home-screen widget ever becomes a hard requirement, the plan is to port the validated logic to native or React Native rather than starting there.

## Stack decision

**Chosen: Plain React + Vite (not Next.js), vanilla CSS/HTML fundamentals learned first.**

Reasoning: Next.js adds routing and server-rendering complexity meant for multi-page production sites; this app is a single-page, local-first, no-backend tool, so that complexity is unnecessary overhead. React itself (not Next.js) was chosen over vanilla JavaScript because the app's core mechanic — a ranked list that re-sorts, a top-3 view that updates on completion — is exactly the interaction pattern React's component/state model is built for; vanilla JS would require manually keeping the DOM in sync with data on every change, which becomes increasingly error-prone as features are added. React knowledge also transfers roughly 70% to React Native later, if a native widget is ever needed, so it is not a dead-end choice even if the PWA is eventually outgrown.

Data storage: local-first (IndexedDB, not localStorage, since IndexedDB is asynchronous and does not block the UI thread). No backend, no sync, no auth for v1. Sync is a later problem, not a now problem.

## Smoothness / performance note

The stack itself (React + Vite + PWA) does not introduce sluggishness at this app's scale (tens to low hundreds of tasks). Real jank risk comes entirely from implementation choices: unnecessary re-renders, animating layout-triggering CSS properties instead of transform/opacity, blocking the main thread with synchronous storage writes, or a misconfigured service worker causing stale-content flashes. See the Research Findings document for the full breakdown and citations.

## UI/design style rules (apply to all future coding help on this app)

- No small instructive helper text under every tab or action (a common AI-generated-app tell that signals the interface doesn't trust its own affordances).
- No horizontal dashed rule lines (----) anywhere in the UI.
- No bullet dot (•) lists in UI copy.
- No streak counters, completion percentages, or "you're behind" framing anywhere in the completed-tasks view. Achievement should be visible without becoming a scoreboard.

## Core design philosophy, in one paragraph

Capture is instant, with no fields beyond the task's text. New tasks are ranked via pairwise comparison (binary insertion) rather than self-rated, because comparison is a fast, near-instinctive judgment while rating requires evaluation. The home view shows only the top three tasks, not a full list, because a full list invites constant re-litigation of priorities, which is friction disguised as visibility. Tasks exist in exactly three states: active (ranked), someday (dormant, archived), and done (completed, unscored). Every automatic action in the system is either safely reversible and therefore silent, or requires the user's direct, attentive engagement with the specific item before anything irreversible happens to it. See the Algorithm Specification document for the full mechanical detail.
