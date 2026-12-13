# ⌨️ AURORA//FALL — Typing Defense

> Words fall from the sky. Type them before they hit the ground.

A fast, atmospheric typing game built as **one self-contained HTML file**, with no frameworks, no build step and no image or audio files. Everything is drawn on an HTML5 canvas, and all the music and sound effects are synthesized live in the browser with the Web Audio API.

It works on desktop with a physical keyboard and on phones with a built-in on-screen keyboard.

<!-- Add your screenshots / GIF here, e.g.:
![Gameplay](screenshots/gameplay.png)
![Themes](screenshots/themes.png)
-->

---

## 🎮 How to Play

1. Pick a difficulty and press **INITIATE** (or **Enter**).
2. Words fall toward the energy barrier at the bottom of the screen.
3. Type a word's **first letter** and the turret locks onto the lowest word starting with that letter.
4. Each correct letter fires a laser. Finish the word to destroy it.
5. If a word reaches the barrier, you lose a **shield**. Lose all **3 shields** and the run ends. Your score resets and you start again from zero.

### Controls

| Action | Desktop | Mobile |
|---|---|---|
| Type / fire | `A`–`Z` | On-screen keyboard |
| Release current lock | `Backspace` | `⌫` key |
| Pause / resume | `Esc` | `❚❚` key or HUD button |
| Start / retry | `Enter` | Tap button |
| Choose difficulty | `1`–`4` or `←` `→` | Tap card |
| Cycle visual theme (menu) | `T` | Theme menu |

---

## ✨ Features

### Gameplay
- **Auto lock-on targeting:** the first letter picks the word closest to the ground.
- **4 difficulty levels.** Each changes fall speed, spawn rate, word length and score multiplier.
- **Endless waves.** Every wave makes words fall faster and spawn more often, and the music speeds up with you.
- **Combo multiplier** up to **×8**. Every 5 clean words raises it, and a typo or breach resets it.
- **Power-up words** (from wave 2):
  - ⚡ **EMP** (gold) detonates a shockwave that destroys every word on screen.
  - ◷ **CHRONO** (mint) slows time to 35% for 5 seconds.
- **Smart word spawning** avoids overlapping words, repeated words and two words on screen with the same first letter.
- **Danger warnings:** words pulse red as they get close to the ground, with an audible alert.
- **End-of-run rank** (S · A · B · C · D) based on the wave reached and accuracy.
- **Live stats:** WPM, accuracy, max combo, words destroyed and time survived.
- **High scores are saved separately for each difficulty.**

### Difficulty Settings

| Level | Fall time | Spawn every | Word length | Max words | Score ×  | Music BPM |
|---|---|---|---|---|---|---|
| Easy   | 15 s  | 2.5 s  | 3–5 letters  | 5  | ×1   | 100 |
| Medium | 11 s  | 2.0 s  | 4–7 letters  | 7  | ×1.5 | 110 |
| Hard   | 8 s   | 1.6 s  | 5–9 letters  | 9  | ×2   | 122 |
| Expert | 6.5 s | 1.45 s | 7–14 letters | 10 | ×3   | 134 |

**Wave scaling:**
- Each wave needs `8 + 2 × wave` kills.
- Speed rises 7% per wave, capped at 2.2×.
- The spawn interval shrinks by 7% per wave, down to a 0.5 s minimum.
- Every 3 waves, one more word can be on screen at once.

**Score per word:** `letters × 10 × difficulty multiplier × combo multiplier × (1 + 0.1 × (wave − 1))`

### 🎨 Visual Themes
Five switchable themes. Each one changes the color palette, font, animated sky, logo and music.

| Theme | Palette | Font | Sky effect | Music |
|---|---|---|---|---|
| **Aurora** *(default)* | Mint, lavender, blue | Exo 2 | Rippling northern-light ribbons | Soft triangle arpeggio, +5 semitones |
| **Ember** | Amber, red-orange, gold | Orbitron | Sparks rising from the ground | Sawtooth arpeggio, −2 semitones |
| **Code** | Phosphor green, lime | Share Tech Mono | Matrix-style falling characters | Square arpeggio, −5 semitones |
| **Frost** | Ice blue, pale violet | Audiowide | Drifting snowfall | Triangle arpeggio, +3 semitones |
| **Neon** | Cyan, hot pink, violet | Orbitron | Classic starfield | Original square arpeggio |

