# 🐾 Pomodoro ♡ Kitty Study Timer

A cute, interactive Pomodoro productivity app built with **React 19 and Vite**. Study alongside a virtual kitten, customise its outfits, give it treats, and keep track of your daily focus time.

> 🚧 **Project status: Under development**
>
> This is an ongoing project. Features, visuals, and behaviour may change as development continues. Some timer durations are intentionally shortened for testing.

## ✨ Features

### ⏱️ Pomodoro timer
- Focus, Short Break, and Long Break modes.
- Start, pause, reset, and mode selection controls.
- Automatic transition from a completed focus session to a short break.
- Countdown sound during the final five seconds.
- The browser tab title reflects the remaining time.

### 🐱 Virtual kitty companion
- Eight selectable outfits: Bunny, Penguin, Bear, Chick, Cat, Strawberry, Panda, and Shiba.
- Kitten expressions including idle, blink, happy, and eating.
- Animated hearts and small reactions when interacting with the kitten.

### 🍡 Treats and interactions
- Six treat options.
- Feed the kitten and see its eating and happy reactions.

### 📊 Daily focus statistics
- Tracks accumulated focus time and completed focus sessions.
- Saves the current day's statistics in browser Local Storage.
- Restores today's saved statistics after a page refresh.

### 🔊 Sound effects
- Button pop sound generated with the Web Audio API.
- Countdown and looping meow audio.
- Stop Sound control.
- Fallback audio files if the primary sound files cannot be loaded.

## ⏳ Timer durations

**Current testing configuration**

The timer values are temporarily short so that timer transitions and sound behaviour can be tested quickly.

| Mode | Current test duration | Intended duration |
|---|---:|---:|
| Focus | 10 seconds | 25 minutes |
| Short Break | 5 seconds | 5 minutes |
| Long Break | 8 seconds | 15 seconds |

**Note:** The long break is intended to be **15 seconds**, as specified for this project. Focus and short-break durations are intended to be 25 minutes and 5 minutes respectively.

Timer values are defined in `src/constants.js`. To switch to the intended configuration, replace the current `TIMER_MODES` object with:

```js
export const TIMER_MODES = {
  focus: 25 * 60,
  shortBreak: 5 * 60,
  longBreak: 15,
}
```

All timer values are represented in seconds.

## 🛠️ Tech stack

| Technology | Role |
|---|---|
| React 19 | Component-based user interface and state |
| JavaScript (ES modules) | Application logic and interactions |
| Vite 7 | Development server and production build |
| HTML5 | Application document structure |
| CSS3 | Layout, styling, responsive design, and animations |
| Local Storage | Persistence of daily focus statistics |
| Web Audio API | Synthesised button sound |
| HTML Audio API | Countdown and kitten audio playback |
| ESLint | Code-quality checks |

## 🏗️ Project structure

```text
pomodoro-app/
├── public/
│   ├── favicon.svg
│   └── sounds/
│       ├── pomodoro_5_second_beeps.mp3
│       ├── pomodoro_cat_meow_loop.mp3
│       ├── fallback_countdown_beeps.mp3
│       └── fallback_cat_meow_loop.mp3
│
├── src/
│   ├── assets/
│   │   ├── cat/
│   │   └── food/
│   │
│   ├── components/
│   │   ├── AccordionSection.jsx
│   │   ├── CatPet.jsx
│   │   ├── CatPet.css
│   │   ├── FocusStats.jsx
│   │   ├── OutfitSelector.jsx
│   │   └── TreatSelector.jsx
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   ├── constants.js
│   ├── catAssets.js
│   ├── sounds.js
│   └── Icons.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

### Important files and responsibilities

| File | Responsibility |
|---|---|
| `src/main.jsx` | React entry point; mounts the application. |
| `src/App.jsx` | Main component; coordinates timer state, kitty interactions, statistics, and sound events. |
| `src/constants.js` | Timer durations, mode labels, and statistics storage key. |
| `src/catAssets.js` | Outfit, expression, and treat image definitions. |
| `src/sounds.js` | Audio playback, generated pop sound, countdown, and fallback handling. |
| `src/Icons.jsx` | Reusable interface and decorative icons. |
| `src/components/CatPet.jsx` | Displays the kitten, its current outfit, expression, treat, and reactions. |
| `src/components/OutfitSelector.jsx` | Outfit selection interface. |
| `src/components/TreatSelector.jsx` | Treat selection interface. |
| `src/components/FocusStats.jsx` | Displays today's focus time and completed sessions. |
| `src/components/AccordionSection.jsx` | Expandable sidebar sections. |
| `src/App.css` | Main application and timer styles. |
| `src/index.css` | Global styles. |

## 🔄 Architecture and application flow

The app uses a **component-based architecture**. The main `App.jsx` component owns the shared application state and passes the relevant values and event handlers to smaller UI components.

```text
                     USER
                      |
                      v
               React entry point
                  main.jsx
                      |
                      v
                   App.jsx
                      |
        +-------------+--------------+
        |             |              |
        v             v              v
    TIMER STATE   KITTY CORNER    DAILY STATS
        |             |              |
        |       +-----+-----+        |
        |       |           |        |
        v       v           v        v
    Timer UI  Outfit     Treats   Local Storage
        |     Selector   Selector     |
        |       |           |         |
        |       +-----+-----+         |
        |             |               |
        |             v               |
        |          CatPet             |
        |             |               |
        +-------------+---------------+
                      |
                      v
                 sounds.js
                      |
                      v
             Audio notifications
