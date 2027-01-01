<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Match Simulator</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-alt: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #22c55e;
      --accent-hover: #16a34a;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 24px 16px;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
    }

    .simulator-container {
      width: 100%;
      max-width: 640px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px;
    }

    header h1 {
      margin: 0 0 20px;
      font-size: 1.5rem;
      text-align: center;
    }

    .setup-section {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 12px;
      align-items: end;
      margin-bottom: 16px;
    }

    .team-input {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .team-input label {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .team-input input {
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--card-alt);
      color: var(--text);
      font-size: 0.95rem;
    }

    .vs-badge {
      padding-bottom: 10px;
      font-weight: 700;
      color: var(--muted);
    }

    .controls {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
    }

    button {
      flex: 1;
      padding: 11px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
    }

    #simulate-btn {
      background: var(--accent);
      border-color: var(--accent);
      color: #052e16;
    }

    #simulate-btn:hover {
      background: var(--accent-hover);
    }

    #reset-btn {
      background: transparent;
      color: var(--text);
    }

    .scoreboard {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      text-align: center;
      background: var(--card-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px 12px;
      margin-bottom: 20px;
    }

    .team-score h2 {
      margin: 0 0 6px;
      font-size: 1rem;
      color: var(--muted);
      word-break: break-word;
    }

    .score {
      margin: 0;
      font-size: 2.5rem;
      font-weight: 800;
    }

    #match-time {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--card);
      border: 1px solid var(--border);
      font-size: 0.9rem;
      font-weight: 700;
    }

    .match-details h3 {
      margin: 0 0 8px;
      font-size: 1rem;
    }

    .match-details ul {
      margin: 0 0 16px;
      padding-left: 20px;
      color: var(--muted);
    }

    .match-details li {
      margin-bottom: 6px;
    }

    @media (max-width: 520px) {
      .setup-section {
        grid-template-columns: 1fr;
      }

      .vs-badge {
        text-align: center;
        padding: 0;
      }
    }
  </style>
</head>
<body>

  <main class="simulator-container">
    <header>
      <h1>Match Simulator</h1>
    </header>

    <section class="setup-section">
      <div class="team-input">
        <label for="home-team">Home Team</label>
        <input type="text" id="home-team" placeholder="e.g., Newcastle Jets" value="Newcastle Jets">
      </div>

      <span class="vs-badge">VS</span>

      <div class="team-input">
        <label for="away-team">Away Team</label>
        <input type="text" id="away-team" placeholder="e.g., Wellington Phoenix" value="Wellington Phoenix">
      </div>
    </section>

    <section class="controls">
      <button id="simulate-btn" type="button">Simulate Match</button>
      <button id="reset-btn" type="button">Reset</button>
    </section>

    <section class="scoreboard" aria-live="polite">
      <div class="team-score">
        <h2 id="display-home-name">Home</h2>
        <p id="home-score" class="score">0</p>
      </div>

      <div class="match-status">
        <span id="match-time">00'</span>
      </div>

      <div class="team-score">
        <h2 id="display-away-name">Away</h2>
        <p id="away-score" class="score">0</p>
      </div>
    </section>

    <section class="match-details">
      <h3>Match Stats</h3>
      <ul id="stats-list">
        <li>Possession: <span id="home-possession">50%</span> - <span id="away-possession">50%</span></li>
        <li>Shots on Target: <span id="home-shots">0</span> - <span id="away-shots">0</span></li>
      </ul>

      <h3>Key Events</h3>
      <ul id="events-log"></ul>
    </section>
  </main>

  <script>
    const homeInput = document.getElementById("home-team");
    const awayInput = document.getElementById("away-team");
    const simulateBtn = document.getElementById("simulate-btn");
    const resetBtn = document.getElementById("reset-btn");

    const displayHomeName = document.getElementById("display-home-name");
    const displayAwayName = document.getElementById("display-away-name");
    const homeScoreEl = document.getElementById("home-score");
    const awayScoreEl = document.getElementById("away-score");
    const matchTimeEl = document.getElementById("match-time");

    const homePossessionEl = document.getElementById("home-possession");
    const awayPossessionEl = document.getElementById("away-possession");
    const homeShotsEl = document.getElementById("home-shots");
    const awayShotsEl = document.getElementById("away-shots");
    const eventsLogEl = document.getElementById("events-log");

    function randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    function simulateMatch() {
      const homeName = homeInput.value.trim() || "Home";
      const awayName = awayInput.value.trim() || "Away";

      const homeGoals = randInt(0, 4);
      const awayGoals = randInt(0, 4);
      const homePossession = randInt(35, 65);
      const awayPossession = 100 - homePossession;

      const homeShots = Math.max(homeGoals, randInt(1, 10));
      const awayShots = Math.max(awayGoals, randInt(1, 10));

      displayHomeName.textContent = homeName;
      displayAwayName.textContent = awayName;
      homeScoreEl.textContent = homeGoals;
      awayScoreEl.textContent = awayGoals;
      matchTimeEl.textContent = "90'";

      homePossessionEl.textContent = `${homePossession}%`;
      awayPossessionEl.textContent = `${awayPossession}%`;
      homeShotsEl.textContent = homeShots;
      awayShotsEl.textContent = awayShots;

      const events = [];
      for (let i = 0; i < homeGoals; i++) {
        const minute = randInt(1, 90);
        events.push({ minute, text: `${minute}' Goal — ${homeName}` });
      }
      for (let i = 0; i < awayGoals; i++) {
        const minute = randInt(1, 90);
        events.push({ minute, text: `${minute}' Goal — ${awayName}` });
      }
      events.sort((a, b) => a.minute - b.minute);

      eventsLogEl.innerHTML = "";
      if (events.length === 0) {
        const li = document.createElement("li");
        li.textContent = "No goals scored.";
        eventsLogEl.appendChild(li);
      } else {
        for (const ev of events) {
          const li = document.createElement("li");
          li.textContent = ev.text;
          eventsLogEl.appendChild(li);
        }
      }
    }

    function resetMatch() {
      displayHomeName.textContent = "Home";
      displayAwayName.textContent = "Away";
      homeScoreEl.textContent = "0";
      awayScoreEl.textContent = "0";
      matchTimeEl.textContent = "00'";
      homePossessionEl.textContent = "50%";
      awayPossessionEl.textContent = "50%";
      homeShotsEl.textContent = "0";
      awayShotsEl.textContent = "0";
      eventsLogEl.innerHTML = "";
    }

    simulateBtn.addEventListener("click", simulateMatch);
    resetBtn.addEventListener("click", resetMatch);
  </script>
</body>
</html>
