<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#8c5eff">
<title>Ledger</title>
<link rel="manifest" href="manifest.json">
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%238c5eff'/%3E%3Crect x='8' y='16' width='48' height='36' rx='6' fill='%23a78bfa' stroke='%233b3b6d' stroke-width='2.5'/%3E%3Cpath d='M12 12h16a4 4 0 0 1 4 4v32H12a2 2 0 0 1-2-2V14a2 2 0 0 1 2-2zm40 0H36a4 4 0 0 0-4 4v32h20a2 2 0 0 0 2-2V14a2 2 0 0 0-2-2z' fill='%23ffffff' stroke='%233b3b6d' stroke-width='2.5'/%3E%3Ccircle cx='21' cy='23' r='6' fill='%23fef08a' stroke='%233b3b6d' stroke-width='2'/%3E%3Ctext x='21' y='26.5' text-anchor='middle' font-size='9' font-weight='bold' fill='%233b3b6d' font-family='sans-serif'%3E$%3C/text%3E%3Crect x='37' y='17' width='12' height='5' rx='1.5' fill='%23fef08a' stroke='%233b3b6d' stroke-width='1.8'/%3E%3Cline x1='15' y1='34' x2='27' y2='34' stroke='%233b3b6d' stroke-width='2' stroke-linecap='round'/%3E%3Cline x1='15' y1='39' x2='27' y2='39' stroke='%233b3b6d' stroke-width='2' stroke-linecap='round'/%3E%3Cline x1='37' y1='28' x2='49' y2='28' stroke='%233b3b6d' stroke-width='2' stroke-linecap='round'/%3E%3Cline x1='37' y1='34' x2='49' y2='34' stroke='%233b3b6d' stroke-width='2' stroke-linecap='round'/%3E%3Cline x1='37' y1='40' x2='45' y2='40' stroke='%233b3b6d' stroke-width='2' stroke-linecap='round'/%3E%3C/svg%3E">
<script src="https://accounts.google.com/gsi/client" async defer></script>
<script>
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
      navigator.serviceWorker.register('sw.js').catch(() => {});
    });
  }
