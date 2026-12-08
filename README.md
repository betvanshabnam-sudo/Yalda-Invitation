# Invitation-
Build a single-page, mobile-first digital invitation website for a Yalda Night (شب یلدا) party, ready to push to a GitHub repository and deploy on GitHub Pages.

## Tech stack
- Vite + React + TypeScript
- Tailwind CSS
- Framer Motion for animations
- No backend. Fully static.
- Repo name: yalda-golden-letter
- Add a GitHub Actions workflow (.github/workflows/deploy.yml) that builds on push to main and deploys to GitHub Pages. Set `base: '/yalda-golden-letter/'` in vite.config.ts.

## Language & direction
- The whole UI is in Persian (Farsi). Set <html lang="fa" dir="rtl">.
- Use the Google Fonts "Vazirmatn" for body text and "Lalezar" (or "Amiri") for headings.
- Show all numbers as Persian digits (۰–۹).

## Metadata
- <title>: دعوتنامه شب یلدای سارا و سینا
- Meta description: شب یلدا با انار، فال حافظ و قصه‌گویی در خانه سارا و سینا
- Open Graph and Twitter card tags that use /og-pomegranate.png as the preview image.
- Favicon: a small pomegranate.

## Visual style
- Theme: warm, elegant, "golden letter" on a winter night.
- Background: deep night gradient (#1a0b14 → #3b0d1e) with a faint starfield and slowly falling snow particles.
- Accent colors: pomegranate red (#b3122e), gold (#d4af37 / #f3d98b), cream paper (#f7ecd7).
- Paper texture on the letter, a gold foil look on headings, soft glow and shadows.

## Screen 1: the closed envelope (landing)
Centered on screen:
1. Small fade-in line: «نامه‌ای برای شما رسیده...»
2. A cream/gold envelope illustration with a red wax seal in the center. The seal shows a pomegranate emblem.
3. Under the envelope: heading «شب یلدا», then «سارا و سینا», then the date «۳۰ آذر ۱۴۰۵».
4. A pomegranate illustration (inline SVG or /pomegranate.png).
5. Gently pulsing hint text: «برای گشودن، روی مُهر بزنید»
- The seal has a subtle breathing/glow animation to invite a tap.

## Interaction: opening the letter
When the user taps or clicks the seal:
1. The seal cracks and fades out (scale + rotate + opacity).
2. The envelope flap opens with a 3D rotateX animation.
3. The letter slides up out of the envelope and expands to fill the screen.
4. A short burst of pomegranate seeds / gold sparkles.
5. Optional: soft background music (a traditional Persian instrumental) with a mute/unmute toggle in a corner. Audio must start only after the tap, never autoplay.
- Keyboard accessible: the seal is a <button> with aria-label «باز کردن نامه». Respect prefers-reduced-motion by using simple fades instead.

## Screen 2: the opened letter (content)
On the cream paper card, in this order:
- Greeting: «مهمان عزیز،»
- Invitation paragraph (editable placeholder):
  «بلندترین شب سال را با انار و هندوانه، فال حافظ و قصه‌گویی، در کنار هم جشن می‌گیریم. خوشحال می‌شویم میزبان شما باشیم.»
- Details block with small gold icons:
  - 📅 تاریخ: یکشنبه، ۳۰ آذر ۱۴۰۵
  - 🕗 ساعت: ۲۰:۰۰
  - 📍 مکان: خانه سارا و سینا — [ADDRESS PLACEHOLDER]
- A "Map" button that opens a Google Maps / Neshan link (placeholder URL).
- An "Add to calendar" button that downloads an .ics file for the event (2026-12-21, 20:00, Asia/Tehran).
- A "Hafez fortune" (فال حافظ) button: shows a random couplet from a small local array of 5–10 Hafez couplets in a gold-framed modal, with a fade animation.
- A countdown to the event (days / hours / minutes) in Persian digits.
- Signature at the bottom in a calligraphic style: «با مهر، سارا و سینا»
- A small "close / back to envelope" button.

## RSVP (optional, static)
- Two buttons: «می‌آیم» and «متأسفانه نمی‌توانم».
- Each opens a prefilled WhatsApp or Telegram message to the host (placeholder phone number / username). No server.

## Content config
Keep all editable text, the date, the time, the address, links, phone number, and Hafez couplets in one file, src/config.ts, so the hosts can change them without touching components.

## Assets
- public/pomegranate.png (or an inline SVG pomegranate)
- public/og-pomegranate.png (1200×630)
- public/music.mp3 (optional, placeholder)

## Project structure
src/
  components/Envelope.tsx
  components/WaxSeal.tsx
  components/Letter.tsx
  components/HafezModal.tsx
  components/Countdown.tsx
  components/Snowfall.tsx
  config.ts
  App.tsx
  main.tsx
  index.css

## Quality
- Looks great on a 375px-wide phone first, then centered on desktop (max-width ~480px for the letter).
- Lighthouse 90+ on performance and accessibility.
- No console errors. No external trackers.

## README.md
Write it in English and Persian. Include: project description, a screenshot placeholder, how to run (`npm install`, `npm run dev`), how to edit src/config.ts, and how to deploy to GitHub Pages (Settings → Pages → Source: GitHub Actions).

## Git
- Add a .gitignore for Node/Vite.
- First commit message: "Initial commit: Yalda Night golden letter invitation"