```

### Timer flow

1. The user selects Focus, Short Break, or Long Break.
2. `App.jsx` reads the selected duration from `TIMER_MODES` in `constants.js`.
3. Starting the timer activates a one-second interval.
4. While Focus mode is running, elapsed seconds are added to the daily focus total.
5. During the final five seconds, the countdown sound is played.
6. When a focus session reaches zero, the completed-session count increases and the app switches to Short Break.
7. When a break finishes, a completion message is displayed. The user can choose the next mode.

### Kitty interaction flow

1. The user selects an outfit or treat in the sidebar.
2. The selected item is stored in React state.
3. The relevant props are passed to `CatPet`.
4. `CatPet` displays the matching sprite, expression, food image, or reaction.
5. Temporary animations and messages are cleared after their timers finish.

### Statistics flow

1. Focus time and completed sessions are maintained in React state.
2. A React effect saves changes to Local Storage.
3. On initial load, the app checks for saved statistics for the current date.
4. The `FocusStats` component displays the current day's totals.

### Sound flow

The sound functions are separated into `src/sounds.js`. The app uses the Web Audio API for the generated button pop and audio elements for the countdown and meow sounds. Fallback files are configured for the two audio tracks.

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- [Visual Studio Code](https://code.visualstudio.com/) (recommended)

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/keerthanacod/pomodoro-app.git
   ```

2. Move into the project directory:

   ```bash
   cd pomodoro-app
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL shown in the terminal. Vite normally uses:

   ```text
   http://localhost:5173/
   ```

## 📜 Available scripts

| Command | Description |
|---|---|
| `npm install` | Installs project dependencies. |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Builds the app for production in `dist/`. |
| `npm run preview` | Previews the production build locally. |
| `npm run lint` | Runs ESLint. |

## 🧪 Development and testing

The shortened timer values make it easier to verify:
- Timer start, pause, reset, and mode switching.
- Focus completion and the transition to Short Break.
- Break completion behaviour.
- Final-five-second countdown audio.
- Sound stopping and fallback playback.
- Focus-time and session statistics.
- Outfit and treat interactions.

Before a production release, switch the timer values to the intended durations and test the full-length sessions.

## 🗺️ Possible future improvements

The following are ideas for future development; they are **not all implemented yet**.

- [ ] Switch from test durations to the intended Pomodoro durations.
- [ ] Add user-configurable timer durations.
- [ ] Add configurable long-break intervals and a complete repeating Pomodoro cycle.
- [ ] Add task lists and session notes.
- [ ] Expand productivity insights with weekly and monthly summaries.
- [ ] Add more outfits, expressions, and treats.
- [ ] Improve keyboard accessibility and user preferences.
- [ ] Explore optional accounts and cloud synchronisation.

## 🤍 About

Pomodoro ♡ Kitty Study Timer is a personal project that brings together a simple productivity timer and a playful virtual pet companion. The goal is to make focused work sessions feel a little more enjoyable, one session and one treat at a time.

**Focus. Work. Repeat. Take care of your kitty along the way.** 🐾

<p align="center">Made with ♡ and lots of cat energy.</p>
