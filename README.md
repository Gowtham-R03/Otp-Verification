# OTP Verification — Animated UI

A polished, animated **4-digit OTP (One-Time Password) verification** screen built with **React + Vite + Framer Motion**.

It shows a slick verification flow: digits drop into the boxes, a green glow sweeps across them, the boxes merge into a circle, and an animated checkmark draws itself on success.

## ✨ Features.

- **Auto mode** — the screen self-types a demo code and loops forever (great for screen recordings / reels).
- **Manual mode** — type your own 4 digits; it auto-verifies once all boxes are filled.
- Smooth Framer Motion animations: glowing active box, verifying glow sweep, box-to-checkmark morph, ambient success glow.
- Fully responsive, dark themed, zero backend — pure front-end demo.

## 🛠️ Tech Stack

- [React 18](https://react.dev/)
- [Vite 5](https://vitejs.dev/) — dev server & build tool
- [Framer Motion 11](https://www.framer.com/motion/) — animations

## 🚀 Run It Locally

You need [Node.js](https://nodejs.org/) (v18+) installed.

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev
```

Then open the URL shown in the terminal (usually **http://localhost:5173**).

## 📦 Other Commands

```bash
npm run build     # build for production into dist/
npm run preview   # preview the production build locally
```

## 📁 Project Structure

```
src/
  main.jsx            # React entry point
  OtpVerification.jsx # the OTP component (all the animation logic)
  styles.css          # styling
index.html            # HTML shell
vite.config.js        # Vite + React plugin config
```

## 🎛️ Customize

Open [src/OtpVerification.jsx](src/OtpVerification.jsx) to tweak:

- `LEN` — number of OTP boxes (default `4`)
- `DEMO_CODE` — the code auto-mode types (default `"6565"`)
- `TIMELINE` — every animation timing (focus, per-digit delay, verify glow, success hold, etc.)

---

Built for fun & content. Feel free to fork, remix, and use in your own projects. 🚀
