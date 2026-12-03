<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
<title>Card Stunt Image Slicer — ระบบแบ่งภาพงานแปรอักษร (Offline Edition v2)</title>
<style id="dynamicPrintPageStyle">
  @page { size: A3 landscape; margin: 0; }
</style>
<style>
  :root {
    /* White & Crimson Red Comfortable Theme */
    --bg-app: #f3f4f6;
    --bg-panel: #ffffff;
    --bg-panel-alt: #f8fafc;
    --bg-input: #ffffff;
    --bg-canvas: #e5e7eb;
    --canvas-dot: #cbd5e1;

    --border: #e2e8f0;
    --border-strong: #cbd5e1;

    --text-main: #1e293b;
    --text-muted: #64748b;
    --text-dim: #94a3b8;

    /* Deep Crimson Red — easy on eyes, high contrast */
    --primary: #c62828;
    --primary-hover: #a61c1c;
    --primary-soft: #fef2f2;
    --primary-border: #fecaca;
    --primary-text: #b91c1c;

    /* Complementary clean accents */
    --dark-btn: #1e293b;
    --dark-btn-hover: #0f172a;
    --success: #15803d;
    --success-soft: #f0fdf4;
    --success-border: #bbf7d0;
    --warning: #b45309;
    --warning-soft: #fffbeb;
    --warning-border: #fde68a;
    --danger: #dc2626;

    --radius: 8px;
    --radius-lg: 12px;
    --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.06);
    --shadow-md: 0 6px 20px rgba(15, 23, 42, 0.08);
    --shadow-lg: 0 20px 45px rgba(15, 23, 42, 0.16);

    --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans Thai", "Sarabun", sans-serif;
    --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    --safe-top: env(safe-area-inset-top, 0px);
    --safe-bottom: env(safe-area-inset-bottom, 0px);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  html, body {
    height: 100vh;
    height: 100dvh;
    width: 100%;
    font-family: var(--font-sans);
    background: var(--bg-app);
    color: var(--text-main);
    display: flex;
    flex-direction: column;
    overflow: hidden;
    user-select: none;
  }

  /* =========================================================================
     PASSCODE LOCK SCREEN (WHITE-RED)
     ========================================================================= */
  #lockScreen {
    position: fixed;
    inset: 0;
    background: radial-gradient(circle at top, #fff5f5 0%, #f1f5f9 65%, #e2e8f0 100%);
    z-index: 9999;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  #lockScreen.active { display: flex; }
  .lock-card {
    background: var(--bg-panel);
    border: 1px solid var(--border);
    border-top: 4px solid var(--primary);
    border-radius: 16px;
    padding: 32px 26px;
    width: 100%;
    max-width: 390px;
    text-align: center;
    box-shadow: var(--shadow-lg);
  }
  .lock-icon {
    width: 58px;
    height: 58px;
    border-radius: 50%;
    background: var(--primary-soft);
    border: 1px solid var(--primary-border);
    color: var(--primary);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 16px;
    font-size: 26px;
  }

  /* =========================================================================
     TOP HEADER
     ========================================================================= */
  header {
    min-height: 58px;
    padding: calc(8px + var(--safe-top)) 14px 8px;
    background: var(--bg-panel);
    border-top: 3px solid var(--primary);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    flex-shrink: 0;
    z-index: 40;
    box-shadow: var(--shadow-sm);
  }
  .header-left {
    display: flex;
    align-items: center;
    gap: 10px;
    min-width: 0;
  }
  .brand {
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 800;
    font-size: 15px;
    color: var(--text-main);
    white-space: nowrap;
  }
  .brand-mark {
    width: 28px;
    height: 28px;
    border-radius: 7px;
    background: var(--primary);
    color: #fff;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 15px;
    flex-shrink: 0;
    box-shadow: 0 2px 6px rgba(198, 40, 40, 0.28);
  }
  .badge-offline {
    font-size: 10.5px;
    font-weight: 700;
    padding: 2px 8px;
    border-radius: 999px;
    background: var(--primary-soft);
    color: var(--primary-text);
    border: 1px solid var(--primary-border);
  }
  .header-controls {
    display: flex;
    align-items: center;
    gap: 7px;
    flex-wrap: wrap;
    justify-content: flex-end;
  }
  .desktop-actions {
    display: flex;
    align-items: center;
    gap: 7px;
  }
  .tablet-only-btn { display: none; }

  .code-input-wrap {
    display: flex;
    align-items: center;
    gap: 6px;
    background: var(--bg-panel-alt);
    border: 1px solid var(--border-strong);
    border-radius: var(--radius);
    padding: 0 10px;
    height: 36px;
    transition: border-color 0.15s;
  }
  .code-input-wrap:focus-within {
    border-color: var(--primary);
    background: #fff;
    box-shadow: 0 0 0 3px rgba(198, 40, 40, 0.1);
  }
  .code-input-wrap label {
    font-size: 11.5px;
    font-weight: 600;
    color: var(--text-muted);
    white-space: nowrap;
  }
  .code-input-wrap input {
    background: transparent;
    border: none;
    color: var(--primary-text);
    font-family: var(--font-mono);
    font-size: 13px;
    font-weight: 700;
    width: 100px;
    outline: none;
    min-height: auto;
    padding: 0;
  }

  /* =========================================================================
     BUTTONS
     ========================================================================= */
  button, .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 7px 12px;
    min-height: 36px;
    border-radius: var(--radius);
    border: 1px solid var(--border-strong);
    background: #ffffff;
    color: var(--text-main);
    font-family: var(--font-sans);
    font-size: 12.5px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.14s ease;
    white-space: nowrap;
    box-shadow: 0 1px 1px rgba(15, 23, 42, 0.03);
  }
  button:hover:not(:disabled) {
    background: #f8fafc;
    border-color: #94a3b8;
  }
  button:active:not(:disabled) {
    transform: scale(0.98);
  }
  button:disabled {
    opacity: 0.42;
    cursor: not-allowed;
  }
  .btn-primary {
    background: var(--primary);
    border-color: var(--primary);
    color: #ffffff;
    box-shadow: 0 2px 6px rgba(198, 40, 40, 0.22);
  }
  .btn-primary:hover:not(:disabled) {
    background: var(--primary-hover);
    border-color: var(--primary-hover);
  }
  .btn-dark {
    background: var(--dark-btn);
    border-color: var(--dark-btn);
    color: #ffffff;
  }
  .btn-dark:hover:not(:disabled) {
    background: var(--dark-btn-hover);
    border-color: var(--dark-btn-hover);
  }
  .btn-soft-red {
    background: var(--primary-soft);
    border-color: var(--primary-border);
    color: var(--primary-text);
  }
  .btn-soft-red:hover:not(:disabled) {
    background: #fee2e2;
    border-color: #fca5a5;
  }
  .btn-sm { padding: 5px 10px; min-height: 32px; font-size: 12px; }
  .btn-active {
    background: var(--primary-soft);
    border-color: var(--primary);
    color: var(--primary-text);
    box-shadow: inset 0 0 0 1px rgba(198, 40, 40, 0.15);
  }
  .btn-active:hover:not(:disabled) {
    background: #fee2e2;
    border-color: var(--primary);
  }

  /* =========================================================================
     MAIN WORKSPACE & SIDEBAR
     ========================================================================= */
  .workspace {
    display: flex;
    flex: 1;
    min-height: 0;
    position: relative;
    overflow: hidden;
  }

  aside {
    width: 356px;
    background: var(--bg-panel);
    border-right: 1px solid var(--border);
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
    padding: 14px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    flex-shrink: 0;
    z-index: 30;
  }
  aside::-webkit-scrollbar { width: 6px; }
  aside::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 3px; }

  .sidebar-drawer-header {
    display: none;
    align-items: center;
    justify-content: space-between;
    padding-bottom: 10px;
    border-bottom: 1px solid var(--border);
    font-weight: 700;
    font-size: 14.5px;
    color: var(--primary-text);
  }
  .sidebar-backdrop {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.45);
    backdrop-filter: blur(2px);
    z-index: 25;
  }
  .sidebar-backdrop.open { display: block; }

  .section {
    background: var(--bg-panel-alt);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .section-title {
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 0.02em;
    color: var(--primary-text);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding-bottom: 6px;
    border-bottom: 1px solid var(--border);
  }
  .section-title-left {
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .step-dot {
    width: 19px;
    height: 19px;
    border-radius: 50%;
    background: var(--primary);
    color: #fff;
    font-size: 11px;
    font-weight: 700;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  /* Dropzone */
  .dropzone {
    border: 1.5px dashed #cbd5e1;
    border-radius: 10px;
    padding: 14px 12px;
    text-align: center;
    cursor: pointer;
    background: #ffffff;
    transition: all 0.15s ease;
  }
  .dropzone:hover, .dropzone.dragover {
    border-color: var(--primary);
    background: var(--primary-soft);
  }
  .dropzone p { font-size: 13px; font-weight: 700; color: var(--text-main); margin-bottom: 3px; }
  .dropzone span { font-size: 11px; color: var(--text-muted); display: block; }

  /* DPI Quality Pill */
  .dpi-pill {
    display: none;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 7px 10px;
    border-radius: 8px;
    font-size: 11.5px;
    font-weight: 600;
  }
  .dpi-pill.good { display: flex; background: var(--success-soft); border: 1px solid var(--success-border); color: var(--success); }
  .dpi-pill.warn { display: flex; background: var(--warning-soft); border: 1px solid var(--warning-border); color: var(--warning); }
  .dpi-pill.low  { display: flex; background: var(--primary-soft); border: 1px solid var(--primary-border); color: var(--primary-text); }

  /* Form Layouts */
  .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .row-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 6px; }
  .field { display: flex; flex-direction: column; gap: 4px; }
  .field label {
    font-size: 11.5px;
    font-weight: 600;
    color: var(--text-muted);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .field label span { font-family: var(--font-mono); color: var(--primary-text); font-weight: 700; }

  input[type="number"], input[type="text"], input[type="password"], select {
    width: 100%;
    min-height: 36px;
    padding: 6px 10px;
    background: var(--bg-input);
    border: 1px solid var(--border-strong);
    border-radius: 7px;
    color: var(--text-main);
    font-family: var(--font-sans);
    font-size: 13px;
    outline: none;
    transition: border-color 0.15s, box-shadow 0.15s;
  }
  input[type="number"]:focus, input[type="text"]:focus, input[type="password"]:focus, select:focus {
    border-color: var(--primary);
    box-shadow: 0 0 0 3px rgba(198, 40, 40, 0.1);
  }
  input[type="range"] {
    width: 100%;
    height: 28px;
    accent-color: var(--primary);
    cursor: pointer;
  }
  input[type="color"] {
    -webkit-appearance: none;
    appearance: none;
    width: 100%;
    height: 36px;
    border: 1px solid var(--border-strong);
    border-radius: 7px;
    background: #fff;
    cursor: pointer;
    padding: 3px;
  }
  input[type="color"]::-webkit-color-swatch-wrapper { padding: 0; }
  input[type="color"]::-webkit-color-swatch { border: 1px solid #e2e8f0; border-radius: 4px; }

  .checkbox-row {
    display: flex;
    align-items: center;
    gap: 9px;
    min-height: 26px;
    font-size: 12.5px;
    color: var(--text-main);
    cursor: pointer;
  }
  .checkbox-row input {
    accent-color: var(--primary);
    width: 16px;
    height: 16px;
    flex-shrink: 0;
  }

  /* Collapsible Sub-box for Image Adjustments */
  details.sub-panel {
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 8px 10px;
  }
  details.sub-panel summary {
    font-size: 12px;
    font-weight: 700;
    color: var(--text-main);
    cursor: pointer;
    list-style: none;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  details.sub-panel summary::-webkit-details-marker { display: none; }
  details.sub-panel summary::after {
    content: "▾";
    color: var(--text-muted);
    transition: transform 0.15s;
  }
  details.sub-panel[open] summary::after { transform: rotate(180deg); }
  .sub-panel-body {
    margin-top: 10px;
    padding-top: 8px;
    border-top: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  /* Stats Box */
  .stats-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 9px;
    padding: 10px;
  }
  .stat-item { display: flex; flex-direction: column; gap: 2px; }
  .stat-item span:first-child { font-size: 10.5px; color: var(--text-muted); font-weight: 600; }
  .stat-item strong { font-size: 13px; color: var(--text-main); font-family: var(--font-mono); }

  /* =========================================================================
     CENTER CANVAS VIEWPORT
     ========================================================================= */
  main {
    flex: 1;
    min-width: 0;
    min-height: 0;
    position: relative;
    background-color: var(--bg-canvas);
    background-image: radial-gradient(var(--canvas-dot) 1.1px, transparent 1.1px);
    background-size: 20px 20px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  .viewport-toolbar {
    position: absolute;
    top: 12px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 20;
    max-width: calc(100% - 20px);
    background: rgba(255, 255, 255, 0.94);
    backdrop-filter: blur(8px);
    border: 1px solid var(--border-strong);
    border-radius: 999px;
    padding: 5px 10px;
    display: flex;
    align-items: center;
    gap: 6px;
    overflow-x: auto;
    scrollbar-width: none;
    box-shadow: var(--shadow-md);
  }
  .viewport-toolbar::-webkit-scrollbar { display: none; }
  .divider-v {
    width: 1px;
    height: 18px;
    background: var(--border-strong);
    flex-shrink: 0;
  }
  #zoomReadout {
    font-family: var(--font-mono);
    font-size: 12px;
    font-weight: 700;
    min-width: 44px;
    text-align: center;
    color: var(--primary-text);
    flex-shrink: 0;
  }
  .quick-jump-wrap {
    display: flex;
    align-items: center;
    gap: 4px;
    background: var(--bg-panel-alt);
    border: 1px solid var(--border-strong);
    border-radius: 999px;
    padding: 2px 4px 2px 10px;
    flex-shrink: 0;
  }
  .quick-jump-wrap input {
    width: 68px;
    min-height: 26px;
    border: none;
    background: transparent;
    font-family: var(--font-mono);
    font-size: 12px;
    font-weight: 700;
    padding: 0;
    text-transform: uppercase;
    box-shadow: none !important;
  }
  .quick-jump-wrap button {
    min-height: 26px;
    padding: 2px 8px;
    border-radius: 999px;
    font-size: 11.5px;
  }

  #canvasWrap {
    flex: 1;
    width: 100%;
    height: 100%;
    position: relative;
    overflow: hidden;
    cursor: grab;
    touch-action: none;
  }
  #canvasWrap.dragging { cursor: grabbing; }
  #canvasWrap.mode-img { cursor: move; }
  canvas#mainCanvas {
    display: block;
    width: 100%;
    height: 100%;
  }

  .bottom-pills {
    position: absolute;
    bottom: 12px;
    left: 12px;
    right: 12px;
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 10px;
    pointer-events: none;
    z-index: 15;
  }
  .hover-pill, .hint-pill {
    background: rgba(255, 255, 255, 0.94);
    backdrop-filter: blur(6px);
    border: 1px solid var(--border-strong);
    border-radius: 10px;
    padding: 7px 12px;
    font-size: 12px;
    color: var(--text-main);
    line-height: 1.4;
    box-shadow: var(--shadow-sm);
  }
  .hint-pill {
    font-size: 11.5px;
    color: var(--text-muted);
    flex-shrink: 0;
  }

  /* =========================================================================
     MOBILE BOTTOM NAVIGATION
     ========================================================================= */
  .mobile-nav {
    display: none;
    background: var(--bg-panel);
    border-top: 1px solid var(--border);
    padding: 6px 8px calc(6px + var(--safe-bottom));
    gap: 6px;
    flex-shrink: 0;
    z-index: 40;
    box-shadow: 0 -2px 10px rgba(15, 23, 42, 0.05);
  }
  .mobile-nav button {
    flex: 1;
    flex-direction: column;
    gap: 2px;
    padding: 6px 4px;
    min-height: 48px;
    font-size: 11px;
    background: transparent;
    border-color: transparent;
    color: var(--text-muted);
    box-shadow: none;
  }
  .mobile-nav button.active {
    background: var(--primary-soft);
    border-color: var(--primary-border);
    color: var(--primary-text);
  }
  .mobile-nav .nav-ico { font-size: 16px; line-height: 1; }

  /* =========================================================================
     TOAST BANNER
     ========================================================================= */
  #toastBanner {
    position: fixed;
    top: 70px;
    left: 50%;
    transform: translateX(-50%) translateY(-16px);
    background: #1e293b;
    border-left: 4px solid var(--primary);
    color: #ffffff;
    padding: 9px 16px;
    border-radius: 10px;
    font-size: 12.5px;
    font-weight: 600;
    box-shadow: var(--shadow-lg);
    opacity: 0;
    pointer-events: none;
    transition: all 0.22s ease;
    z-index: 2500;
    max-width: calc(100vw - 32px);
    text-align: center;
  }
  #toastBanner.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }

  /* =========================================================================
     MODALS
     ========================================================================= */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.52);
    backdrop-filter: blur(4px);
    z-index: 1000;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: var(--bg-panel);
    border: 1px solid var(--border);
    border-top: 3px solid var(--primary);
    border-radius: 14px;
    width: 100%;
    max-width: 760px;
    max-height: 90dvh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    box-shadow: var(--shadow-lg);
  }
  .modal-sm { max-width: 470px; }
  .modal-header {
    padding: 14px 18px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    font-weight: 800;
    font-size: 14.5px;
    color: var(--text-main);
    background: #ffffff;
  }
  .modal-body {
    padding: 16px 18px;
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
    display: flex;
    flex-direction: column;
    gap: 14px;
    background: #ffffff;
  }
  .modal-footer {
    padding: 12px 18px calc(12px + var(--safe-bottom));
    border-top: 1px solid var(--border);
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 8px;
    background: var(--bg-panel-alt);
  }

  .inspector-grid { display: grid; gap: 14px; }
  .inspector-grid.mode-a3 {
    grid-template-columns: 1fr;
    max-width: 400px;
    margin: 0 auto;
    width: 100%;
  }
  .inspector-grid.mode-a4 {
    grid-template-columns: 1fr 1fr;
    max-width: 540px;
    margin: 0 auto;
    width: 100%;
  }
  .sheet-card {
    background: var(--bg-panel-alt);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }
  .sheet-card canvas {
    width: 100%;
    height: auto;
    border-radius: 4px;
    background: #fff;
    border: 1px solid #cbd5e1;
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.08);
  }
  .sheet-meta {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    font-size: 12px;
    font-weight: 600;
    flex-wrap: wrap;
  }

  .progress-bar-wrap {
    width: 100%;
    height: 10px;
    background: #e2e8f0;
    border-radius: 999px;
    overflow: hidden;
  }
  .progress-bar-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, var(--primary), #ef4444);
    transition: width 0.1s linear;
  }

  .info-tip {
    background: var(--primary-soft);
    border: 1px solid var(--primary-border);
    color: #991b1b;
    border-radius: 9px;
    padding: 10px 12px;
    font-size: 12px;
    line-height: 1.5;
  }
  .warn-note {
    background: var(--warning-soft);
    border: 1px solid var(--warning-border);
    color: var(--warning);
    border-radius: 9px;
    padding: 10px 12px;
    font-size: 12px;
    line-height: 1.5;
  }

  .action-sheet-list {
    display: flex;
    flex-direction: column;
    gap: 9px;
  }
  .action-sheet-list button {
    width: 100%;
    justify-content: flex-start;
    padding: 12px 14px;
    min-height: 46px;
    font-size: 13.5px;
    text-align: left;
  }

  /* =========================================================================
     DIRECT FIT-TO-PAGE PRINT CONTAINER (HIDDEN ON SCREEN, CLEAN ON PRINT)
     ========================================================================= */
  #printArea { display: none; }

  @media print {
    * { -webkit-print-color-adjust: exact !important; print-color-adjust: exact !important; }
    html, body {
      height: auto !important;
      overflow: visible !important;
      background: #ffffff !important;
      margin: 0 !important;
      padding: 0 !important;
    }
    body > *:not(#printArea) {
      display: none !important;
    }
    #printArea {
      display: block !important;
      width: 100% !important;
      margin: 0 !important;
      padding: 0 !important;
    }
    .print-page {
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      page-break-after: always;
      break-after: page;
      overflow: hidden;
      background: #ffffff;
    }
    .print-page:last-child {
      page-break-after: auto;
      break-after: auto;
    }
    .print-page img {
      max-width: 100%;
      max-height: 100%;
      width: 100%;
      height: 100%;
      object-fit: contain;
      display: block;
    }
  }

  /* =========================================================================
     RESPONSIVE BREAKPOINTS (TABLET & MOBILE)
     ========================================================================= */
  @media (max-width: 1180px) {
    .desktop-actions { display: none; }
    .tablet-only-btn { display: inline-flex; }
    aside {
      position: fixed;
      top: 0;
      bottom: 0;
      left: 0;
      width: min(370px, 88vw);
      transform: translateX(-105%);
      transition: transform 0.22s ease;
      box-shadow: 12px 0 32px rgba(15, 23, 42, 0.2);
      padding-top: calc(14px + var(--safe-top));
      padding-bottom: calc(20px + var(--safe-bottom));
    }
    aside.drawer-open { transform: translateX(0); }
    .sidebar-drawer-header { display: flex; }
  }

  @media (max-width: 768px) {
    .badge-offline { display: none; }
    .tablet-only-btn { display: none; }
    .brand span.brand-text { font-size: 14px; }
    .code-input-wrap { padding: 0 8px; height: 34px; }
    .code-input-wrap label { display: none; }
    .code-input-wrap input { width: 88px; font-size: 12.5px; }

    aside {
      position: static;
      width: 100%;
      flex: 1;
      transform: none !important;
      border-right: none;
      box-shadow: none;
      display: none;
      padding: 12px 12px 24px;
    }
    body.mobile-tab-settings aside { display: flex; }
    body.mobile-tab-settings main { display: none; }
    .sidebar-drawer-header { display: none; }
    .sidebar-backdrop { display: none !important; }

    .mobile-nav { display: flex; }

    .bottom-pills {
      flex-direction: column;
      align-items: stretch;
      bottom: 8px;
      left: 8px;
      right: 8px;
      gap: 6px;
    }
    .hint-pill { display: none; }
    .hover-pill { font-size: 11.5px; padding: 6px 10px; }

    .inspector-grid.mode-a4 { grid-template-columns: 1fr; }
    button, .btn { min-height: 40px; }
    input[type="number"], input[type="text"], input[type="password"], select { min-height: 40px; font-size: 14px; }
  }
