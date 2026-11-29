<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>ミニゲーム広場</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; -webkit-user-select: none; -webkit-tap-highlight-color: transparent; }
    html, body {
      width: 100%;
      height: 100%;
      overflow-x: hidden;
    }
    body {
      font-family: "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
      min-height: 100vh;
      min-height: 100dvh;
      color: #fff;
      display: flex; flex-direction: column; align-items: center;
      padding: 6px;
      padding-top: max(6px, env(safe-area-inset-top));
      padding-bottom: max(8px, env(safe-area-inset-bottom));
      padding-left: max(6px, env(safe-area-inset-left));
      padding-right: max(6px, env(safe-area-inset-right));
    }
    body.shake { animation: shake 0.4s ease; }
    @keyframes shake {
      0%,100%{transform:translateX(0)} 20%{transform:translateX(-8px)} 40%{transform:translateX(8px)}
      60%{transform:translateX(-6px)} 80%{transform:translateX(6px)}
    }
    h1 {
      font-size: clamp(1.05rem, 4.5vw, 1.5rem) !important;
      margin: 4px 0 6px;
      text-shadow: 0 0 10px #e94560;
      letter-spacing: 1px;
      text-align: center;
    }
    .coin-bar {
      background: rgba(255,215,0,0.15); border: 1px solid #ffd700;
      padding: 5px 12px; border-radius: 20px; margin-bottom: 6px;
      font-size: clamp(0.9rem, 3.8vw, 1.05rem);
      width: min(100%, 400px);
      text-align: center;
    }
    .coin-bar strong { color: #ffd700; }
    .title-bar {
      background: rgba(233,69,96,0.2); border: 1px solid #e94560;
      padding: 4px 12px; border-radius: 20px; margin-bottom: 8px;
      font-size: clamp(0.8rem, 3.5vw, 0.95rem);
      width: min(100%, 400px);
      text-align: center;
    }
    .title-bar strong { color: #ff9f43; }
    .screen {
      width: 100%;
      max-width: min(420px, 100%);
      display: none;
    }
    .screen.active { display: block; }
    canvas {
      display: block;
      margin: 0 auto;
      width: 100% !important;
      max-width: 100%;
      height: auto !important;
      border-radius: 12px;
      touch-action: none;
    }
    .btn {
      background: linear-gradient(135deg, #e94560, #c23a51); color: #fff; border: none;
      padding: clamp(8px, 2.2vw, 12px) clamp(14px, 4vw, 22px);
      font-size: clamp(0.85rem, 3.5vw, 1rem);
      border-radius: 30px; cursor: pointer;
      font-weight: bold; box-shadow: 0 4px 12px rgba(233,69,96,0.4); transition: .2s;
      margin: 4px;
    }
    .btn:hover { transform: translateY(-2px); }
    .btn:disabled { background: #555; box-shadow: none; cursor: not-allowed; transform: none; }
    .btn.secondary { background: linear-gradient(135deg, #3a3a5a, #2a2a4a); box-shadow: none; }
    .btn.gold { background: linear-gradient(135deg, #f1c40f, #e67e22); color: #222; }

    .hub-list { display: flex; flex-direction: column; gap: 8px; margin-top: 8px; }
    .game-card {
      background: rgba(255,255,255,0.08); border-radius: 12px; padding: 10px 12px;
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
    }
    .game-card .info { flex: 1; min-width: 0; }
    .game-card .title { font-size: clamp(0.95rem, 4vw, 1.1rem); font-weight: bold; }
    .game-card .desc { font-size: clamp(0.7rem, 3vw, 0.8rem); opacity: 0.75; margin-top: 2px; }
    .game-card.locked { opacity: 0.55; }

    .info-bar {
      display: flex; gap: 6px; flex-wrap: wrap; justify-content: center; margin-bottom: 8px;
      font-size: clamp(0.75rem, 3.2vw, 0.95rem);
    }
    .info-bar span { background: rgba(255,255,255,0.1); padding: 4px 9px; border-radius: 16px; }
    #msg { height: 24px; text-align: center; font-weight: bold; margin: 6px 0; color: #ffd700; font-size: clamp(0.85rem, 3.5vw, 1rem); }

    .grid {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px;
      width: min(72vw, 260px); margin: 0 auto 6px;
    }
    .hole {
      aspect-ratio: 1; background: #2a2a4a; border-radius: 50%; position: relative;
      overflow: hidden; border: 2px solid #3a3a5a; box-shadow: inset 0 4px 8px rgba(0,0,0,0.4);
      cursor: pointer;
    }
    .mole {
      position: absolute; bottom: -100%; left: 50%; transform: translateX(-50%);
      font-size: clamp(1.1rem, 6.5vw, 1.8rem); transition: bottom 0.15s ease-out;
    }
    .mole.up { bottom: 8%; }
    .mole.hit { animation: hit 0.3s ease; }
    .mole.bomb-hit { animation: bombHit 0.4s ease; }
    .mole.time-hit { animation: timeHit 0.4s ease; }
    @keyframes hit {
      0%{transform:translateX(-50%) scale(1)} 50%{transform:translateX(-50%) scale(1.3) rotate(15deg)}
      100%{transform:translateX(-50%) scale(0.8); opacity:0}
    }
    @keyframes bombHit {
      0%{transform:translateX(-50%) scale(1)} 30%{transform:translateX(-50%) scale(1.4)}
      100%{transform:translateX(-50%) scale(0.5) rotate(180deg); opacity:0}
    }
    @keyframes timeHit {
      0%{transform:translateX(-50%) scale(1)} 50%{transform:translateX(-50%) scale(1.4)}
      100%{transform:translateX(-50%) scale(0.7); opacity:0}
    }
    .combo-display {
      font-size: 1.3rem; height: 28px; color: #ff9f43; font-weight: bold;
      text-align: center; opacity: 0; transition: .2s;
    }
    .combo-display.show { opacity: 1; transform: scale(1.1); }
    .floating-text {
      position: absolute; font-size: 1.2rem; font-weight: bold; pointer-events: none;
      animation: floatUp 0.8s ease-out forwards; z-index: 5;
    }
    @keyframes floatUp {
      0%{opacity:1; transform:translateY(0)} 100%{opacity:0; transform:translateY(-45px)}
    }

    .janken-area { text-align: center; margin: 16px 0; }
    .janken-hands { display: flex; justify-content: center; gap: 16px; margin: 20px 0; }
    .hand-btn {
      font-size: 3rem; background: rgba(255,255,255,0.1); border: 3px solid #555;
      border-radius: 50%; width: 80px; height: 80px; cursor: pointer; transition: .15s;
    }
    .hand-btn:hover { border-color: #e94560; transform: scale(1.08); }
    .result-big { font-size: 1.8rem; margin: 12px 0; min-height: 40px; }

    .guess-area { text-align: center; margin: 20px 0; }
    .guess-input {
      font-size: 1.4rem; padding: 10px; width: 120px; text-align: center;
      border-radius: 12px; border: none; margin: 10px;
    }
    .hint { font-size: 1.1rem; margin: 12px 0; min-height: 30px; }

    .memory-grid {
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px;
      width: min(90vw, 340px); margin: 0 auto 12px;
    }
    .card {
      aspect-ratio: 1; background: #3a3a5a; border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.8rem; cursor: pointer; transition: .2s;
    }
    .card.flipped, .card.matched { background: #2a4a3a; }
    .card.matched { opacity: 0.6; pointer-events: none; }

    .reaction-box {
      width: min(90vw, 300px); height: 200px; margin: 20px auto;
      border-radius: 16px; display: flex; align-items: center; justify-content: center;
      font-size: 1.3rem; font-weight: bold; cursor: pointer; transition: background .1s;
      text-align: center; padding: 10px;
    }
    .reaction-box.wait { background: #e94560; }
    .reaction-box.ready { background: #00b894; }
    .reaction-box.result { background: #3a3a5a; }

    .overlay {
      position: fixed; inset: 0; background: rgba(10,15,30,0.92);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      z-index: 20; text-align: center; padding: 14px;
    }
    .overlay h2 { font-size: clamp(1.2rem, 5vw, 1.6rem); color: #e94560; margin-bottom: 8px; }
    .overlay p { margin-bottom: 12px; line-height: 1.45; font-size: clamp(0.85rem, 3.5vw, 1rem); }
    .hidden { display: none !important; }
    .diff-btns { display: flex; gap: 6px; margin-bottom: 12px; justify-content: center; flex-wrap: wrap; }
    .diff-btns button {
      padding: 7px 14px; font-size: 0.85rem; background: #3a3a5a; border: none;
      color: #fff; border-radius: 20px; cursor: pointer;
    }
    .diff-btns button.active { background: linear-gradient(135deg, #e94560, #c23a51); }
    /* スマホで全体を画面内に収める */
    @media (max-height: 750px) {
      body { padding: 4px; }
      h1 { margin: 2px 0 4px !important; }
      .coin-bar, .title-bar { margin-bottom: 4px; padding-top: 3px; padding-bottom: 3px; }
      .info-bar { margin-bottom: 4px; }
      #msg { height: 20px; margin: 4px 0; }
    }
  </style>
</head>
<body>
  <div class="coin-bar">💰 コイン: <strong id="coinDisplay">0</strong></div>
  <div class="title-bar">称号: <strong id="titleDisplay">初心者</strong></div>
  <h1 id="mainTitle">🎮 ミニゲーム広場</h1>

  <div class="screen active" id="hubScreen">
    <div class="hub-list" id="hubList"></div>
    <div style="text-align:center; margin-top:16px;">
      <button class="btn secondary" onclick="showShop()">🛒 ショップ</button>
      <button class="btn secondary" onclick="showTitles()">🏆 称号</button>
      <button class="btn" style="background:linear-gradient(135deg,#6c5ce7,#a29bfe);" onclick="showOnlineLobby()">🌐 オンライン対戦</button>
    </div>
    <p style="text-align:center; font-size:0.8rem; opacity:0.6; margin-top:14px;">
      ※コイン・称号・解放状況は自動保存されます
    </p>
  </div>

  <!-- オンラインロビー -->
  <div class="screen" id="onlineLobbyScreen">
    <h2 style="text-align:center; margin-bottom:12px;">🌐 オンライン対戦</h2>
    <p style="text-align:center; font-size:0.9rem; opacity:0.85; margin-bottom:16px; line-height:1.5;">
      部屋を作ってコードを友達に伝えるか、<br>コードを入力して参加しよう
    </p>
    <div style="text-align:center; margin-bottom:16px;">
      <div style="margin-bottom:10px; font-size:0.95rem;">対戦するゲーム</div>
      <div style="display:flex; gap:8px; justify-content:center; flex-wrap:wrap; max-width:360px; margin:0 auto;">
        <button class="btn secondary online-game-btn active" data-ogame="janken" onclick="selectOnlineGame('janken')" style="font-size:0.85rem;padding:8px 12px;">✊ じゃんけん</button>
        <button class="btn secondary online-game-btn" data-ogame="airhockey" onclick="selectOnlineGame('airhockey')" style="font-size:0.85rem;padding:8px 12px;">🏒 ホッケー</button>
        <button class="btn secondary online-game-btn" data-ogame="dice" onclick="selectOnlineGame('dice')" style="font-size:0.85rem;padding:8px 12px;">🎲 サイコロ</button>
        <button class="btn secondary online-game-btn" data-ogame="clicker" onclick="selectOnlineGame('clicker')" style="font-size:0.85rem;padding:8px 12px;">👆 連打</button>
        <button class="btn secondary online-game-btn" data-ogame="reaction" onclick="selectOnlineGame('reaction')" style="font-size:0.85rem;padding:8px 12px;">⚡ 反応</button>
        <button class="btn secondary online-game-btn" data-ogame="timing" onclick="selectOnlineGame('timing')" style="font-size:0.85rem;padding:8px 12px;">🎯 タイミング</button>
        <button class="btn secondary online-game-btn" data-ogame="mole" onclick="selectOnlineGame('mole')" style="font-size:0.85rem;padding:8px 12px;">🐹 モグラ</button>
        <button class="btn secondary online-game-btn" data-ogame="rhythm" onclick="selectOnlineGame('rhythm')" style="font-size:0.85rem;padding:8px 12px;">🎵 リズム</button>
        <button class="btn secondary online-game-btn" data-ogame="highlow" onclick="selectOnlineGame('highlow')" style="font-size:0.85rem;padding:8px 12px;">🃏 ハイロー</button>
      </div>
    </div>
    <div style="text-align:center; margin:16px 0;">
      <button class="btn" onclick="createOnlineRoom()">部屋を作る</button>
    </div>
    <div id="onlineRoomInfo" style="text-align:center; margin:12px 0; min-height:60px; display:none;">
      <div style="font-size:0.9rem; opacity:0.8;">部屋コード</div>
      <div id="onlineRoomCode" style="font-size:2rem; font-weight:bold; letter-spacing:4px; color:#ffd700; margin:8px 0;"></div>
      <div id="onlineStatus" style="font-size:0.9rem; color:#00ff9f;">相手を待っています...</div>
    </div>
    <div style="text-align:center; margin-top:20px; border-top:1px solid rgba(255,255,255,0.15); padding-top:16px;">
      <div style="margin-bottom:8px; font-size:0.95rem;">部屋に参加</div>
      <input id="joinCodeInput" type="text" placeholder="部屋コード" maxlength="6" style="font-size:1.2rem; padding:10px; width:140px; text-align:center; border-radius:10px; border:none; letter-spacing:3px; text-transform:uppercase;">
      <br>
      <button class="btn" style="margin-top:10px;" onclick="joinOnlineRoom()">参加する</button>
    </div>
    <div style="text-align:center; margin-top:20px;">
      <button class="btn secondary" onclick="leaveOnline(); showHub();">← 戻る</button>
    </div>
  </div>

  <div class="screen" id="titleScreen">
    <h2 style="text-align:center; margin-bottom:12px;">🏆 称号一覧</h2>
    <div class="hub-list" id="titleList"></div>
    <div style="text-align:center; margin-top:16px;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <div class="screen" id="shopScreen">
    <h2 style="text-align:center; margin-bottom:12px;">🛒 ショップ</h2>
    <div class="hub-list" id="shopList"></div>
    <div style="text-align:center; margin-top:16px;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <div class="screen" id="moleScreen">
    <div class="info-bar">
      <span>スコア: <strong id="mScore">0</strong></span>
      <span>残り: <strong id="mTime">30</strong>秒</span>
      <span>コンボ: <strong id="mCombo">0</strong></span>
    </div>
    <div class="combo-display" id="comboDisplay">COMBO!</div>
    <div class="grid" id="moleGrid"></div>
    <div id="msg"></div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="quitMole()">やめる</button>
    </div>
  </div>

  <div class="screen" id="jankenScreen">
    <div class="info-bar">
      <span>勝ち: <strong id="jWin">0</strong></span>
      <span>負け: <strong id="jLose">0</strong></span>
      <span>あいこ: <strong id="jDraw">0</strong></span>
    </div>
    <div class="janken-area">
      <div style="font-size:1.1rem; margin-bottom:8px;">相手</div>
      <div id="cpuHand" style="font-size:3.5rem; min-height:60px;">❓</div>
      <div class="result-big" id="jResult"></div>
      <div style="font-size:1.1rem; margin-bottom:8px;">あなた</div>
      <div class="janken-hands">
        <button class="hand-btn" onclick="playJanken('rock')">✊</button>
        <button class="hand-btn" onclick="playJanken('scissors')">✌️</button>
        <button class="hand-btn" onclick="playJanken('paper')">🖐️</button>
      </div>
    </div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <div class="screen" id="guessScreen">
    <div class="info-bar">
      <span>残り回数: <strong id="gLeft">7</strong></span>
      <span>範囲: <strong id="gRange">1〜100</strong></span>
    </div>
    <div class="guess-area">
      <div class="hint" id="gHint">数字を入力してね</div>
      <input type="number" class="guess-input" id="gInput" min="1" max="100" placeholder="?">
      <br>
      <button class="btn" onclick="checkGuess()">答える</button>
    </div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <div class="screen" id="memoryScreen">
    <div class="info-bar">
      <span>手数: <strong id="memMoves">0</strong></span>
      <span>ペア: <strong id="memPairs">0</strong>/8</span>
    </div>
    <div class="memory-grid" id="memoryGrid"></div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <div class="screen" id="reactionScreen">
    <div class="info-bar">
      <span>ベスト: <strong id="rBest">---</strong>ms</span>
      <span>今回: <strong id="rCurrent">---</strong>ms</span>
    </div>
    <div class="reaction-box wait" id="reactionBox" onclick="reactionClick()">
      赤い画面を待って...<br>緑になったらすぐタップ！
    </div>
    <div style="text-align:center;">
      <button class="btn" onclick="startReaction()">もう一度</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- 連打チャレンジ -->
  <div class="screen" id="clickerScreen">
    <div class="info-bar">
      <span>スコア: <strong id="cScore">0</strong></span>
      <span>残り: <strong id="cTime">5.0</strong>秒</span>
      <span>ベスト: <strong id="cBest">0</strong></span>
    </div>
    <div style="text-align:center; margin: 30px 0;">
      <button id="clickBtn" class="btn" style="width:180px; height:180px; border-radius:50%; font-size:1.4rem;" onclick="doClick()" disabled>
        スタートで開始
      </button>
    </div>
    <div id="cMsg" style="text-align:center; height:28px; font-weight:bold; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" onclick="startClicker()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- ハイ＆ロー -->
  <div class="screen" id="highlowScreen">
    <div class="info-bar">
      <span>連勝: <strong id="hlStreak">0</strong></span>
      <span>コイン: <strong id="hlBet">10</strong></span>
    </div>
    <div style="text-align:center; margin: 20px 0;">
      <div style="font-size:0.95rem; opacity:0.8; margin-bottom:8px;">現在のカード</div>
      <div id="hlCard" style="font-size:4rem; min-height:70px;">?</div>
      <div id="hlResult" style="font-size:1.3rem; margin:12px 0; min-height:30px;"></div>
      <div style="display:flex; justify-content:center; gap:16px; margin-top:16px;">
        <button class="btn" style="background:linear-gradient(135deg,#00b894,#00a085);" onclick="playHighLow('high')">HIGH ▲</button>
        <button class="btn" style="background:linear-gradient(135deg,#e94560,#c23a51);" onclick="playHighLow('low')">LOW ▼</button>
      </div>
    </div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- タイミング -->
  <div class="screen" id="timingScreen">
    <div class="info-bar">
      <span>成功: <strong id="tSuccess">0</strong></span>
      <span>連続: <strong id="tStreak">0</strong></span>
    </div>
    <div style="text-align:center; margin: 24px 0;">
      <div style="position:relative; width:min(90vw,320px); height:36px; background:#2a2a4a; border-radius:18px; margin:0 auto; overflow:hidden; border:2px solid #555;">
        <div id="tZone" style="position:absolute; top:0; bottom:0; left:40%; width:20%; background:rgba(0,255,159,0.35);"></div>
        <div id="tBar" style="position:absolute; top:2px; bottom:2px; width:10px; background:#e94560; border-radius:4px; left:0%;"></div>
      </div>
      <div id="tMsg" style="margin-top:16px; font-size:1.2rem; font-weight:bold; min-height:30px; color:#ffd700;"></div>
      <button class="btn" id="tStopBtn" onclick="stopTiming()" style="margin-top:12px;">ストップ！</button>
    </div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- サイコロ勝負 -->
  <div class="screen" id="diceScreen">
    <div class="info-bar">
      <span>勝ち: <strong id="dWin">0</strong></span>
      <span>負け: <strong id="dLose">0</strong></span>
    </div>
    <div style="text-align:center; margin: 24px 0;">
      <div style="display:flex; justify-content:center; gap:40px; margin-bottom:16px;">
        <div>
          <div style="opacity:0.8; margin-bottom:6px;">あなた</div>
          <div id="dPlayer" style="font-size:3.5rem;">🎲</div>
        </div>
        <div>
          <div style="opacity:0.8; margin-bottom:6px;">CPU</div>
          <div id="dCpu" style="font-size:3.5rem;">🎲</div>
        </div>
      </div>
      <div id="dResult" style="font-size:1.3rem; min-height:32px; margin:12px 0; font-weight:bold;"></div>
      <button class="btn" onclick="rollDice()">サイコロを振る！</button>
    </div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- スロット -->
  <div class="screen" id="slotScreen">
    <div class="info-bar">
      <span>ベット: 20コイン</span>
    </div>
    <div style="text-align:center; margin: 24px 0;">
      <div style="display:flex; justify-content:center; gap:12px; margin-bottom:16px;">
        <div id="s1" style="font-size:3.2rem; width:70px; height:70px; background:#2a2a4a; border-radius:12px; display:flex; align-items:center; justify-content:center;">❓</div>
        <div id="s2" style="font-size:3.2rem; width:70px; height:70px; background:#2a2a4a; border-radius:12px; display:flex; align-items:center; justify-content:center;">❓</div>
        <div id="s3" style="font-size:3.2rem; width:70px; height:70px; background:#2a2a4a; border-radius:12px; display:flex; align-items:center; justify-content:center;">❓</div>
      </div>
      <div id="sResult" style="font-size:1.2rem; min-height:32px; margin:12px 0; font-weight:bold;"></div>
      <button class="btn gold" id="sSpinBtn" onclick="spinSlot()">スピン！ (20💰)</button>
    </div>
    <div style="text-align:center;">
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- エアホッケー -->
  <div class="screen" id="airhockeyScreen">
    <div class="info-bar">
      <span>YOU: <strong id="ahYou">0</strong></span>
      <span>CPU: <strong id="ahCpu">0</strong></span>
    </div>
    <canvas id="ahCanvas" width="340" height="480" style="display:block; margin:0 auto; background:#1a3a5c; border-radius:12px; max-width:95vw; touch-action:none;"></canvas>
    <div id="ahMsg" style="text-align:center; margin:8px 0; font-weight:bold; min-height:24px; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="ahStartBtn" onclick="startAirHockey()">スタート</button>
      <button class="btn secondary" onclick="quitAirHockey()">← 戻る</button>
    </div>
  </div>

  <!-- リズムゲーム -->
  <div class="screen" id="rhythmScreen">
    <div class="info-bar">
      <span>スコア: <strong id="ryScore">0</strong></span>
      <span>コンボ: <strong id="ryCombo">0</strong></span>
    </div>
    <canvas id="ryCanvas" width="340" height="420" style="display:block; margin:0 auto; background:#1a1a2e; border-radius:12px; max-width:95vw; touch-action:none;"></canvas>
    <div id="ryMsg" style="text-align:center; margin:8px 0; font-weight:bold; min-height:24px; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="ryStartBtn" onclick="startRhythm()">スタート</button>
      <button class="btn secondary" onclick="quitRhythm()">← 戻る</button>
    </div>
  </div>

  <!-- ストップウォッチ -->
  <div class="screen" id="stopwatchScreen">
    <div class="info-bar"><span>目標: <strong>5.00秒</strong></span></div>
    <div style="text-align:center; margin:30px 0;">
      <div id="swDisplay" style="font-size:3.2rem; font-weight:bold; font-variant-numeric:tabular-nums;">0.00</div>
      <div id="swMsg" style="margin-top:12px; min-height:28px; font-weight:bold; color:#ffd700;"></div>
      <button class="btn" id="swBtn" onclick="toggleStopwatch()" style="margin-top:16px; min-width:140px;">スタート</button>
    </div>
    <div style="text-align:center;"><button class="btn secondary" onclick="showHub()">← 戻る</button></div>
  </div>

  <!-- サイモン -->
  <div class="screen" id="simonScreen">
    <div class="info-bar">
      <span>レベル: <strong id="siLevel">1</strong></span>
      <span>ハイスコア: <strong id="siBest">0</strong></span>
    </div>
    <div style="display:grid; grid-template-columns:1fr 1fr; gap:12px; max-width:260px; margin:20px auto;">
      <button class="simon-btn" data-c="0" onclick="simonTap(0)" style="height:100px; border-radius:16px; border:none; background:#e94560; font-size:2rem; cursor:pointer;">🔴</button>
      <button class="simon-btn" data-c="1" onclick="simonTap(1)" style="height:100px; border-radius:16px; border:none; background:#00b894; font-size:2rem; cursor:pointer;">🟢</button>
      <button class="simon-btn" data-c="2" onclick="simonTap(2)" style="height:100px; border-radius:16px; border:none; background:#0984e3; font-size:2rem; cursor:pointer;">🔵</button>
      <button class="simon-btn" data-c="3" onclick="simonTap(3)" style="height:100px; border-radius:16px; border:none; background:#fdcb6e; font-size:2rem; cursor:pointer;">🟡</button>
    </div>
    <div id="siMsg" style="text-align:center; min-height:28px; font-weight:bold; color:#ffd700;"></div>
    <div style="text-align:center; margin-top:12px;">
      <button class="btn" onclick="startSimon()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- 的当て -->
  <div class="screen" id="targetScreen">
    <div class="info-bar">
      <span>スコア: <strong id="tgScore">0</strong></span>
      <span>残り: <strong id="tgTime">20</strong>秒</span>
    </div>
    <canvas id="tgCanvas" width="340" height="380" style="display:block; margin:0 auto; background:#1a1a2e; border-radius:12px; max-width:95vw; touch-action:none;"></canvas>
    <div id="tgMsg" style="text-align:center; margin:8px 0; font-weight:bold; min-height:24px; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="tgStartBtn" onclick="startTarget()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- フラッピー -->
  <div class="screen" id="flappyScreen">
    <div class="info-bar">
      <span>スコア: <strong id="flScore">0</strong></span>
      <span>ベスト: <strong id="flBest">0</strong></span>
    </div>
    <canvas id="flCanvas" width="340" height="420" style="display:block; margin:0 auto; background:#87CEEB; border-radius:12px; max-width:95vw; touch-action:none;"></canvas>
    <div id="flMsg" style="text-align:center; margin:8px 0; font-weight:bold; min-height:24px; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="flStartBtn" onclick="startFlappy()">スタート（タップで飛ぶ）</button>
      <button class="btn secondary" onclick="quitFlappy()">← 戻る</button>
    </div>
  </div>

  <!-- 数数え -->
  <div class="screen" id="countScreen">
    <div class="info-bar"><span>ラウンド: <strong id="ctRound">1</strong>/5</span></div>
    <div style="text-align:center; margin:20px 0; min-height:120px;">
      <div id="ctDisplay" style="font-size:2rem; line-height:1.6; min-height:80px;"></div>
      <div id="ctMsg" style="margin-top:12px; font-weight:bold; color:#ffd700; min-height:28px;"></div>
      <div id="ctInputArea" style="display:none; margin-top:12px;">
        <input id="ctInput" type="number" min="0" max="50" placeholder="何個？" style="font-size:1.3rem; padding:10px; width:100px; text-align:center; border-radius:10px; border:none;">
        <button class="btn" onclick="checkCount()" style="margin-left:8px;">決定</button>
      </div>
    </div>
    <div style="text-align:center;">
      <button class="btn" id="ctStartBtn" onclick="startCount()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- 計算クイズ -->
  <div class="screen" id="mathScreen">
    <div class="info-bar">
      <span>正解: <strong id="maCorrect">0</strong></span>
      <span>残り: <strong id="maTime">30</strong>秒</span>
    </div>
    <div style="text-align:center; margin:24px 0;">
      <div id="maQ" style="font-size:2rem; font-weight:bold; margin-bottom:16px;">?</div>
      <input id="maAns" type="number" placeholder="答え" style="font-size:1.4rem; padding:12px; width:120px; text-align:center; border-radius:12px; border:none;">
      <br>
      <button class="btn" onclick="checkMath()" style="margin-top:12px;">決定</button>
      <div id="maMsg" style="margin-top:12px; min-height:28px; font-weight:bold;"></div>
    </div>
    <div style="text-align:center;">
      <button class="btn" id="maStartBtn" onclick="startMath()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- 避けゲー -->
  <div class="screen" id="dodgeScreen">
    <div class="info-bar">
      <span>スコア: <strong id="dgScore">0</strong></span>
      <span>ベスト: <strong id="dgBest">0</strong></span>
    </div>
    <canvas id="dgCanvas" width="340" height="400" style="display:block; margin:0 auto; background:#1a1a2e; border-radius:12px; max-width:95vw; touch-action:none;"></canvas>
    <div id="dgMsg" style="text-align:center; margin:8px 0; font-weight:bold; min-height:24px; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="dgStartBtn" onclick="startDodge()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- ポン -->
  <div class="screen" id="pongScreen">
    <div class="info-bar">
      <span>YOU: <strong id="pgYou">0</strong></span>
      <span>CPU: <strong id="pgCpu">0</strong></span>
    </div>
    <canvas id="pgCanvas" width="340" height="420" style="display:block; margin:0 auto; background:#0a0a1a; border-radius:12px; max-width:95vw; touch-action:none;"></canvas>
    <div id="pgMsg" style="text-align:center; margin:8px 0; font-weight:bold; min-height:24px; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="pgStartBtn" onclick="startPong()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- スネーク -->
  <div class="screen" id="snakeScreen">
    <div class="info-bar">
      <span>スコア: <strong id="snScore">0</strong></span>
      <span>ベスト: <strong id="snBest">0</strong></span>
    </div>
    <canvas id="snCanvas" width="300" height="300" style="display:block; margin:0 auto; background:#1a1a2e; border-radius:12px; max-width:90vw; touch-action:none;"></canvas>
    <div style="display:flex; justify-content:center; gap:8px; margin:10px 0; flex-wrap:wrap;">
      <button class="btn secondary" style="padding:10px 18px;" onclick="snakeDir(0,-1)">↑</button>
      <button class="btn secondary" style="padding:10px 18px;" onclick="snakeDir(-1,0)">←</button>
      <button class="btn secondary" style="padding:10px 18px;" onclick="snakeDir(1,0)">→</button>
      <button class="btn secondary" style="padding:10px 18px;" onclick="snakeDir(0,1)">↓</button>
    </div>
    <div id="snMsg" style="text-align:center; min-height:24px; font-weight:bold; color:#ffd700;"></div>
    <div style="text-align:center;">
      <button class="btn" id="snStartBtn" onclick="startSnake()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <!-- 数字記憶 -->
  <div class="screen" id="nummemScreen">
    <div class="info-bar">
      <span>レベル: <strong id="nmLevel">1</strong></span>
      <span>ハイスコア: <strong id="nmBest">0</strong></span>
    </div>
    <div style="text-align:center; margin:24px 0;">
      <div id="nmDisplay" style="font-size:2.4rem; font-weight:bold; letter-spacing:6px; min-height:50px;"></div>
      <div id="nmMsg" style="margin:12px 0; min-height:28px; font-weight:bold; color:#ffd700;"></div>
      <div id="nmInputArea" style="display:none;">
        <input id="nmInput" type="text" inputmode="numeric" placeholder="数字を入力" style="font-size:1.3rem; padding:12px; width:180px; text-align:center; border-radius:12px; border:none; letter-spacing:3px;">
        <br>
        <button class="btn" onclick="checkNumMem()" style="margin-top:10px;">決定</button>
      </div>
    </div>
    <div style="text-align:center;">
      <button class="btn" id="nmStartBtn" onclick="startNumMem()">スタート</button>
      <button class="btn secondary" onclick="showHub()">← 戻る</button>
    </div>
  </div>

  <div class="overlay hidden" id="moleStartOverlay">
    <h2>🐹 モグラ叩き</h2>
    <p>モグラを叩いてコインを稼ごう！<br>コンボで高得点 → たくさんコインGET</p>
    <div class="diff-btns">
      <button class="diff-btn active" data-diff="easy">かんたん</button>
      <button class="diff-btn" data-diff="normal">ふつう</button>
      <button class="diff-btn" data-diff="hard">むずかしい</button>
    </div>
    <button class="btn" onclick="startMole()">スタート</button>
    <button class="btn secondary" onclick="showHub()" style="margin-top:8px;">戻る</button>
  </div>

  <div class="overlay hidden" id="moleEndOverlay">
    <h2>ゲーム終了！</h2>
    <p id="moleEndText"></p>
    <button class="btn" onclick="startMole()">もう一度</button>
    <button class="btn secondary" onclick="showHub()" style="margin-top:8px;">ハブに戻る</button>
  </div>

  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <script>
    const GAMES = {
      mole:     { id: 'mole',     name: '🐹 モグラ叩き', desc: 'コンボ＆爆弾＆タイムプラス', price: 0,   unlocked: true },
      janken:   { id: 'janken',   name: '✊ じゃんけん', desc: '勝ったら+8 / 負けたら-8', price: 300, unlocked: false },
      guess:    { id: 'guess',    name: '🔢 数字当て', desc: '範囲が狭まっていく', price: 450, unlocked: false },
      memory:   { id: 'memory',   name: '🃏 神経衰弱', desc: 'ペアを揃えよう', price: 600, unlocked: false },
      reaction: { id: 'reaction', name: '⚡ 反応速度', desc: '緑になったら即タップ', price: 500, unlocked: false },
      clicker:  { id: 'clicker',  name: '👆 連打チャレンジ', desc: '5秒間連打してスコアを稼げ', price: 700, unlocked: false },
      highlow:  { id: 'highlow',  name: '🃏 ハイ＆ロー', desc: '次のカードは高い？低い？', price: 800, unlocked: false },
      timing:   { id: 'timing',   name: '🎯 タイミング', desc: 'バーを緑のゾーンで止めろ', price: 650, unlocked: false },
      dice:     { id: 'dice',     name: '🎲 サイコロ勝負', desc: 'CPUより高い目を出せ', price: 550, unlocked: false },
      slot:     { id: 'slot',     name: '🎰 スロット', desc: '3つ揃えてジャックポット', price: 900, unlocked: false },
      airhockey: { id: 'airhockey', name: '🏒 エアホッケー', desc: 'CPUと対戦！先に5点', price: 1200, unlocked: false },
      rhythm:   { id: 'rhythm',   name: '🎵 リズムゲーム', desc: 'タイミングよくタップ！', price: 1100, unlocked: false },
      stopwatch:{ id: 'stopwatch',name: '⏱️ ストップウォッチ', desc: 'ぴったり5.00秒で止めろ', price: 600, unlocked: false },
      simon:    { id: 'simon',    name: '🔴 サイモン', desc: '色の順番を覚えろ', price: 750, unlocked: false },
      target:   { id: 'target',   name: '🎯 的当て', desc: '落ちてくる的をタップ', price: 800, unlocked: false },
      flappy:   { id: 'flappy',   name: '🐤 フラッピー', desc: 'パイプをくぐって飛べ', price: 1000, unlocked: false },
      count:    { id: 'count',    name: '👀 数数え', desc: '一瞬で何個あった？', price: 620, unlocked: false },
      math:     { id: 'math',     name: '➕ 計算クイズ', desc: '制限時間内に計算せよ', price: 580, unlocked: false },
      dodge:    { id: 'dodge',    name: '☄️ 避けゲー', desc: '落ちてくる障害物を避けろ', price: 880, unlocked: false },
      pong:     { id: 'pong',     name: '🏓 ポン', desc: 'CPUと卓球対決', price: 950, unlocked: false },
      snake:    { id: 'snake',    name: '🐍 スネーク', desc: 'エサを食べて大きくなれ', price: 850, unlocked: false },
      nummem:   { id: 'nummem',   name: '🧠 数字記憶', desc: '数字を覚えて入力', price: 680, unlocked: false }
    };

    const TITLES = [
      { id: 'beginner',   name: '初心者',         cond: () => true },
      { id: 'mole50',     name: 'モグラ見習い',   cond: () => stats.maxMoleScore >= 30 },
      { id: 'mole100',    name: 'モグラハンター', cond: () => stats.maxMoleScore >= 60 },
      { id: 'combo10',    name: 'コンボ使い',     cond: () => stats.maxComboEver >= 10 },
      { id: 'combo20',    name: 'コンボマスター', cond: () => stats.maxComboEver >= 20 },
      { id: 'rich',       name: '小銭持ち',       cond: () => stats.totalEarned >= 300 },
      { id: 'richer',     name: '大金持ち',       cond: () => stats.totalEarned >= 1000 },
      { id: 'collector',  name: 'コレクター',     cond: () => unlocked.length >= 4 },
      { id: 'allclear',   name: 'コンプリート',   cond: () => unlocked.length >= Object.keys(GAMES).length },
      { id: 'fast',       name: '電光石火',       cond: () => stats.rBest && stats.rBest <= 220 },
      { id: 'clickking',  name: '連打王',         cond: () => stats.maxClickScore >= 40 }
    ];

    let coins = parseInt(localStorage.getItem('miniCoins') || '0');
    let unlocked = JSON.parse(localStorage.getItem('miniUnlocked') || '["mole"]');
    let stats = JSON.parse(localStorage.getItem('miniStats') || '{}');
    stats.maxMoleScore = stats.maxMoleScore || 0;
    stats.maxComboEver = stats.maxComboEver || 0;
    stats.totalEarned = stats.totalEarned || 0;
    stats.rBest = stats.rBest || null;
    stats.maxClickScore = stats.maxClickScore || 0;
    let currentTitle = localStorage.getItem('miniTitle') || 'beginner';
    let currentDiff = 'easy';

    let mScore = 0, mTime = 30, mCombo = 0, mMaxCombo = 0;
    let moleActive = false, moleTimer = null, moleTimeout = null;
    let currentIdx = null, currentType = 'mole';
    const holes = [];
    const DIFF = {
      easy:   { min: 750, max: 1300, appear: 950, bomb: 0.12, time: 0.10 },
      normal: { min: 480, max: 950,  appear: 720, bomb: 0.18, time: 0.08 },
      hard:   { min: 280, max: 650,  appear: 500, bomb: 0.25, time: 0.07 }
    };

    let jWin = 0, jLose = 0, jDraw = 0;
    let secret = 0, gLeft = 7, gLow = 1, gHigh = 100;
    let memCards = [], flipped = [], memMoves = 0, memPairs = 0, canFlip = true;
    let rState = 'idle', rStart = 0, rTimeout = null, rBest = parseInt(localStorage.getItem('rBest') || '0') || null;
    let clickActive = false, clickScore = 0, clickTimer = null, clickLeft = 5;
    let hlCard = 1, hlStreak = 0;
    let tPos = 0, tDir = 1, tAnim = null, tSuccess = 0, tStreak = 0, tRunning = false;
    let dWin = 0, dLose = 0;
    let slotSpinning = false;
    // Air Hockey
    let ahActive = false, ahAnim = null, ahYou = 0, ahCpu = 0;
    let ahPuck, ahPlayer, ahAi, ahW, ahH, ahCtx;
    // Rhythm
    let ryActive = false, ryAnim = null, ryScore = 0, ryCombo = 0, ryNotes = [], ryStartTime = 0, ryCtx, ryW, ryH;
    // New games
    let swRunning = false, swStart = 0, swTimer = null;
    let siSeq = [], siIdx = 0, siPlaying = false, siInput = false;
    let tgActive = false, tgScore = 0, tgTargets = [], tgAnim = null, tgLeft = 20;
    let flActive = false, flAnim = null, flBird = null, flPipes = [], flScore = 0, flCtx, flW, flH, flGravity = 0.45, flVel = 0;
    let ctRound = 0, ctAnswer = 0, ctScore = 0;
    let maActive = false, maCorrect = 0, maTimer = null, maA = 0, maB = 0, maOp = '+';
    let dgActive = false, dgAnim = null, dgScore = 0, dgPlayer = null, dgObjs = [];
    let pgActive = false, pgAnim = null, pgYou = 0, pgCpu = 0, pgBall = null, pgPad = null, pgAi = null;
    let snActive = false, snTimer = null, snSnake = [], snDir = {x:1,y:0}, snFood = null, snScore = 0;
    let nmLevel = 1, nmAnswer = '', nmPlaying = false;

    // ========== 効果音（Web Audio API） ==========
    let audioCtx = null;
    function ensureAudio() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === 'suspended') audioCtx.resume();
      return audioCtx;
    }

    function playSfx(type) {
      try {
        const ctx = ensureAudio();
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);

        if (type === 'hit' || type === 'click') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(600, now);
          osc.frequency.exponentialRampToValueAtTime(200, now + 0.08);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);
          osc.start(now); osc.stop(now + 0.1);
        } else if (type === 'bomb') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(150, now);
          osc.frequency.exponentialRampToValueAtTime(40, now + 0.25);
          gain.gain.setValueAtTime(0.2, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
          osc.start(now); osc.stop(now + 0.3);
        } else if (type === 'time' || type === 'coin') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.setValueAtTime(780, now + 0.08);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
          osc.start(now); osc.stop(now + 0.2);
        } else if (type === 'win' || type === 'perfect') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(440, now);
          osc.frequency.setValueAtTime(554, now + 0.1);
          osc.frequency.setValueAtTime(659, now + 0.2);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
          osc.start(now); osc.stop(now + 0.4);
        } else if (type === 'lose' || type === 'miss') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(300, now);
          osc.frequency.exponentialRampToValueAtTime(100, now + 0.25);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
          osc.start(now); osc.stop(now + 0.3);
        } else if (type === 'good') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(500, now);
          osc.frequency.setValueAtTime(650, now + 0.07);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
          osc.start(now); osc.stop(now + 0.15);
        } else if (type === 'paddle') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(280, now);
          gain.gain.setValueAtTime(0.1, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
          osc.start(now); osc.stop(now + 0.06);
        } else if (type === 'goal') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(400, now);
          osc.frequency.setValueAtTime(600, now + 0.12);
          osc.frequency.setValueAtTime(800, now + 0.24);
          gain.gain.setValueAtTime(0.18, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
          osc.start(now); osc.stop(now + 0.4);
        } else if (type === 'spin') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(200 + Math.random()*300, now);
          gain.gain.setValueAtTime(0.06, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);
          osc.start(now); osc.stop(now + 0.05);
        } else if (type === 'match') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(700, now);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
          osc.start(now); osc.stop(now + 0.12);
        } else {
          // default click
          osc.type = 'square';
          osc.frequency.setValueAtTime(400, now);
          gain.gain.setValueAtTime(0.08, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);
          osc.start(now); osc.stop(now + 0.05);
        }
      } catch (e) {}
    }

    // 最初の操作でAudioContextを有効化
    document.addEventListener('pointerdown', () => ensureAudio(), { once: true });

    // ========== オンライン対戦（PeerJS） ==========
    let peer = null, conn = null, isHost = false, onlineGame = 'janken';
    let onlineReady = false, myOnlineChoice = null, oppOnlineChoice = null;
    let onlineAhActive = false;
    let myOnlineScore = null, oppOnlineScore = null;
    let onlineScoreMode = false; // スコア対戦モード
    const SCORE_GAMES = ['clicker', 'reaction', 'timing', 'mole', 'rhythm']; // 終了後スコア比較
    const TURN_GAMES = ['dice', 'highlow']; // ターン制

    function selectOnlineGame(g) {
      onlineGame = g;
      document.querySelectorAll('.online-game-btn').forEach(b => {
        b.classList.toggle('active', b.dataset.ogame === g);
        if (b.dataset.ogame === g) {
          b.style.background = 'linear-gradient(135deg,#6c5ce7,#a29bfe)';
        } else {
          b.style.background = '';
        }
      });
    }

    function showOnlineLobby() {
      leaveOnline();
      document.getElementById('onlineRoomInfo').style.display = 'none';
      document.getElementById('joinCodeInput').value = '';
      document.getElementById('onlineStatus').textContent = '相手を待っています...';
      selectOnlineGame('janken');
      showScreen('onlineLobbyScreen');
      document.getElementById('mainTitle').textContent = '🌐 オンライン対戦';
    }

    function genRoomCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let c = '';
      for (let i = 0; i < 5; i++) c += chars[Math.floor(Math.random() * chars.length)];
      return c;
    }

    function createOnlineRoom() {
      leaveOnline();
      const code = genRoomCode();
      isHost = true;
      peer = new Peer('mg-' + code, { debug: 0 });
      peer.on('open', () => {
        document.getElementById('onlineRoomInfo').style.display = 'block';
        document.getElementById('onlineRoomCode').textContent = code;
        document.getElementById('onlineStatus').textContent = '相手を待っています...';
        document.getElementById('onlineStatus').style.color = '#00ff9f';
      });
      peer.on('connection', (c) => {
        conn = c;
        setupConnection();
      });
      peer.on('error', (err) => {
        document.getElementById('onlineStatus').textContent = 'エラー: ' + (err.type || '接続失敗');
        document.getElementById('onlineStatus').style.color = '#ff6b6b';
      });
    }

    function joinOnlineRoom() {
      const code = (document.getElementById('joinCodeInput').value || '').trim().toUpperCase();
      if (code.length < 4) {
        alert('部屋コードを入力してね');
        return;
      }
      leaveOnline();
      isHost = false;
      peer = new Peer({ debug: 0 });
      peer.on('open', () => {
        conn = peer.connect('mg-' + code, { reliable: true });
        setupConnection();
        document.getElementById('onlineRoomInfo').style.display = 'block';
        document.getElementById('onlineRoomCode').textContent = code;
        document.getElementById('onlineStatus').textContent = '接続中...';
        document.getElementById('onlineStatus').style.color = '#ffd700';
      });
      peer.on('error', (err) => {
        document.getElementById('onlineStatus').textContent = 'エラー: 部屋が見つからないかも';
        document.getElementById('onlineStatus').style.color = '#ff6b6b';
      });
    }

    function setupConnection() {
      conn.on('open', () => {
        onlineReady = true;
        document.getElementById('onlineStatus').textContent = '接続成功！ゲーム開始...';
        document.getElementById('onlineStatus').style.color = '#00ff9f';
        playSfx('win');
        // ホストがゲーム種を通知
        if (isHost) {
          conn.send({ type: 'start', game: onlineGame });
          setTimeout(() => startOnlineGame(onlineGame), 500);
        }
      });
      conn.on('data', (data) => {
        handleOnlineData(data);
      });
      conn.on('close', () => {
        onlineReady = false;
        document.getElementById('onlineStatus').textContent = '相手が切断しました';
        document.getElementById('onlineStatus').style.color = '#ff6b6b';
        if (onlineAhActive) quitAirHockey(true);
      });
    }

    function handleOnlineData(data) {
      if (!data || !data.type) return;
      if (data.type === 'start') {
        onlineGame = data.game || 'janken';
        startOnlineGame(onlineGame);
      } else if (data.type === 'janken') {
        oppOnlineChoice = data.choice;
        tryResolveOnlineJanken();
      } else if (data.type === 'score') {
        oppOnlineScore = data.score;
        tryResolveOnlineScore();
      } else if (data.type === 'dice') {
        oppOnlineChoice = data.roll;
        tryResolveOnlineDice();
      } else if (data.type === 'highlow') {
        if (data.phase === 'card') {
          window._hlSharedCard = data.card;
          hlCard = data.card;
          const el = document.getElementById('hlCard');
          if (el) el.textContent = hlCard;
        } else if (data.phase === 'choice') {
          oppOnlineChoice = data.choice;
          tryResolveOnlineHighLow();
        }
      } else if (data.type === 'ah_paddle') {
        if (ahAi) {
          ahAi.x = data.x;
          ahAi.y = Math.max(ahAi.r + 5, Math.min(ahH/2 - 20, data.y));
        }
      } else if (data.type === 'ah_state' && !isHost) {
        if (ahPuck) {
          ahPuck.x = data.px;
          ahPuck.y = ahH - data.py;
          ahPuck.vx = data.pvx;
          ahPuck.vy = -data.pvy;
        }
        if (typeof data.you === 'number') {
          document.getElementById('ahYou').textContent = data.cpu;
          document.getElementById('ahCpu').textContent = data.you;
          ahYou = data.cpu; ahCpu = data.you;
        }
      } else if (data.type === 'ah_goal') {
        document.getElementById('ahMsg').textContent = data.msg || 'ゴール！';
        playSfx(data.win ? 'goal' : 'lose');
      } else if (data.type === 'ah_end') {
        endAirHockey(data.won);
      }
    }

    function startOnlineGame(game) {
      myOnlineScore = null;
      oppOnlineScore = null;
      myOnlineChoice = null;
      oppOnlineChoice = null;
      onlineScoreMode = SCORE_GAMES.includes(game);

      if (game === 'janken') {
        jWin = jLose = jDraw = 0;
        document.getElementById('jWin').textContent = 0;
        document.getElementById('jLose').textContent = 0;
        document.getElementById('jDraw').textContent = 0;
        document.getElementById('cpuHand').textContent = '❓';
        document.getElementById('jResult').textContent = 'オンライン対戦中！手を選んでね';
        document.getElementById('jResult').style.color = '#ffd700';
        window._onlineJanken = true;
        showScreen('jankenScreen');
        document.getElementById('mainTitle').textContent = '✊ じゃんけん（オンライン）';
      } else if (game === 'airhockey') {
        window._onlineAh = true;
        onlineAhActive = true;
        document.getElementById('ahYou').textContent = '0';
        document.getElementById('ahCpu').textContent = '0';
        document.getElementById('ahMsg').textContent = 'オンライン対戦！先に5点';
        document.getElementById('ahStartBtn').disabled = true;
        showScreen('airhockeyScreen');
        document.getElementById('mainTitle').textContent = '🏒 エアホッケー（オンライン）';
        initAirHockeyCanvas();
        startOnlineAirHockey();
      } else if (game === 'dice') {
        window._onlineDice = true;
        dWin = 0; dLose = 0;
        document.getElementById('dWin').textContent = 0;
        document.getElementById('dLose').textContent = 0;
        document.getElementById('dPlayer').textContent = '🎲';
        document.getElementById('dCpu').textContent = '🎲';
        document.getElementById('dResult').textContent = 'オンライン！振ってね（相手と同じタイミング）';
        showScreen('diceScreen');
        document.getElementById('mainTitle').textContent = '🎲 サイコロ（オンライン）';
      } else if (game === 'highlow') {
        window._onlineHighLow = true;
        hlStreak = 0;
        // ホストがカードを決めて共有
        if (isHost) {
          hlCard = Math.floor(Math.random() * 13) + 1;
          if (conn) conn.send({ type: 'highlow', phase: 'card', card: hlCard });
        } else {
          hlCard = window._hlSharedCard || Math.floor(Math.random() * 13) + 1;
        }
        document.getElementById('hlStreak').textContent = 0;
        document.getElementById('hlCard').textContent = hlCard;
        document.getElementById('hlResult').textContent = 'オンライン！HIGHかLOWを選んでね';
        showScreen('highlowScreen');
        document.getElementById('mainTitle').textContent = '🃏 ハイ＆ロー（オンライン）';
      } else if (game === 'clicker') {
        document.getElementById('cBest').textContent = stats.maxClickScore || 0;
        document.getElementById('cScore').textContent = 0;
        document.getElementById('cTime').textContent = '5.0';
        document.getElementById('cMsg').textContent = 'オンライン対戦！スタートで同時開始';
        document.getElementById('clickBtn').disabled = true;
        document.getElementById('clickBtn').textContent = 'スタートで開始';
        window._onlineScoreGame = true;
        showScreen('clickerScreen');
        document.getElementById('mainTitle').textContent = '👆 連打（オンライン）';
      } else if (game === 'reaction') {
        document.getElementById('rBest').textContent = rBest ? rBest + 'ms' : '---';
        document.getElementById('rCurrent').textContent = '---';
        window._onlineScoreGame = true;
        startReaction();
        showScreen('reactionScreen');
        document.getElementById('mainTitle').textContent = '⚡ 反応速度（オンライン）';
      } else if (game === 'timing') {
        tSuccess = 0; tStreak = 0;
        document.getElementById('tSuccess').textContent = 0;
        document.getElementById('tStreak').textContent = 0;
        document.getElementById('tMsg').textContent = 'オンライン！10回成功で終了→スコア比較';
        window._onlineTimingTarget = 10;
        window._onlineScoreGame = true;
        startTiming();
        showScreen('timingScreen');
        document.getElementById('mainTitle').textContent = '🎯 タイミング（オンライン）';
      } else if (game === 'mole') {
        window._onlineScoreGame = true;
        currentDiff = 'normal';
        document.getElementById('moleStartOverlay').classList.add('hidden');
        startMole();
        document.getElementById('mainTitle').textContent = '🐹 モグラ（オンライン）';
      } else if (game === 'rhythm') {
        window._onlineScoreGame = true;
        document.getElementById('ryScore').textContent = '0';
        document.getElementById('ryCombo').textContent = '0';
        document.getElementById('ryMsg').textContent = 'オンライン対戦！スタートを押してね';
        document.getElementById('ryStartBtn').disabled = false;
        showScreen('rhythmScreen');
        document.getElementById('mainTitle').textContent = '🎵 リズム（オンライン）';
        initRhythmCanvas();
      }
    }

    function reportOnlineScore(score) {
      if (!window._onlineScoreGame || !conn || !onlineReady) return;
      myOnlineScore = score;
      conn.send({ type: 'score', score: score });
      tryResolveOnlineScore();
    }

    function tryResolveOnlineScore() {
      if (myOnlineScore === null || oppOnlineScore === null) {
        if (myOnlineScore !== null) {
          alert('あなたのスコア: ' + myOnlineScore + '\n相手の結果を待っています...');
        }
        return;
      }
      let msg = 'あなた: ' + myOnlineScore + ' / 相手: ' + oppOnlineScore + '\n';
      // 反応速度は低い方が勝ち
      const lowerWins = (onlineGame === 'reaction');
      let won;
      if (myOnlineScore === oppOnlineScore) {
        msg += '引き分け！（対戦ではコイン変動なし）';
        playSfx('good');
      } else if (lowerWins ? myOnlineScore < oppOnlineScore : myOnlineScore > oppOnlineScore) {
        msg += '勝ち！（対戦ではコイン変動なし）';
        playSfx('win');
      } else {
        msg += '負け...（対戦ではコイン変動なし）';
        playSfx('lose');
      }
      alert(msg);
      myOnlineScore = null;
      oppOnlineScore = null;
      window._onlineScoreGame = false;
    }

    function tryResolveOnlineDice() {
      if (myOnlineChoice === null || oppOnlineChoice === null) return;
      const p = myOnlineChoice, c = oppOnlineChoice;
      document.getElementById('dPlayer').textContent = ['⚀','⚁','⚂','⚃','⚄','⚅'][p-1];
      document.getElementById('dCpu').textContent = ['⚀','⚁','⚂','⚃','⚄','⚅'][c-1];
      if (p > c) {
        dWin++; document.getElementById('dWin').textContent = dWin;
        document.getElementById('dResult').textContent = '勝ち！（相手:' + c + '）コイン変動なし';
        document.getElementById('dResult').style.color = '#00ff9f';
        playSfx('win');
      } else if (p < c) {
        dLose++; document.getElementById('dLose').textContent = dLose;
        document.getElementById('dResult').textContent = '負け...（相手:' + c + '）コイン変動なし';
        document.getElementById('dResult').style.color = '#ff6b6b';
        playSfx('lose');
      } else {
        document.getElementById('dResult').textContent = '引き分け（相手も' + c + '）';
        document.getElementById('dResult').style.color = '#ffd700';
      }
      myOnlineChoice = null;
      oppOnlineChoice = null;
    }

    function tryResolveOnlineHighLow() {
      if (!myOnlineChoice || !oppOnlineChoice) return;
      const next = Math.floor(Math.random() * 13) + 1;
      const myWin = (myOnlineChoice === 'high' && next > hlCard) || (myOnlineChoice === 'low' && next < hlCard);
      const oppWin = (oppOnlineChoice === 'high' && next > hlCard) || (oppOnlineChoice === 'low' && next < hlCard);
      document.getElementById('hlCard').textContent = hlCard + ' → ' + next;
      if (myWin && !oppWin) {
        document.getElementById('hlResult').textContent = '勝ち！相手は外れ（コイン変動なし）';
        playSfx('win');
      } else if (!myWin && oppWin) {
        document.getElementById('hlResult').textContent = '負け...相手が当たり（コイン変動なし）';
        playSfx('lose');
      } else if (myWin && oppWin) {
        document.getElementById('hlResult').textContent = '両方当たり！引き分け';
      } else {
        document.getElementById('hlResult').textContent = '両方外れ...';
      }
      hlCard = next;
      myOnlineChoice = null;
      oppOnlineChoice = null;
    }

    function leaveOnline() {
      onlineReady = false;
      window._onlineJanken = false;
      window._onlineAh = false;
      window._onlineDice = false;
      window._onlineHighLow = false;
      window._onlineScoreGame = false;
      onlineAhActive = false;
      onlineScoreMode = false;
      if (conn) { try { conn.close(); } catch(e){} conn = null; }
      if (peer) { try { peer.destroy(); } catch(e){} peer = null; }
    }

    // オンラインじゃんけん
    function playOnlineJanken(choice) {
      if (!onlineReady || !conn) return;
      myOnlineChoice = choice;
      conn.send({ type: 'janken', choice: choice });
      document.getElementById('jResult').textContent = '相手の手を待っています...';
      document.getElementById('jResult').style.color = '#ffd700';
      const hands = { rock: '✊', scissors: '✌️', paper: '🖐️' };
      // 自分の選択は表示しない（同時性のため）が、選んだことは分かるように
      tryResolveOnlineJanken();
    }

    function tryResolveOnlineJanken() {
      if (!myOnlineChoice || !oppOnlineChoice) return;
      const hands = { rock: '✊', scissors: '✌️', paper: '🖐️' };
      const player = myOnlineChoice;
      const cpu = oppOnlineChoice;
      document.getElementById('cpuHand').textContent = hands[cpu];
      let result = '';
      if (player === cpu) {
        result = 'あいこ！';
        jDraw++;
        document.getElementById('jDraw').textContent = jDraw;
      } else if (
        (player === 'rock' && cpu === 'scissors') ||
        (player === 'scissors' && cpu === 'paper') ||
        (player === 'paper' && cpu === 'rock')
      ) {
        result = '勝ち！（コイン変動なし）';
        jWin++;
        document.getElementById('jWin').textContent = jWin;
        playSfx('win');
      } else {
        result = '負け...（コイン変動なし）';
        jLose++;
        document.getElementById('jLose').textContent = jLose;
        playSfx('lose');
      }
      document.getElementById('jResult').textContent = result + '（相手: ' + hands[cpu] + '）';
      document.getElementById('jResult').style.color = result.includes('勝ち') ? '#00ff9f' : result.includes('あいこ') ? '#ffd700' : '#ff6b6b';
      myOnlineChoice = null;
      oppOnlineChoice = null;
    }

    // オンラインエアホッケー
    function startOnlineAirHockey() {
      ahActive = true;
      ahYou = 0; ahCpu = 0;
      resetAirHockeyPuck();
      ahPlayer = { x: ahW/2, y: ahH - 50, r: 28 };
      ahAi = { x: ahW/2, y: 50, r: 28 };
      const canvas = document.getElementById('ahCanvas');
      canvas.onpointerdown = canvas.onpointermove = (e) => {
        if (!ahActive) return;
        e.preventDefault();
        const rect = canvas.getBoundingClientRect();
        const scaleX = ahW / rect.width;
        const scaleY = ahH / rect.height;
        ahPlayer.x = Math.max(ahPlayer.r, Math.min(ahW - ahPlayer.r, (e.clientX - rect.left) * scaleX));
        ahPlayer.y = Math.max(ahH/2 + 20, Math.min(ahH - ahPlayer.r - 5, (e.clientY - rect.top) * scaleY));
        // 送信（相手から見て上側になるようY反転）
        if (conn && onlineReady) {
          conn.send({
            type: 'ah_paddle',
            x: ahPlayer.x,
            y: ahH - ahPlayer.y
          });
        }
      };
      loopOnlineAirHockey();
    }

    function loopOnlineAirHockey() {
      if (!ahActive || !window._onlineAh) return;
      if (isHost) {
        // ホストが物理演算
        ahPuck.x += ahPuck.vx;
        ahPuck.y += ahPuck.vy;
        ahPuck.vx *= 0.9985;
        ahPuck.vy *= 0.9985;
        if (ahPuck.x < ahPuck.r) { ahPuck.x = ahPuck.r; ahPuck.vx *= -0.92; }
        if (ahPuck.x > ahW - ahPuck.r) { ahPuck.x = ahW - ahPuck.r; ahPuck.vx *= -0.92; }
        const goalW = 90;
        if (ahPuck.y < ahPuck.r) {
          if (ahPuck.x > ahW/2 - goalW/2 && ahPuck.x < ahW/2 + goalW/2) {
            ahYou++;
            document.getElementById('ahYou').textContent = ahYou;
            document.getElementById('ahMsg').textContent = 'ゴール！';
            playSfx('goal');
            if (conn) conn.send({ type: 'ah_goal', msg: '相手ゴール...', win: false });
            if (ahYou >= 5) {
              if (conn) conn.send({ type: 'ah_end', won: false });
              endAirHockey(true);
              return;
            }
            resetAirHockeyPuck();
          } else { ahPuck.y = ahPuck.r; ahPuck.vy *= -0.9; }
        }
        if (ahPuck.y > ahH - ahPuck.r) {
          if (ahPuck.x > ahW/2 - goalW/2 && ahPuck.x < ahW/2 + goalW/2) {
            ahCpu++;
            document.getElementById('ahCpu').textContent = ahCpu;
            document.getElementById('ahMsg').textContent = '相手ゴール...';
            playSfx('lose');
            if (conn) conn.send({ type: 'ah_goal', msg: 'ゴール！', win: true });
            if (ahCpu >= 5) {
              if (conn) conn.send({ type: 'ah_end', won: true });
              endAirHockey(false);
              return;
            }
            resetAirHockeyPuck();
          } else { ahPuck.y = ahH - ahPuck.r; ahPuck.vy *= -0.9; }
        }
        hitPaddle(ahPlayer);
        hitPaddle(ahAi);
        // 状態同期
        if (conn && onlineReady) {
          conn.send({
            type: 'ah_state',
            px: ahPuck.x, py: ahPuck.y, pvx: ahPuck.vx, pvy: ahPuck.vy,
            you: ahYou, cpu: ahCpu
          });
        }
      }
      // 描画（共通）
      if (ahCtx) {
        const goalW = 90;
        ahCtx.fillStyle = '#1a3a5c';
        ahCtx.fillRect(0, 0, ahW, ahH);
        ahCtx.strokeStyle = 'rgba(255,255,255,0.25)';
        ahCtx.setLineDash([8, 8]);
        ahCtx.beginPath(); ahCtx.moveTo(0, ahH/2); ahCtx.lineTo(ahW, ahH/2); ahCtx.stroke();
        ahCtx.setLineDash([]);
        ahCtx.fillStyle = 'rgba(0,255,159,0.15)';
        ahCtx.fillRect(ahW/2 - goalW/2, 0, goalW, 12);
        ahCtx.fillRect(ahW/2 - goalW/2, ahH-12, goalW, 12);
        drawCircle(ahCtx, ahPlayer.x, ahPlayer.y, ahPlayer.r, '#e94560');
        drawCircle(ahCtx, ahAi.x, ahAi.y, ahAi.r, '#3498db');
        if (ahPuck) drawCircle(ahCtx, ahPuck.x, ahPuck.y, ahPuck.r, '#fff');
      }
      ahAnim = requestAnimationFrame(loopOnlineAirHockey);
    }

    // ===== ストップウォッチ =====
    function toggleStopwatch() {
      if (!swRunning) {
        swRunning = true;
        swStart = performance.now();
        document.getElementById('swBtn').textContent = 'ストップ！';
        document.getElementById('swMsg').textContent = '5.00秒で止めろ...';
        swTimer = requestAnimationFrame(function tick() {
          if (!swRunning) return;
          const t = (performance.now() - swStart) / 1000;
          document.getElementById('swDisplay').textContent = t.toFixed(2);
          swTimer = requestAnimationFrame(tick);
        });
      } else {
        swRunning = false;
        if (swTimer) cancelAnimationFrame(swTimer);
        const t = (performance.now() - swStart) / 1000;
        document.getElementById('swDisplay').textContent = t.toFixed(2);
        document.getElementById('swBtn').textContent = 'もう一度';
        const diff = Math.abs(t - 5);
        let gain = 0, msg = '';
        if (diff <= 0.05) { gain = 40; msg = '完璧！！ +40コイン'; playSfx('win'); }
        else if (diff <= 0.15) { gain = 25; msg = 'すごい！ +25コイン'; playSfx('good'); }
        else if (diff <= 0.3) { gain = 12; msg = 'いいね！ +12コイン'; playSfx('good'); }
        else if (diff <= 0.6) { gain = 5; msg = 'まあまあ +5コイン'; playSfx('hit'); }
        else { msg = '惜しい... 差 ' + diff.toFixed(2) + '秒'; playSfx('miss'); }
        if (gain > 0) { coins += gain; stats.totalEarned = (stats.totalEarned||0)+gain; updateCoin(); saveStats(); updateTitle(); }
        document.getElementById('swMsg').textContent = msg;
        document.getElementById('swMsg').style.color = gain > 0 ? '#00ff9f' : '#ff6b6b';
      }
    }

    // ===== サイモン =====
    function startSimon() {
      siSeq = [];
      siIdx = 0;
      siPlaying = true;
      siInput = false;
      document.getElementById('siLevel').textContent = 1;
      document.getElementById('siMsg').textContent = '見て覚えて...';
      nextSimonRound();
    }
    function nextSimonRound() {
      siSeq.push(Math.floor(Math.random() * 4));
      siIdx = 0;
      siInput = false;
      document.getElementById('siLevel').textContent = siSeq.length;
      document.getElementById('siMsg').textContent = '見て覚えて...';
      playSimonSeq(0);
    }
    function playSimonSeq(i) {
      if (i >= siSeq.length) {
        siInput = true;
        document.getElementById('siMsg').textContent = 'あなたの番！';
        return;
      }
      const colors = ['#e94560', '#00b894', '#0984e3', '#fdcb6e'];
      const btns = document.querySelectorAll('.simon-btn');
      const b = btns[siSeq[i]];
      b.style.filter = 'brightness(1.8)';
      b.style.transform = 'scale(1.08)';
      playSfx('hit');
      setTimeout(() => {
        b.style.filter = '';
        b.style.transform = '';
        setTimeout(() => playSimonSeq(i + 1), 200);
      }, 450);
    }
    function simonTap(c) {
      if (!siInput || !siPlaying) return;
      const btns = document.querySelectorAll('.simon-btn');
      btns[c].style.filter = 'brightness(1.8)';
      setTimeout(() => { btns[c].style.filter = ''; }, 200);
      playSfx('click');
      if (c === siSeq[siIdx]) {
        siIdx++;
        if (siIdx >= siSeq.length) {
          siInput = false;
          const gain = 3 + siSeq.length;
          coins += gain;
          stats.totalEarned = (stats.totalEarned||0)+gain;
          if (siSeq.length > (stats.siBest||0)) { stats.siBest = siSeq.length; document.getElementById('siBest').textContent = siSeq.length; }
          saveStats(); updateCoin(); updateTitle();
          document.getElementById('siMsg').textContent = '正解！ +' + gain + 'コイン';
          playSfx('good');
          setTimeout(nextSimonRound, 700);
        }
      } else {
        siPlaying = false;
        siInput = false;
        document.getElementById('siMsg').textContent = 'ミス！ レベル' + siSeq.length + 'まで';
        document.getElementById('siMsg').style.color = '#ff6b6b';
        playSfx('lose');
      }
    }

    // ===== 的当て =====
    function startTarget() {
      if (tgActive) return;
      tgActive = true;
      tgScore = 0; tgTargets = []; tgLeft = 20;
      document.getElementById('tgScore').textContent = 0;
      document.getElementById('tgTime').textContent = 20;
      document.getElementById('tgMsg').textContent = '的をタップ！';
      document.getElementById('tgStartBtn').disabled = true;
      const canvas = document.getElementById('tgCanvas');
      const ctx = canvas.getContext('2d');
      const W = canvas.width, H = canvas.height;
      canvas.onclick = (e) => {
        if (!tgActive) return;
        const rect = canvas.getBoundingClientRect();
        const x = (e.clientX - rect.left) * (W / rect.width);
        const y = (e.clientY - rect.top) * (H / rect.height);
        for (let i = tgTargets.length - 1; i >= 0; i--) {
          const t = tgTargets[i];
          const dx = x - t.x, dy = y - t.y;
          if (dx*dx + dy*dy < t.r*t.r) {
            tgScore += t.pts;
            document.getElementById('tgScore').textContent = tgScore;
            tgTargets.splice(i, 1);
            playSfx('hit');
            break;
          }
        }
      };
      const start = performance.now();
      function loop() {
        if (!tgActive) return;
        const elapsed = (performance.now() - start) / 1000;
        tgLeft = Math.max(0, 20 - elapsed);
        document.getElementById('tgTime').textContent = Math.ceil(tgLeft);
        if (Math.random() < 0.04) {
          tgTargets.push({
            x: 30 + Math.random() * (W - 60),
            y: -20,
            r: 18 + Math.random() * 14,
            vy: 2 + Math.random() * 3,
            pts: Math.random() < 0.2 ? 5 : 1
          });
        }
        ctx.fillStyle = '#1a1a2e';
        ctx.fillRect(0, 0, W, H);
        tgTargets.forEach(t => {
          t.y += t.vy;
          ctx.beginPath();
          ctx.arc(t.x, t.y, t.r, 0, Math.PI * 2);
          ctx.fillStyle = t.pts > 1 ? '#ffd700' : '#e94560';
          ctx.fill();
        });
        tgTargets = tgTargets.filter(t => t.y < H + 30);
        if (tgLeft <= 0) {
          tgActive = false;
          document.getElementById('tgStartBtn').disabled = false;
          const gain = Math.min(35, Math.floor(tgScore * 0.8));
          coins += gain;
          stats.totalEarned = (stats.totalEarned||0)+gain;
          saveStats(); updateCoin(); updateTitle();
          document.getElementById('tgMsg').textContent = '終了！ +' + gain + 'コイン';
          playSfx('win');
          return;
        }
        tgAnim = requestAnimationFrame(loop);
      }
      tgAnim = requestAnimationFrame(loop);
    }

    // ===== フラッピー =====
    function initFlappyCanvas() {
      const canvas = document.getElementById('flCanvas');
      flCtx = canvas.getContext('2d');
      flW = canvas.width; flH = canvas.height;
    }
    function startFlappy() {
      if (flActive) return;
      flActive = true;
      flScore = 0; flVel = 0;
      flBird = { x: 70, y: flH / 2, r: 16 };
      flPipes = [];
      document.getElementById('flScore').textContent = 0;
      document.getElementById('flMsg').textContent = 'タップで飛ぶ！';
      document.getElementById('flStartBtn').disabled = true;
      const canvas = document.getElementById('flCanvas');
      const flap = (e) => { if (!flActive) return; e.preventDefault(); flVel = -7.5; playSfx('click'); };
      canvas.onclick = flap;
      canvas.ontouchstart = flap;
      let frame = 0;
      function loop() {
        if (!flActive) return;
        flVel += flGravity;
        flBird.y += flVel;
        if (frame % 90 === 0) {
          const gap = 120;
          const top = 40 + Math.random() * (flH - gap - 100);
          flPipes.push({ x: flW, top, gap, passed: false });
        }
        frame++;
        flPipes.forEach(p => { p.x -= 3.2; });
        flPipes = flPipes.filter(p => p.x > -50);
        // 衝突
        let dead = flBird.y < 0 || flBird.y > flH;
        flPipes.forEach(p => {
          if (flBird.x + flBird.r > p.x && flBird.x - flBird.r < p.x + 40) {
            if (flBird.y - flBird.r < p.top || flBird.y + flBird.r > p.top + p.gap) dead = true;
          }
          if (!p.passed && p.x + 40 < flBird.x) {
            p.passed = true;
            flScore++;
            document.getElementById('flScore').textContent = flScore;
            playSfx('good');
          }
        });
        // 描画
        flCtx.fillStyle = '#87CEEB';
        flCtx.fillRect(0, 0, flW, flH);
        flPipes.forEach(p => {
          flCtx.fillStyle = '#00b894';
          flCtx.fillRect(p.x, 0, 40, p.top);
          flCtx.fillRect(p.x, p.top + p.gap, 40, flH - p.top - p.gap);
        });
        flCtx.beginPath();
        flCtx.arc(flBird.x, flBird.y, flBird.r, 0, Math.PI * 2);
        flCtx.fillStyle = '#fdcb6e';
        flCtx.fill();
        flCtx.font = '16px sans-serif';
        flCtx.fillText('🐤', flBird.x - 10, flBird.y + 6);
        if (dead) {
          flActive = false;
          document.getElementById('flStartBtn').disabled = false;
          const gain = Math.min(40, flScore * 4);
          coins += gain;
          stats.totalEarned = (stats.totalEarned||0)+gain;
          if (flScore > (stats.flBest||0)) {
            stats.flBest = flScore;
            document.getElementById('flBest').textContent = flScore;
          }
          saveStats(); updateCoin(); updateTitle();
          document.getElementById('flMsg').textContent = 'クラッシュ！ +' + gain + 'コイン';
          playSfx('lose');
          return;
        }
        flAnim = requestAnimationFrame(loop);
      }
      flAnim = requestAnimationFrame(loop);
    }
    function quitFlappy() {
      flActive = false;
      if (flAnim) cancelAnimationFrame(flAnim);
      showHub();
    }

    // ===== 数数え =====
    function startCount() {
      ctRound = 0; ctScore = 0;
      document.getElementById('ctStartBtn').disabled = true;
      document.getElementById('ctInputArea').style.display = 'none';
      nextCountRound();
    }
    function nextCountRound() {
      ctRound++;
      document.getElementById('ctRound').textContent = ctRound;
      document.getElementById('ctMsg').textContent = '数えろ！';
      document.getElementById('ctInputArea').style.display = 'none';
      const n = 5 + ctRound * 2 + Math.floor(Math.random() * 4);
      ctAnswer = n;
      const emojis = ['⭐','🍎','🔵','💎','🍀','🔥'];
      let html = '';
      for (let i = 0; i < n; i++) html += emojis[Math.floor(Math.random()*emojis.length)] + ' ';
      document.getElementById('ctDisplay').textContent = html;
      const showTime = Math.max(600, 1400 - ctRound * 150);
      setTimeout(() => {
        document.getElementById('ctDisplay').textContent = '？？？';
        document.getElementById('ctMsg').textContent = '何個あった？';
        document.getElementById('ctInputArea').style.display = 'block';
        document.getElementById('ctInput').value = '';
        document.getElementById('ctInput').focus();
      }, showTime);
    }
    function checkCount() {
      const v = parseInt(document.getElementById('ctInput').value, 10);
      if (isNaN(v)) return;
      document.getElementById('ctInputArea').style.display = 'none';
      if (v === ctAnswer) {
        ctScore++;
        document.getElementById('ctMsg').textContent = '正解！';
        document.getElementById('ctMsg').style.color = '#00ff9f';
        playSfx('good');
      } else {
        document.getElementById('ctMsg').textContent = '残念... 正解は ' + ctAnswer;
        document.getElementById('ctMsg').style.color = '#ff6b6b';
        playSfx('miss');
      }
      if (ctRound >= 5) {
        const gain = ctScore * 8;
        coins += gain;
        stats.totalEarned = (stats.totalEarned||0)+gain;
        saveStats(); updateCoin(); updateTitle();
        document.getElementById('ctMsg').textContent = '終了！ ' + ctScore + '/5 正解  +' + gain + 'コイン';
        document.getElementById('ctStartBtn').disabled = false;
        playSfx(ctScore >= 4 ? 'win' : 'hit');
      } else {
        setTimeout(nextCountRound, 900);
      }
    }

    // ===== 計算クイズ =====
    function startMath() {
      if (maActive) return;
      maActive = true; maCorrect = 0;
      document.getElementById('maCorrect').textContent = 0;
      document.getElementById('maTime').textContent = 30;
      document.getElementById('maStartBtn').disabled = true;
      document.getElementById('maMsg').textContent = '';
      nextMathQ();
      let left = 30;
      maTimer = setInterval(() => {
        left--;
        document.getElementById('maTime').textContent = left;
        if (left <= 0) {
          clearInterval(maTimer);
          maActive = false;
          document.getElementById('maStartBtn').disabled = false;
          const gain = maCorrect * 5;
          coins += gain; stats.totalEarned = (stats.totalEarned||0)+gain;
          saveStats(); updateCoin(); updateTitle();
          document.getElementById('maMsg').textContent = '終了！ 正解' + maCorrect + '問 +' + gain + 'コイン';
          document.getElementById('maMsg').style.color = '#ffd700';
          playSfx('win');
        }
      }, 1000);
      document.getElementById('maAns').focus();
    }
    function nextMathQ() {
      maOp = ['+', '-', '×'][Math.floor(Math.random()*3)];
      if (maOp === '+') { maA = 1+Math.floor(Math.random()*50); maB = 1+Math.floor(Math.random()*50); }
      else if (maOp === '-') { maA = 10+Math.floor(Math.random()*40); maB = 1+Math.floor(Math.random()*maA); }
      else { maA = 2+Math.floor(Math.random()*12); maB = 2+Math.floor(Math.random()*12); }
      document.getElementById('maQ').textContent = maA + ' ' + maOp + ' ' + maB + ' = ?';
      document.getElementById('maAns').value = '';
    }
    function checkMath() {
      if (!maActive) return;
      const v = parseInt(document.getElementById('maAns').value, 10);
      let ans = maOp === '+' ? maA+maB : maOp === '-' ? maA-maB : maA*maB;
      if (v === ans) {
        maCorrect++;
        document.getElementById('maCorrect').textContent = maCorrect;
        document.getElementById('maMsg').textContent = '正解！';
        document.getElementById('maMsg').style.color = '#00ff9f';
        playSfx('good');
        nextMathQ();
      } else {
        document.getElementById('maMsg').textContent = '不正解... 正解は ' + ans;
        document.getElementById('maMsg').style.color = '#ff6b6b';
        playSfx('miss');
        nextMathQ();
      }
    }

    // ===== 避けゲー =====
    function startDodge() {
      if (dgActive) return;
      dgActive = true; dgScore = 0; dgObjs = [];
      document.getElementById('dgScore').textContent = 0;
      document.getElementById('dgMsg').textContent = '画面をスワイプで移動';
      document.getElementById('dgStartBtn').disabled = true;
      const canvas = document.getElementById('dgCanvas');
      const ctx = canvas.getContext('2d');
      const W = canvas.width, H = canvas.height;
      dgPlayer = { x: W/2, y: H - 40, r: 18 };
      canvas.onpointermove = (e) => {
        if (!dgActive) return;
        const rect = canvas.getBoundingClientRect();
        dgPlayer.x = Math.max(dgPlayer.r, Math.min(W - dgPlayer.r, (e.clientX - rect.left) * (W/rect.width)));
      };
      const start = performance.now();
      function loop() {
        if (!dgActive) return;
        dgScore = Math.floor((performance.now() - start) / 100);
        document.getElementById('dgScore').textContent = dgScore;
        if (Math.random() < 0.06 + dgScore * 0.0003) {
          dgObjs.push({ x: 20+Math.random()*(W-40), y: -20, r: 12+Math.random()*16, vy: 2.5+Math.random()*2.5+dgScore*0.01 });
        }
        ctx.fillStyle = '#1a1a2e'; ctx.fillRect(0,0,W,H);
        ctx.beginPath(); ctx.arc(dgPlayer.x, dgPlayer.y, dgPlayer.r, 0, Math.PI*2);
        ctx.fillStyle = '#00ff9f'; ctx.fill();
        let hit = false;
        dgObjs.forEach(o => {
          o.y += o.vy;
          ctx.beginPath(); ctx.arc(o.x, o.y, o.r, 0, Math.PI*2);
          ctx.fillStyle = '#e94560'; ctx.fill();
          const dx = o.x-dgPlayer.x, dy = o.y-dgPlayer.y;
          if (dx*dx+dy*dy < (o.r+dgPlayer.r)*(o.r+dgPlayer.r)) hit = true;
        });
        dgObjs = dgObjs.filter(o => o.y < H+30);
        if (hit) {
          dgActive = false;
          document.getElementById('dgStartBtn').disabled = false;
          const gain = Math.min(40, Math.floor(dgScore/3));
          coins += gain; stats.totalEarned = (stats.totalEarned||0)+gain;
          if (dgScore > (stats.dgBest||0)) { stats.dgBest = dgScore; document.getElementById('dgBest').textContent = dgScore; }
          saveStats(); updateCoin(); updateTitle();
          document.getElementById('dgMsg').textContent = '衝突！ +' + gain + 'コイン';
          playSfx('lose');
          return;
        }
        dgAnim = requestAnimationFrame(loop);
      }
      dgAnim = requestAnimationFrame(loop);
    }

    // ===== ポン =====
    function startPong() {
      if (pgActive) return;
      pgActive = true; pgYou = 0; pgCpu = 0;
      document.getElementById('pgYou').textContent = 0;
      document.getElementById('pgCpu').textContent = 0;
      document.getElementById('pgMsg').textContent = '先に5点！';
      document.getElementById('pgStartBtn').disabled = true;
      const canvas = document.getElementById('pgCanvas');
      const ctx = canvas.getContext('2d');
      const W = canvas.width, H = canvas.height;
      pgPad = { x: W/2-35, y: H-20, w: 70, h: 12 };
      pgAi = { x: W/2-35, y: 10, w: 70, h: 12 };
      pgBall = { x: W/2, y: H/2, vx: (Math.random()<0.5?1:-1)*4, vy: 4, r: 8 };
      canvas.onpointermove = (e) => {
        if (!pgActive) return;
        const rect = canvas.getBoundingClientRect();
        pgPad.x = Math.max(0, Math.min(W-pgPad.w, (e.clientX-rect.left)*(W/rect.width)-pgPad.w/2));
      };
      function loop() {
        if (!pgActive) return;
        // AI
        pgAi.x += ((pgBall.x - pgAi.w/2) - pgAi.x) * 0.12;
        pgAi.x = Math.max(0, Math.min(W-pgAi.w, pgAi.x));
        pgBall.x += pgBall.vx; pgBall.y += pgBall.vy;
        if (pgBall.x < pgBall.r || pgBall.x > W-pgBall.r) pgBall.vx *= -1;
        // paddle hits
        if (pgBall.y + pgBall.r > pgPad.y && pgBall.x > pgPad.x && pgBall.x < pgPad.x+pgPad.w && pgBall.vy > 0) {
          pgBall.vy *= -1.05; pgBall.vx += (pgBall.x - (pgPad.x+pgPad.w/2)) * 0.15; playSfx('paddle');
        }
        if (pgBall.y - pgBall.r < pgAi.y+pgAi.h && pgBall.x > pgAi.x && pgBall.x < pgAi.x+pgAi.w && pgBall.vy < 0) {
          pgBall.vy *= -1.05; playSfx('paddle');
        }
        if (pgBall.y > H) {
          pgCpu++; document.getElementById('pgCpu').textContent = pgCpu;
          playSfx('lose');
          if (pgCpu >= 5) { endPong(false); return; }
          pgBall = { x: W/2, y: H/2, vx: (Math.random()<0.5?1:-1)*4, vy: -4, r: 8 };
        }
        if (pgBall.y < 0) {
          pgYou++; document.getElementById('pgYou').textContent = pgYou;
          playSfx('goal');
          if (pgYou >= 5) { endPong(true); return; }
          pgBall = { x: W/2, y: H/2, vx: (Math.random()<0.5?1:-1)*4, vy: 4, r: 8 };
        }
        ctx.fillStyle = '#0a0a1a'; ctx.fillRect(0,0,W,H);
        ctx.fillStyle = '#e94560'; ctx.fillRect(pgPad.x, pgPad.y, pgPad.w, pgPad.h);
        ctx.fillStyle = '#3498db'; ctx.fillRect(pgAi.x, pgAi.y, pgAi.w, pgAi.h);
        ctx.beginPath(); ctx.arc(pgBall.x, pgBall.y, pgBall.r, 0, Math.PI*2); ctx.fillStyle = '#fff'; ctx.fill();
        pgAnim = requestAnimationFrame(loop);
      }
      function endPong(won) {
        pgActive = false;
        document.getElementById('pgStartBtn').disabled = false;
        if (won) {
          const gain = 35;
          coins += gain; stats.totalEarned = (stats.totalEarned||0)+gain;
          document.getElementById('pgMsg').textContent = '勝利！ +' + gain + 'コイン';
          playSfx('win');
        } else {
          document.getElementById('pgMsg').textContent = '敗北...';
          playSfx('lose');
        }
        saveStats(); updateCoin(); updateTitle();
      }
      pgAnim = requestAnimationFrame(loop);
    }

    // ===== スネーク =====
    function snakeDir(dx, dy) {
      if (!snActive) return;
      if (snDir.x + dx === 0 && snDir.y + dy === 0) return;
      snDir = { x: dx, y: dy };
    }
    function startSnake() {
      if (snActive) return;
      snActive = true; snScore = 0;
      snSnake = [{x:7,y:7},{x:6,y:7},{x:5,y:7}];
      snDir = {x:1,y:0};
      placeSnakeFood();
      document.getElementById('snScore').textContent = 0;
      document.getElementById('snMsg').textContent = '矢印で操作';
      document.getElementById('snStartBtn').disabled = true;
      const canvas = document.getElementById('snCanvas');
      const ctx = canvas.getContext('2d');
      const cell = 20, cols = 15, rows = 15;
      if (snTimer) clearInterval(snTimer);
      snTimer = setInterval(() => {
        if (!snActive) return;
        const head = { x: snSnake[0].x + snDir.x, y: snSnake[0].y + snDir.y };
        if (head.x < 0 || head.x >= cols || head.y < 0 || head.y >= rows || snSnake.some(s => s.x===head.x && s.y===head.y)) {
          snActive = false; clearInterval(snTimer);
          document.getElementById('snStartBtn').disabled = false;
          const gain = Math.min(40, snScore * 3);
          coins += gain; stats.totalEarned = (stats.totalEarned||0)+gain;
          if (snScore > (stats.snBest||0)) { stats.snBest = snScore; document.getElementById('snBest').textContent = snScore; }
          saveStats(); updateCoin(); updateTitle();
          document.getElementById('snMsg').textContent = 'ゲームオーバー +' + gain + 'コイン';
          playSfx('lose');
          return;
        }
        snSnake.unshift(head);
        if (head.x === snFood.x && head.y === snFood.y) {
          snScore++; document.getElementById('snScore').textContent = snScore;
          playSfx('good'); placeSnakeFood();
        } else snSnake.pop();
        ctx.fillStyle = '#1a1a2e'; ctx.fillRect(0,0,300,300);
        ctx.fillStyle = '#e94560';
        ctx.fillRect(snFood.x*cell, snFood.y*cell, cell-1, cell-1);
        snSnake.forEach((s,i) => {
          ctx.fillStyle = i===0 ? '#00ff9f' : '#00b894';
          ctx.fillRect(s.x*cell, s.y*cell, cell-1, cell-1);
        });
      }, 140);
    }
    function placeSnakeFood() {
      do {
        snFood = { x: Math.floor(Math.random()*15), y: Math.floor(Math.random()*15) };
      } while (snSnake.some(s => s.x===snFood.x && s.y===snFood.y));
    }

    // ===== 数字記憶 =====
    function startNumMem() {
      nmLevel = 1; nmPlaying = true;
      document.getElementById('nmLevel').textContent = 1;
      document.getElementById('nmStartBtn').disabled = true;
      document.getElementById('nmInputArea').style.display = 'none';
      nextNumMem();
    }
    function nextNumMem() {
      let s = '';
      for (let i = 0; i < nmLevel + 2; i++) s += Math.floor(Math.random()*10);
      nmAnswer = s;
      document.getElementById('nmDisplay').textContent = s;
      document.getElementById('nmMsg').textContent = '覚えて...';
      document.getElementById('nmInputArea').style.display = 'none';
      const show = Math.min(2500, 800 + nmLevel * 300);
      setTimeout(() => {
        document.getElementById('nmDisplay').textContent = '？？？';
        document.getElementById('nmMsg').textContent = '入力してね';
        document.getElementById('nmInputArea').style.display = 'block';
        document.getElementById('nmInput').value = '';
        document.getElementById('nmInput').focus();
      }, show);
    }
    function checkNumMem() {
      if (!nmPlaying) return;
      const v = (document.getElementById('nmInput').value || '').replace(/\s/g,'');
      document.getElementById('nmInputArea').style.display = 'none';
      if (v === nmAnswer) {
        const gain = 4 + nmLevel * 2;
        coins += gain; stats.totalEarned = (stats.totalEarned||0)+gain;
        if (nmLevel > (stats.nmBest||0)) { stats.nmBest = nmLevel; document.getElementById('nmBest').textContent = nmLevel; }
        saveStats(); updateCoin(); updateTitle();
        document.getElementById('nmMsg').textContent = '正解！ +' + gain + 'コイン';
        document.getElementById('nmMsg').style.color = '#00ff9f';
        playSfx('good');
        nmLevel++;
        document.getElementById('nmLevel').textContent = nmLevel;
        setTimeout(nextNumMem, 700);
      } else {
        nmPlaying = false;
        document.getElementById('nmStartBtn').disabled = false;
        document.getElementById('nmMsg').textContent = 'ミス！ 正解は ' + nmAnswer;
        document.getElementById('nmMsg').style.color = '#ff6b6b';
        playSfx('lose');
      }
    }

    function fitAllCanvases() {
      const vw = window.innerWidth;
      const vh = window.innerHeight;
      const maxW = Math.min(vw - 10, 420);
      // ヘッダー（コイン・称号・タイトル・情報バー）の概算
      const chromeH = 120;
      const availH = Math.max(160, vh - chromeH);

      document.querySelectorAll('.screen').forEach(s => {
        s.style.maxWidth = maxW + 'px';
      });

      document.querySelectorAll('canvas').forEach(c => {
        const ratio = c.height / (c.width || 1);
        let w = maxW;
        let h = w * ratio;
        if (h > availH * 0.75) {
          h = availH * 0.75;
          w = h / ratio;
        }
        c.style.width = Math.floor(w) + 'px';
        c.style.height = Math.floor(h) + 'px';
      });

      const grid = document.getElementById('moleGrid');
      if (grid) {
        // 縦スクロールなしで収めるため穴を小さめに
        const side = Math.min(maxW * 0.72, availH * 0.48, 260);
        grid.style.width = Math.floor(side) + 'px';
      }
    }

    function init() {
      unlocked.forEach(id => { if (GAMES[id]) GAMES[id].unlocked = true; });
      if (stats.rBest) rBest = stats.rBest;
      fitAllCanvases();
      window.addEventListener('resize', fitAllCanvases);
      window.addEventListener('orientationchange', () => setTimeout(fitAllCanvases, 200));
      updateCoin();
      updateTitle();
      renderHub();
      renderShop();
      createMoleGrid();
      document.querySelectorAll('.diff-btn').forEach(btn => {
        btn.onclick = () => {
          document.querySelectorAll('.diff-btn').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          currentDiff = btn.dataset.diff;
        };
      });
      // ページを閉じる・更新する直前にも必ず保存
      window.addEventListener('beforeunload', () => {
        localStorage.setItem('miniCoins', coins);
        localStorage.setItem('miniUnlocked', JSON.stringify(unlocked));
        localStorage.setItem('miniStats', JSON.stringify(stats));
        localStorage.setItem('miniTitle', currentTitle);
        if (rBest) localStorage.setItem('rBest', rBest);
      });
    }

    function updateCoin() {
      document.getElementById('coinDisplay').textContent = coins;
      localStorage.setItem('miniCoins', coins);
    }

    function saveStats() {
      localStorage.setItem('miniStats', JSON.stringify(stats));
    }

    function saveUnlocked() {
      localStorage.setItem('miniUnlocked', JSON.stringify(unlocked));
    }

    function updateTitle() {
      // 条件を満たす中で一番後ろの称号を採用
      let best = TITLES[0];
      TITLES.forEach(t => {
        if (t.cond()) best = t;
      });
      currentTitle = best.id;
      localStorage.setItem('miniTitle', currentTitle);
      document.getElementById('titleDisplay').textContent = best.name;
    }

    function showTitles() {
      const list = document.getElementById('titleList');
      list.innerHTML = '';
      TITLES.forEach(t => {
        const got = t.cond();
        const card = document.createElement('div');
        card.className = 'game-card' + (got ? '' : ' locked');
        card.innerHTML = `
          <div class="info">
            <div class="title">${got ? '✅ ' : '🔒 '}${t.name}</div>
            <div class="desc">${got ? '獲得済み' : '未獲得'}</div>
          </div>
        `;
        list.appendChild(card);
      });
      showScreen('titleScreen');
    }

    function showScreen(id) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
      document.getElementById('mainTitle').textContent =
        id === 'hubScreen' ? '🎮 ミニゲーム広場' :
        id === 'shopScreen' ? '🛒 ショップ' :
        id === 'titleScreen' ? '🏆 称号一覧' :
        (GAMES[id.replace('Screen','')] || {}).name || 'ミニゲーム';
    }

    function showHub() {
      if (moleActive) quitMole(true);
      document.getElementById('moleStartOverlay').classList.add('hidden');
      document.getElementById('moleEndOverlay').classList.add('hidden');
      clearTimeout(rTimeout);
      tRunning = false;
      if (tAnim) cancelAnimationFrame(tAnim);
      if (ahActive) quitAirHockey(true);
      if (ryActive) quitRhythm(true);
      flActive = false; if (flAnim) cancelAnimationFrame(flAnim);
      tgActive = false; if (tgAnim) cancelAnimationFrame(tgAnim);
      dgActive = false; if (dgAnim) cancelAnimationFrame(dgAnim);
      pgActive = false; if (pgAnim) cancelAnimationFrame(pgAnim);
      snActive = false; if (snTimer) clearInterval(snTimer);
      maActive = false; if (maTimer) clearInterval(maTimer);
      swRunning = false;
      leaveOnline();
      showScreen('hubScreen');
      renderHub();
    }

    function showShop() {
      showScreen('shopScreen');
      renderShop();
    }

    function renderHub() {
      const list = document.getElementById('hubList');
      list.innerHTML = '';
      Object.values(GAMES)
        .filter(g => g.unlocked)
        .sort((a, b) => a.price - b.price)
        .forEach(g => {
          const card = document.createElement('div');
          card.className = 'game-card';
          card.innerHTML = `
            <div class="info">
              <div class="title">${g.name}</div>
              <div class="desc">${g.desc}</div>
            </div>
            <button class="btn" style="padding:8px 16px; font-size:0.9rem;" onclick="openGame('${g.id}')">遊ぶ</button>
          `;
          list.appendChild(card);
        });
    }

    function renderShop() {
      const list = document.getElementById('shopList');
      list.innerHTML = '';
      Object.values(GAMES)
        .filter(g => g.price > 0)
        .sort((a, b) => a.price - b.price)
        .forEach(g => {
          const card = document.createElement('div');
          card.className = 'game-card' + (g.unlocked ? ' locked' : '');
          const btn = g.unlocked
            ? `<button class="btn secondary" style="padding:8px 14px;font-size:0.85rem;" disabled>購入済み</button>`
            : `<button class="btn gold" style="padding:8px 14px;font-size:0.85rem;" onclick="buyGame('${g.id}')">${g.price} 💰</button>`;
          card.innerHTML = `
            <div class="info">
              <div class="title">${g.name}</div>
              <div class="desc">${g.desc} · ${g.price}💰</div>
            </div>
            ${btn}
          `;
          list.appendChild(card);
        });
    }

    function buyGame(id) {
      const g = GAMES[id];
      if (!g || g.unlocked) return;
      if (coins < g.price) {
        alert('コインが足りないよ！モグラ叩きで稼ごう');
        return;
      }
      coins -= g.price;
      g.unlocked = true;
      unlocked.push(id);
      updateCoin();
      saveUnlocked();
      updateTitle();
      renderShop();
      renderHub();
      playSfx('coin');
      alert(g.name + ' を購入した！\nハブから遊べるようになったよ');
    }

    function openGame(id) {
      if (id === 'mole') {
        document.getElementById('moleStartOverlay').classList.remove('hidden');
      } else if (id === 'janken') {
        jWin = jLose = jDraw = 0;
        document.getElementById('jWin').textContent = 0;
        document.getElementById('jLose').textContent = 0;
        document.getElementById('jDraw').textContent = 0;
        document.getElementById('cpuHand').textContent = '❓';
        document.getElementById('jResult').textContent = '';
        showScreen('jankenScreen');
      } else if (id === 'guess') {
        startGuess();
        showScreen('guessScreen');
      } else if (id === 'memory') {
        startMemory();
        showScreen('memoryScreen');
      } else if (id === 'reaction') {
        document.getElementById('rBest').textContent = rBest ? rBest + 'ms' : '---';
        document.getElementById('rCurrent').textContent = '---';
        startReaction();
        showScreen('reactionScreen');
      } else if (id === 'clicker') {
        document.getElementById('cBest').textContent = stats.maxClickScore || 0;
        document.getElementById('cScore').textContent = 0;
        document.getElementById('cTime').textContent = '5.0';
        document.getElementById('cMsg').textContent = '';
        document.getElementById('clickBtn').disabled = true;
        document.getElementById('clickBtn').textContent = 'スタートで開始';
        showScreen('clickerScreen');
      } else if (id === 'highlow') {
        hlStreak = 0;
        hlCard = Math.floor(Math.random() * 13) + 1;
        document.getElementById('hlStreak').textContent = 0;
        document.getElementById('hlCard').textContent = hlCard;
        document.getElementById('hlResult').textContent = '';
        showScreen('highlowScreen');
      } else if (id === 'timing') {
        tSuccess = 0; tStreak = 0;
        document.getElementById('tSuccess').textContent = 0;
        document.getElementById('tStreak').textContent = 0;
        document.getElementById('tMsg').textContent = '';
        startTiming();
        showScreen('timingScreen');
      } else if (id === 'dice') {
        dWin = 0; dLose = 0;
        document.getElementById('dWin').textContent = 0;
        document.getElementById('dLose').textContent = 0;
        document.getElementById('dPlayer').textContent = '🎲';
        document.getElementById('dCpu').textContent = '🎲';
        document.getElementById('dResult').textContent = '';
        showScreen('diceScreen');
      } else if (id === 'slot') {
        document.getElementById('s1').textContent = '❓';
        document.getElementById('s2').textContent = '❓';
        document.getElementById('s3').textContent = '❓';
        document.getElementById('sResult').textContent = '';
        document.getElementById('sSpinBtn').disabled = false;
        showScreen('slotScreen');
      } else if (id === 'airhockey') {
        document.getElementById('ahYou').textContent = '0';
        document.getElementById('ahCpu').textContent = '0';
        document.getElementById('ahMsg').textContent = 'スタートを押してね';
        document.getElementById('ahStartBtn').disabled = false;
        showScreen('airhockeyScreen');
        initAirHockeyCanvas();
      } else if (id === 'rhythm') {
        document.getElementById('ryScore').textContent = '0';
        document.getElementById('ryCombo').textContent = '0';
        document.getElementById('ryMsg').textContent = 'スタートを押してね';
        document.getElementById('ryStartBtn').disabled = false;
        showScreen('rhythmScreen');
        initRhythmCanvas();
      } else if (id === 'stopwatch') {
        swRunning = false; swStart = 0;
        document.getElementById('swDisplay').textContent = '0.00';
        document.getElementById('swMsg').textContent = '5.00秒ぴったりを目指せ！';
        document.getElementById('swBtn').textContent = 'スタート';
        showScreen('stopwatchScreen');
      } else if (id === 'simon') {
        siSeq = []; siIdx = 0; siPlaying = false;
        document.getElementById('siLevel').textContent = 1;
        document.getElementById('siBest').textContent = stats.siBest || 0;
        document.getElementById('siMsg').textContent = 'スタートを押してね';
        showScreen('simonScreen');
      } else if (id === 'target') {
        document.getElementById('tgScore').textContent = 0;
        document.getElementById('tgTime').textContent = 20;
        document.getElementById('tgMsg').textContent = 'スタートを押してね';
        document.getElementById('tgStartBtn').disabled = false;
        showScreen('targetScreen');
      } else if (id === 'flappy') {
        document.getElementById('flScore').textContent = 0;
        document.getElementById('flBest').textContent = stats.flBest || 0;
        document.getElementById('flMsg').textContent = 'スタートを押してね';
        document.getElementById('flStartBtn').disabled = false;
        showScreen('flappyScreen');
        initFlappyCanvas();
      } else if (id === 'count') {
        document.getElementById('ctRound').textContent = '1';
        document.getElementById('ctDisplay').textContent = '';
        document.getElementById('ctMsg').textContent = '一瞬表示される絵文字を数えよう';
        document.getElementById('ctInputArea').style.display = 'none';
        document.getElementById('ctStartBtn').disabled = false;
        showScreen('countScreen');
      } else if (id === 'math') {
        document.getElementById('maCorrect').textContent = 0;
        document.getElementById('maTime').textContent = 30;
        document.getElementById('maQ').textContent = '?';
        document.getElementById('maMsg').textContent = '';
        document.getElementById('maStartBtn').disabled = false;
        showScreen('mathScreen');
      } else if (id === 'dodge') {
        document.getElementById('dgScore').textContent = 0;
        document.getElementById('dgBest').textContent = stats.dgBest || 0;
        document.getElementById('dgMsg').textContent = '左右に動かして避けろ';
        document.getElementById('dgStartBtn').disabled = false;
        showScreen('dodgeScreen');
      } else if (id === 'pong') {
        document.getElementById('pgYou').textContent = 0;
        document.getElementById('pgCpu').textContent = 0;
        document.getElementById('pgMsg').textContent = 'スタートを押してね';
        document.getElementById('pgStartBtn').disabled = false;
        showScreen('pongScreen');
      } else if (id === 'snake') {
        document.getElementById('snScore').textContent = 0;
        document.getElementById('snBest').textContent = stats.snBest || 0;
        document.getElementById('snMsg').textContent = 'スタートを押してね';
        document.getElementById('snStartBtn').disabled = false;
        showScreen('snakeScreen');
      } else if (id === 'nummem') {
        document.getElementById('nmLevel').textContent = 1;
        document.getElementById('nmBest').textContent = stats.nmBest || 0;
        document.getElementById('nmDisplay').textContent = '';
        document.getElementById('nmMsg').textContent = '数字を覚えて入力しよう';
        document.getElementById('nmInputArea').style.display = 'none';
        document.getElementById('nmStartBtn').disabled = false;
        showScreen('nummemScreen');
      }
    }

    function createMoleGrid() {
      const grid = document.getElementById('moleGrid');
      grid.innerHTML = '';
      holes.length = 0;
      for (let i = 0; i < 9; i++) {
        const hole = document.createElement('div');
        hole.className = 'hole';
        const mole = document.createElement('div');
        mole.className = 'mole';
        mole.textContent = '🐹';
        hole.appendChild(mole);
        hole.addEventListener('click', () => hitMole(i));
        hole.addEventListener('touchstart', e => { e.preventDefault(); hitMole(i); }, { passive: false });
        grid.appendChild(hole);
        holes.push({ hole, mole });
      }
    }

    function startMole() {
      document.getElementById('moleStartOverlay').classList.add('hidden');
      document.getElementById('moleEndOverlay').classList.add('hidden');
      showScreen('moleScreen');
      mScore = 0; mTime = 30; mCombo = 0; mMaxCombo = 0;
      document.getElementById('mScore').textContent = 0;
      document.getElementById('mTime').textContent = 30;
      document.getElementById('mCombo').textContent = 0;
      document.getElementById('msg').textContent = '';
      document.getElementById('comboDisplay').classList.remove('show');
      moleActive = true;
      currentIdx = null;
      moleTimer = setInterval(() => {
        mTime--;
        document.getElementById('mTime').textContent = mTime;
        if (mTime <= 0) endMole();
      }, 1000);
      showNextMole();
    }

    function showNextMole() {
      if (!moleActive) return;
      if (currentIdx !== null) holes[currentIdx].mole.classList.remove('up');
      let idx;
      do { idx = Math.floor(Math.random() * 9); } while (idx === currentIdx);
      currentIdx = idx;
      const mole = holes[idx].mole;
      mole.classList.remove('hit', 'bomb-hit', 'time-hit');
      const d = DIFF[currentDiff];
      const r = Math.random();
      if (r < d.bomb) { currentType = 'bomb'; mole.textContent = '💣'; }
      else if (r < d.bomb + d.time) { currentType = 'time'; mole.textContent = '⏰'; }
      else { currentType = 'mole'; mole.textContent = '🐹'; }
      mole.classList.add('up');
      const appear = d.appear + Math.random() * 180 - 90;
      moleTimeout = setTimeout(() => {
        if (moleActive && currentIdx === idx) {
          mole.classList.remove('up');
          if (currentType === 'mole') resetCombo();
          setTimeout(showNextMole, d.min + Math.random() * (d.max - d.min));
        }
      }, appear);
    }

    function hitMole(i) {
      if (!moleActive || currentIdx !== i) return;
      const mole = holes[i].mole;
      if (!mole.classList.contains('up')) return;
      clearTimeout(moleTimeout);
      mole.classList.remove('up');
      if (currentType === 'mole') {
        mole.classList.add('hit');
        playSfx('hit');
        mCombo++;
        if (mCombo > mMaxCombo) mMaxCombo = mCombo;
        let mult = mCombo >= 10 ? 3 : mCombo >= 5 ? 2 : 1;
        mScore += mult;
        document.getElementById('mScore').textContent = mScore;
        document.getElementById('mCombo').textContent = mCombo;
        if (mCombo >= 2) {
          const cd = document.getElementById('comboDisplay');
          cd.textContent = 'COMBO x' + mCombo + '!' + (mult > 1 ? ' (+' + mult + ')' : '');
          cd.classList.add('show');
          setTimeout(() => cd.classList.remove('show'), 600);
        }
        document.getElementById('msg').textContent = mCombo >= 10 ? 'ヤバい！' : mCombo >= 5 ? 'ナイスコンボ！' : 'ナイス！';
        document.getElementById('msg').style.color = '#ffd700';
        floatText(holes[i].hole, '+' + mult, '#00ff9f');
      } else if (currentType === 'bomb') {
        mole.classList.add('bomb-hit');
        playSfx('bomb');
        mScore = Math.max(0, mScore - 5);
        document.getElementById('mScore').textContent = mScore;
        resetCombo();
        document.getElementById('msg').textContent = '💥 爆弾！ -5点';
        document.getElementById('msg').style.color = '#ff6b6b';
        document.body.classList.add('shake');
        setTimeout(() => document.body.classList.remove('shake'), 400);
        floatText(holes[i].hole, '-5', '#ff6b6b');
      } else {
        mole.classList.add('time-hit');
        playSfx('time');
        mTime += 5;
        document.getElementById('mTime').textContent = mTime;
        document.getElementById('msg').textContent = '⏰ +5秒！';
        document.getElementById('msg').style.color = '#00ff9f';
        floatText(holes[i].hole, '+5秒', '#00ff9f');
      }
      setTimeout(() => {
        mole.classList.remove('hit', 'bomb-hit', 'time-hit');
        if (moleActive) setTimeout(showNextMole, 180 + Math.random() * 250);
      }, 320);
    }

    function resetCombo() {
      if (mCombo > 0) {
        mCombo = 0;
        document.getElementById('mCombo').textContent = 0;
        document.getElementById('comboDisplay').classList.remove('show');
      }
    }

    function floatText(parent, text, color) {
      const el = document.createElement('div');
      el.className = 'floating-text';
      el.textContent = text;
      el.style.color = color;
      el.style.left = '50%'; el.style.top = '30%';
      el.style.transform = 'translateX(-50%)';
      parent.style.position = 'relative';
      parent.appendChild(el);
      setTimeout(() => el.remove(), 800);
    }

    function endMole() {
      moleActive = false;
      clearInterval(moleTimer);
      clearTimeout(moleTimeout);
      if (currentIdx !== null) holes[currentIdx].mole.classList.remove('up');
      // 難易度別倍率：かんたん=1倍 / ふつう=1.5倍 / むずかしい=2倍
      const mult = currentDiff === 'easy' ? 1 : currentDiff === 'hard' ? 2 : 1.5;
      const earned = Math.floor(mScore * mult) + mMaxCombo * 2;
      if (!window._onlineScoreGame) {
        coins += earned;
        stats.totalEarned = (stats.totalEarned || 0) + earned;
        if (mScore > (stats.maxMoleScore || 0)) stats.maxMoleScore = mScore;
        if (mMaxCombo > (stats.maxComboEver || 0)) stats.maxComboEver = mMaxCombo;
        saveStats();
        updateCoin();
        updateTitle();
      }
      const multLabel = currentDiff === 'easy' ? '（かんたん：1倍）' : currentDiff === 'hard' ? '（むずかしい：2倍）' : '（ふつう：1.5倍）';
      document.getElementById('moleEndText').innerHTML =
        'スコア: <strong style="color:#00ff9f;font-size:1.5rem">' + mScore + '</strong><br>' +
        '最大コンボ: <strong style="color:#ff9f43">' + mMaxCombo + '</strong><br>' +
        (window._onlineScoreGame
          ? '<span style="color:#ffd700;font-size:1.1rem;">対戦モード（コイン変動なし）</span>'
          : '<span style="color:#ffd700;font-size:1.2rem;">+' + earned + ' コイン獲得！</span>') +
        '<br><span style="font-size:0.85rem;opacity:0.8;">' + multLabel + '</span>';
      document.getElementById('moleEndOverlay').classList.remove('hidden');
      if (window._onlineScoreGame) reportOnlineScore(mScore);
    }

    function quitMole(silent) {
      moleActive = false;
      clearInterval(moleTimer);
      clearTimeout(moleTimeout);
      if (currentIdx !== null) holes[currentIdx].mole.classList.remove('up');
      document.getElementById('moleStartOverlay').classList.add('hidden');
      document.getElementById('moleEndOverlay').classList.add('hidden');
      if (!silent) showHub();
    }

    function playJanken(player) {
      if (window._onlineJanken) {
        playOnlineJanken(player);
        return;
      }
      const hands = { rock: '✊', scissors: '✌️', paper: '🖐️' };
      const keys = ['rock', 'scissors', 'paper'];
      const cpu = keys[Math.floor(Math.random() * 3)];
      document.getElementById('cpuHand').textContent = hands[cpu];
      let result = '';
      if (player === cpu) {
        result = 'あいこ！';
        jDraw++;
        document.getElementById('jDraw').textContent = jDraw;
      } else if (
        (player === 'rock' && cpu === 'scissors') ||
        (player === 'scissors' && cpu === 'paper') ||
        (player === 'paper' && cpu === 'rock')
      ) {
        result = '勝ち！ +8コイン';
        jWin++;
        document.getElementById('jWin').textContent = jWin;
        coins += 8;
        updateCoin();
        playSfx('win');
      } else {
        result = '負け... -8コイン';
        jLose++;
        document.getElementById('jLose').textContent = jLose;
        coins = Math.max(0, coins - 8);
        updateCoin();
        playSfx('lose');
      }
      document.getElementById('jResult').textContent = result;
      document.getElementById('jResult').style.color = result.includes('勝ち') ? '#00ff9f' : result.includes('あいこ') ? '#ffd700' : '#ff6b6b';
    }

    function startGuess() {
      secret = Math.floor(Math.random() * 100) + 1;
      gLeft = 7;
      gLow = 1;
      gHigh = 100;
      document.getElementById('gLeft').textContent = gLeft;
      document.getElementById('gRange').textContent = '1〜100';
      document.getElementById('gHint').textContent = '1〜100の数字を当ててね！';
      document.getElementById('gHint').style.color = '#ffd700';
      const input = document.getElementById('gInput');
      input.value = '';
      input.disabled = false;
      input.min = 1;
      input.max = 100;
    }

    function checkGuess() {
      const input = document.getElementById('gInput');
      const val = parseInt(input.value);
      if (isNaN(val) || val < gLow || val > gHigh) {
        document.getElementById('gHint').textContent = gLow + '〜' + gHigh + ' の数字を入れてね';
        return;
      }
      gLeft--;
      document.getElementById('gLeft').textContent = gLeft;
      if (val === secret) {
        const bonus = gLeft * 5 + 20;
        coins += bonus;
        updateCoin();
        document.getElementById('gHint').textContent = '正解！ ' + bonus + 'コインGET！';
        document.getElementById('gHint').style.color = '#00ff9f';
        document.getElementById('gRange').textContent = secret + '（正解）';
        input.disabled = true;
        playSfx('win');
        setTimeout(() => { if (confirm('もう一回やる？')) startGuess(); else showHub(); }, 800);
      } else if (gLeft <= 0) {
        document.getElementById('gHint').textContent = '残念...正解は ' + secret + ' でした';
        document.getElementById('gHint').style.color = '#ff6b6b';
        document.getElementById('gRange').textContent = secret + '（正解）';
        input.disabled = true;
        setTimeout(() => { if (confirm('もう一回やる？')) startGuess(); else showHub(); }, 1000);
      } else {
        if (val < secret) {
          // もっと大きい → 下限を val+1 に上げる（1〜val は消える）
          gLow = val + 1;
          document.getElementById('gHint').textContent = 'もっと大きいよ ↑';
        } else {
          // もっと小さい → 上限を val-1 に下げる（val〜100 は消える）
          gHigh = val - 1;
          document.getElementById('gHint').textContent = 'もっと小さいよ ↓';
        }
        document.getElementById('gHint').style.color = '#ffd700';
        document.getElementById('gRange').textContent = gLow + '〜' + gHigh;
        input.min = gLow;
        input.max = gHigh;
        input.value = '';
      }
    }

    function startMemory() {
      const emojis = ['🐶','🐱','🐼','🦊','🐸','🐵','🦄','🐙'];
      memCards = [...emojis, ...emojis].sort(() => Math.random() - 0.5);
      flipped = [];
      memMoves = 0;
      memPairs = 0;
      canFlip = true;
      document.getElementById('memMoves').textContent = 0;
      document.getElementById('memPairs').textContent = '0';
      const grid = document.getElementById('memoryGrid');
      grid.innerHTML = '';
      memCards.forEach((emoji, i) => {
        const card = document.createElement('div');
        card.className = 'card';
        card.dataset.idx = i;
        card.textContent = '';
        card.onclick = () => flipCard(i, card);
        grid.appendChild(card);
      });
    }

    function flipCard(i, el) {
      if (!canFlip || el.classList.contains('flipped') || el.classList.contains('matched')) return;
      el.classList.add('flipped');
      el.textContent = memCards[i];
      flipped.push({ i, el });
      if (flipped.length === 2) {
        canFlip = false;
        memMoves++;
        document.getElementById('memMoves').textContent = memMoves;
        const [a, b] = flipped;
        if (memCards[a.i] === memCards[b.i]) {
          a.el.classList.add('matched');
          b.el.classList.add('matched');
          memPairs++;
          document.getElementById('memPairs').textContent = memPairs;
          flipped = [];
          canFlip = true;
          playSfx('match');
          if (memPairs === 8) {
            const bonus = Math.max(10, 80 - memMoves * 2);
            coins += bonus;
            updateCoin();
            playSfx('win');
            setTimeout(() => {
              alert('クリア！ ' + bonus + 'コインGET！');
              if (confirm('もう一回？')) startMemory();
              else showHub();
            }, 400);
          }
        } else {
          setTimeout(() => {
            a.el.classList.remove('flipped');
            b.el.classList.remove('flipped');
            a.el.textContent = '';
            b.el.textContent = '';
            flipped = [];
            canFlip = true;
          }, 700);
        }
      }
    }

    function startReaction() {
      clearTimeout(rTimeout);
      rState = 'wait';
      const box = document.getElementById('reactionBox');
      box.className = 'reaction-box wait';
      box.innerHTML = '赤い画面を待って...<br>緑になったらすぐタップ！';
      const delay = 1500 + Math.random() * 3000;
      rTimeout = setTimeout(() => {
        rState = 'ready';
        rStart = performance.now();
        box.className = 'reaction-box ready';
        box.textContent = '今だ！ タップ！！';
      }, delay);
    }

    function reactionClick() {
      const box = document.getElementById('reactionBox');
      if (rState === 'wait') {
        clearTimeout(rTimeout);
        rState = 'idle';
        box.className = 'reaction-box result';
        box.textContent = 'フライング！早すぎるよ';
        return;
      }
      if (rState !== 'ready') return;
      const ms = Math.round(performance.now() - rStart);
      rState = 'idle';
      box.className = 'reaction-box result';
      box.innerHTML = ms + ' ms<br>' + (ms < 200 ? '神反応！' : ms < 300 ? '速い！' : ms < 400 ? '普通' : 'もうちょい');
      document.getElementById('rCurrent').textContent = ms + 'ms';
      if (!window._onlineScoreGame) {
        if (!rBest || ms < rBest) {
          rBest = ms;
          stats.rBest = rBest;
          localStorage.setItem('rBest', rBest);
          saveStats();
          document.getElementById('rBest').textContent = rBest + 'ms';
          coins += 15;
          updateCoin();
          updateTitle();
          box.innerHTML += '<br><span style="color:#ffd700">新記録！+15コイン</span>';
        } else if (ms < 250) {
          coins += 5;
          updateCoin();
        }
      }
      if (window._onlineScoreGame) reportOnlineScore(ms);
    }

    // ===== 連打チャレンジ =====
    function startClicker() {
      if (clickActive) return;
      clickActive = true;
      clickScore = 0;
      clickLeft = 5.0;
      document.getElementById('cScore').textContent = 0;
      document.getElementById('cTime').textContent = '5.0';
      document.getElementById('cMsg').textContent = '連打せよ！！';
      const btn = document.getElementById('clickBtn');
      btn.disabled = false;
      btn.textContent = 'タップ！';
      const start = performance.now();
      clickTimer = setInterval(() => {
        const elapsed = (performance.now() - start) / 1000;
        clickLeft = Math.max(0, 5 - elapsed);
        document.getElementById('cTime').textContent = clickLeft.toFixed(1);
        if (clickLeft <= 0) {
          clearInterval(clickTimer);
          clickActive = false;
          btn.disabled = true;
          btn.textContent = '終了';
          const earned = Math.floor(clickScore * 1.2);
          if (!window._onlineScoreGame) {
            coins += earned;
            stats.totalEarned = (stats.totalEarned || 0) + earned;
            if (clickScore > (stats.maxClickScore || 0)) {
              stats.maxClickScore = clickScore;
              document.getElementById('cBest').textContent = clickScore;
            }
            saveStats();
            updateCoin();
            updateTitle();
            document.getElementById('cMsg').textContent = '終了！ +' + earned + 'コイン';
          } else {
            document.getElementById('cMsg').textContent = '終了！ スコア ' + clickScore + '（対戦・コインなし）';
          }
          if (window._onlineScoreGame) reportOnlineScore(clickScore);
        }
      }, 50);
    }

    function doClick() {
      if (!clickActive) return;
      clickScore++;
      document.getElementById('cScore').textContent = clickScore;
      playSfx('click');
    }

    // ===== ハイ＆ロー =====
    function playHighLow(choice) {
      if (window._onlineHighLow) {
        if (myOnlineChoice) return;
        myOnlineChoice = choice;
        if (conn) conn.send({ type: 'highlow', phase: 'choice', choice: choice });
        document.getElementById('hlResult').textContent = '相手の選択を待っています...';
        document.getElementById('hlResult').style.color = '#ffd700';
        tryResolveOnlineHighLow();
        return;
      }
      if (coins < 10) {
        document.getElementById('hlResult').textContent = 'コインが足りないよ';
        document.getElementById('hlResult').style.color = '#ff6b6b';
        return;
      }
      const next = Math.floor(Math.random() * 13) + 1;
      let win = false;
      if (choice === 'high' && next > hlCard) win = true;
      if (choice === 'low' && next < hlCard) win = true;
      if (next === hlCard) {
        document.getElementById('hlResult').textContent = '同じ数字！引き分け';
        document.getElementById('hlResult').style.color = '#ffd700';
      } else if (win) {
        hlStreak++;
        const gain = 10 + hlStreak * 2;
        coins += gain;
        stats.totalEarned = (stats.totalEarned || 0) + gain;
        document.getElementById('hlResult').textContent = '勝ち！ +' + gain + 'コイン (連勝' + hlStreak + ')';
        document.getElementById('hlResult').style.color = '#00ff9f';
        document.getElementById('hlStreak').textContent = hlStreak;
        playSfx('win');
      } else {
        hlStreak = 0;
        coins = Math.max(0, coins - 10);
        document.getElementById('hlResult').textContent = '負け... -10コイン';
        document.getElementById('hlResult').style.color = '#ff6b6b';
        document.getElementById('hlStreak').textContent = 0;
        playSfx('lose');
      }
      hlCard = next;
      document.getElementById('hlCard').textContent = hlCard;
      saveStats();
      updateCoin();
      updateTitle();
    }

    // ===== タイミング =====
    function startTiming() {
      if (tAnim) cancelAnimationFrame(tAnim);
      tPos = 0; tDir = 1; tRunning = true;
      document.getElementById('tBar').style.left = '0%';
      document.getElementById('tMsg').textContent = '緑のゾーンで止めろ！';
      document.getElementById('tMsg').style.color = '#ffd700';
      document.getElementById('tStopBtn').disabled = false;
      function anim() {
        if (!tRunning) return;
        tPos += tDir * 1.8;
        if (tPos >= 97) { tPos = 97; tDir = -1; }
        if (tPos <= 0) { tPos = 0; tDir = 1; }
        document.getElementById('tBar').style.left = tPos + '%';
        tAnim = requestAnimationFrame(anim);
      }
      tAnim = requestAnimationFrame(anim);
    }

    function stopTiming() {
      if (!tRunning) return;
      tRunning = false;
      if (tAnim) cancelAnimationFrame(tAnim);
      document.getElementById('tStopBtn').disabled = true;
      // ゾーンは left:40% width:20% → 40〜60
      const inZone = tPos >= 40 && tPos <= 60;
      if (inZone) {
        tSuccess++;
        tStreak++;
        document.getElementById('tSuccess').textContent = tSuccess;
        document.getElementById('tStreak').textContent = tStreak;
        if (!window._onlineScoreGame) {
          const gain = 8 + tStreak * 3;
          coins += gain;
          stats.totalEarned = (stats.totalEarned || 0) + gain;
          document.getElementById('tMsg').textContent = '成功！ +' + gain + 'コイン';
          saveStats();
          updateCoin();
          updateTitle();
        } else {
          document.getElementById('tMsg').textContent = '成功！（対戦中）';
        }
        document.getElementById('tMsg').style.color = '#00ff9f';
        playSfx('good');
        if (window._onlineScoreGame && window._onlineTimingTarget && tSuccess >= window._onlineTimingTarget) {
          tRunning = false;
          document.getElementById('tStopBtn').disabled = true;
          document.getElementById('tMsg').textContent = '10回達成！スコア送信中...';
          reportOnlineScore(tSuccess * 10 + tStreak);
          return;
        }
      } else {
        tStreak = 0;
        document.getElementById('tStreak').textContent = 0;
        document.getElementById('tMsg').textContent = '失敗... もう一回！';
        document.getElementById('tMsg').style.color = '#ff6b6b';
        playSfx('miss');
      }
      setTimeout(() => {
        if (document.getElementById('timingScreen').classList.contains('active') && tRunning !== false) startTiming();
      }, 900);
    }

    // ===== サイコロ勝負 =====
    function rollDice() {
      if (window._onlineDice) {
        if (myOnlineChoice !== null) return;
        const p = Math.floor(Math.random() * 6) + 1;
        myOnlineChoice = p;
        document.getElementById('dPlayer').textContent = ['⚀','⚁','⚂','⚃','⚄','⚅'][p-1];
        document.getElementById('dResult').textContent = '相手のサイコロを待っています...';
        document.getElementById('dResult').style.color = '#ffd700';
        if (conn) conn.send({ type: 'dice', roll: p });
        tryResolveOnlineDice();
        return;
      }
      if (coins < 5) {
        document.getElementById('dResult').textContent = 'コインが足りないよ（5必要）';
        document.getElementById('dResult').style.color = '#ff6b6b';
        return;
      }
      const p = Math.floor(Math.random() * 6) + 1;
      const c = Math.floor(Math.random() * 6) + 1;
      document.getElementById('dPlayer').textContent = ['⚀','⚁','⚂','⚃','⚄','⚅'][p-1];
      document.getElementById('dCpu').textContent = ['⚀','⚁','⚂','⚃','⚄','⚅'][c-1];
      if (p > c) {
        dWin++;
        const gain = 12;
        coins += gain;
        stats.totalEarned = (stats.totalEarned || 0) + gain;
        document.getElementById('dWin').textContent = dWin;
        document.getElementById('dResult').textContent = '勝ち！ +' + gain + 'コイン';
        document.getElementById('dResult').style.color = '#00ff9f';
        playSfx('win');
      } else if (p < c) {
        dLose++;
        coins = Math.max(0, coins - 5);
        document.getElementById('dLose').textContent = dLose;
        document.getElementById('dResult').textContent = '負け... -5コイン';
        document.getElementById('dResult').style.color = '#ff6b6b';
        playSfx('lose');
      } else {
        document.getElementById('dResult').textContent = '引き分け';
        document.getElementById('dResult').style.color = '#ffd700';
      }
      saveStats();
      updateCoin();
      updateTitle();
    }

    // ===== スロット =====
    const SLOT_ICONS = ['🍒', '🍋', '🔔', '⭐', '7️⃣', '💎'];
    function spinSlot() {
      if (slotSpinning) return;
      if (coins < 20) {
        document.getElementById('sResult').textContent = 'コインが足りないよ（20必要）';
        document.getElementById('sResult').style.color = '#ff6b6b';
        return;
      }
      slotSpinning = true;
      coins -= 20;
      updateCoin();
      document.getElementById('sSpinBtn').disabled = true;
      document.getElementById('sResult').textContent = 'スピン中...';
      document.getElementById('sResult').style.color = '#ffd700';

      let count = 0;
      const iv = setInterval(() => {
        document.getElementById('s1').textContent = SLOT_ICONS[Math.floor(Math.random()*6)];
        document.getElementById('s2').textContent = SLOT_ICONS[Math.floor(Math.random()*6)];
        document.getElementById('s3').textContent = SLOT_ICONS[Math.floor(Math.random()*6)];
        playSfx('spin');
        count++;
        if (count > 12) {
          clearInterval(iv);
          // 最終結果（少し当たりやすく）
          const r = Math.random();
          let a, b, c;
          if (r < 0.08) { // ジャックポット
            a = b = c = '💎';
          } else if (r < 0.18) {
            a = b = c = SLOT_ICONS[Math.floor(Math.random()*5)];
          } else if (r < 0.35) {
            a = b = SLOT_ICONS[Math.floor(Math.random()*6)];
            c = SLOT_ICONS[Math.floor(Math.random()*6)];
          } else {
            a = SLOT_ICONS[Math.floor(Math.random()*6)];
            b = SLOT_ICONS[Math.floor(Math.random()*6)];
            c = SLOT_ICONS[Math.floor(Math.random()*6)];
          }
          document.getElementById('s1').textContent = a;
          document.getElementById('s2').textContent = b;
          document.getElementById('s3').textContent = c;

          let gain = 0;
          if (a === b && b === c) {
            if (a === '💎') gain = 200;
            else if (a === '7️⃣') gain = 100;
            else gain = 50;
            document.getElementById('sResult').textContent = '🎉 揃った！ +' + gain + 'コイン';
            document.getElementById('sResult').style.color = '#00ff9f';
            playSfx('win');
          } else if (a === b || b === c || a === c) {
            gain = 15;
            document.getElementById('sResult').textContent = '2つ揃い +' + gain + 'コイン';
            document.getElementById('sResult').style.color = '#ffd700';
            playSfx('good');
          } else {
            document.getElementById('sResult').textContent = '残念...';
            document.getElementById('sResult').style.color = '#ff6b6b';
            playSfx('lose');
          }
          if (gain > 0) {
            coins += gain;
            stats.totalEarned = (stats.totalEarned || 0) + gain;
            updateCoin();
            saveStats();
            updateTitle();
          }
          slotSpinning = false;
          document.getElementById('sSpinBtn').disabled = false;
        }
      }, 80);
    }

    // ========== エアホッケー ==========
    function initAirHockeyCanvas() {
      const canvas = document.getElementById('ahCanvas');
      ahCtx = canvas.getContext('2d');
      ahW = canvas.width; ahH = canvas.height;
      // レスポンシブ対応
      const rect = canvas.getBoundingClientRect();
      canvas.style.width = Math.min(340, window.innerWidth * 0.92) + 'px';
    }

    function startAirHockey() {
      if (ahActive) return;
      ahActive = true;
      ahYou = 0; ahCpu = 0;
      document.getElementById('ahYou').textContent = 0;
      document.getElementById('ahCpu').textContent = 0;
      document.getElementById('ahMsg').textContent = '先に5点取った方の勝ち！';
      document.getElementById('ahStartBtn').disabled = true;
      resetAirHockeyPuck();
      ahPlayer = { x: ahW/2, y: ahH - 50, r: 28 };
      ahAi = { x: ahW/2, y: 50, r: 28 };
      const canvas = document.getElementById('ahCanvas');
      canvas.onpointerdown = canvas.onpointermove = (e) => {
        if (!ahActive) return;
        e.preventDefault();
        const rect = canvas.getBoundingClientRect();
        const scaleX = ahW / rect.width;
        const scaleY = ahH / rect.height;
        ahPlayer.x = Math.max(ahPlayer.r, Math.min(ahW - ahPlayer.r, (e.clientX - rect.left) * scaleX));
        ahPlayer.y = Math.max(ahH/2 + 20, Math.min(ahH - ahPlayer.r - 5, (e.clientY - rect.top) * scaleY));
      };
      canvas.onpointerup = null;
      loopAirHockey();
    }

    function resetAirHockeyPuck() {
      const speed = 5.5 + Math.random() * 2.5;
      ahPuck = {
        x: ahW/2, y: ahH/2,
        vx: (Math.random() - 0.5) * 6,
        vy: (Math.random() < 0.5 ? 1 : -1) * speed,
        r: 14
      };
    }

    function loopAirHockey() {
      if (!ahActive) return;
      // AI（反応を速く）
      const targetX = ahPuck.y < ahH/2 ? ahPuck.x : ahW/2;
      ahAi.x += (targetX - ahAi.x) * 0.18;
      ahAi.x = Math.max(ahAi.r, Math.min(ahW - ahAi.r, ahAi.x));
      if (ahPuck.y < ahH * 0.48) {
        ahAi.y += (ahPuck.y + 25 - ahAi.y) * 0.14;
      } else {
        ahAi.y += (48 - ahAi.y) * 0.1;
      }
      ahAi.y = Math.max(ahAi.r + 5, Math.min(ahH/2 - 20, ahAi.y));

      // Puck physics（速く・摩擦少なめ）
      ahPuck.x += ahPuck.vx;
      ahPuck.y += ahPuck.vy;
      ahPuck.vx *= 0.9985;
      ahPuck.vy *= 0.9985;
      // 壁
      if (ahPuck.x < ahPuck.r) { ahPuck.x = ahPuck.r; ahPuck.vx *= -0.9; }
      if (ahPuck.x > ahW - ahPuck.r) { ahPuck.x = ahW - ahPuck.r; ahPuck.vx *= -0.9; }
      // ゴール判定（上下中央）
      const goalW = 90;
      if (ahPuck.y < ahPuck.r) {
        if (ahPuck.x > ahW/2 - goalW/2 && ahPuck.x < ahW/2 + goalW/2) {
          ahYou++;
          document.getElementById('ahYou').textContent = ahYou;
          document.getElementById('ahMsg').textContent = 'ゴール！';
          playSfx('goal');
          if (ahYou >= 5) { endAirHockey(true); return; }
          resetAirHockeyPuck();
        } else {
          ahPuck.y = ahPuck.r; ahPuck.vy *= -0.9;
        }
      }
      if (ahPuck.y > ahH - ahPuck.r) {
        if (ahPuck.x > ahW/2 - goalW/2 && ahPuck.x < ahW/2 + goalW/2) {
          ahCpu++;
          document.getElementById('ahCpu').textContent = ahCpu;
          document.getElementById('ahMsg').textContent = '相手ゴール...';
          playSfx('lose');
          if (ahCpu >= 5) { endAirHockey(false); return; }
          resetAirHockeyPuck();
        } else {
          ahPuck.y = ahH - ahPuck.r; ahPuck.vy *= -0.9;
        }
      }
      // パドル衝突
      hitPaddle(ahPlayer);
      hitPaddle(ahAi);

      // 描画
      ahCtx.fillStyle = '#1a3a5c';
      ahCtx.fillRect(0, 0, ahW, ahH);
      // 中央線
      ahCtx.strokeStyle = 'rgba(255,255,255,0.25)';
      ahCtx.setLineDash([8, 8]);
      ahCtx.beginPath(); ahCtx.moveTo(0, ahH/2); ahCtx.lineTo(ahW, ahH/2); ahCtx.stroke();
      ahCtx.setLineDash([]);
      // ゴール
      ahCtx.fillStyle = 'rgba(0,255,159,0.15)';
      ahCtx.fillRect(ahW/2 - goalW/2, 0, goalW, 12);
      ahCtx.fillRect(ahW/2 - goalW/2, ahH-12, goalW, 12);
      // パドル
      drawCircle(ahCtx, ahPlayer.x, ahPlayer.y, ahPlayer.r, '#e94560');
      drawCircle(ahCtx, ahAi.x, ahAi.y, ahAi.r, '#3498db');
      // パック
      drawCircle(ahCtx, ahPuck.x, ahPuck.y, ahPuck.r, '#fff');

      ahAnim = requestAnimationFrame(loopAirHockey);
    }

    function hitPaddle(p) {
      const dx = ahPuck.x - p.x, dy = ahPuck.y - p.y;
      const dist = Math.sqrt(dx*dx + dy*dy);
      const minDist = ahPuck.r + p.r;
      if (dist < minDist && dist > 0) {
        const nx = dx / dist, ny = dy / dist;
        ahPuck.x = p.x + nx * minDist;
        ahPuck.y = p.y + ny * minDist;
        const dot = ahPuck.vx * nx + ahPuck.vy * ny;
        ahPuck.vx = (ahPuck.vx - 2 * dot * nx) * 1.12 + nx * 3.2;
        ahPuck.vy = (ahPuck.vy - 2 * dot * ny) * 1.12 + ny * 3.2;
        playSfx('paddle');
        // 速度上限を上げてキビキビに
        const spd = Math.sqrt(ahPuck.vx*ahPuck.vx + ahPuck.vy*ahPuck.vy);
        if (spd > 22) { ahPuck.vx *= 22/spd; ahPuck.vy *= 22/spd; }
        if (spd < 6) {
          ahPuck.vx += nx * 2;
          ahPuck.vy += ny * 2;
        }
      }
    }

    function drawCircle(ctx, x, y, r, color) {
      ctx.beginPath();
      ctx.arc(x, y, r, 0, Math.PI*2);
      ctx.fillStyle = color;
      ctx.fill();
    }

    function endAirHockey(won) {
      ahActive = false;
      if (ahAnim) cancelAnimationFrame(ahAnim);
      document.getElementById('ahStartBtn').disabled = false;
      const online = window._onlineAh;
      if (won) {
        if (online) {
          document.getElementById('ahMsg').textContent = '勝利！（対戦ではコイン変動なし）';
        } else {
          const gain = 40 + ahYou * 5;
          coins += gain;
          stats.totalEarned = (stats.totalEarned || 0) + gain;
          document.getElementById('ahMsg').textContent = '勝利！ +' + gain + 'コイン';
        }
        document.getElementById('ahMsg').style.color = '#00ff9f';
        playSfx('win');
      } else {
        document.getElementById('ahMsg').textContent = online ? '敗北...（コイン変動なし）' : '敗北... また挑戦してね';
        document.getElementById('ahMsg').style.color = '#ff6b6b';
        playSfx('lose');
      }
      if (!online) {
        saveStats();
        updateCoin();
        updateTitle();
      }
    }

    function quitAirHockey(silent) {
      ahActive = false;
      if (ahAnim) cancelAnimationFrame(ahAnim);
      document.getElementById('ahStartBtn').disabled = false;
      if (!silent) showHub();
    }

    // ========== リズムゲーム ==========
    function initRhythmCanvas() {
      const canvas = document.getElementById('ryCanvas');
      ryCtx = canvas.getContext('2d');
      ryW = canvas.width; ryH = canvas.height;
    }

    function startRhythm() {
      if (ryActive) return;
      ryActive = true;
      ryScore = 0; ryCombo = 0; ryNotes = [];
      document.getElementById('ryScore').textContent = 0;
      document.getElementById('ryCombo').textContent = 0;
      document.getElementById('ryMsg').textContent = 'ノートがラインに来たらタップ！';
      document.getElementById('ryStartBtn').disabled = true;
      ryStartTime = performance.now();
      // ノート生成（約30秒分）
      let t = 1200;
      for (let i = 0; i < 40; i++) {
        const lane = Math.floor(Math.random() * 3);
        ryNotes.push({ time: t, lane, hit: false, missed: false });
        t += 350 + Math.random() * 450;
      }
      const canvas = document.getElementById('ryCanvas');
      canvas.onclick = (e) => {
        if (!ryActive) return;
        const rect = canvas.getBoundingClientRect();
        const x = (e.clientX - rect.left) * (ryW / rect.width);
        const lane = x < ryW/3 ? 0 : x < ryW*2/3 ? 1 : 2;
        hitRhythmNote(lane);
      };
      canvas.ontouchstart = (e) => {
        if (!ryActive) return;
        e.preventDefault();
        const rect = canvas.getBoundingClientRect();
        const x = (e.touches[0].clientX - rect.left) * (ryW / rect.width);
        const lane = x < ryW/3 ? 0 : x < ryW*2/3 ? 1 : 2;
        hitRhythmNote(lane);
      };
      loopRhythm();
    }

    function hitRhythmNote(lane) {
      const now = performance.now() - ryStartTime;
      const hitLine = ryH - 70;
      let best = null, bestDiff = 9999;
      ryNotes.forEach(n => {
        if (n.hit || n.missed || n.lane !== lane) return;
        const noteY = 40 + (now - (n.time - 1800)) / 1800 * (hitLine - 40);
        const diff = Math.abs(noteY - hitLine);
        if (diff < bestDiff && diff < 55) { bestDiff = diff; best = n; }
      });
      if (best) {
        best.hit = true;
        let pts = 10;
        if (bestDiff < 18) { pts = 30; document.getElementById('ryMsg').textContent = 'PERFECT!'; playSfx('perfect'); }
        else if (bestDiff < 35) { pts = 20; document.getElementById('ryMsg').textContent = 'GOOD!'; playSfx('good'); }
        else { document.getElementById('ryMsg').textContent = 'OK'; playSfx('hit'); }
        ryCombo++;
        pts = Math.floor(pts * (1 + ryCombo * 0.08));
        ryScore += pts;
        document.getElementById('ryScore').textContent = ryScore;
        document.getElementById('ryCombo').textContent = ryCombo;
        document.getElementById('ryMsg').style.color = '#00ff9f';
      } else {
        ryCombo = 0;
        document.getElementById('ryCombo').textContent = 0;
      }
    }

    function loopRhythm() {
      if (!ryActive) return;
      const now = performance.now() - ryStartTime;
      const hitLine = ryH - 70;

      ryCtx.fillStyle = '#1a1a2e';
      ryCtx.fillRect(0, 0, ryW, ryH);
      // レーン
      ryCtx.strokeStyle = 'rgba(255,255,255,0.1)';
      ryCtx.beginPath();
      ryCtx.moveTo(ryW/3, 0); ryCtx.lineTo(ryW/3, ryH);
      ryCtx.moveTo(ryW*2/3, 0); ryCtx.lineTo(ryW*2/3, ryH);
      ryCtx.stroke();
      // 判定ライン
      ryCtx.strokeStyle = '#e94560';
      ryCtx.lineWidth = 3;
      ryCtx.beginPath();
      ryCtx.moveTo(0, hitLine); ryCtx.lineTo(ryW, hitLine);
      ryCtx.stroke();
      ryCtx.lineWidth = 1;

      let allDone = true;
      ryNotes.forEach(n => {
        if (n.hit) return;
        const noteY = 40 + (now - (n.time - 1800)) / 1800 * (hitLine - 40);
        if (noteY > hitLine + 50 && !n.missed) {
          n.missed = true;
          ryCombo = 0;
          document.getElementById('ryCombo').textContent = 0;
          document.getElementById('ryMsg').textContent = 'MISS';
          document.getElementById('ryMsg').style.color = '#ff6b6b';
          playSfx('miss');
        }
        if (!n.missed && noteY < ryH + 20) {
          allDone = false;
          const x = (n.lane + 0.5) * (ryW / 3);
          ryCtx.beginPath();
          ryCtx.arc(x, noteY, 22, 0, Math.PI*2);
          ryCtx.fillStyle = n.lane === 0 ? '#e94560' : n.lane === 1 ? '#00ff9f' : '#ffd700';
          ryCtx.fill();
        } else if (!n.hit && !n.missed) {
          allDone = false;
        }
      });

      if (allDone && now > 2000) {
        endRhythm();
        return;
      }
      ryAnim = requestAnimationFrame(loopRhythm);
    }

    function endRhythm() {
      ryActive = false;
      if (ryAnim) cancelAnimationFrame(ryAnim);
      document.getElementById('ryStartBtn').disabled = false;
      // コインは控えめ（スコアの約12%、上限40）／対戦時はなし
      if (!window._onlineScoreGame) {
        const gain = Math.min(40, Math.floor(ryScore * 0.12));
        coins += gain;
        stats.totalEarned = (stats.totalEarned || 0) + gain;
        document.getElementById('ryMsg').textContent = '終了！ +' + gain + 'コイン';
        saveStats();
        updateCoin();
        updateTitle();
      } else {
        document.getElementById('ryMsg').textContent = '終了！ スコア ' + ryScore + '（対戦・コインなし）';
      }
      document.getElementById('ryMsg').style.color = '#ffd700';
      if (window._onlineScoreGame) reportOnlineScore(ryScore);
    }

    function quitRhythm(silent) {
      ryActive = false;
      if (ryAnim) cancelAnimationFrame(ryAnim);
      document.getElementById('ryStartBtn').disabled = false;
      if (!silent) showHub();
    }

    init();
  </script>
</body>
</html>
