# 🎄 christmas-tree

**My vibe-coded Christmas tree, made entirely of letters.**

Wave at your camera to shake it, make a fist to reveal your magic wish for 2027, show ✌️ to light it up, and make a 🫶 to decorate it.

👉 **Try it live: [shetechstyle.github.io/christmas-tree](https://shetechstyle.github.io/christmas-tree/)**

---

## ✨ What it does

- A living Christmas tree drawn from thousands of letters that keep changing
- **Hand tracking with your camera.** The screen splits in two: you on top with a glowing hand skeleton, the tree below
- **2000 magic wishes for 2027**, from *NEW HOUSE* and *DREAM JOB* to *A PET DINOSAUR* and *NO MORE MONDAYS*
- A star that lights the tree from the top down, and switches it off from the bottom up
- Dot-matrix ornaments in 8 shapes: bauble, heart, star, bell, gift, candy cane, bow and snowflake
- Sparkly braided tinsel you draw with your finger or mouse
- 4 color themes: pink on white, yellow, blue and mixed
- Sound effects for every move: sleigh bells, magic chimes and pops
- **Reel mode** for recording Instagram Reels and TikToks

## 🖐️ Hand gestures

Tap **Camera** and allow camera access.

| Gesture | What happens |
|---|---|
| 👋 Wave your open hand | The tree shakes |
| ✊ Make a fist | Your magic 2027 wish appears and stays while you hold it |
| 🖐️ Open your hand | The wish disappears |
| ✌️ Peace sign | Lights on / lights off |
| 🫶 Heart with both hands | The tree decorates itself with random ornaments |

Hand tracking runs **entirely in your browser**. No video ever leaves your device.

## 📱 Reel mode

Tap **Reel** to get a clean, vertical layout for screen recording:

- Camera with hand skeleton on top, the tree below
- A *"pov: you coded a Christmas Tree"* title
- Live labels for every gesture, like **✊ Fist** and **⭐ The star lights up**
- The menu is hidden

Tap the camera area to hide or show the title. **Double-tap** the screen to leave Reel mode.

**To record:** open the site on your phone, tap **Reel**, start **Screen Recording** from Control Center, and play with the gestures.

## 🖱️ Without a camera

| Control | What happens |
|---|---|
| Move the mouse over the tree | The tree sways toward your movement and letters move aside |
| ✋ big round button | Shake the tree |
| ✨ **Magic 2027** | Shake the tree and reveal a wish |
| ⭐ Tap the star | Lights on / off |
| **Toys** | Pick a shape and color, then tap the tree to hang it |
| **Tinsel** | Draw a line across the tree |
| Drag an ornament off the tree | Remove it |
| 🔊 **Sound** | Sound on / off |
| ↻ **Replay** | Rebuild the tree and clear all decorations |

**Keyboard:** `S` shake · `W` wish · `P` lights · `H` random ornaments · `R` replay · `1`–`4` themes · `V` Reel mode · `T` title · `B` hide the menu

## 🛠️ Built with

- One single `index.html` file: HTML, CSS and JavaScript, no build step
- Canvas 2D for the tree, letters and ornaments
- [MediaPipe Hands](https://developers.google.com/mediapipe) for tracking up to two hands
- Web Audio API for the sound effects, generated in code with no audio files
- Vibe-coded with [Claude](https://claude.ai)

## 🚀 Run it yourself

Download `index.html` and open it in a browser. For the camera to work, the page must be served over HTTPS, for example on GitHub Pages:

1. Upload `index.html` to a public repository
2. Go to **Settings → Pages**, choose the `main` branch and `/ (root)`, then **Save**
3. Your site appears at `https://<username>.github.io/<repo>/`

> 💡 Open the link in Safari or Chrome. The camera may not work inside the Instagram or WhatsApp in-app browsers.
>
> 🔊 No sound on iPhone or iPad? Tap the screen once, turn off Silent mode in Control Center, and check that no Bluetooth headphones are connected.

## 💡 Inspiration

Inspired by [christmas-tree-in-text](https://github.com/thedesignely/christmas-tree-in-text). This version is written from scratch, with its own gestures, ornaments, wishes and Reel mode.

---

Made with 💗 by [@shetechstyle](https://github.com/shetechstyle)