</style>
</head>
<body class="mobile-tab-canvas">

<!-- Toast Banner -->
<div id="toastBanner"></div>

<!-- Direct Print Output Area (Hidden on Screen) -->
<div id="printArea"></div>

<!-- Passcode Lock Screen -->
<div id="lockScreen">
  <div class="lock-card">
    <div class="lock-icon">🔒</div>
    <h2 style="font-size:18px; font-weight:800; margin-bottom:6px;">โปรแกรมถูกล็อกรหัสผ่าน</h2>
    <p style="font-size:12.5px; color:var(--text-muted); margin-bottom:18px;">กรอกรหัสผ่านฝ่ายโค้ดเพื่อเข้าใช้งานระบบแบ่งภาพแปรอักษร</p>
    <div class="field" style="text-align:left; margin-bottom:12px;">
      <input type="password" id="unlockInput" placeholder="กรอกรหัสผ่าน..." onkeydown="if(event.key==='Enter') attemptUnlock()" />
    </div>
    <p id="unlockError" style="color:var(--danger); font-size:12px; font-weight:600; min-height:18px; margin-bottom:8px;"></p>
    <button class="btn-primary" style="width:100%; min-height:44px;" onclick="attemptUnlock()">ปลดล็อกเข้าใช้งาน</button>
  </div>
</div>

<!-- Top Header -->
<header id="appHeader">
  <div class="header-left">
    <button class="btn-sm tablet-only-btn" onclick="toggleTabletDrawer()" title="เปิด/ปิดแถบตั้งค่า">☰ ตั้งค่า</button>
    <div class="brand">
      <span class="brand-mark">▦</span>
      <span class="brand-text">Card Stunt Slicer</span>
      <span class="badge-offline">OFFLINE • 100% LOCAL</span>
    </div>
  </div>

  <div class="header-controls">
    <div class="code-input-wrap" title="ชื่อรหัสโค้ดภาพ ใช้ตั้งชื่อไฟล์ หัวกระดาษ และรหัสขอบตัด">
      <label>รหัสโค้ด:</label>
      <input type="text" id="codeNameInput" value="CODE_01" placeholder="CODE_01" />
    </div>

    <!-- Tablet quick export menu -->
    <button class="btn-sm tablet-only-btn btn-primary" onclick="openMobileActionsModal()">🖨️ ปริ้น / ส่งออก</button>

    <!-- Desktop full action buttons -->
    <div class="desktop-actions">
      <button class="btn-sm" onclick="saveProjectJSON()" title="บันทึกไฟล์โปรเจกต์ไว้แก้ไขภายหลัง (Ctrl+S)">💾 บันทึก</button>
      <button class="btn-sm" onclick="document.getElementById('loadProjectInput').click()" title="เปิดไฟล์โปรเจกต์ที่บันทึกไว้">📂 เปิดงาน</button>
      <button class="btn-sm" id="securityBtn" onclick="openSecurityModal()" title="ตั้งรหัสผ่านป้องกันคนแอบเปิดโปรแกรม">🔓 ล็อก</button>
      <div class="divider-v"></div>
      <button class="btn-sm" id="btnExportClean" onclick="exportCleanMasterPNG()" disabled title="ส่งออกภาพต้นฉบับตัดสัดส่วนพอดีอัฒจันทร์ (ไม่มีเส้นตาราง)">🖼️ ต้นฉบับ</button>
      <button class="btn-sm" id="btnExportManuscript" onclick="exportManuscriptPNG()" disabled title="ส่งออกผังแม่บทพร้อมเส้นตาราง เลขช่อง และลายน้ำ">🗺️ Manuscript</button>
      <button class="btn-soft-red btn-sm" id="btnOpenDirectPrint" onclick="openDirectPrintModal()" disabled title="สั่งปริ้นตรงหรือบันทึก PDF แบบ Fit to Page">🖨️ ปริ้น Fit to Page</button>
      <button class="btn-primary btn-sm" id="btnOpenZipExport" onclick="openZipExportModal()" disabled title="หั่นภาพเป็นแผ่นย่อยทั้งหมดรวมเป็นไฟล์ .ZIP">📦 ส่งออก .ZIP</button>
    </div>

    <input type="file" id="loadProjectInput" accept=".json" style="display:none" onchange="loadProjectJSON(event)" />
  </div>
</header>

<!-- Main Workspace -->
<div class="workspace" id="appWorkspace">
  <div class="sidebar-backdrop" id="sidebarBackdrop" onclick="closeTabletDrawer()"></div>

  <!-- Control Panel -->
  <aside id="controlSidebar">
    <div class="sidebar-drawer-header">
      <span>⚙️ ตั้งค่าผัง & รูปภาพ</span>
      <button class="btn-sm" onclick="closeTabletDrawer()">✕ ปิด</button>
    </div>

    <!-- 1. Image Upload & Adjustments -->
    <div class="section">
      <div class="section-title">
        <span class="section-title-left"><span class="step-dot">1</span> ภาพต้นฉบับ & การจัดวาง</span>
        <span id="imgDimBadge" style="font-family:var(--font-mono); font-size:10.5px; color:var(--text-muted);">ยังไม่มีภาพ</span>
      </div>

      <div class="dropzone" id="dropzone" onclick="document.getElementById('imageInput').click()">
        <p>คลิกหรือลากรูปภาพมาวางที่นี่</p>
        <span>รองรับ PNG, JPG, WEBP • ประมวลผลในเครื่อง 100%</span>
      </div>
      <input type="file" id="imageInput" accept="image/*" style="display:none" onchange="handleImageFile(event.target.files[0]); event.target.value='';" />

      <!-- Real-world DPI check badge -->
      <div class="dpi-pill" id="dpiBadge">
        <span id="dpiBadgeText">ความละเอียดภาพ</span>
        <span id="dpiBadgeVal" style="font-family:var(--font-mono);"></span>
      </div>

      <div class="row-3">
        <button class="btn-sm btn-active" id="fitMode_fit" onclick="setFitMode('fit')">Fit พอดี</button>
        <button class="btn-sm" id="fitMode_fill" onclick="setFitMode('fill')">Fill เต็ม</button>
        <button class="btn-sm" id="fitMode_stretch" onclick="setFitMode('stretch')">Stretch ยืด</button>
      </div>

      <div class="row-2">
        <div class="field">
          <label>ซูมรูปภาพ <span id="imgZoomVal">100%</span></label>
          <input type="range" id="imgZoomSlider" min="20" max="300" value="100" oninput="updateImageTransform()" />
        </div>
        <div class="field">
          <label>สีพื้นหลังขอบว่าง</label>
          <input type="color" id="bgColorInput" value="#ffffff" oninput="renderCanvas()" />
        </div>
      </div>

      <div class="row-3">
        <button class="btn-sm" onclick="rotateImage(-90)" title="หมุนภาพทวนเข็ม 90°">↺ หมุนซ้าย</button>
        <button class="btn-sm" onclick="rotateImage(90)" title="หมุนภาพตามเข็ม 90°">↻ หมุนขวา</button>
        <button class="btn-sm" id="btnFlipH" onclick="toggleFlipH()" title="กลับด้านซ้าย-ขวา">⇄ กลับด้าน</button>
      </div>

      <details class="sub-panel">
        <summary>🎨 ปรับสี / สว่าง / คอนทราสต์ (สู้แดดกลางแจ้ง)</summary>
        <div class="sub-panel-body">
          <div class="field">
            <label>ความสว่าง (Brightness) <span id="brightVal">100%</span></label>
            <input type="range" id="brightSlider" min="50" max="160" value="100" oninput="updateImageFilters()" />
          </div>
          <div class="field">
            <label>ความต่างสี (Contrast) <span id="contrastVal">100%</span></label>
            <input type="range" id="contrastSlider" min="50" max="180" value="100" oninput="updateImageFilters()" />
          </div>
          <div class="field">
            <label>ความสดสี (Saturation) <span id="satVal">100%</span></label>
            <input type="range" id="satSlider" min="0" max="200" value="100" oninput="updateImageFilters()" />
          </div>
          <button class="btn-sm" onclick="resetImageFilters()">↺ รีเซ็ตค่าสี</button>
        </div>
      </details>

      <div class="row-2">
        <button class="btn-sm" onclick="resetImageTransform()">↺ รีเซ็ตตำแหน่งภาพ</button>
        <button class="btn-sm" id="toggleDragTargetBtn" onclick="toggleDragTarget()">✋ โหมด: เลื่อนผัง</button>
      </div>
    </div>

    <!-- 2. Grid & Paper Geometry -->
    <div class="section">
      <div class="section-title">
        <span class="section-title-left"><span class="step-dot">2</span> โครงสร้างอัฒจันทร์ & กระดาษ</span>
        <span style="font-size:10.5px; color:var(--text-muted); font-family:var(--font-mono);">420×594 มม.</span>
      </div>

      <div class="row-2">
        <div class="field">
          <label>จำนวนหลัก (Columns)</label>
          <input type="number" id="colsInput" min="1" max="120" value="20" oninput="onGridInputLive()" onchange="onGridInputCommit()" />
        </div>
        <div class="field">
          <label>จำนวนแถว (Rows)</label>
          <input type="number" id="rowsInput" min="1" max="80" value="12" oninput="onGridInputLive()" onchange="onGridInputCommit()" />
        </div>
      </div>

      <div class="field">
        <label>รูปแบบกระดาษต่อ 1 เพลต (น้อง 1 คน)</label>
        <div class="row-2">
          <button class="btn-sm btn-active" id="paper_A3" onclick="setPaperMode('A3')">A3 แนวนอน (2 แผ่น)</button>
          <button class="btn-sm" id="paper_A4" onclick="setPaperMode('A4')">A4 แนวตั้ง (4 แผ่น)</button>
        </div>
      </div>

      <div class="row-2">
        <div class="field">
          <label>ชื่อแถว (Row Label)</label>
          <select id="rowLabelType" onchange="renderCanvas()">
            <option value="ALPHA">ตัวอักษร (A, B, C...)</option>
            <option value="NUM">ตัวเลข (1, 2, 3...)</option>
          </select>
        </div>
        <div class="field">
          <label>ทิศทางนับแถว</label>
          <select id="rowDir" onchange="renderCanvas()">
            <option value="B2T">ล่างขึ้นบน (หน้า→หลัง)</option>
            <option value="T2B">บนลงล่าง (หลัง→หน้า)</option>
          </select>
        </div>
      </div>

      <div class="field">
        <label>ทิศทางนับหลัก (ซ้าย–ขวา)</label>
        <select id="colDir" onchange="renderCanvas()">
          <option value="L2R">ซ้ายไปขวา (หลัก 1 → N)</option>
          <option value="R2L">ขวาไปซ้าย (หลัก N → 1)</option>
        </select>
      </div>

      <div class="stats-grid">
        <div class="stat-item">
          <span>ขนาดพื้นที่จริง</span>
          <strong id="statPhysical">8.40 × 7.13 ม.</strong>
        </div>
        <div class="stat-item">
          <span>จำนวนเพลต (คน)</span>
          <strong id="statPlates">240 เพลต</strong>
        </div>
        <div class="stat-item">
          <span>กระดาษที่ต้องปริ้นรวม</span>
          <strong id="statSheets">480 แผ่น A3</strong>
        </div>
        <div class="stat-item">
          <span>ขนาดกระดาษย่อย</span>
          <strong id="statSubDim">420 × 297 มม.</strong>
        </div>
      </div>
    </div>

    <!-- 3. Print Margin & Crop Marks (Fit to Page Safe Mode) -->
    <div class="section">
      <div class="section-title">
        <span class="section-title-left"><span class="step-dot">3</span> ตั้งค่าปริ้น Fit to Page & ตัดขอบ</span>
      </div>

      <div class="field">
        <label>ระยะเว้นขอบขาวกันล้ำกระดาษ (Safe Margin)</label>
        <select id="printMarginSelect" onchange="onPrintMarginChange()">
          <option value="6" selected>เว้นขอบขาว 6 มม. + มาร์คตัดขอบ (แนะนำ • กด Fit to Page)</option>
          <option value="10">เว้นขอบขาว 10 มม. + มาร์คตัดขอบ (จับตัดขอบง่ายขึ้น)</option>
          <option value="0">เต็มแผ่น 0 มม. (ให้เครื่องปริ้นย่อ Fit to Page เอง)</option>
        </select>
      </div>

      <label class="checkbox-row" id="cropMarksRow">
        <input type="checkbox" id="includeCropMarks" checked />
        <span>ใส่เส้นมาร์คตัดขอบ 4 มุม (ไม่ทับภาพ)</span>
      </label>

      <label class="checkbox-row" id="trimLabelRow">
        <input type="checkbox" id="includeTrimLabel" checked />
        <span>พิมพ์รหัสช่อง & ทิศด้านบนไว้ในขอบขาว (ตัดทิ้งได้)</span>
      </label>

      <div class="info-tip">
        ✂️ <strong>เคล็ดลับสั่งปริ้น:</strong> ตั้งค่าเครื่องปริ้นเป็น <strong>Fit to Page / พอดีหน้ากระดาษ</strong> เสมอ ภาพจะไม่ล้ำขอบและสัดส่วนตรงกันทุกแผ่น จากนั้นตัดขอบขาวตามเส้นมาร์คได้เลย
      </div>
    </div>

    <!-- 4. Display & Manuscript Watermark -->
    <div class="section">
      <div class="section-title">
        <span class="section-title-left"><span class="step-dot">4</span> เส้นตาราง & ลายน้ำกันรั่ว</span>
      </div>

      <label class="checkbox-row">
        <input type="checkbox" id="showPlateGrid" checked onchange="renderCanvas()" />
        <span>แสดงเส้นแบ่งเพลตน้องแต่ละคน (เส้นทึบ)</span>
      </label>

      <label class="checkbox-row">
        <input type="checkbox" id="showSubGrid" checked onchange="renderCanvas()" />
        <span>แสดงเส้นประรอยต่อกระดาษย่อย (A3/A4)</span>
      </label>

      <label class="checkbox-row">
        <input type="checkbox" id="showCellLabels" checked onchange="renderCanvas()" />
        <span>แสดงรหัสช่องบนผังและภาพ Manuscript</span>
      </label>

      <div class="field" style="margin-top:2px;">
        <label>ลายน้ำกันภาพรั่วบน Manuscript (.PNG)</label>
        <input type="text" id="watermarkInput" value="CONFIDENTIAL - ฝ่ายโค้ดเท่านั้น" placeholder="เว้นว่างหากไม่ต้องการลายน้ำ" oninput="renderCanvas()" />
      </div>

      <label class="checkbox-row">
        <input type="checkbox" id="previewWatermark" onchange="renderCanvas()" />
        <span>แสดงตัวอย่างลายน้ำบนหน้าจอทำงาน</span>
      </label>
    </div>
  </aside>

  <!-- Center Canvas Viewport -->
  <main>
    <div class="viewport-toolbar">
      <button class="btn-sm" onclick="fitViewportToScreen()" title="จัดผังให้พอดีหน้าจอ (กด 0)">⛶ Fit</button>
      <button class="btn-sm" onclick="stepViewZoom(0.8)" aria-label="ซูมออก">−</button>
      <span id="zoomReadout">100%</span>
      <button class="btn-sm" onclick="stepViewZoom(1.25)" aria-label="ซูมเข้า">+</button>
      <div class="divider-v"></div>
      <button class="btn-sm btn-active" id="vpModePan" onclick="setDragTarget('view')">✋ เลื่อนผัง</button>
      <button class="btn-sm" id="vpModeImg" onclick="setDragTarget('image')" disabled>🖼️ ขยับภาพ</button>
      <button class="btn-sm" id="vpCleanPreview" onclick="toggleCleanPreview()" title="ซ่อนเส้นตารางชั่วคราวเพื่อดูภาพจริง">👁️ ดูภาพจริง</button>
      <div class="divider-v"></div>
      <div class="quick-jump-wrap" title="พิมพ์รหัสเพลต เช่น A-05 เพื่อค้นหาและซูมทันที">
        <input type="text" id="plateJumpInput" placeholder="เช่น A-05" onkeydown="if(event.key==='Enter') jumpToPlate()" />
        <button class="btn-primary btn-sm" onclick="jumpToPlate()">หา</button>
      </div>
    </div>

    <div id="canvasWrap">
      <canvas id="mainCanvas"></canvas>
    </div>

    <div class="bottom-pills">
      <div class="hover-pill" id="hoverPill">
        <span>แตะหรือคลิกที่เพลตบนผัง เพื่อดูแผ่นย่อย สั่งปริ้น Fit to Page หรือโหลดแยกแผ่น</span>
      </div>
      <div class="hint-pill">
        Scroll / จีบนิ้วเพื่อซูม • กด Space ค้าง + ลากเพื่อเลื่อนผัง
      </div>
    </div>
  </main>
