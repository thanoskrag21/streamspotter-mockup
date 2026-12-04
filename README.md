# StreamSpotter — Interactive Mobile Mockup (V2)

**StreamSpotter** is an interactive mobile app mockup designed for live streamers on **Twitch, Kick, and YouTube** who want to maximize their audience reach. Instead of guessing when to go live, streamers can use StreamSpotter to discover the optimal time window tailored to their game, timezone, platform, and channel size.

> **Note:** This is an interactive university prototype (HW2 / V2). All predictions, hourly scores, and 7-day trends use structured simulated datasets to demonstrate the app's concept and user flow without requiring external APIs or installation.

---

## AI Functionality: Personalized Predictive Model
StreamSpotter is built around a **predictive model** that forecasts the best time of day to start a livestream. It combines:
* **Viewer demand vs. live competition** per game and platform
* **Global timezone offsets** to identify high-overlap audience windows
* **Channel-size personalization** (*New, Growing, Established*) so smaller streamers avoid peak saturation
* **Explainable AI ("Why this time?")** summarizing the reasoning behind each forecast

---

## What's New in V2
Following peer-review interviews with 4 reviewer teams (documented in [`REPORT.md`](./REPORT.md)), V2 introduces:
* **Dynamic Forecasts:** Instant recalculation across 6 games, 3 platforms, 5 timezones, and 3 channel sizes (no page refresh needed).
* **4-Tab Mobile Navigation:** **Forecast** (with hourly opportunity bar chart & AI explanation), **Trends** (past 7 days demand & daily competition), **Tips** (personalized growth advice), and **Profile** (saved streamer defaults without login friction).
* **Upgraded UI & UX:** Clearer onboarding copy, user-friendly CTA (*"Find Best Go-Live Time"*), and a polished mobile-first dark interface.

---

## How to Run the Mockup
No installations, servers, or dependencies are required.
1. Click on `index.html` in this repository and download it (or click **Code → Download ZIP** and extract it).
2. Double-click `index.html` to open it directly in any web browser (Chrome, Edge, Firefox, Safari).
3. Select your **Platform**, **Game**, **Timezone**, and **Channel Size**, then explore the **Forecast**, **Trends**, **Tips**, and **Profile** tabs.

---

## Repository Contents
* `index.html` — Standalone interactive V2 mobile mockup
* `REPORT.md` — Peer-review interview findings and V2 change justifications
* `README.md` — Project overview and usage instructions
