# xmas
html_code = """<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>🎄 聖誕交換禮物活動｜形容詞秘密配對 🎁</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans TC', sans-serif;
      background: radial-gradient(circle at top, #143326 0%, #0b1c15 60%, #07120e 100%);
      color: #f8fafc;
      min-height: 100vh;
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.06);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }
    .gold-border {
      border: 1px solid rgba(250, 204, 21, 0.4);
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: float 3s ease-in-out infinite;
    }
  </style>
</head>
<body class="pb-16">
  <!-- Header -->
  <header class="pt-8 pb-6 px-4 text-center max-w-2xl mx-auto">
    <div id="topBadge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-900/50 border border-red-500/40 text-red-200 text-xs font-medium mb-3">
      <span>🎅 <span id="badgeCount">4</span>人秘密任務</span>
      <span>•</span>
      <span>預算 <span id="badgeBudget">NT$800</span> 以下</span>
    </div>
    <h1 class="text-2xl sm:text-4xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-300 to-amber-200 drop-shadow">
      🎄 聖誕交換禮物活動 🎁
    </h1>
    <p class="text-lg sm:text-xl font-bold text-emerald-300 mt-1">｜形容詞秘密配對計畫｜</p>
    <p class="text-xs sm:text-sm text-slate-300 mt-2 max-w-md mx-auto leading-relaxed">
      透過一個形容詞，猜猜對方最近需要什麼，也讓收到禮物的人感受到一點小小的驚喜！
    </p>

    <!-- Mode Switcher -->
    <div class="mt-5 inline-flex p-1 rounded-xl bg-black/40 border border-white/10">
      <button id="btnModeOnline" onclick="switchMode('online')" class="px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-emerald-600 text-white shadow">
        ☁️ 線上房間模式
      </button>
      <button id="btnModeLocal" onclick="switchMode('local')" class="px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition text-slate-300 hover:text-white">
        📱 單機輪流傳閱模式
      </button>
    </div>
  </header>

  <main class="max-w-2xl mx-auto px-4 space-y-6">
    <!-- Custom Activity Settings (Count & Budget) -->
    <section class="glass-card rounded-2xl p-5 gold-border">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-base font-bold text-amber-300">⚙️ 自訂活動人數與預算</h2>
        <span id="settingsLockHint" class="text-[11px] text-slate-400">抽籤前可隨時調整</span>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-xs text-slate-300 mb-1.5">參加人數（2～20 人）</label>
          <div class="flex items-center gap-2">
            <input id="settingCountInput" type="number" min="2" max="20" value="4"
              onchange="updateSettings()"
              class="w-24 px-3 py-2 rounded-xl bg-black/40 border border-white/15 text-sm text-white font-mono focus:outline-none focus:border-amber-400" />
            <div class="flex gap-1.5 flex-wrap">
              <button type="button" onclick="quickSetCount(4)" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-emerald-600/40 text-xs">4人</button>
              <button type="button" onclick="quickSetCount(6)" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-emerald-600/40 text-xs">6人</button>
              <button type="button" onclick="quickSetCount(8)" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-emerald-600/40 text-xs">8人</button>
            </div>
          </div>
        </div>

        <div>
          <label class="block text-xs text-slate-300 mb-1.5">禮物預算上限（NT$）</label>
          <div class="flex items-center gap-2">
            <span class="text-xs text-amber-300 font-bold">NT$</span>
            <input id="settingBudgetInput" type="number" min="0" step="50" value="800"
              onchange="updateSettings()"
              class="w-28 px-3 py-2 rounded-xl bg-black/40 border border-white/15 text-sm text-white font-mono focus:outline-none focus:border-amber-400" />
            <div class="flex gap-1.5 flex-wrap">
              <button type="button" onclick="quickSetBudget(500)" class="px-2 py-1.5 rounded-lg bg-white/10 hover:bg-emerald-600/40 text-xs">$500</button>
              <button type="button" onclick="quickSetBudget(800)" class="px-2 py-1.5 rounded-lg bg-white/10 hover:bg-emerald-600/40 text-xs">$800</button>
              <button type="button" onclick="quickSetBudget(1000)" class="px-2 py-1.5 rounded-lg bg-white/10 hover:bg-emerald-600/40 text-xs">$1000</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Online Room Control -->
    <section id="onlineRoomPanel" class="glass-card rounded-2xl p-5">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <div>
          <h2 class="text-base font-bold text-amber-300 flex items-center gap-1.5">
            <span>🔗 連線房間設定</span>
            <span id="syncBadge" class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">已就緒</span>
          </h2>
          <p class="text-xs text-slate-300 mt-0.5">輸入相同的 6 碼房間代碼，夥伴就能在各自裝置登記與開獎（支援跨裝置同步與網址分享）。</p>
        </div>
        <button onclick="createNewRoom()" class="shrink-0 px-3 py-1.5 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-200 border border-amber-400/40 text-xs font-bold transition">
          ✨ 建立新房間
        </button>
      </div>

      <div class="flex flex-col sm:flex-row gap-2">
        <input id="roomCodeInput" type="text" maxlength="6" placeholder="輸入 6 碼房間代碼 (例如: XMAS26)"
          class="flex-1 px-3.5 py-2.5 rounded-xl bg-black/40 border border-white/15 text-white font-mono text-sm uppercase tracking-widest focus:outline-none focus:border-amber-400" />
        <button onclick="joinRoom()" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm transition">
          進入房間
        </button>
        <button onclick="copyInviteText()" class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-amber-200 font-bold text-sm transition flex items-center justify-center gap-1">
          <span>📋 複製邀請</span>
        </button>
      </div>
      <div id="roomStatusMsg" class="text-xs text-emerald-300 mt-2 hidden"></div>
    </section>

    <!-- Rules Accordion -->
    <section class="glass-card rounded-2xl overflow-hidden">
      <button onclick="toggleRules()" class="w-full px-5 py-3.5 flex items-center justify-between text-left hover:bg-white/5 transition">
        <span class="font-bold text-sm text-amber-200 flex items-center gap-2">
          <span>📜 活動規則與小約定（點我展開/收合）</span>
        </span>
        <span id="rulesArrow" class="text-slate-400 text-xs">▼</span>
      </button>
      <div id="rulesContent" class="px-5 pb-5 pt-1 text-xs sm:text-sm text-slate-200 space-y-3 border-t border-white/10">
        <div class="grid sm:grid-cols-2 gap-3 pt-2">
          <div class="p-3 rounded-xl bg-black/30 border border-white/5">
            <div class="font-bold text-amber-300 mb-1">一、人數與預算</div>
            <p class="text-slate-300 text-xs leading-relaxed">
              共 <strong id="ruleCountText" class="text-white">4 人</strong>參加，每人準備一份 <strong id="ruleBudgetText" class="text-white">NT$800 以下</strong> 的禮物（實用、有趣或能帶來驚喜）。
            </p>
          </div>
          <div class="p-3 rounded-xl bg-black/30 border border-white/5">
            <div class="font-bold text-amber-300 mb-1">二、形容詞許願規則</div>
            <p class="text-slate-300 text-xs leading-relaxed">
              寫下一個「最近自己需要的東西」的形容詞，<strong class="text-red-300">不能直接透露商品名</strong>，也不能直接問對方想要什麼！
            </p>
          </div>
        </div>
        <div class="p-3 rounded-xl bg-black/30 border border-white/5">
          <div class="font-bold text-emerald-300 mb-1">三、交換方式與小約定</div>
          <ul class="list-disc list-inside text-xs text-slate-300 space-y-1">
            <li>包裝好禮物並附上一張小卡片，透過郵寄或超商店到店寄給抽中的對象。</li>
            <li>收到禮物後約定同一天一起開箱，猜猜看送禮者是誰！</li>
            <li><span class="text-amber-200">小約定：</span>金額不超過 <span id="ruleBudgetSmall" class="font-bold">NT$800</span>、不送二手物品（全新未使用除外）、不暴雷、用心挑選最重要！</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Progress & Participants Status -->
    <section class="glass-card rounded-2xl p-5">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-base font-bold text-white flex items-center gap-2">
          <span>👥 參加者許願池</span>
          <span id="participantCount" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-400/30">0 / 4 人</span>
        </h2>
        <button onclick="resetRoomConfirm()" class="text-xs text-slate-400 hover:text-red-300 underline">
          清空重置
        </button>
      </div>

      <!-- Slots Grid -->
      <div id="slotsGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-4"></div>

      <!-- Registration Form -->
      <div id="registerBox" class="mt-4 pt-4 border-t border-white/10">
        <h3 class="text-sm font-bold text-emerald-300 mb-3">✍️ 登記你的秘密許願形容詞</h3>
        <div class="space-y-3">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs text-slate-300 mb-1">你的暱稱 / 名字 *</label>
              <input id="inputName" type="text" maxlength="12" placeholder="例如：小婷"
                class="w-full px-3.5 py-2.5 rounded-xl bg-black/40 border border-white/15 text-sm text-white focus:outline-none focus:border-emerald-400" />
            </div>
            <div>
              <label class="block text-xs text-slate-300 mb-1">設定 4 位數開獎密碼 (PIN) *</label>
              <input id="inputPin" type="password" inputmode="numeric" maxlength="4" placeholder="例如：1225"
                class="w-full px-3.5 py-2.5 rounded-xl bg-black/40 border border-white/15 text-sm text-white font-mono focus:outline-none focus:border-emerald-400" />
            </div>
          </div>

          <div>
            <label class="block text-xs text-slate-300 mb-1">最近自己需要的東西的「形容詞」* <span class="text-amber-300">(不可寫商品名！)</span></label>
            <input id="inputAdj" type="text" maxlength="20" placeholder="例如：療癒的、方便的、溫暖的..."
              class="w-full px-3.5 py-2.5 rounded-xl bg-black/40 border border-white/15 text-sm text-white focus:outline-none focus:border-emerald-400" />
            <div class="flex flex-wrap gap-1.5 mt-2">
              <span class="text-[11px] text-slate-400 self-center mr-1">靈感快選：</span>
              <button type="button" onclick="pickAdj('療癒的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">療癒的</button>
              <button type="button" onclick="pickAdj('方便的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">方便的</button>
              <button type="button" onclick="pickAdj('溫暖的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">溫暖的</button>
              <button type="button" onclick="pickAdj('可愛的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">可愛的</button>
              <button type="button" onclick="pickAdj('實用的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">實用的</button>
              <button type="button" onclick="pickAdj('放鬆的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">放鬆的</button>
              <button type="button" onclick="pickAdj('香香的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">香香的</button>
              <button type="button" onclick="pickAdj('解壓的')" class="px-2.5 py-1 rounded-full bg-white/10 hover:bg-emerald-600/40 text-xs text-slate-200 transition">解壓的</button>
            </div>
          </div>

          <div>
            <label class="block text-xs text-slate-300 mb-1">收件資訊（超商店到店門市、電話或郵寄地址）*</label>
            <input id="inputShipping" type="text" maxlength="80" placeholder="僅抽中要送禮給你的人看得到！"
              class="w-full px-3.5 py-2.5 rounded-xl bg-black/40 border border-white/15 text-sm text-white focus:outline-none focus:border-emerald-400" />
          </div>

          <button onclick="addParticipant()" class="w-full py-3 rounded-xl bg-gradient-to-r from-red-600 to-rose-600 hover:from-red-500 hover:to-rose-500 text-white font-bold text-sm shadow-lg shadow-red-950/50 transition">
            🎁 送出我的許願形容詞
          </button>
        </div>
      </div>

      <!-- Draw Action Box -->
      <div id="drawActionBox" class="hidden mt-4 pt-4 border-t border-white/10 text-center space-y-3">
        <div class="p-3 rounded-xl bg-amber-500/15 border border-amber-400/30 text-amber-200 text-xs sm:text-sm">
          🎉 參加者已全數集結！所有形容詞已公開，準備好進行秘密匿名配對了嗎？
        </div>
        <button onclick="executeSecretDraw()" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-amber-500 via-yellow-400 to-amber-500 hover:brightness-110 text-slate-950 font-black text-base shadow-lg shadow-amber-950/50 transition animate-float">
          🎲 啟動聖誕秘密配對抽籤！
        </button>
      </div>
    </section>

    <!-- Secret Reveal Box -->
    <section id="revealSection" class="hidden glass-card rounded-2xl p-5 gold-border space-y-4">
      <div class="text-center">
        <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 text-xs font-bold mb-2">
          ✨ 配對已完成！全程保密不暴雷
        </span>
        <h2 class="text-xl font-black text-amber-300">🔐 查看你的專屬送禮任務</h2>
        <p class="text-xs text-slate-300 mt-1">請選擇你的名字並輸入設定的 4 位數密碼，只會顯示「你要寄給誰」，絕不透露誰送給你！</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <div>
          <label class="block text-xs text-slate-300 mb-1">我是誰？</label>
          <select id="revealUserSelect" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-white/20 text-sm text-white focus:outline-none focus:border-amber-400"></select>
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">輸入你的 4 位數密碼</label>
          <input id="revealPinInput" type="password" inputmode="numeric" maxlength="4" placeholder="••••"
            class="w-full px-3.5 py-2.5 rounded-xl bg-black/40 border border-white/20 text-sm text-white font-mono focus:outline-none focus:border-amber-400" />
        </div>
      </div>

      <button onclick="unlockMyTarget()" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm transition">
        🔓 解鎖我的送禮對象與形容詞
      </button>

      <!-- Unlocked Result Card -->
      <div id="unlockedCard" class="hidden p-5 rounded-2xl bg-gradient-to-br from-red-950/90 via-slate-900/95 to-emerald-950/90 border-2 border-amber-400/60 shadow-2xl space-y-4">
        <div class="flex items-center justify-between border-b border-white/10 pb-3">
          <div>
            <div class="text-xs text-amber-300 font-bold">🎅 你的秘密送禮對象是</div>
            <div id="targetNameDisplay" class="text-2xl font-black text-white mt-0.5">---</div>
          </div>
          <button onclick="hideTargetCard()" class="px-3 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-xs text-slate-200">
            🙈 隱藏畫面
          </button>
        </div>

        <div class="p-4 rounded-xl bg-black/40 border border-amber-400/30 text-center">
          <div class="text-xs text-slate-300 mb-1">對方許願「最近需要的東西」形容詞：</div>
          <div id="targetAdjDisplay" class="text-2xl sm:text-3xl font-black text-amber-300 tracking-wide">「---」</div>
        </div>

        <div class="p-3.5 rounded-xl bg-white/5 border border-white/10 text-xs space-y-1.5">
          <div class="font-bold text-emerald-300">📦 寄送收件資訊（請妥善保存）：</div>
          <div id="targetShippingDisplay" class="text-slate-100 select-all break-all font-medium">---</div>
        </div>

        <div class="p-3 rounded-xl bg-amber-500/10 border border-amber-500/20 text-xs text-amber-200 space-y-1">
          <div class="font-bold">✅ 送禮前小檢查：</div>
          <label class="flex items-center gap-2 cursor-pointer">
            <input type="checkbox" class="accent-emerald-500" />
            <span>禮物金額在 <strong id="cardBudgetText">NT$800</strong> 以下，且為全新未使用</span>
          </label>
          <label class="flex items-center gap-2 cursor-pointer">
            <input type="checkbox" class="accent-emerald-500" />
            <span>已包裝好並附上一張聖誕小卡片（寄件人記得匿名或用代號！）</span>
          </label>
        </div>
      </div>
    </section>
  </main>

  <footer class="text-center text-xs text-slate-400 mt-10 px-4">
    🎄 聖誕交換禮物活動｜形容詞秘密配對計畫 • 願每份用心都能帶來驚喜 ✨
  </footer>

  <script>
    const APP_PREFIX = "xmas_gift_custom_";
    let currentMode = "online";
    let roomCode = "";
    let pollTimer = null;
    let state = {
      targetCount: 4,
      budget: 800,
      participants: [],
      assignments: null,
      drawnAt: null
    };

    window.addEventListener("DOMContentLoaded", () => {
      const urlParams = new URLSearchParams(window.location.search);
      const paramRoom = urlParams.get("room");
      const savedRoom = localStorage.getItem(APP_PREFIX + "last_room");

      if (paramRoom) {
        roomCode = paramRoom.toUpperCase().replace(/[^A-Z0-9]/g, "").slice(0, 6);
      } else if (savedRoom) {
        roomCode = savedRoom;
      } else {
        roomCode = generateRoomCode();
      }

      document.getElementById("roomCodeInput").value = roomCode;
      joinRoom(true);
    });

    function generateRoomCode() {
      const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
      let code = "";
      for (let i = 0; i < 6; i++) {
        code += chars.charAt(Math.floor(Math.random() * chars.length));
      }
      return code;
    }

    function quickSetCount(n) {
      document.getElementById("settingCountInput").value = n;
      updateSettings();
    }

    function quickSetBudget(b) {
      document.getElementById("settingBudgetInput").value = b;
      updateSettings();
    }

    async function updateSettings() {
      if (state.assignments) {
        alert("已完成抽籤，若要修改人數或預算請先按「清空重置」。");
        syncSettingsInputs();
        return;
      }

      let count = parseInt(document.getElementById("settingCountInput").value, 10);
      let budget = parseInt(document.getElementById("settingBudgetInput").value, 10);

      if (isNaN(count) || count < 2) count = 2;
      if (count > 20) count = 20;
      if (isNaN(budget) || budget < 0) budget = 800;

      if (state.participants.length > count) {
        alert(`目前已有 ${state.participants.length} 人登記，人數上限不能低於目前登記人數！`);
        count = state.participants.length;
      }

      state.targetCount = count;
      state.budget = budget;
      syncSettingsInputs();
      await saveState();
    }

    function syncSettingsInputs() {
      document.getElementById("settingCountInput").value = state.targetCount;
      document.getElementById("settingBudgetInput").value = state.budget;
    }

    function switchMode(mode) {
      currentMode = mode;
      const btnOnline = document.getElementById("btnModeOnline");
      const btnLocal = document.getElementById("btnModeLocal");
      const roomPanel = document.getElementById("onlineRoomPanel");

      if (mode === "online") {
        btnOnline.className = "px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-emerald-600 text-white shadow";
        btnLocal.className = "px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition text-slate-300 hover:text-white";
        roomPanel.classList.remove("hidden");
        joinRoom(true);
      } else {
        btnLocal.className = "px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-emerald-600 text-white shadow";
        btnOnline.className = "px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition text-slate-300 hover:text-white";
        roomPanel.classList.add("hidden");
        if (pollTimer) clearInterval(pollTimer);
        loadLocalState();
        render();
      }
    }

    function createNewRoom() {
      const newCode = generateRoomCode();
      document.getElementById("roomCodeInput").value = newCode;
      joinRoom();
    }

    async function joinRoom(silent = false) {
      const input = document.getElementById("roomCodeInput").value.trim().toUpperCase().replace(/[^A-Z0-9]/g, "");
      if (input.length < 4) {
        alert("請輸入 4～6 碼英文或數字的房間代碼！");
        return;
      }
      roomCode = input;
      localStorage.setItem(APP_PREFIX + "last_room", roomCode);

      try {
        const url = new URL(window.location.href);
        url.searchParams.set("room", roomCode);
        window.history.replaceState({}, "", url);
      } catch (e) {}

      await fetchOnlineState();
      render();

      if (!silent) {
        showRoomMsg(`✅ 已進入房間【${roomCode}】，快把邀請文案傳給夥伴吧！`);
      }

      if (pollTimer) clearInterval(pollTimer);
      pollTimer = setInterval(async () => {
        if (currentMode === "online") {
          await fetchOnlineState();
          render();
        }
      }, 4000);
    }

    function showRoomMsg(msg) {
      const el = document.getElementById("roomStatusMsg");
      el.textContent = msg;
      el.classList.remove("hidden");
      setTimeout(() => el.classList.add("hidden"), 5000);
    }

    // Cloud sync using keyvalue.immanuel.co with localStorage fallback
    function getCloudKey() {
      return encodeURIComponent(`${APP_PREFIX}${roomCode}`);
    }

    async function fetchOnlineState() {
      const badge = document.getElementById("syncBadge");
      try {
        const key = getCloudKey();
        const res = await fetch(`https://keyvalue.immanuel.co/api/KeyVal/GetValue/${key}`, { cache: "no-store" });
        if (res.ok) {
          const raw = await res.json();
          if (raw) {
            const parsed = typeof raw === "string" ? JSON.parse(raw) : raw;
            if (parsed && Array.isArray(parsed.participants)) {
              state = {
                targetCount: parsed.targetCount || 4,
                budget: parsed.budget ?? 800,
                participants: parsed.participants,
                assignments: parsed.assignments || null,
                drawnAt: parsed.drawnAt || null
              };
              localStorage.setItem(APP_PREFIX + "room_" + roomCode, JSON.stringify(state));
            }
          }
          badge.textContent = "☁️ 雲端已同步";
          badge.className = "text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/30";
        } else {
          const cached = localStorage.getItem(APP_PREFIX + "room_" + roomCode);
          if (cached) state = JSON.parse(cached);
          badge.textContent = "🆕 房間就緒";
        }
      } catch (err) {
        const cached = localStorage.getItem(APP_PREFIX + "room_" + roomCode);
        if (cached) state = JSON.parse(cached);
        badge.textContent = "⚠️ 離線暫存中";
        badge.className = "text-[11px] px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30";
      }
    }

    async function saveState() {
      if (currentMode === "local") {
        localStorage.setItem(APP_PREFIX + "local_mode", JSON.stringify(state));
        render();
        return;
      }

      localStorage.setItem(APP_PREFIX + "room_" + roomCode, JSON.stringify(state));
      render();

      try {
        const key = getCloudKey();
        const val = encodeURIComponent(JSON.stringify(state));
        await fetch(`https://keyvalue.immanuel.co/api/KeyVal/UpdateValue/${key}/${val}`, {
          method: "POST"
        });
      } catch (err) {
        console.warn("Cloud sync fallback to local:", err);
      }
    }

    function loadLocalState() {
      const saved = localStorage.getItem(APP_PREFIX + "local_mode");
      state = saved ? JSON.parse(saved) : {
        targetCount: 4,
        budget: 800,
        participants: [],
        assignments: null,
        drawnAt: null
      };
    }

    function toggleRules() {
      const content = document.getElementById("rulesContent");
      const arrow = document.getElementById("rulesArrow");
      content.classList.toggle("hidden");
      arrow.textContent = content.classList.contains("hidden") ? "▶" : "▼";
    }

    function pickAdj(word) {
      document.getElementById("inputAdj").value = word;
    }

    async function addParticipant() {
      if (state.participants.length >= state.targetCount) {
        alert(`參加人數已滿 ${state.targetCount} 人囉！`);
        return;
      }
      if (state.assignments) {
        alert("已經完成抽籤，無法再新增參加者！");
        return;
      }

      const name = document.getElementById("inputName").value.trim();
      const pin = document.getElementById("inputPin").value.trim();
      const adj = document.getElementById("inputAdj").value.trim();
      const shipping = document.getElementById("inputShipping").value.trim();

      if (!name) return alert("請輸入你的暱稱或名字！");
      if (!/^\d{4}$/.test(pin)) return alert("請設定 4 位數字的開獎密碼（例如：1225）！");
      if (!adj) return alert("請寫下一個「最近自己需要的東西」的形容詞！");
      if (!shipping) return alert("請填寫收件資訊，抽中你的人才能寄禮物給你喔！");

      if (state.participants.some(p => p.name === name)) {
        return alert("這個名字已經有人使用了，請換一個暱稱！");
      }

      if (currentMode === "online") {
        await fetchOnlineState();
        if (state.participants.length >= state.targetCount) {
          render();
          return alert(`剛剛最後一位夥伴已經搶先登記滿額（${state.targetCount} 人）囉！`);
        }
      }

      state.participants.push({
        id: "p_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        name,
        pin,
        adj,
        shipping
      });

      document.getElementById("inputName").value = "";
      document.getElementById("inputPin").value = "";
      document.getElementById("inputAdj").value = "";
      document.getElementById("inputShipping").value = "";

      await saveState();
    }

    async function removeParticipant(id) {
      if (state.assignments) return;
      const target = state.participants.find(p => p.id === id);
      if (!target) return;

      const checkPin = prompt(`請輸入【${target.name}】設定的 4 位數密碼以刪除資料：`);
      if (checkPin === null) return;
      if (checkPin !== target.pin) {
        alert("密碼錯誤，無法刪除他人的許願資料！");
        return;
      }

      state.participants = state.participants.filter(p => p.id !== id);
      await saveState();
    }

    async function executeSecretDraw() {
      if (state.participants.length !== state.targetCount) {
        alert(`需要湊齊 ${state.targetCount} 位參加者才能抽籤喔！`);
        return;
      }

      const ids = state.participants.map(p => p.id);
      let receivers = [...ids];
      let valid = false;

      while (!valid) {
        for (let i = receivers.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [receivers[i], receivers[j]] = [receivers[j], receivers[i]];
        }
        valid = ids.every((id, idx) => id !== receivers[idx]);
      }

      const assignments = {};
      ids.forEach((giverId, idx) => {
        assignments[giverId] = receivers[idx];
      });

      state.assignments = assignments;
      state.drawnAt = new Date().toISOString();
      await saveState();
    }

    function unlockMyTarget() {
      if (!state.assignments) return;
      const giverId = document.getElementById("revealUserSelect").value;
      const pin = document.getElementById("revealPinInput").value.trim();

      const giver = state.participants.find(p => p.id === giverId);
      if (!giver) return;

      if (pin !== giver.pin) {
        alert("❌ 密碼錯誤！請輸入你登記時設定的 4 位數密碼。");
        return;
      }

      const receiverId = state.assignments[giverId];
      const receiver = state.participants.find(p => p.id === receiverId);
      if (!receiver) return;

      document.getElementById("targetNameDisplay").textContent = receiver.name;
      document.getElementById("targetAdjDisplay").textContent = `「${receiver.adj}」`;
      document.getElementById("targetShippingDisplay").textContent = receiver.shipping;
      document.getElementById("cardBudgetText").textContent = `NT$${state.budget}`;
      document.getElementById("unlockedCard").classList.remove("hidden");
      document.getElementById("revealPinInput").value = "";
    }

    function hideTargetCard() {
      document.getElementById("unlockedCard").classList.add("hidden");
    }

    async function resetRoomConfirm() {
      if (!confirm("確定要清空目前所有參加者與抽籤結果，重新開始嗎？")) return;
      const keepCount = state.targetCount || 4;
      const keepBudget = state.budget ?? 800;
      state = {
        targetCount: keepCount,
        budget: keepBudget,
        participants: [],
        assignments: null,
        drawnAt: null
      };
      hideTargetCard();
      await saveState();
    }

    function copyInviteText() {
      const shareUrl = window.location.href;
      const text = `🎄 聖誕交換禮物活動｜形容詞秘密配對計畫 🎁\\n\\n` +
        `👥 人數：${state.targetCount} 人｜💰 預算：NT$${state.budget} 以下（全新不送二手）\\n` +
        `📝 規則：寫下一個「最近需要東西的形容詞」，不能直接講商品名！\\n\\n` +
        `👉 點開網址或輸入房間代碼【${roomCode}】一起登記抽籤：\\n${shareUrl}`;

      navigator.clipboard.writeText(text).then(() => {
        showRoomMsg("📋 邀請文案與房間代碼已複製！快貼到群組吧！");
      }).catch(() => {
        prompt("請手動複製以下邀請訊息：", text);
      });
    }

    function render() {
      syncSettingsInputs();
      const count = state.participants.length;
      const targetCount = state.targetCount || 4;
      const budget = state.budget ?? 800;

      document.getElementById("badgeCount").textContent = targetCount;
      document.getElementById("badgeBudget").textContent = `NT$${budget}`;
      document.getElementById("ruleCountText").textContent = `${targetCount} 人`;
      document.getElementById("ruleBudgetText").textContent = `NT$${budget} 以下`;
      document.getElementById("ruleBudgetSmall").textContent = `NT$${budget}`;
      document.getElementById("participantCount").textContent = `${count} / ${targetCount} 人`;

      const locked = !!state.assignments;
      document.getElementById("settingCountInput").disabled = locked;
      document.getElementById("settingBudgetInput").disabled = locked;
      document.getElementById("settingsLockHint").textContent = locked ? "已抽籤鎖定" : "抽籤前可隨時調整";

      const slotsGrid = document.getElementById("slotsGrid");
      slotsGrid.innerHTML = "";

      for (let i = 0; i < targetCount; i++) {
        const p = state.participants[i];
        if (p) {
          slotsGrid.innerHTML += `
            <div class="p-3.5 rounded-xl bg-emerald-950/60 border border-emerald-500/40 flex items-center justify-between">
              <div>
                <div class="flex items-center gap-2">
                  <span class="w-5 h-5 rounded-full bg-emerald-500 text-slate-950 font-black text-xs flex items-center justify-center">${i + 1}</span>
                  <span class="font-bold text-white text-sm">${escapeHtml(p.name)}</span>
                </div>
                <div class="mt-1.5 text-xs text-amber-300 font-bold">
                  許願形容詞：<span class="px-2 py-0.5 rounded bg-amber-400/20 text-amber-200">「${escapeHtml(p.adj)}」</span>
                </div>
              </div>
              ${!state.assignments ? `
                <button onclick="removeParticipant('${p.id}')" title="刪除修改" class="text-xs text-slate-400 hover:text-red-400 px-2 py-1">
                  ✕
                </button>
              ` : `<span class="text-xs text-emerald-400">✔ 已配對</span>`}
            </div>
          `;
        } else {
          slotsGrid.innerHTML += `
            <div class="p-3.5 rounded-xl bg-black/25 border border-dashed border-white/15 flex items-center gap-3 text-slate-500">
              <span class="w-5 h-5 rounded-full bg-white/10 text-slate-400 font-bold text-xs flex items-center justify-center">${i + 1}</span>
              <span class="text-xs">等待第 ${i + 1} 位夥伴加入許願...</span>
            </div>
          `;
        }
      }

      const registerBox = document.getElementById("registerBox");
      const drawActionBox = document.getElementById("drawActionBox");
      const revealSection = document.getElementById("revealSection");

      if (state.assignments) {
        registerBox.classList.add("hidden");
        drawActionBox.classList.add("hidden");
        revealSection.classList.remove("hidden");

        const select = document.getElementById("revealUserSelect");
        const prevVal = select.value;
        select.innerHTML = state.participants
          .map(p => `<option value="${p.id}">${escapeHtml(p.name)}</option>`)
          .join("");
        if (prevVal && state.participants.some(p => p.id === prevVal)) {
          select.value = prevVal;
        }
      } else if (count >= targetCount) {
        registerBox.classList.add("hidden");
        drawActionBox.classList.remove("hidden");
        revealSection.classList.add("hidden");
      } else {
        registerBox.classList.remove("hidden");
        drawActionBox.classList.add("hidden");
        revealSection.classList.add("hidden");
      }
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }
  </script>
</body>
</html>
"""

with open("custom_gift_exchange.html", "w", encoding="utf-8") as f:
    f.write(html_code)

print("Generated custom_gift_exchange.html")
