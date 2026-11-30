# Conuco — the field assistant that works without signal

Conuco helps small farmers diagnose crop problems, plan the day from the weather, share market prices and outbreak warnings, and keep a farm log, **on their own device first**. It is built on **Firebase AI Logic hybrid inference**: Gemini Nano on the device, Gemini in the cloud only with consent.

- **Demo video (under 3 min):** https://www.youtube.com/watch?v=giLmEGgzpok
- Live web app: https://petiht.com/conuco
- Android APK: https://petiht.com/conuco/download/conuco.apk
- Languages: Spanish and English. Built for the Dominican Republic first; works anywhere (Open-Meteo weather, any currency).

<table>
<tr>
<td width="50%" valign="top"><img src="docs/img/on-device.jpg" alt="Conuco in Chrome on a laptop: Gemini Nano diagnoses Black Sigatoka on a banana leaf on the device, with a confidence ring and the badge 'On this device, photo never left'."><p><b>Crop doctor on the device.</b> Gemini Nano diagnoses Black Sigatoka in Chrome on a laptop. The photo never leaves.</p></td>
<td width="50%" valign="top"><img src="docs/img/doctor.jpg" alt="The Conuco Android app on a phone without Gemini Nano, asking 'Send this photo to the cloud?' before a diagnosis."><p><b>Consent before the cloud.</b> On a phone without Gemini Nano, Conuco asks before the photo leaves.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/img/alerts.jpg" alt="Android notifications from Conuco: an outbreak near you, high fungus risk, and the next safe spray window."><p><b>Smart alerts.</b> Checked every 6 hours, also offline: outbreaks nearby, fungus risk, the next safe spray window.</p></td>
<td width="50%" valign="top"><img src="docs/img/outbreak-map.jpg" alt="The Conuco outbreak map showing plant problems reported near Santiago, Dominican Republic."><p><b>Outbreak map.</b> One tap warns neighbours in an 11 km area, never the exact farm.</p></td>
</tr>
</table>

## How Conuco decides where a diagnosis runs

```mermaid
flowchart TD
  photo["Leaf photo"] --> strip["Redrawn on the device:<br/>EXIF and GPS removed, 768 px"]
  strip --> nano{"Gemini Nano on this device?"}
  nano -->|yes| dev["Gemini Nano<br/>ONLY_ON_DEVICE"]
  nano -->|no| ask["Ask the farmer first"]
  dev --> conf{"Confidence above the<br/>Remote Config floor?"}
  conf -->|yes| show["Diagnosis, severity, actions<br/>+ where it ran and why"]
  conf -->|no| ask
  ask -->|yes| cloud["Gemini in the cloud<br/>ONLY_IN_CLOUD, behind App Check"]
  ask -->|no| guide["Symptom guide, works with no AI"]
  cloud --> agree["Second opinion: agree or disagree<br/>with the device answer"] --> show
  show --> safe["Safety filter: no pesticide doses,<br/>points to the label and the extension officer"]
```

## Measured results

These are real runs, not simulations. The on-device times come from Chrome on a CPU-only laptop with no graphics card. Machines with a GPU or phones with AICore are much faster.

| Test | Where it ran | Result | Time | Sent |
|---|---|---|---|---|
| Black Sigatoka banana leaf photo | Gemini Nano on the device | **Correct**: fungus, 70% confidence | 33 s | 0 bytes, photo never left |
| Spanish day brief from the forecast | Gemini Nano on the device | Plain-language plan for the day | 44 s | 0 bytes |
| Farming question in "Ask Conuco" | Gemini Nano on the device | Answered | 20 s | 0 bytes |
| Coffee leaf rust photo, cloud second opinion | Gemini in the cloud, after consent | **Correct**: coffee leaf rust, 95% | 4 s | that one photo, EXIF removed |

Android unit tests cover the offline rules, community data and strings: `cd android && ./gradlew test` (`RulesTest`, `CommunityTest`, `StringsTest`).

## The problem

Smallholder farmers lose a large share of each harvest to pests and diseases. FAO puts global crop losses to them at up to 40%. Help often arrives too late. Agronomists are few, the signal in the hills is weak, and data plans are expensive. A farmer with a sick plantain leaf needs an answer in the field, in Spanish, without uploading their life to a server.

## Value proposition

- **For whom:** small family farms (*conucos*) in the Dominican Republic first: plantain, banana, beans, cassava, cacao, coffee. The app works anywhere the weather API reaches.
- **What they get:** a crop doctor in the pocket that is honest about its confidence. The forecast becomes clear decisions: spray now or not, water or not, how high the fungus risk is. They also get warnings from neighbours, real market prices and a farm log. Everything works offline.
- **Why on-device first:** Gemini Nano diagnoses where the farmer stands, with no signal and no data cost. The photo leaves the phone only for a cloud second opinion the farmer approves. The app strips EXIF and GPS from the photo and never stores it.
- **Why it is safe:** it never gives pesticide doses, and it points to the product label and the extension officer. When the AI is unavailable, a symptom guide still works on any phone.

## Where Firebase AI Logic runs in the code

