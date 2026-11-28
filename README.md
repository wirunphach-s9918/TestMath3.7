<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>สวนสนุกคูณหรรษา ป.3 (ห้องเรียนครูตาว MEP)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;600;700&family=Mali:wght@500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --sky-top: #7dd3fc;
      --sky-bottom: #e0f2fe;
      --carnival-red: #ef4444;
      --carnival-yellow: #facc15;
      --carnival-blue: #3b82f6;
      --carnival-pink: #ec4899;
      --carnival-green: #22c55e;
      --carnival-purple: #8b5cf6;
      --carnival-orange: #f97316;
      --cream: #fffbeb;
      --text-dark: #1e293b;
      --shadow: 0 8px 0 rgba(0, 0, 0, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      font-family: 'Mali', 'Kanit', sans-serif;
      background: linear-gradient(180deg, var(--sky-top) 0%, var(--sky-bottom) 65%, #bbf7d0 65%, #86efac 100%);
      min-height: 100vh;
      color: var(--text-dark);
      overflow-x: hidden;
      position: relative;
    }

    /* Clouds background */
    .cloud {
      position: fixed;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 50px;
      z-index: 0;
      pointer-events: none;
      animation: floatCloud linear infinite;
    }
    .cloud::before, .cloud::after {
      content: '';
      position: absolute;
      background: inherit;
      border-radius: 50%;
    }
    .cloud-1 { width: 120px; height: 42px; top: 8%; left: -140px; animation-duration: 38s; }
    .cloud-1::before { width: 55px; height: 55px; top: -25px; left: 20px; }
    .cloud-1::after { width: 40px; height: 40px; top: -15px; right: 20px; }

    .cloud-2 { width: 150px; height: 50px; top: 18%; left: -180px; animation-duration: 52s; animation-delay: -20s; }
    .cloud-2::before { width: 65px; height: 65px; top: -30px; left: 28px; }
    .cloud-2::after { width: 50px; height: 50px; top: -20px; right: 24px; }

    @keyframes floatCloud {
      from { transform: translateX(0); }
      to { transform: translateX(calc(100vw + 220px)); }
    }

    /* Top Header / HUD */
    header {
      position: relative;
      z-index: 10;
      max-width: 1060px;
      margin: 0 auto;
      padding: 14px 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      background: white;
      padding: 8px 18px;
      border-radius: 999px;
      border: 4px solid var(--carnival-red);
      box-shadow: var(--shadow);
      cursor: pointer;
    }

    .brand h1 {
      font-size: 1.25rem;
      color: var(--carnival-red);
      text-shadow: 1px 1px 0 #fde047;
    }

    .hud-group {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .hud-pill {
      background: white;
      border: 3px solid #f59e0b;
      border-radius: 999px;
      padding: 6px 14px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 4px 0 rgba(0,0,0,0.12);
      font-size: 1rem;
    }

    .btn-icon {
      background: white;
      border: 3px solid var(--carnival-blue);
      border-radius: 999px;
      padding: 6px 14px;
      font-family: inherit;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 4px 0 rgba(0,0,0,0.12);
      transition: transform 0.1s;
      font-size: 0.95rem;
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .btn-icon:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 rgba(0,0,0,0.12);
    }

    /* Main Container */
    main {
      position: relative;
      z-index: 5;
      max-width: 1060px;
      margin: 0 auto;
      padding: 10px 18px 40px;
    }

    .screen {
      display: none;
      animation: popIn 0.35s ease;
    }
    .screen.active {
      display: block;
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.95) translateY(10px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }

    /* Welcome Banner */
    .welcome-banner {
      background: repeating-linear-gradient(
        45deg,
        #ef4444,
        #ef4444 20px,
        #ffffff 20px,
        #ffffff 40px
      );
      padding: 10px;
      border-radius: 28px;
      box-shadow: var(--shadow);
      margin-bottom: 24px;
    }

    .welcome-inner {
      background: var(--cream);
      border-radius: 20px;
      padding: 20px 24px;
      text-align: center;
    }

    .welcome-inner h2 {
      font-size: 1.75rem;
      color: #b91c1c;
      margin-bottom: 6px;
    }

    .welcome-inner p {
      font-size: 1.02rem;
      color: #475569;
    }

    .ipst-tag {
      display: inline-block;
      background: #dbeafe;
      color: #1d4ed8;
      border: 2px solid #93c5fd;
      border-radius: 999px;
      padding: 3px 14px;
      font-size: 0.88rem;
      font-weight: 700;
      margin-bottom: 8px;
    }

    /* Creator Credit Badge */
    .creator-badge {
      display: inline-block;
      margin-top: 12px;
      padding: 10px 22px;
      background: #ffffff;
      border: 3px solid #f59e0b;
      border-radius: 18px;
      box-shadow: 0 4px 0 rgba(245, 158, 11, 0.25);
      color: #1e293b;
      line-height: 1.5;
    }

    .creator-badge .creator-name {
      font-size: 1.05rem;
      font-weight: 700;
      color: #b45309;
    }

    .creator-badge .creator-role {
      font-size: 0.95rem;
      font-weight: 600;
      color: #334155;
    }

    /* Park Map Grid (4 Attractions) */
    .attractions-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 18px;
      margin-bottom: 24px;
    }

    .ride-card {
      background: white;
      border-radius: 26px;
      padding: 20px 16px;
      text-align: center;
      border: 5px solid;
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .ride-card:hover {
      transform: translateY(-6px);
    }

    .ride-card.ferris { border-color: var(--carnival-pink); background: linear-gradient(180deg, #fdf2f8 0%, #ffffff 60%); }
    .ride-card.coaster { border-color: var(--carnival-blue); background: linear-gradient(180deg, #eff6ff 0%, #ffffff 60%); }
    .ride-card.balloon { border-color: var(--carnival-orange); background: linear-gradient(180deg, #fff7ed 0%, #ffffff 60%); }
    .ride-card.carousel { border-color: var(--carnival-purple); background: linear-gradient(180deg, #f5f3ff 0%, #ffffff 60%); }

    .ride-emoji {
      font-size: 3.8rem;
      display: inline-block;
      margin-bottom: 8px;
      transition: transform 0.4s;
    }

    .ride-card.ferris:hover .ride-emoji { transform: rotate(45deg) scale(1.1); }
    .ride-card.coaster:hover .ride-emoji { transform: translateX(8px) scale(1.1); }
    .ride-card.balloon:hover .ride-emoji { transform: scale(1.15) rotate(-8deg); }
    .ride-card.carousel:hover .ride-emoji { transform: translateY(-6px) scale(1.1); }

    .ride-badge {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
      color: white;
      margin-bottom: 8px;
    }
    .ferris .ride-badge { background: var(--carnival-pink); }
    .coaster .ride-badge { background: var(--carnival-blue); }
    .balloon .ride-badge { background: var(--carnival-orange); }
    .carousel .ride-badge { background: var(--carnival-purple); }

    .ride-card h3 {
      font-size: 1.25rem;
      margin-bottom: 8px;
    }

    .ride-card p {
      font-size: 0.9rem;
      color: #64748b;
      margin-bottom: 16px;
      line-height: 1.45;
    }

    .play-btn {
      display: inline-block;
      padding: 9px 20px;
      border-radius: 999px;
      font-weight: 700;
      color: white;
      font-size: 1rem;
      box-shadow: 0 4px 0 rgba(0,0,0,0.2);
    }
    .ferris .play-btn { background: var(--carnival-pink); }
    .coaster .play-btn { background: var(--carnival-blue); }
    .balloon .play-btn { background: var(--carnival-orange); }
    .carousel .play-btn { background: var(--carnival-purple); }

    /* Bottom Action Row */
    .park-extras {
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    .extra-btn {
      background: white;
      border: 4px solid #f59e0b;
      border-radius: 20px;
      padding: 14px 24px;
      font-family: inherit;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: var(--shadow);
      display: flex;
      align-items: center;
      gap: 10px;
      transition: transform 0.15s;
    }
    .extra-btn:hover { transform: translateY(-3px); }
    .extra-btn.chart-btn { border-color: var(--carnival-green); color: #15803d; }
    .extra-btn.shop-btn { border-color: #f59e0b; color: #b45309; }

    /* GAME SCREEN */
    .game-box {
      background: white;
      border-radius: 30px;
      border: 6px solid var(--carnival-yellow);
      box-shadow: var(--shadow);
      padding: 22px;
      max-width: 780px;
      margin: 0 auto;
    }

    .game-top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
      gap: 10px;
      flex-wrap: wrap;
    }

    .back-btn {
      background: #f1f5f9;
      border: 2px solid #cbd5e1;
      border-radius: 999px;
      padding: 6px 14px;
      font-family: inherit;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.95rem;
    }

    .progress-track {
      flex: 1;
      min-width: 180px;
      background: #e2e8f0;
      height: 24px;
      border-radius: 999px;
      position: relative;
      overflow: hidden;
      border: 2px solid #cbd5e1;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #f472b6, #facc15, #4ade80);
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    .progress-text {
      font-weight: 700;
      font-size: 1rem;
      color: #334155;
    }

    /* Animated Ride Visual Stage */
    .ride-stage {
      background: linear-gradient(180deg, #e0f2fe 0%, #bae6fd 100%);
      border-radius: 20px;
      padding: 14px;
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border: 3px dashed #7dd3fc;
      min-height: 82px;
      position: relative;
      overflow: hidden;
    }

    .stage-mascot {
      font-size: 2.8rem;
      transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
      z-index: 2;
    }

    .stage-track {
      flex: 1;
      height: 6px;
      background: repeating-linear-gradient(90deg, #94a3b8 0 12px, transparent 12px 20px);
      margin: 0 14px;
      position: relative;
    }

    .stage-rider {
      position: absolute;
      top: -28px;
      left: 0%;
      font-size: 2.2rem;
      transition: left 0.5s ease;
    }

    .streak-badge {
      background: #fef08a;
      border: 2px solid #eab308;
      color: #854d0e;
      padding: 4px 12px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.9rem;
      z-index: 2;
    }

    /* Question Display */
    .question-area {
      background: var(--cream);
      border: 3px solid #fde68a;
      border-radius: 22px;
      padding: 22px 18px;
      text-align: center;
      margin-bottom: 18px;
      position: relative;
    }

    .question-label {
      font-size: 0.95rem;
      color: #d97706;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .question-text {
      font-size: 2.35rem;
      font-weight: 700;
      color: #1e293b;
      line-height: 1.3;
    }

    .question-text .blank-box {
      display: inline-block;
      min-width: 58px;
      padding: 0 10px;
      border: 3px dashed #f97316;
      background: #fff7ed;
      color: #ea580c;
      border-radius: 12px;
      margin: 0 4px;
    }

    .question-text.word-problem {
      font-size: 1.25rem;
      line-height: 1.65;
      text-align: left;
      background: white;
      padding: 16px;
      border-radius: 14px;
      border: 2px solid #fed7aa;
    }

    .tool-buttons {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 14px;
    }

    .hint-toggle-btn {
      background: #fff7ed;
      border: 2px solid #fb923c;
      color: #c2410c;
      padding: 6px 14px;
      border-radius: 999px;
      font-family: inherit;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.9rem;
    }

    .scratch-toggle-btn {
      background: #eff6ff;
      border: 2px solid #60a5fa;
      color: #1d4ed8;
      padding: 6px 14px;
      border-radius: 999px;
      font-family: inherit;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.9rem;
    }

    .hint-box {
      display: none;
      margin-top: 12px;
      background: #ecfdf5;
      border: 2px dashed #34d399;
      border-radius: 14px;
      padding: 12px 14px;
      font-size: 0.98rem;
      color: #065f46;
      text-align: left;
      line-height: 1.55;
    }
    .hint-box.show {
      display: block;
      animation: popIn 0.25s ease;
    }

    /* Scratchpad Box */
    .scratchpad-box {
      display: none;
      margin-top: 12px;
      background: #ffffff;
      border: 2px solid #93c5fd;
      border-radius: 16px;
      padding: 10px;
      text-align: center;
    }
    .scratchpad-box.show {
      display: block;
      animation: popIn 0.25s ease;
    }
    .scratchpad-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
      font-size: 0.88rem;
      color: #475569;
      font-weight: 600;
    }
    .clear-pad-btn {
      background: #fee2e2;
      color: #b91c1c;
      border: 1px solid #fca5a5;
      border-radius: 999px;
      padding: 3px 10px;
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
    }
    #scratch-canvas {
      width: 100%;
      height: 190px;
      background-color: #f8fafc;
      background-image: linear-gradient(#e2e8f0 1px, transparent 1px),
                        linear-gradient(90deg, #e2e8f0 1px, transparent 1px);
      background-size: 20px 20px;
      border: 2px dashed #cbd5e1;
      border-radius: 12px;
      cursor: crosshair;
      touch-action: none;
    }

    /* Answer Choices */
    .choices-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .choice-btn {
      background: white;
      border: 4px solid #3b82f6;
      border-radius: 20px;
      padding: 16px 12px;
      font-family: inherit;
      font-size: 1.55rem;
      font-weight: 700;
      color: #1e40af;
      cursor: pointer;
      box-shadow: 0 6px 0 #93c5fd;
      transition: transform 0.1s, background-color 0.2s;
      position: relative;
    }

    .choice-btn:hover:not(:disabled) {
      background: #eff6ff;
      transform: translateY(-2px);
    }

    .choice-btn:active:not(:disabled) {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #93c5fd;
    }

    .choice-btn.correct {
      background: #dcfce7;
      border-color: #16a34a;
      color: #15803d;
      box-shadow: 0 6px 0 #86efac;
      animation: bounce 0.4s;
    }

    .choice-btn.wrong {
      background: #fee2e2;
      border-color: #dc2626;
      color: #b91c1c;
      box-shadow: 0 6px 0 #fca5a5;
      animation: shake 0.35s;
    }

    @keyframes bounce {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.06); }
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-8px); }
      75% { transform: translateX(8px); }
    }

    .feedback-banner {
      margin-top: 16px;
      padding: 12px;
      border-radius: 16px;
      text-align: center;
      font-weight: 700;
      font-size: 1.1rem;
      display: none;
    }
    .feedback-banner.ok { display: block; background: #dcfce7; color: #166534; border: 2px solid #4ade80; }
    .feedback-banner.err { display: block; background: #fee2e2; color: #991b1b; border: 2px solid #f87171; }

    /* RESULT SCREEN */
    .result-card {
      background: white;
      border-radius: 30px;
      border: 6px solid var(--carnival-pink);
      box-shadow: var(--shadow);
      max-width: 560px;
      margin: 20px auto;
      padding: 30px 24px;
      text-align: center;
    }

    .result-stars {
      font-size: 3.5rem;
      margin: 10px 0;
    }

    .result-stats {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin: 20px 0;
    }

    .stat-box {
      background: var(--cream);
      border: 3px solid #fde047;
      border-radius: 18px;
      padding: 14px;
    }
    .stat-box .num { font-size: 2rem; font-weight: 700; color: #d97706; }
    .stat-box .lbl { font-size: 0.9rem; color: #64748b; }

    .result-actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .primary-btn {
      background: var(--carnival-green);
      color: white;
      border: none;
      border-radius: 999px;
      padding: 12px 28px;
      font-family: inherit;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 5px 0 #15803d;
    }
    .secondary-btn {
      background: var(--carnival-blue);
      color: white;
      border: none;
      border-radius: 999px;
      padding: 12px 28px;
      font-family: inherit;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 5px 0 #1d4ed8;
    }

    /* MODALS */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.6);
      z-index: 50;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-overlay.open {
      display: flex;
    }
    .modal-content {
      background: white;
      border-radius: 28px;
      border: 5px solid var(--carnival-yellow);
      max-width: 720px;
      width: 100%;
      max-height: 88vh;
      overflow-y: auto;
      padding: 24px;
      position: relative;
      animation: popIn 0.25s ease;
    }
    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }
    .close-modal {
      background: #fee2e2;
      color: #dc2626;
      border: none;
      width: 38px;
      height: 38px;
      border-radius: 50%;
      font-size: 1.2rem;
      font-weight: 700;
      cursor: pointer;
    }

    /* Shop Grid */
    .shop-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
      gap: 14px;
    }
    .prize-item {
      background: var(--cream);
      border: 3px solid #fed7aa;
      border-radius: 20px;
      padding: 14px 10px;
      text-align: center;
    }
    .prize-item.owned {
      background: #f0fdf4;
      border-color: #4ade80;
    }
    .prize-icon { font-size: 3rem; margin-bottom: 6px; }
    .prize-name { font-weight: 700; font-size: 1rem; margin-bottom: 8px; }
    .buy-btn {
      background: #f59e0b;
      color: white;
      border: none;
      border-radius: 999px;
      padding: 6px 14px;
      font-family: inherit;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.9rem;
    }
    .buy-btn:disabled {
      background: #cbd5e1;
      cursor: not-allowed;
    }
    .owned-tag {
      display: inline-block;
      background: #22c55e;
      color: white;
      border-radius: 999px;
      padding: 4px 12px;
      font-size: 0.85rem;
      font-weight: 700;
    }

    /* Multiplication Chart */
    .table-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      margin-bottom: 16px;
    }
    .tab-num {
      background: #eff6ff;
      border: 2px solid #93c5fd;
      border-radius: 12px;
      padding: 6px 12px;
      font-family: inherit;
      font-weight: 700;
      cursor: pointer;
    }
    .tab-num.active {
      background: #3b82f6;
      color: white;
      border-color: #1d4ed8;
    }
    .mult-list {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      background: #f8fafc;
      padding: 14px;
      border-radius: 16px;
    }
    .mult-row {
      background: white;
      padding: 8px 12px;
      border-radius: 10px;
      border: 1px solid #e2e8f0;
      font-size: 1.1rem;
      font-weight: 700;
      text-align: center;
      color: #334155;
    }

    #confetti-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 100;
    }

    @media (max-width: 600px) {
      .brand h1 { font-size: 1.05rem; }
      .question-text { font-size: 1.85rem; }
      .choice-btn { font-size: 1.3rem; padding: 14px 8px; }
      .mult-list { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <div class="cloud cloud-1"></div>
  <div class="cloud cloud-2"></div>
  <canvas id="confetti-canvas"></canvas>

  <header>
    <div class="brand" onclick="goHome()">
      <span style="font-size: 1.8rem;">🎪</span>
      <h1>สวนสนุกคูณหรรษา ป.3 (สสวท.)</h1>
    </div>

    <div class="hud-group">
      <div class="hud-pill" title="ตั๋วรางวัลที่สะสมได้">
        <span>🎟️</span>
        <span id="ticket-count">0</span> ตั๋ว
      </div>
      <div class="hud-pill" title="ของรางวัลที่สะสมได้">
        <span>🎁</span>
        <span id="prize-count">0</span>/6
      </div>
      <button class="btn-icon" id="sound-toggle" onclick="toggleSound()">
        🔊 เสียง: เปิด
      </button>
    </div>
  </header>

  <main>
    <!-- HOME SCREEN (PARK MAP) -->
    <section id="home-screen" class="screen active">
      <div class="welcome-banner">
        <div class="welcome-inner">
          <div class="ipst-tag">📘 หลักสูตร สสวท. คณิตศาสตร์ ป.3 (ฉบับปรับปรุง 2560)</div>
          <h2>🎡 ยินดีต้อนรับสู่สวนสนุกแห่งการคูณ! 🎢</h2>
          <p>ตะลุยทั้ง 4 เครื่องเล่น ฝึกคูณเลขถึงหลักพัน 2 หลัก×2 หลัก หาตัวไม่ทราบค่า และโจทย์ 2 ขั้นตอน เพื่อสะสม <strong>ตั๋วทอง 🎟️</strong> แลกของรางวัล!</p>
          <div class="creator-badge">
            <div class="creator-name">👩‍🏫 จัดทำโดย นางวิรัลพัชษ์ สว่างเดือน</div>
            <div class="creator-role">ครูผู้สอน วิชาคณิตศาสตร์ สาย MEP</div>
          </div>
        </div>
      </div>

      <div class="attractions-grid">
        <!-- Ride 1 -->
        <div class="ride-card ferris" onclick="startGame('ferris')">
          <div>
            <div class="ride-emoji">🎡</div>
            <div><span class="ride-badge">ด่านที่ 1 • พื้นฐาน ป.3</span></div>
            <h3>ชิงช้าสวรรค์หลักร้อย-พัน</h3>
            <p>คูณ 1 หลักกับ 100–9,000 และคูณเลข 2–3 หลักแบบมีการทด (เช่น 246 × 4)</p>
          </div>
          <span class="play-btn">ขึ้นชิงช้าสวรรค์!</span>
        </div>

        <!-- Ride 2 -->
        <div class="ride-card coaster" onclick="startGame('coaster')">
          <div>
            <div class="ride-emoji">🎢</div>
            <div><span class="ride-badge">ด่านที่ 2 • ท้าทาย สสวท.</span></div>
            <h3>รถไฟเหาะ 4 หลัก &amp; 2×2 หลัก</h3>
            <p>คูณ 1 หลักกับเลข 4 หลัก และคูณเลข 2 หลักกับ 2 หลัก (เช่น 34 × 25)</p>
          </div>
          <span class="play-btn">ซิ่งรถไฟเหาะ!</span>
        </div>

        <!-- Ride 3 -->
        <div class="ride-card balloon" onclick="startGame('balloon')">
          <div>
            <div class="ride-emoji">🎯</div>
            <div><span class="ride-badge">ด่านที่ 3 • ตัวชี้วัดสำคัญ</span></div>
            <h3>ปาโป่งหาตัวไม่ทราบค่า</h3>
            <p>หาจำนวนที่หายไปในประโยคสัญลักษณ์ (เช่น 8 × ⬜ = 560, ⬜ × 15 = 300)</p>
          </div>
          <span class="play-btn">ปาโป่งเลย!</span>
        </div>

        <!-- Ride 4 -->
        <div class="ride-card carousel" onclick="startGame('carousel')">
          <div>
            <div class="ride-emoji">🎠</div>
            <div><span class="ride-badge">ด่านที่ 4 • วิเคราะห์โจทย์</span></div>
            <h3>ม้าหมุนโจทย์ 1–2 ขั้นตอน</h3>
            <p>แก้โจทย์ปัญหาการคูณ 1 ขั้นตอนเลขหลักร้อย-พัน และโจทย์ 2 ขั้นตอน (+, −, ×)</p>
          </div>
          <span class="play-btn">ขี่ม้าหมุนเลย!</span>
        </div>
      </div>

      <div class="park-extras">
        <button class="extra-btn chart-btn" onclick="openChartModal()">
          <span>📖</span> ห้องฝึกท่องสูตรคูณ (แม่ 2-12)
        </button>
        <button class="extra-btn shop-btn" onclick="openShopModal()">
          <span>🧸</span> ซุ้มแลกของรางวัล (<span id="shop-badge-count">0/6</span>)
        </button>
      </div>
    </section>

    <!-- GAME SCREEN -->
    <section id="game-screen" class="screen">
      <div class="game-box">
        <div class="game-top-bar">
          <button class="back-btn" onclick="goHome()">⬅ กลับแผนที่</button>
          <div class="progress-track">
            <div class="progress-fill" id="progress-fill"></div>
          </div>
          <div class="progress-text" id="progress-text">ข้อ 1 / 8</div>
        </div>

        <div class="ride-stage">
          <div class="stage-mascot" id="stage-ride-icon">🎡</div>
          <div class="stage-track">
            <div class="stage-rider" id="stage-rider">🧒</div>
          </div>
          <div class="streak-badge" id="streak-badge">🔥 ต่อเนื่อง: 0</div>
        </div>

        <div class="question-area">
          <div class="question-label" id="question-label">ชิงช้าสวรรค์หลักร้อย-พัน</div>
          <div class="question-text" id="question-text">246 × 4 = ?</div>

          <div class="tool-buttons">
            <button class="hint-toggle-btn" onclick="toggleHint()">🔍 ขอตัวช่วยวิธีคิด</button>
            <button class="scratch-toggle-btn" onclick="toggleScratchpad()">✏️ กระดาษทดเลข</button>
          </div>

          <div class="hint-box" id="hint-box"></div>

          <div class="scratchpad-box" id="scratchpad-box">
            <div class="scratchpad-header">
              <span>✏️ เขียนตั้งคูณทดเลขตรงนี้ได้เลย</span>
              <button class="clear-pad-btn" onclick="clearScratchpad()">🧹 ล้างกระดาษ</button>
            </div>
            <canvas id="scratch-canvas"></canvas>
          </div>
        </div>

        <div class="choices-grid" id="choices-grid"></div>

        <div class="feedback-banner" id="feedback-banner"></div>
      </div>
    </section>

    <!-- RESULT SCREEN -->
    <section id="result-screen" class="screen">
      <div class="result-card">
        <div style="font-size: 3.5rem;" id="result-emoji">🎉</div>
        <h2 id="result-title" style="color: #be185d; font-size: 1.8rem;">ยอดเยี่ยมมาก!</h2>
        <div class="result-stars" id="result-stars">⭐⭐⭐</div>
        <p id="result-message" style="color: #475569; margin-bottom: 10px;">หนูเก่งการคูณมากเลย!</p>

        <div class="result-stats">
          <div class="stat-box">
            <div class="num" id="res-correct">8 / 8</div>
            <div class="lbl">ตอบถูก</div>
          </div>
          <div class="stat-box">
            <div class="num" id="res-tickets">+120 🎟️</div>
            <div class="lbl">ตั๋วที่ได้รับ</div>
          </div>
        </div>

        <div class="result-actions">
          <button class="primary-btn" onclick="replayGame()">🔄 เล่นด่านนี้อีกครั้ง</button>
          <button class="secondary-btn" onclick="goHome()">🗺️ ไปเครื่องเล่นอื่น</button>
        </div>
      </div>
    </section>
  </main>

  <!-- PRIZE SHOP MODAL -->
  <div class="modal-overlay" id="shop-modal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>🧸 ซุ้มแลกของรางวัลสวนสนุก</h2>
        <button class="close-modal" onclick="closeModals()">✕</button>
      </div>
      <p style="margin-bottom: 14px; color: #475569;">
        หนูมีตั๋วอยู่ <strong style="color: #d97706; font-size: 1.2rem;" id="shop-tickets">0</strong> 🎟️ เลือกแลกของที่ระลึกได้เลย!
      </p>
      <div class="shop-grid" id="shop-grid"></div>
    </div>
  </div>

  <!-- MULTIPLICATION CHART MODAL -->
  <div class="modal-overlay" id="chart-modal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>📖 ตารางสูตรคูณวิเศษ</h2>
        <button class="close-modal" onclick="closeModals()">✕</button>
      </div>
      <div class="table-tabs" id="table-tabs"></div>
      <div class="mult-list" id="mult-list"></div>
    </div>
  </div>

  <script>
    // ---------- STATE & STORAGE ----------
    const STORAGE_KEY = 'math_park_p3_ipst_save';
    let state = {
      tickets: 0,
      ownedPrizes: [],
      soundOn: true
    };

    const PRIZES = [
      { id: 'cotton', name: 'สายไหมสีรุ้ง', icon: '🍭', price: 60 },
      { id: 'popcorn', name: 'ป๊อปคอร์นเนยหอม', icon: '🍿', price: 90 },
      { id: 'balloon', name: 'ลูกโป่งสวรรค์', icon: '🎈', price: 120 },
      { id: 'bear', name: 'ตุ๊กตาหมีนักคูณ', icon: '🧸', price: 180 },
      { id: 'dino', name: 'ไดโนเสาร์ตัวจิ๋ว', icon: '🦖', price: 240 },
      { id: 'crown', name: 'มงกุฎเจ้าแห่งการคูณ', icon: '👑', price: 320 }
    ];

    let currentMode = 'ferris';
    let questions = [];
    let qIndex = 0;
    let score = 0;
    let streak = 0;
    let earnedTickets = 0;
    let isLocked = false;
    const TOTAL_QUESTIONS = 8;

    function fmt(n) {
      return Number(n).toLocaleString('en-US');
    }

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          state = { ...state, ...JSON.parse(saved) };
        }
      } catch (e) {}
      updateHUD();
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
      updateHUD();
    }

    function updateHUD() {
      document.getElementById('ticket-count').textContent = fmt(state.tickets);
      document.getElementById('prize-count').textContent = state.ownedPrizes.length;
      document.getElementById('shop-badge-count').textContent = `${state.ownedPrizes.length}/${PRIZES.length}`;
      document.getElementById('sound-toggle').textContent = state.soundOn ? '🔊 เสียง: เปิด' : '🔇 เสียง: ปิด';
    }

    // ---------- WEB AUDIO SOUND EFFECTS ----------
    let audioCtx = null;
    function playSound(type) {
      if (!state.soundOn) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === 'suspended') audioCtx.resume();
        const now = audioCtx.currentTime;

        if (type === 'click') {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(700, now + 0.08);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.08);
          osc.connect(gain); gain.connect(audioCtx.destination);
          osc.start(now); osc.stop(now + 0.09);
        } else if (type === 'correct') {
          [523.25, 659.25, 783.99].forEach((freq, i) => {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(freq, now + i * 0.07);
            gain.gain.setValueAtTime(0.15, now + i * 0.07);
            gain.gain.exponentialRampToValueAtTime(0.01, now + i * 0.07 + 0.2);
            osc.connect(gain); gain.connect(audioCtx.destination);
            osc.start(now + i * 0.07); osc.stop(now + i * 0.07 + 0.22);
          });
        } else if (type === 'wrong') {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(240, now);
          osc.frequency.linearRampToValueAtTime(160, now + 0.22);
          gain.gain.setValueAtTime(0.1, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.24);
          osc.connect(gain); gain.connect(audioCtx.destination);
          osc.start(now); osc.stop(now + 0.25);
        } else if (type === 'win') {
          [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(freq, now + i * 0.1);
            gain.gain.setValueAtTime(0.18, now + i * 0.1);
            gain.gain.exponentialRampToValueAtTime(0.01, now + i * 0.1 + 0.35);
            osc.connect(gain); gain.connect(audioCtx.destination);
            osc.start(now + i * 0.1); osc.stop(now + i * 0.1 + 0.38);
          });
        }
      } catch (e) {}
    }

    function toggleSound() {
      state.soundOn = !state.soundOn;
      saveState();
      if (state.soundOn) playSound('click');
    }

    // ---------- NAVIGATION ----------
    function showScreen(id) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    function goHome() {
      playSound('click');
      showScreen('home-screen');
    }

    // ---------- SMART DISTRACTORS GENERATOR (IPST LEVEL) ----------
    function rand(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    function shuffle(arr) {
      return [...arr].sort(() => Math.random() - 0.5);
    }

    function makeChoices(correctAns) {
      const set = new Set([correctAns]);

      // Smart candidates: keep the same last digit (carrying errors, zero-count errors)
      const candidates = [];
      if (correctAns >= 100) {
        candidates.push(correctAns + 10, correctAns - 10, correctAns + 20, correctAns - 20);
        candidates.push(correctAns + 100, correctAns - 100, correctAns + 200, correctAns - 200);
      }
      if (correctAns >= 1000) {
        candidates.push(correctAns + 1000, correctAns - 1000);
      }
      if (correctAns % 10 === 0 && correctAns >= 100) {
        candidates.push(correctAns / 10);
        if (correctAns * 10 <= 99999) candidates.push(correctAns * 10);
      }
      if (correctAns < 100) {
        candidates.push(correctAns + 10, correctAns - 10, correctAns + 2, correctAns - 2, correctAns + 4, correctAns - 4);
      }

      shuffle(candidates).forEach(val => {
        if (set.size < 4 && Number.isInteger(val) && val > 0 && val !== correctAns) {
          set.add(val);
        }
      });

      let guard = 0;
      while (set.size < 4 && guard < 60) {
        guard++;
        const step = correctAns >= 1000 ? rand(1, 5) * 100 : (correctAns >= 100 ? rand(1, 5) * 10 : rand(1, 6));
        const fake = Math.random() < 0.5 ? correctAns + step : correctAns - step;
        if (fake > 0 && fake !== correctAns) set.add(fake);
      }

      while (set.size < 4) {
        set.add(correctAns + set.size * 10);
      }

      return shuffle(Array.from(set));
    }

    // ---------- QUESTION GENERATORS (สสวท. ป.3) ----------
    // ด่าน 1: ชิงช้าสวรรค์หลักร้อย-พัน (คูณ 100-9,000 และ 1 หลัก × 2-3 หลัก มีตัวทด)
    function generateFerrisQuestions() {
      const qs = [];
      for (let i = 0; i < TOTAL_QUESTIONS; i++) {
        if (i < 2) {
          // 1-digit x multiples of 100 or 1,000
          const isThousand = i === 1;
          const base = rand(2, 9);
          const mult = isThousand ? rand(2, 9) * 1000 : rand(2, 9) * 100;
          const swap = Math.random() < 0.5;
          const a = swap ? mult : base;
          const b = swap ? base : mult;
          const ans = a * b;
          const small = (mult / (isThousand ? 1000 : 100)) * base;
          const zeros = isThousand ? 3 : 2;

          qs.push({
            label: '🎡 ด่านที่ 1 • คูณด้วยพหุคูณของ 100 และ 1,000',
            textHTML: `${fmt(a)} × ${fmt(b)} = ?`,
            isWord: false,
            answer: ans,
            choices: makeChoices(ans),
            hint: `<strong>วิธีคิดแบบ สสวท.:</strong><br>1) นำเลขโดดที่ไม่ใช่ 0 มาคูณกันก่อน: <strong>${mult / (isThousand ? 1000 : 100)} × ${base} = ${small}</strong><br>2) เติม 0 ต่อท้าย <strong>${zeros} ตัว</strong> จะได้ <strong>${fmt(ans)}</strong>`
          });
        } else if (i < 5) {
          // 1-digit x 2-digit (with carrying)
          const big = rand(24, 98);
          const small = rand(3, 9);
          const swap = Math.random() < 0.5;
          const a = swap ? small : big;
          const b = swap ? big : small;
          const ans = a * b;
          const tens = Math.floor(big / 10) * 10;
          const ones = big % 10;

          qs.push({
            label: '🎡 ด่านที่ 1 • การคูณ 1 หลักกับ 2 หลัก (มีการทด)',
            textHTML: `${fmt(a)} × ${fmt(b)} = ?`,
            isWord: false,
            answer: ans,
            choices: makeChoices(ans),
            hint: `<strong>ตั้งคูณหรือแยกตามค่าประจำหลัก:</strong><br>• หลักหน่วย: <strong>${ones} × ${small} = ${ones * small}</strong> (ใส่หลักหน่วย ทดหลักสิบ)<br>• หลักสิบ: <strong>${tens} × ${small} = ${fmt(tens * small)}</strong><br>• รวมผลคูณ: ${fmt(tens * small)} + ${ones * small} = <strong>${fmt(ans)}</strong>`
          });
        } else {
          // 1-digit x 3-digit (with carrying)
          const big = rand(125, 895);
          const small = rand(3, 9);
          const swap = Math.random() < 0.5;
          const a = swap ? small : big;
          const b = swap ? big : small;
          const ans = a * b;
          const h = Math.floor(big / 100) * 100;
          const t = Math.floor((big % 100) / 10) * 10;
          const o = big % 10;

          qs.push({
            label: '🎡 ด่านที่ 1 • การคูณ 1 หลักกับ 3 หลัก (มีการทด)',
            textHTML: `${fmt(a)} × ${fmt(b)} = ?`,
            isWord: false,
            answer: ans,
            choices: makeChoices(ans),
            hint: `<strong>คูณทีละหลักจากขวาไปซ้าย (อย่าลืมตัวทด!):</strong><br>• ${h} × ${small} = ${fmt(h * small)}<br>• ${t} × ${small} = ${fmt(t * small)}<br>• ${o} × ${small} = ${o * small}<br>นำมารวมกันได้ <strong>${fmt(ans)}</strong>`
          });
        }
      }
      return qs;
    }

    // ด่าน 2: รถไฟเหาะ 4 หลัก & 2 หลัก × 2 หลัก
    function generateCoasterQuestions() {
      const qs = [];
      for (let i = 0; i < TOTAL_QUESTIONS; i++) {
        if (i < 3) {
          // 1-digit x 4-digit (result <= 99,999)
          const big = rand(1054, 8965);
          const small = rand(2, 9);
          const swap = Math.random() < 0.4;
          const a = swap ? small : big;
          const b = swap ? big : small;
          const ans = a * b;

          const th = Math.floor(big / 1000) * 1000;
          const rest = big % 1000;

          qs.push({
            label: '🎢 ด่านที่ 2 • การคูณ 1 หลักกับ 4 หลัก',
            textHTML: `${fmt(a)} × ${fmt(b)} = ?`,
            isWord: false,
            answer: ans,
            choices: makeChoices(ans),
            hint: `<strong>ตั้งคูณเลข 4 หลัก:</strong><br>คูณตั้งแต่หลักหน่วย → สิบ → ร้อย → พัน ตามลำดับ<br>(เช็กหลักพันคร่าว ๆ: ${fmt(th)} × ${small} = ${fmt(th * small)} บวกกับ ${rest} × ${small} = ${fmt(rest * small)})`
          });
        } else if (i < 5) {
          // 2-digit x multiple of 10
          const a = rand(14, 78);
          const tens = rand(2, 9) * 10;
          const ans = a * tens;
          const step1 = a * (tens / 10);

          qs.push({
            label: '🎢 ด่านที่ 2 • เลข 2 หลักคูณพหุคูณของ 10',
            textHTML: `${a} × ${tens} = ?`,
            isWord: false,
            answer: ans,
            choices: makeChoices(ans),
            hint: `<strong>วิธีคิดลัด สสวท.:</strong><br>1) หา <strong>${a} × ${tens / 10} = ${fmt(step1)}</strong><br>2) แล้วเติม 0 ต่อท้าย 1 ตัว ได้ <strong>${fmt(ans)}</strong>`
          });
        } else {
          // 2-digit x 2-digit
          const a = rand(16, 68);
          const b = rand(13, 47);
          const ans = a * b;
          const bTens = Math.floor(b / 10) * 10;
          const bOnes = b % 10;

          qs.push({
            label: '🎢 ด่านที่ 2 • การคูณเลข 2 หลักกับ 2 หลัก',
            textHTML: `${a} × ${b} = ?`,
            isWord: false,
            answer: ans,
            choices: makeChoices(ans),
            hint: `<strong>วิธีตั้งคูณ 2 บรรทัด (สสวท.):</strong><br>• บรรทัดที่ 1 (คูณหลักหน่วย): ${a} × ${bOnes} = <strong>${fmt(a * bOnes)}</strong><br>• บรรทัดที่ 2 (คูณหลักสิบ): ${a} × ${bTens} = <strong>${fmt(a * bTens)}</strong><br>• นำผลคูณทั้ง 2 บรรทัดมาบวกกัน!`
          });
        }
      }
      return qs;
    }

    // ด่าน 3: ปาโป่งหาตัวไม่ทราบค่า (Missing Value)
    function generateBalloonQuestions() {
      const qs = [];
      for (let i = 0; i < TOTAL_QUESTIONS; i++) {
        let a, b, ans, textHTML, hint;

        if (i < 2) {
          // Multiply by 100 or 1000 missing
          const single = rand(3, 9);
          const mult = Math.random() < 0.5 ? rand(2, 9) * 100 : rand(2, 9) * 1000;
          const prod = single * mult;
          if (Math.random() < 0.5) {
            ans = mult;
            textHTML = `${single} × <span class="blank-box">⬜</span> = ${fmt(prod)}`;
            hint = `ดูจำนวนเลข 0 และสูตรคูณแม่ ${single}:<br>${single} คูณอะไรได้ ${prod / (mult >= 1000 ? 1000 : 100)} แล้วเติม 0 อีก ${mult >= 1000 ? 3 : 2} ตัว?`;
          } else {
            ans = single;
            textHTML = `<span class="blank-box">⬜</span> × ${fmt(mult)} = ${fmt(prod)}`;
            hint = `ตัด 0 ออกทั้งสองข้างชั่วคราว:<br>อะไรคูณ ${mult / (mult >= 1000 ? 1000 : 100)} แล้วได้ ${prod / (mult >= 1000 ? 1000 : 100)}?`;
          }
        } else if (i < 5) {
          // 1-digit x 2-digit missing
          const single = rand(3, 9);
          const twoDigit = rand(12, 65);
          const prod = single * twoDigit;

          if (i % 2 === 0) {
            ans = twoDigit;
            textHTML = `${single} × <span class="blank-box">⬜</span> = ${fmt(prod)}`;
            hint = `ใช้ความสัมพันธ์ของการคูณและการหาร:<br>หาได้จาก <strong>${fmt(prod)} ÷ ${single}</strong><br>(ลองดู: ${single} × ${Math.floor(twoDigit / 10) * 10} = ${single * Math.floor(twoDigit / 10) * 10} ขาดอีก ${prod - single * Math.floor(twoDigit / 10) * 10})`;
          } else {
            ans = single;
            textHTML = `<span class="blank-box">⬜</span> × ${twoDigit} = ${fmt(prod)}`;
            hint = `ลองประมาณค่าและเช็กหลักหน่วย:<br>อะไรคูณกับ ${twoDigit} ได้ ${fmt(prod)}? (ลองนำ ${fmt(prod)} ÷ ${twoDigit})`;
          }
        } else {
          // 2-digit x 2-digit or 10-multiple missing
          const factor1 = rand(12, 35);
          const factor2 = i === 5 ? rand(2, 6) * 10 : rand(11, 24);
          const prod = factor1 * factor2;
          ans = factor2;
          textHTML = `${factor1} × <span class="blank-box">⬜</span> = ${fmt(prod)}`;
          hint = `หาค่าตัวไม่ทราบค่าจาก <strong>${fmt(prod)} ÷ ${factor1}</strong><br>หรือสังเกตเลขหลักหน่วยและลองนำตัวเลือกไปคูณกับ ${factor1} เพื่อตรวจสอบ!`;
        }

        qs.push({
          label: '🎯 ด่านที่ 3 • หาค่าของตัวไม่ทราบค่าในประโยคสัญลักษณ์',
          textHTML,
          isWord: false,
          answer: ans,
          choices: makeChoices(ans),
          hint
        });
      }
      return qs;
    }

    // ด่าน 4: ม้าหมุนโจทย์ปัญหา สสวท. (1 ขั้นตอนเลขใหญ่ & 2 ขั้นตอน)
    function generateCarouselQuestions() {
      // Pool 1: โจทย์ 1 ขั้นตอน ระดับ ป.3 (2-4 หลัก)
      const oneStepTemplates = [
        () => {
          const price = rand(145, 380);
          const qty = rand(4, 9);
          const ans = price * qty;
          return {
            text: `บัตรเล่นเครื่องเล่นแบบเหมาทั้งวันราคาใบละ ${fmt(price)} บาท ถ้าครอบครัวหนึ่งซื้อบัตร ${qty} ใบ ต้องจ่ายเงินทั้งหมดกี่บาท?`,
            ans, unit: 'บาท',
            hint: `<strong>ประโยคสัญลักษณ์:</strong> ${fmt(price)} × ${qty} = ⬜<br>นำราคาต่อใบคูณด้วยจำนวนใบ`
          };
        },
        () => {
          const rows = rand(18, 35);
          const seats = rand(12, 24);
          const ans = rows * seats;
          return {
            text: `โรงละครสัตว์ในสวนสนุกจัดเก้าอี้ไว้ ${rows} แถว แถวละ ${seats} ตัว โรงละครสัตว์แห่งนี้มีเก้าอี้ทั้งหมดกี่ตัว?`,
            ans, unit: 'ตัว',
            hint: `<strong>ประโยคสัญลักษณ์:</strong> ${rows} × ${seats} = ⬜<br>เป็นการคูณเลข 2 หลักกับ 2 หลัก`
          };
        },
        () => {
          const rev = rand(1250, 3450);
          const days = rand(3, 7);
          const ans = rev * days;
          return {
            text: `ร้านขายของที่ระลึกในสวนสนุกมีรายได้เฉลี่ยวันละ ${fmt(rev)} บาท ในเวลา ${days} วัน ร้านค้าจะมีรายได้ทั้งหมดกี่บาท?`,
            ans, unit: 'บาท',
            hint: `<strong>ประโยคสัญลักษณ์:</strong> ${fmt(rev)} × ${days} = ⬜<br>คูณเลข 4 หลักด้วย ${days}`
          };
        },
        () => {
          const perBox = rand(24, 48);
          const boxes = rand(15, 28);
          const ans = perBox * boxes;
          return {
            text: `ฝ่ายจัดงานสั่งน้ำดื่มมาแจกนักท่องเที่ยว ${boxes} ลัง ลังละ ${perBox} ขวด มีน้ำดื่มทั้งหมดกี่ขวด?`,
            ans, unit: 'ขวด',
            hint: `<strong>ประโยคสัญลักษณ์:</strong> ${boxes} × ${perBox} = ⬜`
          };
        }
      ];

      // Pool 2: โจทย์ปัญหา 2 ขั้นตอน (ตัวชี้วัด ค 1.1 ป.3/9)
      const twoStepTemplates = [
        () => {
          const adultPrice = rand(150, 250);
          const adultQty = rand(2, 4);
          const childCost = rand(80, 140);
          const part1 = adultPrice * adultQty;
          const ans = part1 + childCost;
          return {
            text: `ตั๋วเข้าสวนสนุกผู้ใหญ่ใบละ ${fmt(adultPrice)} บาท ซื้อตั๋วผู้ใหญ่ ${adultQty} ใบ และซื้อตั๋วเด็กอีก 1 ใบ ราคา ${childCost} บาท ต้องจ่ายเงินทั้งหมดกี่บาท?`,
            ans, unit: 'บาท',
            hint: `<strong>โจทย์ 2 ขั้นตอน:</strong><br>ขั้นที่ 1 หาค่าตั๋วผู้ใหญ่: ${fmt(adultPrice)} × ${adultQty} = ${fmt(part1)} บาท<br>ขั้นที่ 2 รวมกับค่าตั๋วเด็ก: ${fmt(part1)} + ${childCost} = <strong>${fmt(ans)}</strong> บาท`
          };
        },
        () => {
          const budget = rand(1, 2) * 1000;
          const price = rand(125, 240);
          const qty = rand(3, 4);
          const spent = price * qty;
          const ans = budget - spent;
          return {
            text: `คุณแม่มีเงิน ${fmt(budget)} บาท ซื้อหมวกที่ระลึกให้ลูก ๆ ${qty} ใบ ใบละ ${fmt(price)} บาท คุณแม่จะเหลือเงินกี่บาท?`,
            ans, unit: 'บาท',
            hint: `<strong>โจทย์ 2 ขั้นตอน:</strong><br>ขั้นที่ 1 หาเงินที่จ่ายไป: ${fmt(price)} × ${qty} = ${fmt(spent)} บาท<br>ขั้นที่ 2 หาเงินทอน: ${fmt(budget)} − ${fmt(spent)} = <strong>${fmt(ans)}</strong> บาท`
          };
        },
        () => {
          const packs = rand(12, 24);
          const perPack = rand(15, 25);
          const given = rand(45, 95);
          const total = packs * perPack;
          const ans = total - given;
          return {
            text: `พี่ตัวตลกมีลูกโป่ง ${packs} ถุง ถุงละ ${perPack} ลูก นำไปแจกเด็ก ๆ ในงาน ${given} ลูก พี่ตัวตลกเหลือลูกโป่งกี่ลูก?`,
            ans, unit: 'ลูก',
            hint: `<strong>โจทย์ 2 ขั้นตอน:</strong><br>ขั้นที่ 1 หาลูกโป่งทั้งหมด: ${packs} × ${perPack} = ${fmt(total)} ลูก<br>ขั้นที่ 2 หักส่วนที่แจกไป: ${fmt(total)} − ${given} = <strong>${fmt(ans)}</strong> ลูก`
          };
        },
        () => {
          const p1 = rand(35, 65);
          const q1 = rand(4, 8);
          const p2 = rand(25, 45);
          const q2 = rand(3, 6);
          const c1 = p1 * q1;
          const c2 = p2 * q2;
          const ans = c1 + c2;
          return {
            text: `ร้านขนมขายป๊อปคอร์น ${q1} กล่อง ราคากล่องละ ${p1} บาท และขายสายไหม ${q2} ไม้ ราคาไม้ละ ${p2} บาท ร้านค้าได้เงินทั้งหมดกี่บาท?`,
            ans, unit: 'บาท',
            hint: `<strong>โจทย์ 2 ขั้นตอน:</strong><br>ขั้นที่ 1 ค่าป๊อปคอร์น: ${q1} × ${p1} = ${fmt(c1)} บาท<br>ขั้นที่ 2 ค่าสายไหม: ${q2} × ${p2} = ${fmt(c2)} บาท<br>ขั้นที่ 3 นำมารวมกัน: ${fmt(c1)} + ${fmt(c2)} = <strong>${fmt(ans)}</strong> บาท`
          };
        }
      ];

      const picked1 = shuffle(oneStepTemplates).slice(0, 4);
      const picked2 = shuffle(twoStepTemplates).slice(0, 4);
      const combined = [...picked1, ...picked2];

      return combined.map((fn, idx) => {
        const item = fn();
        return {
          label: idx < 4 ? '🎠 ด่านที่ 4 • โจทย์ปัญหาการคูณ 1 ขั้นตอน' : '🎠 ด่านที่ 4 • โจทย์ปัญหา 2 ขั้นตอน (สสวท.)',
          textHTML: item.text,
          isWord: true,
          answer: item.ans,
          unit: item.unit,
          choices: makeChoices(item.ans),
          hint: item.hint
        };
      });
    }

    // ---------- SCRATCHPAD CANVAS ----------
    const scratchCanvas = document.getElementById('scratch-canvas');
    const sCtx = scratchCanvas.getContext('2d');
    let drawing = false;

    function resizeScratchpad() {
      const rect = scratchCanvas.getBoundingClientRect();
      if (rect.width === 0) return;
      scratchCanvas.width = rect.width;
      scratchCanvas.height = rect.height;
      sCtx.lineWidth = 3;
      sCtx.lineCap = 'round';
      sCtx.strokeStyle = '#1e40af';
    }

    function getPos(e) {
      const rect = scratchCanvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return { x: clientX - rect.left, y: clientY - rect.top };
    }

    scratchCanvas.addEventListener('mousedown', (e) => {
      drawing = true;
      const pos = getPos(e);
      sCtx.beginPath();
      sCtx.moveTo(pos.x, pos.y);
    });
    scratchCanvas.addEventListener('mousemove', (e) => {
      if (!drawing) return;
      const pos = getPos(e);
      sCtx.lineTo(pos.x, pos.y);
      sCtx.stroke();
    });
    window.addEventListener('mouseup', () => { drawing = false; });

    scratchCanvas.addEventListener('touchstart', (e) => {
      e.preventDefault();
      drawing = true;
      const pos = getPos(e);
      sCtx.beginPath();
      sCtx.moveTo(pos.x, pos.y);
    }, { passive: false });
    scratchCanvas.addEventListener('touchmove', (e) => {
      e.preventDefault();
      if (!drawing) return;
      const pos = getPos(e);
      sCtx.lineTo(pos.x, pos.y);
      sCtx.stroke();
    }, { passive: false });
    window.addEventListener('touchend', () => { drawing = false; });

    function toggleScratchpad() {
      playSound('click');
      const box = document.getElementById('scratchpad-box');
      box.classList.toggle('show');
      if (box.classList.contains('show')) {
        setTimeout(resizeScratchpad, 20);
      }
    }

    function clearScratchpad() {
      playSound('click');
      sCtx.clearRect(0, 0, scratchCanvas.width, scratchCanvas.height);
    }

    // ---------- GAMEPLAY ----------
    function startGame(mode) {
      playSound('click');
      currentMode = mode;
      qIndex = 0;
      score = 0;
      streak = 0;
      earnedTickets = 0;
      isLocked = false;

      if (mode === 'ferris') {
        questions = generateFerrisQuestions();
        document.getElementById('stage-ride-icon').textContent = '🎡';
        document.getElementById('stage-rider').textContent = '🧒';
      } else if (mode === 'coaster') {
        questions = generateCoasterQuestions();
        document.getElementById('stage-ride-icon').textContent = '🎢';
        document.getElementById('stage-rider').textContent = '🚋';
      } else if (mode === 'balloon') {
        questions = generateBalloonQuestions();
        document.getElementById('stage-ride-icon').textContent = '🎯';
        document.getElementById('stage-rider').textContent = '🎈';
      } else {
        questions = generateCarouselQuestions();
        document.getElementById('stage-ride-icon').textContent = '🎠';
        document.getElementById('stage-rider').textContent = '🦄';
      }

      document.getElementById('scratchpad-box').classList.remove('show');
      showScreen('game-screen');
      renderQuestion();
    }

    function replayGame() {
      startGame(currentMode);
    }

    function renderQuestion() {
      isLocked = false;
      const q = questions[qIndex];
      const pct = (qIndex / TOTAL_QUESTIONS) * 100;

      document.getElementById('progress-fill').style.width = `${pct}%`;
      document.getElementById('progress-text').textContent = `ข้อ ${qIndex + 1} / ${TOTAL_QUESTIONS}`;
      document.getElementById('stage-rider').style.left = `${(qIndex / TOTAL_QUESTIONS) * 85}%`;
      document.getElementById('streak-badge').textContent = `🔥 ต่อเนื่อง: ${streak}`;

      document.getElementById('question-label').textContent = q.label;
      const qTextEl = document.getElementById('question-text');
      qTextEl.innerHTML = q.textHTML;
      qTextEl.className = q.isWord ? 'question-text word-problem' : 'question-text';

      const hintBox = document.getElementById('hint-box');
      hintBox.innerHTML = q.hint;
      hintBox.classList.remove('show');

      clearScratchpad();

      const fb = document.getElementById('feedback-banner');
      fb.className = 'feedback-banner';
      fb.textContent = '';

      const grid = document.getElementById('choices-grid');
      grid.innerHTML = '';
      q.choices.forEach(val => {
        const btn = document.createElement('button');
        btn.className = 'choice-btn';
        btn.dataset.val = val;
        btn.textContent = q.unit ? `${fmt(val)} ${q.unit}` : fmt(val);
        btn.onclick = () => checkAnswer(val, btn);
        grid.appendChild(btn);
      });
    }

    function toggleHint() {
      playSound('click');
      document.getElementById('hint-box').classList.toggle('show');
    }

    function checkAnswer(selected, btnEl) {
      if (isLocked) return;
      isLocked = true;

      const q = questions[qIndex];
      const allBtns = document.querySelectorAll('.choice-btn');
      allBtns.forEach(b => b.disabled = true);

      const fb = document.getElementById('feedback-banner');
      const mascot = document.getElementById('stage-ride-icon');

      if (selected === q.answer) {
        playSound('correct');
        btnEl.classList.add('correct');
        score++;
        streak++;
        const bonus = streak >= 3 ? 5 : 0;
        const gained = 15 + bonus; // ให้ตั๋วเพิ่มขึ้นตามความยาก สสวท.
        earnedTickets += gained;
        state.tickets += gained;
        saveState();

        mascot.style.transform = 'scale(1.25) rotate(12deg)';
        setTimeout(() => mascot.style.transform = '', 400);

        fb.className = 'feedback-banner ok';
        fb.textContent = bonus > 0
          ? `🎉 ถูกต้อง! เก่งมาก ได้ +${gained} 🎟️ (รวมโบนัสตอบถูกติดกัน!)`
          : `✨ ถูกต้อง! รับไป +${gained} 🎟️`;
      } else {
        playSound('wrong');
        btnEl.classList.add('wrong');
        streak = 0;

        allBtns.forEach(b => {
          if (Number(b.dataset.val) === q.answer) b.classList.add('correct');
        });

        fb.className = 'feedback-banner err';
        fb.textContent = `ยังไม่ถูกจ้า คำตอบที่ถูกคือ ${fmt(q.answer)}${q.unit ? ' ' + q.unit : ''} ลองดูวิธีคิดในตัวช่วยได้นะ!`;
      }

      document.getElementById('streak-badge').textContent = `🔥 ต่อเนื่อง: ${streak}`;

      setTimeout(() => {
        qIndex++;
        if (qIndex < TOTAL_QUESTIONS) {
          renderQuestion();
        } else {
          finishGame();
        }
      }, 1700);
    }

    function finishGame() {
      playSound('win');
      document.getElementById('progress-fill').style.width = '100%';
      showScreen('result-screen');

      let stars = '⭐';
      let title = 'พยายามได้ดีมาก!';
      let msg = 'ลองใช้กระดาษทดเลขและฝึกทำบ่อย ๆ จะเก่งขึ้นแน่นอน!';
      let emoji = '🎈';

      if (score === TOTAL_QUESTIONS) {
        stars = '⭐⭐⭐';
        title = 'สุดยอดอัจฉริยะ สสวท. ป.3!';
        msg = 'ตอบถูกครบทุกข้อเลย เก่งเรื่องการคูณขั้นเทพ!';
        emoji = '🏆';
        launchConfetti();
      } else if (score >= 6) {
        stars = '⭐⭐⭐';
        title = 'เก่งมากเลย!';
        msg = 'หนูเข้าใจการคูณระดับ ป.3 เป็นอย่างดีเยี่ยม!';
        emoji = '🎉';
        launchConfetti();
      } else if (score >= 4) {
        stars = '⭐⭐';
        title = 'ทำได้ดีเลยจ้า!';
        msg = 'อีกนิดเดียวก็จะเต็มแล้ว ลองเล่นอีกครั้งนะ!';
        emoji = '🌟';
      }

      document.getElementById('result-emoji').textContent = emoji;
      document.getElementById('result-title').textContent = title;
      document.getElementById('result-stars').textContent = stars;
      document.getElementById('result-message').textContent = msg;
      document.getElementById('res-correct').textContent = `${score} / ${TOTAL_QUESTIONS}`;
      document.getElementById('res-tickets').textContent = `+${fmt(earnedTickets)} 🎟️`;
    }

    // ---------- PRIZE SHOP ----------
    function openShopModal() {
      playSound('click');
      renderShop();
      document.getElementById('shop-modal').classList.add('open');
    }

    function renderShop() {
      document.getElementById('shop-tickets').textContent = fmt(state.tickets);
      const grid = document.getElementById('shop-grid');
      grid.innerHTML = '';

      PRIZES.forEach(p => {
        const owned = state.ownedPrizes.includes(p.id);
        const card = document.createElement('div');
        card.className = `prize-item ${owned ? 'owned' : ''}`;
        card.innerHTML = `
          <div class="prize-icon">${p.icon}</div>
          <div class="prize-name">${p.name}</div>
          ${owned
            ? `<span class="owned-tag">✔ มีแล้ว</span>`
            : `<button class="buy-btn" ${state.tickets < p.price ? 'disabled' : ''} onclick="buyPrize('${p.id}')">แลก ${p.price} 🎟️</button>`
          }
        `;
        grid.appendChild(card);
      });
    }

    function buyPrize(id) {
      const prize = PRIZES.find(p => p.id === id);
      if (!prize || state.ownedPrizes.includes(id) || state.tickets < prize.price) return;

      playSound('win');
      state.tickets -= prize.price;
      state.ownedPrizes.push(id);
      saveState();
      renderShop();
      launchConfetti();
    }

    // ---------- MULTIPLICATION CHART ----------
    let activeTable = 2;
    function openChartModal() {
      playSound('click');
      renderChartTabs();
      renderChartRows(activeTable);
      document.getElementById('chart-modal').classList.add('open');
    }

    function renderChartTabs() {
      const tabs = document.getElementById('table-tabs');
      tabs.innerHTML = '';
      for (let n = 2; n <= 12; n++) {
        const btn = document.createElement('button');
        btn.className = `tab-num ${n === activeTable ? 'active' : ''}`;
        btn.textContent = `แม่ ${n}`;
        btn.onclick = () => {
          playSound('click');
          activeTable = n;
          renderChartTabs();
          renderChartRows(n);
        };
        tabs.appendChild(btn);
      }
    }

    function renderChartRows(n) {
      const list = document.getElementById('mult-list');
      list.innerHTML = '';
      for (let i = 1; i <= 12; i++) {
        const row = document.createElement('div');
        row.className = 'mult-row';
        row.textContent = `${n} × ${i} = ${n * i}`;
        list.appendChild(row);
      }
    }

    function closeModals() {
      playSound('click');
      document.querySelectorAll('.modal-overlay').forEach(m => m.classList.remove('open'));
    }

    document.querySelectorAll('.modal-overlay').forEach(overlay => {
      overlay.addEventListener('click', (e) => {
        if (e.target === overlay) closeModals();
      });
    });

    // ---------- CONFETTI EFFECT ----------
    function launchConfetti() {
      const canvas = document.getElementById('confetti-canvas');
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const colors = ['#ef4444', '#facc15', '#3b82f6', '#ec4899', '#22c55e', '#8b5cf6'];
      const pieces = Array.from({ length: 85 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * -canvas.height,
        w: rand(8, 14),
        h: rand(6, 12),
        color: colors[rand(0, colors.length - 1)],
        vy: rand(3, 7),
        vx: rand(-2, 2),
        rot: Math.random() * 360
      }));

      let frames = 0;
      function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pieces.forEach(p => {
          p.y += p.vy;
          p.x += p.vx;
          p.rot += 4;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot * Math.PI / 180);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
        });
        frames++;
        if (frames < 140) requestAnimationFrame(draw);
        else ctx.clearRect(0, 0, canvas.width, canvas.height);
      }
      draw();
    }

    // Init
    loadState();
  </script>
</body>
</html>
