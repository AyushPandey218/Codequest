<p align="center">
  <img src="docs/assets/banner.png" alt="CodeQuest — solve coding quests, earn XP, climb the leaderboard and duel live" width="100%">
</p>

<p align="center">
  <a href="https://codequest.co.in/"><img alt="Live app" src="https://img.shields.io/badge/live-codequest.co.in-7c7cff?style=for-the-badge&labelColor=0b0a18"></a>
  <img alt="React + Vite" src="https://img.shields.io/badge/React_18-Vite_5-8fd3ff?style=for-the-badge&logo=react&logoColor=white&labelColor=0b0a18">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth_%2B_Firestore-ffc861?style=for-the-badge&logo=firebase&logoColor=white&labelColor=0b0a18">
  <img alt="Monaco" src="https://img.shields.io/badge/editor-Monaco-7ee0b0?style=for-the-badge&labelColor=0b0a18">
  <img alt="Licence" src="https://img.shields.io/badge/licence-all_rights_reserved-ff8a8a?style=for-the-badge&labelColor=0b0a18">
  <img alt="Copyright registered, Government of India" src="https://img.shields.io/badge/copyright-registered_%C2%B7_Govt_of_India-e8c468?style=for-the-badge&labelColor=0b0a18">
</p>

<p align="center">
  <b>Master your craft through epic quests.</b><br>
  A gamified coding platform where solving problems feels like a sport.
</p>

<p align="center">
  <a href="https://codequest.co.in/"><b>▶ Start your quest</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AyushPandey218/Codequest/issues">Report a bug</a>
  &nbsp;·&nbsp;
  <a href="#-develop">Run it locally</a>
</p>

<table>
  <tr>
    <td width="58%" valign="middle">
      <a href="https://codequest.co.in/"><img src="docs/assets/preview.webp" alt="CodeQuest landing page and the quest editor with a Python solution" width="100%"></a>
    </td>
    <td width="42%" valign="middle">
      <h2>Build. Ship.<br>Compete.</h2>
      <p>🎯 50 coding quests in 9 languages<br>⚔️ Live 1v1 Code Clash duels<br>🏆 XP, levels, streaks and a leaderboard</p>
    </td>
  </tr>
</table>

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 Quest arena</h3>
      50 challenges across arrays, strings, algorithms, dynamic programming, trees and more, from Easy to Expert. Test cases are always visible, with pass/fail and run time for each.
    </td>
    <td width="50%" valign="top">
      <h3>💻 A real editor, real code</h3>
      Write in the Monaco editor (the one inside VS Code) and run Python, JavaScript, Java, C++, Go, Rust, C#, TypeScript or Ruby.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>⚔️ Code Clash</h3>
      Live 1v1 coding duels with ELO ranking — win to climb, lose to fall — plus match history and win rate.
    </td>
    <td valign="top">
      <h3>📚 Learning academy</h3>
      Lesson tracks for Python, JavaScript, Java, C++, SQL and TypeScript, with structured learning paths and progress saved per lesson.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🏆 Leaderboard & achievements</h3>
      An animated podium for the top three, Today / Weekly / Monthly / All-time filters, live updates, and badges to unlock.
    </td>
    <td valign="top">
      <h3>👥 Community & admin</h3>
      Public profiles, a community forum and support tickets, with an admin panel for quests, users, moderation and analytics.
    </td>
  </tr>
</table>

## 🖥️ Screens

<p align="center">
  <img src="docs/assets/screen-landing.webp" width="49%" alt="Landing page: Master Your Craft Through Epic Quests">
  <img src="docs/assets/screen-quest.webp" width="49%" alt="Quest page with instructions, Monaco editor and test cases">
</p>
<p align="center">
  <img src="docs/assets/screen-dashboard.webp" width="49%" alt="Dashboard with XP, level, streak and the daily challenge">
  <img src="docs/assets/screen-leaderboard.webp" width="49%" alt="Hall of Legendary Coders leaderboard with the podium">