</div>

<!-- Mobile Bottom Navigation -->
<nav class="mobile-nav" id="mobileNav">
  <button class="active" id="navTabCanvas" onclick="switchMobileTab('canvas')">
    <span class="nav-ico">▦</span>
    <span>ผังแปรอักษร</span>
  </button>
  <button id="navTabSettings" onclick="switchMobileTab('settings')">
    <span class="nav-ico">⚙️</span>
    <span>ตั้งค่า & รูปภาพ</span>
  </button>
  <button onclick="openMobileActionsModal()">
    <span class="nav-ico">🖨️</span>
    <span>ปริ้น & ส่งออก</span>
  </button>
</nav>

<!-- Mobile / Tablet Actions & Export Sheet Modal -->
<div class="modal-backdrop" id="mobileActionsModal" onclick="if(event.target===this) closeModal('mobileActionsModal')">
  <div class="modal modal-sm">
    <div class="modal-header">
      <span>🖨️ สั่งปริ้น ส่งออกไฟล์ & โปรเจกต์</span>
      <button class="btn-sm" onclick="closeModal('mobileActionsModal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="action-sheet-list">
        <button class="btn-primary" id="mBtnOpenDirectPrint" disabled onclick="closeModal('mobileActionsModal'); openDirectPrintModal();">
          🖨️ สั่งปริ้น / บันทึก PDF (Fit to Page)
        </button>
        <button class="btn-dark" id="mBtnOpenZipExport" disabled onclick="closeModal('mobileActionsModal'); openZipExportModal();">
          📦 ส่งออกชิ้นส่วนกระดาษทั้งหมด (.ZIP)
        </button>
        <button id="mBtnExportManuscript" disabled onclick="closeModal('mobileActionsModal'); exportManuscriptPNG();">
          🗺️ ดาวน์โหลดผังแม่บท Manuscript (.PNG)
        </button>
        <button id="mBtnExportClean" disabled onclick="closeModal('mobileActionsModal'); exportCleanMasterPNG();">
          🖼️ ดาวน์โหลดภาพต้นฉบับตัดสัดส่วน (.PNG)
        </button>
        <hr style="border:none; border-top:1px solid var(--border); margin:2px 0;" />
        <button onclick="closeModal('mobileActionsModal'); saveProjectJSON();">
          💾 บันทึกไฟล์โปรเจกต์ (.JSON)
        </button>
        <button onclick="closeModal('mobileActionsModal'); document.getElementById('loadProjectInput').click();">
          📂 เปิดไฟล์โปรเจกต์ (.JSON)
        </button>
        <button id="mSecurityBtn" onclick="closeModal('mobileActionsModal'); openSecurityModal();">
          🔓 ตั้งรหัสผ่านล็อกโปรแกรม
        </button>
      </div>
    </div>
  </div>
</div>

<!-- Plate Inspector Modal -->
<div class="modal-backdrop" id="inspectorModal" onclick="if(event.target===this) closeModal('inspectorModal')">
  <div class="modal">
    <div class="modal-header">
      <span id="inspectorTitle">ตรวจสอบเพลต</span>
      <button class="btn-sm" onclick="closeModal('inspectorModal')">✕ ปิด</button>
    </div>
    <div class="modal-body">
      <p id="inspectorSubtitle" style="font-size:12.5px; color:var(--text-muted); line-height:1.5;"></p>
      <div id="inspectorGrid" class="inspector-grid"></div>
    </div>
    <div class="modal-footer">
      <button class="btn-primary" id="inspectorPrintBtn" style="margin-right:auto;">🖨️ ปริ้นเพลตนี้ (Fit to Page)</button>
      <button class="btn-dark" id="inspectorDownloadZipBtn">📦 โหลดครบทุกแผ่น (.ZIP)</button>
      <button onclick="closeModal('inspectorModal')">ปิด</button>
    </div>
  </div>
</div>

<!-- Direct Fit-to-Page Print Modal -->
<div class="modal-backdrop" id="directPrintModal" onclick="if(event.target===this && !state.isExporting) closeModal('directPrintModal')">
  <div class="modal modal-sm">
    <div class="modal-header">
      <span>🖨️ สั่งปริ้น / บันทึก PDF (Fit to Page)</span>
      <button class="btn-sm" id="closePrintModalBtn" onclick="closeModal('directPrintModal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="info-tip">
        <strong>ตั้งค่าหน้าต่างปริ้นเตอร์ให้เป๊ะ 100%:</strong><br />
        1. เลือกขนาดกระดาษเป็น <strong id="printPaperHint">A3 แนวนอน</strong><br />
        2. เลือก Scale เป็น <strong>Fit to printable area / พอดีหน้ากระดาษ</strong><br />
        3. ปริ้นเสร็จแล้วค่อยใช้คัตเตอร์ตัดขอบขาวออกตามเส้นมาร์ค
      </div>

      <div class="field">
        <label>เลือกขอบเขตที่ต้องการสั่งปริ้น</label>
        <select id="printRowScope" onchange="updatePrintSummary()"></select>
      </div>

      <div class="field">
        <label>ความละเอียดภาพสำหรับส่งเข้าเครื่องปริ้น</label>
        <select id="printDPI">
          <option value="150" selected>150 DPI (แนะนำ • โหลดหน้าต่างปริ้นเร็วและคมชัด)</option>
          <option value="200">200 DPI (คมชัดสูงขึ้น)</option>
          <option value="300">300 DPI (สูงสุด • เหมาะสำหรับปริ้นทีละ 1 แถว)</option>
        </select>
      </div>

      <div style="background:var(--bg-panel-alt); border:1px solid var(--border); border-radius:8px; padding:10px; font-size:12px; color:var(--text-main);" id="printSummaryText">
        พร้อมเตรียมหน้ากระดาษ...
      </div>

      <div class="warn-note" id="printLargeWarn" style="display:none;">
        ⚠️ จำนวนหน้าเกิน 80 หน้า เบราว์เซอร์อาจใช้เวลาสร้างหน้าต่างปริ้นนาน แนะนำให้เลือกสั่งปริ้น <strong>ทีละแถว</strong> หรือส่งออกเป็น <strong>.ZIP</strong> แทนครับ
      </div>

      <div id="printProgressArea" style="display:none; flex-direction:column; gap:6px;">
        <div style="display:flex; justify-content:space-between; font-size:12px;">
          <span id="printProgressLabel">กำลังเตรียมหน้ากระดาษ...</span>
          <span id="printProgressPct" style="font-family:var(--font-mono); font-weight:700;">0%</span>
        </div>
        <div class="progress-bar-wrap">
          <div class="progress-bar-fill" id="printProgressFill"></div>
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button id="cancelPrintBtn" onclick="onCancelPrintClick()">ยกเลิก</button>
      <button class="btn-primary" id="startPrintBtn" onclick="runDirectPrint()">🖨️ เปิดหน้าต่างปริ้น (Fit to Page)</button>
    </div>
  </div>
</div>

<!-- Batch ZIP Export Modal -->
<div class="modal-backdrop" id="zipExportModal" onclick="if(event.target===this && !state.isExporting) closeModal('zipExportModal')">
  <div class="modal modal-sm">
    <div class="modal-header">
      <span>📦 ส่งออกชิ้นส่วนกระดาษ (.ZIP)</span>
      <button class="btn-sm" id="closeZipModalBtn" onclick="closeModal('zipExportModal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="field">
        <label>ขอบเขตแถวที่ต้องการส่งออก</label>
        <select id="exportRowScope" onchange="updateZipSummary()"></select>
      </div>

      <div class="row-2">
        <div class="field">
          <label>นามสกุลไฟล์ภาพ</label>
          <select id="exportFormat">
            <option value="png">PNG (คมชัดสูงสุด ไม่บีบอัด)</option>
            <option value="jpeg">JPG (ไฟล์เล็ก ประหยัดพื้นที่)</option>
          </select>
        </div>
        <div class="field">
          <label>ความละเอียด (DPI)</label>
          <select id="exportDPI">
            <option value="150">150 DPI (แนะนำ • เร็วและคมชัด)</option>
            <option value="300">300 DPI (สูงสุดสำหรับโรงพิมพ์)</option>
          </select>
        </div>
      </div>

      <div class="field">
        <label>การจัดโฟลเดอร์ภายใน ZIP</label>
        <select id="exportFolderMode">
          <option value="byRow">แยกโฟลเดอร์ตามแถว (เช่น Row_A / CODE_01_A-01_1_บน.png)</option>
          <option value="flat">รวมทุกไฟล์ไว้ในโฟลเดอร์เดียว (เรียงตามลำดับแจก)</option>
        </select>
      </div>

      <div style="background:var(--bg-panel-alt); border:1px solid var(--border); border-radius:8px; padding:10px; font-size:12px; color:var(--text-main); line-height:1.5;" id="exportSummaryText">
        พร้อมสร้างไฟล์...
      </div>

      <div class="warn-note" id="exportLargeWarn" style="display:none;">
        ⚠️ จำนวนแผ่นมีมากกว่า 800 แผ่น แนะนำให้เลือกความละเอียด <strong>150 DPI</strong> หรือไฟล์ <strong>JPG</strong> หรือแบ่งส่งออกทีละแถวเพื่อความรวดเร็ว
      </div>

      <div id="exportProgressArea" style="display:none; flex-direction:column; gap:6px;">
        <div style="display:flex; justify-content:space-between; font-size:12px;">
          <span id="exportProgressLabel">กำลังประมวลผล...</span>
          <span id="exportProgressPct" style="font-family:var(--font-mono); font-weight:700;">0%</span>
        </div>
        <div class="progress-bar-wrap">
          <div class="progress-bar-fill" id="exportProgressFill"></div>
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button id="cancelZipBtn" onclick="onCancelZipClick()">ยกเลิก</button>
      <button class="btn-primary" id="startZipBtn" onclick="runBatchZipExport()">📦 เริ่มสร้างและดาวน์โหลด .ZIP</button>
    </div>
  </div>
</div>

<!-- Security / Passcode Modal -->
<div class="modal-backdrop" id="securityModal" onclick="if(event.target===this) closeModal('securityModal')">
  <div class="modal modal-sm">
    <div class="modal-header">
      <span>🔒 ตั้งค่ารหัสผ่านล็อกโปรแกรม</span>
      <button class="btn-sm" onclick="closeModal('securityModal')">✕</button>
    </div>
    <div class="modal-body">
      <p style="font-size:12.5px; color:var(--text-muted); line-height:1.5;">
        ตั้งรหัสผ่านป้องกันคนอื่นแอบเปิดโปรแกรมดูโค้ดภาพบนอุปกรณ์นี้ (ข้อมูลรหัสผ่านเข้ารหัส SHA-256 เก็บในเครื่องนี้เท่านั้น)
      </p>
      <div class="field">
        <label>รหัสผ่านใหม่ (เว้นว่างหากต้องการยกเลิกการล็อก)</label>
        <input type="password" id="newPasscodeInput" placeholder="ตั้งรหัสผ่าน..." />
      </div>
      <div class="field">
        <label>ยืนยันรหัสผ่านอีกครั้ง</label>
        <input type="password" id="confirmPasscodeInput" placeholder="กรอกรหัสผ่านอีกครั้ง..." onkeydown="if(event.key==='Enter') savePasscodeSetting()" />
      </div>
      <p id="securityMsg" style="font-size:12px; font-weight:600; color:var(--danger); min-height:16px;"></p>
    </div>
    <div class="modal-footer">
      <button id="lockNowBtn" class="btn-soft-red" style="display:none; margin-right:auto;" onclick="lockAppNow()">🔒 ล็อกหน้าจอทันที</button>
      <button onclick="closeModal('securityModal')">ปิด</button>
      <button class="btn-primary" onclick="savePasscodeSetting()">บันทึกรหัสผ่าน</button>
    </div>
  </div>
</div>

<script>
// ============================================================================
// TOAST NOTIFICATION HELPER
// ============================================================================
let toastTimer = null;
function showToast(msg) {
  const el = document.getElementById('toastBanner');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 2800);
}

// ============================================================================
// PURE-JS ZERO-DEPENDENCY PKZIP BUILDER (100% OFFLINE + REAL TIMESTAMPS)
// ============================================================================
const CRC32_TABLE = (() => {
  const t = new Uint32Array(256);
  for (let i = 0; i < 256; i++) {
    let c = i;
    for (let k = 0; k < 8; k++) c = (c & 1) ? (0xedb88320 ^ (c >>> 1)) : (c >>> 1);
    t[i] = c >>> 0;
  }
  return t;
})();

function crc32(bytes) {
  let c = 0xffffffff;
  for (let i = 0; i < bytes.length; i++) {
    c = CRC32_TABLE[(c ^ bytes[i]) & 0xff] ^ (c >>> 8);
  }
  return (c ^ 0xffffffff) >>> 0;
}

function getDosDateTime(date = new Date()) {
  const year = Math.max(1980, date.getFullYear());
  const dosDate = ((year - 1980) << 9) | ((date.getMonth() + 1) << 5) | date.getDate();
  const dosTime = (date.getHours() << 11) | (date.getMinutes() << 5) | (date.getSeconds() >> 1);
  return { dosDate, dosTime };
}

