# SpeakUp English

SpeakUp English is a mobile-first web app for learning and practising English. It works in the browser, can be installed on Android as a Progressive Web App (PWA), and combines a free learning core with an optional Premium section.

**Live app:** https://shoaibs5.github.io/Speakup-English/
**Support:** see the Contact page in the app.

> Status: actively developed. Draft documentation, written from the current code. Not legal advice.

## What it does

Learners follow structured lessons, practise speaking and vocabulary, and track their progress. Speaking exercises use the browser's text-to-speech and speech recognition, so they work only where the browser supports them. The app shows the words the browser recognised; it does **not** score pronunciation, and it is **not** an official English qualification.

## Free features

- Welcome screen with Google sign-in or guest mode
- A1 Beginner course, lessons 1 to 20, and A2 Elementary, lessons 1 to 8, each with explanation, examples to listen to and say, vocabulary and a five-question quiz with review
- Quick lessons, grammar topics and general quizzes
- Informal placement test (25 questions)
- Vocabulary: flashcards, spaced review, quiz and browse, with optional personal translations
- Speaking trainer with voice choice, listen, slow playback and microphone practice
- Conversation Practice: 12 scripted scenarios at 3 levels, with hints and review
- Free 7-day plan, daily goal, streak and progress dashboard
- Feedback form, installable PWA, offline helper

## Premium features

Premium is prepaid access for a week, a month or a year. It does not renew automatically. There is no card checkout; the owner confirms payments by hand and opens access in the owner screen.

- A1 Beginner lessons 21 to 30
- 30-day speaking course
- Job interview practice
- Business English

Premium lesson text is **not stored in this repository or in the app file**. It is stored in Firestore and served only to accounts with active access.

## Firebase integration

| Service | Use |
|---|---|
| Authentication | Google sign-in. Sign-in lasts for the current app session. |
| Firestore | Progress sync, access requests, Premium access records, Premium lesson text, owner payment instructions |

Collections: `users`, `accessRequests`, `entitlements`, `premiumLessons`, `paymentInfo`. Access is enforced by Firestore security rules, kept in `firestore.rules`. The Firebase web configuration in `index.html` is public by design; security comes from the rules, not from hiding it.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | The whole app (single page: interface, logic and free content) |
| `sw.js` | Service worker: offline helper |
| `manifest.json` | PWA install information |
| `premium.html`, `terms.html`, `privacy.html`, `refund.html`, `contact.html` | Public information pages |
| `icon-v3-*.png`, `favicon-v3-32.png`, `apple-touch-icon-v3.png` | Current icons |
| `firestore.rules` | Saved copy of the Firestore security rules |
| `TESTING.md` | Manual test checklist |
| `README.md` | This file |

## Run it

The app needs no build step.

1. Download or clone the repository.
2. Serve the folder over HTTP, for example `python3 -m http.server 8000`, and open `http://localhost:8000/`.
3. Google sign-in works only on domains authorised in Firebase Authentication (`localhost` and the live site). Opening `index.html` as a file works for free content, but sign-in and the service worker will not.

## Deploy

The app is hosted on GitHub Pages.

1. Repository **Settings**, then **Pages**.
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Every commit to `main` publishes automatically. Wait a couple of minutes, then reload the app twice to pick up the new version.

Firestore rules are **not** deployed by GitHub. Publish them in the Firebase Console (Firestore Database, then Rules) after checking `firestore.rules`.

## Security notes

- Never commit Premium lesson text, passwords, private keys or personal data.
- The owner screen is a convenience; Firestore rules enforce who can read or write.
- Enable 2-step verification on the owner's Google account.

## Licence

All rights reserved unless the owner states otherwise.