| What | File |
|---|---|
| Web: `getAI` with `GoogleAIBackend`, App Check (reCAPTCHA Enterprise) and Remote Config | [client/src/firebase.js#L26-L68](client/src/firebase.js#L26-L68) |
| Web: `getGenerativeModel` with hybrid `mode` | [client/src/ai.js#L87](client/src/ai.js#L87) |
| Web: `generateContent` and `inferenceSource` | [client/src/ai.js#L142-L144](client/src/ai.js#L142-L144) |
| Android: `Firebase.ai(...).generativeModel` with `OnDeviceConfig` | [android/.../Ai.kt#L110-L118](android/app/src/main/java/com/petiht/conuco/Ai.kt#L110-L118) |
| Android: `generateContent` and `inferenceSource` | [android/.../Ai.kt#L125-L127](android/app/src/main/java/com/petiht/conuco/Ai.kt#L125-L127) |
| Android: diagnosis `ONLY_ON_DEVICE`, then a cloud second opinion `ONLY_IN_CLOUD`; day brief and Ask Conuco `PREFER_ON_DEVICE` | [android/.../Ai.kt#L223-L320](android/app/src/main/java/com/petiht/conuco/Ai.kt#L223-L320) |

## What it does

| Feature | How it runs |
| --- | --- |
| **Crop doctor** — photo → problem, confidence, severity, signs, actions, prevention | Gemini Nano on the device (`ONLY_ON_DEVICE`). If confidence is under the Remote Config floor, a **cloud second opinion** (`ONLY_IN_CLOUD`) after the farmer says yes, with an agree/disagree check |
| **Photo privacy** | The photo is redrawn on a canvas (EXIF/GPS removed) and resized to 768 px before any AI sees it. Photos are never stored |
| **Safety** | No pesticide doses: a filter removes doses and banned chemicals from any AI text and points to the label and the extension officer |
| **Today** — spray window, watering, fungus risk, heat, heavy rain | Deterministic rules on the Open-Meteo forecast (FAO-56 water balance, leaf-wetness hours). Cached for offline use. Gemini Nano explains the day in plain words (`PREFER_ON_DEVICE`), read aloud with on-device speech |
| **Outbreak map** | One tap shares crop + problem + an 11 km cell. Leaflet map (web), offline radar (Android), alerts when a problem spreads near you |
| **Market prices** | Crowdsourced reports; median, range, trend and best nearby market per crop and unit |
| **Farm log** | Plots, work, costs and sales; voice dictation; Firestore offline persistence with "waiting to sync" markers |
| **Ask Conuco** | Voice or text, answered by Gemini Nano. Optional Google Search grounding (Remote Config switch; needs a paid Gemini API tier) |
| **Symptom guide** | Works with no AI at all, on any phone |

## Firebase

- **AI Logic** (Gemini Developer API) with hybrid inference on web (`firebase` 13.4) and Android (`firebase-ai` 18.2 + `firebase-ai-ondevice`).
- **App Check**: reCAPTCHA Enterprise (web), Play Integrity (Android); enforced on AI Logic.
- **Firestore**: offline-first, strict rules in `firestore.rules` (owner-only farm data; validated, coarse, name-free community data).
- **Authentication**: anonymous start, email upgrade.
- **Remote Config**: cloud model, Nano languages, confidence floor, cloud-photo kill switch, grounding switch, outbreak radius and threshold, price window, spray wind limit.
- **Analytics**: features and where the AI ran, never content.

## Layout

```
client/   web app source (vanilla JS + esbuild): ai.js (hybrid engine), rules.js, weather.js, store.js, app.js …
web/      static site served at petiht.com/conuco (index.html landing, app.html app, sw.js, .htaccess CSP)
android/  Kotlin + Jetpack Compose app (com.petiht.conuco)
firestore.rules, remoteconfig.template.json
```

## Run it yourself

1. Create a Firebase project. Register a Web app, and an Android app with package `com.petiht.conuco` plus your signing SHA-256.
2. Turn on **Firebase AI Logic** (Gemini Developer API), **Authentication** (Anonymous + Email/Password), **Firestore**, **Remote Config**, **Analytics** and **App Check**. Use a reCAPTCHA Enterprise key for the web and Play Integrity for Android, and enforce App Check on AI Logic.
3. Publish [firestore.rules](firestore.rules) and [firestore.indexes.json](firestore.indexes.json). With the Firebase CLI, run `firebase deploy --only firestore`. Then create the Remote Config parameters listed in [remoteconfig.template.json](remoteconfig.template.json).
4. **Web:** put your Firebase config and reCAPTCHA site key in `client/src/firebase.js`. Then run `cd client && npm install && node build.mjs` and serve `web/` with any static server, for example `npx serve web`. Open `app.html`.
5. Optional: `client/tools/seed.mjs` loads sample Dominican prices and outbreak reports and sets up a demo account. Put your Firebase config in the script, set `SEED_EMAIL`, `SEED_PASS`, `DEMO_EMAIL` and `DEMO_PASS`, then run `node client/tools/seed.mjs`.
6. **Android:** put your values in `android/app/src/main/res/values/firebase.xml`. Then run `cd android && ./gradlew assembleRelease`, and set `CONUCO_KEYSTORE` / `CONUCO_KEYSTORE_PASS` to sign.
7. **On-device AI:** use desktop Chrome with Gemini Nano (about 22 GB of free disk, plus a GPU with more than 4 GB VRAM or 16 GB of RAM), or an Android phone with AICore. Without Nano, Conuco asks before using the cloud.

Sample photos: Wikimedia Commons (CC0 and CC BY-SA 3.0), see `web/samples/CREDITS.txt`.

Conuco gives general guidance, not professional agronomic advice. License: MIT (sample photos keep their own licences, see web/samples/CREDITS.txt).