class PureZipBuilder {
  constructor() {
    this.files = [];
    this.offset = 0;
    this.encoder = new TextEncoder();
    this.dosDT = getDosDateTime();
  }
  addFile(filename, uint8Data) {
    const nameBytes = this.encoder.encode(filename);
    const checksum = crc32(uint8Data);
    const size = uint8Data.length;

    const localHeader = new Uint8Array(30 + nameBytes.length);
    const view = new DataView(localHeader.buffer);
    view.setUint32(0, 0x04034b50, true);
    view.setUint16(4, 20, true);
    view.setUint16(6, 0x0800, true);
    view.setUint16(8, 0, true);
    view.setUint16(10, this.dosDT.dosTime, true);
    view.setUint16(12, this.dosDT.dosDate, true);
    view.setUint32(14, checksum, true);
    view.setUint32(18, size, true);
    view.setUint32(22, size, true);
    view.setUint16(26, nameBytes.length, true);
    view.setUint16(28, 0, true);
    localHeader.set(nameBytes, 30);

    this.files.push({
      nameBytes,
      checksum,
      size,
      localHeaderOffset: this.offset,
      localHeader,
      data: uint8Data
    });

    this.offset += localHeader.length + size;
  }
  buildBlob() {
    const parts = [];
    const cdParts = [];
    let cdSize = 0;

    for (const f of this.files) {
      parts.push(f.localHeader, f.data);

      const cdHeader = new Uint8Array(46 + f.nameBytes.length);
      const view = new DataView(cdHeader.buffer);
      view.setUint32(0, 0x02014b50, true);
      view.setUint16(4, 20, true);
      view.setUint16(6, 20, true);
      view.setUint16(8, 0x0800, true);
      view.setUint16(10, 0, true);
      view.setUint16(12, this.dosDT.dosTime, true);
      view.setUint16(14, this.dosDT.dosDate, true);
      view.setUint32(16, f.checksum, true);
      view.setUint32(20, f.size, true);
      view.setUint32(24, f.size, true);
      view.setUint16(28, f.nameBytes.length, true);
      view.setUint16(30, 0, true);
      view.setUint16(32, 0, true);
      view.setUint16(34, 0, true);
      view.setUint16(36, 0, true);
      view.setUint32(38, 0, true);
      view.setUint32(42, f.localHeaderOffset, true);
      cdHeader.set(f.nameBytes, 46);

      cdParts.push(cdHeader);
      cdSize += cdHeader.length;
    }

    const eocd = new Uint8Array(22);
    const eView = new DataView(eocd.buffer);
    eView.setUint32(0, 0x06054b50, true);
    eView.setUint16(4, 0, true);
    eView.setUint16(6, 0, true);
    eView.setUint16(8, this.files.length, true);
    eView.setUint16(10, this.files.length, true);
    eView.setUint32(12, cdSize, true);
    eView.setUint32(16, this.offset, true);
    eView.setUint16(20, 0, true);

    parts.push(...cdParts, eocd);
    return new Blob(parts, { type: 'application/zip' });
  }
}

// ============================================================================
// APPLICATION STATE & PHYSICAL GEOMETRY
// ============================================================================
const PLATE_W_MM = 420;
const PLATE_H_MM = 594;
const PASSCODE_STORAGE_KEY = 'card_stunt_slicer_passcode_hash_v1';

const state = {
  img: null,
  imgDataUrl: null,
  cols: 20,
  rows: 12,
  paperMode: 'A3',     // 'A3' (2 horizontal sheets) | 'A4' (4 vertical sheets)
  fitMode: 'fit',      // 'fit' | 'fill' | 'stretch'
  imgZoom: 1.0,
  panX: 0,
  panY: 0,
  rotation: 0,         // 0, 90, 180, 270
  flipH: false,
  brightness: 100,
  contrast: 100,
  saturation: 100,
  viewZoom: 1.0,
  viewOffsetX: 0,
  viewOffsetY: 0,
  dragTarget: 'view',  // 'view' | 'image'
  cleanPreview: false, // hide overlays temporarily
  isDragging: false,
  dragStartX: 0,
  dragStartY: 0,
  dragMoved: false,
  spaceDown: false,
  hoverCell: null,
  highlightCell: null,
  isExporting: false,
  cancelExport: false,
  isLocked: false,
  printObjectUrls: []
};

const canvas = document.getElementById('mainCanvas');
const ctx = canvas.getContext('2d');
const canvasWrap = document.getElementById('canvasWrap');

// ============================================================================
// RESPONSIVE NAVIGATION (MOBILE TABS & TABLET DRAWER)
// ============================================================================
function switchMobileTab(tab) {
  document.body.classList.remove('mobile-tab-canvas', 'mobile-tab-settings');
  document.body.classList.add(`mobile-tab-${tab}`);
  document.getElementById('navTabCanvas').classList.toggle('active', tab === 'canvas');
  document.getElementById('navTabSettings').classList.toggle('active', tab === 'settings');
  if (tab === 'canvas') {
    requestAnimationFrame(() => {
      resizeCanvas();
      if (state.viewZoom <= 0) fitViewportToScreen();
    });
  }
}

function toggleTabletDrawer() {
  const sidebar = document.getElementById('controlSidebar');
  const backdrop = document.getElementById('sidebarBackdrop');
  const open = !sidebar.classList.contains('drawer-open');
  sidebar.classList.toggle('drawer-open', open);
  backdrop.classList.toggle('open', open);
}

function closeTabletDrawer() {
  document.getElementById('controlSidebar').classList.remove('drawer-open');
  document.getElementById('sidebarBackdrop').classList.remove('open');
}

function openMobileActionsModal() {
  const hasImg = !!state.img;
  document.getElementById('mBtnOpenDirectPrint').disabled = !hasImg;
  document.getElementById('mBtnOpenZipExport').disabled = !hasImg;
  document.getElementById('mBtnExportManuscript').disabled = !hasImg;
  document.getElementById('mBtnExportClean').disabled = !hasImg;
  document.getElementById('mobileActionsModal').classList.add('open');
}

// ============================================================================
// PASSCODE SECURITY (WITH PURE-JS SHA-256 FALLBACK + INERT LOCK)
// ============================================================================
function pureJsSha256Hex(ascii) {
  const rightRotate = (value, amount) => (value >>> amount) | (value << (32 - amount));
  const mathPow = Math.pow;
  const maxWord = mathPow(2, 32);
  let result = '';
  const words = [];
  const bytes = new TextEncoder().encode(ascii);
  const asciiBitLength = bytes.length * 8;

  const hash = [];
  const k = [];
  let primeCounter = 0;
  const isComposite = {};
  for (let candidate = 2; primeCounter < 64; candidate++) {
    if (!isComposite[candidate]) {
      for (let i = 0; i < 313; i += candidate) isComposite[i] = candidate;
      hash[primeCounter] = (mathPow(candidate, 0.5) * maxWord) | 0;
      k[primeCounter++] = (mathPow(candidate, 1 / 3) * maxWord) | 0;
    }
  }

  const padded = new Uint8Array(bytes.length + 1 + ((64 - ((bytes.length + 9) % 64)) % 64) + 8);
  padded.set(bytes);
  padded[bytes.length] = 0x80;
  const view = new DataView(padded.buffer);
  view.setUint32(padded.length - 8, Math.floor(asciiBitLength / maxWord), false);
  view.setUint32(padded.length - 4, asciiBitLength >>> 0, false);

  for (let i = 0; i < padded.length; i += 4) {
    words.push(view.getUint32(i, false));
  }

  for (let j = 0; j < words.length;) {
    const w = words.slice(j, j += 16);
    const oldHash = hash.slice(0);

    for (let i = 0; i < 64; i++) {
      const w15 = w[i - 15], w2 = w[i - 2];
      const a = hash[0], e = hash[4];
      const temp1 = hash[7]
        + (rightRotate(e, 6) ^ rightRotate(e, 11) ^ rightRotate(e, 25))
        + ((e & hash[5]) ^ ((~e) & hash[6]))
        + k[i]
        + (w[i] = (i < 16) ? w[i] : (
          w[i - 16]
          + (rightRotate(w15, 7) ^ rightRotate(w15, 18) ^ (w15 >>> 3))
          + w[i - 7]
          + (rightRotate(w2, 17) ^ rightRotate(w2, 19) ^ (w2 >>> 10))
        ) | 0);
      const temp2 = (rightRotate(a, 2) ^ rightRotate(a, 13) ^ rightRotate(a, 22))
        + ((a & hash[1]) ^ (a & hash[2]) ^ (hash[1] & hash[2]));

      hash.unshift((temp1 + temp2) | 0);
      hash[4] = (hash[4] + temp1) | 0;
      hash.pop();
    }

    for (let i = 0; i < 8; i++) {
      hash[i] = (hash[i] + oldHash[i]) | 0;
    }
  }

  for (let i = 0; i < 8; i++) {
    for (let j = 3; j + 1; j--) {
      const b = (hash[i] >> (j * 8)) & 255;
      result += ((b < 16) ? '0' : '') + b.toString(16);
    }
  }
  return result;
}

async function sha256Hex(str) {
  try {
    if (window.crypto && window.crypto.subtle) {
      const buf = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(str));
      return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, '0')).join('');
    }
  } catch (e) {}
  return pureJsSha256Hex(str);
}

function setAppLockedState(locked) {
  state.isLocked = locked;
  document.getElementById('lockScreen').classList.toggle('active', locked);
  document.getElementById('appHeader').inert = locked;
  document.getElementById('appWorkspace').inert = locked;
  document.getElementById('mobileNav').inert = locked;
}

function updateSecurityButtons(hasPasscode) {
  const secBtn = document.getElementById('securityBtn');
  const mSecBtn = document.getElementById('mSecurityBtn');
  const lockNowBtn = document.getElementById('lockNowBtn');
  if (hasPasscode) {
    secBtn.textContent = '🔒 ล็อกอยู่';
    mSecBtn.textContent = '🔒 รหัสผ่านเปิดอยู่ (แก้ไข / ล็อกทันที)';
    lockNowBtn.style.display = 'inline-flex';
  } else {
    secBtn.textContent = '🔓 ล็อก';
    mSecBtn.textContent = '🔓 ตั้งรหัสผ่านล็อกโปรแกรม';
    lockNowBtn.style.display = 'none';
  }
}

function initSecurity() {
  let savedHash = null;
  try { savedHash = localStorage.getItem(PASSCODE_STORAGE_KEY); } catch (e) {}
  updateSecurityButtons(!!savedHash);
  if (savedHash) {
    setAppLockedState(true);
    setTimeout(() => document.getElementById('unlockInput').focus(), 100);
  } else {
    setAppLockedState(false);
  }
}

async function attemptUnlock() {
  const val = document.getElementById('unlockInput').value;
  let savedHash = null;
  try { savedHash = localStorage.getItem(PASSCODE_STORAGE_KEY); } catch (e) {}
  if (!savedHash) {
    setAppLockedState(false);
    return;
  }
  const h = await sha256Hex(val);
  if (h === savedHash) {
    setAppLockedState(false);
    document.getElementById('unlockInput').value = '';
    document.getElementById('unlockError').textContent = '';
    fitViewportToScreen();
  } else {
    document.getElementById('unlockError').textContent = 'รหัสผ่านไม่ถูกต้อง กรุณาลองใหม่';
  }
}

function openSecurityModal() {
  document.getElementById('newPasscodeInput').value = '';
  document.getElementById('confirmPasscodeInput').value = '';
  document.getElementById('securityMsg').textContent = '';
  document.getElementById('securityModal').classList.add('open');
  setTimeout(() => document.getElementById('newPasscodeInput').focus(), 50);
}

async function savePasscodeSetting() {
  const p1 = document.getElementById('newPasscodeInput').value.trim();
  const p2 = document.getElementById('confirmPasscodeInput').value.trim();
  const msg = document.getElementById('securityMsg');
  if (p1 !== p2) {
    msg.textContent = 'รหัสผ่านทั้งสองช่องไม่ตรงกัน';
    return;
  }
  try {
    if (!p1) {
      localStorage.removeItem(PASSCODE_STORAGE_KEY);
      updateSecurityButtons(false);
      setAppLockedState(false);
      closeModal('securityModal');
      showToast('ยกเลิกรหัสผ่านล็อกโปรแกรมแล้ว');
      return;
    }
    const h = await sha256Hex(p1);
    localStorage.setItem(PASSCODE_STORAGE_KEY, h);
    updateSecurityButtons(true);
    closeModal('securityModal');
    showToast('บันทึกรหัสผ่านแล้ว (จะมีผลเมื่อเปิดใหม่หรือกดล็อกทันที)');
  } catch (e) {
    msg.textContent = 'เบราว์เซอร์บล็อกการบันทึกค่าในเครื่อง (localStorage)';
  }
}

function lockAppNow() {
  closeModal('securityModal');
  setAppLockedState(true);
  document.getElementById('unlockInput').focus();
}

// ============================================================================
// COORDINATE NAMING HELPERS
// ============================================================================
function indexToAlpha(idx) {
  let s = '';
  let n = Math.max(0, idx);
  while (n >= 0) {
    s = String.fromCharCode((n % 26) + 65) + s;
    n = Math.floor(n / 26) - 1;
  }
  return s;
}

function getRowLabel(visualRowIdx) {
  const type = document.getElementById('rowLabelType').value;
  const dir = document.getElementById('rowDir').value;
  const logicalIdx = dir === 'B2T' ? (state.rows - 1 - visualRowIdx) : visualRowIdx;
  return type === 'ALPHA' ? indexToAlpha(logicalIdx) : String(logicalIdx + 1);
}

function getColLabel(visualColIdx) {
  const dir = document.getElementById('colDir').value;
  const logicalIdx = dir === 'L2R' ? visualColIdx : (state.cols - 1 - visualColIdx);
  return String(logicalIdx + 1).padStart(2, '0');
}

function getPlateCode(visualRowIdx, visualColIdx) {
  return `${getRowLabel(visualRowIdx)}-${getColLabel(visualColIdx)}`;
}

// ============================================================================
// CORE ARTWORK GEOMETRIC PROJECTION (WITH ROTATE, FLIP & COLOR FILTERS)
// ============================================================================
function getEffectiveImageSize() {
  if (!state.img) return { w: 1, h: 1 };
  const swapped = (state.rotation % 180) !== 0;
  return {
    w: swapped ? state.img.naturalHeight : state.img.naturalWidth,
    h: swapped ? state.img.naturalWidth : state.img.naturalHeight
  };
}

function drawArtworkInSubRect(targetCtx, targetW, targetH, subRect) {
  const boardW_mm = state.cols * PLATE_W_MM;
  const boardH_mm = state.rows * PLATE_H_MM;
  const boardAspect = boardW_mm / boardH_mm;

  const W_virt = 1000;
  const H_virt = 1000 / boardAspect;

  const du = subRect.u1 - subRect.u0;
  const dv = subRect.v1 - subRect.v0;

  targetCtx.save();
  targetCtx.imageSmoothingEnabled = true;
  targetCtx.imageSmoothingQuality = 'high';

  targetCtx.scale(targetW / (du * W_virt), targetH / (dv * H_virt));
  targetCtx.translate(-subRect.u0 * W_virt, -subRect.v0 * H_virt);

  // Background fill
  const bgColor = document.getElementById('bgColorInput').value || '#ffffff';
  targetCtx.fillStyle = bgColor;
  targetCtx.fillRect(0, 0, W_virt, H_virt);

  if (state.img) {
    const eff = getEffectiveImageSize();
    const imgAspect = eff.w / eff.h;
    let baseW, baseH;
    if (state.fitMode === 'fit') {
      if (imgAspect > boardAspect) {
        baseW = W_virt;
        baseH = W_virt / imgAspect;
      } else {
        baseH = H_virt;
        baseW = H_virt * imgAspect;
      }
    } else if (state.fitMode === 'fill') {
      if (imgAspect > boardAspect) {
        baseH = H_virt;
        baseW = H_virt * imgAspect;
      } else {
        baseW = W_virt;
        baseH = W_virt / imgAspect;
      }
    } else {
      baseW = W_virt;
      baseH = H_virt;
    }

    const drawW = baseW * state.imgZoom;
    const drawH = baseH * state.imgZoom;
    const cx = W_virt / 2 + state.panX * W_virt;
    const cy = H_virt / 2 + state.panY * H_virt;

    targetCtx.save();
    targetCtx.translate(cx, cy);
    if (state.flipH) targetCtx.scale(-1, 1);

    // Apply brightness/contrast/saturation only when adjusted
    if (state.brightness !== 100 || state.contrast !== 100 || state.saturation !== 100) {
      targetCtx.filter = `brightness(${state.brightness}%) contrast(${state.contrast}%) saturate(${state.saturation}%)`;
    }

    const rad = (state.rotation * Math.PI) / 180;
    const swapped = (state.rotation % 180) !== 0;
    targetCtx.rotate(rad);

    // When rotated 90/270 deg, local width aligns with drawH and local height aligns with drawW
    const localW = swapped ? drawH : drawW;
    const localH = swapped ? drawW : drawH;
    targetCtx.drawImage(state.img, -localW / 2, -localH / 2, localW, localH);

    targetCtx.filter = 'none';
    targetCtx.restore();
  }

  targetCtx.restore();
}

// ============================================================================
// PRINT-READY SHEET RENDERER (FIT-TO-PAGE SAFE MARGIN + CROP MARKS + TRIM LABEL)
// ============================================================================
function getPrintMarginSettings() {
  const marginMM = parseFloat(document.getElementById('printMarginSelect').value) || 0;
  const cropMarks = marginMM > 0 && document.getElementById('includeCropMarks').checked;
  const trimLabel = marginMM > 0 && document.getElementById('includeTrimLabel').checked;
  return { marginMM, cropMarks, trimLabel };
}

