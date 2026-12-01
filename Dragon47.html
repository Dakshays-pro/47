<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>47</title>
  <style>
    :root {
      --bg: #040507;
      --fg: #f3f6fb;
      --muted: #7c8798;
      --glow: #38bdf8;
    }

    * { box-sizing: border-box; }

    html, body {
      margin: 0;
      min-height: 100dvh;
      background-color: var(--bg);
      background-image:
        radial-gradient(circle at 50% 20%, rgba(255, 255, 255, 0.035), transparent 58%),
        repeating-linear-gradient(
          60deg,
          rgba(255, 255, 255, 0.012) 0px,
          rgba(255, 255, 255, 0.012) 1px,
          transparent 1px,
          transparent 16px
        ),
        repeating-linear-gradient(
          -60deg,
          rgba(255, 255, 255, 0.012) 0px,
          rgba(255, 255, 255, 0.012) 1px,
          transparent 1px,
          transparent 16px
        );
      color: var(--fg);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      overflow-x: hidden;
      padding-bottom: 185px;
    }

    .wall-47 {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .rune-node {
      position: absolute;
      color: rgba(255, 255, 255, 0.055);
      opacity: 0.45;
      transition: opacity 0.9s ease, color 0.9s ease, filter 0.9s ease;
    }

    .rune-node.lit {
      opacity: 0.95;
      color: var(--rune-col, #38bdf8);
      filter: drop-shadow(0 0 12px var(--rune-col, #38bdf8));
    }

    .topbar {
      position: relative;
      z-index: 2;
      max-width: 720px;
      margin: 0 auto;
      padding: 22px 18px 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand-47 {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      color: var(--fg);
    }

    .brand-47 svg {
      width: 34px;
      height: 28px;
      stroke: currentColor;
      fill: none;
    }

    .brand-47 span {
      font-size: 20px;
      font-weight: 800;
      letter-spacing: 0.22em;
    }

    .dragon-mark {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      letter-spacing: 0.14em;
      color: var(--muted);
      transition: color 0.4s ease, filter 0.4s ease;
    }

    .dragon-mark.glow {
      color: #c084fc;
      filter: drop-shadow(0 0 10px rgba(192, 132, 252, 0.5));
    }

    .dragon-mark svg {
      width: 18px;
      height: 18px;
      fill: currentColor;
    }

    .main {
      position: relative;
      z-index: 2;
      max-width: 720px;
      margin: 0 auto;
      padding: 10px 18px;
    }

    .search-box {
      display: flex;
      align-items: center;
      gap: 10px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.16);
      padding: 8px 4px;
    }

    .search-box:focus-within {
      border-bottom-color: var(--glow);
      box-shadow: 0 6px 20px -12px var(--glow);
    }

    .search-box input {
      flex: 1;
      min-width: 0;
      background: transparent;
      border: 0;
      outline: none;
      color: var(--fg);
      font-size: 15px;
    }

    .search-box button {
      background: transparent;
      border: 0;
      color: var(--glow);
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      cursor: pointer;
    }

    .info-line {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      font-size: 12px;
      color: var(--muted);
      margin: 10px 4px 14px;
    }

    .text-act {
      background: none;
      border: 0;
      color: var(--muted);
      font-size: 12px;
      cursor: pointer;
      padding: 0;
      text-decoration: underline;
      text-underline-offset: 3px;
    }
    .text-act:hover { color: var(--fg); }

    .list { display: flex; flex-direction: column; }

    .row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding: 9px 6px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
      font-size: 14px;
    }

    .row.active {
      color: var(--glow);
      text-shadow: 0 0 10px rgba(56, 189, 248, 0.35);
    }

    .row-title {
      flex: 1;
      min-width: 0;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      cursor: pointer;
    }

    .row-btn {
      background: none;
      border: 0;
      color: var(--muted);
      font-size: 12px;
      cursor: pointer;
    }
    .row-btn:hover { color: #f472b6; }

    .queue-wrap { margin-top: 22px; }
    .queue-label {
      font-size: 11px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 6px;
    }

    @keyframes hoverDrift {
      0%, 100% { transform: translateX(-50%) translateY(0px); }
      50% { transform: translateX(-50%) translateY(-6px); }
    }

    .float-dock {
      position: fixed;
      left: 50%;
      bottom: 18px;
      transform: translateX(-50%) translateY(0px);
      width: min(94vw, 720px);
      z-index: 25;
      padding: 12px 16px 14px;
      border-radius: 18px;
      background: rgba(6, 8, 12, 0.88);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.09);
      box-shadow: 0 16px 38px rgba(0, 0, 0, 0.88);
      transition: border-color 0.35s ease, box-shadow 0.35s ease;
    }

    .float-dock.playing {
      animation: hoverDrift 3.5s ease-in-out infinite;
      border-color: color-mix(in srgb, var(--glow) 55%, transparent);
      box-shadow:
        0 18px 44px rgba(0, 0, 0, 0.92),
        0 0 26px color-mix(in srgb, var(--glow) 35%, transparent);
    }

    .now-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .now-song {
      color: var(--fg);
      font-weight: 600;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .deck {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 52px;
      gap: 8px;
    }

    .eq-span {
      flex: 1;
      height: 46px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 3px;
      padding: 0 4px;
      overflow: hidden;
    }

    .eq-item {
      flex: 1;
      min-width: 3px;
      height: 3px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.14);
      transition: height 0.08s ease, background-color 0.35s ease, box-shadow 0.35s ease;
    }

    .float-dock.playing .eq-item {
      background: var(--glow);
      box-shadow: 0 0 8px var(--glow);
    }

    .step-btn {
      position: relative;
      z-index: 2;
      width: 42px;
      height: 42px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.16);
      background: rgba(9, 12, 18, 0.82);
      color: var(--fg);
      font-size: 15px;
      display: grid;
      place-items: center;
      cursor: pointer;
      flex-shrink: 0;
    }

    .step-btn:hover {
      border-color: var(--glow);
      box-shadow: 0 0 12px color-mix(in srgb, var(--glow) 45%, transparent);
    }

    .mid-play {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      z-index: 4;
      width: 50px;
      height: 50px;
      border-radius: 50%;
      border: 1.5px solid color-mix(in srgb, var(--glow) 65%, transparent);
      background: rgba(5, 7, 11, 0.72);
      backdrop-filter: blur(4px);
      color: var(--fg);
      font-size: 17px;
      display: grid;
      place-items: center;
      cursor: pointer;
      box-shadow: 0 0 18px color-mix(in srgb, var(--glow) 35%, transparent);
    }

    #ytPlayer {
      position: fixed;
      bottom: 0;
      left: 0;
      width: 200px;
      height: 200px;
      opacity: 0.01;
      pointer-events: none;
      z-index: 30;
    }

    #ytPlayer.visible {
      left: auto;
      bottom: 122px;
      right: 14px;
      width: 240px;
      height: 135px;
      opacity: 1;
      pointer-events: auto;
      border-radius: 10px;
      background: #000;
      border: 1px solid rgba(255, 255, 255, 0.22);
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.9);
    }

    @media (prefers-reduced-motion: reduce) {
      .float-dock.playing, .rune-node, .eq-item {
        animation: none !important;
        transition: none !important;
      }
    }
  </style>
