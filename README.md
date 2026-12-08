# Game
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>瘋狂打地鼠</title>
  <style>
    :root {
      --bg-sky: #fff8e7;
      --bg-meadow: #c8f2b8;
      --card-bg: #ffffff;
      --primary: #ff6b4a;
      --primary-dark: #e04e2d;
      --secondary: #4ecdc4;
      --secondary-dark: #33aaa2;
      --accent: #ffd166;
      --text-main: #2d2a32;
      --text-muted: #6e6a78;
      --hole-rim: #8d5836;
      --hole-inner: #4a2c18;
      --shadow-soft: 0 12px 30px rgba(77, 45, 24, 0.14);
      --shadow-btn: 0 6px 0 var(--primary-dark);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      font-family: "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", system-ui, -apple-system, sans-serif;
      color: var(--text-main);
      background: linear-gradient(180deg, #fff5d6 0%, #e7f9d8 52%, #bfe9ae 100%);
      overflow-x: hidden;
    }

    .page-wrapper {
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 16px 14px 24px;
      gap: 14px;
    }

    .game-container {
      width: 100%;
      max-width: 540px;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(8px);
      border-radius: 28px;
      padding: 18px 18px 22px;
      box-shadow: var(--shadow-soft);
      border: 3px solid #ffffff;
      position: relative;
      overflow: hidden;
    }

    /* 頂部標題與狀態列 */
    .header {
      text-align: center;
      margin-bottom: 14px;
    }

    .game-title {
      margin: 0 0 12px;
      font-size: clamp(1.65rem, 5vw, 2.25rem);
      font-weight: 900;
      letter-spacing: 2px;
      color: var(--primary);
      text-shadow: 0 3px 0 #ffe0d6;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .hud-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .hud-box {
      background: #fff9ec;
      border: 2px solid #ffe4a3;
      border-radius: 18px;
      padding: 8px 6px;
      text-align: center;
      transition: transform 0.15s ease, background-color 0.2s ease, border-color 0.2s ease;
    }

    .hud-box.bump {
      transform: scale(1.06);
      background: #fff0c2;
    }

    .hud-box.danger {
      background: #ffe5e0;
      border-color: #ff8a75;
      animation: pulseDanger 0.7s infinite alternate;
    }

    @keyframes pulseDanger {
      from { transform: scale(1); }
      to { transform: scale(1.04); }
    }

    .hud-label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--text-muted);
      display: block;
      margin-bottom: 2px;
    }

    .hud-value {
      font-size: clamp(1.25rem, 4vw, 1.65rem);
      font-weight: 900;
      color: var(--text-main);
      line-height: 1.15;
    }

    .hud-box.danger .hud-value {
      color: #d9381e;
    }

    /* 難度提示膠囊 */
    .difficulty-bar {
      margin-top: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-size: 0.85rem;
      font-weight: 700;
      color: #5c5346;
    }

    .difficulty-badge {
      background: var(--accent);
      color: #4a2c18;
      padding: 3px 12px;
      border-radius: 999px;
      font-weight: 800;
      box-shadow: inset 0 -2px 0 rgba(0, 0, 0, 0.08);
      transition: background-color 0.25s ease, transform 0.2s ease;
    }

    .difficulty-badge.lv2 { background: #ffd166; }
    .difficulty-badge.lv3 { background: #ffab5e; }
    .difficulty-badge.lv4 { background: #ff7b6b; color: #ffffff; }
    .difficulty-badge.lv5 { background: #e63946; color: #ffffff; }

    /* 3x3 地鼠洞口舞台 */
    .board-wrapper {
      position: relative;
      background: linear-gradient(180deg, #9be57c 0%, #7ad15b 100%);
      border-radius: 24px;
      padding: clamp(14px, 3.5vw, 24px);
      border: 3px solid #66be48;
      box-shadow: inset 0 5px 12px rgba(58, 128, 34, 0.25);
    }

    .grid-3x3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: clamp(12px, 3vw, 20px);
    }

    .hole-cell {
      position: relative;
      aspect-ratio: 1 / 0.95;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      cursor: pointer;
      touch-action: manipulation;
    }

    /* 地鼠遮罩區域（讓地鼠從洞口往上冒出並被洞緣遮住下半身） */
    .mole-stage {
      position: relative;
      width: 86%;
      height: 82%;
      overflow: hidden;
      border-radius: 0 0 46% 46% / 0 0 35% 35%;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      z-index: 2;
      pointer-events: none;
    }

    .mole {
      width: 78%;
      max-width: 118px;
      transform: translateY(108%);
      transition: transform 0.16s cubic-bezier(0.22, 1.28, 0.36, 1);
      pointer-events: auto;
      cursor: pointer;
      filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.2));
      will-change: transform;
    }

    .hole-cell.active .mole {
      transform: translateY(8%);
    }

    .hole-cell.whacked .mole {
      transform: translateY(20%) scale(0.92, 0.78);
      transition: transform 0.12s ease-out;
    }

    .mole svg {
      width: 100%;
      height: auto;
      display: block;
    }

    /* 洞口土堆與深洞 */
    .hole-back {
      position: absolute;
      bottom: 6%;
      width: 88%;
      height: 36%;
      background: radial-gradient(ellipse at center, var(--hole-inner) 0%, #2d180b 85%);
      border-radius: 50%;
      z-index: 1;
      box-shadow: inset 0 6px 10px rgba(0, 0, 0, 0.55);
    }

    .hole-front-rim {
      position: absolute;
      bottom: 2%;
      width: 92%;
      height: 24%;
      background: linear-gradient(180deg, #b57448 0%, var(--hole-rim) 70%, #6b3f22 100%);
      border-radius: 50%;
      z-index: 3;
      pointer-events: none;
      box-shadow: 0 4px 0 rgba(74, 44, 24, 0.35), inset 0 2px 3px rgba(255, 224, 190, 0.35);
    }

    /* 點擊空洞時的輕微水波/土塵回饋 */
    .miss-puff {
      position: absolute;
      bottom: 12%;
      width: 44%;
      height: 16%;
      border: 2px dashed rgba(255, 255, 255, 0.75);
      border-radius: 50%;
      z-index: 4;
      pointer-events: none;
      opacity: 0;
      transform: scale(0.6);
    }

    .hole-cell.missed .miss-puff {
      animation: missAnim 0.32s ease-out forwards;
    }

    @keyframes missAnim {
      0% {
        opacity: 0.9;
        transform: scale(0.65);
      }
      100% {
        opacity: 0;
        transform: scale(1.25);
      }
    }

    /* 命中 +10 分浮動提示與星光特效 */
    .score-popup {
      position: absolute;
      top: 6%;
      left: 50%;
      transform: translate(-50%, 0) scale(0.7);
      background: #ff4757;
      color: #ffffff;
      font-weight: 900;
      font-size: clamp(1rem, 3.2vw, 1.3rem);
      padding: 3px 11px;
      border-radius: 999px;
      border: 2px solid #ffffff;
      box-shadow: 0 4px 10px rgba(255, 71, 87, 0.35);
      z-index: 10;
      pointer-events: none;
      white-space: nowrap;
      animation: popupFloat 0.65s cubic-bezier(0.18, 0.89, 0.32, 1.28) forwards;
    }

    @keyframes popupFloat {
      0% {
        opacity: 0;
        transform: translate(-50%, 8px) scale(0.65);
      }
      25% {
        opacity: 1;
        transform: translate(-50%, -6px) scale(1.12);
      }
      100% {
        opacity: 0;
        transform: translate(-50%, -44px) scale(0.95);
      }
    }

    .hit-star {
      position: absolute;
      top: 28%;
      left: 50%;
      font-size: 1.35rem;
      pointer-events: none;
      z-index: 9;
      animation: starBurst 0.45s ease-out forwards;
    }

    @keyframes starBurst {
      0% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(0.4) rotate(0deg);
      }
      100% {
        opacity: 0;
        transform: translate(calc(-50% + var(--dx, 0px)), calc(-50% + var(--dy, -24px))) scale(1.2) rotate(45deg);
      }
    }

    /* 開始與結束覆蓋層 */
    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(45, 42, 50, 0.56);
      backdrop-filter: blur(5px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 20;
      border-radius: 24px;
      transition: opacity 0.22s ease;
    }

    .overlay.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .modal-card {
      width: 100%;
      max-width: 390px;
      background: #ffffff;
      border-radius: 24px;
      padding: 24px 20px;
      text-align: center;
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.24);
      border: 3px solid #ffe4a3;
    }

    .modal-emoji {
      font-size: 2.8rem;
      line-height: 1.1;
      margin-bottom: 6px;
    }

    .modal-title {
      margin: 0 0 8px;
      font-size: 1.55rem;
      font-weight: 900;
      color: var(--text-main);
    }

    .modal-desc {
      margin: 0 0 18px;
      font-size: 0.95rem;
      line-height: 1.55;
      color: var(--text-muted);
    }

    .result-stats {
      background: #fff9ec;
      border: 2px solid #ffe4a3;
      border-radius: 18px;
      padding: 14px 12px;
      margin-bottom: 18px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .result-item-label {
      font-size: 0.8rem;
      color: var(--text-muted);
      font-weight: 700;
      display: block;
    }

    .result-item-val {
      font-size: 1.65rem;
      font-weight: 900;
      color: var(--primary);
    }

    .new-record-tag {
      display: none;
      margin: -8px auto 14px;
      background: linear-gradient(90deg, #ff6b4a, #ff9f1c);
      color: #fff;
      font-size: 0.82rem;
      font-weight: 800;
      padding: 4px 14px;
      border-radius: 999px;
      width: fit-content;
      box-shadow: 0 4px 10px rgba(255, 107, 74, 0.3);
    }

    .new-record-tag.show {
      display: block;
      animation: bounceTag 0.6s infinite alternate;
    }

    @keyframes bounceTag {
      from { transform: translateY(0); }
      to { transform: translateY(-3px); }
    }

    .btn-primary {
      width: 100%;
      border: none;
      border-radius: 18px;
      background: linear-gradient(180deg, #ff7c5e 0%, var(--primary) 100%);
      color: #ffffff;
      font-size: 1.15rem;
      font-weight: 900;
      letter-spacing: 1px;
      padding: 14px 20px;
      cursor: pointer;
      box-shadow: var(--shadow-btn);
      transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.15s ease;
    }

    .btn-primary:hover {
      filter: brightness(1.04);
    }

    .btn-primary:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 var(--primary-dark);
    }

    /* 下方操作說明與重新開始列 */
    .footer-panel {
      margin-top: 14px;
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: 18px;
      padding: 12px 14px;
    }

    .guide-title {
      font-size: 0.9rem;