function onPrintMarginChange() {
  const marginMM = parseFloat(document.getElementById('printMarginSelect').value) || 0;
  const disabled = marginMM <= 0;
  document.getElementById('includeCropMarks').disabled = disabled;
  document.getElementById('includeTrimLabel').disabled = disabled;
  document.getElementById('cropMarksRow').style.opacity = disabled ? '0.45' : '1';
  document.getElementById('trimLabelRow').style.opacity = disabled ? '0.45' : '1';
}

/**
 * Renders a single A3 or A4 print sheet to targetCtx.
 * Preserves 100% exact artwork aspect ratio even when safe margin is enabled,
 * so every printed & trimmed piece aligns edge-to-edge without any stretch.
 */
function renderPrintSheetToContext(targetCtx, outW, outH, sh, codeName, plateCode) {
  const { marginMM, cropMarks, trimLabel } = getPrintMarginSettings();

  // Fill entire page crisp white
  targetCtx.save();
  targetCtx.fillStyle = '#ffffff';
  targetCtx.fillRect(0, 0, outW, outH);

  if (marginMM <= 0) {
    drawArtworkInSubRect(targetCtx, outW, outH, sh.rect);
    targetCtx.restore();
    return;
  }

  // Uniform scale factor preserving exact paper aspect ratio with >= marginMM on all 4 sides
  const scaleFactor = Math.min(
    (sh.w_mm - 2 * marginMM) / sh.w_mm,
    (sh.h_mm - 2 * marginMM) / sh.h_mm
  );
  const artW = Math.round(outW * scaleFactor);
  const artH = Math.round(outH * scaleFactor);
  const artX = Math.round((outW - artW) / 2);
  const artY = Math.round((outH - artH) / 2);

  // Clip & render artwork inside trim box
  targetCtx.save();
  targetCtx.beginPath();
  targetCtx.rect(artX, artY, artW, artH);
  targetCtx.clip();
  targetCtx.translate(artX, artY);
  drawArtworkInSubRect(targetCtx, artW, artH, sh.rect);
  targetCtx.restore();

  const pxPerMM = outW / sh.w_mm;

  // Draw crisp Crop Marks outside artwork (offset so cut never leaves black lines on image)
  if (cropMarks) {
    const gap = Math.max(2, Math.round(1.2 * pxPerMM));
    const len = Math.max(6, Math.round(Math.min(marginMM - 1.5, 4.8) * pxPerMM));
    const lw = Math.max(1, Math.round(0.28 * pxPerMM));

    targetCtx.save();
    targetCtx.strokeStyle = '#334155';
    targetCtx.lineWidth = lw;
    targetCtx.beginPath();

    // Top-left corner
    targetCtx.moveTo(artX - gap - len, artY);
    targetCtx.lineTo(artX - gap, artY);
    targetCtx.moveTo(artX, artY - gap - len);
    targetCtx.lineTo(artX, artY - gap);

    // Top-right corner
    targetCtx.moveTo(artX + artW + gap, artY);
    targetCtx.lineTo(artX + artW + gap + len, artY);
    targetCtx.moveTo(artX + artW, artY - gap - len);
    targetCtx.lineTo(artX + artW, artY - gap);

    // Bottom-left corner
    targetCtx.moveTo(artX - gap - len, artY + artH);
    targetCtx.lineTo(artX - gap, artY + artH);
    targetCtx.moveTo(artX, artY + artH + gap);
    targetCtx.lineTo(artX, artY + artH + gap + len);

    // Bottom-right corner
    targetCtx.moveTo(artX + artW + gap, artY + artH);
    targetCtx.lineTo(artX + artW + gap + len, artY + artH);
    targetCtx.moveTo(artX + artW, artY + artH + gap);
    targetCtx.lineTo(artX + artW, artY + artH + gap + len);

    targetCtx.stroke();

    // Very light hairline border around artwork for easy visual check on white backgrounds
    targetCtx.strokeStyle = 'rgba(148, 163, 184, 0.35)';
    targetCtx.lineWidth = Math.max(1, Math.round(0.18 * pxPerMM));
    targetCtx.strokeRect(artX, artY, artW, artH);
    targetCtx.restore();
  }

  // Draw Sheet ID & Top Orientation Marker inside the white trim margin (cut off later!)
  if (trimLabel) {
    const topSpace = artY;
    const fontSize = Math.max(9, Math.min(Math.round(topSpace * 0.56), Math.round(3.1 * pxPerMM)));
    targetCtx.save();
    targetCtx.fillStyle = '#475569';
    targetCtx.font = `700 ${fontSize}px "Noto Sans Thai", monospace`;
    targetCtx.textBaseline = 'middle';

    // Top margin: Left = Plate Info, Right = Top Direction Arrow
    targetCtx.textAlign = 'left';
    targetCtx.fillText(`${codeName}  |  เพลต ${plateCode}  |  ${sh.label}`, artX, topSpace / 2);

    targetCtx.textAlign = 'right';
    targetCtx.fillStyle = '#c62828';
    targetCtx.fillText('▲ ด้านบน (ตัดขอบตามมาร์ค)', artX + artW, topSpace / 2);

    // Bottom margin: Print reminder
    targetCtx.fillStyle = '#64748b';
    targetCtx.font = `600 ${Math.max(8, Math.round(fontSize * 0.86))}px "Noto Sans Thai", sans-serif`;
    targetCtx.textAlign = 'center';
    targetCtx.fillText(
      `รหัส ${codeName} • ช่อง ${plateCode} (${sh.tag}) • ปริ้นแบบ Fit to Page แล้วตัดขอบขาวออก`,
      outW / 2,
      artY + artH + (outH - artY - artH) / 2
    );
    targetCtx.restore();
  }

  targetCtx.restore();
}

// ============================================================================
// EFFECTIVE DPI QUALITY CHECKER
// ============================================================================
function updateDpiIndicator() {
  const pill = document.getElementById('dpiBadge');
  const txt = document.getElementById('dpiBadgeText');
  const val = document.getElementById('dpiBadgeVal');
  if (!state.img) {
    pill.className = 'dpi-pill';
    return;
  }

  const eff = getEffectiveImageSize();
  const boardW_in = (state.cols * PLATE_W_MM) / 25.4;
  const boardH_in = (state.rows * PLATE_H_MM) / 25.4;
  const boardAspect = boardW_in / boardH_in;
  const imgAspect = eff.w / eff.h;

  let drawnW_in, drawnH_in;
  if (state.fitMode === 'fit') {
    if (imgAspect > boardAspect) {
      drawnW_in = boardW_in;
      drawnH_in = boardW_in / imgAspect;
    } else {
      drawnH_in = boardH_in;
      drawnW_in = boardH_in * imgAspect;
    }
  } else if (state.fitMode === 'fill') {
    if (imgAspect > boardAspect) {
      drawnH_in = boardH_in;
      drawnW_in = boardH_in * imgAspect;
    } else {
      drawnW_in = boardW_in;
      drawnH_in = boardW_in / imgAspect;
    }
  } else {
    drawnW_in = boardW_in;
    drawnH_in = boardH_in;
  }

  const dpiX = eff.w / (drawnW_in * state.imgZoom);
  const dpiY = eff.h / (drawnH_in * state.imgZoom);
  const effDpi = Math.round(Math.min(dpiX, dpiY));

  val.textContent = `~${effDpi} DPI`;
  if (effDpi >= 100) {
    pill.className = 'dpi-pill good';
    txt.textContent = '✅ ความละเอียดเหมาะสมสำหรับแปรอักษร';
  } else if (effDpi >= 45) {
    pill.className = 'dpi-pill warn';
    txt.textContent = '⚠️ ความละเอียดปานกลาง (มองไกลยังชัด)';
  } else {
    pill.className = 'dpi-pill low';
    txt.textContent = '❗ ภาพต้นฉบับเล็ก อาจแตกเมื่อขยายใหญ่';
  }
}

// ============================================================================
// IMAGE LOADING, TRANSFORM & FILTER CONTROLS
// ============================================================================
const dropzone = document.getElementById('dropzone');
dropzone.addEventListener('dragover', (e) => { e.preventDefault(); dropzone.classList.add('dragover'); });
dropzone.addEventListener('dragleave', () => dropzone.classList.remove('dragover'));
dropzone.addEventListener('drop', (e) => {
  e.preventDefault();
  dropzone.classList.remove('dragover');
  if (e.dataTransfer.files && e.dataTransfer.files[0]) {
    handleImageFile(e.dataTransfer.files[0]);
  }
});

function setExportButtonsEnabled(enabled) {
  document.getElementById('btnExportClean').disabled = !enabled;
  document.getElementById('btnExportManuscript').disabled = !enabled;
  document.getElementById('btnOpenDirectPrint').disabled = !enabled;
  document.getElementById('btnOpenZipExport').disabled = !enabled;
  document.getElementById('vpModeImg').disabled = !enabled;
}

function handleImageFile(file) {
  if (!file || !file.type.startsWith('image/')) return;
  const reader = new FileReader();
  reader.onload = (ev) => {
    const img = new Image();
    img.onload = () => {
      state.img = img;
      state.imgDataUrl = ev.target.result;
      state.imgZoom = 1.0;
      state.panX = 0;
      state.panY = 0;
      state.rotation = 0;
      state.flipH = false;
      document.getElementById('btnFlipH').classList.remove('btn-active');
      document.getElementById('imgZoomSlider').value = 100;
      document.getElementById('imgZoomVal').textContent = '100%';
      document.getElementById('imgDimBadge').textContent = `${img.naturalWidth}×${img.naturalHeight} px`;

      setExportButtonsEnabled(true);
      updateDpiIndicator();

      if (window.innerWidth <= 768) switchMobileTab('canvas');
      closeTabletDrawer();
      fitViewportToScreen();
      showToast('โหลดภาพต้นฉบับสำเร็จ');
    };
    img.src = ev.target.result;
  };
  reader.readAsDataURL(file);
}

function setFitMode(mode) {
  state.fitMode = mode;
  ['fit', 'fill', 'stretch'].forEach(m => {
    document.getElementById(`fitMode_${m}`).classList.toggle('btn-active', m === mode);
  });
  updateDpiIndicator();
  renderCanvas();
}

function updateImageTransform() {
  const val = parseInt(document.getElementById('imgZoomSlider').value, 10) || 100;
  state.imgZoom = val / 100;
  document.getElementById('imgZoomVal').textContent = `${val}%`;
  updateDpiIndicator();
  renderCanvas();
}

function rotateImage(deltaDeg) {
  if (!state.img) return;
  state.rotation = (state.rotation + deltaDeg + 360) % 360;
  updateDpiIndicator();
  renderCanvas();
}

function toggleFlipH() {
  if (!state.img) return;
  state.flipH = !state.flipH;
  document.getElementById('btnFlipH').classList.toggle('btn-active', state.flipH);
  renderCanvas();
}

function updateImageFilters() {
  state.brightness = parseInt(document.getElementById('brightSlider').value, 10) || 100;
  state.contrast = parseInt(document.getElementById('contrastSlider').value, 10) || 100;
  state.saturation = parseInt(document.getElementById('satSlider').value, 10) || 100;
  document.getElementById('brightVal').textContent = `${state.brightness}%`;
  document.getElementById('contrastVal').textContent = `${state.contrast}%`;
  document.getElementById('satVal').textContent = `${state.saturation}%`;
  renderCanvas();
}

function resetImageFilters() {
  state.brightness = 100;
  state.contrast = 100;
  state.saturation = 100;
  document.getElementById('brightSlider').value = 100;
  document.getElementById('contrastSlider').value = 100;
  document.getElementById('satSlider').value = 100;
  document.getElementById('brightVal').textContent = '100%';
  document.getElementById('contrastVal').textContent = '100%';
  document.getElementById('satVal').textContent = '100%';
  renderCanvas();
  showToast('รีเซ็ตค่าสีเรียบร้อย');
}

function resetImageTransform() {
  state.imgZoom = 1.0;
  state.panX = 0;
  state.panY = 0;
  state.rotation = 0;
  state.flipH = false;
  document.getElementById('btnFlipH').classList.remove('btn-active');
  document.getElementById('imgZoomSlider').value = 100;
  document.getElementById('imgZoomVal').textContent = '100%';
  updateDpiIndicator();
  renderCanvas();
  showToast('รีเซ็ตตำแหน่งและขนาดภาพแล้ว');
}

function setDragTarget(target) {
  if (target === 'image' && !state.img) {
    showToast('กรุณาอัปโหลดภาพต้นฉบับก่อน');
    return;
  }
  state.dragTarget = target;
  document.getElementById('vpModePan').classList.toggle('btn-active', target === 'view');
  document.getElementById('vpModeImg').classList.toggle('btn-active', target === 'image');
  document.getElementById('toggleDragTargetBtn').textContent =
    target === 'view' ? '✋ โหมด: เลื่อนผัง' : '🖼️ โหมด: ขยับรูปภาพ';
  canvasWrap.classList.toggle('mode-img', target === 'image');
}

function toggleDragTarget() {
  setDragTarget(state.dragTarget === 'view' ? 'image' : 'view');
}

function toggleCleanPreview() {
  state.cleanPreview = !state.cleanPreview;
  document.getElementById('vpCleanPreview').classList.toggle('btn-active', state.cleanPreview);
  renderCanvas();
}

// ============================================================================
// QUICK PLATE JUMP (SEARCH BY CODE e.g. A-05)
// ============================================================================
function jumpToPlate() {
  const raw = document.getElementById('plateJumpInput').value.trim().toUpperCase();
  if (!raw) return;

  // Match either "A-05", "A05", "A-5", "1-05"
  let found = null;
  for (let r = 0; r < state.rows; r++) {
    const rLbl = getRowLabel(r).toUpperCase();
    for (let c = 0; c < state.cols; c++) {
      const cLbl = getColLabel(c);
      const cShort = String(parseInt(cLbl, 10));
      const full1 = `${rLbl}-${cLbl}`;
      const full2 = `${rLbl}${cLbl}`;
      const full3 = `${rLbl}-${cShort}`;
      const full4 = `${rLbl}${cShort}`;
      if (raw === full1 || raw === full2 || raw === full3 || raw === full4) {
        found = { r, c };
        break;
      }
    }
    if (found) break;
  }

  if (!found) {
    showToast(`ไม่พบเพลตรหัส "${raw}" ในผังปัจจุบัน`);
    return;
  }

  // Zoom smoothly to center this plate
  const rect = canvasWrap.getBoundingClientRect();
  const targetPlatePx = Math.min(rect.width, rect.height) * 0.24;
  state.viewZoom = Math.max(0.12, Math.min(2.0, targetPlatePx / PLATE_W_MM));

  const boardW = state.cols * PLATE_W_MM * state.viewZoom;
  const boardH = state.rows * PLATE_H_MM * state.viewZoom;
  const plateW = boardW / state.cols;
  const plateH = boardH / state.rows;

  state.viewOffsetX = rect.width / 2 - (found.c + 0.5) * plateW;
  state.viewOffsetY = rect.height / 2 - (found.r + 0.5) * plateH;
  state.highlightCell = found;
  updateHoverCell(found);
  updateZoomReadout();
  renderCanvas();

  if (state.img) {
    showToast(`พบเพลต ${getPlateCode(found.r, found.c)} — แตะ/คลิกเพื่อเปิดดูแผ่นย่อย`);
  } else {
    showToast(`พบตำแหน่งเพลต ${getPlateCode(found.r, found.c)}`);
  }
}

// ============================================================================
// GRID & PAPER CONFIGURATION
// ============================================================================
function setPaperMode(mode) {
  state.paperMode = mode;
  document.getElementById('paper_A3').classList.toggle('btn-active', mode === 'A3');
  document.getElementById('paper_A4').classList.toggle('btn-active', mode === 'A4');
  updateStats();
  renderCanvas();
}

function onGridInputLive() {
  const rawC = parseInt(document.getElementById('colsInput').value, 10);
  const rawR = parseInt(document.getElementById('rowsInput').value, 10);
  if (!isNaN(rawC) && rawC >= 1) state.cols = Math.min(120, rawC);
  if (!isNaN(rawR) && rawR >= 1) state.rows = Math.min(80, rawR);
  updateStats();
  updateDpiIndicator();
  renderCanvas();
}

function onGridInputCommit() {
  const c = Math.max(1, Math.min(120, parseInt(document.getElementById('colsInput').value, 10) || 1));
  const r = Math.max(1, Math.min(80, parseInt(document.getElementById('rowsInput').value, 10) || 1));
  document.getElementById('colsInput').value = c;
  document.getElementById('rowsInput').value = r;
  state.cols = c;
  state.rows = r;
  updateStats();
  updateDpiIndicator();
  fitViewportToScreen();
}

function updateStats() {
  const totalW_m = ((state.cols * PLATE_W_MM) / 1000).toFixed(2);
  const totalH_m = ((state.rows * PLATE_H_MM) / 1000).toFixed(2);
  const plates = state.cols * state.rows;
  const multiplier = state.paperMode === 'A3' ? 2 : 4;
  const sheets = plates * multiplier;

  document.getElementById('statPhysical').textContent = `${totalW_m} × ${totalH_m} ม.`;
  document.getElementById('statPlates').textContent = `${plates.toLocaleString()} เพลต`;
  document.getElementById('statSheets').textContent = `${sheets.toLocaleString()} แผ่น ${state.paperMode}`;
  document.getElementById('statSubDim').textContent =
    state.paperMode === 'A3' ? '420 × 297 มม.' : '210 × 297 มม.';
}

