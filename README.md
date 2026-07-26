# Soccer-Sub-Manager
Soccer Sub Manager
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Soccer Sub Manager</title>
  <style>
    :root {
      --bg: #0d1117;
      --card-bg: #161b22;
      --accent: #2ea44f;
      --accent-alert: #da3633;
      --text: #f0f6fc;
      --subtext: #8b949e;
      --border: #30363d;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background-color: var(--bg); color: var(--text); padding: 16px; max-width: 500px; margin: 0 auto; }

    h1, h2, h3 { text-align: center; margin-bottom: 12px; }
    .card { background: var(--card-bg); border: 1px solid var(--border); border-radius: 12px; padding: 16px; margin-bottom: 16px; }

    label { display: block; font-size: 0.85rem; color: var(--subtext); margin-bottom: 4px; font-weight: 600; }
    input, textarea { width: 100%; padding: 12px; background: #010409; border: 1px solid var(--border); border-radius: 8px; color: var(--text); font-size: 1rem; margin-bottom: 12px; }
    
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

    button { width: 100%; padding: 14px; background: var(--accent); color: white; border: none; border-radius: 8px; font-size: 1.1rem; font-weight: bold; cursor: pointer; transition: opacity 0.2s; }
    button:active { opacity: 0.8; }
    button.btn-secondary { background: #21262d; border: 1px solid var(--border); }
    button.btn-danger { background: var(--accent-alert); }

    .timer-display { font-size: 3.5rem; font-weight: 800; text-align: center; letter-spacing: 2px; margin: 10px 0; font-variant-numeric: tabular-nums; }
    
    .alert-banner { background: var(--accent-alert); color: white; padding: 16px; border-radius: 8px; text-align: center; font-size: 1.2rem; font-weight: bold; margin-bottom: 16px; display: none; animation: pulse 1s infinite alternate; }
    @keyframes pulse { from { opacity: 0.8; transform: scale(0.98); } to { opacity: 1; transform: scale(1); } }

    .badge { display: inline-block; padding: 4px 8px; border-radius: 6px; font-size: 0.85rem; font-weight: bold; margin: 2px; }
    .badge-on { background: #238636; color: white; }
    .badge-off { background: #388bfd; color: white; }

    .schedule-item { border-bottom: 1px solid var(--border); padding: 10px 0; }
    .schedule-item:last-child { border-bottom: none; }
    .active-block { border-left: 4px solid var(--accent); padding-left: 8px; background: #1f242c; }
  </style>
</head>
<body>

  <h1>⚽ Sub Manager</h1>

  <!-- SETUP SCREEN -->
  <div id="setup-screen" class="card">
    <h2>Match Setup</h2>
    
    <label>Player Names (comma separated)</label>
    <textarea id="player-names" rows="3">Rylan, Huey, Cooper, Lachlan, Nash, Sofie, Millie</textarea>

    <div class="grid-2">
      <div>
        <label>Half Duration (Mins)</label>
        <input type="number" id="half-mins" value="20" />
      </div>
      <div>
        <label>Players on Field</label>
        <input type="number" id="field-players" value="5" />
      </div>
    </div>

    <button onclick="generatePlan()">Calculate & Start Match</button>
  </div>

  <!-- MATCH SCREEN -->
  <div id="match-screen" style="display: none;">
    
    <div id="sub-alert" class="alert-banner">
      🔔 TIME FOR SUBS!
    </div>

    <div class="card">
      <h3 id="half-label">Half 1</h3>
      <div class="timer-display" id="timer-display">20:00</div>
      
      <div class="grid-2" style="margin-bottom: 10px;">
        <button id="start-btn" onclick="toggleTimer()">Start Timer</button>
        <button class="btn-secondary" onclick="resetMatch()">Reset All</button>
      </div>
    </div>

    <!-- CURRENT ON / OFF FIELD -->
    <div class="card">
      <h3>Current Lineup</h3>
      <p style="margin-bottom: 8px;"><strong>On Pitch:</strong> <span id="current-on"></span></p>
      <p><strong>Bench:</strong> <span id="current-off"></span></p>
    </div>

    <!-- ROTATION SCHEDULE -->
    <div class="card">
      <h3>Rotation Schedule</h3>
      <p style="font-size: 0.8rem; color: var(--subtext); margin-bottom: 10px;" id="rotation-summary"></p>
      <div id="schedule-list"></div>
    </div>

    <button class="btn-secondary" onclick="backToSetup()" style="margin-top: 10px;">⚙️ Edit Setup</button>
  </div>

  <script>
    let players = [];
    let halfDurationSec = 0;
    let fieldSize = 5;
    let rotationBlocks = [];
    
    let currentHalf = 1;
    let timeRemaining = 0;
    let timerInterval = null;
    let isRunning = false;
    let currentBlockIndex = 0;

    function generatePlan() {
      const rawNames = document.getElementById('player-names').value;
      players = rawNames.split(',').map(s => s.trim()).filter(s => s.length > 0);
      
      const halfMins = parseFloat(document.getElementById('half-mins').value);
      fieldSize = parseInt(document.getElementById('field-players').value);

      if (players.length <= fieldSize) {
        alert("Number of players must be greater than players on field!");
        return;
      }

      halfDurationSec = halfMins * 60;
      timeRemaining = halfDurationSec;

      // Calculation logic for substitutions
      const totalPlayers = players.length;
      const subsPerHalf = totalPlayers - fieldSize; 
      const totalBlocksPerHalf = totalPlayers; // Round-robin bench allocation
      const blockDurationSec = halfDurationSec / totalBlocksPerHalf;

      rotationBlocks = [];

      // Generate rotation schedule for both halves
      for (let half = 1; half <= 2; half++) {
        let queue = [...players];
        // Rotate queue slightly for second half to vary starters
        if (half === 2) {
          queue.push(queue.shift());
          queue.push(queue.shift());
        }

        for (let b = 0; b < totalBlocksPerHalf; b++) {
          const startSec = Math.round(b * blockDurationSec);
          const endSec = Math.round((b + 1) * blockDurationSec);
          
          // Players sitting out in this block
          const off = queue.slice(0, subsPerHalf);
          const on = queue.slice(subsPerHalf);

          rotationBlocks.push({
            half: half,
            block: b + 1,
            startSec: startSec,
            endSec: endSec,
            on: on,
            off: off
          });

          // Shift queue for next block
          for (let i = 0; i < subsPerHalf; i++) {
            queue.push(queue.shift());
          }
        }
      }

      // Display Setup
      document.getElementById('rotation-summary').innerText = 
        `Playing time per child: ${Math.round((halfMins * 2 * fieldSize) / totalPlayers)} mins. Swapping every ${Math.floor(blockDurationSec / 60)}m ${Math.round(blockDurationSec % 60)}s.`;

      document.getElementById('setup-screen').style.display = 'none';
      document.getElementById('match-screen').style.display = 'block';

      updateDisplay();
      renderSchedule();
    }

    function toggleTimer() {
      if (isRunning) {
        clearInterval(timerInterval);
        document.getElementById('start-btn').innerText = "Resume Timer";
        document.getElementById('start-btn').style.background = "var(--accent)";
        isRunning = false;
      } else {
        // Request audio context unlock for audio beep
        playBeep();
        timerInterval = setInterval(tick, 1000);
        document.getElementById('start-btn').innerText = "Pause Timer";
        document.getElementById('start-btn').style.background = "#d97706";
        isRunning = true;
      }
    }

    function tick() {
      if (timeRemaining > 0) {
        timeRemaining--;
        updateDisplay();
        checkSubAlert();
      } else {
        clearInterval(timerInterval);
        isRunning = false;
        playBeep(800, 1000); // long beep
        if (currentHalf === 1) {
          alert("End of First Half!");
          currentHalf = 2;
          timeRemaining = halfDurationSec;
          document.getElementById('start-btn').innerText = "Start 2nd Half";
          document.getElementById('start-btn').style.background = "var(--accent)";
          updateDisplay();
          renderSchedule();
        } else {
          alert("Full Time! Great match!");
        }
      }
    }

    function checkSubAlert() {
      const elapsedInHalf = halfDurationSec - timeRemaining;
      
      // Find current active block
      const halfBlocks = rotationBlocks.filter(b => b.half === currentHalf);
      const activeBlock = halfBlocks.find(b => elapsedInHalf >= b.startSec && elapsedInHalf < b.endSec);

      if (activeBlock) {
        const activeIndex = rotationBlocks.indexOf(activeBlock);
        if (activeIndex !== currentBlockIndex) {
          currentBlockIndex = activeIndex;
          triggerSubAlert();
          updateDisplay();
          renderSchedule();
        }
      }
    }

    function triggerSubAlert() {
      playBeep(600, 400);
      setTimeout(() => playBeep(800, 400), 450);

      const alertBanner = document.getElementById('sub-alert');
      alertBanner.style.display = 'block';
      setTimeout(() => { alertBanner.style.display = 'none'; }, 8000);
    }

    function playBeep(freq = 520, duration = 300) {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.frequency.value = freq;
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        setTimeout(() => { osc.stop(); ctx.close(); }, duration);
      } catch (e) {
        // Audio fallback if browser blocks
      }
    }

    function updateDisplay() {
      document.getElementById('half-label').innerText = `Half ${currentHalf}`;
      
      const m = Math.floor(timeRemaining / 60).toString().padStart(2, '0');
      const s = (timeRemaining % 60).toString().padStart(2, '0');
      document.getElementById('timer-display').innerText = `${m}:${s}`;

      // Current lineup update
      const active = rotationBlocks[currentBlockIndex] || rotationBlocks[0];
      if (active) {
        document.getElementById('current-on').innerHTML = active.on.map(p => `<span class="badge badge-on">${p}</span>`).join(' ');
        document.getElementById('current-off').innerHTML = active.off.map(p => `<span class="badge badge-off">${p}</span>`).join(' ');
      }
    }

    function renderSchedule() {
      const container = document.getElementById('schedule-list');
      container.innerHTML = '';

      rotationBlocks.filter(b => b.half === currentHalf).forEach((b) => {
        const globalIdx = rotationBlocks.indexOf(b);
        const isActive = globalIdx === currentBlockIndex;

        const startM = Math.floor(b.startSec / 60);
        const startS = (b.startSec % 60).toString().padStart(2, '0');
        const endM = Math.floor(b.endSec / 60);
        const endS = (b.endSec % 60).toString().padStart(2, '0');

        const div = document.createElement('div');
        div.className = `schedule-item ${isActive ? 'active-block' : ''}`;
        div.innerHTML = `
          <div style="font-size:0.85rem; color: var(--subtext); font-weight:bold;">
            ${startM}:${startS} - ${endM}:${endS} ${isActive ? '▶ ACTIVE' : ''}
          </div>
          <div style="margin-top:4px;">
            <strong style="color:#da3633;">Off:</strong> ${b.off.join(', ')}
          </div>
        `;
        container.appendChild(div);
      });
    }

    function resetMatch() {
      clearInterval(timerInterval);
      isRunning = false;
      currentHalf = 1;
      currentBlockIndex = 0;
      timeRemaining = halfDurationSec;
      document.getElementById('start-btn').innerText = "Start Timer";
      document.getElementById('start-btn').style.background = "var(--accent)";
      updateDisplay();
      renderSchedule();
    }

    function backToSetup() {
      clearInterval(timerInterval);
      isRunning = false;
      document.getElementById('match-screen').style.display = 'none';
      document.getElementById('setup-screen').style.display = 'block';
    }
  </script>
</body>
</html>
