# 📸 Spark Booth — Online Photobooth

A photobooth that runs entirely in your browser. No servers, no uploads, no sign-ups — point your webcam, pick a filter, strike a pose, and download your photo strip.

Everything lives in a single file: **`index.html`** (HTML + CSS + JavaScript, zero dependencies).

---

## ✨ Features

| Feature | Details |
|---|---|
| Live preview | Mirrored webcam view, just like a real booth |
| Filters | Normal, Noir, Sepia, Vintage, Cool, Dreamy |
| Shot modes | Single (1), Classic (3), Strip (4) |
| Countdown | 3-second countdown with a beep before every shot |
| Photo strip | Auto-assembled vertical strip with header, frames, and date/time |
| Download | Saves the finished strip as a PNG |
| Privacy | 100% client-side — photos never leave your device |

---

## 🚀 Getting Started

### Option 1 — Open directly
1. Download / copy `index.html`
2. Double-click it to open in **Chrome** or **Edge**
3. Click **Start Camera** and allow the permission

> ⚠️ Some browsers block camera access for files opened via `file://`. If that happens, use Option 2.

### Option 2 — Serve locally (recommended)
```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```
Then visit **http://localhost:8000** in your browser.

> 💡 Browsers only allow camera access on **`https://`** or **`http://localhost`**. To deploy publicly, host it on HTTPS (GitHub Pages, Netlify, Vercel, etc. all work — it's just one static file).

---

## 🖥️ How to Use

1. Click **Start Camera** — grant webcam access when prompted
2. Pick a filter from the filter row
3. Choose how many shots you want (1, 3, or 4)
4. Hit **Capture** — you'll get a 3-2-1 countdown before each shot
5. Your strip appears on the right panel — click **⬇ Download** to save it
6. Not happy? Click **Retake** and go again

---

## 🎨 Customization

All the interesting bits are in `index.html`. Search for these to tweak:

| What | Where |
|---|---|
| Brand name & tagline | `<header>` block, and `"SPARK BOOTH"` in `drawStrip()` |
| Colors | `:root` CSS variables (`--accent`, `--accent2`, `--bg`, ...) |
| Filters | The `FILTERS` array in the script |
| Countdown length | `await countdown(3)` in the capture flow |
| Frame size | `grabFrame()` — `w` and `h` constants (default 600×450) |
| Strip styling | `drawStrip()` — padding, header/footer heights, decorations |

### Add your own filter
Append to the `FILTERS` array:
```js
{ name: "Sunset", css: "saturate(1.5) hue-rotate(-15deg) contrast(1.1)" }
```
Any CSS `filter` value works (grayscale, sepia, blur, hue-rotate, ...).

---

## 🛠️ Tech Notes

- Built with vanilla **HTML / CSS / JavaScript** — no frameworks, no build step
- Uses `navigator.mediaDevices.getUserMedia()` for camera access
- Frames are drawn to an offscreen `<canvas>` with `ctx.filter` for baked-in filters
- The final strip is composited on `#stripCanvas` and exported via `toDataURL()`
- Countdown beeps use the Web Audio API (optional — fails silently if blocked)

## 📋 Browser Support

| Browser | Status |
|---|---|
| Chrome / Edge | ✅ Fully supported |
| Firefox | ✅ Fully supported |
| Safari | ✅ Supported (macOS 13+ / iOS 14.5+ for `ctx.filter`) |
| IE 11 | ❌ Not supported |

---

## 📄 License

Free to use, copy, and modify — it's yours. Enjoy the booth! 🎉
