# 🧸 Little Dreamer

A pastel baby diary & tracker for moms — built AI-natively in an afternoon.

**Live app:** runs as a [Claude artifact](https://claude.ai/artifact/46tcfdh5UYKHUMnR8Y4yki) with a real database, microphone recording and photo uploads.

## What it does

- **📖 Storybook diary** — every moment becomes a page you flip through: a note, a photo, and a recorded **voice message** (up to 60 s) your baby can hear one day. Each page shows how old baby was that day.
- **📏 Growth tracker** — log weight, height and head circumference; see your baby's curve charted against approximate WHO typical ranges (0–24 months, girl/boy specific).
- **🌷 Milestones** — what babies do at 2, 4, 6, 9, 12, 18 and 24 months, with the current age band highlighted and little hearts when you tick one off.
- **💉 Health** — the standard U.S. (CDC) immunization schedule as an age-grouped checklist with done-dates, plus a doctor-visit calendar with countdown chips and visit history.

## How it's built

- One HTML file. Vanilla JavaScript, hand-drawn canvas charts, no framework, no build step.
- Hosted as a Claude artifact, where it uses runtime capabilities: a shared **database** (entries sync across devices), **microphone** access for voice notes, and **asset storage** for photos.
- Served anywhere else (e.g. GitHub Pages), it runs in demo mode: everything works in-memory, nothing persists.

Growth bands and vaccine schedule are approximate references for curiosity — **not medical advice**. Always ask your pediatrician.

## Design

Soft kawaii scrapbook: lavender `#BBB7E5`, baby pink `#EFBDBD`, pistachio `#B6C687`, snow `#DAE9FA`, with Baloo 2 + Quicksand type, bows, hearts and baby footprints drawn as inline SVG.

---

Made with love for little dreamers, by Meerim Kamchybekova — with Claude as the engineering team.
