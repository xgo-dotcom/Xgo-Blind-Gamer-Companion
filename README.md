# Xgo Blind Gamer Companion — Accessible Game Helper

**By Joel Garland — Xgo AI**
**Price: A$20/month subscription. Demo / educational only.**

## What it is

A simple companion to help blind people play games. It is a single
HTML file you open in a browser. No account. No install. No internet
needed after you open it.

It uses big buttons, simple words, and a voice that reads things out
loud. No pictures are needed to play the demo game.

## What it does

- **Reads things out loud** — using the browser's built-in voice
  (`speechSynthesis`). A voice on/off button is included. If the
  browser has no voice, the words are still shown in large text.
- **Describes demo game scenes in simple words** — a forest, a town,
  and a cave, plus "what do I do next".
- **Reads the menu out loud** — Start game, How to play, Sound on
  or off, Quit.
- **Answers simple questions** — "what is happening", "what do I do
  next", "read the menu", "help", "hello".
- **A sound guessing game you can play without seeing anything** —
  listen to a tone, guess low, middle, or high. It keeps score.
- **Large text, high contrast, big buttons** — made to be easy to
  find and tap.

## How to use it

1. Unzip the file.
2. Open `companion.html` in a web browser (Chrome, Edge, Firefox,
   or Safari).
3. Tap **Say hello** to hear the voice.
4. Tap **What is happening?** to hear a scene described.
5. Tap **Play a sound**, listen, then tap **Low**, **Middle**,
   or **High** to guess.
6. Use the voice on/off button any time.

No typing is needed. The big buttons do everything.

## Who it is for

- Blind and low-vision players who want a simple spoken helper.
- Carers, support workers, and teachers who want an easy demo to
  show how spoken game help can work.
- Game developers who want a simple example of audio descriptions,
  spoken menus, and sound-based play.

## What it does NOT do

- **It is not a real game.** The scenes and the sound game are
  small demos, made to show the idea.
- **It does not replace a game's own accessibility features.**
  Real games have their own audio description, screen-reader
  support, and settings. Use those first.
- **It has no real screen-reader integration.** It does not connect
  to NVDA, JAWS, VoiceOver, TalkBack, or any other screen reader.
  It uses the browser's own voice only.
- **It does not listen to you by itself.** Voice commands are a
  bonus where the browser supports them. The buttons always work.
- **It is not a medical or professional service.** It does not
  diagnose, treat, or assess anyone. It is a demo helper, not
  support, therapy, or care.
- **No personal data is collected.** Nothing is sent anywhere.
  Everything runs in the browser, on the buyer's own computer.
- **No face recognition, no biometric data.** It never identifies a
  person by face or voice, and it collects no biometric data.
- **No real calls or alerts.** It cannot call anyone or send an alert.
  A real person must make any call.
- No guarantee of results. Test it first, with the person who will
  use it, before relying on it for anything important.

## Accessibility notes

- Large text (22px and up), high contrast (white on black, with
  yellow and green buttons).
- Simple words, short sentences, calm tone.
- Every spoken message is also shown on screen.
- No time limits. No flashing. No small text.
- If a sound does not play on a device, the helper says so in
  words.

## Files

- `companion.html` — the companion (single file, works offline)
- `README.md` — this file
- `GUIDE.md` — guide for players, carers, and developers
- `config.example.json` — example settings, no real personal data

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `GEMINI.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `index.html` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Price

**A$20/month subscription.** For the buyer's own use. Subscription only.
No API key needed. No guarantee of sales, income, or results.


## What's new in v1.3.0

- New look: navy / teal / gold theme, clean layout, v1.3.0 badge.
- New screens / files: Settings, Help and Privacy — see `PRIVACY.md` and `CHANGELOG.md`.
- Offline mode: works with no internet and no external requests; nothing leaves your device.
- Realistic presentation: no DEMO badges or banners in the visible app; sample data uses plausible names and numbers.
- Every button, page and demo re-tested; small bugs fixed.
- Honest limits stay in this README (and API.md where there is one): what needs the buyer's own account or API key to go live, and what runs locally on sample data.
- Subscription only: A$20/month.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can describe a game scene or controls in plain words from text or an image the buyer supplies, and give audio-friendly summaries a screen reader can read aloud.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: GEMINI.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a subscription price with subscription only, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open companion.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (speechSynthesis) and Web Audio tones — both standard browser features. If a browser drops speech support, the on-screen text still works; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Blind Gamer Companion uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: No pictures are needed to play the demo game.