</script>
<style>
  :root {
    --primary: #4f46e5;
    --primary-hover: #4338ca;
    --splash-bg: #8c5eff;
    --bg-main: #f8fafc;
    --card-bg: #ffffff;
    --text-main: #0f172a;
    --text-muted: #64748b;
    --border-color: #e2e8f0;
    --success: #059669;
    --success-bg: #ecfdf5;
    --danger: #ef4444;
    --danger-bg: #fee2e2;
    --warn: #d97706;
    --warn-bg: #fffbeb;
  }
  * { box-sizing: border-box; font-family: 'Inter', system-ui, -apple-system, sans-serif; }
  body { margin: 0; background: var(--bg-main); color: var(--text-main); padding: 16px 16px 110px; }

  /* SPLASH SCREEN */
  #splashScreen {
    position: fixed;
    inset: 0;
    background: var(--splash-bg);
    z-index: 9999;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: opacity 0.4s ease, visibility 0.4s ease;
  }
  #splashScreen.hide {
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
  }
  .splash-center {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
  }
  .splash-icon {
    width: 96px;
    height: 96px;
    filter: drop-shadow(0 10px 24px rgba(0,0,0,0.18));
  }
  .splash-title {
    color: #ffffff;
    font-size: 32px;
    font-weight: 700;
    letter-spacing: 0.4px;
    margin: 0;
  }
  .splash-loader-wrap {
    position: absolute;
    bottom: 56px;
    left: 50%;
    transform: translateX(-50%);
    width: 180px;
    height: 3px;
    background: rgba(255, 255, 255, 0.28);
    border-radius: 999px;
    overflow: hidden;
  }
  .splash-loader-bar {
    width: 45%;
    height: 100%;
    background: #ffffff;
    border-radius: 999px;
    animation: splashSlide 1.1s ease-in-out infinite;
  }
  @keyframes splashSlide {
    0% { transform: translateX(-100%); }
    100% { transform: translateX(260%); }
  }

  .page { display: none; max-width: 520px; margin: 0 auto; }
  .page.active { display: block; }
  #pageHistory { max-width: 1020px; }

  header { margin-bottom: 20px; text-align: center; }
  h1 { font-size: 26px; font-weight: 800; color: var(--text-main); margin: 0; letter-spacing: -0.5px; }
  .subtitle { font-size: 14px; color: var(--text-muted); margin-top: 4px; }

  /* Google Drive Sync Bar */
  .sync-card {
    background: var(--card-bg);
    border-radius: 16px;
    padding: 14px 16px;
    border: 1px solid var(--border-color);
    box-shadow: 0 2px 4px rgba(0,0,0,0.03);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    flex-wrap: wrap;
  }
  .sync-info { display: flex; flex-direction: column; gap: 3px; min-width: 0; flex: 1; }
  .sync-title { font-size: 13px; font-weight: 700; color: var(--text-main); display: flex; align-items: center; gap: 6px; }
  .sync-dot { width: 8px; height: 8px; border-radius: 50%; background: #94a3b8; flex-shrink: 0; }
  .sync-dot.ok { background: var(--success); }
  .sync-dot.busy { background: var(--warn); }
  .sync-dot.err { background: var(--danger); }
  .sync-sub { font-size: 12px; color: var(--text-muted); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .sync-btns { display: flex; gap: 6px; flex-shrink: 0; }
  .grid-cards { display: grid; grid-template-columns: 1fr; gap: 14px; margin-top: 16px; }
  .card {
    background: var(--card-bg);
    border-radius: 20px;
    padding: 20px;
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05), 0 2px 4px -1px rgba(0,0,0,0.03);
    border: 1px solid var(--border-color);
  }

  .branch-card {
    cursor: pointer;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 130px;
    position: relative;
    overflow: hidden;
    transition: transform 0.15s;
  }
  .branch-card:active { transform: scale(0.99); }
  .branch-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 6px; height: 100%;
    background: var(--primary);
  }
  .branch-name {
    font-size: 20px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }
  .branch-meta {
    font-size: 13px;
    color: var(--text-muted);
    margin-top: 12px;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  label { display: block; font-size: 13px; font-weight: 600; color: var(--text-muted); margin: 14px 0 6px; }
  input {
    width: 100%;
    padding: 13px 14px;
    font-size: 16px;
    border: 1.5px solid var(--border-color);
    border-radius: 12px;
    outline: none;
    background: #f8fafc;
    color: var(--text-main);
  }
  input:focus { border-color: var(--primary); background: #fff; }

  .split-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .split-col label {
    margin: 14px 0 6px;
    font-size: 12px;
  }

  .toggle-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 11px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    border: 1.5px solid var(--border-color);
    background: #f1f5f9;
    color: var(--text-muted);
    flex: 0 0 auto;
  }
  .toggle-pill.on {
    background: #eef2ff;
    border-color: var(--primary);
    color: var(--primary);
  }
  .toggle-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #94a3b8;
  }
  .toggle-pill.on .toggle-dot {
    background: var(--primary);
  }

  .row { display: flex; gap: 10px; margin-top: 20px; }
  button {
    flex: 1;
    padding: 14px;
    font-size: 15px;
    font-weight: 600;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
  }
  button:active { transform: scale(0.98); }
  .btn-primary { background: var(--primary); color: #fff; }
  .btn-primary:hover { background: var(--primary-hover); }
  .btn-secondary { background: #e2e8f0; color: var(--text-main); }
  .btn-success { background: var(--success); color: #fff; }
  .btn-danger { background: var(--danger-bg); color: var(--danger); }
  .btn-sm { padding: 8px 12px; font-size: 13px; flex: 0 0 auto; border-radius: 8px; }
  .back-btn { width: auto; padding: 8px 16px; font-size: 14px; margin-bottom: 12px; }

  .result-card {
    background: var(--success-bg);
    border: 1px solid #a7f3d0;
    border-radius: 16px;
    padding: 18px;
    margin-top: 20px;
    display: none;
  }
  .result-title { font-size: 12px; font-weight: 700; color: var(--success); text-transform: uppercase; letter-spacing: 0.05em; }
  .result-big { font-size: 32px; font-weight: 800; color: #047857; margin: 6px 0; }
  .result-details { font-size: 14px; color: #065f46; line-height: 1.6; border-top: 1px solid #a7f3d0; padding-top: 10px; margin-top: 10px; }

  .denom-card { margin-top: 16px; }
  .denom-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 14px;
  }
  .denom-title {
    font-size: 17px;
    font-weight: 800;
    color: var(--text-main);
    margin: 0;
  }
  .denom-sub {
    font-size: 12px;
    color: var(--text-muted);
    margin-top: 2px;
  }
  .denom-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .denom-row {
    display: grid;
    grid-template-columns: 76px 18px 1fr 18px 96px;
    align-items: center;
    gap: 6px;
  }
  .denom-note {
    font-size: 15px;
    font-weight: 700;
    background: #eef2ff;
    color: #3730a3;
    padding: 9px 10px;
    border-radius: 10px;
    text-align: center;
  }
  .denom-sym {
    text-align: center;
    font-weight: 700;
    color: var(--text-muted);
    font-size: 14px;
  }
  .denom-input {
    padding: 9px 10px;
    font-size: 16px;
    font-weight: 600;
    text-align: center;
    border-radius: 10px;
  }
  .denom-total {
    text-align: right;
    font-size: 14px;
    font-weight: 700;
    color: var(--text-main);
    white-space: nowrap;
  }
  .gpay-row {
    margin-top: 14px;
    padding-top: 14px;
    border-top: 1px dashed var(--border-color);
  }
  .gpay-row label { margin-top: 0; }
  .denom-summary {
    margin-top: 16px;
    padding: 14px;
    background: #f8fafc;
    border: 1px solid var(--border-color);
    border-radius: 14px;
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 8px 12px;
    font-size: 14px;
  }
  .denom-summary span:nth-child(odd) { color: var(--text-muted); }
  .denom-summary span:nth-child(even) { text-align: right; font-weight: 700; color: var(--text-main); }
  .denom-summary .grand-label { color: var(--text-main); font-weight: 700; padding-top: 6px; border-top: 1px solid var(--border-color); }
  .denom-summary .grand-val { color: var(--primary); font-size: 16px; padding-top: 6px; border-top: 1px solid var(--border-color); }

  .tally-status {
    margin-top: 12px;
    padding: 13px 14px;
    border-radius: 12px;
    font-size: 14px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    flex-wrap: wrap;
  }
  .tally-status.neutral {
    background: #f1f5f9;
    color: var(--text-muted);
    border: 1px solid var(--border-color);
  }
  .tally-status.matched {
    background: var(--success-bg);
    color: #047857;
    border: 1px solid #a7f3d0;
  }
  .tally-status.shortage {
    background: var(--danger-bg);
    color: #b91c1c;
    border: 1px solid #fecaca;
  }
  .tally-status.excess {
    background: var(--warn-bg);
    color: #b45309;
    border: 1px solid #fde68a;
  }
  .table-wrap {
    background: var(--card-bg);
    border-radius: 18px;
    border: 1px solid var(--border-color);
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
    white-space: nowrap;
  }
  thead th {
    background: #f1f5f9;
    color: var(--text-muted);
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    padding: 13px 14px;
    text-align: right;
    border-bottom: 1px solid var(--border-color);
  }
  thead th:first-child, thead th:nth-child(2), thead th:nth-child(3), thead th:last-child { text-align: left; }
  tbody td {
    padding: 13px 14px;
    border-bottom: 1px solid var(--border-color);
    text-align: right;
    color: var(--text-main);
  }
  tbody td:first-child, tbody td:nth-child(2), tbody td:nth-child(3), tbody td:last-child { text-align: left; }
  tbody tr:last-child td { border-bottom: none; }
  tbody tr.editing-row { background: #eef2ff; }
  .td-week { font-weight: 700; color: var(--primary); }
  .wk-link-btn {
    background: #eef2ff;
    color: var(--primary);
    border: 1px solid #c7d2fe;
    border-radius: 8px;
    padding: 5px 11px;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    flex: 0 0 auto;
    min-width: 36px;
  }
  .wk-link-btn:hover { background: var(--primary); color: #ffffff; }
  .td-date { color: var(--text-muted); font-size: 13px; }
  .td-closing { font-weight: 700; color: var(--success); background: #f0fdf4; }
  .td-actions { display: flex; gap: 6px; }
  .gpay-cell {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    margin: 0;
    font-size: 14px;
    font-weight: 500;
    color: var(--text-main);
    cursor: pointer;
    user-select: none;
  }
  .gpay-tick {
    width: 18px;
    height: 18px;
    margin: 0;
    padding: 0;
    accent-color: var(--success);
    cursor: pointer;
    flex-shrink: 0;
  }
  .gpay-amt-text.ticked {
    color: var(--success);
    font-weight: 700;
  }
  .pill-ok {
    display: inline-block;
    padding: 3px 8px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
    background: var(--success-bg);
    color: #047857;
  }
  .pill-diff {
    display: inline-block;
    padding: 3px 8px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
    background: var(--danger-bg);
    color: #b91c1c;
  }
  .pill-excess {
    display: inline-block;
    padding: 3px 8px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
    background: var(--warn-bg);
    color: #b45309;
  }

  .edit-box { margin-bottom: 16px; border: 2px solid var(--primary); }
  .wk-close {
    margin-top: 14px;
    padding: 12px 14px;
    background: var(--success-bg);
    border-radius: 12px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-weight: 700;
    color: var(--success);
    font-size: 15px;
  }
  .wk-close.negative {
    background: var(--danger-bg);
    color: #dc2626;
  }

  .summary-card { margin-top: 16px; }
  .summary-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    margin-bottom: 14px;
    flex-wrap: wrap;
  }
  .summary-title {
    font-size: 18px;
    font-weight: 800;
    color: var(--text-main);
    margin: 0;
  }
  .summary-grid {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 10px 14px;
    font-size: 14px;
  }
  .summary-grid span:nth-child(odd) { color: var(--text-muted); }
  .summary-grid span:nth-child(even) { text-align: right; font-weight: 700; color: var(--text-main); }

  .num-weeks-bar {
    display: flex;
    align-items: center;
    gap: 8px;
    background: #f8fafc;
    border: 1px solid var(--border-color);
    border-radius: 14px;
    padding: 10px 12px;
    margin-bottom: 12px;
    flex-wrap: wrap;
  }
  .num-weeks-label {
    font-size: 13px;
    font-weight: 600;
    color: var(--text-muted);
    white-space: nowrap;
  }
  .num-weeks-input {
    width: 82px;
    padding: 8px 10px;
    font-size: 15px;
    font-weight: 700;
    text-align: center;
    border-radius: 10px;
    background: #ffffff;
  }
  .mode-group {
    display: flex;
    gap: 6px;
    margin-left: auto;
  }
  .mode-btn {
    padding: 8px 12px;
    font-size: 13px;
    font-weight: 600;
    border-radius: 8px;
    background: #e2e8f0;
    color: var(--text-main);
    flex: 0 0 auto;
  }
  .mode-btn.active {
    background: var(--primary);
    color: #ffffff;
  }

  .week-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 10px 0 16px;
  }
  .week-chip {
    flex: 0 0 auto;
    padding: 8px 13px;
    font-size: 13px;
    font-weight: 600;
    border-radius: 999px;
    background: #f1f5f9;
    color: var(--text-main);
    border: 1.5px solid var(--border-color);
    cursor: pointer;
    transition: all 0.15s;
  }
  .week-chip.selected {
    background: var(--primary);
    color: #ffffff;
    border-color: var(--primary);
  }
  .chip-actions {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .muted-note {
    font-size: 13px;
    color: var(--text-muted);
    text-align: center;
    padding: 14px 8px;
    background: #f8fafc;
    border-radius: 12px;
  }

  .nav {
    position: fixed;
    left: 16px; right: 16px; bottom: 16px;
    display: flex;
    gap: 8px;
    padding: 8px;
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(10px);
    border-radius: 24px;
    border: 1px solid var(--border-color);
    box-shadow: 0 10px 25px -5px rgba(0,0,0,0.12);
    max-width: 500px;
    margin: 0 auto;
    z-index: 100;
  }
  .nav button { flex: 1; padding: 12px; font-size: 14px; background: transparent; color: var(--text-muted); border-radius: 20px; }
  .nav button.active { background: var(--primary); color: #fff; font-weight: 700; }

  .badge { background: #e0e7ff; color: #4338ca; padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: 600; white-space: nowrap; }
  .empty-state { text-align: center; padding: 40px 16px; color: var(--text-muted); }
  .settings-card { display: flex; flex-direction: column; gap: 12px; padding: 14px 16px; }
  .settings-row { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
  .settings-actions { display: flex; gap: 8px; flex-shrink: 0; }
  .settings-subrow {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 10px;
    border-top: 1px solid var(--border-color);
    font-size: 13px;
    color: var(--text-muted);
  }

  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.45);
    display: none;
    align-items: center;
    justify-content: center;
    padding: 16px;
    z-index: 200;
  }
  .modal-backdrop.open { display: flex; }
  .modal-card {
    background: #ffffff;
    border-radius: 20px;
    padding: 20px;
    width: 100%;
    max-width: 360px;
    box-shadow: 0 20px 40px -10px rgba(15, 23, 42, 0.25);
  }
  .modal-title { margin: 0 0 8px; font-size: 18px; font-weight: 800; color: var(--text-main); }
  .modal-msg { margin: 0 0 18px; font-size: 14px; color: var(--text-muted); line-height: 1.5; }
  .week-modal-card {
    background: #ffffff;
    border-radius: 20px;
    padding: 20px;
    width: 100%;
    max-width: 440px;
    max-height: 86vh;
    overflow-y: auto;
    box-shadow: 0 20px 40px -10px rgba(15, 23, 42, 0.28);
  }
  .week-modal-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 14px;
    padding-bottom: 12px;
    border-bottom: 1px solid var(--border-color);
  }
  .week-modal-close {
    flex: 0 0 auto;
    width: 34px;
    height: 34px;
    padding: 0;
    border-radius: 10px;
    background: #f1f5f9;
    color: var(--text-main);
    font-size: 18px;
    font-weight: 700;
  }
  .week-modal-section {
    margin-top: 14px;
    padding-top: 14px;
    border-top: 1px dashed var(--border-color);
  }
  .week-modal-sec-title {
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--text-muted);
    margin: 0 0 10px;
  }
  .week-denom-mini {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 6px 12px;
    font-size: 13px;
    background: #f8fafc;
    border: 1px solid var(--border-color);
    border-radius: 12px;
    padding: 10px 12px;
    margin-bottom: 10px;
  }
  .week-denom-mini span:nth-child(odd) { color: var(--text-muted); }
  .week-denom-mini span:nth-child(even) { text-align: right; font-weight: 700; color: var(--text-main); }
</style>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
</head>
<body>

<!-- SPLASH SCREEN -->
<div id="splashScreen">
  <div class="splash-center">
    <svg class="splash-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
      <rect x="4" y="14" width="56" height="40" rx="7" fill="#a78bfa" stroke="#3b3b6d" stroke-width="2.5"/>
      <path d="M24 54h16l-2 4H26l-2-4z" fill="#a78bfa" stroke="#3b3b6d" stroke-width="2.2" stroke-linejoin="round"/>
      <path d="M10 10h18a4 4 0 0 1 4 4v36H10a2 2 0 0 1-2-2V12a2 2 0 0 1 2-2zm44 0H36a4 4 0 0 0-4 4v36h22a2 2 0 0 0 2-2V12a2 2 0 0 0-2-2z" fill="#ffffff" stroke="#3b3b6d" stroke-width="2.5"/>
      <path d="M10 46h22v4H10a2 2 0 0 1-2-2v-2h2zm22 0h22a2 2 0 0 1 2 2v2H32v-4z" fill="#fef08a"/>
      <circle cx="20" cy="22" r="7" fill="#fef08a" stroke="#3b3b6d" stroke-width="2.2"/>
      <text x="20" y="25.5" text-anchor="middle" font-size="10" font-weight="800" fill="#3b3b6d" font-family="sans-serif">$</text>
      <rect x="37" y="15" width="14" height="5.5" rx="2" fill="#fef08a" stroke="#3b3b6d" stroke-width="2"/>
      <rect x="21" y="34" width="7" height="7" rx="1.5" fill="#fef08a" stroke="#3b3b6d" stroke-width="2"/>
      <line x1="12" y1="33" x2="18" y2="33" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
      <line x1="12" y1="37" x2="18" y2="37" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
      <line x1="12" y1="41" x2="18" y2="41" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
      <line x1="37" y1="26" x2="51" y2="26" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
      <line x1="37" y1="31" x2="51" y2="31" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
      <line x1="37" y1="36" x2="51" y2="36" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
      <line x1="37" y1="41" x2="46" y2="41" stroke="#3b3b6d" stroke-width="2.2" stroke-linecap="round"/>
    </svg>
    <h1 class="splash-title">Ledger</h1>
  </div>
  <div class="splash-loader-wrap">
    <div class="splash-loader-bar"></div>
  </div>
</div>

<!-- PAGE 1: BRANCH SELECTOR -->
<div class="page active" id="pageBranch">
  <header>
    <h1>Select Branch</h1>
    <div class="subtitle">Choose a branch to open its weekly tally</div>
  </header>

  <!-- GOOGLE DRIVE AUTO-SYNC BAR -->
  <div class="sync-card">
    <div class="sync-info">
      <div class="sync-title">
        <span class="sync-dot" id="syncDot"></span>
        <span id="syncStatusTitle">Google Drive Sync</span>
      </div>
      <div class="sync-sub" id="syncStatusSub">Not connected (saving locally)</div>
    </div>
    <div class="sync-btns">
      <button type="button" class="btn-primary btn-sm" id="googleSignInBtn" onclick="connectGoogleDrive()">Connect</button>
      <button type="button" class="btn-secondary btn-sm" id="googleSyncNowBtn" style="display:none;" onclick="manualSyncDrive()">Sync Now</button>
      <button type="button" class="btn-danger btn-sm" id="googleSignOutBtn" style="display:none;" onclick="disconnectGoogleDrive()">Sign Out</button>
    </div>
  </div>

  <div class="grid-cards" id="branchGrid"></div>
  <div style="margin-top: 24px;">
    <button class="btn-primary" style="width: 100%;" onclick="switchPage('settings')">+ Manage Branches</button>
  </div>
</div>

<!-- PAGE 2: TALLY -->
<div class="page" id="pageTally">
  <header>
    <button class="btn-secondary back-btn" onclick="switchPage('branch')">← All Branches</button>
    <h1 id="tallyBranchTitle">Branch Name</h1>
  </header>

  <div class="card">
    <label style="margin-top: 0;">Opening cash in hand (₹)</label>
    <input id="open" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">

    <label>This week's collection (₹)</label>
    <input id="coll" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">

    <div id="singleLentGroup">
      <label>Amount lent out, face value (₹)</label>
      <input id="lentSingle" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">
    </div>

    <div id="splitLentGroup" class="split-grid" style="display: none;">
      <div class="split-col">
        <label>Lent 78% face value (₹)</label>
        <input id="lent78" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">
      </div>
      <div class="split-col">
        <label>Lent 95% base amount (₹)</label>
        <input id="lent95" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">
      </div>
    </div>

    <label>Miscellaneous charges (₹)</label>
    <input id="misc" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">

    <div class="row">
      <button class="btn-secondary" type="button" onclick="calculateTally()">Calculate</button>
      <button class="btn-primary" type="button" onclick="saveTally()">Save Week</button>
    </div>

    <div class="result-card" id="resultCard">
      <div class="result-title">Closing Cash in Hand</div>
      <div class="result-big" id="closingDisplay">₹ 0</div>
      <div class="result-details" id="detailDisplay"></div>
    </div>
  </div>

  <div class="card denom-card">
    <div class="denom-header">
      <div>
        <h2 class="denom-title">Cash Denomination &amp; GPay</h2>
        <div class="denom-sub">Count notes + GPay to tally with closing cash in hand</div>
      </div>
      <button type="button" class="btn-secondary btn-sm" onclick="clearDenominations()">Clear</button>
    </div>

    <div class="denom-list">
      <div class="denom-row">
        <span class="denom-note">₹ 500</span>
        <span class="denom-sym">&times;</span>
        <input id="note500" class="denom-input" type="number" inputmode="numeric" min="0" placeholder="0" oninput="updateDenominationTally()">
        <span class="denom-sym">=</span>
        <span id="sum500" class="denom-total">₹ 0</span>
      </div>
      <div class="denom-row">
        <span class="denom-note">₹ 200</span>
        <span class="denom-sym">&times;</span>
        <input id="note200" class="denom-input" type="number" inputmode="numeric" min="0" placeholder="0" oninput="updateDenominationTally()">
        <span class="denom-sym">=</span>
        <span id="sum200" class="denom-total">₹ 0</span>
      </div>
      <div class="denom-row">
        <span class="denom-note">₹ 100</span>
        <span class="denom-sym">&times;</span>
        <input id="note100" class="denom-input" type="number" inputmode="numeric" min="0" placeholder="0" oninput="updateDenominationTally()">
        <span class="denom-sym">=</span>
        <span id="sum100" class="denom-total">₹ 0</span>
      </div>
      <div class="denom-row">
        <span class="denom-note">₹ 50</span>
        <span class="denom-sym">&times;</span>
        <input id="note50" class="denom-input" type="number" inputmode="numeric" min="0" placeholder="0" oninput="updateDenominationTally()">
        <span class="denom-sym">=</span>
        <span id="sum50" class="denom-total">₹ 0</span>
      </div>
      <div class="denom-row">
        <span class="denom-note">₹ 20</span>
        <span class="denom-sym">&times;</span>
        <input id="note20" class="denom-input" type="number" inputmode="numeric" min="0" placeholder="0" oninput="updateDenominationTally()">
        <span class="denom-sym">=</span>
        <span id="sum20" class="denom-total">₹ 0</span>
      </div>
      <div class="denom-row">
        <span class="denom-note">₹ 10</span>
        <span class="denom-sym">&times;</span>
        <input id="note10" class="denom-input" type="number" inputmode="numeric" min="0" placeholder="0" oninput="updateDenominationTally()">
        <span class="denom-sym">=</span>
        <span id="sum10" class="denom-total">₹ 0</span>
      </div>
    </div>

    <div class="gpay-row">
      <label for="gpayAmt">GPay amount (₹)</label>
      <input id="gpayAmt" type="number" inputmode="decimal" placeholder="0" oninput="updateDenominationTally()">
    </div>

    <div class="denom-summary">
      <span>Notes Cash Total</span><span id="denomCashTotal">₹ 0</span>
      <span>GPay Amount</span><span id="denomGpayTotal">₹ 0</span>
      <span class="grand-label">Counted Total (Cash + GPay)</span><span id="denomGrandTotal" class="grand-val">₹ 0</span>
      <span>Calculated Closing Cash</span><span id="denomExpectedClosing">₹ 0</span>
    </div>

    <div id="denomTallyStatus" class="tally-status neutral">
      <span>Enter note counts or GPay to check tally</span>
      <span></span>
    </div>
  </div>
</div>

<!-- PAGE 3: HISTORY -->
<div class="page" id="pageHistory">
  <header>
    <button class="btn-secondary back-btn" onclick="switchPage('branch')">← All Branches</button>
    <h1 id="historyBranchTitle">History</h1>
    <div class="subtitle">Tap a Wk number to view that week's full tally</div>
  </header>

  <div id="historyEditContainer"></div>
  <div id="historyTableContainer"></div>
  <div id="wholeWeeksTallyContainer"></div>
  <div id="chooseWeeksTallyContainer"></div>
</div>

<!-- PAGE 4: SETTINGS -->
<div class="page" id="pageSettings">
  <header>
    <h1>Branch Settings</h1>
    <div class="subtitle">Add, rename, or configure branch lending options</div>
  </header>
  <div class="card">
    <label style="margin-top: 0;">New Branch Name</label>
    <div class="row" style="margin-top: 0;">
      <input id="newBranchName" type="text" placeholder="e.g. Friday Branch">
      <button class="btn-primary" style="flex: 0 0 auto; padding: 0 22px;" type="button" onclick="addNewBranch()">Add</button>
    </div>
    <div class="settings-subrow" style="margin-top: 14px;">
      <span>Split Lending (78% + 95%)</span>
      <button type="button" id="newBranchSplitToggle" class="toggle-pill" onclick="toggleNewBranchSplit()">
        <span class="toggle-dot"></span>
        <span id="newBranchSplitLabel">OFF</span>
      </button>
    </div>
  </div>

  <h2 style="font-size: 16px; color: var(--text-muted); margin: 22px 0 10px; padding-left: 4px;">Active Branches</h2>
  <div class="grid-cards" id="settingsBranchList" style="margin-top: 0;"></div>

  <div style="margin-top: 24px;">
    <button class="btn-secondary" style="width: 100%;" type="button" onclick="switchPage('branch')">Done</button>
  </div>
</div>

<!-- BOTTOM NAVIGATION -->
<div class="nav" id="mainNav" style="display: none;">
  <button id="navTabTally" class="active" type="button" onclick="switchPage('tally')">Tally</button>
  <button id="navTabHistory" type="button" onclick="switchPage('history')">History</button>
</div>

<!-- IN-PAGE CONFIRMATION MODAL -->
<div class="modal-backdrop" id="confirmModal" role="dialog" aria-modal="true" onclick="if (event.target.id === 'confirmModal') closeConfirmModal()">
  <div class="modal-card">
    <h3 class="modal-title" id="confirmTitle">Confirm</h3>
    <p class="modal-msg" id="confirmMsg">Are you sure?</p>
    <div class="row" style="margin-top: 0;">
      <button type="button" class="btn-secondary" onclick="closeConfirmModal()">Cancel</button>
      <button type="button" class="btn-danger" onclick="runConfirmAction()">Delete</button>
    </div>
  </div>
</div>

<!-- WEEK TALLY POP-UP MODAL -->
<div class="modal-backdrop" id="weekTallyModal" role="dialog" aria-modal="true" onclick="if (event.target.id === 'weekTallyModal') closeWeekTallyModal()">
  <div class="week-modal-card">
    <div class="week-modal-head">
      <div>
        <h3 class="modal-title" id="weekModalTitle" style="margin: 0;">Week 1 Tally</h3>
        <div class="denom-sub" id="weekModalSub">Date</div>
      </div>
      <button type="button" class="week-modal-close" aria-label="Close" onclick="closeWeekTallyModal()">&times;</button>
    </div>
    <div id="weekModalBody"></div>
    <div class="row" style="margin-top: 16px;">
      <button type="button" class="btn-primary" onclick="closeWeekTallyModal()">Close</button>
    </div>
  </div>
</div>

<!-- EXIT APP POP-UP MODAL -->
<div class="modal-backdrop" id="exitModal" role="dialog" aria-modal="true" onclick="if (event.target.id === 'exitModal') cancelExitApp()">
  <div class="modal-card">
    <h3 class="modal-title">Exit App?</h3>
    <p class="modal-msg">Do you want to exit Ledger?</p>
    <div class="row" style="margin-top: 0;">
      <button type="button" class="btn-secondary" onclick="cancelExitApp()">Stay</button>
      <button type="button" class="btn-danger" onclick="confirmExitApp()">Exit</button>
    </div>
  </div>
</div>
<script>
/* =========================================================
   GOOGLE DRIVE OAUTH & AUTO-SYNC CONFIGURATION
   Replace with your Web Application OAuth Client ID
   ========================================================= */
const GOOGLE_CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';
const GOOGLE_SCOPES = 'https://www.googleapis.com/auth/drive.appdata https://www.googleapis.com/auth/userinfo.email';
const DRIVE_BACKUP_FILENAME = 'weekly_tally_backup.json';

let tokenClient = null;
let driveAccessToken = null;
let tokenExpiresAt = 0;
let linkedEmail = localStorage.getItem('tally_google_email') || '';
let driveSyncTimer = null;
let isSyncing = false;

window.addEventListener('load', () => {
  setTimeout(() => {
    const splash = document.getElementById('splashScreen');
    if (splash) splash.classList.add('hide');
  }, 1200);
});

function setSyncUI(state, title, subtitle) {
  const dot = document.getElementById('syncDot');
  const titleEl = document.getElementById('syncStatusTitle');
  const subEl = document.getElementById('syncStatusSub');
  const signInBtn = document.getElementById('googleSignInBtn');
  const syncNowBtn = document.getElementById('googleSyncNowBtn');
  const signOutBtn = document.getElementById('googleSignOutBtn');

  if (dot) dot.className = 'sync-dot' + (state ? ' ' + state : '');
  if (titleEl && title) titleEl.textContent = title;
  if (subEl && subtitle) subEl.textContent = subtitle;

  const isConnected = Boolean(linkedEmail);
  if (signInBtn) signInBtn.style.display = isConnected ? 'none' : 'inline-flex';
  if (syncNowBtn) syncNowBtn.style.display = isConnected ? 'inline-flex' : 'none';
  if (signOutBtn) signOutBtn.style.display = isConnected ? 'inline-flex' : 'none';
}

function initGoogleOAuth() {
  if (linkedEmail) {
    setSyncUI('busy', linkedEmail, 'Reconnecting to Google Drive...');
  }
  const waitGsi = setInterval(() => {
    if (window.google && google.accounts && google.accounts.oauth2) {
      clearInterval(waitGsi);
      tokenClient = google.accounts.oauth2.initTokenClient({
        client_id: GOOGLE_CLIENT_ID,
        scope: GOOGLE_SCOPES,
        callback: async (resp) => {
          if (resp.error || !resp.access_token) {
            setSyncUI('err', linkedEmail || 'Google Drive Sync', 'Sign-in needed — tap Sync Now');
            return;
          }
          driveAccessToken = resp.access_token;
          tokenExpiresAt = Date.now() + ((Number(resp.expires_in) || 3500) * 1000);
          await fetchLinkedEmail();
          await syncWithGoogleDrive(false);
        }
      });

      if (linkedEmail) {
        try {
          tokenClient.requestAccessToken({ prompt: '', login_hint: linkedEmail });
        } catch (e) {
          setSyncUI('err', linkedEmail, 'Tap Sync Now to refresh session');
        }
      }
    }
  }, 300);
}

async function fetchLinkedEmail() {
  if (!driveAccessToken) return;
  try {
    const res = await fetch('https://www.googleapis.com/oauth2/v3/userinfo', {
      headers: { Authorization: 'Bearer ' + driveAccessToken }
    });
    if (res.ok) {
      const info = await res.json();
      if (info && info.email) {
        linkedEmail = info.email;
        localStorage.setItem('tally_google_email', linkedEmail);
      }
    }
  } catch (e) {}
}

function connectGoogleDrive() {
  if (!tokenClient) {
    setSyncUI('err', 'Google Drive Sync', 'Google script still loading, try again');
    return;
  }
  setSyncUI('busy', 'Connecting...', 'Opening Google Sign-In');
  tokenClient.requestAccessToken({ prompt: 'consent' });
}

function disconnectGoogleDrive() {
  if (driveAccessToken && window.google && google.accounts && google.accounts.oauth2) {
    try { google.accounts.oauth2.revoke(driveAccessToken); } catch (e) {}
  }
  driveAccessToken = null;
  tokenExpiresAt = 0;
  linkedEmail = '';
  localStorage.removeItem('tally_google_email');
  setSyncUI('', 'Google Drive Sync', 'Disconnected (saving locally)');
}

function manualSyncDrive() {
  if (!tokenClient) return;
  if (!driveAccessToken || Date.now() > tokenExpiresAt - 60000) {
    setSyncUI('busy', linkedEmail || 'Syncing...', 'Refreshing Google token...');
    tokenClient.requestAccessToken({ prompt: '', login_hint: linkedEmail || undefined });
  } else {
    syncWithGoogleDrive(false);
  }
}

function queueDriveUpload() {
  if (!linkedEmail) return;
  clearTimeout(driveSyncTimer);
  driveSyncTimer = setTimeout(() => {
    if (!driveAccessToken || Date.now() > tokenExpiresAt - 60000) {
      if (tokenClient) {
        try { tokenClient.requestAccessToken({ prompt: '', login_hint: linkedEmail }); } catch (e) {}
      }
      return;
    }
    syncWithGoogleDrive(true);
  }, 1500);
}

async function findDriveBackupFile() {
  const q = encodeURIComponent(`name='${DRIVE_BACKUP_FILENAME}' and 'appDataFolder' in parents and trashed=false`);
  const res = await fetch(`https://www.googleapis.com/drive/v3/files?spaces=appDataFolder&q=${q}&fields=files(id,modifiedTime)`, {
    headers: { Authorization: 'Bearer ' + driveAccessToken }
  });
  if (!res.ok) throw new Error('Drive query failed');
  const data = await res.json();
  return (data.files && data.files[0]) ? data.files[0] : null;
}

async function uploadToDrive(existingFileId) {
  const metadata = existingFileId
    ? { name: DRIVE_BACKUP_FILENAME }
    : { name: DRIVE_BACKUP_FILENAME, parents: ['appDataFolder'] };

  const form = new FormData();
  form.append('metadata', new Blob([JSON.stringify(metadata)], { type: 'application/json' }));
  form.append('file', new Blob([JSON.stringify(appData)], { type: 'application/json' }));

  const url = existingFileId
    ? `https://www.googleapis.com/upload/drive/v3/files/${existingFileId}?uploadType=multipart`
    : 'https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart';

  const res = await fetch(url, {
    method: existingFileId ? 'PATCH' : 'POST',
    headers: { Authorization: 'Bearer ' + driveAccessToken },
    body: form
  });
  if (!res.ok) throw new Error('Drive upload failed');
}

async function syncWithGoogleDrive(forcePushOnly) {
  if (!driveAccessToken || isSyncing) return;
  if (!navigator.onLine) {
    setSyncUI('err', linkedEmail || 'Google Drive Sync', 'Offline — changes queued locally');
    return;
  }

  isSyncing = true;
  setSyncUI('busy', linkedEmail || 'Google Drive Sync', 'Syncing with Google Drive...');

  try {
    const cloudFile = await findDriveBackupFile();

    if (!forcePushOnly && cloudFile) {
      const dlRes = await fetch(`https://www.googleapis.com/drive/v3/files/${cloudFile.id}?alt=media`, {
        headers: { Authorization: 'Bearer ' + driveAccessToken }
      });
      if (dlRes.ok) {
        const cloudData = await dlRes.json();
        const cloudTime = Number(cloudData && cloudData.lastUpdated) || 0;
        const localTime = Number(appData && appData.lastUpdated) || 0;
        const localHasData = Object.values(appData.records || {}).some(arr => Array.isArray(arr) && arr.length > 0);

        if (cloudData && Array.isArray(cloudData.branches) && (cloudTime > localTime || (!localHasData && cloudTime > 0))) {
          const keepBranchId = appData.activeBranchId;
          appData = cloudData;
          if (!appData.branches.some(b => b.id === keepBranchId)) {
            appData.activeBranchId = null;
          } else {
            appData.activeBranchId = keepBranchId;
          }
          localStorage.setItem('modern_tally_data', JSON.stringify(appData));
          refreshCurrentView();
          const timeStr = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
          setSyncUI('ok', linkedEmail || 'Google Drive Sync', `Synced from cloud · ${timeStr}`);
          isSyncing = false;
          return;
        }
      }
    }

    if (!appData.lastUpdated) appData.lastUpdated = Date.now();
    await uploadToDrive(cloudFile ? cloudFile.id : null);
    const timeStr = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    setSyncUI('ok', linkedEmail || 'Google Drive Sync', `Synced to Drive · ${timeStr}`);
  } catch (err) {
    setSyncUI('err', linkedEmail || 'Google Drive Sync', 'Sync error — tap Sync Now');
  } finally {
    isSyncing = false;
  }
}

function refreshCurrentView() {
  if (currentPage === 'branch') renderBranchSelector();
  if (currentPage === 'settings') renderSettings();
  if (currentPage === 'tally') prepareTallyPage();
  if (currentPage === 'history') renderHistory();
}

window.addEventListener('online', () => {
  if (linkedEmail) manualSyncDrive();
});

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible' && linkedEmail) {
    manualSyncDrive();
  }
});
/* =========================================================
   LEDGER APP LOGIC
   ========================================================= */
const PAGE_IDS = {
  branch: 'pageBranch',
  tally: 'pageTally',
  history: 'pageHistory',
  settings: 'pageSettings'
};

const DENOMS = [500, 200, 100, 50, 20, 10];

let appData = {
  branches: [
    { id: 'b1', name: 'Main Branch', splitLent: false },
    { id: 'b2', name: 'North Branch', splitLent: false },
    { id: 'b3', name: 'West Branch', splitLent: false }
  ],
  records: {},
  activeBranchId: null,
  lastUpdated: 0
};

let editingBranchId = null;
let newBranchSplitState = false;
let editingRecordIndex = -1;
let selectedWeekIndices = new Set();
let weekCountMode = 'last';
let pendingConfirmFn = null;
let currentPage = 'branch';
let allowExit = false;

function esc(str) {
  return String(str || '').replace(/[&<>"']/g, m => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[m]));
}

function num(id) {
  const el = document.getElementById(id);
  return el ? (parseFloat(el.value) || 0) : 0;
}

function fmt(n) {
  return Math.round(n).toLocaleString('en-IN');
}

function getLent95Value(rec) {
  if (!rec) return 0;
  if (rec.lent95 !== undefined) return Number(rec.lent95) || 0;
  if (rec.lent76 !== undefined) return Number(rec.lent76) || 0;
  return Number(rec.lentDirect) || 0;
}

function calcClosing(open, coll, lent78, lent95, misc) {
  return open + coll - (lent78 * 0.78) - (lent95 * 0.95) - misc;
}

function getNextOpeningBalance(rec) {
  if (!rec) return '';
  const hasCount = rec.countedTotal !== null && rec.countedTotal !== undefined;
  const val = hasCount ? (Number(rec.countedTotal) || 0) : (Number(rec.closing) || 0);
  return Math.round(val * 100) / 100;
}

function todayStr() {
  const d = new Date();
  return ('0' + d.getDate()).slice(-2) + '/' + ('0' + (d.getMonth() + 1)).slice(-2) + '/' + d.getFullYear();
}

function openConfirmModal(title, message, onConfirm) {
  document.getElementById('confirmTitle').textContent = title;
  document.getElementById('confirmMsg').textContent = message;
  pendingConfirmFn = onConfirm;
  document.getElementById('confirmModal').classList.add('open');
}

function closeConfirmModal() {
  pendingConfirmFn = null;
  document.getElementById('confirmModal').classList.remove('open');
}

function runConfirmAction() {
  const fn = pendingConfirmFn;
  closeConfirmModal();
  if (typeof fn === 'function') fn();
}

function pushBackGuard() {
  try { history.pushState({ weeklyTallyGuard: true }, ''); } catch (e) {}
}

function openExitModal() {
  document.getElementById('exitModal').classList.add('open');
}

function cancelExitApp() {
  document.getElementById('exitModal').classList.remove('open');
  pushBackGuard();
}

function confirmExitApp() {
  allowExit = true;
  document.getElementById('exitModal').classList.remove('open');
  try { window.close(); } catch (e) {}
  try { history.back(); } catch (e) {}
}

window.addEventListener('popstate', function () {
  if (allowExit) return;

  const exitModal = document.getElementById('exitModal');
  if (exitModal && exitModal.classList.contains('open')) {
    cancelExitApp();
    return;
  }

  const weekModal = document.getElementById('weekTallyModal');
  if (weekModal && weekModal.classList.contains('open')) {
    closeWeekTallyModal();
    pushBackGuard();
    return;
  }

  const confirmModal = document.getElementById('confirmModal');
  if (confirmModal && confirmModal.classList.contains('open')) {
    closeConfirmModal();
    pushBackGuard();
    return;
  }

  if (currentPage === 'history' && editingRecordIndex >= 0) {
    cancelRecordEdit();
    pushBackGuard();
    return;
  }

  if (currentPage === 'history') {
    switchPage('tally');
    pushBackGuard();
    return;
  }

  if (currentPage === 'tally' || currentPage === 'settings') {
    switchPage('branch');
    pushBackGuard();
    return;
  }

  openExitModal();
});

function init() {
  try {
    const saved = localStorage.getItem('modern_tally_data');
    if (saved) {
      const parsed = JSON.parse(saved);
      if (parsed && Array.isArray(parsed.branches)) appData = parsed;
    }
  } catch (e) {}

  if (!appData.branches || !appData.branches.length) {
    appData.branches = [
      { id: 'b1', name: 'Main Branch', splitLent: false },
      { id: 'b2', name: 'North Branch', splitLent: false },
      { id: 'b3', name: 'West Branch', splitLent: false }
    ];
  } else {
    appData.branches.forEach(b => {
      if (typeof b.splitLent !== 'boolean') b.splitLent = false;
    });
  }
  if (!appData.records || typeof appData.records !== 'object') appData.records = {};
  if (typeof appData.lastUpdated !== 'number') appData.lastUpdated = 0;

  try { localStorage.setItem('modern_tally_data', JSON.stringify(appData)); } catch (e) {}
  switchPage('branch');
  pushBackGuard();
  initGoogleOAuth();
}

function saveLocal() {
  appData.lastUpdated = Date.now();
  try { localStorage.setItem('modern_tally_data', JSON.stringify(appData)); } catch (e) {}
  queueDriveUpload();
}

function getActiveBranch() {
  return appData.branches.find(b => b.id === appData.activeBranchId) || null;
}

function getActiveRecords() {
  if (!appData.activeBranchId) return [];
  if (!Array.isArray(appData.records[appData.activeBranchId])) {
    appData.records[appData.activeBranchId] = [];
  }
  return appData.records[appData.activeBranchId];
}

function isBranchSplitLent(branch) {
  return Boolean(branch && branch.splitLent);
}

function branchUsesSplitLent(branch, recs) {
  if (isBranchSplitLent(branch)) return true;
  return Array.isArray(recs) && recs.some(r => getLent95Value(r) > 0);
}

function switchPage(pageKey) {
  currentPage = pageKey;
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  const targetId = PAGE_IDS[pageKey];
  if (targetId) document.getElementById(targetId).classList.add('active');

  const nav = document.getElementById('mainNav');
  if (pageKey === 'tally' || pageKey === 'history') {
    nav.style.display = 'flex';
    document.getElementById('navTabTally').className = pageKey === 'tally' ? 'active' : '';
    document.getElementById('navTabHistory').className = pageKey === 'history' ? 'active' : '';
  } else {
    nav.style.display = 'none';
  }

  if (pageKey === 'branch') renderBranchSelector();
  if (pageKey === 'settings') {
    editingBranchId = null;
    newBranchSplitState = false;
    updateNewBranchSplitUI();
    renderSettings();
  }
  if (pageKey === 'tally') prepareTallyPage();
  if (pageKey === 'history') {
    editingRecordIndex = -1;
    selectedWeekIndices.clear();
    weekCountMode = 'last';
    renderHistory();
  }
  window.scrollTo(0, 0);
}

function selectBranch(branchId) {
  appData.activeBranchId = branchId;
  selectedWeekIndices.clear();
  switchPage('tally');
}

function renderBranchSelector() {
  const grid = document.getElementById('branchGrid');
  grid.innerHTML = '';
  appData.branches.forEach(b => {
    const recs = appData.records[b.id] || [];
    const lastRec = recs.length ? recs[recs.length - 1] : null;
    const card = document.createElement('div');
    card.className = 'card branch-card';
    card.onclick = () => selectBranch(b.id);
    card.innerHTML = `
      <div class="branch-name">
        <span>${esc(b.name)}</span>
        <span class="badge">${recs.length} ${recs.length === 1 ? 'week' : 'weeks'}</span>
      </div>
      <div class="branch-meta">
        <span>Last entry: ${lastRec ? esc(lastRec.date) : 'No data yet'}</span>
        <span style="font-weight:700; color:var(--text-main); font-size:15px;">
          ${lastRec
            ? (lastRec.countedTotal !== null && lastRec.countedTotal !== undefined
                ? 'In Hand (Checked): ₹ ' + fmt(lastRec.countedTotal)
                : 'Closing: ₹ ' + fmt(lastRec.closing))
            : 'Tap to start'}
        </span>
      </div>
    `;
    grid.appendChild(card);
  });
}

function toggleNewBranchSplit() {
  newBranchSplitState = !newBranchSplitState;
  updateNewBranchSplitUI();
}

function updateNewBranchSplitUI() {
  const btn = document.getElementById('newBranchSplitToggle');
  const lbl = document.getElementById('newBranchSplitLabel');
  if (btn) btn.classList.toggle('on', newBranchSplitState);
  if (lbl) lbl.textContent = newBranchSplitState ? 'ON' : 'OFF';
}

function toggleBranchSplit(id) {
  const branch = appData.branches.find(b => b.id === id);
  if (!branch) return;
  branch.splitLent = !branch.splitLent;
  saveLocal();
  renderSettings();
}

function renderSettings() {
  const list = document.getElementById('settingsBranchList');
  list.innerHTML = '';
  appData.branches.forEach(b => {
    const card = document.createElement('div');
    card.className = 'card settings-card';

    const topHTML = editingBranchId === b.id
      ? `
        <div class="settings-row">
          <input type="text" id="editName_${b.id}" value="${esc(b.name)}" style="padding: 10px 12px; font-size: 15px;">
          <div class="settings-actions">
            <button class="btn-success btn-sm" type="button" onclick="saveBranchEdit('${b.id}')">Save</button>
            <button class="btn-secondary btn-sm" type="button" onclick="cancelBranchEdit()">Cancel</button>
          </div>
        </div>
      `
      : `
        <div class="settings-row">
          <span style="font-weight:700; font-size:16px;">${esc(b.name)}</span>
          <div class="settings-actions">
            <button class="btn-secondary btn-sm" type="button" onclick="editBranch('${b.id}')">Edit</button>
            ${appData.branches.length > 1 ? `<button class="btn-danger btn-sm" type="button" onclick="deleteBranch('${b.id}')">Delete</button>` : ''}
          </div>
        </div>
      `;

    const isSplit = Boolean(b.splitLent);
    const toggleHTML = `
      <div class="settings-subrow">
        <span>Split Lending (78% + 95%)</span>
        <button type="button" class="toggle-pill ${isSplit ? 'on' : ''}" onclick="toggleBranchSplit('${b.id}')">
          <span class="toggle-dot"></span>
          <span>${isSplit ? 'ON' : 'OFF'}</span>
        </button>
      </div>
    `;

    card.innerHTML = topHTML + toggleHTML;
    list.appendChild(card);
  });
}

function addNewBranch() {
  const input = document.getElementById('newBranchName');
  const name = input.value.trim();
  if (!name) return;
  appData.branches.push({
    id: 'b_' + Date.now(),
    name,
    splitLent: newBranchSplitState
  });
  input.value = '';
  newBranchSplitState = false;
  updateNewBranchSplitUI();
  saveLocal();
  renderSettings();
}

function editBranch(id) { editingBranchId = id; renderSettings(); }
function cancelBranchEdit() { editingBranchId = null; renderSettings(); }

function saveBranchEdit(id) {
  const input = document.getElementById('editName_' + id);
  const newName = input ? input.value.trim() : '';
  if (!newName) return;
  const branch = appData.branches.find(b => b.id === id);
  if (branch) { branch.name = newName; saveLocal(); }
  editingBranchId = null;
  renderSettings();
}

function deleteBranch(id) {
  if (appData.branches.length <= 1) return;
  const branch = appData.branches.find(b => b.id === id);
  openConfirmModal(
    'Delete Branch',
    `Delete "${branch ? branch.name : 'this branch'}" and all its saved weeks?`,
    () => {
      appData.branches = appData.branches.filter(b => b.id !== id);
      delete appData.records[id];
      if (appData.activeBranchId === id) appData.activeBranchId = null;
      saveLocal();
      renderSettings();
    }
  );
}

function getDenominationData() {
  const notes = {};
  let cashTotal = 0;
  let hasAnyInput = false;

  DENOMS.forEach(val => {
    const el = document.getElementById('note' + val);
    const rawStr = el ? el.value.trim() : '';
    const count = Math.max(0, Math.floor(parseFloat(rawStr) || 0));
    if (rawStr !== '') hasAnyInput = true;
    notes[val] = count;
    const subtotal = count * val;
    cashTotal += subtotal;
    const sumEl = document.getElementById('sum' + val);
    if (sumEl) sumEl.textContent = '₹ ' + fmt(subtotal);
  });

  const gpayEl = document.getElementById('gpayAmt');
  const gpayRaw = gpayEl ? gpayEl.value.trim() : '';
  if (gpayRaw !== '') hasAnyInput = true;
  const gpay = parseFloat(gpayRaw) || 0;
  const grandTotal = cashTotal + gpay;

  return { notes, cashTotal, gpay, grandTotal, hasAnyInput };
}

function updateDenominationTally() {
  const d = getDenominationData();
  const { lent, lent95 } = getTallyLendingValues();
  const expectedClosing = calcClosing(num('open'), num('coll'), lent, lent95, num('misc'));
  const diff = Math.round(d.grandTotal - expectedClosing);

  document.getElementById('denomCashTotal').textContent = '₹ ' + fmt(d.cashTotal);
  document.getElementById('denomGpayTotal').textContent = '₹ ' + fmt(d.gpay);
  document.getElementById('denomGrandTotal').textContent = '₹ ' + fmt(d.grandTotal);
  document.getElementById('denomExpectedClosing').textContent = '₹ ' + fmt(expectedClosing);

  const statusEl = document.getElementById('denomTallyStatus');
  if (!d.hasAnyInput) {
    statusEl.className = 'tally-status neutral';
    statusEl.innerHTML = '<span>Enter note counts or GPay to check tally</span><span></span>';
  } else if (diff === 0) {
    statusEl.className = 'tally-status matched';
    statusEl.innerHTML = '<span>✓ Tallied! Cash + GPay matches Closing Cash</span><span>₹ 0 diff</span>';
  } else if (diff > 0) {
    statusEl.className = 'tally-status excess';
    statusEl.innerHTML = `<span>Excess cash/GPay counted</span><span>+₹ ${fmt(diff)}</span>`;
  } else {
    statusEl.className = 'tally-status shortage';
    statusEl.innerHTML = `<span>Shortage vs Closing Cash</span><span>-₹ ${fmt(Math.abs(diff))}</span>`;
  }

  return { ...d, expectedClosing, diff };
}

function clearDenominations() {
  DENOMS.forEach(val => {
    const el = document.getElementById('note' + val);
    if (el) el.value = '';
  });
  const gpayEl = document.getElementById('gpayAmt');
  if (gpayEl) gpayEl.value = '';
  updateDenominationTally();
}

function prepareTallyPage() {
  const branch = getActiveBranch();
  const splitOn = isBranchSplitLent(branch);

  document.getElementById('tallyBranchTitle').textContent = branch ? branch.name : 'Tally';
  document.getElementById('resultCard').style.display = 'none';

  document.getElementById('singleLentGroup').style.display = splitOn ? 'none' : 'block';
  document.getElementById('splitLentGroup').style.display = splitOn ? 'grid' : 'none';

  const recs = getActiveRecords();
  document.getElementById('open').value = recs.length ? getNextOpeningBalance(recs[recs.length - 1]) : '';
  document.getElementById('coll').value = '';
  document.getElementById('lentSingle').value = '';
  document.getElementById('lent78').value = '';
  document.getElementById('lent95').value = '';
  document.getElementById('misc').value = '';
  clearDenominations();
}

function getTallyLendingValues() {
  const branch = getActiveBranch();
  if (isBranchSplitLent(branch)) {
    return {
      lent: num('lent78'),
      lent95: num('lent95')
    };
  }
  return {
    lent: num('lentSingle'),
    lent95: 0
  };
}

function calculateTally() {
  const open = num('open');
  const coll = num('coll');
  const { lent, lent95 } = getTallyLendingValues();
  const misc = num('misc');
  const closing = calcClosing(open, coll, lent, lent95, misc);
  const diff = closing - open;
  const denom = updateDenominationTally();

  let statusHTML = '';
  if (diff > 0) {
    statusHTML = `Cash Added: <b>+₹ ${fmt(diff)}</b>`;
  } else if (diff < 0) {
    statusHTML = `Cash Deducted: <b style="color: #dc2626;">-₹ ${fmt(Math.abs(diff))}</b>`;
  } else {
    statusHTML = `Cash Difference: <b>₹ 0 (No Change)</b>`;
  }

  if (denom.hasAnyInput) {
    const tallyMsg = denom.diff === 0
      ? `<span style="color:#047857;">✓ Tallied (Cash ₹ ${fmt(denom.cashTotal)} + GPay ₹ ${fmt(denom.gpay)})</span>`
      : denom.diff > 0
        ? `<span style="color:#b45309;">Excess +₹ ${fmt(denom.diff)} (Counted ₹ ${fmt(denom.grandTotal)})</span>`
        : `<span style="color:#dc2626;">Shortage -₹ ${fmt(Math.abs(denom.diff))} (Counted ₹ ${fmt(denom.grandTotal)})</span>`;
    statusHTML += `<br>Cash Check: <b>${tallyMsg}</b>`;
  }

  document.getElementById('closingDisplay').textContent = '₹ ' + fmt(closing);
  document.getElementById('detailDisplay').innerHTML = statusHTML;
  document.getElementById('resultCard').style.display = 'block';
  return {
    open,
    coll,
    lent,
    lent95,
    misc,
    closing,
    cashTotal: denom.hasAnyInput ? denom.cashTotal : null,
    gpay: denom.hasAnyInput ? denom.gpay : null,
    countedTotal: denom.hasAnyInput ? denom.grandTotal : null,
    denominations: denom.hasAnyInput ? denom.notes : null,
    gpayTicked: false
  };
}

function saveTally() {
  const r = calculateTally();
  const recs = getActiveRecords();
  const savedRec = { date: todayStr(), ...r };
  recs.push(savedRec);
  saveLocal();

  const nextOpen = getNextOpeningBalance(savedRec);
  const usedCashCheck = savedRec.countedTotal !== null && savedRec.countedTotal !== undefined;

  document.getElementById('coll').value = '';
  document.getElementById('lentSingle').value = '';
  document.getElementById('lent78').value = '';
  document.getElementById('lent95').value = '';
  document.getElementById('misc').value = '';
  document.getElementById('open').value = nextOpen;
  clearDenominations();

  const nextOpenNote = usedCashCheck
    ? `<br><b>Saved as Week ${recs.length}. Next opening set to ₹ ${fmt(nextOpen)} (from Cash Check).</b>`
    : `<br><b>Saved as Week ${recs.length}.</b>`;
  document.getElementById('detailDisplay').innerHTML += nextOpenNote;
}
function computeWeeksSummary(weekItems) {
  let totalColl = 0;
  let totalLent78 = 0;
  let totalLent95 = 0;
  let totalMisc = 0;

  weekItems.forEach(w => {
    totalColl += Number(w.coll) || 0;
    totalLent78 += Number(w.lent) || 0;
    totalLent95 += getLent95Value(w);
    totalMisc += Number(w.misc) || 0;
  });

  const cashHandedOver = (totalLent78 * 0.78) + (totalLent95 * 0.95);
  const netChange = totalColl - cashHandedOver - totalMisc;

  return {
    count: weekItems.length,
    totalColl,
    totalLent78,
    totalLent95,
    cashHandedOver,
    totalMisc,
    netChange
  };
}

function renderSummaryBreakdownHTML(summary, latestClosing = null, showSplit = false) {
  const isNeg = summary.netChange < 0;
  const isPos = summary.netChange > 0;
  const netLabel = isPos ? 'Net Cash Added' : isNeg ? 'Net Cash Deducted' : 'Net Cash Change';
  const netValue = isPos
    ? `+₹ ${fmt(summary.netChange)}`
    : isNeg
      ? `-₹ ${fmt(Math.abs(summary.netChange))}`
      : '₹ 0';

  const lentRowsHTML = showSplit
    ? `
      <span>Total Lent 78% (Face Value)</span><span>₹ ${fmt(summary.totalLent78)}</span>
      <span>Total Lent 95% (Base Amount)</span><span>₹ ${fmt(summary.totalLent95)}</span>
      <span>Total Cash Handed Over</span><span>₹ ${fmt(summary.cashHandedOver)}</span>
    `
    : `
      <span>Total Lent (Face Value)</span><span>₹ ${fmt(summary.totalLent78)}</span>
      <span>Cash Handed Over (78%)</span><span>₹ ${fmt(summary.cashHandedOver)}</span>
    `;

  return `
    <div class="summary-grid">
      <span>Total Collected</span><span>₹ ${fmt(summary.totalColl)}</span>
      ${lentRowsHTML}
      <span>Total Miscellaneous</span><span>₹ ${fmt(summary.totalMisc)}</span>
      ${latestClosing !== null ? `<span>Latest Closing Cash</span><span>₹ ${fmt(latestClosing)}</span>` : ''}
    </div>
    <div class="wk-close ${isNeg ? 'negative' : ''}">
      <span>${netLabel}</span>
      <span>${netValue}</span>
    </div>
  `;
}

function openWeekTallyModal(index) {
  const recs = getActiveRecords();
  const branch = getActiveBranch();
  const w = recs[index];
  if (!w) return;

  const showSplit = branchUsesSplitLent(branch, recs);
  const openVal = Number(w.open) || 0;
  const collVal = Number(w.coll) || 0;
  const lent78Val = Number(w.lent) || 0;
  const lent95Val = getLent95Value(w);
  const miscVal = Number(w.misc) || 0;
  const closingVal = Number(w.closing) || 0;
  const handedOver = (lent78Val * 0.78) + (lent95Val * 0.95);
  const diff = closingVal - openVal;
  const isNeg = diff < 0;
  const isPos = diff > 0;
  const diffLabel = isPos ? 'Cash Added' : isNeg ? 'Cash Deducted' : 'Cash Change';
  const diffText = isPos ? `+₹ ${fmt(diff)}` : isNeg ? `-₹ ${fmt(Math.abs(diff))}` : '₹ 0';

  document.getElementById('weekModalTitle').textContent = `Week ${index + 1} Tally`;
  document.getElementById('weekModalSub').textContent = `${branch ? branch.name + ' · ' : ''}${w.date || 'No date'}`;

  const lentRowsHTML = showSplit
    ? `
      <span>Lent 78% (Face Value)</span><span>₹ ${fmt(lent78Val)}</span>
      <span>Lent 95% (Base Amount)</span><span>₹ ${fmt(lent95Val)}</span>
      <span>Total Cash Handed Over</span><span>₹ ${fmt(handedOver)}</span>
    `
    : `
      <span>Amount Lent (Face Value)</span><span>₹ ${fmt(lent78Val)}</span>
      <span>Cash Handed Over (78%)</span><span>₹ ${fmt(handedOver)}</span>
    `;

  let html = `
    <div class="summary-grid">
      <span>Opening Cash in Hand</span><span>₹ ${fmt(openVal)}</span>
      <span>This Week's Collection</span><span>₹ ${fmt(collVal)}</span>
      ${lentRowsHTML}
      <span>Miscellaneous Charges</span><span>₹ ${fmt(miscVal)}</span>
      <span>${diffLabel}</span><span style="color:${isNeg ? '#dc2626' : isPos ? 'var(--success)' : 'var(--text-main)'};">${diffText}</span>
    </div>
    <div class="wk-close ${closingVal < 0 ? 'negative' : ''}">
      <span>Closing Cash in Hand</span>
      <span>₹ ${fmt(closingVal)}</span>
    </div>
  `;

  const hasCount = (w.countedTotal !== null && w.countedTotal !== undefined) ||
                   (w.gpay !== null && w.gpay !== undefined) ||
                   (w.denominations && typeof w.denominations === 'object');

  if (hasCount) {
    let denomRows = '';
    if (w.denominations && typeof w.denominations === 'object') {
      DENOMS.forEach(val => {
        const cnt = Number(w.denominations[val]) || 0;
        if (cnt > 0) {
          denomRows += `<span>₹ ${val} &times; ${cnt}</span><span>₹ ${fmt(val * cnt)}</span>`;
        }
      });
    }

    const cashTotal = w.cashTotal !== null && w.cashTotal !== undefined ? Number(w.cashTotal) : 0;
    const gpayVal = w.gpay !== null && w.gpay !== undefined ? Number(w.gpay) : 0;
    const countedTotal = w.countedTotal !== null && w.countedTotal !== undefined ? Number(w.countedTotal) : (cashTotal + gpayVal);
    const tallyDiff = Math.round(countedTotal - closingVal);
    const statusClass = tallyDiff === 0 ? 'matched' : tallyDiff > 0 ? 'excess' : 'shortage';
    const statusLeft = tallyDiff === 0 ? '✓ Tallied with Closing Cash' : tallyDiff > 0 ? 'Excess Counted' : 'Shortage vs Closing Cash';
    const statusRight = tallyDiff === 0 ? '₹ 0 diff' : tallyDiff > 0 ? `+₹ ${fmt(tallyDiff)}` : `-₹ ${fmt(Math.abs(tallyDiff))}`;

    html += `
      <div class="week-modal-section">
        <div class="week-modal-sec-title">Cash Denomination &amp; GPay</div>
        ${denomRows ? `<div class="week-denom-mini">${denomRows}</div>` : ''}
        <div class="summary-grid">
          <span>Notes Cash Total</span><span>₹ ${fmt(cashTotal)}</span>
          <span>GPay Amount ${w.gpayTicked ? '<span class="pill-ok" style="margin-left:4px;">✓ Ticked</span>' : ''}</span><span>₹ ${fmt(gpayVal)}</span>
          <span>Counted Total (Cash + GPay)</span><span style="color:var(--primary);">₹ ${fmt(countedTotal)}</span>
        </div>
        <div class="tally-status ${statusClass}">
          <span>${statusLeft}</span>
          <span>${statusRight}</span>
        </div>
      </div>
    `;
  }

  document.getElementById('weekModalBody').innerHTML = html;
  document.getElementById('weekTallyModal').classList.add('open');
}

function closeWeekTallyModal() {
  document.getElementById('weekTallyModal').classList.remove('open');
}

function toggleGpayTick(index, checked) {
  const recs = getActiveRecords();
  if (!recs[index]) return;
  recs[index].gpayTicked = Boolean(checked);
  saveLocal();
  renderHistory();
}

function renderHistory() {
  const branch = getActiveBranch();
  document.getElementById('historyBranchTitle').textContent = branch ? branch.name + ' — History' : 'History';

  const editBox = document.getElementById('historyEditContainer');
  const tableBox = document.getElementById('historyTableContainer');
  const wholeBox = document.getElementById('wholeWeeksTallyContainer');
  const chooseBox = document.getElementById('chooseWeeksTallyContainer');
  const recs = getActiveRecords();

  if (!recs.length) {
    editBox.innerHTML = '';
    tableBox.innerHTML = '<div class="card empty-state">No weeks saved for this branch yet.</div>';
    wholeBox.innerHTML = '';
    chooseBox.innerHTML = '';
    return;
  }

  const showSplit = branchUsesSplitLent(branch, recs);
  selectedWeekIndices = new Set([...selectedWeekIndices].filter(idx => idx >= 0 && idx < recs.length));

  if (editingRecordIndex >= 0 && recs[editingRecordIndex]) {
    const w = recs[editingRecordIndex];
    const edit95 = getLent95Value(w);
    const editLentHTML = showSplit
      ? `
        <div class="split-grid">
          <div class="split-col">
            <label>Lent 78% face value (₹)</label>
            <input id="e_lent" type="number" inputmode="decimal" value="${w.lent}" oninput="previewRecordEdit()">
          </div>
          <div class="split-col">
            <label>Lent 95% base amount (₹)</label>
            <input id="e_lent95" type="number" inputmode="decimal" value="${edit95}" oninput="previewRecordEdit()">
          </div>
        </div>
      `
      : `
        <label>Lent, face value (₹)</label>
        <input id="e_lent" type="number" inputmode="decimal" value="${w.lent}" oninput="previewRecordEdit()">
      `;

    const savedDenoms = (w.denominations && typeof w.denominations === 'object') ? w.denominations : {};
    const editDenomRowsHTML = DENOMS.map(val => {
      const cnt = Number(savedDenoms[val]) || 0;
      const valAttr = cnt > 0 ? cnt : '';
      return `
        <div class="denom-row">
          <span class="denom-note">₹ ${val}</span>
          <span class="denom-sym">&times;</span>
          <input id="e_note${val}" class="denom-input" type="number" inputmode="numeric" min="0" value="${valAttr}" placeholder="0" oninput="previewRecordEdit()">
          <span class="denom-sym">=</span>
          <span id="e_sum${val}" class="denom-total">₹ ${fmt(cnt * val)}</span>
        </div>
      `;
    }).join('');

    editBox.innerHTML = `
      <div class="card edit-box">
        <div style="font-size:17px; font-weight:700; color:var(--primary);">Editing Week ${editingRecordIndex + 1}</div>
        <label>Date</label>
        <input id="e_date" type="text" value="${esc(w.date)}" placeholder="DD/MM/YYYY">
        <label>In hand (₹)</label>
        <input id="e_open" type="number" inputmode="decimal" value="${Math.round(w.open * 100) / 100}" oninput="previewRecordEdit()">
        <label>Collected (₹)</label>
        <input id="e_coll" type="number" inputmode="decimal" value="${w.coll}" oninput="previewRecordEdit()">
        ${editLentHTML}
        <label>Miscellaneous (₹)</label>
        <input id="e_misc" type="number" inputmode="decimal" value="${w.misc}" oninput="previewRecordEdit()">
        <div class="wk-close">
          <span>New Closing</span>
          <span id="e_closing">₹ ${fmt(w.closing)}</span>
        </div>

        <div class="week-modal-section">
          <div class="denom-header" style="margin-bottom: 10px;">
            <div class="week-modal-sec-title" style="margin: 0;">Cash Denomination &amp; GPay</div>
            <button type="button" class="btn-secondary btn-sm" onclick="clearEditDenominations()">Clear</button>
          </div>
          <div class="denom-list">${editDenomRowsHTML}</div>
          <div class="gpay-row">
            <label for="e_gpay">GPay amount (₹)</label>
            <input id="e_gpay" type="number" inputmode="decimal" value="${w.gpay !== null && w.gpay !== undefined ? w.gpay : ''}" placeholder="0" oninput="previewRecordEdit()">
          </div>
          <div class="denom-summary">
            <span>Notes Cash Total</span><span id="e_cashTotal">₹ 0</span>
            <span>GPay Amount</span><span id="e_gpayTotal">₹ 0</span>
            <span class="grand-label">Counted Total (Cash + GPay)</span><span id="e_grandTotal" class="grand-val">₹ 0</span>
          </div>
          <div id="e_tallyStatus" class="tally-status neutral">
            <span>Enter note counts or GPay to check tally</span>
            <span></span>
          </div>
        </div>

        <div class="row">
          <button class="btn-success" type="button" onclick="saveRecordEdit(${editingRecordIndex})">Save Changes</button>
          <button class="btn-secondary" type="button" onclick="cancelRecordEdit()">Cancel</button>
        </div>
      </div>
    `;
    previewRecordEdit();
  } else {
    editBox.innerHTML = '';
  }

  let rows = '';
  for (let i = recs.length - 1; i >= 0; i--) {
    const w = recs[i];
    const rowClass = i === editingRecordIndex ? 'editing-row' : '';
    const lentCells = showSplit
      ? `<td>₹ ${fmt(w.lent)}</td><td>₹ ${fmt(getLent95Value(w))}</td>`
      : `<td>₹ ${fmt(w.lent)}</td>`;

    const gpayLabel = w.gpay !== null && w.gpay !== undefined ? '₹ ' + fmt(w.gpay) : '-';
    const isTicked = Boolean(w.gpayTicked);

    const hasCount = w.countedTotal !== null && w.countedTotal !== undefined;
    let tallyCell = '<span style="color:var(--text-muted);">-</span>';
    if (hasCount) {
      const diff = Math.round(w.countedTotal - w.closing);
      if (diff === 0) {
        tallyCell = '<span class="pill-ok">✓ Tallied</span>';
      } else if (diff > 0) {
        tallyCell = `<span class="pill-excess">+₹ ${fmt(diff)}</span>`;
      } else {
        tallyCell = `<span class="pill-diff">-₹ ${fmt(Math.abs(diff))}</span>`;
      }
    }

    rows += `
      <tr class="${rowClass}">
        <td class="td-week"><button type="button" class="wk-link-btn" onclick="openWeekTallyModal(${i})" title="View Week ${i + 1} Tally">${i + 1}</button></td>
        <td class="td-date">${esc(w.date || '-')}</td>
        <td>
          <label class="gpay-cell">
            <input type="checkbox" class="gpay-tick" ${isTicked ? 'checked' : ''} onchange="toggleGpayTick(${i}, this.checked)">
            <span class="gpay-amt-text ${isTicked ? 'ticked' : ''}">${gpayLabel}</span>
          </label>
        </td>
        <td>₹ ${fmt(w.open)}</td>
        <td>₹ ${fmt(w.coll)}</td>
        ${lentCells}
        <td>₹ ${fmt(w.misc)}</td>
        <td class="td-closing">₹ ${fmt(w.closing)}</td>
        <td>${tallyCell}</td>
        <td>
          <div class="td-actions">
            <button class="btn-primary btn-sm" type="button" onclick="startRecordEdit(${i})">Edit</button>
            <button class="btn-danger btn-sm" type="button" onclick="deleteRecord(${i})">Del</button>
          </div>
        </td>
      </tr>
    `;
  }

  const lentHeaders = showSplit
    ? `<th>Lent 78%</th><th>Lent 95%</th>`
    : `<th>Lent</th>`;

  tableBox.innerHTML = `
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>Wk</th>
            <th>Date</th>
            <th>GPay</th>
            <th>In Hand</th>
            <th>Collected</th>
            ${lentHeaders}
            <th>Misc</th>
            <th>Closing</th>
            <th>Cash Check</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>${rows}</tbody>
      </table>
    </div>
  `;

  const wholeSummary = computeWeeksSummary(recs);
  const latestClosing = recs[recs.length - 1].closing;
  wholeBox.innerHTML = `
    <div class="card summary-card">
      <div class="summary-header">
        <h2 class="summary-title">Whole Weeks Tally</h2>
        <span class="badge">${recs.length} ${recs.length === 1 ? 'week' : 'weeks'}</span>
      </div>
      ${renderSummaryBreakdownHTML(wholeSummary, latestClosing, showSplit)}
    </div>
  `;

  initChooseWeeksCard();
  updateChooseWeeksDisplay(true);
}

function initChooseWeeksCard() {
  const chooseBox = document.getElementById('chooseWeeksTallyContainer');
  const recs = getActiveRecords();
  if (!recs.length) {
    chooseBox.innerHTML = '';
    return;
  }

  chooseBox.innerHTML = `
    <div class="card summary-card">
      <div class="summary-header">
        <h2 class="summary-title">Choose Weeks</h2>
        <div class="chip-actions">
          <span class="badge" id="chosenCountBadge">0 selected</span>
          <button type="button" class="btn-secondary btn-sm" onclick="selectAllChosenWeeks()">All</button>
          <button type="button" class="btn-danger btn-sm" id="clearChosenBtn" style="display:none;" onclick="clearChosenWeeks()">Clear</button>
        </div>
      </div>

      <div class="num-weeks-bar">
        <span class="num-weeks-label">No. of weeks:</span>
        <input
          id="numWeeksInput"
          class="num-weeks-input"
          type="number"
          inputmode="numeric"
          min="1"
          max="${recs.length}"
          placeholder="0"
          oninput="applyNumWeeksSelection()"
        >
        <div class="mode-group">
          <button type="button" id="modeLastBtn" class="mode-btn active" onclick="setWeekCountMode('last')">Last</button>
          <button type="button" id="modeFirstBtn" class="mode-btn" onclick="setWeekCountMode('first')">First</button>
        </div>
      </div>

      <div id="chooseWeeksBody"></div>
    </div>
  `;
}

function setWeekCountMode(mode) {
  weekCountMode = mode;
  const lastBtn = document.getElementById('modeLastBtn');
  const firstBtn = document.getElementById('modeFirstBtn');
  if (lastBtn) lastBtn.classList.toggle('active', mode === 'last');
  if (firstBtn) firstBtn.classList.toggle('active', mode === 'first');

  const input = document.getElementById('numWeeksInput');
  const recs = getActiveRecords();
  if (input && !input.value && recs.length > 0) {
    input.value = selectedWeekIndices.size || recs.length;
  }
  applyNumWeeksSelection();
}

function applyNumWeeksSelection() {
  const recs = getActiveRecords();
  const input = document.getElementById('numWeeksInput');
  const raw = input ? parseInt(input.value, 10) : 0;

  selectedWeekIndices.clear();
  if (raw > 0 && recs.length > 0) {
    const count = Math.min(raw, recs.length);
    if (weekCountMode === 'first') {
      for (let i = 0; i < count; i++) selectedWeekIndices.add(i);
    } else {
      for (let i = recs.length - count; i < recs.length; i++) selectedWeekIndices.add(i);
    }
  }
  updateChooseWeeksDisplay(false);
}

function updateChooseWeeksDisplay(syncInput) {
  const body = document.getElementById('chooseWeeksBody');
  const badge = document.getElementById('chosenCountBadge');
  const clearBtn = document.getElementById('clearChosenBtn');
  const input = document.getElementById('numWeeksInput');
  const branch = getActiveBranch();
  const recs = getActiveRecords();
  if (!body || !recs.length) return;

  const showSplit = branchUsesSplitLent(branch, recs);

  if (badge) badge.textContent = `${selectedWeekIndices.size} selected`;
  if (clearBtn) clearBtn.style.display = selectedWeekIndices.size > 0 ? 'inline-flex' : 'none';
  if (syncInput && input) input.value = selectedWeekIndices.size > 0 ? selectedWeekIndices.size : '';

  let chipsHTML = '';
  for (let i = 0; i < recs.length; i++) {
    const isSel = selectedWeekIndices.has(i);
    const datePart = recs[i].date ? ` (${esc(recs[i].date)})` : '';
    chipsHTML += `
      <button type="button" class="week-chip ${isSel ? 'selected' : ''}" onclick="toggleChooseWeek(${i})">
        ${isSel ? '✓ ' : ''}Wk ${i + 1}${datePart}
      </button>
    `;
  }

  const chosenList = [...selectedWeekIndices].sort((a, b) => a - b).map(idx => recs[idx]);
  const chosenSummaryHTML = chosenList.length
    ? renderSummaryBreakdownHTML(computeWeeksSummary(chosenList), null, showSplit)
    : '<div class="muted-note">Enter a number of weeks above or tap individual weeks to view their tally.</div>';

  body.innerHTML = `
    <div class="week-chips">${chipsHTML}</div>
    ${chosenSummaryHTML}
  `;
}

function toggleChooseWeek(index) {
  if (selectedWeekIndices.has(index)) {
    selectedWeekIndices.delete(index);
  } else {
    selectedWeekIndices.add(index);
  }
  updateChooseWeeksDisplay(true);
}

function selectAllChosenWeeks() {
  const recs = getActiveRecords();
  selectedWeekIndices = new Set(recs.map((_, idx) => idx));
  updateChooseWeeksDisplay(true);
}

function clearChosenWeeks() {
  selectedWeekIndices.clear();
  updateChooseWeeksDisplay(true);
}

function startRecordEdit(index) {
  editingRecordIndex = index;
  renderHistory();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function cancelRecordEdit() {
  editingRecordIndex = -1;
  renderHistory();
}

function getEditDenominationData() {
  const notes = {};
  let cashTotal = 0;
  let hasAnyInput = false;

  DENOMS.forEach(val => {
    const el = document.getElementById('e_note' + val);
    const rawStr = el ? el.value.trim() : '';
    const count = Math.max(0, Math.floor(parseFloat(rawStr) || 0));
    if (rawStr !== '') hasAnyInput = true;
    notes[val] = count;
    const subtotal = count * val;
    cashTotal += subtotal;
    const sumEl = document.getElementById('e_sum' + val);
    if (sumEl) sumEl.textContent = '₹ ' + fmt(subtotal);
  });

  const gpayEl = document.getElementById('e_gpay');
  const gpayRaw = gpayEl ? gpayEl.value.trim() : '';
  if (gpayRaw !== '') hasAnyInput = true;
  const gpay = parseFloat(gpayRaw) || 0;
  const grandTotal = cashTotal + gpay;

  return { notes, cashTotal, gpay, grandTotal, hasAnyInput };
}

function clearEditDenominations() {
  DENOMS.forEach(val => {
    const el = document.getElementById('e_note' + val);
    if (el) el.value = '';
  });
  const gpayEl = document.getElementById('e_gpay');
  if (gpayEl) gpayEl.value = '';
  previewRecordEdit();
}

function previewRecordEdit() {
  const el95 = document.getElementById('e_lent95');
  const lent95 = el95 ? (parseFloat(el95.value) || 0) : 0;
  const c = calcClosing(num('e_open'), num('e_coll'), num('e_lent'), lent95, num('e_misc'));
  const el = document.getElementById('e_closing');
  if (el) el.textContent = '₹ ' + fmt(c);

  const d = getEditDenominationData();
  const cashEl = document.getElementById('e_cashTotal');
  const gpayEl = document.getElementById('e_gpayTotal');
  const grandEl = document.getElementById('e_grandTotal');
  const statusEl = document.getElementById('e_tallyStatus');

  if (cashEl) cashEl.textContent = '₹ ' + fmt(d.cashTotal);
  if (gpayEl) gpayEl.textContent = '₹ ' + fmt(d.gpay);
  if (grandEl) grandEl.textContent = '₹ ' + fmt(d.grandTotal);

  if (statusEl) {
    const diff = Math.round(d.grandTotal - c);
    if (!d.hasAnyInput) {
      statusEl.className = 'tally-status neutral';
      statusEl.innerHTML = '<span>Enter note counts or GPay to check tally</span><span></span>';
    } else if (diff === 0) {
      statusEl.className = 'tally-status matched';
      statusEl.innerHTML = '<span>✓ Tallied! Cash + GPay matches New Closing</span><span>₹ 0 diff</span>';
    } else if (diff > 0) {
      statusEl.className = 'tally-status excess';
      statusEl.innerHTML = `<span>Excess cash/GPay counted</span><span>+₹ ${fmt(diff)}</span>`;
    } else {
      statusEl.className = 'tally-status shortage';
      statusEl.innerHTML = `<span>Shortage vs New Closing</span><span>-₹ ${fmt(Math.abs(diff))}</span>`;
    }
  }
}

function saveRecordEdit(index) {
  const open = num('e_open');
  const coll = num('e_coll');
  const lent = num('e_lent');
  const el95 = document.getElementById('e_lent95');
  const recs = getActiveRecords();
  const prev = recs[index] || {};
  const lent95 = el95 ? (parseFloat(el95.value) || 0) : getLent95Value(prev);
  const misc = num('e_misc');
  const date = document.getElementById('e_date').value.trim();
  const d = getEditDenominationData();

  recs[index] = {
    ...prev,
    date,
    open,
    coll,
    lent,
    lent95,
    misc,
    closing: calcClosing(open, coll, lent, lent95, misc),
    denominations: d.hasAnyInput ? d.notes : null,
    cashTotal: d.hasAnyInput ? d.cashTotal : null,
    gpay: d.hasAnyInput ? d.gpay : null,
    countedTotal: d.hasAnyInput ? d.grandTotal : null,
    gpayTicked: d.hasAnyInput ? Boolean(prev.gpayTicked) : false
  };
  saveLocal();
  editingRecordIndex = -1;
  renderHistory();
}

function deleteRecord(index) {
  openConfirmModal(
    'Delete Week',
    `Delete Week ${index + 1} from history?`,
    () => {
      getActiveRecords().splice(index, 1);
      saveLocal();
      editingRecordIndex = -1;
      selectedWeekIndices.clear();
      renderHistory();
    }
  );
}

init();
</script>
</body>
</html>