### 💥 Visual Effects
- Lasers fired from a rotating turret with recoil.
- Destroyed words burst into particles and shockwave rings, and their letters fly apart separately.
- Screen shake, red hit flash and a pulsing danger vignette when you're down to your last shield.
- A synthwave perspective grid floor that scrolls toward you.
- Animated lock-on brackets and a dashed aiming line.
- CRT scanline overlay and vignette.
- Animated banners, a 3-2-1 countdown and a score that counts up.

### 🔊 Audio (100% procedural)
- **A generated synthwave soundtrack:**
  - Chord pads, arpeggio, bassline and drums (kick, snare, hi-hats)
  - Chord progression: Am – F – C – G
- The music builds up as you go. The drums and bass come in during play, and hi-hats double from wave 3.
- **Audio effects tied to gameplay:**
  - Muffled filter while paused
  - Filtered sound during time slow
  - Fade-out on game over
- **Sound effects:**
  - Typing: lock-on, laser, mistake
  - Hits: explosion, breach alarm
  - Power-ups: EMP, time slow
  - Progress: new wave, multiplier up, countdown
  - Screens: startup sound, score count-up ticks, rank reveal
- Separate music and sound-effect volume sliders, plus mute buttons.

### 📱 Mobile Experience
- **Custom on-screen neon keyboard.** The phone's own keyboard covers half the screen, so the game draws its own and fits the playing field above it.
  - The next letter you need is highlighted.
  - Each key press pops up a large letter above your finger.
  - Wrong keys flash red and shake.
- **Vibration feedback** for key presses, errors, breaches and EMPs.
- **Fairer pace on touch:** about 15% slower fall, slightly slower spawning and fewer words at once on narrow screens.
- A **compact top bar** designed for phones.
- Respects the **notch and home-bar areas** (iPhone and Android).
- A **rotate-to-portrait** prompt in landscape, with a "play anyway" option.
- **Detects a physical keyboard** on tablets and hides the on-screen one automatically.
- Can be saved to the home screen and launched like an app.

### 🧭 Interface
- Terminal-style startup screen, which also unlocks audio on mobile browsers.
- Glassmorphism panels with angled corners.
- Difficulty cards with word length, score multiplier and best score.
- **How to Play** panel.
- **Settings:**
  - Music volume and effects volume
  - Screen shake
  - Haptics
  - On-screen keyboard
  - Reset high scores
- **Theme picker** with a live preview card for each theme.
- Pause screen with your current run's stats.
- Game-over screen with rank badge, new-high-score badge and full run stats.
- Pauses automatically when you switch tabs or the window loses focus.

---

## 🛠️ Built With

No libraries, frameworks or build tools. Only standard web platform APIs:

| Technology | Used for |
|---|---|
| **HTML5 Canvas 2D** | The whole game world: words, turret, particles, skies, grid floor, effects |
| **Web Audio API** | Live-generated music and sound effects (oscillators, filters, noise, delay, compressor) |
| **Vanilla JavaScript (ES2015+)** | Game loop, state machine, input, physics, spawning, scoring |
| **CSS3** | Interface, glassmorphism (`backdrop-filter`), angled shapes (`clip-path`), animations, responsive layout |
| **CSS Custom Properties** | Real-time theme switching, with every color stored as a variable |
| **`requestAnimationFrame`** | Smooth animation independent of frame rate, using delta time |
| **Pointer Events** | Responsive multi-touch on-screen keyboard |
| **Vibration API** | Haptic feedback on mobile |
| **Page Visibility API** | Auto-pause when the tab is hidden |
| **`matchMedia` / `env(safe-area-inset-*)`** | Touch detection and notch-safe layout |
| **localStorage** | High scores, theme, difficulty and settings |
| **Google Fonts** | Orbitron, Rajdhani, Exo 2, Share Tech Mono, Audiowide |

### How the code is organized
Everything lives in one HTML file, split into clearly commented sections:

