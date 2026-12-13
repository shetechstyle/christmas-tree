# 🎄 Prompt: My Vibe-Coded Christmas Tree

*A ready-to-use prompt for building an interactive Christmas tree made of letters that reacts to hand gestures.*

## How to use

- Copy the whole **PROMPT** section below and paste it into an AI tool such as Claude, ChatGPT or Cursor.
- The result is a single `index.html` file. For the camera to work, upload it to an HTTPS site such as GitHub Pages.
- Live demo: [shetechstyle.github.io/christmas-tree](https://shetechstyle.github.io/christmas-tree/) · Code: [github.com/shetechstyle/christmas-tree](https://github.com/shetechstyle/christmas-tree)

---

## PROMPT

**Build a single-file interactive web toy: a Christmas tree made entirely of letters that reacts to hand gestures through the camera.**

### Output

- **One self-contained index.html file** with inline CSS and JavaScript. No frameworks, no build step.
- **External resources only from CDNs:** Google Fonts (JetBrains Mono 700 for the tree, Montserrat 600/700/800 for the UI) and MediaPipe Hands from cdn.jsdelivr.net (@mediapipe/hands@0.4.1675469240, loading its files through locateFile from the same URL).
- **Works on phone, iPad and desktop.** Buttons at least 44px, safe-area insets respected, no page scrolling or zooming (touch-action: none).
- **Render on one full-screen `<canvas>`** with Canvas 2D, devicePixelRatio capped at 2.
- **English only.** The mouse cursor is hidden over the tree (cursor: none) so it never shows in screen recordings.

### The tree

- **Built only from letters A–Z.** No digits or symbols. Monospace font.
- **Shape:** 4 overlapping tiers like a real pine (each tier wider at the bottom), slightly ragged edges, a small trunk, and a 5-point star on top made of smaller letters.
- **Living text:** every letter has a home position, and random letters keep changing into other letters.
- **Colors:** each letter gets one of 5 shades of the current theme.
- **Intro animation:** letters fall from the sky into place with staggered delays; the star appears last.
- **Snow:** small dots drifting down in the background, and a soft glow on the floor under the tree.

### Lights and the star

- **Lights turn on as a wave from the top down:** a "light front" line moves from the star to the trunk in about 1.3 seconds. Letters above the line are lit.
- **Turning off goes from the bottom up:** the front moves back up to the star.
- **Lit letters twinkle** (alpha follows a sine wave with random speed and phase), some letters sparkle brighter, and about 8% of letters become warm gold "light bulbs".
- **The star glows** with a soft pulsing radial gradient while the lights are on.
- **Toggled by:** tapping the star, the ✌️ gesture, or the P key.

### Physics

- **The tree sways with a damped spring:** the top moves most, the base stays fixed.
- **Letters follow their target with smooth easing,** so the sway feels like a whip.
- **Decorations push nearby letters aside,** so letters flow around ornaments and tinsel. Precompute these offsets only when decorations change.
- **Mouse hover:** moving the mouse (or a finger) across the tree makes it sway in the direction of the movement, and letters near the pointer move out of the way, then return.

### Decorations

- **Toys tool** opens a picker with 8 shapes drawn as dot matrices (a grid of small dots, cached as images): bauble with a highlight stripe, heart, star, bell with a gold clapper, gift box with a gold ribbon, candy cane with white stripes, bow, snowflake. Each hangs from a dotted string. Shading: lighter dots top-left, darker bottom-right.
- **Tinsel tool:** drag a finger across the tree to draw two braided strands of small dots with twinkling white sparkles.
- **4 decoration colors:** red, silver, gold, violet. The picker previews update with the selected color.
- **Drag a decoration to move it;** drop it outside the tree to delete it. Decorations sway with the tree.
- **Random decorating:** places 9 random toys with random shapes and colors on free spots of the tree, each popping in with an overshoot animation. Keep at most 36 toys; remove the oldest first.

### Shaking and the "2027 wish"

- **Hand button** (big round rainbow button in the middle of the toolbar): tapping it shakes the tree. 20–40 random letters fall off, bounce on the ground, fade, then fly back to their place. No word appears.
- **Magic 2027 button** (sparkle icon): shakes the tree AND reveals a wish. Random tree letters turn into the wish letters and fly to the centre with an overshoot easing, growing into a big bold word with a glow, on a rounded translucent box with a small caption "Your word for 2027". After about 4 seconds the letters fly home and turn back into their original letters.
- **Never repeat the same wish twice in a row.** Long wishes shrink to fit the screen width.

### Camera and hand gestures

- **Camera button (separate from the shake button):** turns the front camera on and off with MediaPipe Hands (up to 2 hands, lite model).
- **When the camera is on, the screen splits:** the mirrored camera feed fills the top ~44% at full width, the tree sits below, and the toolbar stays visible. When the camera turns off, the tree goes back to full screen.
- **Hand skeleton:** draw the camera frame onto a canvas (mirrored, object-fit: cover math) and draw all 21 landmarks with white lines and white dots on top. Do NOT draw any circle or cursor on the tree itself.
- **👋 Wave (one open hand moving sideways fast):** shake the tree in that direction. Palm-centre velocity above a threshold, 480 ms cooldown.
- **✊ Fist:** show a wish and keep it on screen while the fist is held. A fist means at least 3 of the 4 fingertips are closer to the wrist than their middle joints AND the thumb tip is folded over the middle finger. Require 5 consecutive frames.
- **🖐️ Open hand:** hide the wish. A new fist shows a new wish. If the hand leaves the frame for 1.5 s, hide the wish.
- **✌️ Peace sign:** toggle the lights (index and middle fingers extended, ring and pinky bent). 4 frames, 1.2 s cooldown.
- **🫶 Heart with both hands:** decorate the tree randomly. Index fingertips touch at the top, thumb tips touch at the bottom, index tips above the thumbs. 3 frames, 2.5 s cooldown.
- **Avoid false triggers:** fist and wave only count when exactly one hand is visible, and no fist is accepted for 0.9 s after a second hand was seen (half of a heart looks like a fist).
- **If the camera is unavailable or blocked,** the camera button just looks faded. Show no error messages.

### Sound

- **All sounds are synthesised with the Web Audio API.** No audio files.
- **Shake:** sleigh bells and a rustle. **Wish:** a rising magic arpeggio. **Wish hidden:** a short falling melody. **Lights on:** a rising glissando. **Lights off:** a falling one. **Each toy:** a little "pop".
- **iPhone/iPad:** set navigator.audioSession.type = "playback" so sound plays in silent mode, unlock audio by playing a silent buffer on the first tap (pointerdown, touchend, click, keydown), and resume the AudioContext when the page becomes visible again.
- **Sound button** in the toolbar to mute and unmute.

### Wishes list

- **2000 unique English wishes** that people wish each other for the new year.
- **Real wishes:** MONEY, BIG BONUS, NEW HOUSE, DREAM CAR, NEW JOB, NEW BOYFRIEND, TRUE LOVE, WEDDING, BABY, PROMOTION, TRIP TO PARIS, LEARN SPANISH, GOOD HEALTH…
- **Funny wishes:** PIZZA FOREVER, NO MONDAYS, A PET DINOSAUR, A ROBOT BUTLER, UNLIMITED NAPS, A CRUSH THAT TEXTS BACK, CAKE FOR BREAKFAST, A DAY AS A CAT…
- **Rules:** uppercase, letters and spaces only, at most about 22 characters, no duplicates, nothing negative or sensitive.

### Themes

- **4 round color chips:**
- **Pink:** WHITE background, darker pinks for contrast, gold star, pink snow, pink wish box with white text, light glass toolbar.
- **Yellow:** dark background with yellow/gold letters.
- **Blue:** dark navy background with blue letters.
- **Mixed:** dark background, every letter randomly pink, yellow or blue.

### UI

- **No title and no status text on screen,** only the tree and the toolbar.
- **Floating rounded toolbar at the bottom** with a frosted-glass look, wrapping to 2 rows on phones. Order: [Toys][Tinsel] | [big Hand][Camera][Magic 2027] | [4 theme chips] | [4 decoration colors] | [Sound][Replay].
- **Simple line icons** (inline SVG), short labels under the icons, labels hidden on small screens. The selected tool and theme are clearly highlighted.
- **Replay** rebuilds the tree with the intro animation, turns the lights on again from the top, and removes all decorations.
- **Keyboard:** S shake, W wish, P lights, H random toys, R replay, 1–4 themes, B hide the toolbar.
- **Respect prefers-reduced-motion.**

### Quality

- **Smooth 60 fps on an iPad:** batch letters by color, never use shadowBlur on many letters, cache ornament images.
- **No console errors.** Test at phone and tablet sizes.

### Hosting

- **The camera only works on a normal HTTPS site** (for example GitHub Pages), not inside sandboxed previews.
- **Explain step by step** how to publish it on GitHub Pages, and write a README with a live link, the gesture table and the controls.

---

Made with 💗 by [@shetechstyle](https://github.com/shetechstyle)
