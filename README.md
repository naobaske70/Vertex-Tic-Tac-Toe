<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>頂点三目並べ</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link
    href="https://fonts.googleapis.com/css2?family=STIX+Two+Math&display=swap"
    rel="stylesheet"
  >

  <style>
    :root {
      --text: #243252;
      --muted: #71809d;
      --axis-color: rgba(56, 92, 150, 0.25);
      --board-gap: 6px;
      --axis-width: 28px;

      --math-font:
        "STIX Two Math",
        "Cambria Math",
        "Latin Modern Math",
        "Times New Roman",
        serif;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html {
      width: 100%;
    }

    body {
      min-width: 0;
      min-height: 100vh;
      margin: 0;
      color: var(--text);

      font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Hiragino Kaku Gothic ProN",
        "Noto Sans JP",
        sans-serif;

      background:
        radial-gradient(
          circle at 15% 10%,
          rgba(179, 208, 255, 0.8),
          transparent 35%
        ),
        radial-gradient(
          circle at 85% 75%,
          rgba(206, 190, 255, 0.7),
          transparent 35%
        ),
        linear-gradient(
          145deg,
          #8aa9da,
          #a69ed0 70%,
          #a6bce1
        );
    }

    button {
      font: inherit;
      cursor: pointer;
      touch-action: manipulation;
    }

    button:disabled {
      cursor: not-allowed;
    }

    button:focus-visible,
    input:focus-visible {
      outline: 3px solid #72aaff;
      outline-offset: 3px;
    }

    .hidden {
      display: none !important;
    }

    .app {
      width: 100%;
      max-width: 1300px;
      margin: 0 auto;
      padding: 16px;
    }

    h1,
    h2,
    p {
      margin-top: 0;
    }

    h1 {
      margin-bottom: 6px;
      font-size: clamp(1.5rem, 3vw, 2.2rem);
    }

    h2 {
      display: inline-block;
      max-width: 100%;
      margin-bottom: 14px;
      padding: 7px 15px;
      border-radius: 10px;
      color: #fff;
      background: linear-gradient(135deg, #3b74db, #6a5bd1);
      font-size: 1rem;
    }

    .panel {
      min-width: 0;
      padding: 20px;
      border: 3px solid #d9e7ff;
      border-radius: 22px;
      background: linear-gradient(180deg, #fff, #f3f7ff);
      box-shadow: 0 4px 12px rgba(3, 13, 42, 0.12);
    }

    /* 設定画面 */

    .setup {
      max-width: 620px;
      margin: 35px auto;
      border-width: 4px;
    }

    .setup h1 {
      color: #244486;
      font-weight: 900;
      text-align: center;
      letter-spacing: 0.04em;
    }

    .subtitle {
      color: var(--muted);
      line-height: 1.6;
      text-align: center;
    }

    .setting {
      margin: 22px 0;
      padding: 15px;
      border: 2px solid #e2eaff;
      border-radius: 14px;
      background: #f8faff;
    }

    .setting-title {
      display: block;
      margin-bottom: 10px;
      color: #364d80;
      font-weight: 700;
    }

    .choices {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .choices label {
      cursor: pointer;
    }

    .choices input {
      position: absolute;
      opacity: 0;
    }

    .choices span {
      display: block;
      padding: 10px 16px;
      border: 2px solid #cddcf4;
      border-radius: 10px;
      background: #fff;
    }

    .choices input:checked + span {
      color: #fff;
      border-color: #3675dc;
      background: linear-gradient(135deg, #4d91f6, #5269db);
      font-weight: 700;
    }

    .choices input:focus-visible + span {
      outline: 3px solid #9fc1ff;
      outline-offset: 2px;
    }

    .note {
      margin: 10px 0 0;
      color: var(--muted);
      font-size: 0.9rem;
      line-height: 1.7;
    }

    /* 共通ボタン */

    .primary,
    .secondary {
      min-height: 46px;
      padding: 12px 20px;
      border: 0;
      border-radius: 12px;
      font-weight: 700;
      transition: transform 0.12s;
    }

    .primary {
      color: #fff;
      background: linear-gradient(180deg, #579afa, #2e6bdc);
    }

    .secondary {
      color: #405273;
      background: linear-gradient(180deg, #f5f8ff, #dfe8f7);
    }

    .primary:not(:disabled):active,
    .secondary:not(:disabled):active {
      transform: translateY(1px);
    }

    .wide {
      width: 100%;
    }

    #startButton {
      min-height: 58px;
      font-size: 1.2rem;
      letter-spacing: 0.08em;
    }

    /* ゲーム画面上部 */

    .game-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 14px;
    }

    .game-header h1 {
      margin: 0;
      color: #fff;
      font-size: 1.5rem;
      font-weight: 900;
      letter-spacing: 0.04em;
      text-shadow: 0 1px 3px rgba(40, 62, 108, 0.45);
    }

    .header-right {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    .badge {
      padding: 8px 14px;
      border: 2px solid #fff;
      border-radius: 999px;
      background: #fff;
      font-weight: 700;
    }

    .turn-blue {
      color: #fff;
      background: linear-gradient(135deg, #43a2ff, #2468df);
    }

    .turn-red {
      color: #fff;
      background: linear-gradient(135deg, #ff8090, #e54760);
    }

    .timer-warning {
      color: #fff;
      background: linear-gradient(135deg, #ff8d71, #df4057);
    }

    .game-layout {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
      align-items: start;
      gap: 16px;
    }

    /* 盤面 */

    .board-wrap {
      width: 100%;
      max-width: 510px;
      margin: 0 auto;
      padding: 15px 14px 12px;
      border: 3px solid #cbdcf8;
      border-radius: 18px;
      background: linear-gradient(145deg, #eaf2ff, #dce9ff);
    }

    .axis-top {
      display: grid;
      grid-template-columns: var(--axis-width) minmax(0, 1fr);
      align-items: end;
      margin-bottom: 4px;
      color: #4b6494;
      font-family: var(--math-font);
      font-size: 1rem;
      font-weight: 700;
      text-align: center;
    }

    .axis-corner {
      white-space: nowrap;
      font-size: 0.7rem;
      letter-spacing: -0.05em;
    }

    .axis-values {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: var(--board-gap);
    }

    .board-area {
      display: grid;
      grid-template-columns: var(--axis-width) minmax(0, 1fr);
      align-items: stretch;
    }

    .axis-left {
      display: grid;
      grid-template-rows: repeat(5, minmax(0, 1fr));
      row-gap: var(--board-gap);
      align-items: center;
      color: #4b6494;
      font-family: var(--math-font);
      font-size: 1rem;
      font-weight: 700;
      text-align: center;
    }

    .board-shell {
      position: relative;
      min-width: 0;
    }

    .board {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: var(--board-gap);
    }

    .cell {
      aspect-ratio: 1;
      min-width: 0;
      padding: 0;
      border: 2px solid #c8d9f3;
      border-bottom-width: 5px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.72);
    }

    .cell.blue {
      border-color: #1557bd;
      background: linear-gradient(145deg, #378bf1, #1e63ce);
    }

    .cell.red {
      border-color: #ba3049;
      background: linear-gradient(145deg, #f06476, #d83f58);
    }

    .cell.available {
      border-color: #47b786;
      background: rgba(200, 243, 220, 0.8);
      animation: availableGlow 1.3s ease-in-out infinite alternate;
    }

    .cell.winning {
      border-color: #ffd45a;
      box-shadow:
        inset 0 0 0 3px rgba(255, 245, 177, 0.85),
        0 0 0 2px #e9ad25;
    }

    @keyframes availableGlow {
      from {
        filter: brightness(1);
      }

      to {
        filter: brightness(1.08);
      }
    }

    /* 軸・目盛り・矢印 */

    .axis-overlay {
      position: absolute;
      inset: 0;
      z-index: 2;
      pointer-events: none;
      color: var(--axis-color);
      font-family: var(--math-font);
    }

    .axis-line-y {
      position: absolute;
      top: 3px;
      bottom: 0;
      left: 50%;
      width: 3px;
      background: var(--axis-color);
      transform: translateX(-50%);
    }

    .axis-line-x {
      position: absolute;
      left: 0;
      right: 3px;
      top: 50%;
      height: 3px;
      background: var(--axis-color);
      transform: translateY(-50%);
    }

    .tick-grid {
      position: absolute;
      inset: 0;
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      grid-template-rows: repeat(5, minmax(0, 1fr));
      gap: var(--board-gap);
    }

    .tick-cell {
      position: relative;
    }

    .tick-cell.x-tick::before {
      content: "";
      position: absolute;
      left: 50%;
      top: 50%;
      width: 2px;
      height: 12px;
      background: var(--axis-color);
      transform: translate(-50%, -50%);
    }

    .tick-cell.y-tick::after {
      content: "";
      position: absolute;
      left: 50%;
      top: 50%;
      width: 12px;
      height: 2px;
      background: var(--axis-color);
      transform: translate(-50%, -50%);
    }

    .axis-arrow-y {
      position: absolute;
      top: 3px;
      left: 50%;
      width: 0;
      height: 0;
      border-left: 7px solid transparent;
      border-right: 7px solid transparent;
      border-bottom: 12px solid var(--axis-color);
      transform: translateX(-50%);
    }

    .axis-label-y {
      position: absolute;
      top: 3px;
      left: calc(50% + 10px);
      font-size: 0.85rem;
      font-weight: 700;
      line-height: 1;
    }

    .axis-arrow-x {
      position: absolute;
      top: 50%;
      right: 3px;
      width: 0;
      height: 0;
      border-top: 7px solid transparent;
      border-bottom: 7px solid transparent;
      border-left: 12px solid var(--axis-color);
      transform: translateY(-50%);
    }

    .axis-label-x {
      position: absolute;
      top: calc(50% + 9px);
      right: 4px;
      font-size: 0.85rem;
      font-weight: 700;
      line-height: 1;
    }

    .origin-label {
      position: absolute;
      left: calc(50% + 7px);
      top: calc(50% + 5px);
      font-size: 0.75rem;
      font-weight: 700;
      line-height: 1;
    }

    .board-caption {
      margin: 10px 0 0;
      color: #60779f;
      font-size: 0.85rem;
      font-weight: 700;
      text-align: center;
    }

    /* 問題カード */

    .cards {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 6px;
      min-width: 0;
    }

    .card {
      position: relative;
      min-width: 0;
      min-height: 60px;
      padding: 6px;
      border: 3px solid #d5e0f3;
      border-bottom: 6px solid #b9cbe6;
      border-radius: 14px;
      background: linear-gradient(160deg, #fff 50%, #edf4ff);
      text-align: left;
      transition: transform 0.12s, border-color 0.12s;
    }

    .card:not(:disabled):hover {
      border-color: #87b5ff;
    }

    .card:not(:disabled):active {
      transform: translateY(1px);
    }

    .card:disabled {
      opacity: 0.72;
    }

    .card.selected,
    .card.selected:disabled {
      opacity: 1;
      border-color: #508df1;
      background: linear-gradient(160deg, #f3f9ff, #dcecff);
    }

    .card-label {
      display: block;
      margin-bottom: 2px;
      color: #7489ac;
      font-size: 0.75rem;
      font-weight: 800;
      letter-spacing: 0.04em;
      white-space: nowrap;
    }

    /*
      数式は必ず１行で表示します。
      文字サイズは JavaScript でカード幅に合わせます。
    */
    .formula {
      display: block;
      width: 100%;
      min-width: 0;
      color: #263c68;
      font-family: var(--math-font);
      font-size: 1.2rem;
      font-weight: normal;
      letter-spacing: 0.01em;
      line-height: 1.4;
      white-space: nowrap;
    }

    /* メッセージ */

    .status {
      min-height: 48px;
      margin-top: 14px;
      padding: 12px 14px;
      border: 2px solid #dce7f8;
      border-radius: 13px;
      background: #f2f6ff;
      font-weight: 700;
      line-height: 1.6;
      overflow-wrap: anywhere;
    }

    .status.success {
      color: #126845;
      border-color: #a9e5c7;
      background: #e8fbf0;
    }

    .status.error {
      color: #a51d32;
      border-color: #f5b7c1;
      background: #fff0f2;
    }

    .small {
      color: var(--muted);
      font-size: 0.85rem;
      line-height: 1.6;
    }

    /* 座標入力 */

    .answer-box {
      margin-top: 10px;
      padding: 10px;
      border: 2px solid #dce7fa;
      border-radius: 15px;
      background: #f6f9ff;
    }

    .answer-title {
      margin-bottom: 6px;
      color: #365484;
      font-weight: 700;
    }

    .answer-fields {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 6px;
    }

    .coordinate-box {
      min-width: 0;
      padding: 7px;
      border: 2px solid #d9e5f7;
      border-radius: 12px;
      background: #fff;
    }

    .coordinate-heading {
      margin-bottom: 4px;
    }

    .coordinate-label {
      display: block;
      margin-bottom: 3px;
      color: #304c7a;
      font-size: 1rem;
      font-weight: 700;
    }

    .math-variable {
      font-family: var(--math-font);
      font-size: 1.2em;
      font-weight: normal;
    }

    .mode-choices {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 5px;
    }

    .mode-choice {
      min-width: 0;
      min-height: 30px;
      padding: 3px;
      border: 2px solid #cbdaf0;
      border-radius: 8px;
      background: #f5f8ff;
      color: #607397;
      font-size: 0.85rem;
      font-weight: 700;
    }

    .mode-choice.active {
      border-color: #426fd1;
      background: #e4edff;
      color: #254d9d;
    }

    .mode-choice.active::before {
      content: "✓ ";
    }

    .coordinate-inputs {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 70px;
    }

    .fraction-input {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      max-width: 100%;
    }

    .fraction-line {
      width: 82px;
      max-width: 100%;
      height: 2px;
      background: #304c7a;
    }

    .value-input {
      width: 82px;
      max-width: 100%;
      height: 31px;
      padding: 3px;
      border: 2px solid #c9d9f0;
      border-bottom-width: 4px;
      border-radius: 8px;
      background: #fff;
      color: var(--text);
      font-family: var(--math-font);
      font-size: 1.1rem;
      text-align: center;
      cursor: pointer;
    }

    .value-input.active {
      border-color: #2878ea;
      background: #eaf4ff;
    }

    .keypad {
      display: grid;
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: 4px;
      margin-top: 7px;
    }

    .keypad button {
      min-width: 0;
      min-height: 38px;
      padding: 3px;
      border: 2px solid #d4e0f2;
      border-bottom-width: 4px;
      border-radius: 10px;
      background: linear-gradient(180deg, #fff, #edf3ff);
      color: #3b527d;
      font-family: var(--math-font);
      font-size: 1.2rem;
      font-weight: 700;
    }

    .keypad button[data-key="minus"],
    .keypad button[data-key="back"] {
      color: #31558d;
      background: linear-gradient(180deg, #edf4ff, #dce9ff);
    }

    .keypad button[data-key="back"] {
      font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Hiragino Kaku Gothic ProN",
        sans-serif;
      font-size: 0.75rem;
    }

    .keypad button:active {
      transform: translateY(1px);
      background: #dceaff;
    }

    .answer-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-top: 7px;
    }

    .answer-actions button {
      min-width: 0;
      min-height: 40px;
      padding: 7px;
    }

    /* 式変形・次のターン */

    .explanation {
      margin-top: 16px;
      padding: 14px;
      overflow-wrap: anywhere;
      border: 2px solid #cbdcf8;
      border-radius: 14px;
      background: linear-gradient(145deg, #f8fbff, #edf4ff);
      line-height: 1.8;
    }

    .explanation strong {
      color: #3c5e99;
    }

    .explanation .math {
      color: #283d69;
      font-family: var(--math-font);
      font-size: 1.2rem;
      font-weight: normal;
    }

    .footer-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 14px;
    }

    .footer-actions button {
      flex: 1;
      min-height: 50px;
    }

    /* 制限時間の演出 */

    .time-overlay {
      position: fixed;
      inset: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
    }

    .time-overlay-text {
      padding: 10px 25px;
      color: rgba(255, 255, 255, 0.72);
      font-weight: 900;
      text-align: center;
      text-shadow: 0 2px 8px rgba(35, 54, 94, 0.5);
    }

    .time-overlay.half .time-overlay-text {
      font-size: clamp(3rem, 10vw, 7rem);
      animation: halfNotice 2s ease-out forwards;
    }

    .time-overlay.countdown .time-overlay-text {
      color: rgba(255, 244, 244, 0.78);
      font-family: var(--math-font);
      font-size: clamp(8rem, 25vw, 17rem);
      line-height: 1;
      animation: countdownPulse 0.9s ease-out;
    }

    @keyframes halfNotice {
      0% {
        opacity: 0;
        transform: scale(0.85);
      }

      20% {
        opacity: 1;
        transform: scale(1);
      }

      75% {
        opacity: 1;
      }

      100% {
        opacity: 0;
        transform: scale(1.05);
      }
    }

    @keyframes countdownPulse {
      0% {
        opacity: 0.35;
        transform: scale(1.25);
      }

      25% {
        opacity: 1;
        transform: scale(1);
      }

      100% {
        opacity: 0.55;
        transform: scale(0.95);
      }
    }

    /* 端末の横幅に合わせたレイアウト */

    @media (max-width: 720px) {
      .app {
        padding: 10px;
      }

      .game-layout {
        grid-template-columns: minmax(0, 1fr);
      }

      .panel {
        padding: 14px;
      }

      .board-wrap {
        max-width: 400px;
      }
    }

    /*
      狭い画面ではカードを２列にし、
      数式が小さくなりすぎるのを防ぎます。
    */
    @media (max-width: 440px) {
      .cards {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 390px) {
      .answer-actions {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 250px) {
      .cards {
        grid-template-columns: minmax(0, 1fr);
      }

      .answer-fields {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .cell.available {
        animation: none;
      }

      .time-overlay.half .time-overlay-text,
      .time-overlay.countdown .time-overlay-text {
        animation: none;
      }

      * {
        transition: none !important;
      }
    }
  </style>
</head>

<body>
  <div class="app">

    <!-- 設定画面 -->
    <section id="setupScreen" class="panel setup">
      <h1>頂点三目並べ</h1>

      <p class="subtitle">
        二次関数の頂点を求めて、５×５の盤面に
        自分の色を３つ並べよう！
      </p>

      <div class="setting">
        <span class="setting-title">１ターンの制限時間</span>

        <div class="choices">
          <label>
            <input type="radio" name="timeLimit" value="30">
            <span>30秒</span>
          </label>

          <label>
            <input type="radio" name="timeLimit" value="60">
            <span>60秒</span>
          </label>

          <label>
            <input type="radio" name="timeLimit" value="90" checked>
            <span>90秒</span>
          </label>

          <label>
            <input type="radio" name="timeLimit" value="120">
            <span>120秒</span>
          </label>

          <label>
            <input type="radio" name="timeLimit" value="0">
            <span>制限なし</span>
          </label>
        </div>
      </div>

      <div class="setting">
        <span class="setting-title">レベル</span>

        <div class="choices">
          <label>
            <input type="radio" name="level" value="beginner" checked>
            <span>初級</span>
          </label>

          <label>
            <input type="radio" name="level" value="intermediate">
            <span>中級</span>
          </label>

          <label>
            <input type="radio" name="level" value="advanced">
            <span>上級</span>
          </label>

          <label>
            <input type="radio" name="level" value="expert">
            <span>超級</span>
          </label>
        </div>

        <p class="note">
          初級：平方完成された形のみ<br>
          中級：平方完成された形と平方完成前の形が混在<br>
          上級：平方完成前の形のみ<br>
          超級：平方完成前の形で、頂点に分数を含む問題も出題
        </p>

        <p class="note">
          超級では、頂点に分数を含む問題に正解すると、
          好きな空きマスを選べます。
        </p>
      </div>

      <p class="note">
        青が先攻、赤が後攻です。
      </p>

      <button id="startButton" class="primary wide" type="button">
        ゲーム開始
      </button>
    </section>

    <!-- ゲーム画面 -->
    <section id="gameScreen" class="hidden">
      <div class="game-header">
        <h1>頂点三目並べ</h1>

        <div class="header-right">
          <span id="turnBadge" class="badge turn-blue">
            青のターン
          </span>

          <span id="timerBadge" class="badge">
            残り 90秒
          </span>

          <button id="resetButton" class="secondary" type="button">
            設定へ戻る
          </button>
        </div>
      </div>

      <div class="game-layout">

        <!-- 盤面 -->
        <section class="panel">
          <h2>盤面</h2>

          <div class="board-wrap">
            <div class="axis-top">
              <span class="axis-corner">𝑦＼𝑥</span>

              <div class="axis-values">
                <span>−2</span>
                <span>−1</span>
                <span>0</span>
                <span>1</span>
                <span>2</span>
              </div>
            </div>

            <div class="board-area">
              <div class="axis-left">
                <span>2</span>
                <span>1</span>
                <span>0</span>
                <span>−1</span>
                <span>−2</span>
              </div>

              <div class="board-shell">
                <div id="board" class="board"></div>

                <div class="axis-overlay" aria-hidden="true">
                  <span class="axis-line-y"></span>
                  <span class="axis-line-x"></span>

                  <div id="tickGrid" class="tick-grid"></div>

                  <span class="axis-arrow-y"></span>
                  <span class="axis-label-y">𝑦</span>

                  <span class="axis-arrow-x"></span>
                  <span class="axis-label-x">𝑥</span>

                  <span class="origin-label">O</span>
                </div>
              </div>
            </div>

            <p class="board-caption">
              横が 𝑥 座標、縦が 𝑦 座標です。
            </p>
          </div>

          <div id="status" class="status" aria-live="polite"></div>
          <p id="turnCount" class="small"></p>
        </section>

        <!-- カード・回答・式変形 -->
        <section class="panel">
          <h2>場の問題カード</h2>

          <div id="cards" class="cards"></div>

          <div id="answerBox" class="answer-box hidden">
            <div class="answer-title">
              頂点の座標を入力してください
            </div>

            <div class="answer-fields">

              <!-- x座標 -->
              <div class="coordinate-box">
                <div class="coordinate-heading">
                  <span class="coordinate-label">
                    <span class="math-variable">𝑥</span> 座標
                  </span>

                  <div class="mode-choices" aria-label="x座標の入力形式">
                    <button
                      id="xIntegerMode"
                      type="button"
                      class="mode-choice active"
                      aria-pressed="true"
                    >
                      整数
                    </button>

                    <button
                      id="xFractionMode"
                      type="button"
                      class="mode-choice"
                      aria-pressed="false"
                    >
                      分数
                    </button>
                  </div>
                </div>

                <div class="coordinate-inputs">
                  <div class="fraction-input">
                    <input
                      id="xNumerator"
                      class="value-input"
                      type="text"
                      inputmode="none"
                      readonly
                      placeholder="整数"
                      aria-label="x座標の整数または分子"
                    >

                    <div
                      id="xFractionLine"
                      class="fraction-line hidden"
                    ></div>

                    <input
                      id="xDenominator"
                      class="value-input hidden"
                      type="text"
                      inputmode="none"
                      readonly
                      placeholder="分母"
                      aria-label="x座標の分母"
                    >
                  </div>
                </div>
              </div>

              <!-- y座標 -->
              <div class="coordinate-box">
                <div class="coordinate-heading">
                  <span class="coordinate-label">
                    <span class="math-variable">𝑦</span> 座標
                  </span>

                  <div class="mode-choices" aria-label="y座標の入力形式">
                    <button
                      id="yIntegerMode"
                      type="button"
                      class="mode-choice active"
                      aria-pressed="true"
                    >
                      整数
                    </button>

                    <button
                      id="yFractionMode"
                      type="button"
                      class="mode-choice"
                      aria-pressed="false"
                    >
                      分数
                    </button>
                  </div>
                </div>

                <div class="coordinate-inputs">
                  <div class="fraction-input">
                    <input
                      id="yNumerator"
                      class="value-input"
                      type="text"
                      inputmode="none"
                      readonly
                      placeholder="整数"
                      aria-label="y座標の整数または分子"
                    >

                    <div
                      id="yFractionLine"
                      class="fraction-line hidden"
                    ></div>

                    <input
                      id="yDenominator"
                      class="value-input hidden"
                      type="text"
                      inputmode="none"
                      readonly
                      placeholder="分母"
                      aria-label="y座標の分母"
                    >
                  </div>
                </div>
              </div>
            </div>

            <div id="keypad" class="keypad">
              <button type="button" data-key="1">1</button>
              <button type="button" data-key="2">2</button>
              <button type="button" data-key="3">3</button>
              <button type="button" data-key="4">4</button>
              <button type="button" data-key="5">5</button>
              <button type="button" data-key="back">１字消す</button>

              <button type="button" data-key="6">6</button>
              <button type="button" data-key="7">7</button>
              <button type="button" data-key="8">8</button>
              <button type="button" data-key="9">9</button>
              <button type="button" data-key="0">0</button>
              <button type="button" data-key="minus">−</button>
            </div>

            <div class="answer-actions">
              <button id="submitButton" class="primary" type="button">
                回答する
              </button>

              <button id="cancelButton" class="secondary" type="button">
                他のカードを選択する
              </button>
            </div>
          </div>

          <div id="explanation" class="explanation hidden"></div>

          <div class="footer-actions">
            <button id="nextButton" class="primary hidden" type="button">
              次のターンへ
            </button>

            <button id="playAgainButton" class="primary hidden" type="button">
              もう一度遊ぶ
            </button>
          </div>
        </section>
      </div>
    </section>
  </div>

  <!-- 制限時間の演出 -->
  <div
    id="timeOverlay"
    class="time-overlay hidden"
    aria-hidden="true"
  >
    <div id="timeOverlayText" class="time-overlay-text"></div>
  </div>

  <script>
    "use strict";

    // =====================================
    // DOM
    // =====================================

    const $ = (id) => document.getElementById(id);

    const setupScreen = $("setupScreen");
    const gameScreen = $("gameScreen");
    const boardElement = $("board");
    const cardsElement = $("cards");
    const statusElement = $("status");
    const explanationElement = $("explanation");
    const answerBox = $("answerBox");

    const timeOverlay = $("timeOverlay");
    const timeOverlayText = $("timeOverlayText");

    const inputElements = {
      xNumerator: $("xNumerator"),
      xDenominator: $("xDenominator"),
      yNumerator: $("yNumerator"),
      yDenominator: $("yDenominator")
    };

    // =====================================
    // 目盛りの生成
    // =====================================

    function createTicks() {
      const tickGrid = $("tickGrid");

      for (let row = 0; row < 5; row++) {
        for (let col = 0; col < 5; col++) {
          const tickCell = document.createElement("span");

          tickCell.className = "tick-cell";

          if (row === 2) {
            tickCell.classList.add("x-tick");
          }

          if (col === 2) {
            tickCell.classList.add("y-tick");
          }

          tickGrid.appendChild(tickCell);
        }
      }
    }

    createTicks();

    // =====================================
    // ゲーム状態
    // =====================================

    const MAX_TURNS = 40;
    const CARD_COUNT = 6;

    const xValues = [-2, -1, 0, 1, 2];
    const yValues = [2, 1, 0, -1, -2];

    let game = null;
    let timerId = null;
    let overlayTimeoutId = null;

    function playerName(player) {
      return player === "blue" ? "青" : "赤";
    }

    function levelName(level) {
      const names = {
        beginner: "初級",
        intermediate: "中級",
        advanced: "上級",
        expert: "超級"
      };

      return names[level] || "";
    }

    // =====================================
    // 分数の計算
    // =====================================

    function gcd(a, b) {
      a = Math.abs(a);
      b = Math.abs(b);

      while (b !== 0) {
        const temp = b;
        b = a % b;
        a = temp;
      }

      return a || 1;
    }

    function fraction(numerator, denominator = 1) {
      if (denominator === 0) {
        throw new Error("分母を0にはできません");
      }

      if (denominator < 0) {
        numerator = -numerator;
        denominator = -denominator;
      }

      const divisor = gcd(numerator, denominator);

      return {
        n: numerator / divisor,
        d: denominator / divisor
      };
    }

    function fractionEquals(a, b) {
      return a.n === b.n && a.d === b.d;
    }

    function fractionText(value) {
      return value.d === 1
        ? String(value.n)
        : `${value.n}/${value.d}`;
    }

    function absFractionText(value) {
      return value.d === 1
        ? String(Math.abs(value.n))
        : `${Math.abs(value.n)}/${value.d}`;
    }

    function readCoordinate(axis) {
      const numeratorText =
        inputElements[`${axis}Numerator`].value.trim();

      const denominatorText =
        inputElements[`${axis}Denominator`].value.trim();

      if (!/^-?\d+$/.test(numeratorText)) {
        return null;
      }

      const numerator = Number(numeratorText);

      if (!Number.isSafeInteger(numerator)) {
        return null;
      }

      if (!game.inputModes[axis]) {
        return fraction(numerator, 1);
      }

      if (!/^\d+$/.test(denominatorText)) {
        return null;
      }

      const denominator = Number(denominatorText);

      if (
        !Number.isSafeInteger(denominator) ||
        denominator === 0
      ) {
        return null;
      }

      return fraction(numerator, denominator);
    }

    // =====================================
    // 二次関数の表示・問題生成
    // =====================================

    function coefficientTerm(value, variable, first = false) {
      if (value === 0) {
        return "";
      }

      const absolute = Math.abs(value);

      const numberPart =
        absolute === 1 && variable
          ? ""
          : String(absolute);

      if (first) {
        return `${value < 0 ? "−" : ""}${numberPart}${variable}`;
      }

      return ` ${value < 0 ? "−" : "+"} ${numberPart}${variable}`;
    }

    function mathVariables(text) {
      return text
        .replace(/x/g, "𝑥")
        .replace(/y/g, "𝑦");
    }

    function polynomialText(a, b, c) {
      let result = coefficientTerm(a, "x²", true);
      result += coefficientTerm(b, "x");
      result += coefficientTerm(c, "");

      return mathVariables(`y = ${result}`);
    }

    function completedSquareText(card) {
      const h = card.h;
      const k = card.k;

      let bracket;

      if (h.n === 0) {
        bracket = "x";
      } else if (h.n > 0) {
        bracket = `x − ${absFractionText(h)}`;
      } else {
        bracket = `x + ${absFractionText(h)}`;
      }

      let aText = "";

      if (card.a === -1) {
        aText = "−";
      } else if (card.a !== 1) {
        aText = String(card.a);
      }

      let kText = "";

      if (k.n > 0) {
        kText = ` + ${absFractionText(k)}`;
      } else if (k.n < 0) {
        kText = ` − ${absFractionText(k)}`;
      }

      const squareTerm = h.n === 0
        ? "x²"
        : `(${bracket})²`;

      return mathVariables(`y = ${aText}${squareTerm}${kText}`);
    }

    function makeCard(a, b, c) {
      /*
        頂点：
        x = -b / (2a)
        y = (4ac - b²) / (4a)

        fraction() によって約分した値を保存します。
      */

      const h = fraction(-b, 2 * a);
      const k = fraction(4 * a * c - b * b, 4 * a);

      return {
        a,
        b,
        c,
        h,
        k,
        isFraction: h.d !== 1 || k.d !== 1,
        signature: `${a},${b},${c}`
      };
    }

    const integerPool = [];
    const fractionPool = [];

    function buildCardPools() {
      const aValues = [-3, -2, -1, 1, 2, 3];

      for (const a of aValues) {
        for (let b = -8; b <= 8; b++) {
          for (let c = -6; c <= 6; c++) {
            const card = makeCard(a, b, c);

            if (!card.isFraction) {
              if (
                card.h.n >= -2 &&
                card.h.n <= 2 &&
                card.k.n >= -2 &&
                card.k.n <= 2
              ) {
                integerPool.push(card);
              }
            } else {
              const hValue = card.h.n / card.h.d;
              const kValue = card.k.n / card.k.d;

              if (
                card.h.d <= 6 &&
                card.k.d <= 12 &&
                Math.abs(hValue) <= 3 &&
                Math.abs(kValue) <= 5
              ) {
                fractionPool.push(card);
              }
            }
          }
        }
      }
    }

    buildCardPools();

    function randomItem(array) {
      return array[Math.floor(Math.random() * array.length)];
    }

    function coordinateKey(x, y) {
      return `${x},${y}`;
    }

    function isEmptyCoordinate(x, y) {
      const row = yValues.indexOf(y);
      const col = xValues.indexOf(x);

      return (
        row !== -1 &&
        col !== -1 &&
        game.board[row][col] === null
      );
    }

    function getEmptyCount() {
      return game.board
        .flat()
        .filter((cell) => cell === null)
        .length;
    }

    /*
      初級：平方完成された形
      中級：両方が混在するよう少ない形式を補充
      上級・超級：平方完成前の形
    */
    function chooseDisplayForm() {
      if (game.level === "beginner") {
        return "completed";
      }

      if (game.level === "intermediate") {
        const completedCount = game.cards.filter(
          (card) => card.displayForm === "completed"
        ).length;

        const expandedCount = game.cards.filter(
          (card) => card.displayForm === "expanded"
        ).length;

        if (completedCount < expandedCount) {
          return "completed";
        }

        if (expandedCount < completedCount) {
          return "expanded";
        }

        return Math.random() < 0.5
          ? "completed"
          : "expanded";
      }

      return "expanded";
    }

    /*
      場に残ったカードは変更せず、
      空いた位置にカードを補充します。
    */
    function addRandomCard(type) {
      const usedSignatures = new Set(
        game.cards.map((card) => card.signature)
      );

      const usedCoordinates = new Set(
        game.cards
          .filter((card) => !card.isFraction)
          .map((card) => coordinateKey(card.h.n, card.k.n))
      );

      const pool =
        type === "fraction"
          ? fractionPool
          : integerPool;

      const candidates = pool.filter((card) => {
        /*
          超級では、約分後の y 座標の分子の
          絶対値が 11 以下の問題だけを出題します。
        */
        if (
          game.level === "expert" &&
          Math.abs(card.k.n) > 11
        ) {
          return false;
        }

        if (usedSignatures.has(card.signature)) {
          return false;
        }

        if (card.isFraction) {
          return game.allowFractions && getEmptyCount() > 0;
        }

        const key = coordinateKey(card.h.n, card.k.n);

        return (
          isEmptyCoordinate(card.h.n, card.k.n) &&
          !usedCoordinates.has(key)
        );
      });

      if (candidates.length === 0) {
        return false;
      }

      const baseCard = randomItem(candidates);

      const card = {
        ...baseCard,
        displayForm: chooseDisplayForm()
      };

      const index = game.refillIndex !== null
        ? game.refillIndex
        : Math.floor(Math.random() * (game.cards.length + 1));

      game.cards.splice(index, 0, card);
      game.refillIndex = null;

      return true;
    }

    function refillCards() {
      if (game.allowFractions) {
        let fractionCount = game.cards.filter(
          (card) => card.isFraction
        ).length;

        while (
          game.cards.length < CARD_COUNT &&
          fractionCount < 2
        ) {
          if (!addRandomCard("fraction")) {
            break;
          }

          fractionCount++;
        }
      }

      while (game.cards.length < CARD_COUNT) {
        if (!addRandomCard("integer")) {
          break;
        }
      }

      if (game.allowFractions) {
        while (game.cards.length < CARD_COUNT) {
          if (!addRandomCard("fraction")) {
            break;
          }
        }
      }
    }

    // =====================================
    // カードの文字サイズ調整
    // =====================================

    let fitCardsFrame = null;

    function fitCardFormulas() {
      const formulas = cardsElement.querySelectorAll(".formula");

      formulas.forEach((formula) => {
        /*
          一度標準サイズに戻し、
          実際の横幅に合わせて縮小します。
        */
        formula.style.fontSize = "";

        const availableWidth = formula.clientWidth;
        const textWidth = formula.scrollWidth;
        const baseSize = parseFloat(getComputedStyle(formula).fontSize);

        if (
          availableWidth > 0 &&
          textWidth > availableWidth &&
          Number.isFinite(baseSize)
        ) {
          const fittedSize =
            baseSize * (availableWidth / textWidth) * 0.98;

          formula.style.fontSize = `${fittedSize}px`;
        }
      });
    }

    function scheduleFitCardFormulas() {
      if (fitCardsFrame !== null) {
        cancelAnimationFrame(fitCardsFrame);
      }

      fitCardsFrame = requestAnimationFrame(() => {
        fitCardsFrame = null;
        fitCardFormulas();
      });
    }

    /*
      画面の回転やウィンドウサイズの変更時にも
      カードの文字サイズを再調整します。
    */
    window.addEventListener("resize", scheduleFitCardFormulas);

    if ("ResizeObserver" in window) {
      let previousCardsWidth = 0;

      const cardsResizeObserver = new ResizeObserver((entries) => {
        const width = entries[0].contentRect.width;

        if (width !== previousCardsWidth) {
          previousCardsWidth = width;
          scheduleFitCardFormulas();
        }
      });

      cardsResizeObserver.observe(cardsElement);
    }

    /*
      外部フォントの読み込み後にも再調整します。
    */
    if (document.fonts && document.fonts.ready) {
      document.fonts.ready.then(scheduleFitCardFormulas);
    }

    // =====================================
    // 座標入力
    // =====================================

    function resetInputs() {
      Object.values(inputElements).forEach((input) => {
        input.value = "";
      });

      game.inputModes = {
        x: false,
        y: false
      };

      game.activeInput = "xNumerator";
    }

    function renderInputModes() {
      for (const axis of ["x", "y"]) {
        const isFraction = game.inputModes[axis];

        const integerButton = $(`${axis}IntegerMode`);
        const fractionButton = $(`${axis}FractionMode`);

        const numerator = inputElements[`${axis}Numerator`];
        const denominator = inputElements[`${axis}Denominator`];
        const line = $(`${axis}FractionLine`);

        integerButton.classList.toggle("active", !isFraction);
        fractionButton.classList.toggle("active", isFraction);

        integerButton.setAttribute(
          "aria-pressed",
          String(!isFraction)
        );

        fractionButton.setAttribute(
          "aria-pressed",
          String(isFraction)
        );

        numerator.placeholder = isFraction ? "分子" : "整数";

        denominator.classList.toggle("hidden", !isFraction);
        line.classList.toggle("hidden", !isFraction);
      }
    }

    function renderActiveInput() {
      for (const [name, input] of Object.entries(inputElements)) {
        input.classList.toggle(
          "active",
          game.activeInput === name
        );
      }
    }

    function setInputMode(axis, isFraction) {
      if (!game || game.phase !== "answer") {
        return;
      }

      if (timeHasExpired()) {
        handleTimeout();
        return;
      }

      if (game.inputModes[axis] !== isFraction) {
        game.inputModes[axis] = isFraction;

        if (!isFraction) {
          inputElements[`${axis}Denominator`].value = "";
        }
      }

      game.activeInput = `${axis}Numerator`;

      renderInputModes();
      renderActiveInput();
    }

    function handleKey(key) {
      if (!game || game.phase !== "answer") {
        return;
      }

      if (timeHasExpired()) {
        handleTimeout();
        return;
      }

      const input = inputElements[game.activeInput];
      const isDenominator =
        game.activeInput.endsWith("Denominator");

      if (key === "back") {
        input.value = input.value.slice(0, -1);
      } else if (key === "minus") {
        const target = isDenominator
          ? inputElements[
              game.activeInput.replace(
                "Denominator",
                "Numerator"
              )
            ]
          : input;

        if (!target.value.startsWith("-")) {
          target.value = `-${target.value}`;
        }
      } else if (/^\d$/.test(key)) {
        if (input.value.length < 10) {
          input.value += key;
        }
      }
    }

    // =====================================
    // 表示
    // =====================================

    function setStatus(text, type = "") {
      statusElement.textContent = text;
      statusElement.className = `status ${type}`.trim();
    }

    function showExplanation(card) {
      if (!card) {
        explanationElement.classList.add("hidden");
        explanationElement.textContent = "";
        return;
      }

      explanationElement.classList.remove("hidden");

      explanationElement.innerHTML = `
        <strong>平方完成</strong><br>
        <span class="math">
          ${polynomialText(card.a, card.b, card.c)}
        </span><br>
        <span class="math">
          ${completedSquareText(card)}
        </span><br>
        頂点：
        <span class="math">
          (${fractionText(card.h)}, ${fractionText(card.k)})
        </span>
      `;
    }

    function renderBoard() {
      boardElement.innerHTML = "";

      for (let row = 0; row < 5; row++) {
        for (let col = 0; col < 5; col++) {
          const value = game.board[row][col];
          const button = document.createElement("button");

          button.type = "button";
          button.className = "cell";

          if (value === "blue") {
            button.classList.add("blue");
          }

          if (value === "red") {
            button.classList.add("red");
          }

          const isWinningCell = game.winningCells.some(
            ([winningRow, winningCol]) =>
              winningRow === row && winningCol === col
          );

          if (isWinningCell) {
            button.classList.add("winning");
          }

          const canChoose =
            game.phase === "chooseCell" &&
            value === null;

          if (canChoose) {
            button.classList.add("available");
          }

          button.disabled = !canChoose;

          const cellName =
            value === "blue"
              ? "青"
              : value === "red"
                ? "赤"
                : "空き";

          button.setAttribute(
            "aria-label",
            `座標 ${xValues[col]}, ${yValues[row]} ${cellName}`
          );

          button.addEventListener("click", () => {
            chooseFractionCell(row, col);
          });

          boardElement.appendChild(button);
        }
      }
    }

    function renderCards() {
      cardsElement.innerHTML = "";

      game.cards.forEach((card, index) => {
        const button = document.createElement("button");

        button.type = "button";
        button.className = "card";

        if (game.selectedCard === card) {
          button.classList.add("selected");
        }

        button.disabled = !(
          game.phase === "selectCard" ||
          game.phase === "answer"
        );

        const label = document.createElement("span");
        label.className = "card-label";
        label.textContent =
          `カード ${String.fromCharCode(65 + index)}`;

        const formula = document.createElement("span");
        formula.className = "formula";

        formula.textContent =
          card.displayForm === "completed"
            ? completedSquareText(card)
            : polynomialText(card.a, card.b, card.c);

        button.appendChild(label);
        button.appendChild(formula);

        button.addEventListener("click", () => {
          selectCard(card);
        });

        cardsElement.appendChild(button);
      });

      scheduleFitCardFormulas();
    }

    function renderHeader() {
      const turnBadge = $("turnBadge");

      if (game.phase === "ended") {
        turnBadge.textContent = "ゲーム終了";
        turnBadge.className = "badge";
      } else {
        turnBadge.textContent =
          `${playerName(game.currentPlayer)}のターン`;

        turnBadge.className =
          `badge turn-${game.currentPlayer}`;
      }

      $("turnCount").textContent =
        `ターン ${game.turnNumber} / ${MAX_TURNS}　` +
        `レベル：${levelName(game.level)}`;
    }

    function render() {
      renderHeader();
      renderBoard();
      renderCards();
      renderInputModes();
      renderActiveInput();

      answerBox.classList.toggle(
        "hidden",
        game.phase !== "answer"
      );

      $("nextButton").classList.toggle(
        "hidden",
        game.phase !== "turnResult"
      );

      $("playAgainButton").classList.toggle(
        "hidden",
        game.phase !== "ended"
      );
    }

    // =====================================
    // 画面中央の時間表示
    // =====================================

    function hideTimeOverlay() {
      if (overlayTimeoutId !== null) {
        clearTimeout(overlayTimeoutId);
        overlayTimeoutId = null;
      }

      timeOverlay.className = "time-overlay hidden";
      timeOverlayText.textContent = "";
    }

    function showHalfNotice(seconds) {
      hideTimeOverlay();

      timeOverlay.className = "time-overlay half";
      timeOverlayText.textContent = `残り${seconds}秒`;

      overlayTimeoutId = setTimeout(() => {
        hideTimeOverlay();
      }, 2000);
    }

    function showCountdown(seconds) {
      if (overlayTimeoutId !== null) {
        clearTimeout(overlayTimeoutId);
        overlayTimeoutId = null;
      }

      timeOverlay.className = "time-overlay countdown";
      timeOverlayText.textContent = String(seconds);

      timeOverlayText.style.animation = "none";
      void timeOverlayText.offsetWidth;
      timeOverlayText.style.animation = "";
    }

    // =====================================
    // タイマー
    // =====================================

    function stopTimer() {
      if (timerId !== null) {
        clearInterval(timerId);
        timerId = null;
      }

      hideTimeOverlay();
    }

    function updateTimerDisplay() {
      if (!game) {
        return;
      }

      const timerBadge = $("timerBadge");

      if (game.timeLimit === 0) {
        timerBadge.textContent = "時間制限なし";
        timerBadge.classList.remove("timer-warning");
        return;
      }

      const remaining = Math.max(
        0,
        Math.ceil((game.deadline - Date.now()) / 1000)
      );

      timerBadge.textContent = `残り ${remaining}秒`;

      timerBadge.classList.toggle(
        "timer-warning",
        remaining <= 10
      );

      const activePhase = [
        "selectCard",
        "answer",
        "chooseCell"
      ].includes(game.phase);

      if (!activePhase) {
        return;
      }

      if (remaining <= 0) {
        handleTimeout();
        return;
      }

      const halfTime = Math.ceil(game.timeLimit / 2);

      if (
        !game.halfNoticeShown &&
        remaining <= halfTime
      ) {
        game.halfNoticeShown = true;

        if (remaining > 5) {
          showHalfNotice(remaining);
        }
      }

      if (
        remaining <= 5 &&
        remaining !== game.lastCountdownShown
      ) {
        game.lastCountdownShown = remaining;
        showCountdown(remaining);
      }
    }

    function startTimer() {
      stopTimer();

      game.halfNoticeShown = false;
      game.lastCountdownShown = null;

      if (game.timeLimit === 0) {
        updateTimerDisplay();
        return;
      }

      game.deadline = Date.now() + game.timeLimit * 1000;

      updateTimerDisplay();
      timerId = setInterval(updateTimerDisplay, 100);
    }

    function timeHasExpired() {
      return (
        game.timeLimit !== 0 &&
        Date.now() >= game.deadline
      );
    }

    // =====================================
    // ゲーム開始・ターン
    // =====================================

    function startGame() {
      const selectedTime = document.querySelector(
        'input[name="timeLimit"]:checked'
      ).value;

      const selectedLevel = document.querySelector(
        'input[name="level"]:checked'
      ).value;

      game = {
        board: Array.from(
          { length: 5 },
          () => Array(5).fill(null)
        ),
        cards: [],
        refillIndex: null,
        currentPlayer: "blue",
        selectedCard: null,
        phase: "selectCard",
        timeLimit: Number(selectedTime),
        level: selectedLevel,
        allowFractions: selectedLevel === "expert",
        deadline: 0,
        turnNumber: 1,
        inputModes: {
          x: false,
          y: false
        },
        activeInput: "xNumerator",
        winningCells: [],
        halfNoticeShown: false,
        lastCountdownShown: null
      };

      resetInputs();
      refillCards();

      setupScreen.classList.add("hidden");
      gameScreen.classList.remove("hidden");

      showExplanation(null);
      setStatus("場のカードを１枚選んでください。");

      render();
      startTimer();

      /*
        ゲーム画面を開いた後、
        実際の画面幅に合わせて文字を調整します。
      */
      scheduleFitCardFormulas();

      window.scrollTo(0, 0);
    }

    function beginNextTurn() {
      if (game.phase !== "turnResult") {
        return;
      }

      if (game.turnNumber >= MAX_TURNS) {
        endGame("40ターン終了。引き分けです。");
        return;
      }

      game.currentPlayer =
        game.currentPlayer === "blue" ? "red" : "blue";

      game.turnNumber++;
      game.selectedCard = null;
      game.phase = "selectCard";

      resetInputs();
      refillCards();
      showExplanation(null);
      setStatus("場のカードを１枚選んでください。");

      render();
      startTimer();
    }

    function selectCard(card) {
      if (
        game.phase !== "selectCard" &&
        game.phase !== "answer"
      ) {
        return;
      }

      if (timeHasExpired()) {
        handleTimeout();
        return;
      }

      if (game.selectedCard !== card) {
        resetInputs();
      }

      game.selectedCard = card;
      game.phase = "answer";

      setStatus(
        "頂点の座標を入力してください。他のカードを直接タップして選び直すこともできます。"
      );

      render();
    }

    function cancelCardSelection() {
      if (game.phase !== "answer") {
        return;
      }

      if (timeHasExpired()) {
        handleTimeout();
        return;
      }

      game.selectedCard = null;
      game.phase = "selectCard";

      resetInputs();

      setStatus("場のカードを１枚選んでください。");
      render();
    }

    function removeSelectedCard() {
      if (!game.selectedCard) {
        return;
      }

      const index = game.cards.indexOf(game.selectedCard);

      if (index !== -1) {
        game.refillIndex = index;
        game.cards.splice(index, 1);
      }
    }

    // =====================================
    // 回答
    // =====================================

    function submitAnswer() {
      if (game.phase !== "answer") {
        return;
      }

      if (timeHasExpired()) {
        handleTimeout();
        return;
      }

      const answerX = readCoordinate("x");
      const answerY = readCoordinate("y");

      if (!answerX || !answerY) {
        setStatus(
          "x座標とy座標を入力してください。分数の分母には０以外の数を入力してください。",
          "error"
        );

        return;
      }

      const card = game.selectedCard;

      const correct =
        fractionEquals(answerX, card.h) &&
        fractionEquals(answerY, card.k);

      if (!correct) {
        stopTimer();
        removeSelectedCard();

        game.phase = "turnResult";

        showExplanation(card);

        setStatus(
          "不正解。マスを獲得できませんでした。",
          "error"
        );

        refillCards();
        render();
        return;
      }

      if (card.isFraction) {
        game.phase = "chooseCell";

        showExplanation(card);

        setStatus(
          "正解！ 頂点に分数を含むので、好きな空きマスを選んでください。",
          "success"
        );

        render();
        return;
      }

      stopTimer();

      const row = yValues.indexOf(card.k.n);
      const col = xValues.indexOf(card.h.n);

      if (
        row === -1 ||
        col === -1 ||
        game.board[row][col] !== null
      ) {
        removeSelectedCard();
        game.phase = "turnResult";

        showExplanation(card);

        setStatus(
          "このマスには塗れません。ターンを終了します。",
          "error"
        );

        refillCards();
        render();
        return;
      }

      game.board[row][col] = game.currentPlayer;

      removeSelectedCard();
      showExplanation(card);
      finishPlacement(row, col);
    }

    function chooseFractionCell(row, col) {
      if (game.phase !== "chooseCell") {
        return;
      }

      if (timeHasExpired()) {
        handleTimeout();
        return;
      }

      if (game.board[row][col] !== null) {
        return;
      }

      stopTimer();

      game.board[row][col] = game.currentPlayer;

      removeSelectedCard();
      finishPlacement(row, col);
    }

    function finishPlacement(row, col) {
      const winningCells = findWinningLine(
        row,
        col,
        game.currentPlayer
      );

      if (winningCells.length > 0) {
        game.winningCells = winningCells;

        endGame(
          `${playerName(game.currentPlayer)}の勝ち！ ３マス並びました。`
        );
        return;
      }

      if (getEmptyCount() === 0) {
        endGame("盤面がすべて埋まりました。引き分けです。");
        return;
      }

      game.phase = "turnResult";

      setStatus(
        `マスを${playerName(game.currentPlayer)}で塗りました。`,
        "success"
      );

      refillCards();
      render();
    }

    function handleTimeout() {
      if (
        !["selectCard", "answer", "chooseCell"].includes(game.phase)
      ) {
        return;
      }

      stopTimer();

      const card = game.selectedCard;
      const wasChoosingCell = game.phase === "chooseCell";

      if (card) {
        removeSelectedCard();
        showExplanation(card);
      } else {
        showExplanation(null);
      }

      game.phase = "turnResult";

      setStatus(
        wasChoosingCell
          ? "時間切れ。マスを決定できなかったため、塗れませんでした。"
          : "時間切れ。マスを獲得できませんでした。",
        "error"
      );

      refillCards();
      render();
    }

    // =====================================
    // 勝敗判定
    // =====================================

    function findWinningLine(row, col, player) {
      const directions = [
        [0, 1],
        [1, 0],
        [1, 1],
        [1, -1]
      ];

      for (const [dr, dc] of directions) {
        const line = [[row, col]];

        for (const sign of [-1, 1]) {
          let r = row + dr * sign;
          let c = col + dc * sign;

          while (
            r >= 0 &&
            r < 5 &&
            c >= 0 &&
            c < 5 &&
            game.board[r][c] === player
          ) {
            line.push([r, c]);

            r += dr * sign;
            c += dc * sign;
          }
        }

        if (line.length >= 3) {
          return line;
        }
      }

      return [];
    }

    function endGame(message) {
      stopTimer();

      game.phase = "ended";

      setStatus(message, "success");
      render();
    }

    function returnToSetup() {
      stopTimer();

      gameScreen.classList.add("hidden");
      setupScreen.classList.remove("hidden");

      game = null;

      window.scrollTo(0, 0);
    }

    // =====================================
    // イベント
    // =====================================

    $("startButton").addEventListener(
      "click",
      startGame
    );

    $("resetButton").addEventListener("click", () => {
      if (confirm("ゲームを終了して設定画面に戻りますか？")) {
        returnToSetup();
      }
    });

    $("playAgainButton").addEventListener(
      "click",
      returnToSetup
    );

    $("nextButton").addEventListener(
      "click",
      beginNextTurn
    );

    $("submitButton").addEventListener(
      "click",
      submitAnswer
    );

    $("cancelButton").addEventListener(
      "click",
      cancelCardSelection
    );

    $("xIntegerMode").addEventListener("click", () => {
      setInputMode("x", false);
    });

    $("xFractionMode").addEventListener("click", () => {
      setInputMode("x", true);
    });

    $("yIntegerMode").addEventListener("click", () => {
      setInputMode("y", false);
    });

    $("yFractionMode").addEventListener("click", () => {
      setInputMode("y", true);
    });

    for (const [name, input] of Object.entries(inputElements)) {
      input.addEventListener("click", () => {
        if (!game || game.phase !== "answer") {
          return;
        }

        if (timeHasExpired()) {
          handleTimeout();
          return;
        }

        game.activeInput = name;
        renderActiveInput();
      });
    }

    $("keypad").addEventListener("click", (event) => {
      const button = event.target.closest("button[data-key]");

      if (!button) {
        return;
      }

      handleKey(button.dataset.key);
    });

    document.addEventListener("visibilitychange", () => {
      if (
        !document.hidden &&
        game &&
        ["selectCard", "answer", "chooseCell"].includes(game.phase)
      ) {
        updateTimerDisplay();
        scheduleFitCardFormulas();
      }
    });
  </script>
</body>
</html>
