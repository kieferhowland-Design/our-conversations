# Our Conversations

A private notebook for Kiefer and Ashley to work through the big conversations before engagement, one topic at a time. Every topic has a **His** answer and a **Hers** answer side by side.

**Live app:** https://kieferhowland-design.github.io/our-conversations/

## How it works

- **Each phone keeps its own answers.** Everything is saved on the device (localStorage). There are no accounts and no server.
- **Sharing is a link.** "Send my answers" packs your answers, your statement, and the shared notes and lists into a link (compressed into the URL itself). Opening it on the other phone adds them. Newer edits win; nothing is deleted.
- **Private journal** never leaves the phone and is never included in a link.
- **Light or dark:** the sun/moon button in the header switches themes. It follows the phone until you tap it, then remembers your choice.
- **Install it** from Safari or Chrome with "Add to Home Screen". It works offline.
- **Nothing personal is in this repo.** The code is public; the answers only exist on your phones and in the links you send each other.

> On iPhone, an app added to the Home Screen keeps its own storage, separate from Safari. If a link opens in Safari instead of the installed app, copy it and paste it into **Send & receive → Add answers** inside the app.

## Modules

Where We Are · Where We Come From · Engagement & Timeline · Faith & Beliefs · Career, Money & Future · Everyday Life & Foundations · Our Question List (29 questions, add your own) · Counseling & Next Steps

Plus the His & Hers "where we're at" page, a parking lot, ground rules, and a copy-summary button for each part to bring to a counselor.

## How I grew up

After picking who you are, a short quiz (about 4 minutes, mostly one tap per question) asks about family, money, conflict and faith. It branches: two parents leads to questions about their marriage and each parent; one parent leads to what happened and how present the other parent was. At the end you choose whether to share it. "Do this later" (on the intro) and "Finish later" (on every question) save your place; Home then shows how many questions are left instead of the big quiz card.

- **Where We Come From** is built from the backgrounds: topics like money, conflict and love always appear; "When families come apart" or "Old hurts we carry" appear only when they apply.
- Related topics elsewhere (money, conflict, family, faith, love) show a folded **How we each grew up with this** panel.
- A background is only sent in your link if you chose to share it. Switching to private sends an empty copy so the other phone clears it.

Topics are one per screen with Previous / Next. Under the other person's answer you can tap **Same here**, **Love this** or **Let's talk**, and they see it under their own answer.

## Files

| File | |
|---|---|
| `index.html` | The whole app: content, styles and script |
| `sw.js` | Offline cache (network first) |
| `manifest.webmanifest`, `icon*` | Home-screen install |
| `.github/workflows/deploy.yml` | Deploys to GitHub Pages on every push to `main` |

To edit topics or questions, change the `MODS` list near the top of the script in `index.html` (quiz questions are `QZ`, background topics are `GEN`). Keep existing ids (`t1-2`, `q14` and so on) the same so saved answers stay attached.

Settings → Pages → Source must be **GitHub Actions**.