// ============================================================================
// INTERACTIVE VIEWPORT (ZOOM, PAN & CANVAS RENDERING)
// ============================================================================
function getViewportPadding() {
  const rect = canvasWrap.getBoundingClientRect();
  const isSmall = rect.width < 640;
  return {
    padX: isSmall ? 48 : 110,
    padY: isSmall ? 120 : 130
  };
}

function resizeCanvas() {
  const rect = canvasWrap.getBoundingClientRect();
  if (rect.width <= 0 || rect.height <= 0) return;
  const dpr = window.devicePixelRatio || 1;
  canvas.width = Math.max(1, Math.floor(rect.width * dpr));
  canvas.height = Math.max(1, Math.floor(rect.height * dpr));
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  renderCanvas();
}

function fitViewportToScreen() {
  const rect = canvasWrap.getBoundingClientRect();
  if (rect.width <= 0 || rect.height <= 0) return;

  const boardW_mm = state.cols * PLATE_W_MM;
  const boardH_mm = state.rows * PLATE_H_MM;
  const { padX, padY } = getViewportPadding();

  const availW = Math.max(100, rect.width - padX);
  const availH = Math.max(100, rect.height - padY);

  state.viewZoom = Math.min(availW / boardW_mm, availH / boardH_mm);
  const drawnW = boardW_mm * state.viewZoom;
  const drawnH = boardH_mm * state.viewZoom;
  state.viewOffsetX = (rect.width - drawnW) / 2;
  state.viewOffsetY = (rect.height - drawnH) / 2 + 12;

  updateZoomReadout();
  renderCanvas();
}

function stepViewZoom(factor) {
  const rect = canvasWrap.getBoundingClientRect();
  zoomAtPoint(rect.width / 2, rect.height / 2, factor);
}

function zoomAtPoint(cx, cy, factor) {
  const oldZoom = state.viewZoom;
  const newZoom = Math.max(0.015, Math.min(4.0, oldZoom * factor));
  const actualFactor = newZoom / oldZoom;

  state.viewOffsetX = cx - (cx - state.viewOffsetX) * actualFactor;
  state.viewOffsetY = cy - (cy - state.viewOffsetY) * actualFactor;
  state.viewZoom = newZoom;

  updateZoomReadout();
  renderCanvas();
}

function updateZoomReadout() {
  const rect = canvasWrap.getBoundingClientRect();
  if (rect.width <= 0 || rect.height <= 0) return;
  const boardW_mm = state.cols * PLATE_W_MM;
  const boardH_mm = state.rows * PLATE_H_MM;
  const { padX, padY } = getViewportPadding();
  const fitZoom = Math.min(Math.max(100, rect.width - padX) / boardW_mm, Math.max(100, rect.height - padY) / boardH_mm);
  const relPct = Math.round((state.viewZoom / fitZoom) * 100);
  document.getElementById('zoomReadout').textContent = `${relPct}%`;
}

function renderCanvas() {
  const rect = canvasWrap.getBoundingClientRect();
  const cw = rect.width;
  const ch = rect.height;
  if (cw <= 0 || ch <= 0) return;
  ctx.clearRect(0, 0, cw, ch);

  const boardW = state.cols * PLATE_W_MM * state.viewZoom;
  const boardH = state.rows * PLATE_H_MM * state.viewZoom;
  const bx = state.viewOffsetX;
  const by = state.viewOffsetY;

  // Clean paper board shadow
  ctx.save();
  ctx.shadowColor = 'rgba(15, 23, 42, 0.22)';
  ctx.shadowBlur = 26;
  ctx.shadowOffsetY = 8;
  ctx.fillStyle = '#ffffff';
  ctx.fillRect(bx, by, boardW, boardH);
  ctx.restore();

  // Artwork
  ctx.save();
  ctx.translate(bx, by);
  drawArtworkInSubRect(ctx, boardW, boardH, { u0: 0, v0: 0, u1: 1, v1: 1 });
  ctx.restore();

  // Placeholder when no image
  if (!state.img) {
    ctx.save();
    ctx.fillStyle = 'rgba(255, 255, 255, 0.88)';
    ctx.fillRect(bx, by, boardW, boardH);
    ctx.fillStyle = '#475569';
    const promptSize = Math.max(12, Math.min(16, Math.floor(boardW * 0.032)));
    ctx.font = `700 ${promptSize}px "Noto Sans Thai", sans-serif`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('อัปโหลดภาพต้นฉบับเพื่อเริ่มวางผังแปรอักษร', bx + boardW / 2, by + boardH / 2);
    ctx.restore();
  }

  const plateW = boardW / state.cols;
  const plateH = boardH / state.rows;

  if (!state.cleanPreview) {
    const showPlateGrid = document.getElementById('showPlateGrid').checked;
    const showSubGrid = document.getElementById('showSubGrid').checked;
    const showCellLabels = document.getElementById('showCellLabels').checked;

    // Sub-sheet dashed lines (Crimson dashed)
    if (showSubGrid && plateW > 10 && plateH > 14) {
      ctx.save();
      ctx.strokeStyle = 'rgba(198, 40, 40, 0.68)';
      ctx.lineWidth = 1;
      ctx.setLineDash([4, 3]);
      ctx.beginPath();

      for (let r = 0; r < state.rows; r++) {
        const yMid = by + (r + 0.5) * plateH;
        ctx.moveTo(bx, yMid);
        ctx.lineTo(bx + boardW, yMid);
      }
      if (state.paperMode === 'A4') {
        for (let c = 0; c < state.cols; c++) {
          const xMid = bx + (c + 0.5) * plateW;
          ctx.moveTo(xMid, by);
          ctx.lineTo(xMid, by + boardH);
        }
      }
      ctx.stroke();
      ctx.restore();
    }

    // Solid plate borders
    if (showPlateGrid) {
      ctx.save();
      ctx.strokeStyle = 'rgba(15, 23, 42, 0.78)';
      ctx.lineWidth = 1.25;
      ctx.beginPath();
      for (let c = 0; c <= state.cols; c++) {
        const x = bx + c * plateW;
        ctx.moveTo(x, by);
        ctx.lineTo(x, by + boardH);
      }
      for (let r = 0; r <= state.rows; r++) {
        const y = by + r * plateH;
        ctx.moveTo(bx, y);
        ctx.lineTo(bx + boardW, y);
      }
      ctx.stroke();
      ctx.restore();
    }

    // Cell labels inside plates
    if (showCellLabels && plateW >= 28 && plateH >= 36) {
      ctx.save();
      const fontSize = Math.max(9, Math.min(13, Math.floor(plateW * 0.22)));
      ctx.font = `700 ${fontSize}px monospace`;
      ctx.textAlign = 'left';
      ctx.textBaseline = 'top';
      for (let r = 0; r < state.rows; r++) {
        for (let c = 0; c < state.cols; c++) {
          const label = getPlateCode(r, c);
          const px = bx + c * plateW + 3;
          const py = by + r * plateH + 3;
          const tw = ctx.measureText(label).width;
          ctx.fillStyle = 'rgba(255, 255, 255, 0.86)';
          ctx.fillRect(px - 1, py - 1, tw + 4, fontSize + 3);
          ctx.fillStyle = '#0f172a';
          ctx.fillText(label, px + 1, py);
        }
      }
      ctx.restore();
    }

    // Outer Axis Headers
    ctx.save();
    ctx.fillStyle = '#475569';
    const hdrFont = Math.max(9, Math.min(12, Math.floor(Math.min(plateW, plateH) * 0.45)));
    ctx.font = `700 ${hdrFont}px monospace`;

    if (plateW >= 12) {
      ctx.textAlign = 'center';
      ctx.textBaseline = 'bottom';
      for (let c = 0; c < state.cols; c++) {
        ctx.fillText(getColLabel(c), bx + (c + 0.5) * plateW, by - 5);
      }
    }
    if (plateH >= 12) {
      ctx.textAlign = 'right';
      ctx.textBaseline = 'middle';
      for (let r = 0; r < state.rows; r++) {
        ctx.fillText(getRowLabel(r), bx - 6, by + (r + 0.5) * plateH);
      }
    }
    ctx.restore();

    // Optional Watermark Preview
    const wmText = document.getElementById('watermarkInput').value.trim();
    if (wmText && document.getElementById('previewWatermark').checked) {
      drawDiagonalWatermark(ctx, bx, by, boardW, boardH, wmText, 0.16);
    }
  }

  // Highlight / Hover Plate Box (Crimson Accent)
  const activeCell = state.hoverCell || state.highlightCell;
  if (activeCell && !state.cleanPreview) {
    const { r, c } = activeCell;
    const hx = bx + c * plateW;
    const hy = by + r * plateH;
    ctx.save();
    ctx.strokeStyle = '#c62828';
    ctx.lineWidth = 2.6;
    ctx.strokeRect(hx, hy, plateW, plateH);
    ctx.fillStyle = 'rgba(198, 40, 40, 0.14)';
    ctx.fillRect(hx, hy, plateW, plateH);
    ctx.restore();
  }
}

function drawDiagonalWatermark(targetCtx, x, y, w, h, text, alpha = 0.2) {
  targetCtx.save();
  targetCtx.beginPath();
  targetCtx.rect(x, y, w, h);
  targetCtx.clip();

  targetCtx.translate(x + w / 2, y + h / 2);
  targetCtx.rotate(-Math.PI / 6);

  const fontSize = Math.max(16, Math.round(Math.min(w, h) * 0.045));
  targetCtx.font = `700 ${fontSize}px "Noto Sans Thai", sans-serif`;
  targetCtx.fillStyle = `rgba(198, 40, 40, ${alpha})`;
  targetCtx.textAlign = 'center';
  targetCtx.textBaseline = 'middle';

  const stepX = targetCtx.measureText(text).width + fontSize * 3;
  const stepY = fontSize * 4.5;
  const diag = Math.hypot(w, h);

  for (let yy = -diag; yy <= diag; yy += stepY) {
    for (let xx = -diag; xx <= diag; xx += stepX) {
      targetCtx.fillText(text, xx, yy);
    }
  }
  targetCtx.restore();
}

// ============================================================================
// MULTI-TOUCH, POINTER & KEYBOARD INTERACTION ON CANVAS
// ============================================================================
const activePointers = new Map();
let lastPinchDist = 0;
let lastPinchCenter = null;

function hitTestCellAt(clientX, clientY) {
  const rect = canvasWrap.getBoundingClientRect();
  const mx = clientX - rect.left;
  const my = clientY - rect.top;
  const boardW = state.cols * PLATE_W_MM * state.viewZoom;
  const boardH = state.rows * PLATE_H_MM * state.viewZoom;
  const bx = state.viewOffsetX;
  const by = state.viewOffsetY;

  if (mx >= bx && mx <= bx + boardW && my >= by && my <= by + boardH) {
    const c = Math.min(state.cols - 1, Math.floor((mx - bx) / (boardW / state.cols)));
    const r = Math.min(state.rows - 1, Math.floor((my - by) / (boardH / state.rows)));
    return { r, c };
  }
  return null;
}

function updateHoverCell(cell) {
  if (cell) {
    if (!state.hoverCell || state.hoverCell.r !== cell.r || state.hoverCell.c !== cell.c) {
      state.hoverCell = cell;
      const code = getPlateCode(cell.r, cell.c);
      const sheetInfo = state.paperMode === 'A3' ? '2 แผ่น A3 (บน / ล่าง)' : '4 แผ่น A4 (2×2)';
      document.getElementById('hoverPill').innerHTML =
        `<strong style="color:#c62828;">เพลต ${code}</strong> (แถว ${getRowLabel(cell.r)}, หลัก ${getColLabel(cell.c)}) • ${sheetInfo} • <span style="color:#475569;">แตะ/คลิกเพื่อดูแผ่นย่อย</span>`;
      renderCanvas();
    }
  } else if (state.hoverCell) {
    state.hoverCell = null;
    document.getElementById('hoverPill').innerHTML =
      '<span>แตะหรือคลิกที่เพลตบนผัง เพื่อดูแผ่นย่อย สั่งปริ้น Fit to Page หรือโหลดแยกแผ่น</span>';
    renderCanvas();
  }
}

canvasWrap.addEventListener('wheel', (e) => {
  e.preventDefault();
  const rect = canvasWrap.getBoundingClientRect();
  const mx = e.clientX - rect.left;
  const my = e.clientY - rect.top;
  const factor = e.deltaY < 0 ? 1.12 : 0.89;
  zoomAtPoint(mx, my, factor);
}, { passive: false });

canvasWrap.addEventListener('pointerdown', (e) => {
  if (e.pointerType === 'mouse' && e.button !== 0 && e.button !== 1) return;
  canvasWrap.setPointerCapture(e.pointerId);
  activePointers.set(e.pointerId, { x: e.clientX, y: e.clientY });

  if (activePointers.size === 1) {
    state.isDragging = true;
    state.dragMoved = false;
    state.dragStartX = e.clientX;
    state.dragStartY = e.clientY;
    canvasWrap.classList.add('dragging');
  } else if (activePointers.size === 2) {
    state.dragMoved = true;
    const pts = Array.from(activePointers.values());
    lastPinchDist = Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y);
    lastPinchCenter = {
      x: (pts[0].x + pts[1].x) / 2,
      y: (pts[0].y + pts[1].y) / 2
    };
  }
});

canvasWrap.addEventListener('pointermove', (e) => {
  if (activePointers.has(e.pointerId)) {
    activePointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
  }

  if (activePointers.size === 2) {
    const pts = Array.from(activePointers.values());
    const dist = Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y);
    const center = {
      x: (pts[0].x + pts[1].x) / 2,
      y: (pts[0].y + pts[1].y) / 2
    };

    if (lastPinchCenter) {
      state.viewOffsetX += center.x - lastPinchCenter.x;
      state.viewOffsetY += center.y - lastPinchCenter.y;
    }
    if (lastPinchDist > 10 && dist > 10) {
      const rect = canvasWrap.getBoundingClientRect();
      zoomAtPoint(center.x - rect.left, center.y - rect.top, dist / lastPinchDist);
    } else {
      renderCanvas();
    }

    lastPinchDist = dist;
    lastPinchCenter = center;
    return;
  }

  if (state.isDragging && activePointers.size === 1) {
    const dx = e.clientX - state.dragStartX;
    const dy = e.clientY - state.dragStartY;
    if (Math.abs(dx) > 4 || Math.abs(dy) > 4) state.dragMoved = true;

    state.dragStartX = e.clientX;
    state.dragStartY = e.clientY;

    if (state.dragTarget === 'image' && !state.spaceDown && state.img) {
      const boardW = state.cols * PLATE_W_MM * state.viewZoom;
      const boardH = state.rows * PLATE_H_MM * state.viewZoom;
      state.panX += dx / boardW;
      state.panY += dy / boardH;
    } else {
      state.viewOffsetX += dx;
      state.viewOffsetY += dy;
    }
    renderCanvas();
    return;
  }

  if (e.pointerType === 'mouse') {
    updateHoverCell(hitTestCellAt(e.clientX, e.clientY));
  }
});

canvasWrap.addEventListener('pointerleave', (e) => {
  if (e.pointerType === 'mouse' && !state.isDragging) {
    updateHoverCell(null);
  }
});

function handlePointerEnd(e) {
  activePointers.delete(e.pointerId);
  if (activePointers.size < 2) {
    lastPinchDist = 0;
    lastPinchCenter = null;
  }
  if (activePointers.size === 0 && state.isDragging) {
    const wasTap = !state.dragMoved;
    state.isDragging = false;
    canvasWrap.classList.remove('dragging');
    if (wasTap) {
      const cell = hitTestCellAt(e.clientX, e.clientY);
      state.highlightCell = cell;
      updateHoverCell(cell);
      if (cell) {
        if (state.img) {
          openPlateInspector(cell.r, cell.c);
        } else {
          showToast('กรุณาอัปโหลดภาพต้นฉบับก่อนเปิดดูแผ่นย่อย');
        }
      }
    }
  }
}

canvasWrap.addEventListener('pointerup', handlePointerEnd);
canvasWrap.addEventListener('pointercancel', handlePointerEnd);

window.addEventListener('blur', () => {
  activePointers.clear();
  state.isDragging = false;
  state.spaceDown = false;
  canvasWrap.classList.remove('dragging');
});

window.addEventListener('keydown', (e) => {
  if (state.isLocked) return;
  const tag = document.activeElement ? document.activeElement.tagName : '';
  const isTyping = tag === 'INPUT' || tag === 'SELECT' || tag === 'TEXTAREA';

  if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 's') {
    e.preventDefault();
    saveProjectJSON();
    return;
  }
  if (e.key === 'Escape' && !state.isExporting) {
    closeModal('inspectorModal');
    closeModal('zipExportModal');
    closeModal('directPrintModal');
    closeModal('securityModal');
    closeModal('mobileActionsModal');
    closeTabletDrawer();
    return;
  }
  if (!isTyping) {
    if (e.code === 'Space') {
      state.spaceDown = true;
      canvasWrap.style.cursor = 'grab';
    } else if (e.key === '0') {
      fitViewportToScreen();
    } else if (e.key === '+' || e.key === '=') {
      stepViewZoom(1.2);
    } else if (e.key === '-') {
      stepViewZoom(0.83);
    }
  }
});
window.addEventListener('keyup', (e) => {
  if (e.code === 'Space') {
    state.spaceDown = false;
    canvasWrap.style.cursor = state.dragTarget === 'image' ? 'move' : 'grab';
  }
});

