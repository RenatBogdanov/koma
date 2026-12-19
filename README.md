# Koma

<p align="center">
  <img src="assets/banner.webp" alt="Koma — minimal Pomodoro timer for Telegram Mini Apps" width="100%">
</p>

<p align="center">
  <sub>Banner source: <a href="assets/banner.html">editable HTML</a> · rendered screenshot</sub>
</p>

<p align="center">
  <strong>A calm, minimal Pomodoro timer for Telegram and the web.</strong>
  <br>
  Structure your focus sessions and breaks with a distraction-free interface.
</p>

<p align="center">
  <a href="https://t.me/koma_renboru_bot">Open in Telegram</a>
  ·
  <a href="https://renatbogdanov.github.io/koma/">Open web version</a>
</p>

## App preview

<p align="center">
  <img src="assets/screenshot.webp" alt="Koma Pomodoro timer running inside Telegram" width="320">
</p>

---

Koma helps you organize focused work sessions and breaks with a quiet, distraction-free interface. The app is built with HTML, CSS, and vanilla JavaScript — no framework, build step, or package manager required.

## Features

- **Three timer modes:** Focus, short break, and long break.
- **Custom durations:**
  - Focus: 5–90 minutes (5-minute steps)
  - Short break: 1–30 minutes (1-minute steps)
  - Long break: 5–60 minutes (5-minute steps)
- **Pomodoro cycle:** A long break follows every fourth completed focus session.
- **Timer controls:** Start, pause, resume, reset, and skip to the next interval.
- **Task label:** Keep the current task visible while working.
- **Visual progress:** Circular timer and a four-step cycle indicator.
- **Completion sound:** A soft chime generated with the Web Audio API. Sound can be disabled in settings.
- **Local persistence:** Timer settings, task label, and session counters are saved in the browser's `localStorage`.
- **Telegram Mini App support:** Uses the Telegram Web Apps API for viewport sizing, haptic feedback, the Back Button, and vertical-swipe controls where supported.
- **Responsive interface:** Supports narrow screens, landscape mobile layouts, and reduced-motion preferences.
- **Keyboard shortcuts:**
  - `Space` — start or pause
  - `R` — reset the current timer
  - `Esc` — close settings

## Try Koma

- **Telegram:** [@koma_renboru_bot](https://t.me/koma_renboru_bot)
- **Web:** [renatbogdanov.github.io/koma](https://renatbogdanov.github.io/koma/)

The same front-end application is available from Telegram and as a regular web page.

## Getting started

Koma is a static front-end application. There are no dependencies to install and no build command.

1. Clone the repository:

   ```bash
   git clone https://github.com/RenatBogdanov/koma.git
   cd koma
   ```

2. Start a local HTTP server. For example, with Python:

   ```bash
   python3 -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000).

You can open `index.html` directly in a browser too, but using a local HTTP server is recommended.

## Telegram integration

This repository contains the Mini App front end only. It does **not** include the Telegram bot implementation, a backend, authentication, or cloud synchronization.

The page loads the Telegram Web Apps SDK and enables supported Telegram-specific features when opened inside Telegram. The timer itself also works in a regular browser.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- [Telegram Web Apps API](https://core.telegram.org/bots/webapps)
- Browser APIs: `localStorage`, `requestAnimationFrame`, `setTimeout`, and Web Audio API

## Data and limitations

Koma stores its settings, current task, and session counters locally in the browser. There is no server-side database or cross-device synchronization. Clearing the browser's site data may remove this information.

The timer uses browser page execution to update its interface and play the completion sound. Mobile operating systems and embedded browsers may suspend a page in the background, so an audible alert is not guaranteed when Telegram or the browser is closed or suspended.

## Project structure

```text
koma/
├── assets/
│   ├── banner.html      # Editable HTML source for the README banner
│   ├── banner.webp      # Screenshot rendered from banner.html
│   └── screenshot.webp  # Original app screenshot
├── index.html           # Application markup, styles, and JavaScript
└── README.md            # Project documentation
```

The current implementation is intentionally self-contained: the application lives in a single HTML file.

## Language

The application interface is currently in Russian.