</p>
<p align="center">
  <img src="docs/assets/screen-learn.webp" width="49%" alt="Learning academy: pick your first programming language">
</p>
<p align="center"><sub>Landing · Quest editor · Dashboard · Leaderboard · Learning academy</sub></p>

## ⚡ How your code runs

| Language | Where it runs |
|---|---|
| **Python** | In your browser, with Pyodide (Python compiled to WebAssembly). |
| **JavaScript** | In your browser, inside a sandboxed Web Worker. |
| **Java, C++, Go, Rust, C#, TypeScript, Ruby** | On the server: a Vercel function (`api/execute.js`) sends it to the OneCompiler API. |

Results are checked against each quest's test cases, then XP, streaks and achievements are saved to Firestore.

## 🚀 Try it

1. Open **[codequest.co.in](https://codequest.co.in/)** and sign up with email or Google.
2. Pick a quest from the arena, or start a learning track in the academy.
3. Write your solution, press **Run Tests**, then **Submit** to earn XP.

## 🛠️ Built with

| Part | Tool |
|---|---|
| App | React 18 + Vite 5, React Router 6, Tailwind CSS 3 |
| Editor | Monaco Editor (`@monaco-editor/react`) |
| Accounts & data | Firebase Auth (email + Google) and Firestore real-time listeners |
| Code execution | Pyodide, a Web Worker, and the OneCompiler API through a Vercel function |
| Hosting | Vercel (site + serverless function) |

## 👩‍💻 Develop

Needs Node.js 18+.

```bash
git clone https://github.com/AyushPandey218/Codequest.git
cd Codequest
npm install
cp .env.example .env.local   # then fill in your values
npm run dev                  # http://localhost:3000
```

<details>
<summary><b>Environment variables</b></summary>

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id

ONECOMPILER_API_KEY=your_onecompiler_key   # used by api/execute.js and the dev server
```

**Demo mode:** leave the Firebase values as placeholders and the app runs with mock data, no Firebase project needed. Sign in with `demo@codequest.com` / `demo123` (override with `VITE_DEMO_EMAIL` and `VITE_DEMO_PASSWORD`).
</details>

<details>
<summary><b>Deploying to Vercel</b></summary>

1. Import the repository at [vercel.com/new](https://vercel.com/new).
2. Add the environment variables above under **Settings → Environment Variables**.
3. Deploy. Vercel detects Vite and serves `api/execute.js` as a serverless function.
</details>

<details>
<summary><b>Project layout</b></summary>

```text
api/execute.js              Vercel function → OneCompiler API
public/js-runner.worker.js  Sandboxed Web Worker for JavaScript
src/components/             Reusable UI (editor, cards, layout, admin)
src/config/firebase.js      Firebase setup and demo-mode detection
src/context/                Auth, user and notification providers
src/data/                   Quest definitions and lesson content
src/hooks/                  useQuest, useTestCases, useLeaderboard, useClash…
src/pages/                  Route-level pages
src/utils/codeExecutor.js   Chooses Pyodide, the Worker or the API
```
</details>

## 🙏 Credits

Editor by [Monaco](https://microsoft.github.io/monaco-editor/) · Python in the browser by [Pyodide](https://pyodide.org) · compiled languages by [OneCompiler](https://onecompiler.com) · accounts and data by [Firebase](https://firebase.google.com).

## 📄 Licence

All rights reserved © 2026 Ayush Pandey. The code is public to read, but not licensed for reuse.

CodeQuest is registered with the Copyright Office, Government of India, under the Copyright Act, 1957: certificate no. **SW-2026025093** (application SW-16188/2026-CO, registered 11 December 2026).

<p align="center"><sub>CodeQuest · BUILD. SHIP. COMPETE. · built by <a href="https://github.com/AyushPandey218">Ayush Pandey</a></sub></p>
