<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Windows 12 - Aether UI</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Segoe+UI:wght@300;400;600;700&family=Nunito:wght@300;400;600;700;800&display=swap');

  :root {
    --glass: rgba(255,255,255,0.08);
    --glass-border: rgba(255,255,255,0.15);
    --glass-hover: rgba(255,255,255,0.14);
    --accent: #4fc3f7;
    --accent2: #a78bfa;
    --text: #f0f4ff;
    --text-dim: rgba(240,244,255,0.55);
    --blur: blur(24px);
    --radius: 16px;
    --taskbar-h: 56px;
  }

  * { margin:0; padding:0; box-sizing:border-box; user-select:none; }

  body {
    font-family: 'Nunito', sans-serif;
    background: #0a0a1a;
    color: var(--text);
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    position: relative;
  }

  /* ===== WALLPAPER ===== */
  #wallpaper {
    position: fixed; inset: 0; z-index: 0;
    background: radial-gradient(ellipse at 20% 50%, #1a0533 0%, transparent 60%),
                radial-gradient(ellipse at 80% 20%, #001a3a 0%, transparent 60%),
                radial-gradient(ellipse at 60% 80%, #0a2240 0%, transparent 50%),
                linear-gradient(135deg, #06001a 0%, #000d24 50%, #02001a 100%);
  }
  .orb {
    position: absolute; border-radius: 50%;
    filter: blur(80px); opacity: 0.35; animation: float 8s ease-in-out infinite;
  }
  .orb1 { width:500px;height:500px;background:radial-gradient(#7c3aed,transparent);top:-100px;left:-100px;animation-delay:0s; }
  .orb2 { width:400px;height:400px;background:radial-gradient(#1d4ed8,transparent);bottom:-100px;right:-50px;animation-delay:3s; }
  .orb3 { width:300px;height:300px;background:radial-gradient(#0891b2,transparent);top:40%;left:40%;animation-delay:5s; }
  @keyframes float {
    0%,100%{transform:translate(0,0) scale(1);}
    50%{transform:translate(30px,-30px) scale(1.08);}
  }
  .stars { position:absolute;inset:0; }
  .star {
    position:absolute;width:2px;height:2px;background:#fff;border-radius:50%;
    animation: twinkle 3s ease-in-out infinite;
  }
  @keyframes twinkle { 0%,100%{opacity:0.2;} 50%{opacity:1;} }

  /* ===== DESKTOP ===== */
  #desktop {
    position: relative; z-index: 1;
    width: 100%; height: calc(100% - var(--taskbar-h));
  }

  /* ===== TOPBAR ===== */
  #topbar {
    position: absolute; top: 14px; left: 50%; transform: translateX(-50%);
    display: flex; align-items: center; gap: 10px;
    background: rgba(10,10,30,0.55);
    border: 1px solid var(--glass-border);
    backdrop-filter: var(--blur);
    border-radius: 50px;
    padding: 6px 18px;
    z-index: 100;
    box-shadow: 0 8px 32px rgba(0,0,0,0.4);
  }
  .topbar-btn {
    display:flex;align-items:center;gap:6px;
    padding:5px 12px;border-radius:30px;cursor:pointer;
    font-size:13px;font-weight:600;color:var(--text-dim);
    transition:all 0.25s;border:1px solid transparent;
    background:transparent;
  }
  .topbar-btn:hover { background:var(--glass-hover);color:var(--text); }
  .topbar-btn.active { background:rgba(79,195,247,0.18);color:var(--accent);border-color:rgba(79,195,247,0.3); }
  .topbar-btn svg { width:14px;height:14px; }
  .topbar-sep { width:1px;height:20px;background:var(--glass-border); }
  #clock-display { font-size:13px;font-weight:700;color:var(--text);padding:0 6px; }

  /* ===== SEARCH ===== */
  #search-bar {
    position:absolute;top:14px;left:14px;
    display:flex;align-items:center;gap:8px;
    background:rgba(10,10,30,0.55);
    border:1px solid var(--glass-border);
    backdrop-filter:var(--blur);
    border-radius:50px;padding:7px 18px;
    z-index:100;cursor:text;
    transition:all 0.3s;
  }
  #search-bar:hover { border-color:rgba(79,195,247,0.4);background:rgba(20,20,50,0.7); }
  #search-bar input {
    background:transparent;border:none;outline:none;
    color:var(--text);font-family:'Nunito',sans-serif;
    font-size:13px;width:180px;
  }
  #search-bar input::placeholder { color:var(--text-dim); }
  #search-bar svg { width:14px;height:14px;color:var(--text-dim); }

  /* ===== AI ISLAND ===== */
  #ai-island {
    position:absolute;top:14px;right:14px;
    background:rgba(10,10,30,0.6);
    border:1px solid rgba(167,139,250,0.4);
    backdrop-filter:var(--blur);
    border-radius:50px;padding:7px 16px;
    z-index:100;cursor:pointer;
    display:flex;align-items:center;gap:8px;
    transition:all 0.4s cubic-bezier(.34,1.56,.64,1);
    overflow:hidden;
  }
  #ai-island:hover { padding:7px 22px;border-color:rgba(167,139,250,0.7);box-shadow:0 0 24px rgba(167,139,250,0.25); }
  .ai-dot { width:8px;height:8px;border-radius:50%;background:var(--accent2);animation:pulse-ai 2s infinite; }
  @keyframes pulse-ai { 0%,100%{box-shadow:0 0 0 0 rgba(167,139,250,0.5);} 50%{box-shadow:0 0 0 6px rgba(167,139,250,0);} }
  #ai-label { font-size:12px;font-weight:700;color:var(--accent2); }

  /* ===== WINDOWS ===== */
  .win {
    position:absolute;background:rgba(8,8,25,0.75);
    border:1px solid var(--glass-border);
    backdrop-filter:var(--blur);
    border-radius:var(--radius);
    box-shadow:0 24px 80px rgba(0,0,0,0.5);
    display:none;flex-direction:column;
    overflow:hidden;resize:both;
    min-width:300px;min-height:200px;
    z-index:50;
    animation:winOpen 0.3s cubic-bezier(.34,1.56,.64,1);
  }
  .win.visible { display:flex; }
  @keyframes winOpen { from{opacity:0;transform:scale(0.88);} to{opacity:1;transform:scale(1);} }

  .win-titlebar {
    display:flex;align-items:center;gap:10px;
    padding:10px 14px;
    background:rgba(255,255,255,0.04);
    border-bottom:1px solid var(--glass-border);
    cursor:move;
  }
  .win-controls { display:flex;gap:6px; }
  .win-btn {
    width:12px;height:12px;border-radius:50%;cursor:pointer;
    transition:filter 0.2s;border:none;
  }
  .win-btn:hover { filter:brightness(1.4); }
  .win-close { background:#ff5f57; }
  .win-min { background:#febc2e; }
  .win-max { background:#28c840; }
  .win-title { font-size:13px;font-weight:700;color:var(--text);flex:1; }
  .win-body { flex:1;overflow:auto;padding:0; }
  .win-body::-webkit-scrollbar { width:4px; }
  .win-body::-webkit-scrollbar-thumb { background:rgba(255,255,255,0.15);border-radius:4px; }

  /* ===== FILE EXPLORER ===== */
  #win-files { top:80px;left:60px;width:680px;height:460px; }
  #win-files.visible { display:flex; }

  .file-sidebar {
    width:160px;min-width:160px;
    border-right:1px solid var(--glass-border);
    padding:10px 0;
  }
  .sidebar-item {
    display:flex;align-items:center;gap:10px;
    padding:8px 16px;font-size:13px;font-weight:600;
    color:var(--text-dim);cursor:pointer;
    transition:all 0.2s;border-radius:8px;margin:0 6px;
  }
  .sidebar-item:hover,.sidebar-item.active { background:var(--glass-hover);color:var(--text); }
  .sidebar-item svg { width:16px;height:16px;flex-shrink:0; }

  .file-main { flex:1;display:flex;flex-direction:column; }
  .file-toolbar {
    display:flex;align-items:center;gap:8px;
    padding:10px 14px;border-bottom:1px solid var(--glass-border);
  }
  .file-path {
    flex:1;background:rgba(255,255,255,0.06);
    border:1px solid var(--glass-border);
    border-radius:8px;padding:5px 12px;
    font-size:12px;color:var(--text-dim);
  }
  .file-add-btn {
    display:flex;align-items:center;gap:6px;
    padding:6px 14px;border-radius:8px;
    background:rgba(79,195,247,0.15);
    border:1px solid rgba(79,195,247,0.3);
    color:var(--accent);font-size:12px;font-weight:700;
    cursor:pointer;transition:all 0.2s;
  }
  .file-add-btn:hover { background:rgba(79,195,247,0.25); }

  .file-grid {
    display:grid;grid-template-columns:repeat(auto-fill,minmax(90px,1fr));
    gap:10px;padding:14px;overflow-y:auto;
    flex:1;
  }
  .file-item {
    display:flex;flex-direction:column;align-items:center;gap:6px;
    padding:10px 6px;border-radius:10px;cursor:pointer;
    transition:all 0.2s;text-align:center;
  }
  .file-item:hover { background:rgba(255,255,255,0.08); }
  .file-icon {
    width:44px;height:44px;border-radius:10px;
    display:flex;align-items:center;justify-content:center;
    font-size:22px;
  }
  .file-name { font-size:11px;font-weight:600;color:var(--text-dim);word-break:break-all;line-height:1.3; }

  /* upload area */
  .upload-overlay {
    display:none;position:absolute;inset:0;z-index:200;
    background:rgba(0,0,0,0.7);backdrop-filter:blur(8px);
    align-items:center;justify-content:center;border-radius:var(--radius);
    flex-direction:column;gap:16px;
  }
  .upload-overlay.show { display:flex; }
  .upload-box {
    border:2px dashed var(--accent);border-radius:16px;
    padding:40px 60px;text-align:center;
    background:rgba(79,195,247,0.06);
  }
  .upload-box p { font-size:15px;font-weight:700;color:var(--text); }
  .upload-box span { font-size:12px;color:var(--text-dim); }
  .upload-close {
    padding:8px 24px;border-radius:30px;
    background:rgba(255,255,255,0.1);border:1px solid var(--glass-border);
    color:var(--text);font-size:13px;font-weight:700;cursor:pointer;
  }

  /* ===== SETTINGS ===== */
  #win-settings { top:100px;left:200px;width:560px;height:400px; }
  .settings-nav {
    width:150px;min-width:150px;
    border-right:1px solid var(--glass-border);
    padding:10px 0;
  }
  .settings-content { flex:1;padding:20px;overflow-y:auto; }
  .settings-content h2 { font-size:18px;font-weight:800;margin-bottom:16px;color:var(--text); }
  .setting-row {
    display:flex;align-items:center;justify-content:space-between;
    padding:12px 0;border-bottom:1px solid rgba(255,255,255,0.06);
  }
  .setting-label { font-size:13px;font-weight:600;color:var(--text); }
  .setting-desc { font-size:11px;color:var(--text-dim);margin-top:2px; }
  /* toggle */
  .toggle { position:relative;width:42px;height:24px;cursor:pointer; }
  .toggle input { opacity:0;width:0;height:0; }
  .toggle-slider {
    position:absolute;inset:0;background:rgba(255,255,255,0.15);
    border-radius:24px;transition:0.3s;
  }
  .toggle-slider:before {
    content:'';position:absolute;width:18px;height:18px;
    background:#fff;border-radius:50%;top:3px;left:3px;transition:0.3s;
  }
  .toggle input:checked + .toggle-slider { background:var(--accent); }
  .toggle input:checked + .toggle-slider:before { transform:translateX(18px); }

  /* ===== APPS WINDOW ===== */
  #win-apps { top:90px;left:80px;width:600px;height:440px; }
  .apps-grid {
    display:grid;grid-template-columns:repeat(4,1fr);
    gap:12px;padding:20px;
  }
  .app-card {
    display:flex;flex-direction:column;align-items:center;gap:8px;
    padding:18px 10px;border-radius:14px;cursor:pointer;
    background:var(--glass);border:1px solid transparent;
    transition:all 0.25s;
  }
  .app-card:hover { background:var(--glass-hover);border-color:var(--glass-border);transform:translateY(-3px); }
  .app-icon {
    width:50px;height:50px;border-radius:14px;
    display:flex;align-items:center;justify-content:center;
    font-size:24px;
  }
  .app-card-name { font-size:12px;font-weight:700;color:var(--text-dim);text-align:center; }

  /* ===== GAMES ===== */
  #win-snake { top:80px;left:120px;width:400px;height:460px; }
  #win-memory { top:80px;left:120px;width:440px;height:500px; }
  #win-tictac { top:80px;left:150px;width:360px;height:440px; }
  #win-breakout { top:70px;left:100px;width:440px;height:520px; }

  .game-body { padding:16px;display:flex;flex-direction:column;align-items:center;gap:12px;flex:1; }
  .game-score {
    font-size:14px;font-weight:800;color:var(--accent);
    background:rgba(79,195,247,0.1);padding:4px 16px;border-radius:20px;
  }
  canvas { border-radius:10px;background:#050510;display:block; }
  .game-btn {
    padding:8px 28px;border-radius:30px;
    background:linear-gradient(135deg,var(--accent),var(--accent2));
    border:none;color:#fff;font-size:13px;font-weight:800;
    cursor:pointer;transition:all 0.2s;font-family:'Nunito',sans-serif;
  }
  .game-btn:hover { transform:scale(1.05);box-shadow:0 6px 20px rgba(79,195,247,0.35); }

  /* Memory game */
  .memory-grid {
    display:grid;grid-template-columns:repeat(4,1fr);
    gap:8px;width:100%;
  }
  .mem-card {
    aspect-ratio:1;border-radius:10px;cursor:pointer;
    background:rgba(79,195,247,0.1);border:1px solid rgba(79,195,247,0.2);
    display:flex;align-items:center;justify-content:center;
    font-size:22px;transition:all 0.3s;
  }
  .mem-card.flipped { background:rgba(167,139,250,0.2);border-color:var(--accent2); }
  .mem-card.matched { background:rgba(34,197,94,0.2);border-color:#22c55e;cursor:default; }
  .mem-card-back { display:none; }
  .mem-card.flipped .mem-card-back,.mem-card.matched .mem-card-back { display:block; }
  .mem-card-front { font-size:20px; }
  .mem-card.flipped .mem-card-front,.mem-card.matched .mem-card-front { display:none; }

  /* TicTac */
  .ttt-grid {
    display:grid;grid-template-columns:repeat(3,1fr);
    gap:6px;width:220px;
  }
  .ttt-cell {
    width:70px;height:70px;border-radius:10px;
    background:rgba(255,255,255,0.05);border:1px solid var(--glass-border);
    display:flex;align-items:center;justify-content:center;
    font-size:28px;font-weight:800;cursor:pointer;
    transition:all 0.2s;color:var(--text);
  }
  .ttt-cell:hover:not(.taken) { background:rgba(255,255,255,0.1); }
  .ttt-cell.x-cell { color:var(--accent); }
  .ttt-cell.o-cell { color:var(--accent2); }
  .ttt-status { font-size:14px;font-weight:700;color:var(--text-dim); }

  /* ===== WIDGET PANEL ===== */
  #widget-panel {
    position:absolute;right:14px;bottom:calc(var(--taskbar-h) + 14px);
    width:240px;display:none;flex-direction:column;gap:10px;
    animation:slideUp 0.3s ease;z-index:90;
  }
  #widget-panel.show { display:flex; }
  @keyframes slideUp { from{opacity:0;transform:translateY(20px);} to{opacity:1;transform:translateY(0);} }
  .widget {
    background:rgba(8,8,25,0.75);
    border:1px solid var(--glass-border);
    backdrop-filter:var(--blur);
    border-radius:14px;padding:14px;
  }
  .widget-title { font-size:11px;font-weight:800;color:var(--text-dim);text-transform:uppercase;letter-spacing:1px;margin-bottom:10px; }
  .weather-temp { font-size:36px;font-weight:800;color:var(--text); }
  .weather-desc { font-size:12px;color:var(--text-dim);margin-top:2px; }
  .perf-row { display:flex;align-items:center;gap:8px;margin-bottom:8px; }
  .perf-label { font-size:11px;font-weight:700;color:var(--text-dim);width:35px; }
  .perf-bar { flex:1;height:6px;background:rgba(255,255,255,0.08);border-radius:4px;overflow:hidden; }
  .perf-fill { height:100%;border-radius:4px;background:linear-gradient(90deg,var(--accent),var(--accent2));transition:width 1s; }
  .notif-item {
    display:flex;gap:8px;align-items:flex-start;
    padding:8px 0;border-bottom:1px solid rgba(255,255,255,0.05);
  }
  .notif-dot { width:8px;height:8px;border-radius:50%;background:var(--accent);margin-top:3px;flex-shrink:0; }
  .notif-text { font-size:11px;color:var(--text-dim);line-height:1.4; }

  /* ===== TASKBAR ===== */
  #taskbar {
    position:fixed;bottom:8px;left:50%;transform:translateX(-50%);
    display:flex;align-items:center;gap:6px;
    background:rgba(8,8,25,0.75);
    border:1px solid var(--glass-border);
    backdrop-filter:var(--blur);
    border-radius:50px;padding:6px 14px;
    height:var(--taskbar-h);
    z-index:200;
    box-shadow:0 8px 40px rgba(0,0,0,0.5);
  }
  .tb-item {
    width:42px;height:42px;border-radius:50%;
    display:flex;align-items:center;justify-content:center;
    cursor:pointer;position:relative;
    transition:all 0.25s cubic-bezier(.34,1.56,.64,1);
    background:transparent;
  }
  .tb-item:hover { background:var(--glass-hover);transform:translateY(-4px) scale(1.1); }
  .tb-item.active { background:rgba(79,195,247,0.12); }
  .tb-item svg { width:22px;height:22px; }
  .tb-sep { width:1px;height:26px;background:var(--glass-border);margin:0 4px; }
  .tb-tooltip {
    position:absolute;bottom:calc(100% + 10px);left:50%;transform:translateX(-50%);
    background:rgba(8,8,25,0.9);border:1px solid var(--glass-border);
    border-radius:8px;padding:4px 10px;font-size:11px;font-weight:700;
    white-space:nowrap;pointer-events:none;opacity:0;transition:opacity 0.2s;
  }
  .tb-item:hover .tb-tooltip { opacity:1; }
  .tb-dot {
    position:absolute;bottom:2px;width:4px;height:4px;
    border-radius:50%;background:var(--accent);
    display:none;
  }
  .tb-item.running .tb-dot { display:block; }

  /* ===== CONTEXT MENU ===== */
  #ctx-menu {
    position:fixed;background:rgba(8,8,25,0.9);
    border:1px solid var(--glass-border);backdrop-filter:var(--blur);
    border-radius:12px;padding:6px;z-index:500;display:none;
    min-width:180px;box-shadow:0 16px 48px rgba(0,0,0,0.5);
    animation:ctxOpen 0.15s ease;
  }
  @keyframes ctxOpen { from{opacity:0;transform:scale(0.95);} to{opacity:1;transform:scale(1);} }
  .ctx-item {
    display:flex;align-items:center;gap:10px;
    padding:8px 12px;border-radius:8px;cursor:pointer;
    font-size:13px;font-weight:600;color:var(--text-dim);
    transition:all 0.15s;
  }
  .ctx-item:hover { background:var(--glass-hover);color:var(--text); }
  .ctx-sep { height:1px;background:var(--glass-border);margin:4px 0; }

  /* ===== NOTIFICATION TOAST ===== */
  #toast {
    position:fixed;top:80px;right:20px;
    background:rgba(8,8,25,0.9);
    border:1px solid var(--glass-border);
    backdrop-filter:var(--blur);
    border-radius:14px;padding:12px 18px;
    font-size:13px;font-weight:700;color:var(--text);
    z-index:1000;opacity:0;transform:translateX(100px);
    transition:all 0.4s cubic-bezier(.34,1.56,.64,1);
    max-width:280px;display:flex;align-items:center;gap:10px;
  }
  #toast.show { opacity:1;transform:translateX(0); }
  .toast-dot { width:8px;height:8px;border-radius:50%;background:var(--accent);flex-shrink:0; }

  /* ===== LOCK SCREEN OVERLAY ===== */
  #lock-screen {
    display:none;position:fixed;inset:0;z-index:999;
    background:rgba(0,0,5,0.95);backdrop-filter:blur(30px);
    align-items:center;justify-content:center;flex-direction:column;gap:20px;
  }
  #lock-screen.show { display:flex; }
  .lock-time { font-size:72px;font-weight:800;color:var(--text);line-height:1; }
  .lock-date { font-size:18px;font-weight:600;color:var(--text-dim); }
  .lock-hint { font-size:13px;color:var(--text-dim);margin-top:20px;animation:lockPulse 2s infinite; }
  @keyframes lockPulse { 0%,100%{opacity:0.4;} 50%{opacity:1;} }

  /* Scrollbar */
  ::-webkit-scrollbar { width:4px; }
  ::-webkit-scrollbar-thumb { background:rgba(255,255,255,0.12);border-radius:4px; }

  /* file type colors */
  .ft-folder { background:rgba(251,191,36,0.15);color:#fbbf24; }
  .ft-image  { background:rgba(34,197,94,0.15);color:#22c55e; }
  .ft-music  { background:rgba(167,139,250,0.15);color:#a78bfa; }
  .ft-video  { background:rgba(249,115,22,0.15);color:#f97316; }
  .ft-doc    { background:rgba(79,195,247,0.15);color:#4fc3f7; }
  .ft-other  { background:rgba(255,255,255,0.08);color:#94a3b8; }
</style>
</head>
<body>

<!-- WALLPAPER -->
<div id="wallpaper">
  <div class="orb orb1"></div>
  <div class="orb orb2"></div>
  <div class="orb orb3"></div>
  <div class="stars" id="stars"></div>
</div>

<!-- DESKTOP -->
<div id="desktop">

  <!-- TOPBAR -->
  <div id="topbar">
    <div class="topbar-btn" id="btn-wifi" onclick="toggleTopbar(this,'wifi')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M5 12.55a11 11 0 0114.08 0M1.42 9a16 16 0 0121.16 0M8.53 16.11a6 6 0 016.95 0M12 20h.01"/>
      </svg>
      Wi-Fi
    </div>
    <div class="topbar-sep"></div>
    <div class="topbar-btn" id="btn-bt" onclick="toggleTopbar(this,'bluetooth')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <polyline points="6.5 6.5 17.5 17.5 12 23 12 1 17.5 6.5 6.5 17.5"/>
      </svg>
      Bluetooth
    </div>
    <div class="topbar-sep"></div>
    <div class="topbar-btn" id="btn-notif" onclick="toggleTopbar(this,'notifications')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9M13.73 21a2 2 0 01-3.46 0"/>
      </svg>
      Bildirishnomalar
    </div>
    <div class="topbar-sep"></div>
    <div id="clock-display">--:--</div>
  </div>

  <!-- SEARCH -->
  <div id="search-bar">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
    </svg>
    <input type="text" placeholder="Qidirish...">
  </div>

  <!-- AI ISLAND -->
  <div id="ai-island">
    <div class="ai-dot"></div>
    <span id="ai-label">AI Copilot</span>
  </div>

  <!-- ========== FILE EXPLORER ========== -->
  <div class="win" id="win-files">
    <div class="win-titlebar" id="drag-files">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-files')"></div>
        <div class="win-btn win-min" onclick="minWin('win-files')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title" id="file-win-title">File Explorer</span>
    </div>
    <div class="win-body" style="display:flex;position:relative;">
      <div class="file-sidebar">
        <div class="sidebar-item active" onclick="openFolder('desktop',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" w="7" h="7"/><rect x="14" y="3" w="7" h="7"/><rect x="3" y="14" w="7" h="7"/><rect x="14" y="14" w="7" h="7"/></svg>
          Desktop
        </div>
        <div class="sidebar-item" onclick="openFolder('downloads',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4M7 10l5 5 5-5M12 15V3"/></svg>
          Downloads
        </div>
        <div class="sidebar-item" onclick="openFolder('music',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18V5l12-2v13M6 21a3 3 0 100-6 3 3 0 000 6zM18 19a3 3 0 100-6 3 3 0 000 6z"/></svg>
          Music
        </div>
        <div class="sidebar-item" onclick="openFolder('pictures',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" w="18" h="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
          Pictures
        </div>
        <div class="sidebar-item" onclick="openFolder('videos',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="23 7 16 12 23 17 23 7"/><rect x="1" y="5" w="15" h="14" rx="2"/></svg>
          Videos
        </div>
        <div class="sidebar-item" onclick="openFolder('documents',this)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
          Documents
        </div>
      </div>
      <div class="file-main">
        <div class="file-toolbar">
          <span class="file-path" id="file-path-display">Desktop</span>
          <div class="file-add-btn" onclick="showUpload()">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
            Qo'shish
          </div>
        </div>
        <div class="file-grid" id="file-grid"></div>
      </div>
      <!-- Upload overlay -->
      <div class="upload-overlay" id="upload-overlay">
        <div class="upload-box" id="drop-zone">
          <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="#4fc3f7" stroke-width="2" style="margin:0 auto 12px;display:block"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4M17 8l-5-5-5 5M12 3v12"/></svg>
          <p>Fayl tanlang yoki bu yerga tashlang</p>
          <span>Barcha fayl turlari qabul qilinadi</span>
          <br><br>
          <input type="file" id="file-input" multiple style="display:none">
          <div class="file-add-btn" style="display:inline-flex;margin-top:8px" onclick="document.getElementById('file-input').click()">Fayl tanlash</div>
        </div>
        <div class="upload-close" onclick="hideUpload()">Bekor qilish</div>
      </div>
    </div>
  </div>

  <!-- ========== SETTINGS ========== -->
  <div class="win" id="win-settings">
    <div class="win-titlebar" id="drag-settings">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-settings')"></div>
        <div class="win-btn win-min" onclick="minWin('win-settings')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title">Sozlamalar</span>
    </div>
    <div class="win-body" style="display:flex;">
      <div class="settings-nav">
        <div class="sidebar-item active" onclick="settingsNav('system',this)">Tizim</div>
        <div class="sidebar-item" onclick="settingsNav('network',this)">Tarmoq</div>
        <div class="sidebar-item" onclick="settingsNav('display',this)">Ekran</div>
        <div class="sidebar-item" onclick="settingsNav('about',this)">Haqida</div>
      </div>
      <div class="settings-content" id="settings-content"></div>
    </div>
  </div>

  <!-- ========== APPS ========== -->
  <div class="win" id="win-apps">
    <div class="win-titlebar" id="drag-apps">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-apps')"></div>
        <div class="win-btn win-min" onclick="minWin('win-apps')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title">Ilovalar</span>
    </div>
    <div class="win-body">
      <div class="apps-grid" id="apps-grid"></div>
    </div>
  </div>

  <!-- ========== SNAKE ========== -->
  <div class="win" id="win-snake">
    <div class="win-titlebar" id="drag-snake">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-snake')"></div>
        <div class="win-btn win-min" onclick="minWin('win-snake')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title">Snake</span>
    </div>
    <div class="win-body">
      <div class="game-body">
        <div class="game-score" id="snake-score">Score: 0</div>
        <canvas id="snake-canvas" width="320" height="320"></canvas>
        <div style="font-size:11px;color:var(--text-dim);">Arrow keys bilan boshqarish</div>
        <button class="game-btn" onclick="startSnake()">Boshlash</button>
      </div>
    </div>
  </div>

  <!-- ========== MEMORY ========== -->
  <div class="win" id="win-memory">
    <div class="win-titlebar" id="drag-memory">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-memory')"></div>
        <div class="win-btn win-min" onclick="minWin('win-memory')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title">Memory Match</span>
    </div>
    <div class="win-body">
      <div class="game-body">
        <div class="game-score" id="memory-score">Juftlar: 0 / 8</div>
        <div class="memory-grid" id="memory-grid"></div>
        <button class="game-btn" onclick="initMemory()">Qayta boshlash</button>
      </div>
    </div>
  </div>

  <!-- ========== TIC TAC ========== -->
  <div class="win" id="win-tictac">
    <div class="win-titlebar" id="drag-tictac">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-tictac')"></div>
        <div class="win-btn win-min" onclick="minWin('win-tictac')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title">Tic Tac Toe</span>
    </div>
    <div class="win-body">
      <div class="game-body">
        <div class="ttt-status" id="ttt-status">X o'yinchi boshlaydi</div>
        <div class="ttt-grid" id="ttt-grid"></div>
        <button class="game-btn" onclick="initTTT()">Qayta boshlash</button>
      </div>
    </div>
  </div>

  <!-- ========== BREAKOUT ========== -->
  <div class="win" id="win-breakout">
    <div class="win-titlebar" id="drag-breakout">
      <div class="win-controls">
        <div class="win-btn win-close" onclick="closeWin('win-breakout')"></div>
        <div class="win-btn win-min" onclick="minWin('win-breakout')"></div>
        <div class="win-btn win-max"></div>
      </div>
      <span class="win-title">Breakout</span>
    </div>
    <div class="win-body">
      <div class="game-body">
        <div class="game-score" id="breakout-score">Score: 0</div>
        <canvas id="breakout-canvas" width="380" height="300"></canvas>
        <div style="font-size:11px;color:var(--text-dim);">Mouse bilan boshqarish</div>
        <button class="game-btn" onclick="startBreakout()">Boshlash</button>
      </div>
    </div>
  </div>

  <!-- WIDGET PANEL -->
  <div id="widget-panel">
    <div class="widget">
      <div class="widget-title">Ob-havo</div>
      <div class="weather-temp">22°C</div>
      <div class="weather-desc">Toshkent - Quyoshli</div>
    </div>
    <div class="widget">
      <div class="widget-title">Performance</div>
      <div class="perf-row"><span class="perf-label">CPU</span><div class="perf-bar"><div class="perf-fill" id="cpu-bar" style="width:34%"></div></div></div>
      <div class="perf-row"><span class="perf-label">RAM</span><div class="perf-bar"><div class="perf-fill" id="ram-bar" style="width:56%"></div></div></div>
      <div class="perf-row"><span class="perf-label">Disk</span><div class="perf-bar"><div class="perf-fill" id="disk-bar" style="width:72%"></div></div></div>
    </div>
    <div class="widget">
      <div class="widget-title">Bildirishnomalar</div>
      <div class="notif-item"><div class="notif-dot"></div><span class="notif-text">Tizim yangilandi</span></div>
      <div class="notif-item"><div class="notif-dot" style="background:var(--accent2)"></div><span class="notif-text">AI Copilot tayyor</span></div>
      <div class="notif-item"><div class="notif-dot" style="background:#22c55e"></div><span class="notif-text">Wi-Fi ulandi</span></div>
    </div>
  </div>

</div><!-- end desktop -->

<!-- TASKBAR -->
<div id="taskbar">
  <!-- Start -->
  <div class="tb-item" onclick="openWin('win-apps')" id="tb-apps">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/>
      <rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/>
    </svg>
    <span class="tb-tooltip">Ilovalar</span>
    <div class="tb-dot"></div>
  </div>
  <div class="tb-sep"></div>
  <!-- Files -->
  <div class="tb-item" onclick="openWin('win-files')" id="tb-files">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <path d="M22 19a2 2 0 01-2 2H4a2 2 0 01-2-2V5a2 2 0 012-2h5l2 3h9a2 2 0 012 2z"/>
    </svg>
    <span class="tb-tooltip">Fayllar</span>
    <div class="tb-dot"></div>
  </div>
  <!-- Settings -->
  <div class="tb-item" onclick="openWin('win-settings')" id="tb-settings">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <circle cx="12" cy="12" r="3"/>
      <path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-2 2 2 2 0 01-2-2v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83 0 2 2 0 010-2.83l.06-.06A1.65 1.65 0 004.68 15a1.65 1.65 0 00-1.51-1H3a2 2 0 01-2-2 2 2 0 012-2h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 010-2.83 2 2 0 012.83 0l.06.06A1.65 1.65 0 009 4.68a1.65 1.65 0 001-1.51V3a2 2 0 012-2 2 2 0 012 2v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 0 2 2 0 010 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 012 2 2 2 0 01-2 2h-.09a1.65 1.65 0 00-1.51 1z"/>
    </svg>
    <span class="tb-tooltip">Sozlamalar</span>
    <div class="tb-dot"></div>
  </div>
  <div class="tb-sep"></div>
  <!-- Games -->
  <div class="tb-item" onclick="openWin('win-snake')" id="tb-snake">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2z"/>
      <path d="M8 12h8M12 8v8"/>
    </svg>
    <span class="tb-tooltip">Snake</span>
    <div class="tb-dot"></div>
  </div>
  <div class="tb-item" onclick="openWin('win-memory')" id="tb-memory">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 7V5a2 2 0 00-2-2h-4a2 2 0 00-2 2v2"/>
    </svg>
    <span class="tb-tooltip">Memory</span>
    <div class="tb-dot"></div>
  </div>
  <div class="tb-item" onclick="openWin('win-tictac')" id="tb-tictac">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <line x1="9" y1="3" x2="9" y2="21"/><line x1="15" y1="3" x2="15" y2="21"/>
      <line x1="3" y1="9" x2="21" y2="9"/><line x1="3" y1="15" x2="21" y2="15"/>
    </svg>
    <span class="tb-tooltip">Tic Tac Toe</span>
    <div class="tb-dot"></div>
  </div>
  <div class="tb-item" onclick="openWin('win-breakout')" id="tb-breakout">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <rect x="2" y="3" width="20" height="4" rx="1"/><circle cx="12" cy="14" r="2"/>
      <rect x="7" y="20" width="10" height="2" rx="1"/>
    </svg>
    <span class="tb-tooltip">Breakout</span>
    <div class="tb-dot"></div>
  </div>
  <div class="tb-sep"></div>
  <!-- Widgets -->
  <div class="tb-item" onclick="toggleWidgets()" id="tb-widgets">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
      <path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/>
      <polyline points="9 22 9 12 15 12 15 22"/>
    </svg>
    <span class="tb-tooltip">Vidjetlar</span>
    <div class="tb-dot"></div>
  </div>
</div>

<!-- CONTEXT MENU -->
<div id="ctx-menu">
  <div class="ctx-item" onclick="hideCtx();openWin('win-apps')">Ilovalar</div>
  <div class="ctx-item" onclick="hideCtx();openWin('win-files')">Fayllar</div>
  <div class="ctx-sep"></div>
  <div class="ctx-item" onclick="hideCtx();openWin('win-settings')">Sozlamalar</div>
  <div class="ctx-sep"></div>
  <div class="ctx-item" onclick="hideCtx();changeWallpaper()">Fon o'zgartirish</div>
</div>

<!-- TOAST -->
<div id="toast"><div class="toast-dot"></div><span id="toast-msg"></span></div>

<!-- LOCK SCREEN -->
<div id="lock-screen">
  <div class="lock-time" id="lock-time">00:00</div>
  <div class="lock-date" id="lock-date">--</div>
  <div class="lock-hint">Bosish uchun istalgan joyni bosing</div>
</div>

<script>
// ============================================================
// STARS
// ============================================================
(function(){
  const c=document.getElementById('stars');
  for(let i=0;i<120;i++){
    const s=document.createElement('div');
    s.className='star';
    s.style.cssText=`left:${Math.random()*100}%;top:${Math.random()*100}%;
      animation-delay:${Math.random()*4}s;animation-duration:${2+Math.random()*3}s;
      opacity:${Math.random()*0.6+0.1};width:${Math.random()<0.3?3:2}px;height:${Math.random()<0.3?3:2}px;`;
    c.appendChild(s);
  }
})();

// ============================================================
// CLOCK
// ============================================================
function updateClock(){
  const n=new Date();
  const h=String(n.getHours()).padStart(2,'0');
  const m=String(n.getMinutes()).padStart(2,'0');
  document.getElementById('clock-display').textContent=h+':'+m;
  document.getElementById('lock-time').textContent=h+':'+m;
  const days=['Yakshanba','Dushanba','Seshanba','Chorshanba','Payshanba','Juma','Shanba'];
  const months=['Yanvar','Fevral','Mart','Aprel','May','Iyun','Iyul','Avgust','Sentabr','Oktabr','Noyabr','Dekabr'];
  document.getElementById('lock-date').textContent=days[n.getDay()]+', '+n.getDate()+' '+months[n.getMonth()]+' '+n.getFullYear();
}
setInterval(updateClock,1000); updateClock();

// ============================================================
// TOAST
// ============================================================
function showToast(msg){
  const t=document.getElementById('toast');
  document.getElementById('toast-msg').textContent=msg;
  t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),3000);
}

// ============================================================
// TOPBAR TOGGLES
// ============================================================
const toggleState={wifi:false,bluetooth:false,notifications:false};
function toggleTopbar(el,key){
  toggleState[key]=!toggleState[key];
  el.classList.toggle('active',toggleState[key]);
  const labels={wifi:'Wi-Fi',bluetooth:'Bluetooth',notifications:'Bildirishnomalar'};
  showToast(labels[key]+' '+(toggleState[key]?'yoqildi':'o\'chirildi'));
}

// ============================================================
// AI ISLAND
// ============================================================
document.getElementById('ai-island').addEventListener('click',function(){
  const msgs=['Salom! Qanday yordam kerak?','Hozir tahlil qilyapman...','Tayyor! Savolingiz bormi?'];
  document.getElementById('ai-label').textContent=msgs[Math.floor(Math.random()*msgs.length)];
  setTimeout(()=>document.getElementById('ai-label').textContent='AI Copilot',2500);
});

// ============================================================
// WINDOW MANAGEMENT
// ============================================================
const zBase=50;
let zTop=zBase;
function openWin(id){
  const w=document.getElementById(id);
  w.classList.add('visible');
  w.style.zIndex=++zTop;
  const tb=document.getElementById('tb-'+id.replace('win-',''));
  if(tb) tb.classList.add('running');
}
function closeWin(id){
  document.getElementById(id).classList.remove('visible');
  const tb=document.getElementById('tb-'+id.replace('win-',''));
  if(tb) tb.classList.remove('running');
}
function minWin(id){
  document.getElementById(id).classList.remove('visible');
}

// Drag windows
function makeDraggable(titlebarId,winId){
  const bar=document.getElementById(titlebarId);
  const win=document.getElementById(winId);
  let ox,oy,dragging=false;
  bar.addEventListener('mousedown',e=>{
    if(e.target.classList.contains('win-btn')) return;
    dragging=true;
    ox=e.clientX-win.offsetLeft;
    oy=e.clientY-win.offsetTop;
    win.style.zIndex=++zTop;
    e.preventDefault();
  });
  document.addEventListener('mousemove',e=>{
    if(!dragging) return;
    win.style.left=(e.clientX-ox)+'px';
    win.style.top=(e.clientY-oy)+'px';
  });
  document.addEventListener('mouseup',()=>dragging=false);
}
['files','settings','apps','snake','memory','tictac','breakout'].forEach(n=>{
  makeDraggable('drag-'+n,'win-'+n);
});

// ============================================================
// FILE SYSTEM (localStorage)
// ============================================================
const FS_KEY='win12_fs';
function loadFS(){
  try{ return JSON.parse(localStorage.getItem(FS_KEY))||getDefaultFS(); }
  catch(e){ return getDefaultFS(); }
}
function saveFS(fs){ localStorage.setItem(FS_KEY,JSON.stringify(fs)); }
function getDefaultFS(){
  return {
    desktop:[],
    downloads:[{name:'readme.txt',type:'doc'},{name:'setup.exe',type:'other'}],
    music:[{name:'Eshq.mp3',type:'music'},{name:'Toshkent.mp3',type:'music'}],
    pictures:[{name:'Sunset.jpg',type:'image'},{name:'Screenshot.png',type:'image'}],
    videos:[{name:'Demo.mp4',type:'video'}],
    documents:[{name:'CV.docx',type:'doc'},{name:'Notes.txt',type:'doc'}]
  };
}
let fs=loadFS();
let currentFolder='desktop';

const folderIcons={
  doc:'<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>',
  image:'<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>',
  music:'<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>',
  video:'<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="23 7 16 12 23 17 23 7"/><rect x="1" y="5" width="15" height="14" rx="2"/></svg>',
  other:'<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M13 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V9z"/><polyline points="13 2 13 9 20 9"/></svg>'
};

function renderFiles(folder){
  currentFolder=folder;
  document.getElementById('file-path-display').textContent=folderLabel(folder);
  document.getElementById('file-win-title').textContent='File Explorer - '+folderLabel(folder);
  const grid=document.getElementById('file-grid');
  grid.innerHTML='';
  const items=fs[folder]||[];
  if(items.length===0){
    grid.innerHTML='<div style="color:var(--text-dim);font-size:12px;padding:20px;grid-column:1/-1;">Bu papka bo\'sh</div>';
    return;
  }
  items.forEach((item,idx)=>{
    const div=document.createElement('div');
    div.className='file-item';
    div.innerHTML=`<div class="file-icon ft-${item.type}">${folderIcons[item.type]||folderIcons.other}</div>
      <span class="file-name">${item.name}</span>`;
    div.addEventListener('contextmenu',e=>{
      e.preventDefault();e.stopPropagation();
      showFileCtx(e,folder,idx);
    });
    grid.appendChild(div);
  });
}
function folderLabel(f){
  return {desktop:'Desktop',downloads:'Downloads',music:'Music',pictures:'Pictures',videos:'Videos',documents:'Documents'}[f]||f;
}
function openFolder(folder,el){
  document.querySelectorAll('.sidebar-item').forEach(i=>i.classList.remove('active'));
  el.classList.add('active');
  renderFiles(folder);
}
renderFiles('desktop');

// File upload
function showUpload(){ document.getElementById('upload-overlay').classList.add('show'); }
function hideUpload(){ document.getElementById('upload-overlay').classList.remove('show'); }

document.getElementById('file-input').addEventListener('change',function(){
  const files=Array.from(this.files);
  files.forEach(f=>{
    const ext=f.name.split('.').pop().toLowerCase();
    let type='other';
    if(['jpg','jpeg','png','gif','webp','svg'].includes(ext)) type='image';
    else if(['mp3','wav','ogg','flac','aac'].includes(ext)) type='music';
    else if(['mp4','mkv','avi','mov','webm'].includes(ext)) type='video';
    else if(['doc','docx','txt','pdf','xls','xlsx','ppt','pptx'].includes(ext)) type='doc';
    fs[currentFolder].push({name:f.name,type});
  });
  saveFS(fs);
  renderFiles(currentFolder);
  hideUpload();
  showToast(files.length+' ta fayl qo\'shildi');
  this.value='';
});

// Drag & drop on upload area
const dz=document.getElementById('drop-zone');
dz.addEventListener('dragover',e=>{e.preventDefault();dz.style.borderColor='#a78bfa';});
dz.addEventListener('dragleave',()=>dz.style.borderColor='var(--accent)');
dz.addEventListener('drop',e=>{
  e.preventDefault();dz.style.borderColor='var(--accent)';
  const files=Array.from(e.dataTransfer.files);
  files.forEach(f=>{
    const ext=f.name.split('.').pop().toLowerCase();
    let type='other';
    if(['jpg','jpeg','png','gif','webp'].includes(ext)) type='image';
    else if(['mp3','wav','ogg'].includes(ext)) type='music';
    else if(['mp4','mkv','avi'].includes(ext)) type='video';
    else if(['doc','docx','txt','pdf'].includes(ext)) type='doc';
    fs[currentFolder].push({name:f.name,type});
  });
  saveFS(fs);renderFiles(currentFolder);hideUpload();
  showToast(files.length+' ta fayl qo\'shildi');
});

// File context menu (delete)
let fileCtxData={folder:null,idx:null};
function showFileCtx(e,folder,idx){
  fileCtxData={folder,idx};
  const m=document.getElementById('ctx-menu');
  m.innerHTML=`<div class="ctx-item" onclick="deleteFile()">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6"/><path d="M10 11v6M14 11v6"/><path d="M9 6V4h6v2"/></svg>
    O'chirish</div>
  <div class="ctx-sep"></div>
  <div class="ctx-item" onclick="hideCtx()">Bekor qilish</div>`;
  m.style.left=e.clientX+'px';m.style.top=e.clientY+'px';m.style.display='block';
}
function deleteFile(){
  if(fileCtxData.folder){
    fs[fileCtxData.folder].splice(fileCtxData.idx,1);
    saveFS(fs);renderFiles(fileCtxData.folder);
    showToast('Fayl o\'chirildi');
  }
  hideCtx();resetCtxMenu();
}
function resetCtxMenu(){
  document.getElementById('ctx-menu').innerHTML=`
    <div class="ctx-item" onclick="hideCtx();openWin('win-apps')">Ilovalar</div>
    <div class="ctx-item" onclick="hideCtx();openWin('win-files')">Fayllar</div>
    <div class="ctx-sep"></div>
    <div class="ctx-item" onclick="hideCtx();openWin('win-settings')">Sozlamalar</div>
    <div class="ctx-sep"></div>
    <div class="ctx-item" onclick="hideCtx();changeWallpaper()">Fon o'zgartirish</div>`;
}

// ============================================================
// SETTINGS
// ============================================================
const settingsData={
  system:[
    {label:'Ovoz',desc:'Tizim ovozi',key:'sound'},
    {label:'Dark Mode',desc:'Qorong\'u rejim',key:'dark'},
    {label:'Animatsiyalar',desc:'UI animatsiyalar',key:'anim'},
    {label:'Bildirishnomalar',desc:'Push bildirishnomalar',key:'notif2'}
  ],
  network:[
    {label:'Wi-Fi',desc:'Simsiz tarmoq',key:'wifi2'},
    {label:'Bluetooth',desc:'Bluetooth qurilmalar',key:'bt2'},
    {label:'VPN',desc:'Virtual private network',key:'vpn'},
  ],
  display:[
    {label:'HDR',desc:'Yuqori dinamik diapazon',key:'hdr'},
    {label:'Night Light',desc:'Ko\'z himoyasi',key:'night'},
    {label:'Auto Brightness',desc:'Avtomatik yorqinlik',key:'autobr'},
  ],
  about:null
};
const settingsState={};
function settingsNav(page,el){
  document.querySelectorAll('.settings-nav .sidebar-item').forEach(i=>i.classList.remove('active'));
  el.classList.add('active');
  const c=document.getElementById('settings-content');
  if(page==='about'){
    c.innerHTML=`<h2>Windows 12 Haqida</h2>
      <div style="color:var(--text-dim);font-size:13px;line-height:1.8;">
        <p><strong style="color:var(--text)">Versiya:</strong> Windows 12 Aether UI</p>
        <p><strong style="color:var(--text)">Qurilma:</strong> Concept PC</p>
        <p><strong style="color:var(--text)">Processor:</strong> AI-Core X1</p>
        <p><strong style="color:var(--text)">RAM:</strong> 32 GB</p>
        <p><strong style="color:var(--text)">Disk:</strong> 1 TB SSD</p>
        <p style="margin-top:12px;color:var(--accent2)">Yangilanish: Tayyor</p>
      </div>`;
    return;
  }
  const rows=settingsData[page]||[];
  c.innerHTML=`<h2>${{system:'Tizim',network:'Tarmoq',display:'Ekran'}[page]}</h2>`+
    rows.map(r=>`
      <div class="setting-row">
        <div><div class="setting-label">${r.label}</div><div class="setting-desc">${r.desc}</div></div>
        <label class="toggle"><input type="checkbox" ${settingsState[r.key]?'checked':''} onchange="settingsState['${r.key}']=this.checked;showToast('${r.label} '+(this.checked?'yoqildi':'o\\'chirildi'))">
        <span class="toggle-slider"></span></label>
      </div>`).join('');
}
settingsNav('system',document.querySelector('.settings-nav .sidebar-item'));

// ============================================================
// APPS
// ============================================================
const appsData=[
  {name:'Fayllar',icon:'ft-folder',win:'win-files',svg:'<path d="M22 19a2 2 0 01-2 2H4a2 2 0 01-2-2V5a2 2 0 012-2h5l2 3h9a2 2 0 012 2z"/>'},
  {name:'Sozlamalar',icon:'ft-doc',win:'win-settings',svg:'<circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83-2.83l.06-.06A1.65 1.65 0 004.68 15a1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 012.83-2.83l.06.06A1.65 1.65 0 009 4.68a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 010 4h-.09a1.65 1.65 0 00-1.51 1z"/>'},
  {name:'Snake',icon:'ft-music',win:'win-snake',svg:'<path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 002 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/>'},
  {name:'Memory',icon:'ft-image',win:'win-memory',svg:'<rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 7V5a2 2 0 00-2-2h-4a2 2 0 00-2 2v2"/>'},
  {name:'Tic Tac',icon:'ft-video',win:'win-tictac',svg:'<line x1="9" y1="3" x2="9" y2="21"/><line x1="15" y1="3" x2="15" y2="21"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="3" y1="15" x2="21" y2="15"/>'},
  {name:'Breakout',icon:'ft-other',win:'win-breakout',svg:'<rect x="2" y="3" width="20" height="4" rx="1"/><circle cx="12" cy="14" r="2"/><rect x="7" y="20" width="10" height="2" rx="1"/>'},
  {name:'Music',icon:'ft-music',win:'win-files',extra:'music',svg:'<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/>'},
  {name:'Pictures',icon:'ft-image',win:'win-files',extra:'pictures',svg:'<rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/>'},
];
(function(){
  const g=document.getElementById('apps-grid');
  appsData.forEach(a=>{
    const d=document.createElement('div');
    d.className='app-card';
    d.innerHTML=`<div class="app-icon ${a.icon}"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">${a.svg}</svg></div>
      <span class="app-card-name">${a.name}</span>`;
    d.onclick=()=>{
      closeWin('win-apps');
      if(a.extra){
        openWin(a.win);
        const si=document.querySelector(`.sidebar-item[onclick*="${a.extra}"]`);
        if(si){document.querySelectorAll('.sidebar-item').forEach(x=>x.classList.remove('active'));si.classList.add('active');}
        renderFiles(a.extra);
      } else { openWin(a.win); }
    };
    g.appendChild(d);
  });
})();

// ============================================================
// WIDGET PANEL
// ============================================================
function toggleWidgets(){
  document.getElementById('widget-panel').classList.toggle('show');
}
// Animate perf bars
setInterval(()=>{
  document.getElementById('cpu-bar').style.width=(20+Math.random()*60)+'%';
  document.getElementById('ram-bar').style.width=(40+Math.random()*40)+'%';
},3000);

// ============================================================
// CONTEXT MENU (right click)
// ============================================================
document.addEventListener('contextmenu',e=>{
  if(e.target.closest('.win')||e.target.closest('#ctx-menu')||e.target.closest('.file-item')) return;
  e.preventDefault();
  const m=document.getElementById('ctx-menu');
  resetCtxMenu();
  m.style.left=Math.min(e.clientX,window.innerWidth-200)+'px';
  m.style.top=Math.min(e.clientY,window.innerHeight-200)+'px';
  m.style.display='block';
});
document.addEventListener('click',()=>hideCtx());
function hideCtx(){ document.getElementById('ctx-menu').style.display='none'; }

function changeWallpaper(){
  const gradients=[
    'radial-gradient(ellipse at 20% 50%,#1a0533 0%,transparent 60%),radial-gradient(ellipse at 80% 20%,#001a3a 0%,transparent 60%),linear-gradient(135deg,#06001a,#000d24)',
    'radial-gradient(ellipse at 70% 30%,#1a2533 0%,transparent 60%),radial-gradient(ellipse at 20% 80%,#001a2a 0%,transparent 60%),linear-gradient(135deg,#001a06,#002400)',
    'radial-gradient(ellipse at 50% 50%,#33001a 0%,transparent 60%),radial-gradient(ellipse at 90% 10%,#1a0000 0%,transparent 60%),linear-gradient(135deg,#1a0006,#240002)',
    'radial-gradient(ellipse at 30% 70%,#001833 0%,transparent 60%),radial-gradient(ellipse at 80% 30%,#001a1a 0%,transparent 60%),linear-gradient(135deg,#000d1a,#00181a)',
  ];
  document.getElementById('wallpaper').style.background=gradients[Math.floor(Math.random()*gradients.length)];
  showToast('Fon o\'zgartirildi');
}

// ============================================================
// SNAKE GAME
// ============================================================
let snakeInterval=null;
let snake=[{x:10,y:10}],dir={x:1,y:0},food={x:15,y:10},snakeScore=0;
function startSnake(){
  snake=[{x:10,y:10}];dir={x:1,y:0};snakeScore=0;
  placeFood();
  if(snakeInterval) clearInterval(snakeInterval);
  snakeInterval=setInterval(stepSnake,120);
}
function placeFood(){
  food={x:Math.floor(Math.random()*20),y:Math.floor(Math.random()*20)};
}
function stepSnake(){
  const head={x:snake[0].x+dir.x,y:snake[0].y+dir.y};
  if(head.x<0||head.x>=20||head.y<0||head.y>=20||snake.some(s=>s.x===head.x&&s.y===head.y)){
    clearInterval(snakeInterval);showToast('Snake tugadi! Score: '+snakeScore);return;
  }
  snake.unshift(head);
  if(head.x===food.x&&head.y===food.y){snakeScore++;document.getElementById('snake-score').textContent='Score: '+snakeScore;placeFood();}
  else snake.pop();
  drawSnake();
}
function drawSnake(){
  const cv=document.getElementById('snake-canvas');
  const ctx=cv.getContext('2d');
  ctx.fillStyle='#050510';ctx.fillRect(0,0,320,320);
  const sz=16;
  ctx.fillStyle='#ef4444';ctx.beginPath();ctx.arc(food.x*sz+sz/2,food.y*sz+sz/2,sz/2-1,0,Math.PI*2);ctx.fill();
  snake.forEach((s,i)=>{
    ctx.fillStyle=i===0?'#4fc3f7':'#1e6b8a';
    ctx.beginPath();ctx.roundRect(s.x*sz+1,s.y*sz+1,sz-2,sz-2,4);ctx.fill();
  });
}
document.addEventListener('keydown',e=>{
  const keys={ArrowUp:{x:0,y:-1},ArrowDown:{x:0,y:1},ArrowLeft:{x:-1,y:0},ArrowRight:{x:1,y:0}};
  if(keys[e.key]){
    const d=keys[e.key];
    if(d.x!==-dir.x||d.y!==-dir.y) dir=d;
    e.preventDefault();
  }
});
drawSnake();

// ============================================================
// MEMORY GAME
// ============================================================
const memSymbols=['A','B','C','D','E','F','G','H'];
let memCards=[],memFlipped=[],memMatched=0,memPairs=0,memLock=false;
function initMemory(){
  memMatched=0;memPairs=0;memFlipped=[];memLock=false;
  document.getElementById('memory-score').textContent='Juftlar: 0 / 8';
  const syms=[...memSymbols,...memSymbols];
  for(let i=syms.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[syms[i],syms[j]]=[syms[j],syms[i]];}
  memCards=syms;
  const g=document.getElementById('memory-grid');
  g.innerHTML='';
  syms.forEach((s,i)=>{
    const d=document.createElement('div');
    d.className='mem-card';
    d.dataset.idx=i;d.dataset.val=s;
    d.innerHTML=`<span class="mem-card-front">?</span><span class="mem-card-back">${s}</span>`;
    d.onclick=()=>flipMemCard(d);
    g.appendChild(d);
  });
}
function flipMemCard(card){
  if(memLock||card.classList.contains('flipped')||card.classList.contains('matched')) return;
  card.classList.add('flipped');
  memFlipped.push(card);
  if(memFlipped.length===2){
    memLock=true;
    if(memFlipped[0].dataset.val===memFlipped[1].dataset.val){
      memFlipped.forEach(c=>c.classList.add('matched'));
      memMatched++;
      document.getElementById('memory-score').textContent='Juftlar: '+memMatched+' / 8';
      if(memMatched===8) showToast('Memory: Hammasi topildi!');
      memFlipped=[];memLock=false;
    } else {
      setTimeout(()=>{memFlipped.forEach(c=>c.classList.remove('flipped'));memFlipped=[];memLock=false;},900);
    }
  }
}
initMemory();

// ============================================================
// TIC TAC TOE
// ============================================================
let tttBoard,tttTurn,tttOver;
const tttWins=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
function initTTT(){
  tttBoard=Array(9).fill('');tttTurn='X';tttOver=false;
  document.getElementById('ttt-status').textContent='X o\'yinchi boshlaydi';
  const g=document.getElementById('ttt-grid');g.innerHTML='';
  for(let i=0;i<9;i++){
    const d=document.createElement('div');d.className='ttt-cell';d.dataset.i=i;
    d.onclick=()=>tttClick(d,i);g.appendChild(d);
  }
}
function tttClick(el,i){
  if(tttOver||tttBoard[i]) return;
  tttBoard[i]=tttTurn;
  el.textContent=tttTurn;
  el.classList.add(tttTurn==='X'?'x-cell':'o-cell');
  el.classList.add('taken');
  const winner=checkTTT();
  if(winner){
    tttOver=true;
    document.getElementById('ttt-status').textContent=winner+' yutdi!';
    showToast('Tic Tac Toe: '+winner+' yutdi!');
  } else if(!tttBoard.includes('')){
    tttOver=true;
    document.getElementById('ttt-status').textContent='Durang!';
  } else {
    tttTurn=tttTurn==='X'?'O':'X';
    document.getElementById('ttt-status').textContent=tttTurn+' o\'yinchi navbati';
  }
}
function checkTTT(){
  for(const [a,b,c] of tttWins){
    if(tttBoard[a]&&tttBoard[a]===tttBoard[b]&&tttBoard[a]===tttBoard[c]) return tttBoard[a];
  }return null;
}
initTTT();

// ============================================================
// BREAKOUT GAME
// ============================================================
let boInterval=null,boScore=0;
let boBall,boPaddle,boBricks;
function startBreakout(){
  const cv=document.getElementById('breakout-canvas');
  boScore=0;document.getElementById('breakout-score').textContent='Score: 0';
  boBall={x:190,y:200,dx:3,dy:-3,r:7};
  boPaddle={x:150,w:80,h:10,y:285};
  boBricks=[];
  const cols=7,rows=4;
  const bw=50,bh=16,gap=4,startX=10;
  const colors=['#ef4444','#f97316','#eab308','#22c55e','#4fc3f7','#a78bfa','#ec4899'];
  for(let r=0;r<rows;r++)for(let c=0;c<cols;c++)
    boBricks.push({x:startX+c*(bw+gap),y:20+r*(bh+gap),w:bw,h:bh,alive:true,color:colors[c%colors.length]});
  if(boInterval) clearInterval(boInterval);
  boInterval=setInterval(()=>boStep(cv),16);
  cv.onmousemove=e=>{
    const rect=cv.getBoundingClientRect();
    boPaddle.x=Math.min(Math.max(e.clientX-rect.left-boPaddle.w/2,0),cv.width-boPaddle.w);
  };
}
function boStep(cv){
  const ctx=cv.getContext('2d');
  ctx.fillStyle='#050510';ctx.fillRect(0,0,cv.width,cv.height);
  // ball
  boBall.x+=boBall.dx;boBall.y+=boBall.dy;
  if(boBall.x<=boBall.r||boBall.x>=cv.width-boBall.r) boBall.dx*=-1;
  if(boBall.y<=boBall.r) boBall.dy*=-1;
  if(boBall.y>cv.height){clearInterval(boInterval);showToast('Breakout tugadi! Score: '+boScore);return;}
  // paddle collision
  if(boBall.y+boBall.r>=boPaddle.y&&boBall.x>=boPaddle.x&&boBall.x<=boPaddle.x+boPaddle.w) boBall.dy=-Math.abs(boBall.dy);
  // bricks
  boBricks.forEach(b=>{
    if(!b.alive) return;
    if(boBall.x>=b.x&&boBall.x<=b.x+b.w&&boBall.y-boBall.r<=b.y+b.h&&boBall.y+boBall.r>=b.y){
      b.alive=false;boBall.dy*=-1;boScore++;
      document.getElementById('breakout-score').textContent='Score: '+boScore;
    }
  });
  if(boBricks.every(b=>!b.alive)){clearInterval(boInterval);showToast('Breakout: G\'alaba! Score: '+boScore);return;}
  // draw bricks
  boBricks.forEach(b=>{if(!b.alive) return;ctx.fillStyle=b.color;ctx.beginPath();ctx.roundRect(b.x,b.y,b.w,b.h,3);ctx.fill();});
  // draw paddle
  const pg=ctx.createLinearGradient(boPaddle.x,0,boPaddle.x+boPaddle.w,0);
  pg.addColorStop(0,'#4fc3f7');pg.addColorStop(1,'#a78bfa');
  ctx.fillStyle=pg;ctx.beginPath();ctx.roundRect(boPaddle.x,boPaddle.y,boPaddle.w,boPaddle.h,5);ctx.fill();
  // draw ball
  const bg=ctx.createRadialGradient(boBall.x,boBall.y,1,boBall.x,boBall.y,boBall.r);
  bg.addColorStop(0,'#fff');bg.addColorStop(1,'#4fc3f7');
  ctx.fillStyle=bg;ctx.beginPath();ctx.arc(boBall.x,boBall.y,boBall.r,0,Math.PI*2);ctx.fill();
}

// ============================================================
// LOCK SCREEN
// ============================================================
document.getElementById('lock-screen').addEventListener('click',function(){
  this.classList.remove('show');
});

// ============================================================
// INITIAL
// ============================================================
setTimeout(()=>showToast('Windows 12 Aether UI\'ga xush kelibsiz!'),800);
</script>
</body>
</html>