// ============================================================================
// SUB-SHEET DEFINITIONS & PLATE INSPECTOR
// ============================================================================
function getSubSheetsForPlate(r, c) {
  const u0 = c / state.cols;
  const u1 = (c + 1) / state.cols;
  const v0 = r / state.rows;
  const v1 = (r + 1) / state.rows;
  const uMid = (u0 + u1) / 2;
  const vMid = (v0 + v1) / 2;

  if (state.paperMode === 'A3') {
    return [
      { idx: 1, tag: '1_บน', label: 'แผ่นบน (1/2) • A3 แนวนอน', w_mm: 420, h_mm: 297, rect: { u0, v0, u1, v1: vMid } },
      { idx: 2, tag: '2_ล่าง', label: 'แผ่นล่าง (2/2) • A3 แนวนอน', w_mm: 420, h_mm: 297, rect: { u0, v0: vMid, u1, v1 } }
    ];
  } else {
    return [
      { idx: 1, tag: '1_บนซ้าย', label: 'บนซ้าย (1/4) • A4 แนวตั้ง', w_mm: 210, h_mm: 297, rect: { u0, v0, u1: uMid, v1: vMid } },
      { idx: 2, tag: '2_บนขวา', label: 'บนขวา (2/4) • A4 แนวตั้ง', w_mm: 210, h_mm: 297, rect: { u0: uMid, v0, u1, v1: vMid } },
      { idx: 3, tag: '3_ล่างซ้าย', label: 'ล่างซ้าย (3/4) • A4 แนวตั้ง', w_mm: 210, h_mm: 297, rect: { u0, v0: vMid, u1: uMid, v1 } },
      { idx: 4, tag: '4_ล่างขวา', label: 'ล่างขวา (4/4) • A4 แนวตั้ง', w_mm: 210, h_mm: 297, rect: { u0: uMid, v0: vMid, u1, v1 } }
    ];
  }
}

function renderSubSheetBlob(sh, codeName, plateCode, dpi = 300, mime = 'image/png') {
  const outW = Math.round((sh.w_mm / 25.4) * dpi);
  const outH = Math.round((sh.h_mm / 25.4) * dpi);
  const outCanvas = document.createElement('canvas');
  outCanvas.width = outW;
  outCanvas.height = outH;
  renderPrintSheetToContext(outCanvas.getContext('2d'), outW, outH, sh, codeName, plateCode);
  return new Promise(res => outCanvas.toBlob((blob) => {
    outCanvas.width = 0;
    outCanvas.height = 0;
    res(blob);
  }, mime, 0.94));
}

async function downloadSingleSubSheet(codeName, plateCode, sh) {
  const blob = await renderSubSheetBlob(sh, codeName, plateCode, 300, 'image/png');
  if (blob) triggerDownload(blob, `${codeName}_${plateCode}_${sh.tag}.png`);
}

function openPlateInspector(r, c) {
  const codeName = sanitizeFilename(document.getElementById('codeNameInput').value || 'CODE_01');
  const plateCode = getPlateCode(r, c);
  const { marginMM } = getPrintMarginSettings();
  document.getElementById('inspectorTitle').textContent = `🔍 เพลต ${plateCode} (แถว ${getRowLabel(r)} หลัก ${getColLabel(c)})`;
  document.getElementById('inspectorSubtitle').textContent =
    `ขนาดเพลต 420×594 มม. • ${state.paperMode === 'A3' ? 'A3 แนวนอน 2 แผ่น' : 'A4 แนวตั้ง 4 แผ่น'} • ${marginMM > 0 ? `เว้นขอบขาว ${marginMM} มม. + มาร์คตัดขอบ (พร้อมปริ้น Fit to Page)` : 'เต็มแผ่นไร้ขอบ 0 มม.'}`;

  const grid = document.getElementById('inspectorGrid');
  grid.className = `inspector-grid ${state.paperMode === 'A3' ? 'mode-a3' : 'mode-a4'}`;
  grid.innerHTML = '';

  const sheets = getSubSheetsForPlate(r, c);
  sheets.forEach(sh => {
    const card = document.createElement('div');
    card.className = 'sheet-card';

    const prevCanvas = document.createElement('canvas');
    const prevW = state.paperMode === 'A3' ? 420 : 210;
    const prevH = 297;
    prevCanvas.width = prevW * 2;
    prevCanvas.height = prevH * 2;
    renderPrintSheetToContext(prevCanvas.getContext('2d'), prevCanvas.width, prevCanvas.height, sh, codeName, plateCode);

    const meta = document.createElement('div');
    meta.className = 'sheet-meta';
    meta.innerHTML = `<span>${sh.label}</span>`;

    const dlBtn = document.createElement('button');
    dlBtn.className = 'btn-soft-red btn-sm';
    dlBtn.textContent = '⬇ โหลด .PNG';
    dlBtn.onclick = () => downloadSingleSubSheet(codeName, plateCode, sh);

    meta.appendChild(dlBtn);
    card.appendChild(prevCanvas);
    card.appendChild(meta);
    grid.appendChild(card);
  });

  // Direct Fit-to-Page Print for this single plate
  const printBtn = document.getElementById('inspectorPrintBtn');
  printBtn.onclick = async () => {
    printBtn.disabled = true;
    const orig = printBtn.textContent;
    printBtn.textContent = '⏳ กำลังเตรียมหน้าปริ้น...';
    try {
      await printSpecificPlates([{ r, c }], 200);
    } finally {
      printBtn.disabled = false;
      printBtn.textContent = orig;
    }
  };

  // Bundle all sheets of this plate into 1 ZIP (never blocked by browser popup blocker)
  const zipBtn = document.getElementById('inspectorDownloadZipBtn');
  zipBtn.onclick = async () => {
    zipBtn.disabled = true;
    const origText = zipBtn.textContent;
    zipBtn.textContent = '⏳ กำลังรวมไฟล์...';
    try {
      const zip = new PureZipBuilder();
      for (const sh of sheets) {
        const blob = await renderSubSheetBlob(sh, codeName, plateCode, 300, 'image/png');
        const buf = new Uint8Array(await blob.arrayBuffer());
        zip.addFile(`${codeName}_${plateCode}_${sh.tag}.png`, buf);
      }
      triggerDownload(zip.buildBlob(), `${codeName}_${plateCode}_AllSheets.zip`);
    } finally {
      zipBtn.disabled = false;
      zipBtn.textContent = origText;
    }
  };

  document.getElementById('inspectorModal').classList.add('open');
}

function closeModal(id) {
  document.getElementById(id).classList.remove('open');
}

// ============================================================================
// ROW ORDER HELPERS (FOR SELECTIVE ROW PRINT / ZIP EXPORT)
// ============================================================================
function getLogicalRowOrder() {
  const arr = [];
  for (let r = 0; r < state.rows; r++) arr.push(r);
  if (document.getElementById('rowDir').value === 'B2T') arr.reverse();
  return arr;
}

function getLogicalColOrder() {
  const arr = [];
  for (let c = 0; c < state.cols; c++) arr.push(c);
  if (document.getElementById('colDir').value === 'R2L') arr.reverse();
  return arr;
}

function populateRowScopeSelect(selectId) {
  const sel = document.getElementById(selectId);
  const prev = sel.value;
  sel.innerHTML = '';
  const optAll = document.createElement('option');
  optAll.value = 'ALL';
  optAll.textContent = `ทุกแถวทั้งหมด (${state.rows} แถว • ${state.rows * state.cols} เพลต)`;
  sel.appendChild(optAll);

  const rowOrder = getLogicalRowOrder();
  for (const r of rowOrder) {
    const lbl = getRowLabel(r);
    const sheetsPerRow = state.cols * (state.paperMode === 'A3' ? 2 : 4);
    const opt = document.createElement('option');
    opt.value = String(r);
    opt.textContent = `เฉพาะแถว ${lbl} (${state.cols} เพลต • ${sheetsPerRow} แผ่น ${state.paperMode})`;
    sel.appendChild(opt);
  }
  if (Array.from(sel.options).some(o => o.value === prev)) {
    sel.value = prev;
  }
}

// ============================================================================
// DIRECT FIT-TO-PAGE PRINT / PDF ENGINE
// ============================================================================
function cleanupPrintArea() {
  const area = document.getElementById('printArea');
  area.innerHTML = '';
  state.printObjectUrls.forEach(u => URL.revokeObjectURL(u));
  state.printObjectUrls = [];
}
window.addEventListener('afterprint', () => {
  // Give print spooler a moment before revoking object URLs
  setTimeout(cleanupPrintArea, 2000);
});

function updateDynamicPageOrientation() {
  const styleEl = document.getElementById('dynamicPrintPageStyle');
  if (state.paperMode === 'A3') {
    styleEl.textContent = '@page { size: A3 landscape; margin: 0; }';
  } else {
    styleEl.textContent = '@page { size: A4 portrait; margin: 0; }';
  }
}

async function printSpecificPlates(plateList, dpi = 150, onProgress = null) {
  cleanupPrintArea();
  updateDynamicPageOrientation();

  const codeName = sanitizeFilename(document.getElementById('codeNameInput').value || 'CODE_01');
  const sampleSheet = getSubSheetsForPlate(0, 0)[0];
  const sheetW = Math.round((sampleSheet.w_mm / 25.4) * dpi);
  const sheetH = Math.round((sampleSheet.h_mm / 25.4) * dpi);

  const workCanvas = document.createElement('canvas');
  workCanvas.width = sheetW;
  workCanvas.height = sheetH;
  const workCtx = workCanvas.getContext('2d');

  const printArea = document.getElementById('printArea');
  const frag = document.createDocumentFragment();
  const imgLoadPromises = [];

  for (let i = 0; i < plateList.length; i++) {
    if (state.cancelExport) {
      workCanvas.width = 0; workCanvas.height = 0;
      cleanupPrintArea();
      throw new Error('CANCELLED');
    }
    const { r, c } = plateList[i];
    const plateCode = getPlateCode(r, c);
    const subSheets = getSubSheetsForPlate(r, c);

    for (const sh of subSheets) {
      renderPrintSheetToContext(workCtx, sheetW, sheetH, sh, codeName, plateCode);
      const blob = await new Promise(res => workCanvas.toBlob(res, 'image/jpeg', 0.93));
      if (!blob) throw new Error('หน่วยความจำไม่เพียงพอขณะเตรียมหน้าปริ้น');
      const url = URL.createObjectURL(blob);
      state.printObjectUrls.push(url);

      const pageDiv = document.createElement('div');
      pageDiv.className = 'print-page';
      const imgEl = document.createElement('img');
      imgLoadPromises.push(new Promise(resolve => {
        imgEl.onload = resolve;
        imgEl.onerror = resolve;
      }));
      imgEl.src = url;
      pageDiv.appendChild(imgEl);
      frag.appendChild(pageDiv);
    }

    if (onProgress && ((i + 1) % 2 === 0 || i === plateList.length - 1)) {
      onProgress(i + 1, plateList.length);
      await new Promise(res => setTimeout(res, 0));
    }
  }

  workCanvas.width = 0;
  workCanvas.height = 0;
  printArea.appendChild(frag);
  await Promise.all(imgLoadPromises);
  await new Promise(res => setTimeout(res, 120));
  window.print();
}

function openDirectPrintModal() {
  if (!state.img) return;
  populateRowScopeSelect('printRowScope');
  // Default to first row if total sheets > 80 so printing is snappy & safe
  const totalSheets = state.cols * state.rows * (state.paperMode === 'A3' ? 2 : 4);
  if (totalSheets > 80) {
    const firstRow = getLogicalRowOrder()[0];
    document.getElementById('printRowScope').value = String(firstRow);
  }
  document.getElementById('printPaperHint').textContent =
    state.paperMode === 'A3' ? 'A3 แนวนอน (Landscape)' : 'A4 แนวตั้ง (Portrait)';
  updatePrintSummary();
  document.getElementById('printProgressArea').style.display = 'none';
  document.getElementById('startPrintBtn').disabled = false;
  document.getElementById('closePrintModalBtn').disabled = false;
  document.getElementById('cancelPrintBtn').textContent = 'ยกเลิก';
  document.getElementById('cancelPrintBtn').classList.remove('btn-soft-red');
  document.getElementById('directPrintModal').classList.add('open');
}

function updatePrintSummary() {
  const scope = document.getElementById('printRowScope').value;
  const plates = scope === 'ALL' ? (state.cols * state.rows) : state.cols;
  const sheets = plates * (state.paperMode === 'A3' ? 2 : 4);
  const { marginMM } = getPrintMarginSettings();
  document.getElementById('printSummaryText').innerHTML =
    `จำนวนหน้าที่จะสั่งปริ้น: <strong>${sheets.toLocaleString()} หน้า</strong> (${state.paperMode}) • ขอบปลอดภัย: <strong>${marginMM > 0 ? `${marginMM} มม. + มาร์คตัดขอบ` : '0 มม. (เต็มแผ่น)'}</strong>`;
  document.getElementById('printLargeWarn').style.display = sheets > 80 ? 'block' : 'none';
}

function onCancelPrintClick() {
  if (state.isExporting) {
    state.cancelExport = true;
    document.getElementById('printProgressLabel').textContent = 'กำลังยกเลิก...';
  } else {
    closeModal('directPrintModal');
  }
}

async function runDirectPrint() {
  if (!state.img || state.isExporting) return;
  state.isExporting = true;
  state.cancelExport = false;

  const scope = document.getElementById('printRowScope').value;
  const dpi = parseInt(document.getElementById('printDPI').value, 10) || 150;
  const rowOrder = scope === 'ALL' ? getLogicalRowOrder() : [parseInt(scope, 10)];
  const colOrder = getLogicalColOrder();
  const plateList = [];
  for (const r of rowOrder) {
    for (const c of colOrder) plateList.push({ r, c });
  }

  document.getElementById('startPrintBtn').disabled = true;
  document.getElementById('closePrintModalBtn').disabled = true;
  const cancelBtn = document.getElementById('cancelPrintBtn');
  cancelBtn.textContent = '✕ ยกเลิก';
  cancelBtn.classList.add('btn-soft-red');

  const progArea = document.getElementById('printProgressArea');
  const progFill = document.getElementById('printProgressFill');
  const progLabel = document.getElementById('printProgressLabel');
  const progPct = document.getElementById('printProgressPct');
  progFill.style.width = '0%';
  progPct.textContent = '0%';
  progArea.style.display = 'flex';

  try {
    await printSpecificPlates(plateList, dpi, (done, total) => {
      const pct = Math.round((done / total) * 100);
      progFill.style.width = `${pct}%`;
      progPct.textContent = `${pct}%`;
      progLabel.textContent = `กำลังเตรียมเพลตที่ ${done} / ${total}...`;
    });
    closeModal('directPrintModal');
  } catch (err) {
    if (err.message === 'CANCELLED') {
      showToast('ยกเลิกการเตรียมหน้าปริ้นแล้ว');
      progArea.style.display = 'none';
    } else {
      alert(`เกิดข้อผิดพลาดระหว่างเตรียมหน้าปริ้น: ${err.message}\nแนะนำให้เลือกปริ้นทีละแถวหรือลด DPI เป็น 150`);
    }
  } finally {
    state.isExporting = false;
    state.cancelExport = false;
    document.getElementById('startPrintBtn').disabled = false;
    document.getElementById('closePrintModalBtn').disabled = false;
    cancelBtn.textContent = 'ยกเลิก';
    cancelBtn.classList.remove('btn-soft-red');
  }
}

// ============================================================================
// EXPORTS: CLEAN MASTER PNG, MANUSCRIPT GRID PNG & BATCH ZIP
// ============================================================================
function sanitizeFilename(s) {
  return s.trim().replace(/[^a-zA-Z0-9ก-๙_-]+/g, '_') || 'CODE_01';
}

function triggerDownload(blob, filename) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  setTimeout(() => URL.revokeObjectURL(url), 5000);
}

function exportCleanMasterPNG() {
  if (!state.img) return;
  const codeName = sanitizeFilename(document.getElementById('codeNameInput').value);
  const boardW_mm = state.cols * PLATE_W_MM;
  const boardH_mm = state.rows * PLATE_H_MM;
  const aspect = boardW_mm / boardH_mm;

  const maxSide = 4800;
  let outW, outH;
  if (aspect >= 1) {
    outW = maxSide;
    outH = Math.round(maxSide / aspect);
  } else {
    outH = maxSide;
    outW = Math.round(maxSide * aspect);
  }

  const outCanvas = document.createElement('canvas');
  outCanvas.width = outW;
  outCanvas.height = outH;
  drawArtworkInSubRect(outCanvas.getContext('2d'), outW, outH, { u0: 0, v0: 0, u1: 1, v1: 1 });

  outCanvas.toBlob((blob) => {
    outCanvas.width = 0; outCanvas.height = 0;
    if (blob) {
      triggerDownload(blob, `${codeName}_Master_Clean_${state.cols}x${state.rows}.png`);
      showToast('ส่งออกภาพต้นฉบับ (.PNG) สำเร็จ');
    }
  }, 'image/png');
}

