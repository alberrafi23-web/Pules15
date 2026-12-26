<!DOCTYPE html>
<html lang="fr" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#07090d" />
  <link rel="manifest" href="./manifest.webmanifest" />
  <title>Pulse 15</title>
  <style>
    :root {
      --bg: #07090d;
      --surface: #11151e;
      --surface-2: #19202e;
      --border: rgba(255, 255, 255, 0.09);
      --text: #f5f7fb;
      --muted: #94a3b8;
      --accent: #00e5a0;
      --accent-2: #ff5722;
      --live: #ff2b55;
      --header-h: clamp(54px, 7.2dvh, 64px);
      --filter-h: clamp(36px, 4.8dvh, 44px);
      --nav-h: clamp(60px, 8.2dvh, 72px);
      --radius: 16px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    html, body {
      width: 100%;
      max-width: 100vw;
      height: 100%;
      overflow-x: hidden;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: clamp(14px, 3.6vw, 15.5px);
    }

    .app {
      width: 100%;
      max-width: 680px;
      margin: 0 auto;
      min-height: 100dvh;
      padding-bottom: var(--nav-h);
      position: relative;
    }

    .topbar {
      position: fixed;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 680px;
      height: var(--header-h);
      z-index: 40;
      display: grid;
      grid-template-columns: 82px 1fr auto;
      align-items: center;
      gap: 8px;
      padding: 0 clamp(12px, 3vw, 16px);
      background: linear-gradient(180deg, rgba(7, 9, 13, 0.92) 0%, rgba(7, 9, 13, 0) 100%);
      pointer-events: none;
    }
    .topbar > * { pointer-events: auto; }

    .brand-wrap { display: flex; flex-direction: column; line-height: 1.05; }
    .brand-mark {
      font-size: 13.5px;
      font-weight: 900;
      letter-spacing: 0.6px;
      color: var(--text);
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.7);
    }
    .brand-mark span { color: var(--accent); }
    .net-pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 9.5px;
      color: var(--muted);
      font-weight: 700;
      margin-top: 2px;
    }
    .net-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); }
    .net-dot.offline { background: #f59e0b; }

    .feed-tabs {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: clamp(12px, 3.4vw, 22px);
      overflow-x: auto;
      scrollbar-width: none;
    }
    .feed-tabs::-webkit-scrollbar { display: none; }

    .feed-tab {
      background: transparent;
      border: none;
      color: rgba(255, 255, 255, 0.65);
      font-size: clamp(13.5px, 3.7vw, 15.5px);
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
      padding: 6px 0;
      position: relative;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.8);
      transition: color 0.2s;
    }
    .feed-tab.active { color: #fff; }
    .feed-tab.active::after {
      content: "";
      position: absolute;
      left: 20%;
      right: 20%;
      bottom: -2px;
      height: 2.5px;
      background: #fff;
      border-radius: 999px;
      box-shadow: 0 0 8px rgba(255, 255, 255, 0.7);
    }

    .live-btn {
      background: linear-gradient(135deg, #ff2b55, #ff4b2b);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 6px 13px;
      font-size: 11.5px;
      font-weight: 800;
      letter-spacing: 0.5px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 4px 14px rgba(255, 43, 85, 0.4);
    }
    .live-dot { width: 6px; height: 6px; border-radius: 50%; background: #fff; animation: pulseDot 1.4s infinite; }
    @keyframes pulseDot { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.4; transform: scale(0.8); } }

    .filter-row {
      position: fixed;
      top: var(--header-h);
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 680px;
      height: var(--filter-h);
      z-index: 35;
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 0 clamp(12px, 3vw, 16px);
      pointer-events: none;
    }
    .filter-row .btn-sm { pointer-events: auto; }

    .fab-search {
      position: fixed;
      left: max(12px, calc(50% - 340px + 14px));
      bottom: calc(var(--nav-h) + 14px);
      z-index: 39;
      width: 42px;
      height: 42px;
      border-radius: 999px;
      background: rgba(17, 21, 30, 0.65);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #fff;
      display: grid;
      place-items: center;
      cursor: pointer;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
      transition: transform 0.2s, background 0.2s;
    }
    html[dir="rtl"] .fab-search {
      left: auto;
      right: max(12px, calc(50% - 340px + 14px));
    }
    .fab-search:active { transform: scale(0.92); }
    .fab-search.active { background: #fff; color: #07090d; border-color: #fff; }
    .fab-search::before { content: ""; width: 12px; height: 12px; border: 2px solid currentColor; border-radius: 999px; transform: translate(-1.5px, -1.5px); }
    .fab-search::after { content: ""; position: absolute; width: 6px; height: 2px; background: currentColor; border-radius: 999px; transform: translate(5.5px, 5.5px) rotate(45deg); }

    .search-drawer {
      display: none;
      gap: 8px;
      align-items: center;
      position: fixed;
      bottom: calc(var(--nav-h) + 64px);
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 24px);
      max-width: 656px;
      padding: 10px 12px;
      border-radius: 16px;
      background: rgba(17, 21, 30, 0.96);
      backdrop-filter: blur(18px);
      z-index: 42;
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.6);
    }
    .search-drawer.open { display: flex; }

    .toast {
      position: fixed;
      top: calc(var(--header-h) + 12px);
      left: 50%;
      transform: translateX(-50%);
      z-index: 95;
      width: calc(100% - 32px);
      max-width: 600px;
      padding: 11px 16px;
      border-radius: 14px;
      background: rgba(0, 229, 160, 0.95);
      color: #031f16;
      font-weight: 800;
      font-size: 13px;
      display: none;
      text-align: center;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
    }
    .toast.show { display: block; }

    .view { display: none; width: 100%; }
    .view.active { display: block; }
    .view:not(#view-accueil) { padding: calc(var(--header-h) + 14px) clamp(12px, 3.5vw, 18px) 24px; }

    .btn { background: var(--surface-2); color: var(--text); border: 1px solid var(--border); border-radius: 12px; padding: 9px 14px; font-size: 13.5px; font-weight: 600; cursor: pointer; transition: opacity 0.15s, transform 0.15s; }
    .btn:active { transform: scale(0.97); }
    .btn-primary { background: var(--accent-2); border-color: var(--accent-2); color: #fff; }
    .btn-accent { background: var(--accent); border-color: var(--accent); color: #041d15; font-weight: 800; }
    .btn-sm { padding: 6px 12px; font-size: 12px; border-radius: 999px; }

    .filter-row .btn-sm { background: rgba(11, 13, 18, 0.48); backdrop-filter: blur(8px); border: 1px solid rgba(255, 255, 255, 0.22); color: #fff; font-weight: 700; }
    .filter-row .btn-sm.active { background: #fff; color: #07090d; border-color: #fff; }

    #feedList {
      margin-top: 0;
      height: calc(100dvh - var(--nav-h));
      overflow-y: scroll;
      scroll-snap-type: y mandatory;
      overscroll-behavior-y: contain;
      scrollbar-width: none;
      background: #000;
    }
    #feedList::-webkit-scrollbar { display: none; }
    #feedList.clean-ui .pulse-bottom-overlay, #feedList.clean-ui .pulse-side-rail { opacity: 0 !important; pointer-events: none !important; transition: opacity 0.25s ease; }

    .pulse-card { position: relative; width: 100%; height: calc(100dvh - var(--nav-h)); min-height: calc(100dvh - var(--nav-h)); max-height: calc(100dvh - var(--nav-h)); scroll-snap-align: start; scroll-snap-stop: always; background: #090c12; overflow: hidden; flex-shrink: 0; display: flex; flex-direction: column; isolation: isolate; }
    .pulse-stage { position: relative; width: 100%; height: 100%; background: linear-gradient(160deg, #101622 0%, #07090d 100%); display: flex; align-items: center; justify-content: center; overflow: hidden; }
    .pulse-stage img, .pulse-stage video { width: 100%; height: 100%; object-fit: cover; display: block; }
    .pulse-stage.mode-contain img, .pulse-stage.mode-contain video { object-fit: contain; background: #05070a; }
    .pulse-placeholder { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 10px; padding: 32px; text-align: center; color: rgba(255, 255, 255, 0.85); }
    .pulse-placeholder-icon { width: 64px; height: 64px; border-radius: 20px; background: rgba(0, 229, 160, 0.14); border: 1px solid rgba(0, 229, 160, 0.35); display: grid; place-items: center; font-size: 28px; }
    .pulse-gradient { position: absolute; inset: 0; background: linear-gradient(180deg, rgba(0, 0, 0, 0.5) 0%, rgba(0, 0, 0, 0) 24%, rgba(0, 0, 0, 0.06) 62%, rgba(0, 0, 0, 0.86) 100%); pointer-events: none; z-index: 2; }
    .pulse-progress { position: absolute; left: 0; right: 0; bottom: 0; height: 2.5px; background: rgba(255, 255, 255, 0.16); z-index: 6; pointer-events: none; }
    .pulse-progress-bar { height: 100%; width: 0%; background: var(--accent); transition: width 0.15s linear; }

    .pulse-bottom-overlay { position: absolute; left: 66px; right: 70px; bottom: 20px; z-index: 4; display: flex; flex-direction: column; gap: 5px; transition: opacity 0.25s ease; }
    .pulse-author { font-size: clamp(15px, 4vw, 17px); font-weight: 800; color: #fff; text-shadow: 0 2px 10px rgba(0, 0, 0, 0.9); }
    .pulse-repost { font-size: 11px; color: var(--accent); font-weight: 700; }
    .pulse-text { font-size: clamp(13.5px, 3.6vw, 15px); line-height: 1.42; color: rgba(255, 255, 255, 0.95); overflow-wrap: anywhere; text-shadow: 0 2px 8px rgba(0, 0, 0, 0.9); }

    .pulse-side-rail { position: absolute; right: 10px; bottom: 20px; z-index: 5; width: 52px; display: flex; flex-direction: column; align-items: center; gap: 12px; transition: opacity 0.25s ease; }
    .rail-item { display: flex; flex-direction: column; align-items: center; gap: 3px; }
    .rail-btn { width: 44px; height: 44px; border-radius: 999px; background: transparent; border: none; color: #fff; display: grid; place-items: center; cursor: pointer; filter: drop-shadow(0 2px 6px rgba(0, 0, 0, 0.75)); transition: transform 0.15s, color 0.15s; }
    .rail-btn:active { transform: scale(0.86); }
    .rail-btn svg { width: 28px; height: 28px; }
    .rail-btn.liked { color: #ff2b55; }
    .rail-btn.saved { color: #ffd166; }
    .rail-count { font-size: 11.5px; font-weight: 700; color: #fff; text-shadow: 0 1px 6px rgba(0, 0, 0, 0.95); }

    .comments-box { position: absolute; left: 0; right: 0; bottom: 0; z-index: 12; background: rgba(17, 21, 30, 0.97); backdrop-filter: blur(18px); border-top: 1px solid var(--border); border-radius: 20px 20px 0 0; padding: 14px; display: none; flex-direction: column; gap: 10px; max-height: 55%; overflow-y: auto; }
    .comments-box.open { display: flex; }
    .comment-item { font-size: 13px; background: var(--surface-2); padding: 8px 11px; border-radius: 10px; overflow-wrap: anywhere; }
    .comment-form { display: flex; gap: 8px; }

    .input { width: 100%; min-width: 0; background: var(--surface-2); border: 1px solid var(--border); color: var(--text); border-radius: 12px; padding: 10px 13px; font-size: 14px; outline: none; }
    .input:focus { border-color: var(--accent); }

    .section-head { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 12px; }
    .section-sub { font-size: 12.5px; color: var(--muted); }

    #view-messages .messages-wrap { display: flex; flex-direction: column; height: calc(100dvh - var(--header-h) - var(--nav-h) - 56px); min-height: 380px; }
    .live-circles-bar { display: flex; gap: 16px; overflow-x: auto; scrollbar-width: none; padding: 4px 0 16px; margin-bottom: 6px; border-bottom: 1px solid rgba(255, 255, 255, 0.06); flex-shrink: 0; }
    .live-circles-bar::-webkit-scrollbar { display: none; }
    .live-circle-item { position: relative; display: flex; flex-direction: column; align-items: center; gap: 6px; background: transparent; border: none; color: var(--text); cursor: pointer; flex-shrink: 0; }
    .live-ring { position: relative; width: 68px; height: 68px; border-radius: 999px; padding: 3px; background: linear-gradient(135deg, #ff2b55, #ff9100); display: grid; place-items: center; }
    .live-ring-inner { width: 100%; height: 100%; border-radius: 999px; background: var(--surface-2); display: grid; place-items: center; font-weight: 800; font-size: 20px; overflow: hidden; border: 2.5px solid var(--bg); }
    .live-pill { position: absolute; bottom: -4px; left: 50%; transform: translateX(-50%); background: var(--live); color: #fff; font-size: 9px; font-weight: 900; padding: 2px 6px; border-radius: 6px; border: 2px solid var(--bg); letter-spacing: 0.4px; }
    .live-name { font-size: 12px; color: var(--text); font-weight: 500; max-width: 72px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

    .thread-list { flex: 1; overflow-y: auto; display: flex; flex-direction: column; overscroll-behavior-y: contain; }
    .thread-row { display: flex; align-items: center; gap: 13px; padding: 12px 4px; border-radius: 14px; cursor: pointer; transition: background 0.15s; }
    .thread-row:hover, .thread-row:active { background: rgba(255, 255, 255, 0.04); }
    .thread-avatar { width: 54px; height: 54px; border-radius: 999px; background: var(--surface-2); display: grid; place-items: center; font-size: 19px; font-weight: 800; flex-shrink: 0; }
    .thread-info { flex: 1; min-width: 0; }
    .thread-top { display: flex; align-items: center; justify-content: space-between; gap: 6px; }
    .thread-name { font-size: 15px; font-weight: 700; color: var(--text); }
    .thread-time { font-size: 11.5px; color: var(--muted); }
    .thread-preview { font-size: 13.5px; color: var(--muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; margin-top: 2px; }
    .thread-right { display: flex; flex-direction: column; align-items: flex-end; gap: 4px; }
    .thread-badge { min-width: 21px; height: 21px; padding: 0 6px; border-radius: 999px; background: var(--live); color: #fff; font-size: 11px; font-weight: 800; display: grid; place-items: center; }

    .chat-room-modal { position: fixed; inset: 0; z-index: 60; background: var(--bg); display: none; flex-direction: column; max-width: 680px; margin: 0 auto; }
    .chat-room-modal.open { display: flex; }
    .chat-room-head { height: var(--header-h); padding: 0 12px; display: flex; align-items: center; justify-content: space-between; gap: 10px; background: var(--surface); border-bottom: 1px solid var(--border); }
    .chat-room-peer { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .chat-room-calls { display: flex; align-items: center; gap: 8px; }
    .icon-btn { width: 38px; height: 38px; border-radius: 999px; background: var(--surface-2); border: 1px solid var(--border); color: var(--text); display: grid; place-items: center; font-size: 16px; cursor: pointer; }
    .chat-room-messages { flex: 1; overflow-y: auto; padding: 14px; display: flex; flex-direction: column; gap: 8px; }
    .msg-bubble { max-width: 82%; padding: 10px 13px; border-radius: 16px; font-size: 14px; line-height: 1.4; background: var(--surface-2); border: 1px solid var(--border); align-self: flex-start; overflow-wrap: anywhere; }
    .msg-bubble.mine { background: linear-gradient(135deg, #00c98d, #009c6d); color: #031f16; font-weight: 500; border-color: transparent; align-self: flex-end; }
    .msg-meta { font-size: 10px; opacity: 0.7; margin-top: 4px; text-align: right; }
    .chat-room-composer { padding: 10px 12px max(12px, env(safe-area-inset-bottom)); background: var(--surface); border-top: 1px solid var(--border); display: flex; gap: 8px; align-items: center; }

    .friends-wrap { display: flex; flex-direction: column; gap: 12px; }
    .suggestions-row { display: flex; gap: 8px; flex-wrap: wrap; }
    .suggestion-chip { background: var(--surface-2); border: 1px solid var(--border); color: var(--text); border-radius: 999px; padding: 7px 14px; font-size: 12.5px; font-weight: 600; cursor: pointer; }
    .friend-item { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 12px 2px; border-bottom: 1px solid rgba(255, 255, 255, 0.05); }
    .friend-item:last-child { border-bottom: none; }

    .profile-head-bar { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; }
    .profile-identity { display: flex; align-items: center; gap: 14px; }
    .avatar { width: 72px; height: 72px; border-radius: 999px; background: var(--surface-2); border: 2px solid var(--accent); display: grid; place-items: center; font-size: 28px; font-weight: 800; overflow: hidden; cursor: pointer; flex-shrink: 0; }
    .avatar img { width: 100%; height: 100%; object-fit: cover; }

    .profile-info-card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 12px 14px; margin-bottom: 14px; display: flex; flex-direction: column; gap: 8px; }
    .profile-info-top { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .profile-bio { font-size: 13px; color: rgba(255, 255, 255, 0.88); line-height: 1.4; }
    .profile-meta-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px 12px; font-size: 12.5px; }
    .profile-meta-item { color: var(--muted); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .profile-meta-item strong { color: var(--text); font-weight: 700; }

    .lang-pills { display: flex; gap: 6px; flex-wrap: wrap; }
    .lang-pill { background: var(--surface-2); border: 1px solid var(--border); color: var(--text); border-radius: 999px; padding: 5px 11px; font-size: 12px; font-weight: 700; cursor: pointer; }
    .lang-pill.active { background: var(--accent); color: #041d15; border-color: var(--accent); }

    .stats-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 16px; text-align: center; }
    .stat-num { font-size: 19px; font-weight: 800; }
    .stat-lbl { font-size: 11.5px; color: var(--muted); }

    .tabs-mini { display: grid; grid-template-columns: 1fr 1fr; border-bottom: 1px solid rgba(255, 255, 255, 0.08); margin-bottom: 10px; }
    .tab-mini { background: transparent; border: none; border-bottom: 2px solid transparent; color: var(--muted); padding: 10px 6px; font-size: 13.5px; font-weight: 700; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px; }
    .tab-mini.active { color: #fff; border-bottom-color: #fff; }

    .profile-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 3px; }
    .grid-tile { position: relative; aspect-ratio: 3 / 4; background: var(--surface-2); overflow: hidden; cursor: pointer; border-radius: 4px; }
    .grid-tile img, .grid-tile video { width: 100%; height: 100%; object-fit: cover; display: block; }
    .grid-tile-fallback { width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; padding: 8px; text-align: center; font-size: 11px; color: rgba(255, 255, 255, 0.8); background: linear-gradient(155deg, #161d2c 0%, #0b0e14 100%); }
    .grid-tile-views { position: absolute; left: 6px; bottom: 6px; display: inline-flex; align-items: center; gap: 3px; font-size: 11px; font-weight: 700; color: #fff; text-shadow: 0 1px 6px rgba(0, 0, 0, 0.95); }

    .sheet-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.65); backdrop-filter: blur(6px); display: none; align-items: flex-end; justify-content: center; z-index: 82; }
    .sheet-backdrop.open { display: flex; }
    .sheet { width: 100%; max-width: 680px; background: var(--surface); border-top: 1px solid var(--border); border-radius: 22px 22px 0 0; padding: 16px 16px max(22px, env(safe-area-inset-bottom)); display: flex; flex-direction: column; gap: 10px; max-height: 86dvh; overflow-y: auto; }
    .sheet-item { width: 100%; text-align: left; background: var(--surface-2); border: 1px solid var(--border); color: var(--text); padding: 13px 16px; border-radius: 14px; font-size: 14.5px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .sheet-item-left { display: flex; align-items: center; gap: 10px; }
    .sheet-item-meta { font-size: 12px; color: var(--muted); font-weight: 700; }
    .sheet-item.danger { color: #ff8fa3; border-color: rgba(255, 43, 85, 0.35); background: rgba(255, 43, 85, 0.12); }

    .share-sheet { background: #f2f3f5 !important; color: #11151e !important; border-radius: 22px 22px 0 0; padding: 12px 14px max(22px, env(safe-area-inset-bottom)); gap: 10px; }
    .share-handle { width: 38px; height: 4px; background: rgba(0, 0, 0, 0.16); border-radius: 999px; margin: 0 auto 2px; }
    .share-top-row { display: flex; gap: 12px; overflow-x: auto; scrollbar-width: none; padding: 4px 2px 6px; }
    .share-top-row::-webkit-scrollbar { display: none; }
    .share-avatar-btn { display: flex; flex-direction: column; align-items: center; gap: 6px; background: transparent; border: none; color: #11151e; font-size: 11px; font-weight: 600; min-width: 64px; cursor: pointer; }
    .share-circle { position: relative; width: 54px; height: 54px; border-radius: 999px; display: grid; place-items: center; font-size: 20px; font-weight: 800; background: #e2e6ed; color: #11151e; }
    .share-circle.repost { background: #ffd60a; color: #fff; }
    .share-circle.story { background: #181a20; color: #fff; }
    .share-online-dot { position: absolute; right: 2px; bottom: 2px; width: 13px; height: 13px; border-radius: 50%; background: #25d366; border: 2px solid #f2f3f5; }
    .share-card { background: #ffffff; border-radius: 16px; overflow: hidden; display: flex; flex-direction: column; }
    .share-card-row { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 13px 14px; background: transparent; border: none; border-bottom: 1px solid rgba(0, 0, 0, 0.06); color: #11151e; font-size: 14.5px; font-weight: 600; cursor: pointer; width: 100%; text-align: left; }
    .share-card-row:last-child { border-bottom: none; }
    .share-card-row.danger { color: #e11d48; }
    .share-external-icons { display: flex; align-items: center; gap: 8px; }
    .ext-icon { width: 34px; height: 34px; border-radius: 999px; border: none; color: #fff; font-size: 15px; font-weight: 800; display: grid; place-items: center; cursor: pointer; }
    .ext-wa { background: #25d366; }
    .ext-tg { background: #229ed9; }
    .ext-link { background: #2563eb; }
    .speed-pills { display: flex; background: #f2f3f5; padding: 3px; border-radius: 999px; gap: 2px; }
    .speed-pill { border: none; background: transparent; color: #4b5563; font-size: 12px; font-weight: 700; padding: 5px 9px; border-radius: 999px; cursor: pointer; }
    .speed-pill.active { background: #ffffff; color: #11151e; box-shadow: 0 1px 4px rgba(0, 0, 0, 0.12); }
    .toggle-switch { width: 44px; height: 24px; border-radius: 999px; background: #d1d5db; position: relative; transition: background 0.2s; flex-shrink: 0; }
    .toggle-switch::after { content: ""; position: absolute; top: 2px; left: 2px; width: 20px; height: 20px; border-radius: 50%; background: #fff; box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25); transition: transform 0.2s; }
    .toggle-switch.on { background: #00c98d; }
    .toggle-switch.on::after { transform: translateX(20px); }

    .hub-card { background: var(--surface-2); border: 1px solid var(--border); border-radius: 14px; padding: 14px; display: flex; flex-direction: column; gap: 8px; }
    .hub-kpi { font-size: 24px; font-weight: 900; color: var(--accent); }
    .qr-box { display: grid; grid-template-columns: repeat(7, 1fr); gap: 3px; width: 140px; height: 140px; margin: 4px auto; padding: 10px; border-radius: 14px; background: #fff; }
    .qr-cell { border-radius: 2px; background: #07090d; }
    .qr-cell.empty { background: transparent; }

    .bottom-nav { position: fixed; bottom: 0; left: 50%; transform: translateX(-50%); width: 100%; max-width: 680px; height: var(--nav-h); z-index: 40; background: rgba(7, 9, 13, 0.96); backdrop-filter: blur(18px); border-top: 1px solid rgba(255, 255, 255, 0.08); display: grid; grid-template-columns: repeat(5, 1fr); align-items: center; padding: 6px 8px max(6px, env(safe-area-inset-bottom)); }
    .nav-btn { position: relative; background: transparent; border: none; color: var(--muted); font-size: 11px; font-weight: 600; display: flex; flex-direction: column; align-items: center; gap: 3px; cursor: pointer; }
    .nav-btn.active { color: #fff; font-weight: 800; }
    .nav-icon { font-size: 19px; line-height: 1; }
    .nav-plus-btn { width: 48px; height: 36px; margin: 0 auto; border-radius: 12px; background: linear-gradient(135deg, var(--accent), #00b8d4); color: #031f16; border: none; font-size: 24px; font-weight: 900; display: grid; place-items: center; cursor: pointer; box-shadow: 0 4px 16px rgba(0, 229, 160, 0.35); }
    .nav-badge { position: absolute; top: -4px; right: 18%; min-width: 17px; height: 17px; padding: 0 4px; border-radius: 999px; background: var(--live); color: #fff; font-size: 10px; font-weight: 800; display: none; align-items: center; justify-content: center; }
    .nav-badge.show { display: inline-flex; }

    .camera-studio { position: fixed; inset: 0; z-index: 75; background: #000; display: none; flex-direction: column; }
    .camera-studio.open { display: flex; }
    .cam-video-wrap { position: relative; flex: 1; overflow: hidden; background: #000; }
    .cam-video-wrap video, .cam-video-wrap canvas { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
    .cam-top-bar { position: absolute; top: max(14px, env(safe-area-inset-top)); left: 14px; right: 14px; z-index: 5; display: flex; align-items: center; justify-content: space-between; }
    .cam-close { width: 40px; height: 40px; border-radius: 999px; background: rgba(0, 0, 0, 0.45); backdrop-filter: blur(8px); border: 1px solid rgba(255, 255, 255, 0.2); color: #fff; font-size: 20px; display: grid; place-items: center; cursor: pointer; }
    .cam-sound-pill { background: rgba(0, 0, 0, 0.55); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.25); color: #fff; border-radius: 999px; padding: 8px 16px; font-size: 13px; font-weight: 700; cursor: pointer; }
    .cam-side-tools { position: absolute; right: 12px; top: 76px; z-index: 5; display: flex; flex-direction: column; gap: 14px; }
    .cam-tool-wrap { display: flex; flex-direction: column; align-items: center; gap: 3px; }
    .cam-tool-btn { width: 42px; height: 42px; border-radius: 999px; background: rgba(0, 0, 0, 0.42); backdrop-filter: blur(8px); border: 1px solid rgba(255, 255, 255, 0.18); color: #fff; font-size: 18px; display: grid; place-items: center; cursor: pointer; }
    .cam-tool-lbl { font-size: 10px; font-weight: 700; color: #fff; text-shadow: 0 1px 4px rgba(0,0,0,0.9); }
    .cam-rec-timer { position: absolute; top: 66px; left: 50%; transform: translateX(-50%); z-index: 6; background: rgba(255, 43, 85, 0.9); color: #fff; padding: 4px 12px; border-radius: 999px; font-size: 12px; font-weight: 800; display: none; }
    .cam-rec-timer.show { display: block; }
    .cam-bottom-controls { position: relative; z-index: 6; padding: 12px 16px max(18px, env(safe-area-inset-bottom)); background: linear-gradient(180deg, rgba(0, 0, 0, 0) 0%, rgba(0, 0, 0, 0.85) 35%, #000 100%); display: flex; flex-direction: column; gap: 12px; align-items: center; }
    .cam-modes-row { display: flex; gap: 14px; font-size: 12.5px; font-weight: 700; color: rgba(255, 255, 255, 0.6); }
    .cam-mode { background: transparent; border: none; color: inherit; font: inherit; cursor: pointer; padding: 4px 11px; border-radius: 999px; }
    .cam-mode.active { background: #fff; color: #07090d; }
    .cam-shutter-row { width: 100%; display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; gap: 12px; }
    .cam-gallery-btn { justify-self: start; width: 48px; height: 48px; border-radius: 12px; background: var(--surface-2); border: 2px solid rgba(255, 255, 255, 0.7); color: #fff; font-size: 20px; display: grid; place-items: center; cursor: pointer; overflow: hidden; padding: 0; }
    .cam-gallery-btn img { width: 100%; height: 100%; object-fit: cover; }
    .cam-shutter { width: 74px; height: 74px; border-radius: 999px; border: 4px solid #fff; background: rgba(255, 255, 255, 0.2); display: grid; place-items: center; cursor: pointer; transition: transform 0.15s; }
    .cam-shutter-inner { width: 58px; height: 58px; border-radius: 999px; background: #fff; transition: all 0.2s; }
    .cam-shutter.recording { border-color: var(--live); transform: scale(1.08); }
    .cam-shutter.recording .cam-shutter-inner { width: 28px; height: 28px; border-radius: 8px; background: var(--live); }
    .cam-filters-mini { justify-self: end; display: flex; gap: 8px; align-items: center; }
    .cam-filter-dot { width: 42px; height: 42px; border-radius: 999px; background: rgba(255, 255, 255, 0.16); border: 2px solid rgba(255, 255, 255, 0.25); font-size: 19px; display: grid; place-items: center; cursor: pointer; }
    .cam-filter-dot.active { border-color: var(--accent); background: rgba(0, 229, 160, 0.25); transform: scale(1.08); }

    .call-screen { position: fixed; inset: 0; z-index: 85; background: radial-gradient(circle at top, #1b2438 0%, #07090d 70%); display: none; flex-direction: column; align-items: center; justify-content: space-between; padding: 60px 24px max(40px, env(safe-area-inset-bottom)); }
    .call-screen.open { display: flex; }
    .call-peer-avatar { width: 112px; height: 112px; border-radius: 999px; background: var(--surface-2); border: 3px solid var(--accent); display: grid; place-items: center; font-size: 44px; font-weight: 800; margin-bottom: 16px; }
    .call-video-full { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; z-index: 0; display: none; }
    .call-ui-layer { position: relative; z-index: 2; display: flex; flex-direction: column; align-items: center; text-align: center; }
    .call-controls-bottom { position: relative; z-index: 2; display: flex; gap: 24px; align-items: center; }
    .call-hangup-btn { width: 68px; height: 68px; border-radius: 999px; background: #ff2b55; border: none; color: #fff; font-size: 28px; display: grid; place-items: center; cursor: pointer; box-shadow: 0 8px 26px rgba(255, 43, 85, 0.5); }

    .modal-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.75); backdrop-filter: blur(10px); display: none; align-items: center; justify-content: center; padding: 14px; z-index: 80; }
    .modal-backdrop.open { display: flex; }
    .modal { width: 100%; max-width: 520px; max-height: 90dvh; overflow-y: auto; background: var(--surface); border: 1px solid var(--border); border-radius: 20px; padding: 16px; display: flex; flex-direction: column; gap: 12px; }
    .preview-box { width: 100%; border-radius: 12px; overflow: hidden; border: 1px solid var(--border); background: #05070a; display: none; }
    .preview-box.show { display: block; }
    .preview-box img, .preview-box video { width: 100%; max-height: 280px; object-fit: contain; display: block; }
  </style>
</head>
<body>
  <div class="app">
    <header class="topbar" id="topbar">
      <div class="brand-wrap">
        <div class="brand-mark">PULSE<span>15</span></div>
        <div class="net-pill"><span class="net-dot" id="netDot"></span><span id="netLabel">Sync</span></div>
      </div>
      <nav class="feed-tabs" aria-label="Flux">
        <button class="feed-tab active" data-tab="pour-toi" data-i18n="tabForYou" type="button">Pour toi</button>
        <button class="feed-tab" data-tab="suivis" data-i18n="tabFollowing" type="button">Suivis</button>
        <button class="feed-tab" data-tab="communaute" data-i18n="tabCommunity" type="button">Communauté</button>
      </nav>
      <button class="live-btn" id="btnOpenLive" type="button"><span class="live-dot"></span>LIVE</button>
    </header>

    <div class="toast" id="toast"></div>

    <section class="view active" id="view-accueil">
      <div class="filter-row" id="filterRow">
        <button class="btn btn-sm active" data-filter="all" data-i18n="filterAll" type="button">Tout</button>
        <button class="btn btn-sm" data-filter="video" data-i18n="filterVideos" type="button">Vidéos</button>
        <button class="btn btn-sm" data-filter="photo" data-i18n="filterPhotos" type="button">Photos</button>
      </div>
      <div id="feedList"></div>
      <button class="fab-search" id="btnToggleSearch" type="button" aria-label="Rechercher"></button>
      <div class="search-drawer" id="searchDrawer">
        <input class="input" id="searchInput" type="search" placeholder="Rechercher une vidéo, texte ou @pseudo..." />
        <button class="btn btn-sm" id="btnCloseSearch" type="button">✕</button>
      </div>
    </section>

    <section class="view" id="view-amis">
      <div class="section-head">
        <h2 data-i18n="navFriends">Amis</h2>
        <button class="btn btn-sm" id="btnCopyInvite" data-i18n="copyLink" type="button">Copier lien</button>
      </div>
      <div class="friends-wrap">
        <div style="display:flex;gap:8px;">
          <input class="input" id="friendHandleInput" type="text" placeholder="Chercher @pseudo..." />
          <button class="btn btn-accent" id="btnAddFriend" data-i18n="add" type="button">Ajouter</button>
        </div>
        <div class="suggestions-row" id="friendSuggestions"></div>
        <div id="friendsList"></div>
      </div>
    </section>

    <section class="view" id="view-messages">
      <div class="section-head">
        <h2 data-i18n="navMessages">Messages</h2>
        <button class="btn btn-sm" id="btnRefreshMsgs" type="button">↻</button>
      </div>
      <div class="messages-wrap">
        <div class="live-circles-bar" id="liveCirclesBar"></div>
        <div class="thread-list" id="threadsList"></div>
      </div>
    </section>

    <section class="view" id="view-moi">
      <div class="profile-head-bar">
        <div class="profile-identity">
          <div class="avatar" id="avatarBox" title="Photo">B</div>
          <div>
            <h2 id="profileName">Badre</h2>
            <div class="section-sub" id="profileHandle">@razine</div>
          </div>
        </div>
        <button class="icon-btn" id="btnOpenProfileMenu" type="button" aria-label="Menu">☰</button>
      </div>
      <input id="avatarGalleryInput" type="file" accept="image/*" hidden />

      <div class="profile-info-card">
        <div class="profile-info-top">
          <strong style="font-size:13px;" data-i18n="profileInfoTitle">Informations du profil</strong>
          <button class="btn btn-sm" id="btnQuickEditBio" data-i18n="edit" type="button">Modifier</button>
        </div>
        <div class="profile-bio" id="profileBio">Créateur sur Pulse 15 · Partage de moments &amp; échanges.</div>
        <div class="profile-meta-grid">
          <div class="profile-meta-item"><span data-i18n="labelAge">Âge</span> : <strong id="profileAge">35 ans</strong></div>
          <div class="profile-meta-item"><span data-i18n="labelLangs">Langues</span> : <strong id="profileLangs">FR, AR</strong></div>
          <div class="profile-meta-item"><span data-i18n="labelCity">Ville</span> : <strong id="profileCity">Île-de-France</strong></div>
          <div class="profile-meta-item"><span data-i18n="labelPhone">Tél</span> : <strong id="profilePhone">—</strong></div>
          <div class="profile-meta-item" style="grid-column:1/-1;"><span data-i18n="labelEmail">E-mail</span> : <strong id="profileEmail">—</strong></div>
        </div>
        <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap;padding-top:4px;border-top:1px solid var(--border);">
          <span class="section-sub" data-i18n="appLanguage">Langue de l'application</span>
          <div class="lang-pills" id="profileLangPills">
            <button class="lang-pill active" data-lang="fr" type="button">FR</button>
            <button class="lang-pill" data-lang="ar" type="button">AR</button>
            <button class="lang-pill" data-lang="en" type="button">EN</button>
            <button class="lang-pill" data-lang="it" type="button">IT</button>
          </div>
        </div>
      </div>

      <div class="stats-row">
        <div><div class="stat-num" id="statAmis">1</div><div class="stat-lbl" data-i18n="navFriends">Amis</div></div>
        <div><div class="stat-num" id="statViews">0</div><div class="stat-lbl" data-i18n="statViews">Vues</div></div>
        <div><div class="stat-num" id="statInteractions">0</div><div class="stat-lbl" data-i18n="statInteractions">Interactions</div></div>
      </div>

      <div class="tabs-mini">
        <button class="tab-mini active" id="tabMyPulses" type="button"><span data-i18n="myPulses">Mes Pulses</span></button>
        <button class="tab-mini" id="tabSavedPulses" type="button"><span data-i18n="savedPulses">Enregistrés</span></button>
      </div>
      <div class="profile-grid" id="profileSubList"></div>
    </section>
  </div>

  <!-- Menu Sheet -->
  <div class="sheet-backdrop" id="profileMenuSheet">
    <div class="sheet">
      <div class="section-head" style="margin-bottom:2px;">
        <strong data-i18n="pulseSpace">Espace Pulse</strong>
        <button class="btn btn-sm" id="btnCloseProfileMenu" type="button">✕</button>
      </div>
      <div class="lang-pills" id="menuLangPills" style="justify-content:center;padding-bottom:2px;">
        <button class="lang-pill active" data-lang="fr" type="button">FR</button>
        <button class="lang-pill" data-lang="ar" type="button">العربية</button>
        <button class="lang-pill" data-lang="en" type="button">EN</button>
        <button class="lang-pill" data-lang="it" type="button">IT</button>
      </div>
      <button class="sheet-item" data-hub="vault" type="button"><span class="sheet-item-left">🪙 <span data-i18n="menuVault">Coffre Pulse</span></span><span class="sheet-item-meta" id="menuVaultMeta">0 P</span></button>
      <button class="sheet-item" data-hub="activity" type="button"><span class="sheet-item-left">⚡ <span data-i18n="menuActivity">Impulsion activité</span></span><span class="sheet-item-meta" id="menuActivityMeta">0</span></button>
      <button class="sheet-item" data-hub="offline" type="button"><span class="sheet-item-left">📥 <span data-i18n="menuOffline">Bibliothèque hors ligne</span></span><span class="sheet-item-meta" id="menuOfflineMeta">0</span></button>
      <button class="sheet-item" data-hub="qr" type="button"><span class="sheet-item-left">▦ <span data-i18n="menuQr">Carte QR rapide</span></span><span class="sheet-item-meta">›</span></button>
      <button class="sheet-item" data-hub="studio" type="button"><span class="sheet-item-left">🎛 <span data-i18n="menuStudio">Atelier créateur</span></span><span class="sheet-item-meta">›</span></button>
      <button class="sheet-item" id="btnEditProfile" type="button"><span class="sheet-item-left">🛡 <span data-i18n="menuPrivacy">Compte &amp; confidentialité</span></span><span class="sheet-item-meta">›</span></button>
      <button class="sheet-item danger" id="btnResetCache" type="button"><span class="sheet-item-left">↺ <span data-i18n="menuReset">Vider le cache local</span></span><span class="sheet-item-meta">Local</span></button>
    </div>
  </div>

  <!-- Sub-panel Sheet -->
  <div class="sheet-backdrop" id="hubPanelSheet">
    <div class="sheet">
      <div class="section-head" style="margin-bottom:2px;">
        <strong id="hubPanelTitle">Section</strong>
        <button class="btn btn-sm" id="btnCloseHubPanel" type="button">✕</button>
      </div>
      <div id="hubPanelBody"></div>
    </div>
  </div>

  <!-- Video Options & Share Sheet -->
  <div class="sheet-backdrop" id="videoOptionsSheet">
    <div class="sheet share-sheet">
      <div class="share-handle"></div>
      <div style="display:flex;align-items:center;justify-content:space-between;padding:0 4px;">
        <strong id="videoSheetTitle" style="font-size:14px;">@pulse15</strong>
        <button class="btn btn-sm" id="btnCloseVideoSheet" type="button" style="background:#e2e6ed;color:#11151e;border:none;">✕</button>
      </div>
      <div class="share-top-row" id="videoShareFriends"></div>
      <div class="share-card">
        <div class="share-card-row" style="cursor:default;">
          <span data-i18n="shareWith">↪ Partager avec</span>
          <div class="share-external-icons">
            <button class="ext-icon ext-wa" id="btnShareWhatsApp" type="button">W</button>
            <button class="ext-icon ext-tg" id="btnShareTelegram" type="button">✈</button>
            <button class="ext-icon ext-link" id="btnVideoCopyLink" type="button">🔗</button>
          </div>
        </div>
      </div>
      <div class="share-card">
        <button class="share-card-row" id="btnVideoNotInterested" type="button"><span data-i18n="notInterested">💔 Pas intéressé(e)</span></button>
        <button class="share-card-row" id="btnVideoSaveToggle" type="button"><span>🔖 Save / Remove</span></button>
        <button class="share-card-row" id="btnVideoReport" type="button"><span data-i18n="report">⚠ Signaler</span></button>
        <button class="share-card-row danger" id="btnVideoBlock" type="button"><span data-i18n="block">⛔ Bloquer ce compte</span></button>
        <button class="share-card-row danger" id="btnVideoDelete" type="button"><span data-i18n="deletePulse">🗑 Supprimer ce Pulse</span></button>
      </div>
      <div class="share-card">
        <div class="share-card-row" style="cursor:default;">
          <span data-i18n="speed">⏱ Vitesse</span>
          <div class="speed-pills" id="speedPills">
            <button class="speed-pill" data-speed="0.5" type="button">0.5x</button>
            <button class="speed-pill active" data-speed="1" type="button">1.0x</button>
            <button class="speed-pill" data-speed="1.5" type="button">1.5x</button>
            <button class="speed-pill" data-speed="2" type="button">2.0x</button>
          </div>
        </div>
        <button class="share-card-row" id="btnToggleCleanUI" type="button"><span data-i18n="cleanUI">⛶ Alléger l'affichage</span><span class="toggle-switch" id="cleanUIToggle"></span></button>
        <button class="share-card-row" id="btnToggleAutoScroll" type="button"><span data-i18n="autoScroll">⬆ Défilement automatique</span><span class="toggle-switch" id="autoScrollToggle"></span></button>
      </div>
    </div>
  </div>

  <div class="chat-room-modal" id="chatRoomModal">
    <div class="chat-room-head">
      <div class="chat-room-peer">
        <button class="icon-btn" id="btnBackToInbox" type="button">←</button>
        <div><strong id="chatPeerName" style="font-size:15px;">@ahmed</strong><div class="section-sub" style="font-size:11px;" data-i18n="online">En ligne</div></div>
      </div>
      <div class="chat-room-calls">
        <button class="icon-btn" id="btnAudioCall" type="button">📞</button>
        <button class="icon-btn" id="btnVideoCall" type="button">🎥</button>
      </div>
    </div>
    <div class="chat-room-messages" id="chatRoomMessages"></div>
    <div class="chat-room-composer">
      <input class="input" id="messageInput" type="text" placeholder="Écrire un message..." />
      <button class="btn btn-accent" id="btnSendMessage" data-i18n="send" type="button">Envoyer</button>
    </div>
  </div>

  <div class="call-screen" id="callScreen">
    <video class="call-video-full" id="callVideoPreview" autoplay playsinline muted></video>
    <div class="call-ui-layer">
      <div class="call-peer-avatar" id="callPeerAvatar">A</div>
      <h2 id="callPeerName">@ahmed</h2>
      <p class="section-sub" id="callStatus" style="margin-top:6px;color:#fff;">Appel...</p>
    </div>
    <div class="call-controls-bottom">
      <button class="icon-btn" id="btnToggleMute" type="button" style="width:56px;height:56px;font-size:22px;">🎙</button>
      <button class="call-hangup-btn" id="btnHangup" type="button">📵</button>
    </div>
  </div>

  <div class="camera-studio" id="cameraStudio">
    <div class="cam-video-wrap">
      <video id="camVideo" autoplay playsinline muted></video>
      <canvas id="camOverlayCanvas"></canvas>
      <div class="cam-top-bar">
        <button class="cam-close" id="btnCloseCam" type="button">✕</button>
        <button class="cam-sound-pill" id="btnPickSound" type="button">♪ Son</button>
        <div style="width:40px;"></div>
      </div>
      <div class="cam-rec-timer" id="camRecTimer">00:00</div>
      <div class="cam-side-tools">
        <div class="cam-tool-wrap"><button class="cam-tool-btn" id="btnFlipCam" type="button">🔄</button><span class="cam-tool-lbl">Flip</span></div>
        <div class="cam-tool-wrap"><button class="cam-tool-btn" id="btnToggleTimer" type="button">⏱</button><span class="cam-tool-lbl" id="camTimerLbl">Timer</span></div>
        <div class="cam-tool-wrap"><button class="cam-tool-btn" id="btnToggleLight" type="button">⚡</button><span class="cam-tool-lbl">Light</span></div>
        <div class="cam-tool-wrap"><button class="cam-tool-btn" id="btnToggleTextPost" type="button">Aa</button><span class="cam-tool-lbl">Text</span></div>
      </div>
      <input id="camAudioInput" type="file" accept="audio/*" hidden />
      <audio id="camAudioPreview" loop></audio>
    </div>
    <div class="cam-bottom-controls">
      <div class="cam-modes-row">
        <button class="cam-mode" data-mode="15" type="button">15s</button>
        <button class="cam-mode" data-mode="60" type="button">60s</button>
        <button class="cam-mode active" data-mode="photo" type="button">PHOTO</button>
        <button class="cam-mode" data-mode="text" type="button">TEXTE</button>
      </div>
      <div class="cam-shutter-row">
        <button class="cam-gallery-btn" id="btnCamGallery" type="button">🖼</button>
        <button class="cam-shutter" id="btnCamShutter" type="button"><div class="cam-shutter-inner"></div></button>
        <div class="cam-filters-mini">
          <button class="cam-filter-dot active" data-ar="none" type="button">◯</button>
          <button class="cam-filter-dot" data-ar="cat" type="button">🐱</button>
          <button class="cam-filter-dot" data-ar="dog" type="button">🐶</button>
        </div>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="composerModal">
    <div class="modal">
      <div class="section-head" style="margin-bottom:0;"><h3 data-i18n="publish">Publier</h3><button class="btn btn-sm" id="btnCloseComposer" type="button">✕</button></div>
      <textarea class="input" id="pulseText" rows="3" maxlength="500" placeholder="Ajouter une légende..."></textarea>
      <div class="preview-box" id="previewBox"><img id="previewImg" alt="Aperçu" /><video id="previewVideo" controls playsinline style="display:none;"></video></div>
      <input id="pulseImageFile" type="file" accept="image/*,video/*" hidden />
      <div style="display:flex;gap:8px;justify-content:flex-end;">
        <button class="btn" id="btnPickGalleryAlt" data-i18n="gallery" type="button">Galerie</button>
        <button class="btn btn-accent" id="btnPublishPulse" data-i18n="publish" type="button">Publier</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="editProfileModal">
    <div class="modal">
      <h3 data-i18n="editProfileTitle">Modifier le profil</h3>
      <input class="input" id="editNameInput" type="text" placeholder="Nom complet" />
      <input class="input" id="editHandleInput" type="text" placeholder="@pseudo" />
      <input class="input" id="editBioInput" type="text" placeholder="Bio" />
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
        <input class="input" id="editAgeInput" type="text" placeholder="Âge (ex: 35 ans)" />
        <input class="input" id="editLangsInput" type="text" placeholder="Langues (ex: FR, AR)" />
      </div>
      <input class="input" id="editCityInput" type="text" placeholder="Ville" />
      <input class="input" id="editPhoneInput" type="tel" placeholder="Téléphone" />
      <input class="input" id="editEmailInput" type="email" placeholder="E-mail" />
      <div style="display:flex;gap:8px;justify-content:flex-end;">
        <button class="btn" id="btnCloseEditProfile" data-i18n="cancel" type="button">Annuler</button>
        <button class="btn btn-accent" id="btnSaveEditProfile" data-i18n="save" type="button">Enregistrer</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="liveModal">
    <div class="modal">
      <div class="section-head" style="margin-bottom:0;"><h3 id="liveModalTitle">Studio LIVE</h3><button class="btn btn-sm" id="btnCloseLive" data-i18n="close" type="button">Fermer</button></div>
      <video id="liveVideo" autoplay playsinline muted style="width:100%;max-height:50dvh;border-radius:14px;background:#000;object-fit:cover;"></video>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-accent" id="btnStartLiveCam" data-i18n="enableCam" type="button">Activer caméra</button>
        <button class="btn btn-primary" id="btnAnnounceLive" data-i18n="goLive" type="button">Lancer LIVE</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="onboardingModal">
    <div class="modal">
      <h3 data-i18n="welcomeTitle">Bienvenue sur Pulse 15</h3>
      <p class="section-sub" data-i18n="welcomeSub">Choisissez votre langue et renseignez votre nom et @pseudo.</p>
      <div class="lang-pills" id="onboardLangPills">
        <button class="lang-pill active" data-lang="fr" type="button">Français</button>
        <button class="lang-pill" data-lang="ar" type="button">العربية</button>
        <button class="lang-pill" data-lang="en" type="button">English</button>
        <button class="lang-pill" data-lang="it" type="button">Italiano</button>
      </div>
      <input class="input" id="onboardName" type="text" placeholder="Nom (ex: Badre)" />
      <input class="input" id="onboardHandle" type="text" placeholder="Pseudo (ex: @razine)" />
      <button class="btn btn-accent" id="btnSaveOnboard" data-i18n="startNow" type="button">Commencer</button>
    </div>
  </div>

  <nav class="bottom-nav">
    <button class="nav-btn active" data-view="view-accueil" type="button"><span class="nav-icon">⌂</span><span data-i18n="navHome">Accueil</span></button>
    <button class="nav-btn" data-view="view-amis" type="button"><span class="nav-icon">👥</span><span data-i18n="navFriends">Amis</span></button>
    <button class="nav-plus-btn" id="btnOpenCamera" type="button" aria-label="Créer">+</button>
    <button class="nav-btn" data-view="view-messages" type="button"><span class="nav-badge" id="msgBadge">0</span><span class="nav-icon">💬</span><span data-i18n="navMessages">Messages</span></button>
    <button class="nav-btn" data-view="view-moi" type="button"><span class="nav-icon">👤</span><span data-i18n="navMe">Moi</span></button>
  </nav>

  <script>
    const STORAGE_KEY = 'pulse15_state_v23';
    const MAX_VIDEO_SECONDS = 180;

    const I18N = {
      fr: {
        dir: 'ltr', tabForYou: 'Pour toi', tabFollowing: 'Suivis', tabCommunity: 'Communauté',
        filterAll: 'Tout', filterVideos: 'Vidéos', filterPhotos: 'Photos',
        navHome: 'Accueil', navFriends: 'Amis', navMessages: 'Messages', navMe: 'Moi',
        copyLink: 'Copier lien', add: 'Ajouter', online: 'En ligne', send: 'Envoyer',
        profileInfoTitle: 'Informations du profil', edit: 'Modifier',
        labelAge: 'Âge', labelLangs: 'Langues', labelCity: 'Ville', labelPhone: 'Tél', labelEmail: 'E-mail',
        appLanguage: "Langue de l'application", statViews: 'Vues', statInteractions: 'Interactions',
        myPulses: 'Mes Pulses', savedPulses: 'Enregistrés', pulseSpace: 'Espace Pulse',
        menuVault: 'Coffre Pulse', menuActivity: 'Impulsion activité', menuOffline: 'Bibliothèque hors ligne',
        menuQr: 'Carte QR rapide', menuStudio: 'Atelier créateur', menuPrivacy: 'Compte & confidentialité',
        menuReset: 'Vider le cache local', shareWith: '↪ Partager avec', notInterested: '💔 Pas intéressé(e)',
        report: '⚠ Signaler', block: '⛔ Bloquer ce compte', deletePulse: '🗑 Supprimer ce Pulse',
        speed: '⏱ Vitesse', cleanUI: "⛶ Alléger l'affichage", autoScroll: '⬆ Défilement automatique',
        publish: 'Publier', gallery: 'Galerie', editProfileTitle: 'Modifier le profil',
        cancel: 'Annuler', save: 'Enregistrer', close: 'Fermer', enableCam: 'Activer caméra', goLive: 'Lancer LIVE',
        welcomeTitle: 'Bienvenue sur Pulse 15', welcomeSub: 'Choisissez votre langue et renseignez votre nom et @pseudo.',
        startNow: 'Commencer', searchPh: 'Rechercher une vidéo, texte ou @pseudo...', msgPh: 'Écrire un message...',
        needNameHandle: 'Veuillez saisir votre nom et votre @pseudo.', savedToast: 'Profil enregistré.', cacheCleared: 'Cache vidé.',
        onlineLbl: 'Sync', offlineLbl: 'Hors ligne', syncWarn: 'Synchronisation indisponible (mode local actif).'
      },
      ar: {
        dir: 'rtl', tabForYou: 'لك', tabFollowing: 'المتابَعون', tabCommunity: 'المجتمع',
        filterAll: 'الكل', filterVideos: 'فيديوهات', filterPhotos: 'صور',
        navHome: 'الرئيسية', navFriends: 'الأصدقاء', navMessages: 'الرسائل', navMe: 'حسابي',
        copyLink: 'نسخ الرابط', add: 'إضافة', online: 'متصل', send: 'إرسال',
        profileInfoTitle: 'معلومات الملف الشخصي', edit: 'تعديل',
        labelAge: 'العمر', labelLangs: 'اللغات', labelCity: 'المدينة', labelPhone: 'الهاتف', labelEmail: 'البريد',
        appLanguage: 'لغة التطبيق', statViews: 'المشاهدات', statInteractions: 'التفاعلات',
        myPulses: 'منشوراتي', savedPulses: 'المحفوظات', pulseSpace: 'فضاء Pulse',
        menuVault: 'خزنة Pulse', menuActivity: 'نبض النشاط', menuOffline: 'مكتبة الأوفلاين',
        menuQr: 'بطاقة QR السريعة', menuStudio: 'مختبر الصانع', menuPrivacy: 'الحساب والخصوصية',
        menuReset: 'تفريغ الكاش المحلي', shareWith: '↪ مشاركة مع', notInterested: '💔 غير مهتم',
        report: '⚠ إبلاغ', block: '⛔ حظر الحساب', deletePulse: '🗑 حذف المنشور',
        speed: '⏱ السرعة', cleanUI: '⛶ تخفيف الواجهة', autoScroll: '⬆ تمرير تلقائي',
        publish: 'نشر', gallery: 'المعرض', editProfileTitle: 'تعديل الملف الشخصي',
        cancel: 'إلغاء', save: 'حفظ', close: 'إغلاق', enableCam: 'تشغيل الكاميرا', goLive: 'بدء البث',
        welcomeTitle: 'مرحباً بك في Pulse 15', welcomeSub: 'اختر لغتك وأدخل الاسم والمعرّف @pseudo.',
        startNow: 'ابدأ الآن', searchPh: 'ابحث عن فيديو أو نص أو @معرّف...', msgPh: 'اكتب رسالة...',
        needNameHandle: 'يرجى إدخال الاسم والمعرّف.', savedToast: 'تم حفظ الملف.', cacheCleared: 'تم تفريغ الكاش.',
        onlineLbl: 'متصل', offlineLbl: 'أوفلاين', syncWarn: 'تعذرت المزامنة السحابية (تم الحفظ محلياً).'
      },
      en: {
        dir: 'ltr', tabForYou: 'For You', tabFollowing: 'Following', tabCommunity: 'Community',
        filterAll: 'All', filterVideos: 'Videos', filterPhotos: 'Photos',
        navHome: 'Home', navFriends: 'Friends', navMessages: 'Messages', navMe: 'Profile',
        copyLink: 'Copy link', add: 'Add', online: 'Online', send: 'Send',
        profileInfoTitle: 'Profile details', edit: 'Edit',
        labelAge: 'Age', labelLangs: 'Languages', labelCity: 'City', labelPhone: 'Phone', labelEmail: 'Email',
        appLanguage: 'App language', statViews: 'Views', statInteractions: 'Interactions',
        myPulses: 'My Pulses', savedPulses: 'Saved', pulseSpace: 'Pulse Space',
        menuVault: 'Pulse Vault', menuActivity: 'Activity Pulse', menuOffline: 'Offline Library',
        menuQr: 'Quick QR Card', menuStudio: 'Creator Studio', menuPrivacy: 'Account & Privacy',
        menuReset: 'Clear local cache', shareWith: '↪ Share with', notInterested: '💔 Not interested',
        report: '⚠ Report', block: '⛔ Block account', deletePulse: '🗑 Delete Pulse',
        speed: '⏱ Speed', cleanUI: '⛶ Clean view', autoScroll: '⬆ Auto-scroll',
        publish: 'Publish', gallery: 'Gallery', editProfileTitle: 'Edit profile',
        cancel: 'Cancel', save: 'Save', close: 'Close', enableCam: 'Enable camera', goLive: 'Go LIVE',
        welcomeTitle: 'Welcome to Pulse 15', welcomeSub: 'Choose your language and enter your name and @handle.',
        startNow: 'Get started', searchPh: 'Search video, text or @handle...', msgPh: 'Write a message...',
        needNameHandle: 'Please enter your name and @handle.', savedToast: 'Profile saved.', cacheCleared: 'Cache cleared.',
        onlineLbl: 'Sync', offlineLbl: 'Offline', syncWarn: 'Cloud sync unavailable (saved locally).'
      },
      it: {
        dir: 'ltr', tabForYou: 'Per te', tabFollowing: 'Seguiti', tabCommunity: 'Community',
        filterAll: 'Tutto', filterVideos: 'Video', filterPhotos: 'Foto',
        navHome: 'Home', navFriends: 'Amici', navMessages: 'Messaggi', navMe: 'Profilo',
        copyLink: 'Copia link', add: 'Aggiungi', online: 'Online', send: 'Invia',
        profileInfoTitle: 'Informazioni profilo', edit: 'Modifica',
        labelAge: 'Età', labelLangs: 'Lingue', labelCity: 'Città', labelPhone: 'Tel', labelEmail: 'Email',
        appLanguage: "Lingua dell'app", statViews: 'Visualizzazioni', statInteractions: 'Interazioni',
        myPulses: 'I miei Pulse', savedPulses: 'Salvati', pulseSpace: 'Spazio Pulse',
        menuVault: 'Cassaforte Pulse', menuActivity: 'Attività Pulse', menuOffline: 'Libreria offline',
        menuQr: 'Carta QR rapida', menuStudio: 'Studio creatore', menuPrivacy: 'Account e privacy',
        menuReset: 'Svuota cache locale', shareWith: '↪ Condividi con', notInterested: '💔 Non mi interessa',
        report: '⚠ Segnala', block: '⛔ Blocca account', deletePulse: '🗑 Elimina Pulse',
        speed: '⏱ Velocità', cleanUI: '⛶ Vista pulita', autoScroll: '⬆ Scorrimento auto',
        publish: 'Pubblica', gallery: 'Galleria', editProfileTitle: 'Modifica profilo',
        cancel: 'Annulla', save: 'Salva', close: 'Chiudi', enableCam: 'Attiva fotocamera', goLive: 'Avvia LIVE',
        welcomeTitle: 'Benvenuto su Pulse 15', welcomeSub: 'Scegli la lingua e inserisci nome e @handle.',
        startNow: 'Inizia', searchPh: 'Cerca video, testo o @handle...', msgPh: 'Scrivi un messaggio...',
        needNameHandle: 'Inserisci nome e @handle.', savedToast: 'Profilo salvato.', cacheCleared: 'Cache svuotata.',
        onlineLbl: 'Sync', offlineLbl: 'Offline', syncWarn: 'Sincronizzazione cloud non disponibile (locale).'
      }
    };

    const defaultState = {
      profile: {
        name: 'Badre', handle: '@razine', bio: 'Créateur sur Pulse 15 · Partage de moments & échanges.',
        age: '35 ans', langs: 'FR, AR', city: 'Île-de-France', phone: '', email: '',
        avatar: '', vaultCredits: 120, lang: 'fr', onboarded: false
      },
      prefs: { autoScroll: false, cleanUI: false, playbackRate: 1 },
      supabase: { url: 'https://husgmicwatxkrpmmccih.supabase.co', key: 'sb_publishable_wJzMpHUkAr8NwOSFOwaoBA_t3HICCI6', enabled: true },
      friends: ['@pulse15', '@ahmed', '@amine'],
      blocked: [],
      liveCreators: [{ handle: '@ahmed', label: 'Ahmed', avatar: '' }, { handle: '@amine', label: 'Amine', avatar: '' }],
      messages: [
        { id: 'm-1', peer: '@pulse15', author: '@pulse15', body: 'Bienvenue sur Pulse 15.', createdAt: 'Aujourd’hui' },
        { id: 'm-2', peer: '@ahmed', author: '@ahmed', body: 'Salut ! On teste l’appel ?', createdAt: '14:12' }
      ],
      pulses: [{ id: 'pinned-1', author: '@pulse15', text: 'Bienvenue sur Pulse 15 ✨', image: '', video: '', poster: '', mediaMode: 'cover', likes: 0, views: 12, liked: false, saved: false, pinned: true, repostedFrom: '', comments: [], createdAt: 'Épinglé' }]
    };

    const cloneDefault = () => JSON.parse(JSON.stringify(defaultState));

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY) || localStorage.getItem('pulse15_state_v22') || localStorage.getItem('pulse15_state_v21');
        if (!raw) return cloneDefault();
        const parsed = JSON.parse(raw);
        return {
          profile: { ...defaultState.profile, ...(parsed.profile || {}) },
          prefs: { ...defaultState.prefs, ...(parsed.prefs || {}) },
          supabase: { ...defaultState.supabase, ...(parsed.supabase || {}) },
          friends: Array.isArray(parsed.friends) && parsed.friends.length ? parsed.friends : defaultState.friends,
          blocked: Array.isArray(parsed.blocked) ? parsed.blocked : [],
          liveCreators: Array.isArray(parsed.liveCreators) && parsed.liveCreators.length ? parsed.liveCreators : defaultState.liveCreators,
          messages: Array.isArray(parsed.messages) && parsed.messages.length ? parsed.messages : cloneDefault().messages,
          pulses: Array.isArray(parsed.pulses) && parsed.pulses.length ? parsed.pulses : cloneDefault().pulses
        };
      } catch (err) {
        console.warn('loadState fallback:', err);
        return cloneDefault();
      }
    }

    let state = loadState();
    let feedTab = 'pour-toi', mediaFilter = 'all', searchQuery = '', profileTab = 'mine', activePeer = '@ahmed';
    let activeVideoPulseId = null, unreadMessages = 0, pendingDataUrl = '', pendingPosterUrl = '', pendingFile = null;
    let pendingVideoUrl = '', pendingVideoFile = null, activeCommentPulseId = null;
    let autoScrollEnabled = Boolean(state.prefs.autoScroll), cleanUIEnabled = Boolean(state.prefs.cleanUI), currentPlaybackRate = Number(state.prefs.playbackRate) || 1;
    let pendingScrollPulseId = null, historyArmed = false, feedObserver = null, syncWarnShown = false;

    const getShareUrl = () => new URL('./', window.location.href).href;
    const t = (key) => (I18N[state.profile.lang] || I18N.fr)[key] || I18N.fr[key] || key;
    const esc = (s = '') => String(s).replaceAll('&', '&amp;').replaceAll('<', '&lt;').replaceAll('>', '&gt;').replaceAll('"', '&quot;').replaceAll("'", '&#39;');
    const saveState = () => {
      state.prefs = { autoScroll: autoScrollEnabled, cleanUI: cleanUIEnabled, playbackRate: currentPlaybackRate };
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (err) { console.warn('saveState:', err); }
    };

    function revokeBlobUrl(url) {
      if (url && typeof url === 'string' && url.startsWith('blob:')) {
        try { URL.revokeObjectURL(url); } catch {}
      }
    }

    function clearDraftMedia() {
      revokeBlobUrl(pendingVideoUrl);
      pendingDataUrl = '';
      pendingPosterUrl = '';
      pendingFile = null;
      pendingVideoUrl = '';
      pendingVideoFile = null;
      const vid = document.getElementById('previewVideo');
      const img = document.getElementById('previewImg');
      if (vid) { vid.pause(); vid.removeAttribute('src'); vid.load(); vid.style.display = 'none'; }
      if (img) { img.removeAttribute('src'); img.style.display = 'none'; }
      document.getElementById('previewBox').classList.remove('show');
    }

    function updateNetworkStatus() {
      const online = navigator.onLine;
      document.getElementById('netDot')?.classList.toggle('offline', !online);
      const lbl = document.getElementById('netLabel');
      if (lbl) lbl.textContent = online ? t('onlineLbl') : t('offlineLbl');
    }
    window.addEventListener('online', updateNetworkStatus);
    window.addEventListener('offline', updateNetworkStatus);

    function applyLanguage(lang) {
      const code = I18N[lang] ? lang : 'fr';
      state.profile.lang = code;
      const dict = I18N[code];
      document.documentElement.lang = code;
      document.documentElement.dir = dict.dir;
      document.querySelectorAll('[data-i18n]').forEach(el => { if (dict[el.dataset.i18n]) el.textContent = dict[el.dataset.i18n]; });
      document.getElementById('searchInput').placeholder = dict.searchPh;
      document.getElementById('messageInput').placeholder = dict.msgPh;
      document.querySelectorAll('.lang-pill').forEach(btn => btn.classList.toggle('active', btn.dataset.lang === code));
      updateNetworkStatus();
      saveState();
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg; el.classList.add('show');
      clearTimeout(showToast._t); showToast._t = setTimeout(() => el.classList.remove('show'), 2600);
    }

    function notifySyncIssue() {
      if (syncWarnShown) return;
      syncWarnShown = true;
      showToast(t('syncWarn'));
    }

    function updateMsgBadge() {
      const b = document.getElementById('msgBadge');
      if (unreadMessages > 0) { b.textContent = unreadMessages > 99 ? '99+' : unreadMessages; b.classList.add('show'); }
      else b.classList.remove('show');
    }

    function closeAllCommentBoxes() {
      activeCommentPulseId = null;
      document.querySelectorAll('#feedList .comments-box.open').forEach(box => box.classList.remove('open'));
    }

    function armBackGuard() {
      if (historyArmed) return;
      historyArmed = true;
      try { history.pushState({ pulseGuard: Date.now() }, ''); } catch {}
    }
    document.addEventListener('pointerdown', armBackGuard, { once: true, passive: true });

    function openOverlay(el) { if (!el || el.classList.contains('open')) return; el.classList.add('open'); try { history.pushState({ pulseOverlay: Date.now() }, ''); } catch {} }
    function closeOverlay(el) { if (el) el.classList.remove('open'); }

    function captureVideoPoster(videoEl) {
      try {
        if (!videoEl.videoWidth || !videoEl.videoHeight) return '';
        const c = document.createElement('canvas'); c.width = videoEl.videoWidth; c.height = videoEl.videoHeight;
        c.getContext('2d').drawImage(videoEl, 0, 0, c.width, c.height);
        return c.toDataURL('image/jpeg', 0.72);
      } catch { return ''; }
    }

    function getBaseUrl() { return (state.supabase.url || '').trim().replace(/\/+$/, '').replace(/\/rest\/v1$/, ''); }
    function hasSupabase() { return Boolean(state.supabase.enabled && getBaseUrl() && state.supabase.key && navigator.onLine); }

    async function sbFetch(path, options = {}) {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 9000);
      try {
        const res = await fetch(`${getBaseUrl()}/rest/v1/${path}`, {
          ...options, signal: controller.signal,
          headers: { apikey: state.supabase.key.trim(), Authorization: `Bearer ${state.supabase.key.trim()}`, 'Content-Type': 'application/json', Prefer: 'resolution=merge-duplicates,return=representation', ...(options.headers || {}) }
        });
        if (!res.ok) throw new Error(String(res.status));
        const txt = await res.text(); return txt ? JSON.parse(txt) : null;
      } finally { clearTimeout(timer); }
    }

    async function syncPulsesFromCloud() {
      if (!hasSupabase()) return;
      try {
        const rows = await sbFetch('pulses?select=*&limit=100');
        if (!Array.isArray(rows) || !rows.length) return;
        const localById = new Map(state.pulses.map(p => [p.id, p]));
        const merged = rows.map(r => {
          const prev = localById.get(r.id);
          const isVid = typeof r.image === 'string' && /\.(mp4|webm|mov)(\?|$)/i.test(r.image);
          const cloudComments = Array.isArray(r.comments) ? r.comments : [];
          return {
            id: r.id, author: r.author || '@utilisateur', text: r.text || '', image: isVid ? '' : (r.image || ''), video: isVid ? r.image : '',
            poster: prev?.poster || '', mediaMode: r.media_mode || 'cover', likes: Math.max(Number(r.likes || 0), Number(prev?.likes || 0)),
            views: Math.max(Number(r.views || 1), Number(prev?.views || 1)), liked: Boolean(prev?.liked), saved: Boolean(prev?.saved),
            pinned: Boolean(r.pinned), repostedFrom: prev?.repostedFrom || '',
            comments: (prev?.comments?.length || 0) > cloudComments.length ? prev.comments : cloudComments, createdAt: r.created_at || ''
          };
        });
        const localOnly = state.pulses.filter(p => !merged.some(m => m.id === p.id) && !p.pinned);
        const finalList = [...localOnly, ...merged];
        if (!finalList.some(p => p.pinned)) finalList.push(cloneDefault().pulses[0]);
        state.pulses = finalList; saveState();
      } catch { notifySyncIssue(); }
    }

    async function pushPulseToCloud(p) {
      if (!hasSupabase() || p.pinned) return;
      try {
        await sbFetch('pulses', {
          method: 'POST',
          body: JSON.stringify([{ id: p.id, author: p.author, text: p.text || '', image: p.image || p.video || '', media_mode: p.mediaMode || 'cover', likes: p.likes || 0, pinned: Boolean(p.pinned), comments: p.comments || [], created_at: p.createdAt || '' }])
        });
      } catch { notifySyncIssue(); }
    }

    async function deletePulseFromCloud(id) {
      if (!hasSupabase()) return;
      try { await sbFetch(`pulses?id=eq.${encodeURIComponent(id)}`, { method: 'DELETE', headers: { Prefer: 'return=minimal' } }); }
      catch { notifySyncIssue(); }
    }

    function resolvePeerFromRow(r, prev, handle) {
      if (prev?.peer) return prev.peer;
      if (r.peer && typeof r.peer === 'string') return r.peer;
      const match = typeof r.body === 'string' && r.body.match(/^\[(@[a-zA-Z0-9_.-]+)\]\s*/);
      if (match) return match[1];
      return r.author === handle ? (activePeer || '@ahmed') : (r.author || '@pulse15');
    }

    async function syncMessagesFromCloud() {
      if (!hasSupabase()) return;
      try {
        const rows = await sbFetch('messages?select=*&limit=200');
        if (!Array.isArray(rows) || !rows.length) return;
        const prevIds = new Set(state.messages.map(m => m.id));
        const incoming = rows.filter(r => !prevIds.has(r.id) && r.author !== state.profile.handle).length;
        const byId = new Map(state.messages.map(m => [m.id, m]));
        rows.forEach(r => {
          const prev = byId.get(r.id);
          const peer = resolvePeerFromRow(r, prev, state.profile.handle);
          const cleanBody = typeof r.body === 'string' ? r.body.replace(/^\[(@[a-zA-Z0-9_.-]+)\]\s*/, '') : '';
          byId.set(r.id, { id: r.id, peer, author: r.author || '@pulse15', body: cleanBody, createdAt: r.created_at || '' });
        });
        state.messages = Array.from(byId.values()); saveState();
        if (incoming > 0 && !document.getElementById('view-messages').classList.contains('active')) { unreadMessages += incoming; updateMsgBadge(); }
      } catch { notifySyncIssue(); }
    }

    async function pushMessageToCloud(m) {
      if (!hasSupabase()) return;
      try {
        const taggedBody = m.peer ? `[${m.peer}] ${m.body}` : m.body;
        await sbFetch('messages', { method: 'POST', body: JSON.stringify([{ id: m.id, author: m.author, body: taggedBody, created_at: m.createdAt }]) });
      } catch { notifySyncIssue(); }
    }

    async function uploadMedia(file) {
      if (!hasSupabase() || !file) return null;
      const name = `${Date.now()}-${file.name.replace(/[^a-zA-Z0-9._-]/g, '_')}`;
      try {
        const res = await fetch(`${getBaseUrl()}/storage/v1/object/pulse-media/${name}`, {
          method: 'POST', headers: { apikey: state.supabase.key.trim(), Authorization: `Bearer ${state.supabase.key.trim()}`, 'Content-Type': file.type || 'application/octet-stream', 'x-upsert': 'true' }, body: file
        });
        return res.ok ? `${getBaseUrl()}/storage/v1/object/public/pulse-media/${name}` : null;
      } catch { notifySyncIssue(); return null; }
    }

    function attachPlaybackControls() {
      document.querySelectorAll('#feedList video').forEach(vid => {
        vid.playbackRate = currentPlaybackRate; vid.loop = !autoScrollEnabled;
        const bar = vid.closest('.pulse-card')?.querySelector('.pulse-progress-bar');
        vid.ontimeupdate = () => { if (bar && vid.duration) bar.style.width = `${(vid.currentTime / vid.duration) * 100}%`; };
        vid.onended = () => { if (autoScrollEnabled) vid.closest('.pulse-card')?.nextElementSibling?.scrollIntoView({ behavior: 'smooth', block: 'start' }); };
      });
    }

    function renderFeed() {
      if (feedObserver) { feedObserver.disconnect(); feedObserver = null; }
      const box = document.getElementById('feedList');
      box.classList.toggle('clean-ui', cleanUIEnabled); box.innerHTML = '';
      const q = searchQuery.trim().toLowerCase(), friendSet = new Set(state.friends.map(f => f.toLowerCase())), blockedSet = new Set((state.blocked || []).map(f => f.toLowerCase()));
      const list = state.pulses.filter(p => {
        if (blockedSet.has((p.author || '').toLowerCase())) return false;
        if (feedTab === 'suivis' && !friendSet.has((p.author || '').toLowerCase()) && p.author !== state.profile.handle) return false;
        if (feedTab === 'communaute' && !p.image && !p.video) return false;
        if (mediaFilter === 'video' && !p.video) return false;
        if (mediaFilter === 'photo' && !p.image) return false;
        return !q || (p.text || '').toLowerCase().includes(q) || (p.author || '').toLowerCase().includes(q);
      });

      if (!list.length) {
        box.innerHTML = `<div class="pulse-card" style="justify-content:center;align-items:center;gap:14px;"><p class="section-sub">—</p><button class="btn btn-accent" id="btnEmptyCreate" type="button">+ ${esc(t('publish'))}</button></div>`;
        document.getElementById('btnEmptyCreate')?.addEventListener('click', () => openCameraStudio());
        return;
      }

      list.forEach((p, idx) => {
        const card = document.createElement('article'); card.className = 'pulse-card'; card.dataset.pulseId = p.id;
        const media = p.video ? `<video src="${esc(p.video)}" ${p.poster ? `poster="${esc(p.poster)}"` : ''} playsinline ${autoScrollEnabled ? '' : 'loop'} preload="metadata"></video>`
          : (p.image ? `<img src="${esc(p.image)}" alt="Pulse" loading="lazy" />` : `<div class="pulse-placeholder"><div class="pulse-placeholder-icon">✨</div><div style="font-size:18px;font-weight:800;">${esc(p.text || 'Pulse 15')}</div></div>`);
        const commentsHtml = (p.comments || []).map(c => `<div class="comment-item">${esc(c)}</div>`).join('');
        card.innerHTML = `
          <div class="pulse-stage mode-${esc(p.mediaMode || 'cover')}" data-tap-video>
            ${media}
            <div class="pulse-gradient"></div>
            <div class="pulse-bottom-overlay">
              <div class="pulse-author">${esc(p.author)}</div>
              ${p.repostedFrom ? `<div class="pulse-repost">${esc(p.repostedFrom)}</div>` : ''}
              ${(p.image || p.video) && p.text ? `<div class="pulse-text">${esc(p.text)}</div>` : ''}
            </div>
            <div class="pulse-side-rail">
              <div class="rail-item"><button class="rail-btn ${p.liked ? 'liked' : ''}" data-action="like" data-id="${esc(p.id)}" type="button"><svg viewBox="0 0 24 24" fill="${p.liked ? 'currentColor' : 'none'}" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg></button><span class="rail-count" data-role="like-count">${p.likes || 0}</span></div>
              <div class="rail-item"><button class="rail-btn" data-action="comments-toggle" data-id="${esc(p.id)}" type="button"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg></button><span class="rail-count" data-role="comment-count">${(p.comments || []).length}</span></div>
              <div class="rail-item"><button class="rail-btn" data-action="repost" data-id="${esc(p.id)}" type="button"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="17 1 21 5 17 9"/><path d="M3 11V9a4 4 0 0 1 4-4h14"/><polyline points="7 23 3 19 7 15"/><path d="M21 13v2a4 4 0 0 1-4 4H3"/></svg></button><span class="rail-count">Repost</span></div>
              <div class="rail-item"><button class="rail-btn ${p.saved ? 'saved' : ''}" data-action="save" data-id="${esc(p.id)}" type="button"><svg viewBox="0 0 24 24" fill="${p.saved ? 'currentColor' : 'none'}" stroke="currentColor" stroke-width="2"><path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/></svg></button><span class="rail-count" data-role="save-label">${p.saved ? 'OK' : 'Save'}</span></div>
              <div class="rail-item"><button class="rail-btn" data-action="options" data-id="${esc(p.id)}" type="button"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg></button></div>
            </div>
            <div class="pulse-progress"><div class="pulse-progress-bar"></div></div>
          </div>
          <div class="comments-box ${activeCommentPulseId === p.id ? 'open' : ''}">
            <div class="section-head" style="margin-bottom:4px;"><strong>${esc(t('statInteractions'))}</strong><button class="btn btn-sm" data-action="comments-close" data-id="${esc(p.id)}" type="button">✕</button></div>
            ${commentsHtml || '<p class="section-sub">—</p>'}
            <div class="comment-form"><input class="input" type="text" placeholder="..." data-comment-idx="${idx}" /><button class="btn btn-accent btn-sm" data-action="comment-submit" data-id="${esc(p.id)}" data-idx="${idx}" type="button">OK</button></div>
          </div>
        `;
        box.appendChild(card);
      });

      attachPlaybackControls();
      feedObserver = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          const vid = entry.target.querySelector('video'); if (!vid) return;
          if (entry.isIntersecting && entry.intersectionRatio > 0.65) { vid.playbackRate = currentPlaybackRate; vid.play().catch(() => {}); } else vid.pause();
        });
      }, { root: box, threshold: [0.25, 0.65] });
      box.querySelectorAll('.pulse-card').forEach(c => feedObserver.observe(c));
      if (pendingScrollPulseId) { box.querySelector(`.pulse-card[data-pulse-id="${CSS.escape(pendingScrollPulseId)}"]`)?.scrollIntoView({ behavior: 'smooth', block: 'start' }); pendingScrollPulseId = null; }
    }

    document.getElementById('feedList').addEventListener('scroll', closeAllCommentBoxes, { passive: true });

    function renderLiveCircles() {
      document.getElementById('liveCirclesBar').innerHTML = state.liveCreators.map(c => `<button class="live-circle-item" data-watch-live="${esc(c.handle)}" type="button"><div class="live-ring"><div class="live-ring-inner">${esc((c.label || c.handle || 'L').replace('@', '').charAt(0).toUpperCase())}</div><span class="live-pill">LIVE</span></div><span class="live-name">${esc(c.label || c.handle)}</span></button>`).join('');
    }
    function renderThreads() {
      renderLiveCircles();
      const peers = Array.from(new Set([...state.friends, ...state.messages.map(m => m.peer || m.author)])).filter(h => h !== state.profile.handle);
      document.getElementById('threadsList').innerHTML = peers.map(peer => {
        const tm = state.messages.filter(m => m.peer === peer || m.author === peer), last = tm[tm.length - 1];
        return `<div class="thread-row" data-open-peer="${esc(peer)}"><div class="thread-avatar">${esc(peer.replace('@', '').charAt(0).toUpperCase())}</div><div class="thread-info"><div class="thread-top"><span class="thread-name">${esc(peer)}</span><span class="thread-time">${esc(last?.createdAt || '')}</span></div><div class="thread-preview">${esc(last?.body || '...')}</div></div><div class="thread-right">${tm.length && peer === '@ahmed' ? `<span class="thread-badge">1</span>` : ''}</div></div>`;
      }).join('');
    }
    function openChatRoom(peer) { activePeer = peer; document.getElementById('chatPeerName').textContent = peer; openOverlay(document.getElementById('chatRoomModal')); renderChatRoomMessages(); }
    function renderChatRoomMessages() {
      const box = document.getElementById('chatRoomMessages');
      const msgs = state.messages.filter(m => m.peer === activePeer || m.author === activePeer || (m.author === state.profile.handle && m.peer === activePeer));
      box.innerHTML = msgs.map(m => `<div class="msg-bubble ${m.author === state.profile.handle ? 'mine' : ''}"><div>${esc(m.body)}</div><div class="msg-meta">${esc(m.createdAt || '')}</div></div>`).join('') || '<p class="section-sub" style="text-align:center;margin-top:20px;">—</p>';
      box.scrollTop = box.scrollHeight;
    }

    function updateMenuMeta() {
      document.getElementById('menuVaultMeta').textContent = `${state.profile.vaultCredits ?? 120} P`;
      document.getElementById('menuActivityMeta').textContent = `${state.pulses.reduce((a, p) => a + Number(p.likes || 0) + (p.comments?.length || 0), 0)} · ${state.pulses.reduce((a, p) => a + Number(p.views || 1), 0)}v`;
      document.getElementById('menuOfflineMeta').textContent = `${state.pulses.filter(p => p.saved).length}`;
    }

    function renderProfile() {
      const p = state.profile;
      document.getElementById('avatarBox').innerHTML = p.avatar ? `<img src="${esc(p.avatar)}" />` : esc((p.name || 'B').charAt(0).toUpperCase());
      document.getElementById('profileName').textContent = p.name; document.getElementById('profileHandle').textContent = p.handle;
      document.getElementById('profileBio').textContent = p.bio || 'Pulse 15'; document.getElementById('profileAge').textContent = p.age || '—';
      document.getElementById('profileLangs').textContent = p.langs || 'FR'; document.getElementById('profileCity').textContent = p.city || '—';
      document.getElementById('profilePhone').textContent = p.phone || '—'; document.getElementById('profileEmail').textContent = p.email || '—';
      document.getElementById('statAmis').textContent = state.friends.length;
      document.getElementById('statViews').textContent = state.pulses.reduce((a, x) => a + Number(x.views || 1), 0);
      document.getElementById('statInteractions').textContent = state.pulses.reduce((a, x) => a + Number(x.likes || 0) + (x.comments?.length || 0), 0);
      updateMenuMeta();
      const items = profileTab === 'saved' ? state.pulses.filter(x => x.saved) : state.pulses.filter(x => x.author === state.profile.handle && !x.pinned);
      const grid = document.getElementById('profileSubList');
      if (!items.length) { grid.innerHTML = '<p class="section-sub" style="grid-column:1/-1;text-align:center;padding:24px 0;">—</p>'; return; }
      grid.innerHTML = items.map(x => `<div class="grid-tile" data-open-pulse="${esc(x.id)}">${x.image ? `<img src="${esc(x.image)}" alt="Pulse" />` : (x.poster ? `<img src="${esc(x.poster)}" alt="Vidéo" />` : (x.video ? `<video src="${esc(x.video)}" muted playsinline preload="metadata"></video>` : `<div class="grid-tile-fallback">${esc((x.text || 'Pulse').slice(0, 48))}</div>`))}<div class="grid-tile-views">▷ ${x.views || 1}</div></div>`).join('');
      const latest = state.pulses.find(x => x.image || x.poster);
      if (latest) document.getElementById('btnCamGallery').innerHTML = `<img src="${esc(latest.image || latest.poster)}" alt="Galerie" />`;
    }

    function renderFriends() {
      const q = (document.getElementById('friendHandleInput').value || '').trim().toLowerCase();
      document.getElementById('friendSuggestions').innerHTML = ['Ahmed', 'Amine', 'Youssef', 'Salma'].filter(n => !q || n.toLowerCase().includes(q)).map(n => `<button class="suggestion-chip" data-pick-friend="@${n.toLowerCase()}" type="button">+ ${n}</button>`).join('');
      document.getElementById('friendsList').innerHTML = state.friends.filter(f => !q || f.toLowerCase().includes(q)).map(f => `<div class="friend-item"><strong>${esc(f)}</strong><div>${f === '@pulse15' ? '<span class="section-sub">Official</span>' : `<button class="btn btn-sm" data-msg-friend="${esc(f)}" type="button">${esc(t('navMessages'))}</button>`}</div></div>`).join('');
    }

    function setLanguageEverywhere(lang) { applyLanguage(lang); renderFeed(); renderFriends(); renderThreads(); renderProfile(); }
    document.querySelectorAll('.lang-pills').forEach(wrap => wrap.addEventListener('click', e => { const btn = e.target.closest('[data-lang]'); if (btn) setLanguageEverywhere(btn.dataset.lang); }));

    function activateView(viewId) {
      closeAllCommentBoxes();
      document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
      document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(viewId)?.classList.add('active');
      document.querySelector(`.nav-btn[data-view="${viewId}"]`)?.classList.add('active');
      document.getElementById('filterRow').style.display = viewId === 'view-accueil' ? 'flex' : 'none';
      if (viewId === 'view-messages') { unreadMessages = 0; updateMsgBadge(); renderThreads(); }
    }
    document.querySelectorAll('.nav-btn').forEach(b => b.addEventListener('click', () => activateView(b.dataset.view)));
    document.getElementById('filterRow').addEventListener('click', e => { const btn = e.target.closest('[data-filter]'); if (!btn) return; mediaFilter = btn.dataset.filter; document.querySelectorAll('#filterRow [data-filter]').forEach(b => b.classList.toggle('active', b === btn)); renderFeed(); });

    document.getElementById('btnToggleSearch').addEventListener('click', () => { closeAllCommentBoxes(); document.getElementById('searchDrawer').classList.toggle('open'); document.getElementById('btnToggleSearch').classList.toggle('active'); });
    document.getElementById('btnCloseSearch').addEventListener('click', () => { document.getElementById('searchDrawer').classList.remove('open'); document.getElementById('btnToggleSearch').classList.remove('active'); });
    document.getElementById('searchInput').addEventListener('input', e => { searchQuery = e.target.value || ''; renderFeed(); });
    document.querySelectorAll('.feed-tab').forEach(btn => btn.addEventListener('click', () => { closeAllCommentBoxes(); document.querySelectorAll('.feed-tab').forEach(b => b.classList.remove('active')); btn.classList.add('active'); feedTab = btn.dataset.tab; renderFeed(); }));

    const videoSheet = document.getElementById('videoOptionsSheet');
    function openVideoOptionsSheet(p) {
      activeVideoPulseId = p.id; document.getElementById('videoSheetTitle').textContent = p.author;
      const friendBtns = state.friends.filter(f => f !== '@pulse15' && f !== state.profile.handle).map((f, i) => `<button class="share-avatar-btn" data-share-peer="${esc(f)}" type="button"><span class="share-circle">${esc(f.replace('@', '').charAt(0).toUpperCase())}${i % 2 === 0 ? '<span class="share-online-dot"></span>' : ''}</span><span>${esc(f.replace('@', ''))}</span></button>`).join('');
      document.getElementById('videoShareFriends').innerHTML = `<button class="share-avatar-btn" id="btnSheetRepost" type="button"><span class="share-circle repost">↻</span><span>Repost</span></button><button class="share-avatar-btn" id="btnSheetStory" type="button"><span class="share-circle story">+</span><span>Story</span></button>${friendBtns}`;
      document.getElementById('btnSheetRepost')?.addEventListener('click', () => { const copy = { ...p, id: 'p-' + Date.now(), author: state.profile.handle, repostedFrom: p.author, pinned: false, likes: 0, comments: [], createdAt: 'Now' }; state.pulses.unshift(copy); saveState(); renderFeed(); renderProfile(); pushPulseToCloud(copy); closeOverlay(videoSheet); showToast('OK'); });
      document.getElementById('btnSheetStory')?.addEventListener('click', () => { closeOverlay(videoSheet); showToast('Story OK'); });
      document.getElementById('btnVideoDelete').style.display = (!p.pinned && p.author === state.profile.handle) ? 'flex' : 'none';
      document.getElementById('btnVideoBlock').style.display = (p.author !== state.profile.handle) ? 'flex' : 'none';
      document.querySelectorAll('#speedPills .speed-pill').forEach(b => b.classList.toggle('active', Number(b.dataset.speed) === currentPlaybackRate));
      document.getElementById('cleanUIToggle')?.classList.toggle('on', cleanUIEnabled);
      document.getElementById('autoScrollToggle')?.classList.toggle('on', autoScrollEnabled);
      openOverlay(videoSheet);
    }

    document.getElementById('feedList').addEventListener('click', e => {
      const btn = e.target.closest('[data-action]');
      if (!btn) { if (e.target.closest('.comments-box')) return; closeAllCommentBoxes(); const vid = e.target.closest('.pulse-stage')?.querySelector('video'); if (vid) vid.paused ? vid.play().catch(() => {}) : vid.pause(); return; }
      const p = state.pulses.find(x => x.id === btn.dataset.id); if (!p) return;
      const act = btn.dataset.action, card = btn.closest('.pulse-card');
      if (act === 'like') { p.liked = !p.liked; p.likes = Math.max(0, (p.likes || 0) + (p.liked ? 1 : -1)); saveState(); btn.classList.toggle('liked', p.liked); btn.querySelector('svg path')?.setAttribute('fill', p.liked ? 'currentColor' : 'none'); if (card?.querySelector('[data-role="like-count"]')) card.querySelector('[data-role="like-count"]').textContent = String(p.likes); renderProfile(); pushPulseToCloud(p); }
      else if (act === 'save') { p.saved = !p.saved; saveState(); btn.classList.toggle('saved', p.saved); btn.querySelector('svg path')?.setAttribute('fill', p.saved ? 'currentColor' : 'none'); if (card?.querySelector('[data-role="save-label"]')) card.querySelector('[data-role="save-label"]').textContent = p.saved ? 'OK' : 'Save'; renderProfile(); }
      else if (act === 'repost') { const copy = { ...p, id: 'p-' + Date.now(), author: state.profile.handle, repostedFrom: p.author, pinned: false, likes: 0, comments: [], createdAt: 'Now' }; state.pulses.unshift(copy); saveState(); renderFeed(); renderProfile(); pushPulseToCloud(copy); }
      else if (act === 'comments-toggle') { const box = card?.querySelector('.comments-box'); const willOpen = box && !box.classList.contains('open'); closeAllCommentBoxes(); if (willOpen && box) { box.classList.add('open'); activeCommentPulseId = p.id; } }
      else if (act === 'comments-close') closeAllCommentBoxes();
      else if (act === 'comment-submit') { const inp = card?.querySelector(`[data-comment-idx="${btn.dataset.idx}"]`); const val = inp?.value.trim(); if (!val) return; p.comments = [...(p.comments || []), `${state.profile.handle}: ${val}`]; saveState(); inp.value = ''; inp.blur(); closeAllCommentBoxes(); pushPulseToCloud(p); renderFeed(); }
      else if (act === 'options') openVideoOptionsSheet(p);
    });

    document.getElementById('btnCloseVideoSheet').addEventListener('click', () => closeOverlay(videoSheet));
    videoSheet.addEventListener('click', e => { if (e.target === videoSheet) closeOverlay(videoSheet); });
    document.getElementById('videoShareFriends').addEventListener('click', e => { const chip = e.target.closest('[data-share-peer]'); const p = state.pulses.find(x => x.id === activeVideoPulseId); if (!chip || !p) return; const m = { id: 'm-' + Date.now(), peer: chip.dataset.sharePeer, author: state.profile.handle, body: `${p.author}: ${p.text || getShareUrl()}`, createdAt: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }; state.messages.push(m); saveState(); pushMessageToCloud(m); closeOverlay(videoSheet); showToast('OK'); });
    document.getElementById('btnShareWhatsApp')?.addEventListener('click', async () => {
      const p = state.pulses.find(x => x.id === activeVideoPulseId);
      const url = getShareUrl();
      const text = `${p?.author || 'Pulse 15'}: ${p?.text || ''} ${url}`;
      if (navigator.share) { try { await navigator.share({ title: 'Pulse 15', text, url }); return; } catch {} }
      window.open(`https://wa.me/?text=${encodeURIComponent(text)}`, '_blank', 'noopener,noreferrer');
    });
    document.getElementById('btnShareTelegram')?.addEventListener('click', () => { const p = state.pulses.find(x => x.id === activeVideoPulseId); const url = getShareUrl(); window.open(`https://t.me/share/url?url=${encodeURIComponent(url)}&text=${encodeURIComponent(`${p?.author || 'Pulse 15'}: ${p?.text || ''}`)}`, '_blank', 'noopener,noreferrer'); });
    document.getElementById('speedPills')?.addEventListener('click', e => { const btn = e.target.closest('[data-speed]'); if (!btn) return; currentPlaybackRate = Number(btn.dataset.speed || 1); saveState(); document.querySelectorAll('#speedPills .speed-pill').forEach(b => b.classList.toggle('active', b === btn)); attachPlaybackControls(); });
    document.getElementById('btnToggleCleanUI')?.addEventListener('click', () => { cleanUIEnabled = !cleanUIEnabled; saveState(); document.getElementById('cleanUIToggle')?.classList.toggle('on', cleanUIEnabled); document.getElementById('feedList')?.classList.toggle('clean-ui', cleanUIEnabled); });
    document.getElementById('btnToggleAutoScroll')?.addEventListener('click', () => { autoScrollEnabled = !autoScrollEnabled; saveState(); document.getElementById('autoScrollToggle')?.classList.toggle('on', autoScrollEnabled); attachPlaybackControls(); });
    document.getElementById('btnVideoNotInterested')?.addEventListener('click', () => { const idx = state.pulses.findIndex(x => x.id === activeVideoPulseId); if (idx === -1) return; state.pulses.splice(idx, 1); saveState(); renderFeed(); closeOverlay(videoSheet); });
    document.getElementById('btnVideoReport')?.addEventListener('click', () => { closeOverlay(videoSheet); showToast('OK'); });
    document.getElementById('btnVideoBlock')?.addEventListener('click', () => { const p = state.pulses.find(x => x.id === activeVideoPulseId); if (!p || p.author === state.profile.handle) return; if (!state.blocked.includes(p.author)) state.blocked.push(p.author); saveState(); renderFeed(); closeOverlay(videoSheet); });
    document.getElementById('btnVideoCopyLink').addEventListener('click', () => { navigator.clipboard?.writeText(getShareUrl()).catch(() => {}); closeOverlay(videoSheet); showToast('OK'); });
    document.getElementById('btnVideoSaveToggle').addEventListener('click', () => { const p = state.pulses.find(x => x.id === activeVideoPulseId); if (!p) return; p.saved = !p.saved; saveState(); renderFeed(); renderProfile(); closeOverlay(videoSheet); });
    document.getElementById('btnVideoDelete').addEventListener('click', () => { const p = state.pulses.find(x => x.id === activeVideoPulseId); if (!p || p.pinned || p.author !== state.profile.handle) return; state.pulses = state.pulses.filter(x => x.id !== p.id); saveState(); renderFeed(); renderProfile(); deletePulseFromCloud(p.id); closeOverlay(videoSheet); });

    /* Camera & Media */
    const camStudio = document.getElementById('cameraStudio'), camVideo = document.getElementById('camVideo'), camCanvas = document.getElementById('camOverlayCanvas'), camCtx = camCanvas.getContext('2d'), camShutter = document.getElementById('btnCamShutter'), camRecTimer = document.getElementById('camRecTimer'), camAudioPreview = document.getElementById('camAudioPreview');
    let camStream = null, camFacing = 'user', camFilter = 'none', camMode = 'photo', camRaf = 0, camRecorder = null, camChunks = [], recInterval = null, recSeconds = 0, holdTimeout = null, camDelaySeconds = 0, camLightOn = false, camAudioObjectUrl = '';

    function drawCamOverlay() {
      if (!camStudio.classList.contains('open')) return;
      const w = camCanvas.width = camVideo.clientWidth || 360, h = camCanvas.height = camVideo.clientHeight || 640;
      camCtx.clearRect(0, 0, w, h);
      if (camFilter !== 'none') { camCtx.textAlign = 'center'; camCtx.textBaseline = 'middle'; camCtx.font = `${Math.round(w * 0.18)}px system-ui`; camCtx.fillText(camFilter === 'cat' ? '🐱' : '🐶', w * 0.5, h * 0.25); }
      camRaf = requestAnimationFrame(drawCamOverlay);
    }
    async function startCamStream() { if (camStream) camStream.getTracks().forEach(t => t.stop()); try { camStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: camFacing }, audio: true }); camVideo.srcObject = camStream; cancelAnimationFrame(camRaf); camRaf = requestAnimationFrame(drawCamOverlay); } catch { showToast('Camera unavailable'); } }
    function openCameraStudio() { openOverlay(camStudio); startCamStream(); }
    function closeCameraStudio() { stopRecording(); cancelAnimationFrame(camRaf); if (camStream) { camStream.getTracks().forEach(t => t.stop()); camStream = null; } camAudioPreview.pause(); closeOverlay(camStudio); }
    function takePhoto() { clearDraftMedia(); const c = document.createElement('canvas'); c.width = camVideo.videoWidth || 720; c.height = camVideo.videoHeight || 1280; const ctx = c.getContext('2d'); ctx.drawImage(camVideo, 0, 0, c.width, c.height); ctx.drawImage(camCanvas, 0, 0, c.width, c.height); pendingDataUrl = c.toDataURL('image/jpeg', 0.9); closeCameraStudio(); openComposerWithMedia(pendingDataUrl, 'image'); }
    function startRecording() {
      if (!camStream || typeof MediaRecorder === 'undefined') return;
      clearDraftMedia();
      pendingPosterUrl = captureVideoPoster(camVideo); camChunks = []; recSeconds = 0; camRecorder = new MediaRecorder(camStream);
      camRecorder.ondataavailable = e => { if (e.data?.size) camChunks.push(e.data); };
      camRecorder.onstop = () => { const blob = new Blob(camChunks, { type: camRecorder.mimeType || 'video/webm' }); pendingVideoFile = new File([blob], 'pulse-video.webm', { type: blob.type }); pendingVideoUrl = URL.createObjectURL(pendingVideoFile); closeCameraStudio(); openComposerWithMedia(pendingVideoUrl, 'video'); };
      camRecorder.start(); if (camAudioPreview.src) { camAudioPreview.currentTime = 0; camAudioPreview.play().catch(() => {}); }
      camShutter.classList.add('recording'); camRecTimer.classList.add('show');
      const maxSec = camMode === '15' ? 15 : (camMode === '60' ? 60 : MAX_VIDEO_SECONDS);
      recInterval = setInterval(() => { recSeconds++; camRecTimer.textContent = `${String(Math.floor(recSeconds / 60)).padStart(2, '0')}:${String(recSeconds % 60).padStart(2, '0')}`; if (recSeconds >= maxSec) stopRecording(); }, 1000);
    }
    function stopRecording() { clearInterval(recInterval); camAudioPreview.pause(); camShutter.classList.remove('recording'); camRecTimer.classList.remove('show'); if (camRecorder && camRecorder.state !== 'inactive') camRecorder.stop(); }

    document.getElementById('btnOpenCamera').addEventListener('click', openCameraStudio);
    document.getElementById('btnCloseCam').addEventListener('click', closeCameraStudio);
    document.getElementById('btnFlipCam').addEventListener('click', () => { camFacing = camFacing === 'user' ? 'environment' : 'user'; startCamStream(); });
    document.getElementById('btnToggleTimer').addEventListener('click', () => { camDelaySeconds = camDelaySeconds === 0 ? 3 : (camDelaySeconds === 3 ? 10 : 0); document.getElementById('camTimerLbl').textContent = camDelaySeconds ? `${camDelaySeconds}s` : 'Timer'; });
    document.getElementById('btnToggleLight').addEventListener('click', () => { camLightOn = !camLightOn; camVideo.style.filter = camLightOn ? 'brightness(1.25)' : 'none'; });
    document.getElementById('btnPickSound').addEventListener('click', () => document.getElementById('camAudioInput').click());
    document.getElementById('camAudioInput').addEventListener('change', e => { const f = e.target.files?.[0]; if (!f) return; revokeBlobUrl(camAudioObjectUrl); camAudioObjectUrl = URL.createObjectURL(f); camAudioPreview.src = camAudioObjectUrl; });
    document.querySelectorAll('.cam-mode').forEach(btn => btn.addEventListener('click', () => { document.querySelectorAll('.cam-mode').forEach(b => b.classList.remove('active')); btn.classList.add('active'); camMode = btn.dataset.mode; if (camMode === 'text') { closeCameraStudio(); openOverlay(document.getElementById('composerModal')); } }));
    document.getElementById('btnToggleTextPost').addEventListener('click', () => { closeCameraStudio(); openOverlay(document.getElementById('composerModal')); });
    document.querySelectorAll('.cam-filter-dot').forEach(btn => btn.addEventListener('click', () => { document.querySelectorAll('.cam-filter-dot').forEach(b => b.classList.remove('active')); btn.classList.add('active'); camFilter = btn.dataset.ar; }));
    camShutter.addEventListener('pointerdown', () => { if (camRecorder?.state === 'recording') { stopRecording(); return; } holdTimeout = setTimeout(() => startRecording(), 220); });
    camShutter.addEventListener('pointerup', () => { clearTimeout(holdTimeout); if (camRecorder?.state === 'recording' && camMode === 'photo') stopRecording(); else if (!camRecorder || camRecorder.state !== 'recording') { const run = () => (camMode === '15' || camMode === '60') ? startRecording() : takePhoto(); if (camDelaySeconds > 0) setTimeout(run, camDelaySeconds * 1000); else run(); } });
    document.getElementById('btnCamGallery').addEventListener('click', () => { closeCameraStudio(); document.getElementById('pulseImageFile').click(); });

    const composerModal = document.getElementById('composerModal');
    function openComposerWithMedia(src, type) { const box = document.getElementById('previewBox'), img = document.getElementById('previewImg'), vid = document.getElementById('previewVideo'); box.classList.add('show'); if (type === 'video') { img.style.display = 'none'; vid.style.display = 'block'; vid.src = src; } else { vid.style.display = 'none'; img.style.display = 'block'; img.src = src; } openOverlay(composerModal); }
    document.getElementById('btnCloseComposer').addEventListener('click', () => { clearDraftMedia(); closeOverlay(composerModal); });
    document.getElementById('btnPickGalleryAlt').addEventListener('click', () => document.getElementById('pulseImageFile').click());
    document.getElementById('pulseImageFile').addEventListener('change', e => {
      const f = e.target.files?.[0]; if (!f) return;
      clearDraftMedia();
      if (f.type.startsWith('video/')) { pendingVideoFile = f; pendingVideoUrl = URL.createObjectURL(f); openComposerWithMedia(pendingVideoUrl, 'video'); }
      else { pendingFile = f; const r = new FileReader(); r.onload = () => { pendingDataUrl = r.result; openComposerWithMedia(pendingDataUrl, 'image'); }; r.readAsDataURL(f); }
      e.target.value = '';
    });
    document.getElementById('btnPublishPulse').addEventListener('click', async () => {
      const text = document.getElementById('pulseText').value.trim(); if (!text && !pendingDataUrl && !pendingVideoUrl) return;
      let image = pendingDataUrl, video = pendingVideoUrl;
      if (pendingVideoFile) { const u = await uploadMedia(pendingVideoFile); if (u) video = u; } else if (pendingFile) { const u = await uploadMedia(pendingFile); if (u) image = u; }
      const p = { id: 'p-' + Date.now(), author: state.profile.handle, text, image, video, poster: pendingPosterUrl || '', mediaMode: 'cover', likes: 0, views: 1, liked: false, saved: false, pinned: false, comments: [], createdAt: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) };
      state.pulses.unshift(p); saveState(); document.getElementById('pulseText').value = '';
      pendingDataUrl = ''; pendingPosterUrl = ''; pendingFile = null; pendingVideoUrl = ''; pendingVideoFile = null;
      document.getElementById('previewBox').classList.remove('show'); closeOverlay(composerModal); activateView('view-accueil'); renderFeed(); renderProfile(); pushPulseToCloud(p);
    });

    /* Messages, Calls, Friends, Profile, Hub */
    document.getElementById('threadsList').addEventListener('click', e => { const r = e.target.closest('[data-open-peer]'); if (r) openChatRoom(r.dataset.openPeer); });
    document.getElementById('btnBackToInbox').addEventListener('click', () => closeOverlay(document.getElementById('chatRoomModal')));
    document.getElementById('btnSendMessage').addEventListener('click', () => { const inp = document.getElementById('messageInput'), body = inp.value.trim(); if (!body) return; const m = { id: 'm-' + Date.now(), peer: activePeer, author: state.profile.handle, body, createdAt: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }; state.messages.push(m); inp.value = ''; saveState(); renderChatRoomMessages(); renderThreads(); pushMessageToCloud(m); });
    document.getElementById('messageInput').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); document.getElementById('btnSendMessage').click(); } });
    document.getElementById('btnRefreshMsgs').addEventListener('click', async () => { await syncMessagesFromCloud(); renderThreads(); });

    const callScreen = document.getElementById('callScreen'), callVideoPreview = document.getElementById('callVideoPreview');
    let callStream = null, muted = false;
    async function launchCall(mode) { document.getElementById('callPeerName').textContent = activePeer; document.getElementById('callPeerAvatar').textContent = activePeer.replace('@', '').charAt(0).toUpperCase(); openOverlay(callScreen); try { callStream = await navigator.mediaDevices.getUserMedia({ audio: true, video: mode === 'video' ? { facingMode: 'user' } : false }); if (mode === 'video') { callVideoPreview.style.display = 'block'; callVideoPreview.srcObject = callStream; } } catch {} }
    document.getElementById('btnAudioCall').addEventListener('click', () => launchCall('audio'));
    document.getElementById('btnVideoCall').addEventListener('click', () => launchCall('video'));
    document.getElementById('btnToggleMute').addEventListener('click', () => { muted = !muted; callStream?.getAudioTracks().forEach(t => t.enabled = !muted); });
    document.getElementById('btnHangup').addEventListener('click', () => { callStream?.getTracks().forEach(t => t.stop()); callStream = null; callVideoPreview.style.display = 'none'; closeOverlay(callScreen); });

    document.getElementById('friendHandleInput').addEventListener('input', renderFriends);
    document.getElementById('friendSuggestions').addEventListener('click', e => { const c = e.target.closest('[data-pick-friend]'); if (!c) return; if (!state.friends.includes(c.dataset.pickFriend)) { state.friends.push(c.dataset.pickFriend); saveState(); renderFriends(); renderProfile(); } });
    document.getElementById('friendsList').addEventListener('click', e => { const b = e.target.closest('[data-msg-friend]'); if (b) { activateView('view-messages'); openChatRoom(b.dataset.msgFriend); } });
    document.getElementById('btnAddFriend').addEventListener('click', () => { let h = document.getElementById('friendHandleInput').value.trim().toLowerCase(); if (!h) return; if (!h.startsWith('@')) h = '@' + h; if (!state.friends.includes(h)) { state.friends.push(h); saveState(); renderFriends(); renderProfile(); } document.getElementById('friendHandleInput').value = ''; });
    document.getElementById('btnCopyInvite').addEventListener('click', () => { navigator.clipboard?.writeText(getShareUrl()).catch(() => {}); showToast('OK'); });
    document.getElementById('avatarBox').addEventListener('click', () => document.getElementById('avatarGalleryInput').click());
    document.getElementById('avatarGalleryInput').addEventListener('change', e => { const f = e.target.files?.[0]; if (!f) return; const r = new FileReader(); r.onload = () => { state.profile.avatar = r.result; saveState(); renderProfile(); }; r.readAsDataURL(f); });

    const menuSheet = document.getElementById('profileMenuSheet'), hubSheet = document.getElementById('hubPanelSheet');
    function buildQrGrid(seedText) { let h = 2166136261; for (let i = 0; i < seedText.length; i++) { h ^= seedText.charCodeAt(i); h = Math.imul(h, 16777619); } return `<div class="qr-box">${Array.from({ length: 49 }, (_, i) => `<div class="qr-cell ${(((h >>> (i % 24)) ^ (i * 13)) & 1) ? '' : 'empty'}"></div>`).join('')}</div>`; }
    function openHubPanel(type) {
      closeOverlay(menuSheet);
      const titleEl = document.getElementById('hubPanelTitle'), bodyEl = document.getElementById('hubPanelBody');
      if (type === 'vault') { titleEl.textContent = `🪙 ${t('menuVault')}`; bodyEl.innerHTML = `<div class="hub-card"><div class="hub-kpi">${state.profile.vaultCredits ?? 120} P</div><button class="btn btn-accent btn-sm" id="btnClaimVaultBonus" type="button">+25</button></div>`; document.getElementById('btnClaimVaultBonus')?.addEventListener('click', () => { state.profile.vaultCredits = (state.profile.vaultCredits ?? 120) + 25; saveState(); updateMenuMeta(); openHubPanel('vault'); }); }
      else if (type === 'activity') { titleEl.textContent = `⚡ ${t('menuActivity')}`; const v = state.pulses.reduce((a, p) => a + Number(p.views || 1), 0), l = state.pulses.reduce((a, p) => a + Number(p.likes || 0), 0); bodyEl.innerHTML = `<div class="hub-card"><div class="stats-row" style="margin-bottom:0;"><div><div class="stat-num">${v}</div><div class="stat-lbl">${esc(t('statViews'))}</div></div><div><div class="stat-num">${l}</div><div class="stat-lbl">${esc(t('statInteractions'))}</div></div></div></div>`; }
      else if (type === 'offline') { titleEl.textContent = `📥 ${t('menuOffline')}`; const saved = state.pulses.filter(p => p.saved); bodyEl.innerHTML = saved.length ? saved.map(p => `<div class="hub-card"><strong>${esc(p.author)}</strong><span class="section-sub">${esc(p.text || 'Pulse')}</span></div>`).join('') : '<div class="hub-card"><span class="section-sub">—</span></div>'; }
      else if (type === 'qr') { titleEl.textContent = `▦ ${t('menuQr')}`; bodyEl.innerHTML = `<div class="hub-card" style="align-items:center;">${buildQrGrid(state.profile.handle + getShareUrl())}<strong>${esc(state.profile.handle)}</strong></div>`; }
      else if (type === 'studio') { titleEl.textContent = `🎛 ${t('menuStudio')}`; bodyEl.innerHTML = `<div class="hub-card"><button class="btn btn-accent btn-sm" id="btnStudioOpenCam" type="button">+ ${esc(t('publish'))}</button></div>`; document.getElementById('btnStudioOpenCam')?.addEventListener('click', () => { closeOverlay(hubSheet); openCameraStudio(); }); }
      openOverlay(hubSheet);
    }

    document.getElementById('btnOpenProfileMenu').addEventListener('click', () => { updateMenuMeta(); openOverlay(menuSheet); });
    document.getElementById('btnCloseProfileMenu').addEventListener('click', () => closeOverlay(menuSheet));
    menuSheet.addEventListener('click', e => { if (e.target === menuSheet) closeOverlay(menuSheet); else if (e.target.closest('[data-hub]')) openHubPanel(e.target.closest('[data-hub]').dataset.hub); });
    document.getElementById('btnCloseHubPanel').addEventListener('click', () => closeOverlay(hubSheet));
    hubSheet.addEventListener('click', e => { if (e.target === hubSheet) closeOverlay(hubSheet); });

    function openEditProfileModal() {
      const p = state.profile;
      document.getElementById('editNameInput').value = p.name || ''; document.getElementById('editHandleInput').value = p.handle || '';
      document.getElementById('editBioInput').value = p.bio || ''; document.getElementById('editAgeInput').value = p.age || '';
      document.getElementById('editLangsInput').value = p.langs || ''; document.getElementById('editCityInput').value = p.city || '';
      document.getElementById('editPhoneInput').value = p.phone || ''; document.getElementById('editEmailInput').value = p.email || '';
      openOverlay(document.getElementById('editProfileModal'));
    }
    document.getElementById('btnEditProfile').addEventListener('click', () => { closeOverlay(menuSheet); openEditProfileModal(); });
    document.getElementById('btnQuickEditBio').addEventListener('click', openEditProfileModal);
    document.getElementById('btnCloseEditProfile').addEventListener('click', () => closeOverlay(document.getElementById('editProfileModal')));
    document.getElementById('btnSaveEditProfile').addEventListener('click', () => {
      state.profile.name = document.getElementById('editNameInput').value.trim() || state.profile.name;
      const h = document.getElementById('editHandleInput').value.trim(); if (h) state.profile.handle = h.startsWith('@') ? h : '@' + h;
      state.profile.bio = document.getElementById('editBioInput').value.trim(); state.profile.age = document.getElementById('editAgeInput').value.trim();
      state.profile.langs = document.getElementById('editLangsInput').value.trim(); state.profile.city = document.getElementById('editCityInput').value.trim();
      state.profile.phone = document.getElementById('editPhoneInput').value.trim(); state.profile.email = document.getElementById('editEmailInput').value.trim();
      state.profile.onboarded = true; saveState(); renderProfile(); closeOverlay(document.getElementById('editProfileModal')); showToast(t('savedToast'));
    });

    document.getElementById('tabMyPulses').addEventListener('click', () => { profileTab = 'mine'; document.getElementById('tabMyPulses').classList.add('active'); document.getElementById('tabSavedPulses').classList.remove('active'); renderProfile(); });
    document.getElementById('tabSavedPulses').addEventListener('click', () => { profileTab = 'saved'; document.getElementById('tabSavedPulses').classList.add('active'); document.getElementById('tabMyPulses').classList.remove('active'); renderProfile(); });
    document.getElementById('btnResetCache').addEventListener('click', () => {
      closeOverlay(menuSheet);
      ['pulse15_state_v23', 'pulse15_state_v22', 'pulse15_state_v21', 'pulse15_state_v20'].forEach(k => localStorage.removeItem(k));
      state = cloneDefault(); autoScrollEnabled = false; cleanUIEnabled = false; currentPlaybackRate = 1;
      saveState(); applyLanguage('fr'); renderAll(); checkOnboarding(); showToast(t('cacheCleared'));
    });
    document.getElementById('profileSubList').addEventListener('click', e => { const tile = e.target.closest('[data-open-pulse]'); if (!tile) return; pendingScrollPulseId = tile.dataset.openPulse; activateView('view-accueil'); renderFeed(); });

    const liveModal = document.getElementById('liveModal');
    let liveStream = null;
    document.getElementById('btnOpenLive').addEventListener('click', () => openOverlay(liveModal));
    document.getElementById('liveCirclesBar').addEventListener('click', e => { const c = e.target.closest('[data-watch-live]'); if (c) { document.getElementById('liveModalTitle').textContent = `LIVE · ${c.dataset.watchLive}`; openOverlay(liveModal); } });
    document.getElementById('btnCloseLive').addEventListener('click', () => { liveStream?.getTracks().forEach(t => t.stop()); liveStream = null; closeOverlay(liveModal); });
    document.getElementById('btnStartLiveCam').addEventListener('click', async () => { try { liveStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' }, audio: false }); document.getElementById('liveVideo').srcObject = liveStream; } catch {} });
    document.getElementById('btnAnnounceLive').addEventListener('click', () => { liveStream?.getTracks().forEach(t => t.stop()); liveStream = null; closeOverlay(liveModal); showToast('LIVE'); });

    const onboardModal = document.getElementById('onboardingModal');
    function checkOnboarding() { if (!state.profile.onboarded) onboardModal.classList.add('open'); }
    document.getElementById('btnSaveOnboard').addEventListener('click', () => {
      const name = document.getElementById('onboardName').value.trim();
      let handle = document.getElementById('onboardHandle').value.trim().toLowerCase().replace(/\s+/g, '');
      if (!name || !handle) { showToast(t('needNameHandle')); return; }
      if (!handle.startsWith('@')) handle = '@' + handle;
      state.profile.name = name; state.profile.handle = handle; state.profile.onboarded = true;
      saveState(); onboardModal.classList.remove('open'); renderAll();
    });

    function closeTopmostOverlay() {
      const order = ['#editProfileModal', '#composerModal', '#hubPanelSheet', '#profileMenuSheet', '#videoOptionsSheet', '#liveModal', '#cameraStudio', '#callScreen', '#chatRoomModal'];
      for (const sel of order) {
        const el = document.querySelector(sel);
        if (el?.classList.contains('open')) {
          if (sel === '#cameraStudio') closeCameraStudio();
          else if (sel === '#composerModal') { clearDraftMedia(); closeOverlay(el); }
          else if (sel === '#liveModal') { liveStream?.getTracks().forEach(t => t.stop()); liveStream = null; closeOverlay(el); }
          else if (sel === '#callScreen') { callStream?.getTracks().forEach(t => t.stop()); callStream = null; callVideoPreview.style.display = 'none'; closeOverlay(el); }
          else closeOverlay(el);
          return true;
        }
      }
      if (document.getElementById('searchDrawer').classList.contains('open')) { document.getElementById('searchDrawer').classList.remove('open'); document.getElementById('btnToggleSearch').classList.remove('active'); return true; }
      const activeView = document.querySelector('.view.active')?.id;
      if (activeView && activeView !== 'view-accueil') { activateView('view-accueil'); return true; }
      return false;
    }

    window.addEventListener('popstate', () => { if (closeTopmostOverlay()) { try { history.pushState({ pulseGuard: Date.now() }, ''); } catch {} } });
    document.addEventListener('keydown', e => { if (e.key === 'Escape') closeTopmostOverlay(); });
    if ('serviceWorker' in navigator) navigator.serviceWorker.register('./service-worker.js', { scope: './' }).catch(() => {});
    try { history.replaceState({ pulseRoot: true }, ''); } catch {}

    function renderAll() { applyLanguage(state.profile.lang || 'fr'); renderFeed(); renderFriends(); renderThreads(); renderProfile(); updateMsgBadge(); }
    renderAll(); checkOnboarding();
    syncPulsesFromCloud().then(renderFeed);
    syncMessagesFromCloud().then(renderThreads);
  </script>
</body>
</html>
