# Our Conversations

A private notebook for Kiefer and Ashley to work through the big conversations before engagement, one topic at a time. Every topic has a **His** answer and a **Hers** answer side by side.

**Live app:** https://kieferhowland-design.github.io/our-conversations/

## How it works

- **Each phone keeps its own answers.** Everything is saved on the device (localStorage). There are no accounts and no server.
- **Sharing is a link.** "Send my answers" packs your answers, your statement, and the shared notes and lists into a link (compressed into the URL itself). Opening it on the other phone adds them. Newer edits win; nothing is deleted.
- **Private journal** never leaves the phone and is never included in a link.
- **Install it** from Safari or Chrome with "Add to Home Screen". It works offline.
- **Nothing personal is in this repo.** The code is public; the answers only exist on your phones and in the links you send each other.

> On iPhone, an app added to the Home Screen keeps its own storage, separate from Safari. If a link opens in Safari instead of the installed app, copy it and paste it into **Send & receive → Add answers** inside the app.

## Modules

0. Where We Are · 1. Engagement & Timeline · 2. Faith & Beliefs · 3. Career, Money & Future · 4. Everyday Life & Foundations · 5. Our Question List (29 questions, add your own) · 6. Counseling & Next Steps

Plus the His & Hers "where we're at" page, a parking lot, ground rules, and a copy-summary button for each module to bring to a counselor.

## Files

| File | |
|---|---|
| `index.html` | The whole app: content, styles and script |
| `sw.js` | Offline cache (network first) |
| `manifest.webmanifest`, `icon*` | Home-screen install |
| `.github/workflows/deploy.yml` | Deploys to GitHub Pages on every push to `main` |

To edit topics or questions, change the `MODS` list near the top of the script in `index.html`. Keep existing ids (`t1-2`, `q14` and so on) the same so saved answers stay attached.

Settings → Pages → Source must be **GitHub Actions**.
