# StreamSpotter — HW2 User Evaluation & V2 Iteration Report

## 1. Overview of the Evaluation Process
To validate Version 1 (V1) of **StreamSpotter** and plan improvements for Version 2 (V2), we reached out to our 5 assigned peer reviewer teams with our public GitHub repository link and instructions to test `index.html` before answering our interview questions.

We collected structured feedback from **4 out of 5 reviewer teams** (Team 5 was contacted and remains pending at the time of writing). Each team tested the interactive V1 mockup and answered questions regarding target audience, initial actions, friction points, suggested additions, and core strengths.

---

## 2. Summary of Reviewer Feedback

### Reviewer Team 1
* **Target Audience:** Correctly identified as livestreamers looking to attract more viewers by choosing the right time to go live.
* **First Action:** Explored the interface to understand how it works, selected a game, and clicked *"Run Predictive Model"* to see the suggested time.
* **Hesitations / Friction Points:** When changing the selected game and clicking the button again, the output remained identical (`19:30 EET` and `+42%`). This made them doubt whether the app actually accounted for user input.
* **Suggested Additions:** A clearer explanation of the app's purpose and how it works, as it was not immediately obvious on first glance.
* **What They Liked Most:** Very simple to operate with no complicated steps.

### Reviewer Team 2
* **Target Audience:** Correctly identified as live streamers.
* **First Action:** Attempted to select a server/region.
* **Hesitations / Friction Points:** After generating a prediction, switching to a different game did not update the result without refreshing the page — and all selections produced the same static output.
* **Suggested Additions:** More features, distinct dynamic results per selection, and more personalized criteria (noting that basic viewership numbers can be checked elsewhere).
* **What They Liked Most:** Original concept.

### Reviewer Team 3
* **Target Audience:** Correctly identified as streamers looking for the best time to broadcast a specific game.
* **First Action:** Tested the main flow by selecting FIFA (EA Sports FC) and Europe to check the recommended go-live time.
* **Hesitations / Friction Points:** Did not get stuck; found the app simple, understandable, and easy to use.
* **Suggested Additions:** More detailed insights, a smoother and more polished UI (described V1 as somewhat "raw"), and historical statistics from previous days.
* **What They Liked Most:** Very original idea compared to other apps reviewed, with a strong core feature.

### Reviewer Team 4
* **Target Audience:** Initially unclear which platforms the app was meant for; only understood it targeted livestreamers (e.g., Twitch) after reading the GitHub `README.md`.
* **First Action:** Browsed the list of available games.
* **Hesitations / Friction Points:** Confused by the fact that the app consisted of only a single screen with no navigation or follow-up actions.
* **Suggested Additions:** Additional pages (e.g., statistics and streaming tips), more games and timezones, a user profile section, renaming the *"Run Predictive Model"* button to something more user-friendly, and a more visually appealing design.
* **What They Liked Most:** Good core idea, though it needed additional features to feel complete and genuinely useful.

---

## 3. Changes Implemented in V2 (and Justifications)

Based on the recurring patterns across all four interviews, we implemented the following upgrades in **StreamSpotter V2**:

| Issue / Feedback | Source | V2 Implementation & Justification |
| :--- | :--- | :--- |
| **Static output & need to refresh** | Teams 1, 2 | **Dynamic Forecast Engine:** Predictions now recalculate immediately on selection change or button click (no refresh required) based on game, platform, timezone, and channel size. |
| **Unclear purpose, platform, and technical button label** | Teams 1, 4 | **Clear Onboarding & Platform Selector:** Added a concise intro banner explaining the app, interactive platform pills (**Twitch / Kick / YouTube**), and renamed *"Run Predictive Model"* to **"Find Best Go-Live Time"**. |
| **Need for more personalization & options** | Teams 2, 4 | **Expanded Inputs & Channel Size:** Expanded the catalog to 6 games and 5 timezones, and added a **Channel Size** selector (*New / Growing / Established*) that adjusts the recommended window and competition strategy to differentiate StreamSpotter from generic viewership trackers. |
| **Single-page limitation & missing depth** | Teams 3, 4 | **Multi-Screen Navigation (4 Tabs):** Added a mobile bottom navigation bar with **Forecast** (optimal window, hourly opportunity chart, and *"Why this time?"* AI explanation), **Trends** (7-day historical demand and daily competition breakdown), **Tips** (personalized growth advice), and **Profile**. |
| **"Raw" visual design vs. preserving simplicity** | Teams 1, 3, 4 | **Polished Mobile-First Dark UI:** Redesigned the layout with a modern dark theme, clear visual hierarchy, and interactive charts while keeping the core forecast accessible in a single tap on the main screen. |

---

## 4. Suggestions Not Implemented (and Why)

1. **Full Account Registration / Login Screen** *(suggested by Team 4 as part of profile creation)*
   * **Why not implemented:** Teams 1 and 3 specifically praised StreamSpotter's simplicity and lack of complicated steps. Adding a mandatory sign-up/login flow in an interactive prototype creates unnecessary friction without adding value. Instead, we implemented a lightweight **Profile** tab where users can set and apply their default channel preferences immediately without credentials.
2. **Live Streaming Platform API Integration (Real-Time Twitch/Kick/YouTube Data)** *(implied by requests for live stats/personalization)*
   * **Why not implemented:** Connecting live third-party APIs requires backend servers, API keys, and authentication, which are outside the scope of a standalone client-side mockup. To keep the prototype zero-install (opening via a single click on `index.html`), V2 uses realistic, structured datasets per game, platform, and channel tier to accurately simulate the full AI forecasting experience.
