<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>สวนสนุกคูณหรรษา - เกมคณิตศาสตร์ ป.3</title>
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
      max-width: 1024px;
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
      font-size: 1.3rem;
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
      max-width: 1000px;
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
      font-size: 1.8rem;
      color: #b91c1c;
      margin-bottom: 6px;
    }

    .welcome-inner p {
      font-size: 1.05rem;
      color: #475569;
    }

    /* Creator Credit Badge */
    .creator-badge {
      display: inline-block;
      margin-top: 14px;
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

    /* Park Map Grid (Attractions) */
    .attractions-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 20px;
      margin-bottom: 24px;
    }

    .ride-card {
      background: white;
      border-radius: 26px;
      padding: 22px 18px;
      text-align: center;
      border: 5px solid;
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
      position: relative;
      overflow: hidden;
    }

    .ride-card:hover {
      transform: translateY(-6px);
    }

    .ride-card.ferris { border-color: var(--carnival-pink); background: linear-gradient(180deg, #fdf2f8 0%, #ffffff 60%); }
    .ride-card.coaster { border-color: var(--carnival-blue); background: linear-gradient(180deg, #eff6ff 0%, #ffffff 60%); }
    .ride-card.carousel { border-color: var(--carnival-purple); background: linear-gradient(180deg, #f5f3ff 0%, #ffffff 60%); }

    .ride-emoji {
      font-size: 4.2rem;
      display: inline-block;
      margin-bottom: 10px;
      transition: transform 0.4s;
    }

    .ride-card.ferris:hover .ride-emoji { transform: rotate(45deg) scale(1.1); }
    .ride-card.coaster:hover .ride-emoji { transform: translateX(8px) scale(1.1); }
    .ride-card.carousel:hover .ride-emoji { transform: translateY(-6px) scale(1.1); }

    .ride-badge {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      color: white;
      margin-bottom: 8px;
    }
    .ferris .ride-badge { background: var(--carnival-pink); }
    .coaster .ride-badge { background: var(--carnival-blue); }
    .carousel .ride-badge { background: var(--carnival-purple); }

    .ride-card h3 {
      font-size: 1.35rem;
      margin-bottom: 8px;
    }

    .ride-card p {
      font-size: 0.95rem;
      color: #64748b;
      margin-bottom: 16px;
      line-height: 1.45;
    }

    .play-btn {
      display: inline-block;
      padding: 10px 26px;
      border-radius: 999px;
      font-weight: 700;
      color: white;
      font-size: 1.05rem;
      box-shadow: 0 4px 0 rgba(0,0,0,0.2);
    }
    .ferris .play-btn { background: var(--carnival-pink); }
    .coaster .play-btn { background: var(--carnival-blue); }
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
      font-size: 1.1rem;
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
      max-width: 760px;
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
      padding: 24px 18px;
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
      font-size: 2.5rem;
      font-weight: 700;
      color: #1e293b;
      line-height: 1.3;
    }

    .question-text.word-problem {
      font-size: 1.35rem;
      line-height: 1.6;
      text-align: left;
      background: white;
      padding: 16px;
      border-radius: 14px;
      border: 2px solid #fed7aa;
    }

    .hint-toggle-btn {
      margin-top: 12px;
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

    .hint-box {
      display: none;
      margin-top: 12px;
      background: #ecfdf5;
      border: 2px dashed #34d399;
      border-radius: 14px;
      padding: 12px;
      font-size: 1rem;
      color: #065f46;
      text-align: center;
    }
    .hint-box.show {
      display: block;
      animation: popIn 0.25s ease;
    }

    /* Visual Dots inside hint */
    .dot-groups {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-top: 8px;
    }
    .dot-group {
      background: white;
      border: 2px solid #6ee7b7;
      border-radius: 10px;
      padding: 4px 8px;
      font-size: 0.9rem;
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
      font-size: 1.7rem;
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
      font-size: 1.15rem;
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

    /* PRIZE SHOP & MULTIPLICATION CHART MODALS */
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

    /* Confetti canvas */
    #confetti-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 100;
    }

    @media (max-width: 600px) {
      .brand h1 { font-size: 1.05rem; }
      .question-text { font-size: 2rem; }
      .choice-btn { font-size: 1.4rem; padding: 14px 8px; }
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
      <h1>สวนสนุกคูณหรรษา ป.3</h1>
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
          <h2>🎡 ยินดีต้อนรับสู่สวนสนุกแห่งการคูณ! 🎢</h2>
          <p>เลือกเครื่องเล่นที่อยากสนุก ตอบคำถามการคูณให้ถูกต้องเพื่อสะสม <strong>ตั๋วทอง 🎟️</strong> ไปแลกของรางวัลกันเลย!</p>
          <div class="creator-badge">
            <div class="creator-name">👩‍🏫 จัดทำโดย นางวิรัลพัชษ์ สว่างเดือน</div>
            <div class="creator-role">ครูผู้สอน วิชาคณิตศาสตร์ สาย MEP</div>
          </div>
        </div>
      </div>

      <div class="attractions-grid">
        <!-- Ride 1 -->
        <div class="ride-card ferris" onclick="startGame('ferris')">
          <div class="ride-emoji">🎡</div>
          <div><span class="ride-badge">ด่านที่ 1 • พื้นฐาน</span></div>
          <h3>ชิงช้าสวรรค์สูตรคูณ</h3>
          <p>ฝึกท่องและหาผลคูณแม่ 2 ถึง แม่ 9<br>(1 หลัก × 1 หลัก) หมุนเพลินจำแม่น!</p>
          <span class="play-btn">ขึ้นชิงช้าสวรรค์!</span>
        </div>

        <!-- Ride 2 -->
        <div class="ride-card coaster" onclick="startGame('coaster')">
          <div class="ride-emoji">🎢</div>
          <div><span class="ride-badge">ด่านที่ 2 • ท้าทาย</span></div>
          <h3>รถไฟเหาะเลขสองหลัก</h3>
          <p>ตะลุยการคูณเลข 2 หลัก กับ 1 หลัก<br>และการคูณด้วย 10, 20, ..., 90</p>
          <span class="play-btn">ซิ่งรถไฟเหาะ!</span>
        </div>

        <!-- Ride 3 -->
        <div class="ride-card carousel" onclick="startGame('carousel')">
          <div class="ride-emoji">🎠</div>
          <div><span class="ride-badge">ด่านที่ 3 • นักคิด</span></div>
          <h3>ม้าหมุนโจทย์หรรษา</h3>
          <p>แก้โจทย์ปัญหาการคูณในสวนสนุก<br>ทั้งเรื่องตั๋ว ขนม และที่นั่งเครื่องเล่น</p>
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
          <div class="question-label" id="question-label">ชิงช้าสวรรค์สูตรคูณ</div>
          <div class="question-text" id="question-text">6 × 7 = ?</div>

          <button class="hint-toggle-btn" onclick="toggleHint()">🔍 ขอตัวช่วยคิดเลข</button>
          <div class="hint-box" id="hint-box"></div>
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
            <div class="num" id="res-tickets">+80 🎟️</div>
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
    const STORAGE_KEY = 'math_park_p3_save';
    let state = {
      tickets: 0,
      ownedPrizes: [],
      soundOn: true
    };

    const PRIZES = [
      { id: 'cotton', name: 'สายไหมสีรุ้ง', icon: '🍭', price: 40 },
      { id: 'popcorn', name: 'ป๊อปคอร์นเนยหอม', icon: '🍿', price: 60 },
      { id: 'balloon', name: 'ลูกโป่งสวรรค์', icon: '🎈', price: 80 },
      { id: 'bear', name: 'ตุ๊กตาหมีนักคูณ', icon: '🧸', price: 120 },
      { id: 'dino', name: 'ไดโนเสาร์ตัวจิ๋ว', icon: '🦖', price: 160 },
      { id: 'crown', name: 'มงกุฎเจ้าแห่งการคูณ', icon: '👑', price: 220 }
    ];

    let currentMode = 'ferris';
    let questions = [];
    let qIndex = 0;
    let score = 0;
    let streak = 0;
    let earnedTickets = 0;
    let isLocked = false;
    const TOTAL_QUESTIONS = 8;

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
      document.getElementById('ticket-count').textContent = state.tickets;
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

    // ---------- QUESTION GENERATORS (GRADE 3 THAI CURRICULUM) ----------
    function rand(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    function shuffle(arr) {
      return [...arr].sort(() => Math.random() - 0.5);
    }

    function makeChoices(correctAns, type) {
      const set = new Set([correctAns]);
      let guard = 0;
      while (set.size < 4 && guard < 50) {
        guard++;
        let fake;
        const r = Math.random();
        if (type === 'basic') {
          const offset = rand(-6, 6);
          fake = correctAns + (offset === 0 ? 2 : offset);
        } else {
          if (r < 0.35) fake = correctAns + rand(-2, 2) * 10;
          else if (r < 0.7) fake = correctAns + rand(-5, 5);
          else fake = correctAns + rand(1, 3) * 10 + rand(-3, 3);
        }
        if (fake > 0 && fake !== correctAns) {
          set.add(fake);
        }
      }
      while (set.size < 4) {
        set.add(correctAns + set.size * 3);
      }
      return shuffle(Array.from(set));
    }

    function generateFerrisQuestions() {
      const qs = [];
      const used = new Set();
      while (qs.length < TOTAL_QUESTIONS) {
        const a = rand(2, 9);
        const b = rand(2, 9);
        const key = `${a}x${b}`;
        if (used.has(key)) continue;
        used.add(key);
        const ans = a * b;

        let groupsHTML = '<div class="dot-groups">';
        for (let i = 0; i < a; i++) {
          groupsHTML += `<div class="dot-group">${'🟡'.repeat(b)}</div>`;
        }
        groupsHTML += '</div>';

        const addSeq = Array(a).fill(b).join(' + ');
        qs.push({
          label: '🎡 ชิงช้าสวรรค์สูตรคูณ (แม่ 2-9)',
          text: `${a} × ${b} = ?`,
          isWord: false,
          answer: ans,
          choices: makeChoices(ans, 'basic'),
          hint: `<strong>${a} × ${b}</strong> หมายถึง <strong>${a} กลุ่มของ ${b}</strong><br>หรือนำมาบวกกัน: ${addSeq}${groupsHTML}`
        });
      }
      return qs;
    }

    function generateCoasterQuestions() {
      const qs = [];
      for (let i = 0; i < TOTAL_QUESTIONS; i++) {
        let a, b, hint;
        if (i < 3) {
          const tens = rand(2, 9) * 10;
          const single = rand(2, 9);
          if (Math.random() < 0.5) { a = tens; b = single; }
          else { a = single; b = tens; }
          const small = (tens / 10) * single;
          hint = `เคล็ดลับการคูณด้วยพหุคูณของ 10:<br>นำ <strong>${tens / 10} × ${single} = ${small}</strong> แล้วเติม 0 ต่อท้าย 1 ตัว ได้ <strong>${small}0</strong>`;
        } else {
          a = rand(12, 49);
          b = rand(2, 9);
          const tensPart = Math.floor(a / 10) * 10;
          const onesPart = a % 10;
          hint = `แยกคิดทีละหลัก:<br>หลักสิบ: <strong>${tensPart} × ${b} = ${tensPart * b}</strong><br>หลักหน่วย: <strong>${onesPart} × ${b} = ${onesPart * b}</strong><br>แล้วนำคำตอบทั้งสองมารวมกัน!`;
        }
        const ans = a * b;
        qs.push({
          label: '🎢 รถไฟเหาะเลขสองหลัก',
          text: `${a} × ${b} = ?`,
          isWord: false,
          answer: ans,
          choices: makeChoices(ans, 'twoDigit'),
          hint
        });
      }
      return qs;
    }

    function generateCarouselQuestions() {
      const templates = [
        () => {
          const cars = rand(4, 9);
          const seats = rand(3, 6);
          return {
            text: `รถไฟจิ๋วในสวนสนุกมี ${cars} โบกี้ แต่ละโบกี้นั่งได้ ${seats} คน รถไฟจิ๋วขบวนนี้รับผู้โดยสารได้ทั้งหมดกี่คน?`,
            a: cars, b: seats, unit: 'คน'
          };
        },
        () => {
          const kids = rand(3, 8);
          const price = rand(12, 25);
          return {
            text: `ตั๋วเข้าบ้านผีสิงราคาใบละ ${price} บาท ถ้าเพื่อน ๆ ${kids} คนซื้อตั๋วคนละ 1 ใบ ต้องจ่ายเงินทั้งหมดกี่บาท?`,
            a: kids, b: price, unit: 'บาท'
          };
        },
        () => {
          const boxes = rand(3, 7);
          const items = rand(6, 12);
          return {
            text: `ร้านขนมขายป๊อปคอร์นได้ ${boxes} ถาด ถาดละ ${items} กล่อง ร้านค้าขายป๊อปคอร์นได้ทั้งหมดกี่กล่อง?`,
            a: boxes, b: items, unit: 'กล่อง'
          };
        },
        () => {
          const rounds = rand(4, 9);
          const horses = rand(6, 9);
          return {
            text: `ม้าหมุน 1 รอบ มีเด็กขึ้นขี่ ${horses} คน ถ้าม้าหมุนหมุนทั้งหมด ${rounds} รอบ โดยมีคนเต็มทุกรอบ จะมีเด็กได้ขี่ม้าหมุนทั้งหมดกี่คน?`,
            a: rounds, b: horses, unit: 'คน'
          };
        },
        () => {
          const bags = rand(5, 9);
          const balloons = rand(10, 15);
          return {
            text: `พี่ตัวตลกแจกลูกโป่งให้น้อง ๆ ${bags} กลุ่ม กลุ่มละ ${balloons} ลูก พี่ตัวตลกแจกลูกโป่งไปทั้งหมดกี่ลูก?`,
            a: bags, b: balloons, unit: 'ลูก'
          };
        },
        () => {
          const trays = rand(3, 6);
          const icecreams = rand(12, 20);
          return {
            text: `ตู้ไอศกรีมมี ${trays} ชั้น แต่ละชั้นวางไอศกรีมไว้ ${icecreams} แท่ง ในตู้มีไอศกรีมทั้งหมดกี่แท่ง?`,
            a: trays, b: icecreams, unit: 'แท่ง'
          };
        },
        () => {
          const rows = rand(4, 8);
          const ducks = rand(5, 9);
          return {
            text: `ซุ้มตักเป็ดจัดเป็ดยางเป็นแถว ${rows} แถว แถวละ ${ducks} ตัว มีเป็ดยางทั้งหมดกี่ตัว?`,
            a: rows, b: ducks, unit: 'ตัว'
          };
        },
        () => {
          const packs = rand(4, 9);
          const stickers = rand(11, 18);
          return {
            text: `แก้วตาซื้อสติกเกอร์สวนสนุก ${packs} ซอง ซองละ ${stickers} ดวง แก้วตาได้สติกเกอร์ทั้งหมดกี่ดวง?`,
            a: packs, b: stickers, unit: 'ดวง'
          };
        }
      ];

      const picked = shuffle(templates).slice(0, TOTAL_QUESTIONS);
      return picked.map(fn => {
        const item = fn();
        const ans = item.a * item.b;
        return {
          label: '🎠 ม้าหมุนโจทย์หรรษา',
          text: item.text,
          isWord: true,
          answer: ans,
          unit: item.unit,
          choices: makeChoices(ans, ans > 80 ? 'twoDigit' : 'basic'),
          hint: `โจทย์ถามหาจำนวนทั้งหมด ให้ใช้ <strong>การคูณ</strong>:<br>เขียนเป็นประโยคสัญลักษณ์ได้ว่า <strong>${item.a} × ${item.b} = ?</strong>`
        };
      });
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
      } else {
        questions = generateCarouselQuestions();
        document.getElementById('stage-ride-icon').textContent = '🎠';
        document.getElementById('stage-rider').textContent = '🦄';
      }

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
      qTextEl.textContent = q.text;
      qTextEl.className = q.isWord ? 'question-text word-problem' : 'question-text';

      const hintBox = document.getElementById('hint-box');
      hintBox.innerHTML = q.hint;
      hintBox.classList.remove('show');

      const fb = document.getElementById('feedback-banner');
      fb.className = 'feedback-banner';
      fb.textContent = '';

      const grid = document.getElementById('choices-grid');
      grid.innerHTML = '';
      q.choices.forEach(val => {
        const btn = document.createElement('button');
        btn.className = 'choice-btn';
        btn.textContent = q.unit ? `${val} ${q.unit}` : val;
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
        const gained = 10 + bonus;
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
          const numVal = parseInt(b.textContent, 10);
          if (numVal === q.answer) b.classList.add('correct');
        });

        fb.className = 'feedback-banner err';
        fb.textContent = `ยังไม่ถูกจ้า คำตอบที่ถูกคือ ${q.answer}${q.unit ? ' ' + q.unit : ''} สู้ ๆ ข้อต่อไปนะ!`;
      }

      document.getElementById('streak-badge').textContent = `🔥 ต่อเนื่อง: ${streak}`;

      setTimeout(() => {
        qIndex++;
        if (qIndex < TOTAL_QUESTIONS) {
          renderQuestion();
        } else {
          finishGame();
        }
      }, 1500);
    }

    function finishGame() {
      playSound('win');
      document.getElementById('progress-fill').style.width = '100%';
      showScreen('result-screen');

      let stars = '⭐';
      let title = 'พยายามได้ดีมาก!';
      let msg = 'ลองฝึกบ่อย ๆ แล้วกลับมาเล่นใหม่นะคนเก่ง';
      let emoji = '🎈';

      if (score === TOTAL_QUESTIONS) {
        stars = '⭐⭐⭐';
        title = 'สุดยอดแชมป์สวนสนุก!';
        msg = 'ตอบถูกครบทุกข้อเลย เก่งเรื่องการคูณสุด ๆ!';
        emoji = '🏆';
        launchConfetti();
      } else if (score >= 6) {
        stars = '⭐⭐⭐';
        title = 'เก่งมากเลย!';
        msg = 'หนูเข้าใจเรื่องการคูณเป็นอย่างดีเยี่ยม!';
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
      document.getElementById('res-tickets').textContent = `+${earnedTickets} 🎟️`;
    }

    // ---------- PRIZE SHOP ----------
    function openShopModal() {
      playSound('click');
      renderShop();
      document.getElementById('shop-modal').classList.add('open');
    }

    function renderShop() {
      document.getElementById('shop-tickets').textContent = state.tickets;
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