function exportManuscriptPNG() {
  if (!state.img) return;
  const codeName = sanitizeFilename(document.getElementById('codeNameInput').value);
  const rawCode = document.getElementById('codeNameInput').value.trim() || 'CODE_01';
  const boardW_mm = state.cols * PLATE_W_MM;
  const boardH_mm = state.rows * PLATE_H_MM;
  const aspect = boardW_mm / boardH_mm;

  const maxBoardSide = 4200;
  let boardW, boardH;
  if (aspect >= 1) {
    boardW = maxBoardSide;
    boardH = Math.round(maxBoardSide / aspect);
  } else {
    boardH = maxBoardSide;
    boardW = Math.round(maxBoardSide * aspect);
  }

  const headerH = 148;
  const marginSide = 95;
  const marginBottom = 75;
  const totalW = boardW + marginSide * 2;
  const totalH = boardH + headerH + marginBottom;

  const mCanvas = document.createElement('canvas');
  mCanvas.width = totalW;
  mCanvas.height = totalH;
  const mCtx = mCanvas.getContext('2d');

  // Crisp White Sheet + Crimson Red Accent Header
  mCtx.fillStyle = '#ffffff';
  mCtx.fillRect(0, 0, totalW, totalH);

  mCtx.fillStyle = '#c62828';
  mCtx.fillRect(0, 0, totalW, headerH);

  mCtx.fillStyle = '#ffffff';
  mCtx.font = '800 44px "Noto Sans Thai", sans-serif';
  mCtx.textAlign = 'left';
  mCtx.textBaseline = 'middle';
  mCtx.fillText(`MANUSCRIPT ผังแปรอักษร : ${rawCode}`, 45, headerH * 0.40);

  const plates = state.cols * state.rows;
  const sheets = plates * (state.paperMode === 'A3' ? 2 : 4);
  const physW = (boardW_mm / 1000).toFixed(2);
  const physH = (boardH_mm / 1000).toFixed(2);
  mCtx.fillStyle = '#fee2e2';
  mCtx.font = '600 24px "Noto Sans Thai", monospace';
  mCtx.fillText(
    `อัฒจันทร์: ${state.cols} หลัก × ${state.rows} แถว (${plates} เพลต) | พื้นที่จริง: ${physW}×${physH} ม. | กระดาษ: ${sheets} แผ่น ${state.paperMode}`,
    45,
    headerH * 0.77
  );

  const bx = marginSide;
  const by = headerH + 38;
  mCtx.save();
  mCtx.translate(bx, by);
  drawArtworkInSubRect(mCtx, boardW, boardH, { u0: 0, v0: 0, u1: 1, v1: 1 });
  mCtx.restore();

  const plateW = boardW / state.cols;
  const plateH = boardH / state.rows;

  if (document.getElementById('showSubGrid').checked) {
    mCtx.save();
    mCtx.strokeStyle = 'rgba(198, 40, 40, 0.78)';
    mCtx.lineWidth = 1.6;
    mCtx.setLineDash([8, 6]);
    mCtx.beginPath();
    for (let r = 0; r < state.rows; r++) {
      const yMid = by + (r + 0.5) * plateH;
      mCtx.moveTo(bx, yMid);
      mCtx.lineTo(bx + boardW, yMid);
    }
    if (state.paperMode === 'A4') {
      for (let c = 0; c < state.cols; c++) {
        const xMid = bx + (c + 0.5) * plateW;
        mCtx.moveTo(xMid, by);
        mCtx.lineTo(xMid, by + boardH);
      }
    }
    mCtx.stroke();
    mCtx.restore();
  }

  mCtx.save();
  mCtx.strokeStyle = '#0f172a';
  mCtx.lineWidth = 2.2;
  mCtx.beginPath();
  for (let c = 0; c <= state.cols; c++) {
    const x = bx + c * plateW;
    mCtx.moveTo(x, by);
    mCtx.lineTo(x, by + boardH);
  }
  for (let r = 0; r <= state.rows; r++) {
    const y = by + r * plateH;
    mCtx.moveTo(bx, y);
    mCtx.lineTo(bx + boardW, y);
  }
  mCtx.stroke();
  mCtx.restore();

  if (document.getElementById('showCellLabels').checked && plateW >= 24) {
    mCtx.save();
    const fSize = Math.max(10, Math.min(20, Math.floor(plateW * 0.22)));
    mCtx.font = `700 ${fSize}px monospace`;
    mCtx.textAlign = 'left';
    mCtx.textBaseline = 'top';
    for (let r = 0; r < state.rows; r++) {
      for (let c = 0; c < state.cols; c++) {
        const lbl = getPlateCode(r, c);
        const px = bx + c * plateW + 5;
        const py = by + r * plateH + 5;
        const tw = mCtx.measureText(lbl).width;
        mCtx.fillStyle = 'rgba(255, 255, 255, 0.88)';
        mCtx.fillRect(px - 2, py - 2, tw + 6, fSize + 5);
        mCtx.fillStyle = '#0f172a';
        mCtx.fillText(lbl, px + 1, py);
      }
    }
    mCtx.restore();
  }

  mCtx.save();
  mCtx.fillStyle = '#1e293b';
  const axisFont = Math.max(12, Math.min(24, Math.floor(Math.min(plateW, plateH) * 0.4)));
  mCtx.font = `700 ${axisFont}px monospace`;

  mCtx.textAlign = 'center';
  mCtx.textBaseline = 'bottom';
  for (let c = 0; c < state.cols; c++) {
    mCtx.fillText(getColLabel(c), bx + (c + 0.5) * plateW, by - 8);
  }
  mCtx.textAlign = 'right';
  mCtx.textBaseline = 'middle';
  for (let r = 0; r < state.rows; r++) {
    mCtx.fillText(getRowLabel(r), bx - 12, by + (r + 0.5) * plateH);
  }
  mCtx.restore();

  const wmText = document.getElementById('watermarkInput').value.trim();
  if (wmText) {
    drawDiagonalWatermark(mCtx, bx, by, boardW, boardH, wmText, 0.22);
  }

  mCanvas.toBlob((blob) => {
    mCanvas.width = 0; mCanvas.height = 0;
    if (blob) {
      triggerDownload(blob, `${codeName}_Manuscript_Grid_${state.cols}x${state.rows}.png`);
      showToast('ส่งออกผัง Manuscript (.PNG) สำเร็จ');
    }
  }, 'image/png');
}

function openZipExportModal() {
  if (!state.img) return;
  populateRowScopeSelect('exportRowScope');
  updateZipSummary();
  document.getElementById('exportProgressArea').style.display = 'none';
  document.getElementById('startZipBtn').disabled = false;
  document.getElementById('closeZipModalBtn').disabled = false;
  document.getElementById('cancelZipBtn').textContent = 'ยกเลิก';
  document.getElementById('cancelZipBtn').classList.remove('btn-soft-red');
  document.getElementById('zipExportModal').classList.add('open');
}

function updateZipSummary() {
  const scope = document.getElementById('exportRowScope').value;
  const plates = scope === 'ALL' ? (state.cols * state.rows) : state.cols;
  const sheets = plates * (state.paperMode === 'A3' ? 2 : 4);
  const { marginMM } = getPrintMarginSettings();
  document.getElementById('exportSummaryText').innerHTML =
    `จะสร้างไฟล์ภาพจำนวน <strong>${sheets.toLocaleString()} แผ่น</strong> (${plates.toLocaleString()} เพลต • ${state.paperMode})<br/>โหมดขอบปริ้น: <strong>${marginMM > 0 ? `เว้นขอบขาว ${marginMM} มม. + มาร์คตัดขอบ (พร้อม Fit to Page)` : 'เต็มแผ่น 0 มม.'}</strong>`;
  document.getElementById('exportLargeWarn').style.display = sheets > 800 ? 'block' : 'none';
}

function onCancelZipClick() {
  if (state.isExporting) {
    state.cancelExport = true;
    document.getElementById('exportProgressLabel').textContent = 'กำลังยกเลิก...';
  } else {
    closeModal('zipExportModal');
  }
}

async function runBatchZipExport() {
  if (!state.img || state.isExporting) return;
  state.isExporting = true;
  state.cancelExport = false;

  const scope = document.getElementById('exportRowScope').value;
  const fmt = document.getElementById('exportFormat').value;
  const dpi = parseInt(document.getElementById('exportDPI').value, 10) || 150;
  const folderMode = document.getElementById('exportFolderMode').value;
  const codeName = sanitizeFilename(document.getElementById('codeNameInput').value);
  const mime = fmt === 'png' ? 'image/png' : 'image/jpeg';
  const ext = fmt === 'png' ? 'png' : 'jpg';

  document.getElementById('startZipBtn').disabled = true;
  document.getElementById('closeZipModalBtn').disabled = true;
  const cancelBtn = document.getElementById('cancelZipBtn');
  cancelBtn.textContent = '✕ ยกเลิกการสร้าง';
  cancelBtn.classList.add('btn-soft-red');

  const progArea = document.getElementById('exportProgressArea');
  const progFill = document.getElementById('exportProgressFill');
  const progLabel = document.getElementById('exportProgressLabel');
  const progPct = document.getElementById('exportProgressPct');
  progFill.style.width = '0%';
  progPct.textContent = '0%';
  progArea.style.display = 'flex';

  const workCanvas = document.createElement('canvas');

  try {
    const zip = new PureZipBuilder();
    const sampleSheet = getSubSheetsForPlate(0, 0)[0];
    const sheetW = Math.round((sampleSheet.w_mm / 25.4) * dpi);
    const sheetH = Math.round((sampleSheet.h_mm / 25.4) * dpi);

    workCanvas.width = sheetW;
    workCanvas.height = sheetH;
    const workCtx = workCanvas.getContext('2d');

    const rowOrder = scope === 'ALL' ? getLogicalRowOrder() : [parseInt(scope, 10)];
    const colOrder = getLogicalColOrder();
    const totalPlates = rowOrder.length * colOrder.length;
    let processedPlates = 0;

    for (const r of rowOrder) {
      const rowLbl = getRowLabel(r);
      for (const c of colOrder) {
        if (state.cancelExport) throw new Error('CANCELLED');
        const plateCode = getPlateCode(r, c);
        const subSheets = getSubSheetsForPlate(r, c);

        for (const sh of subSheets) {
          renderPrintSheetToContext(workCtx, sheetW, sheetH, sh, codeName, plateCode);
          const blob = await new Promise(res => workCanvas.toBlob(res, mime, 0.94));
          if (!blob) throw new Error('หน่วยความจำไม่เพียงพอขณะสร้างภาพ');
          const buf = new Uint8Array(await blob.arrayBuffer());
          const fileName = `${codeName}_${plateCode}_${sh.tag}.${ext}`;
          const zipPath = folderMode === 'byRow' ? `Row_${rowLbl}/${fileName}` : fileName;
          zip.addFile(zipPath, buf);
        }

        processedPlates++;
        if (processedPlates % 4 === 0 || processedPlates === totalPlates) {
          const pct = Math.round((processedPlates / totalPlates) * 100);
          progFill.style.width = `${pct}%`;
          progPct.textContent = `${pct}%`;
          progLabel.textContent = `กำลังหั่นเพลตที่ ${processedPlates} / ${totalPlates}...`;
          await new Promise(res => setTimeout(res, 0));
        }
      }
    }

    progLabel.textContent = 'กำลังรวมไฟล์เป็น .ZIP...';
    await new Promise(res => setTimeout(res, 10));

    const scopeSuffix = scope === 'ALL' ? 'AllRows' : `Row_${getRowLabel(parseInt(scope, 10))}`;
    const zipBlob = zip.buildBlob();
    triggerDownload(zipBlob, `${codeName}_${scopeSuffix}_${state.paperMode}_${dpi}DPI.zip`);
    closeModal('zipExportModal');
    showToast('ส่งออกไฟล์ .ZIP สำเร็จ');
  } catch (err) {
    if (err.message === 'CANCELLED') {
      showToast('ยกเลิกการสร้างไฟล์ ZIP แล้ว');
      progArea.style.display = 'none';
    } else {
      alert(`เกิดข้อผิดพลาดระหว่างสร้างไฟล์ ZIP: ${err.message}\nแนะนำให้ลดความละเอียดเป็น 150 DPI เลือกไฟล์ JPG หรือส่งออกทีละแถว`);
    }
  } finally {
    workCanvas.width = 0;
    workCanvas.height = 0;
    state.isExporting = false;
    state.cancelExport = false;
    document.getElementById('startZipBtn').disabled = false;
    document.getElementById('closeZipModalBtn').disabled = false;
    cancelBtn.textContent = 'ยกเลิก';
    cancelBtn.classList.remove('btn-soft-red');
  }
}

// ============================================================================
// SAVE / LOAD OFFLINE PROJECT (.JSON)
// ============================================================================
function saveProjectJSON() {
  const payload = {
    version: '2.0',
    savedAt: new Date().toISOString(),
    codeName: document.getElementById('codeNameInput').value,
    cols: state.cols,
    rows: state.rows,
    paperMode: state.paperMode,
    fitMode: state.fitMode,
    imgZoom: state.imgZoom,
    panX: state.panX,
    panY: state.panY,
    rotation: state.rotation,
    flipH: state.flipH,
    brightness: state.brightness,
    contrast: state.contrast,
    saturation: state.saturation,
    bgColor: document.getElementById('bgColorInput').value,
    rowLabelType: document.getElementById('rowLabelType').value,
    rowDir: document.getElementById('rowDir').value,
    colDir: document.getElementById('colDir').value,
    printMargin: document.getElementById('printMarginSelect').value,
    includeCropMarks: document.getElementById('includeCropMarks').checked,
    includeTrimLabel: document.getElementById('includeTrimLabel').checked,
    showPlateGrid: document.getElementById('showPlateGrid').checked,
    showSubGrid: document.getElementById('showSubGrid').checked,
    showCellLabels: document.getElementById('showCellLabels').checked,
    watermark: document.getElementById('watermarkInput').value,
    imgDataUrl: state.imgDataUrl
  };
  const codeName = sanitizeFilename(payload.codeName);
  const blob = new Blob([JSON.stringify(payload)], { type: 'application/json' });
  triggerDownload(blob, `${codeName}_Project.json`);
  showToast('บันทึกโปรเจกต์ (.json) เรียบร้อย');
}

function loadProjectJSON(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (ev) => {
    try {
      const data = JSON.parse(ev.target.result);
      document.getElementById('codeNameInput').value = data.codeName || 'CODE_01';
      document.getElementById('colsInput').value = data.cols || 20;
      document.getElementById('rowsInput').value = data.rows || 12;
      state.cols = data.cols || 20;
      state.rows = data.rows || 12;
      setPaperMode(data.paperMode || 'A3');
      setFitMode(data.fitMode || 'fit');

      state.imgZoom = data.imgZoom || 1.0;
      state.panX = data.panX || 0;
      state.panY = data.panY || 0;
      state.rotation = data.rotation || 0;
      state.flipH = !!data.flipH;
      state.brightness = data.brightness ?? 100;
      state.contrast = data.contrast ?? 100;
      state.saturation = data.saturation ?? 100;

      document.getElementById('imgZoomSlider').value = Math.round(state.imgZoom * 100);
      document.getElementById('imgZoomVal').textContent = `${Math.round(state.imgZoom * 100)}%`;
      document.getElementById('btnFlipH').classList.toggle('btn-active', state.flipH);
      document.getElementById('brightSlider').value = state.brightness;
      document.getElementById('contrastSlider').value = state.contrast;
      document.getElementById('satSlider').value = state.saturation;
      document.getElementById('brightVal').textContent = `${state.brightness}%`;
      document.getElementById('contrastVal').textContent = `${state.contrast}%`;
      document.getElementById('satVal').textContent = `${state.saturation}%`;

      document.getElementById('bgColorInput').value = data.bgColor || '#ffffff';
      document.getElementById('rowLabelType').value = data.rowLabelType || 'ALPHA';
      document.getElementById('rowDir').value = data.rowDir || 'B2T';
      document.getElementById('colDir').value = data.colDir || 'L2R';

      if (data.printMargin !== undefined) {
        document.getElementById('printMarginSelect').value = String(data.printMargin);
      }
      document.getElementById('includeCropMarks').checked = data.includeCropMarks !== false;
      document.getElementById('includeTrimLabel').checked = data.includeTrimLabel !== false;
      onPrintMarginChange();

      document.getElementById('showPlateGrid').checked = data.showPlateGrid !== false;
      document.getElementById('showSubGrid').checked = data.showSubGrid !== false;
      document.getElementById('showCellLabels').checked = data.showCellLabels !== false;
      document.getElementById('watermarkInput').value = data.watermark ?? '';

      if (data.imgDataUrl) {
        const img = new Image();
        img.onload = () => {
          state.img = img;
          state.imgDataUrl = data.imgDataUrl;
          document.getElementById('imgDimBadge').textContent = `${img.naturalWidth}×${img.naturalHeight} px`;
          setExportButtonsEnabled(true);
          updateStats();
          updateDpiIndicator();
          if (window.innerWidth <= 768) switchMobileTab('canvas');
          fitViewportToScreen();
          showToast('เปิดไฟล์โปรเจกต์สำเร็จ');
        };
        img.src = data.imgDataUrl;
      } else {
        updateStats();
        updateDpiIndicator();
        fitViewportToScreen();
        showToast('เปิดไฟล์โปรเจกต์สำเร็จ');
      }
    } catch (err) {
      alert('ไม่สามารถเปิดไฟล์โปรเจกต์ได้ กรุณาตรวจสอบไฟล์ .json');
    }
  };
  reader.readAsText(file);
  event.target.value = '';
}

// ============================================================================
// BOOTSTRAP & RESIZE OBSERVER
// ============================================================================
if (window.ResizeObserver) {
  new ResizeObserver(() => resizeCanvas()).observe(canvasWrap);
} else {
  window.addEventListener('resize', resizeCanvas);
}

initSecurity();
onPrintMarginChange();
updateStats();
resizeCanvas();
fitViewportToScreen();
</script>
</body>
</html>
