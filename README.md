# 💕 Do You Miss Me?

A cute, playful single-page web app that asks one simple question: **"Do you miss me?"**

Hitting **Yes** triggers confetti and a shower of hearts. Hitting **No**... well, the Yes button keeps growing, the No button keeps changing its message, and eventually it starts running away before disappearing completely. 😝

Built just for fun, and you're welcome to use it too!

## ✨ Features

- 🐱 Cute animated cat GIFs
- 💗 Floating hearts in the background
- 📈 The "Yes" button grows bigger every time "No" is clicked
- 🏃 The "No" button dodges you after 8 clicks, then vanishes
- 🎉 Confetti and falling hearts when you say Yes
- 📤 Share button (uses the native share sheet on mobile, copies to clipboard on desktop)
- 📱 Fully responsive, works on phones, tablets, and desktops
- 📦 One file, no dependencies, no build step

## 🚀 Getting Started

### Run it locally

1. Clone this repo:
   ```bash
   git clone https://github.com/ja1rene/karil.git
   ```
2. Open `index.html` in your browser. That's it!

### Host it for free with GitHub Pages

1. Go to your repo's **Settings → Pages**
2. Under **Source**, choose the `main` branch and the `/ (root)` folder
3. Save, then wait a minute. Your page will be live at
   `https://ja1rene.github.io/karil/`

Send the link to someone special. 💌

## 🎨 Make It Your Own

Everything lives in `index.html`, so customizing is easy:

| What to change | Where to look |
| --- | --- |
| Main question | The `<h1>` inside `<section id="s1">` |
| "Yes" message and subtext | The `.yes-h`, `.yes-sub`, and `.pill` elements in `<section id="s2">` |
| Cat GIFs | The `<img src="...">` tags in both sections |
| "No" button messages | The `noLabels` array in the script |
| When the "No" button starts running | The `clicks === 8` check in `handleNo()` |
| Colors | The hex colors in the `<style>` block (the pinks, mostly) |
| Share text | The `txt` variable in `handleShare()` |

> 💡 **Tip:** The GIFs are loaded from external links (Pinterest and Tenor). If they ever stop loading, download your own GIFs into the repo and point the `src` to them, e.g. `src="images/cat.gif"`.

## 🛠️ Built With

- HTML
- CSS (animations, `clamp()` for responsive sizing)
- Vanilla JavaScript
- [Google Fonts](https://fonts.google.com/): Pacifico and Nunito

## 🤝 Contributing

It's a fun little project, but ideas and tweaks are welcome! Feel free to fork it, change the messages, and make it yours.

## 📄 License

Free to use and modify for personal fun. If you share it publicly, a little credit is appreciated. 💕

---

Made with 💗 just for fun.
