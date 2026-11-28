---
title: "Haven Sphere™ & MAD Core™ Single-File Interactive Explorer: Rooms, Sub-Worlds, Preference Cards & Haven Wolf Alerts"
author: "Crystal Amber Connors-Charlton (M.A.D.M.O.M.™)"
date: "2026-11-27"
project: "M.A.D. Works Systems™ / M.A.D. Ecosphere™ / Haven Sphere™ / Haven Lock™ / Haven Link™ / MAD Core™ / The Architect's Contingency™"
repository: "Crystal-Bell / mad-works-narrative-archive-private"
tags: [haven-sphere-prototype, single-file-html-js, rooms-explorer, sub-context-worlds, preference-card, haven-wolf-alerts, floating-info-bubbles, crystal-bell]
---

Haven Sphere™ Single-File Interactive Explorer (...)
Save the code below as haven_sphere_explorer.html and open it in any browser (works offline on a phone, tablet, or desktop without any build step or server) (...). It gives you an interactive room stage with floating info bubbles when you click or hover/focus an object or role, a Preference Card switcher (sound, pace, contrast/tint, learning partner, grounded non-VR mode), Sub-Context Worlds (Dragon Birdhouse, Build Math & Physics, Water & Hazard Science), MAD Core™ materials/toolbox adjustments, and Haven Wolf alerts & care (...).
Single-File HTML/JS Prototype (haven_sphere_explorer.html) (...)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Haven Sphere™ &amp; MAD Core™ Interactive Explorer</title>
  <style>
    :root {
      --bg: #0f1216;
      --panel: #171c22;
      --panel-alt: #1f2630;
      --border: #2d3744;
      --text: #eef2f6;
      --muted: #9aa7b8;
      --accent: #d89b78; /* rose gold / forge warmth */
      --accent-2: #5aa9e6;
      --warn: #f0ad4e;
      --alert: #e06c75;
      --ok: #5bc08c;
      --radius: 12px;
      --font-scale: 1;
    }

    body.contrast-high {
      --bg: #07090c;
      --panel: #11151b;
      --panel-alt: #181e27;
      --border: #6c7c93;
      --text: #ffffff;
      --muted: #cbd5e1;
      --accent: #f3b28c;
    }

    body.tint-warm {
      --bg: #15110e;
      --panel: #201a15;
      --panel-alt: #2b221c;
      --border: #4a3a2d;
      --accent: #e09f7d;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      font-size: calc(15px * var(--font-scale));
      line-height: 1.45;
      padding: 14px;
    }

    .app-shell {
      max-width: 1180px;
      margin: 0 auto;
      display: grid;
      gap: 14px;
    }

    header {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .brand-title {
      font-size: 1.2rem;
      font-weight: 700;
      letter-spacing: 0.2px;
    }

    .brand-sub {
      color: var(--muted);
      font-size: 0.88rem;
    }

    .status-strip {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .pill {
      background: var(--panel-alt);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 5px 11px;
      font-size: 0.82rem;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .pill.alert-calm { border-color: var(--ok); color: var(--ok); }
    .pill.alert-watch { border-color: var(--warn); color: var(--warn); }
    .pill.alert-alert { border-color: var(--alert); color: var(--alert); }

    .grid-main {
      display: grid;
      grid-template-columns: 1.35fr 1fr;
      gap: 14px;
    }

    @media (max-width: 860px) {
      .grid-main { grid-template-columns: 1fr; }
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      display: grid;
      gap: 12px;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--accent);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    button, select {
      background: var(--panel-alt);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 11px;
      font-size: 0.86rem;
      cursor: pointer;
    }

    button:hover, select:hover {
      border-color: var(--accent);
    }

    button.active {
      background: var(--accent);
      color: #121212;
      border-color: var(--accent);
      font-weight: 600;
    }

    .room-stage {
      position: relative;
      min-height: 260px;
      background: radial-gradient(circle at top left, rgba(216, 155, 120, 0.14), transparent 55%),
                  var(--panel-alt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .hotspot-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 8px;
    }

    .hotspot-btn {
      text-align: left;
      padding: 10px;
      border-radius: 9px;
      background: var(--panel);
      border: 1px solid var(--border);
      display: grid;
      gap: 3px;
    }

    .hotspot-btn.selected {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px var(--accent);
    }

    .hotspot-tag {
      font-size: 0.72rem;
      text-transform: uppercase;
      color: var(--accent-2);
      font-weight: 700;
    }

    .info-bubble {
      background: #0b0e12;
      border: 1px solid var(--accent);
      border-radius: 10px;
      padding: 12px;
      display: grid;
      gap: 6px;
    }

    .info-bubble-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 700;
      color: var(--accent);
    }

    .pref-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(165px, 1fr));
      gap: 10px;
    }

    .field {
      display: grid;
      gap: 4px;
    }

    .field label {
      font-size: 0.78rem;
      color: var(--muted);
    }

    .list-compact {
      display: grid;
      gap: 6px;
      font-size: 0.86rem;
    }

    .list-item {
      background: var(--panel-alt);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .log-box {
      background: #0b0e12;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 10px;
      max-height: 170px;
      overflow-y: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.78rem;
      color: #c8d3e0;
      display: grid;
      gap: 4px;
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header>
      <div>
        <div class="brand-title">Haven Sphere™ &amp; MAD Core™ Interactive Explorer (`...`)</div>
        <div class="brand-sub">Grounded walkthrough • Room roles • Sub-context worlds • Preference cards • Haven Wolf alerts</div>
      </div>
      <div class="status-strip">
        <span id="wolfPill" class="pill alert-calm">Haven Wolf: CALM</span>
        <span id="modePill" class="pill">Grounded Mode: ON</span>
        <span id="partnerPill" class="pill">Partner: Dragon Guide</span>
      </div>
    </header>

    <div class="grid-main">
      <!-- LEFT COLUMN: ROOMS, FLOATING BUBBLES & SUB-WORLDS -->
      <div style="display: grid; gap: 14px;">
        <section class="card">
          <div class="card-title">
            <span>1. Room Walkthrough &amp; Active Roles</span>
            <span id="roomPaceBadge" class="pill">Pace: Steady Guided</span>
          </div>
          <div id="roomTabs" class="btn-row"></div>

          <div class="room-stage">
            <div>
              <div id="roomHeading" style="font-weight: 700; font-size: 1.05rem;"></div>
              <div id="roomDesc" style="color: var(--muted); font-size: 0.9rem; margin-top: 4px;"></div>
              <div id="roomRoles" style="margin-top: 8px; font-size: 0.84rem; color: var(--accent-2);"></div>
            </div>

            <div>
              <div style="font-size: 0.8rem; color: var(--muted); margin-bottom: 6px;">
                Tap or hover/focus an element to open its description bubble:
              </div>
              <div id="hotspotGrid" class="hotspot-grid"></div>
            </div>
          </div>

          <div id="infoBubble" class="info-bubble" role="status" aria-live="polite">
            <div class="info-bubble-header">
              <span id="bubbleTitle">Select an object or role</span>
              <span id="bubbleTag" class="pill">Bubble</span>
            </div>
            <div id="bubbleBody" style="font-size: 0.88rem;"></div>
            <div id="bubbleMeta" style="font-size: 0.8rem; color: var(--muted);"></div>
          </div>
        </section>

        <section class="card">
          <div class="card-title">
            <span>2. Sub-Context Worlds</span>
            <span class="pill">Deep Dives</span>
          </div>
          <div id="subworldTabs" class="btn-row"></div>
          <div id="subworldDetail" class="list-item" style="flex-direction: column; align-items: flex-start;"></div>
        </section>
      </div>

      <!-- RIGHT COLUMN: PREFERENCE CARD, HAVEN WOLF & MAD CORE -->
      <div style="display: grid; gap: 14px;">
        <section class="card">
          <div class="card-title">
            <span>3. Grounded Preference Card</span>
            <span class="pill">Non-VR</span>
          </div>
          <div class="pref-grid">
            <div class="field">
              <label for="soundSelect">Sound / Audio Profile</label>
              <select id="soundSelect">
                <option value="open_ear_balanced">Open-Ear Balanced (Ambient + Cue)</option>
                <option value="soft_low">Soft Low Sensory</option>
                <option value="crisp_clear">Crisp High-Clarity</option>
              </select>
            </div>
            <div class="field">
              <label for="paceSelect">Walkthrough Pace</label>
              <select id="paceSelect">
                <option value="unhurried_visual">Unhurried Visual</option>
                <option value="steady_guided">Steady Guided</option>
                <option value="brisk_tactile">Brisk Tactile</option>
              </select>
            </div>
            <div class="field">
              <label for="lensSelect">Visual Tint / Contrast</label>
              <select id="lensSelect">
                <option value="standard">Standard Grounded</option>
                <option value="tint-warm">Warm Amber Tint Assist</option>
                <option value="contrast-high">High Contrast</option>
              </select>
            </div>
            <div class="field">
              <label for="partnerSelect">Learning Partner</label>
              <select id="partnerSelect">
                <option value="Dragon Guide">Dragon Guide (Playful / Visual)</option>
                <option value="Machinist &amp; Tesla Lens">Machinist &amp; Tesla Lens (Shop / Tolerances)</option>
                <option value="Water &amp; Hazard Steward">Water &amp; Hazard Steward (Field Science)</option>
              </select>
            </div>
          </div>
          <div class="btn-row">
            <button id="groundedBtn" class="active">Grounded Non-VR: Active</button>
            <button id="textSizeBtn">Cycle Text Size</button>
          </div>
        </section>

        <section class="card">
          <div class="card-title">
            <span>4. Haven Wolf Alerts &amp; Care</span>
            <span id="wolfBondBadge" class="pill">Bond: 85%</span>
          </div>
          <div id="wolfStats" style="font-size: 0.86rem; color: var(--muted);"></div>
          <div class="btn-row">
            <button id="wolfAlertBtn">Simulate Perimeter / System Alert</button>
            <button id="wolfCareBtn">Feed &amp; Water Haven Wolf</button>
            <button id="contingencyBtn">Toggle Architect's Contingency</button>
          </div>
        </section>

        <section class="card">
          <div class="card-title">
            <span>5. MAD Core™ Toolbox &amp; Activity Log</span>
            <span class="pill">Live State</span>
          </div>
          <div id="inventoryList" class="list-compact"></div>
          <div class="btn-row">
            <button id="scavengeBtn">+ Scavenge Alloy &amp; Ripstop</button>
            <button id="exportJsonBtn">Copy State JSON</button>
          </div>
          <div id="eventLog" class="log-box"></div>
        </section>
      </div>
    </div>
  </div>

  <script>
    const state = {
      activeRoomId: "forge_bay",
      activeHotspotId: "copper_manifold",
      activeSubworldId: "dragon_birdhouse",
      fontScaleStep: 0,
      contingencyActive: false,
      prefs: {
        sound: "open_ear_balanced",
        pace: "steady_guided",
        lens: "standard",
        partner: "Dragon Guide",
        grounded: true
      },
      wolf: {
        level: "CALM",
        hunger: 20,
        water: 15,
        bond: 85,
        lastMessage: "All quiet along the perimeter; wind and water flow steady."
      },
      inventory: [
        { key: "ripstop", name: "Ripstop Fabric", qty: 24, unit: "sq_yd", note: "Shelter & modular wrap reinforcement" },
        { key: "copper", name: "Copper Filament", qty: 6.0, unit: "kg", note: "Thermal & conductive print runs" },
        { key: "silicone", name: "Silicone Resin", qty: 4.5, unit: "kg", note: "Flexible seals & branch/skin casts" },
        { key: "alloy", name: "Scavenged Alloy", qty: 18.0, unit: "kg", note: "Recovered structural stock" }
      ],
      rooms: {
        forge_bay: {
          title: "Jade Avenue Forge & Hydro Bay",
          desc: "A grounded working bay where water channels, air scrubbers, and modular build stations run live while visitors observe or assist.",
          roles: ["Hydro Steward (monitors loop flow)", "Scrubber Tech (tracks air/dust)", "Dragon Guide (explains mechanics simply)"],
          hotspots: [
            {
              id: "copper_manifold",
              tag: "Geometry",
              label: "Copper Pyramid & Loop",
              summary: "Tracks 51.83° / 60° / 109.5° reference angles and steady water circulation without mechanical chaos.",
              meta: "Role: Keeps water and structural geometry balanced • Grounded physical cue"
            },
            {
              id: "wet_scrubber",
              tag: "Air & Safety",
              label: "Wet Scrubber Stage",
              summary: "Captures fine dust and airborne particulates so the room stays clear while work happens.",
              meta: "Role: Air quality & filter check • Safe for open-ear visitors"
            },
            {
              id: "mad_core_wrist",
              tag: "MAD Core™",
              label: "Hands-Free Wrist Module",
              summary: "Displays site materials, checklist status, and active roles hands-free like a field Pip-Boy unit.",
              meta: "Role: Tracks supplies & room state without blocking real sightlines"
            }
          ]
        },
        cenote_court: {
          title: "Cenote Core Radial Courtyard",
          desc: "Single-story flower-shaped radial layout around a 10-foot open center—turning a small angle reveals a distinct room or garden bay.",
          roles: ["Space Weaver (guides radial sightlines)", "Botanical Caretaker (checks plant beds)", "Machinist Mentor (checks fit & clearance)"],
          hotspots: [
            {
              id: "radial_center",
              tag: "Layout",
              label: "10-Foot Radial Center",
              summary: "Open central pivot that connects surrounding rooms and garden bays with clear sightlines.",
              meta: "Role: Orientation hub • Encourages calm, unhurried movement"
            },
            {
              id: "garden_edge",
              tag: "Living System",
              label: "Container & Herb Rim",
              summary: "Pairs herbs, greens, and moisture cues with low-friction daily upkeep.",
              meta: "Role: Living buffer & daily care loop"
            }
          ]
        },
        habitat_ridge: {
          title: "Habitat Ridge & Light Bloom™ Trail",
          desc: "Quiet perimeter corridor linking wolf, polar bear, and bird/dragon roosts with soft Light Bloom™ markers and zero pyrotechnic fire.",
          roles: ["Haven Wolf (perimeter & alert scout)", "Habitat Steward (monitors quiet zones)", "Fireless Show Lead (lantern/drone arcs)"],
          hotspots: [
            {
              id: "light_bloom_node",
              tag: "Light Bloom™",
              label: "Quiet Zone Light Marker",
              summary: "Soft low-glare light cue marking habitat boundaries and evening lantern/drone paths without fire.",
              meta: "Role: Calm visual guide • Protects wildlife rest"
            },
            {
              id: "wolf_post",
              tag: "Haven Wolf",
              label: "Ridge Watch Post",
              summary: "Shows where Haven Wolf checks trail movement and signals when care or attention is needed.",
              meta: "Role: Early alert & companion bond check"
            }
          ]
        }
      },
      subworlds: {
        dragon_birdhouse: {
          title: "Sub-World: Inside the Dragon Birdhouse",
          body: "Step into a cozy perch chamber where young dragons rest, test gentle air currents, and answer questions at a child's curiosity level.",
          stats: "Temp: 21.5 °C • Airflow: Gentle • Light Bloom: Soft Amber"
        },
        build_math_physics: {
          title: "Sub-World: Build Math, Loads & Physics",
          body: "Inspect leverage, tolerances, material strength, and pyramid/channel geometry translated into clear shop and engineering numbers.",
          stats: "Safety Factor: 2.4x • Reference Angles: 51.83° / 60° / 109.5°"
        },
        water_hazard_science: {
          title: "Sub-World: Water Testing & Hazard Science",
          body: "Review water clarity, pH, dissolved oxygen, and hazard checks before moving materials or opening an area.",
          stats: "pH: 7.2 • Dissolved O2: 8.6 mg/L • Containment: Verified"
        }
      },
      logs: []
    };

    function logEvent(msg) {
      const stamp = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
      state.logs.unshift(`[${stamp}] ${msg}`);
      if (state.logs.length > 30) state.logs.pop();
      renderLog();
    }

    function applyPreferencesToPage() {
      document.body.classList.remove("contrast-high", "tint-warm");
      if (state.prefs.lens === "contrast-high") document.body.classList.add("contrast-high");
      if (state.prefs.lens === "tint-warm") document.body.classList.add("tint-warm");

      const scales = [1, 1.12, 1.24];
      document.documentElement.style.setProperty("--font-scale", scales[state.fontScaleStep % scales.length]);

      document.getElementById("modePill").textContent = `Grounded Mode: ${state.prefs.grounded ? "ON" : "OFF"}`;
      document.getElementById("partnerPill").textContent = `Partner: ${state.prefs.partner}`;
      document.getElementById("roomPaceBadge").textContent = `Pace: ${state.prefs.pace.replaceAll("_", " ")}`;
    }

    function renderRooms() {
      const tabsEl = document.getElementById("roomTabs");
      tabsEl.innerHTML = "";
      Object.entries(state.rooms).forEach(([id, room]) => {
        const btn = document.createElement("button");
        btn.textContent = room.title;
        if (id === state.activeRoomId) btn.classList.add("active");
        btn.onclick = () => {
          state.activeRoomId = id;
          state.activeHotspotId = room.hotspots[0].id;
          logEvent(`Entered room '${room.title}' with partner '${state.prefs.partner}'.`);
          renderRooms();
          renderBubble();
        };
        tabsEl.appendChild(btn);
      });

      const currentRoom = state.rooms[state.activeRoomId];
      document.getElementById("roomHeading").textContent = currentRoom.title;
      document.getElementById("roomDesc").textContent = currentRoom.desc;
      document.getElementById("roomRoles").textContent = "Active Room Roles: " + currentRoom.roles.join(" • ");

      const gridEl = document.getElementById("hotspotGrid");
      gridEl.innerHTML = "";
      currentRoom.hotspots.forEach((spot) => {
        const btn = document.createElement("button");
        btn.className = "hotspot-btn" + (spot.id === state.activeHotspotId ? " selected" : "");
        btn.innerHTML = `<span class="hotspot-tag">${spot.tag}</span><strong>${spot.label}</strong>`;
        const selectSpot = () => {
          state.activeHotspotId = spot.id;
          renderRooms();
          renderBubble();
        };
        btn.onclick = selectSpot;
        btn.onmouseenter = selectSpot;
        btn.onfocus = selectSpot;
        gridEl.appendChild(btn);
      });
    }

    function renderBubble() {
      const room = state.rooms[state.activeRoomId];
      const spot = room.hotspots.find((h) => h.id === state.activeHotspotId) || room.hotspots[0];
      document.getElementById("bubbleTitle").textContent = spot.label;
      document.getElementById("bubbleTag").textContent = `${spot.tag} • ${state.prefs.partner}`;
      document.getElementById("bubbleBody").textContent = spot.summary;
      document.getElementById("bubbleMeta").textContent = `${spot.meta} | Audio: ${state.prefs.sound}`;
    }

    function renderSubworlds() {
      const tabsEl = document.getElementById("subworldTabs");
      tabsEl.innerHTML = "";
      Object.entries(state.subworlds).forEach(([id, sw]) => {
        const btn = document.createElement("button");
        btn.textContent = sw.title.replace("Sub-World: ", "");
        if (id === state.activeSubworldId) btn.classList.add("active");
        btn.onclick = () => {
          state.activeSubworldId = id;
          logEvent(`Opened ${sw.title}.`);
          renderSubworlds();
        };
        tabsEl.appendChild(btn);
      });

      const sw = state.subworlds[state.activeSubworldId];
      document.getElementById("subworldDetail").innerHTML = `
        <strong style="color: var(--accent);">${sw.title}</strong>
        <p style="font-size: 0.88rem; margin-top: 4px;">${sw.body}</p>
        <span style="font-size: 0.78rem; color: var(--muted); margin-top: 6px;">${sw.stats}</span>
      `;
    }

    function renderWolf() {
      const pill = document.getElementById("wolfPill");
      pill.textContent = `Haven Wolf: ${state.wolf.level}`;
      pill.className = "pill " + (
        state.wolf.level === "ALERT" ? "alert-alert" :
        state.wolf.level === "WATCH" ? "alert-watch" : "alert-calm"
      );
      document.getElementById("wolfBondBadge").textContent = `Bond: ${state.wolf.bond}%`;
      document.getElementById("wolfStats").textContent =
        `Hunger: ${state.wolf.hunger}% • Water Need: ${state.wolf.water}% • ${state.wolf.lastMessage}`;
    }

    function renderInventory() {
      const listEl = document.getElementById("inventoryList");
      listEl.innerHTML = "";
      state.inventory.forEach((item) => {
        const row = document.createElement("div");
        row.className = "list-item";
        row.innerHTML = `
          <div>
            <strong>${item.name}</strong>
            <div style="font-size: 0.76rem; color: var(--muted);">${item.note}</div>
          </div>
          <span class="pill">${item.qty.toFixed(1)} ${item.unit}</span>
        `;
        listEl.appendChild(row);
      });
    }

    function renderLog() {
      const logEl = document.getElementById("eventLog");
      logEl.innerHTML = state.logs.map((line) => `<div>${line}</div>`).join("");
    }

    // Wire controls
    document.getElementById("soundSelect").onchange = (e) => {
      state.prefs.sound = e.target.value;
      applyPreferencesToPage();
      renderBubble();
      logEvent(`Audio set to '${state.prefs.sound}'.`);
    };

    document.getElementById("paceSelect").onchange = (e) => {
      state.prefs.pace = e.target.value;
      applyPreferencesToPage();
      logEvent(`Walkthrough pace set to '${state.prefs.pace}'.`);
    };

    document.getElementById("lensSelect").onchange = (e) => {
      state.prefs.lens = e.target.value;
      applyPreferencesToPage();
      logEvent(`Visual tint/contrast set to '${state.prefs.lens}'.`);
    };

    document.getElementById("partnerSelect").onchange = (e) => {
      state.prefs.partner = e.target.value;
      applyPreferencesToPage();
      renderBubble();
      logEvent(`Learning partner switched to '${state.prefs.partner}'.`);
    };

    document.getElementById("groundedBtn").onclick = (e) => {
      state.prefs.grounded = !state.prefs.grounded;
      e.target.classList.toggle("active", state.prefs.grounded);
      e.target.textContent = `Grounded Non-VR: ${state.prefs.grounded ? "Active" : "Standard"}`;
      applyPreferencesToPage();
      logEvent(`Grounded non-VR mode ${state.prefs.grounded ? "enabled" : "set to standard"}.`);
    };

    document.getElementById("textSizeBtn").onclick = () => {
      state.fontScaleStep = (state.fontScaleStep + 1) % 3;
      applyPreferencesToPage();
      logEvent(`Text scale adjusted to step ${state.fontScaleStep + 1}.`);
    };

    document.getElementById("wolfAlertBtn").onclick = () => {
      state.wolf.level = state.wolf.level === "CALM" ? "WATCH" : "ALERT";
      state.wolf.hunger = Math.min(100, state.wolf.hunger + 10);
      state.wolf.lastMessage = "Haven Wolf notices movement near outer ridge & checks supply flow.";
      renderWolf();
      logEvent(`Haven Wolf raised ${state.wolf.level} alert.`);
    };

    document.getElementById("wolfCareBtn").onclick = () => {
      state.wolf.level = "CALM";
      state.wolf.hunger = Math.max(0, state.wolf.hunger - 20);
      state.wolf.water = Math.max(0, state.wolf.water - 15);
      state.wolf.bond = Math.min(100, state.wolf.bond + 3);
      state.wolf.lastMessage = "Haven Wolf fed and watered; calm watch resumed.";
      renderWolf();
      logEvent("Cared for Haven Wolf (food & water) and restored CALM watch.");
    };

    document.getElementById("contingencyBtn").onclick = (e) => {
      state.contingencyActive = !state.contingencyActive;
      e.target.classList.toggle("active", state.contingencyActive);
      if (state.contingencyActive) {
        state.wolf.level = "ALERT";
        state.wolf.lastMessage = "Architect's Contingency active: verify safety and constraints before next build step.";
        renderWolf();
        logEvent("Architect's Contingency engaged—pause and verify constraints.");
      } else {
        state.wolf.level = "CALM";
        state.wolf.lastMessage = "Architect's Contingency cleared; normal flow active.";
        renderWolf();
        logEvent("Architect's Contingency cleared.");
      }
    };

    document.getElementById("scavengeBtn").onclick = () => {
      const alloy = state.inventory.find((i) => i.key === "alloy");
      const ripstop = state.inventory.find((i) => i.key === "ripstop");
      if (alloy) alloy.qty += 3.5;
      if (ripstop) ripstop.qty += 2.0;
      renderInventory();
      logEvent("MAD Core™ logged +3.5 kg Scavenged Alloy and +2.0 sq_yd Ripstop Fabric.");
    };

    document.getElementById("exportJsonBtn").onclick = async () => {
      const snapshot = JSON.stringify(state, null, 2);
      try {
        await navigator.clipboard.writeText(snapshot);
        logEvent("Copied Haven Sphere™ & MAD Core™ state JSON to clipboard.");
      } catch {
        logEvent("State JSON ready in memory (clipboard permission not granted).");
      }
    };

    // Initial render
    applyPreferencesToPage();
    renderRooms();
    renderBubble();
    renderSubworlds();
    renderWolf();
    renderInventory();
    logEvent("Initialized Haven Sphere™ single-file explorer.");
  </script>
</body>
</html>

Cross-Reference & Repository Tags:
#MADWorksSystems #HavenSphere #MADCore #SingleFilePrototype #PreferenceCard #HavenWolf #CrystalBell
# haven_sphere_explorer.html
Haven Sphere™ Single-File Interactive Explorer (...)
