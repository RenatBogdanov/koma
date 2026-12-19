# Koma

A minimal Pomodoro timer for **Telegram Mini Apps** and regular web browsers.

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

## Run inside Telegram

This repository contains the Mini App front end only. It does **not** include a Telegram bot, backend, authentication, or cloud synchronization.

To launch Koma from Telegram:

1. Deploy the application to a public HTTPS URL.
2. Configure a Telegram bot's Web App button to open that URL.
3. Launch the Mini App from Telegram.

The Telegram Web Apps SDK is loaded by the page. Telegram-specific features are activated when Koma is opened inside Telegram; the timer itself also works in a regular browser.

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
├── index.html   # Application markup, styles, and JavaScript
└── README.md    # Project documentation
```

The current implementation is intentionally self-contained: the application lives in a single HTML file.

## Language

The application interface is currently in Russian.