```
<style>     Theme tokens, HUD, keyboard, screens, modals, responsive rules
<body>      Canvas, effect overlays, HUD, on-screen keyboard, screens & modals
<script>
  ├─ WORDS        Built-in word list (~370 words), filtered by difficulty
  ├─ DIFFS        Difficulty settings
  ├─ THEMES       Theme definitions (palette, font, sky effect, music)
  ├─ Sound        Web Audio engine: music sequencer + sound effects
  ├─ Canvas       Resizing, background, sky effects (aurora/ember/rain/snow/stars)
  ├─ State        Game state, spawning, targeting, scoring, waves, power-ups
  ├─ Flow         Startup → menu → countdown → play → pause → game over
  ├─ HUD/UI       Score, combo, wave bar, shields, menus, settings, theme picker
  ├─ Keyboard     On-screen keyboard and next-letter highlight
  ├─ update()     Movement, timers, particles, collisions
  └─ render()     Draws each frame
```

The music uses a **look-ahead scheduler**: a 25 ms timer queues notes about 120 ms ahead on the audio clock, so the timing stays tight even when the game loop stutters.

---

## 🚀 Getting Started

### Play locally
Just open the file in any modern browser:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open neon-fall.html      # macOS
start neon-fall.html     # Windows
xdg-open neon-fall.html  # Linux
```

No install, no server, no dependencies.

> An internet connection is only needed for the Google Fonts. Offline, the game still works with fallback fonts.

### Host it on GitHub Pages
1. Rename `neon-fall.html` to `index.html` (or link to it from an `index.html`).
2. Push to GitHub.
3. Go to **Settings → Pages → Build and deployment**, set the source to your main branch and `/ (root)`.
4. Your game will be live at `https://<your-username>.github.io/<your-repo>/`. It's playable on phones too.

---

## 🔧 Customization

All the settings live in plain JavaScript objects near the top of the script.

**Add your own words.** Append them to `WORD_SRC` (lowercase letters only, separated by spaces). They're sorted into difficulties automatically by length.

**Tune the difficulty.** Edit the `DIFFS` object:
```js
easy: { fall: 15, spawn: 2.5, min: 3, max: 5, maxWords: 5, mult: 1, bpm: 100, ... }
```

**Create a new theme.** Add an entry to `THEMES` and it appears in the theme picker automatically:
```js
sakura: {
  name: 'SAKURA', logo: 'SAKURA', desc: 'Cherry blossoms at dusk', font: 'Exo 2', fx: 'snow',
  p: '255,170,200', a: '255,90,150', s: '180,120,255', pl: '255,220,235', al: '255,160,200',
  ink: '24,10,20', ink2: '60,28,50', inkHot: '50,10,30', txt: '#fff0f6', star: '255,200,220',
  emp: '255,220,120', slw: '140,220,255',
  bg: ['#0a0308', '#1a0814', '#2a0c22'], grid: '255,120,180', floor: ['50,14,36', '8,2,6'],
  neb: [[0.2, 0.25, 0.5, '255,120,180', 0.12], ['g', 0.6, '255,90,150', 0.22]],
  music: { tr: 2, arp: 'triangle' }
}
```
`fx` can be `stars`, `aurora`, `ember`, `rain` or `snow`.

---

## 💾 Saved Data

Everything is stored in the browser's `localStorage`. Nothing leaves the device.

| Key | Stores |
|---|---|
| `nf_best_easy` / `_medium` / `_hard` / `_expert` | High score for each difficulty |
| `nf_theme`, `nf_diff` | Last selected theme and difficulty |
| `nf_music`, `nf_sfx`, `nf_mvol`, `nf_svol` | Audio on/off and volumes |
| `nf_shake`, `nf_haptic`, `nf_osk` | Screen shake, haptics, on-screen keyboard |

---

## 🌐 Browser Support

Works in current versions of **Chrome, Edge, Firefox and Safari** (desktop and mobile).

- Vibration isn't supported on iOS Safari. Everything else works.
- Browsers only allow audio after the first tap or key press, which the startup screen takes care of.

---

## 📄 License

<!-- Add your license here, e.g. MIT. GitHub can generate a LICENSE file for you: Add file → Create new file → name it LICENSE → "Choose a license template". -->