</head>
<body>
  <svg width="0" height="0" style="position:absolute" aria-hidden="true">
    <defs>
      <g id="monogram-47-glyph" stroke-linecap="square" stroke-linejoin="miter">
        <line x1="22" y1="6" x2="8" y2="24" />
        <line x1="8" y1="24" x2="50" y2="24" />
        <line x1="29" y1="15" x2="29" y2="38" />
        <line x1="50" y1="24" x2="36" y2="38" />
      </g>
    </defs>
  </svg>

  <div class="wall-47" id="wall47" aria-hidden="true"></div>

  <header class="topbar">
    <div class="brand-47">
      <svg viewBox="0 0 58 44" stroke-width="4.5">
        <use href="#monogram-47-glyph"></use>
      </svg>
      <span>47</span>
    </div>

    <div class="dragon-mark" id="dragonMark">
      <svg viewBox="0 0 24 24">
        <path d="M12 2l2.4 3.4 4-.9-1.6 3.5c1.8 1.5 2.7 3.9 2.1 6.4-.6 2.7-2.7 4.8-5.3 5.7l1.2 2.9L12 21.8l-3.6 1.4 1.2-2.9c-2.6-.9-4.7-3-5.3-5.7-.6-2.5.3-4.9 2.1-6.4L4.8 4.5l4 .9L12 2z"/>
      </svg>
      <span>DRAGON</span>
    </div>
  </header>

  <main class="main">
    <form class="search-box" id="searchForm">
      <input
        id="searchInput"
        type="search"
        placeholder="Search by ID (e.g. 9cHq63r1vHQ) or track # (1-31)..."
        autocomplete="off"
      />
      <button type="submit">Search</button>
    </form>

    <div class="info-line">
      <span id="statusText">31 tracks indexed · single-stop unless queued</span>
      <span>
        <button class="text-act" id="randomBtn" type="button">Random</button>
        ·
        <button class="text-act" id="frameToggleBtn" type="button">Embed</button>
      </span>
    </div>

    <div class="list" id="resultsList"></div>

    <div class="queue-wrap">
      <div class="queue-label">Temporary Queue</div>
      <div class="list" id="queueList"></div>
    </div>
  </main>

  <div class="float-dock" id="floatDock">
    <div class="now-meta">
      <span class="now-song" id="nowSong">Idle</span>
      <span id="dj-status" style="color:#666;">READY</span>
    </div>

    <div class="deck">
      <button class="step-btn" id="prevBtn" type="button" aria-label="Previous">⏮</button>
      <div class="eq-span" id="eqSpan" aria-hidden="true"></div>
      <button class="mid-play" id="playBtn" type="button" aria-label="Play or Pause">▶</button>
      <button class="step-btn" id="nextBtn" type="button" aria-label="Next">⏭</button>
    </div>
  </div>

  <div id="ytPlayer"></div>

  <script>
    const VIDEO_IDS = [
      '9cHq63r1vHQ', 'DdI598gKkKw', 'jQJuaEz8j_8', 'So2_AxSXak4', 'io9O4vpx4f4',
      'LV27I-Wj0No', 'ZUzZvaMYL60', 'BSMGMUH3Mo8', 'JZnwa4HBysg', 'sQtnhwU2R9Y',
      'Ee3nf88XGjg', 'aiTXImcbhoY', 'GmySJBMyboU', '7uRDKbtDlXg', '3KnWkfPQz3Q',
      'qH1eRWlJpsY', 'UF9kvy51_F0', '9ZPY9ZopT0k', 'qI4rijn4_Mo', '9DQAoDMJsS4',
      'T6jFshH6XmY', 'SxkHNou0uiM', 'jDG4SBtFbtM', '3-XJCdc-80E', 'kxLkADIIFqg',
      'oGDLskZJy0c', '8VKD-IlvibI', 'lr2TpW3wW0g', 'mnxPiV0g4ZE', '-8U-8-XIxXc', '9dKFNhzIbM8'
    ];

    const TRACKS = VIDEO_IDS.map((id, idx) => ({
      num: idx + 1,
      id,
      label: `Track #${String(idx + 1).padStart(2, '0')} · ${id}`
    }));

    const palette = ['#38bdf8', '#e879f9', '#34d399', '#fbbf24', '#a78bfa', '#fb7185'];

    const wall = document.getElementById('wall47');
    const coords = [
      [8, 6, 44], [14, 78, 52], [28, 18, 38], [34, 88, 46],
      [48, 7, 42], [56, 72, 48], [68, 14, 50], [74, 84, 40],
      [84, 28, 44], [20, 48, 36]
    ];

    const runes = coords.map(([top, left, w]) => {
      const wrap = document.createElement('div');
      wrap.className = 'rune-node';
      wrap.style.top = `${top}%`;
      wrap.style.left = `${left}%`;
      wrap.innerHTML = `<svg width="${w}" height="${Math.round(w * 0.76)}" viewBox="0 0 58 44" fill="none" stroke="currentColor" stroke-width="3.6"><use href="#monogram-47-glyph"></use></svg>`;
      wall.appendChild(wrap);
      return wrap;
    });

    function pulseRunes() {
      runes.forEach((r) => r.classList.remove('lit'));
      const count = 3 + Math.floor(Math.random() * 3);
      const indices = runes.map((_, i) => i).sort(() => Math.random() - 0.5).slice(0, count);
      indices.forEach((i) => {
        runes[i].style.setProperty('--rune-col', palette[Math.floor(Math.random() * palette.length)]);
        runes[i].classList.add('lit');
      });
    }
    pulseRunes();
    setInterval(pulseRunes, 2600);

    const dragonEl = document.getElementById('dragonMark');
    setInterval(() => dragonEl.classList.toggle('glow', Math.random() < 0.35), 3400);

    const eqSpan = document.getElementById('eqSpan');
    const eqBars = [];
    for (let i = 0; i < 36; i++) {
      const bar = document.createElement('span');
      bar.className = 'eq-item';
      eqSpan.appendChild(bar);
      eqBars.push(bar);
    }

    let shown = TRACKS.slice(0, 6);
    let queue = [];
    let qIdx = -1;
    let inQueue = false;
    let currentTrack = null;
    let animId = null;

    const dock = document.getElementById('floatDock');
    const playBtn = document.getElementById('playBtn');
    const nowSong = document.getElementById('nowSong');

    function startEq() {
      stopEq();
      const step = () => {
        if (!isPlaying) return;
        const t = performance.now() * 0.007;
        eqBars.forEach((b, i) => {
          const wave = Math.abs(Math.sin(t + i * 0.42));
          const spike = Math.random() * 0.45;
          const px = Math.max(4, Math.min(40, Math.round((wave * 0.7 + spike) * 34)));
          b.style.height = `${px}px`;
        });
        animId = requestAnimationFrame(step);
      };
      animId = requestAnimationFrame(step);
    }

    function stopEq() {
      cancelAnimationFrame(animId);
      animId = null;
      eqBars.forEach((b) => { b.style.height = '3px'; });
    }

    let ytPlayer;
    let ytReady = false;
    let isPlaying = false;
    let lastId = null;
    let errorStreak = 0;

    function onYouTubeIframeAPIReady() {
      const playerVars = { controls: 0, playsinline: 1, disablekb: 1 };
      if (window.location.protocol.startsWith('http')) {
        playerVars.origin = window.location.origin;
      }

      ytPlayer = new YT.Player('ytPlayer', {
        height: '200',
        width: '200',
        playerVars,
        events: {
          onReady: () => { ytReady = true; ytPlayer.setVolume(50); },
          onStateChange: e => {
            if (e.data === YT.PlayerState.PLAYING) {
              errorStreak = 0;
              setDJState(true);
            }
            if (e.data === YT.PlayerState.PAUSED) {
              setDJState(false, 'PAUSED');
            }
            if (e.data === YT.PlayerState.CUED) {
              setStatus('CUED — CLICK PLAY OR EMBED', '#38bdf8');
            }
            if (e.data === YT.PlayerState.ENDED) {
              if (inQueue && qIdx + 1 < queue.length) {
                playTrackObj(queue[qIdx + 1], true, qIdx + 1);
              } else {
                inQueue = false;
                setDJState(false, 'STOPPED');
              }
            }
          },
          onError: e => {
            console.log('YT ERROR:', e.data);
            errorStreak++;
            setStatus(`ERR ${e.data}`, '#ff3366');
            setDJState(false, `ERR ${e.data}`);
            if (e.data === 153 || errorStreak >= VIDEO_IDS.length) return;
            if (inQueue && qIdx + 1 < queue.length) {
              playTrackObj(queue[qIdx + 1], true, qIdx + 1);
            } else {
              playRandom();
            }
          }
        }
      });
    }

    function playTrackObj(track, fromQ = false, idx = -1) {
      if (!ytReady) { setStatus('LOADING...', '#666'); return; }
      errorStreak = 0;
      currentTrack = track;
      inQueue = fromQ;
      qIdx = idx;
      lastId = track.id;
      nowSong.textContent = track.label;
      setStatus('LOADING...', '#38bdf8');
      renderLists();
      ytPlayer.loadVideoById(track.id);
    }

    function playRandom() {
      if (!ytReady) { setStatus('LOADING...', '#666'); return; }
      errorStreak = 0;
      let id;
      do { id = VIDEO_IDS[Math.floor(Math.random() * VIDEO_IDS.length)]; }
      while (VIDEO_IDS.length > 1 && id === lastId);
      lastId = id;
      inQueue = false;
      qIdx = -1;
      const match = TRACKS.find(t => t.id === id) || { id, label: `Track · ${id}` };
      currentTrack = match;
      nowSong.textContent = match.label;
      setStatus('LOADING...', '#38bdf8');
      renderLists();
      ytPlayer.loadVideoById(id);
    }

    function toggleDJ() {
      if (!ytReady) { setStatus('LOADING...', '#666'); return; }
      errorStreak = 0;
      if (isPlaying) {
        ytPlayer.pauseVideo();
      } else if (lastId) {
        setStatus('STARTING...', '#38bdf8');
        ytPlayer.playVideo();
      } else {
        playRandom();
      }
    }

    function stepTrack(delta) {
      if (!ytReady) { setStatus('LOADING...', '#666'); return; }
      errorStreak = 0;
      if (inQueue && queue.length) {
        const next = qIdx + delta;
        if (next >= 0 && next < queue.length) {
          playTrackObj(queue[next], true, next);
        } else if (delta > 0) {
          inQueue = false;
          qIdx = -1;
          ytPlayer.pauseVideo();
          setDJState(false, 'QUEUE END');
          renderLists();
        }
        return;
      }
      const pos = shown.findIndex(t => currentTrack && t.id === currentTrack.id);
      const nextPos = pos + delta;
      if (pos >= 0 && nextPos >= 0 && nextPos < shown.length) {
        playTrackObj(shown[nextPos], false, -1);
      }
    }

    function setStatus(text, color) {
      const s = document.getElementById('dj-status');
      s.innerText = text;
      s.style.color = color;
    }

    function setDJState(playing, label) {
      isPlaying = playing;
      dock.classList.toggle('playing', playing);
      playBtn.textContent = playing ? '⏸' : '▶';

      if (playing) {
        dock.style.setProperty('--glow', palette[Math.floor(Math.random() * palette.length)]);
        setStatus(inQueue && queue.length ? `QUEUE ${qIdx + 1}/${queue.length}` : 'PLAYING...', '#39ff14');
        startEq();
      } else {
        setStatus(label || 'PAUSED', '#666');
        stopEq();
      }
    }

    function doSearch(raw) {
      const q = raw.trim().toLowerCase();
      const statusText = document.getElementById('statusText');
      if (!q) {
        shown = TRACKS.slice(0, 6);
        statusText.textContent = `Showing 6 of ${TRACKS.length} tracks · single-stop unless queued`;
        renderLists();
        return;
      }
      const cleanNum = q.replace(/^#/, '');
      const matches = TRACKS.filter((t) =>
        t.id.toLowerCase().includes(q) ||
        t.label.toLowerCase().includes(q) ||
        String(t.num) === cleanNum
      );
      shown = matches;
      statusText.textContent = matches.length
        ? `${matches.length} result(s) for "${raw.trim()}"`
        : `No match for "${raw.trim()}"`;
      renderLists();
    }

    function esc(s) {
      return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
    }

    function renderLists() {
      const resEl = document.getElementById('resultsList');
      resEl.innerHTML = '';
      if (!shown.length) {
        resEl.innerHTML = '<div class="row"><span style="color:var(--muted)">No matching ID or track number.</span></div>';
      } else {
        shown.forEach((t) => {
          const r = document.createElement('div');
          r.className = `row${currentTrack && currentTrack.id === t.id ? ' active' : ''}`;
          r.innerHTML = `<span class="row-title">${esc(t.label)}</span><button class="row-btn" type="button">+ Queue</button>`;
          r.querySelector('.row-title').onclick = () => playTrackObj(t, false, -1);
          r.querySelector('.row-btn').onclick = () => {
            queue.push({ ...t, uid: `${Date.now()}-${Math.random().toString(36).slice(2, 6)}` });
            renderLists();
          };
          resEl.appendChild(r);
        });
      }

      const qEl = document.getElementById('queueList');
      qEl.innerHTML = '';
      if (!queue.length) {
        qEl.innerHTML = '<div class="row"><span style="color:var(--muted)">Empty — single tracks stop when finished.</span></div>';
      } else {
        queue.forEach((item, i) => {
          const r = document.createElement('div');
          r.className = `row${inQueue && i === qIdx ? ' active' : ''}`;
          r.innerHTML = `<span class="row-title">${inQueue && i === qIdx ? '▶ ' : ''}${esc(item.label)}</span><button class="row-btn" type="button">×</button>`;
          r.querySelector('.row-title').onclick = () => playTrackObj(item, true, i);
          r.querySelector('.row-btn').onclick = () => {
            queue.splice(i, 1);
            if (i < qIdx) qIdx -= 1;
            else if (i === qIdx) {
              inQueue = false;
              qIdx = -1;
            }
            renderLists();
          };
          qEl.appendChild(r);
        });
      }
    }

    document.getElementById('searchForm').onsubmit = (e) => {
      e.preventDefault();
      doSearch(document.getElementById('searchInput').value);
    };
    document.getElementById('searchInput').oninput = (e) => doSearch(e.target.value);
    document.getElementById('randomBtn').onclick = playRandom;
    document.getElementById('frameToggleBtn').onclick = () => {
      document.getElementById('ytPlayer').classList.toggle('visible');
    };
    playBtn.onclick = toggleDJ;
    document.getElementById('prevBtn').onclick = () => stepTrack(-1);
    document.getElementById('nextBtn').onclick = () => stepTrack(1);

    renderLists();
  </script>
  <script src="https://www.youtube.com/iframe_api"></script>
</body>
</html>
