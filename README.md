<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>大江戸・三都都市運営伝 〜世界最大級メガシティへの道〜</title>
<style>
  :root {
    --bg-dark: #0f172a;
    --bg-card: #1e293b;
    --bg-panel: #162032;
    --border-color: #334155;
    --gold: #f59e0b;
    --gold-light: #fcd34d;
    --text-main: #f8fafc;
    --text-sub: #94a3b8;
    --accent-blue: #38bdf8;
    --accent-green: #22c55e;
    --accent-red: #ef4444;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; user-select: none; }
  body { font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", sans-serif; background: var(--bg-dark); color: var(--text-main); overflow-x: hidden; line-height: 1.4; }
  #title-screen { min-height: 100vh; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 16px; background: radial-gradient(circle at center, #1e293b 0%, #090d16 100%); }
  .title-box { max-width: 640px; width: 100%; background: var(--bg-card); border: 2px solid var(--gold); border-radius: 14px; padding: 20px; box-shadow: 0 12px 32px rgba(0,0,0,0.6); }
  .game-title { font-size: 1.5rem; font-weight: bold; color: var(--gold-light); text-align: center; margin-bottom: 6px; letter-spacing: 0.05em; }
  .game-subtitle { font-size: 0.85rem; color: var(--text-sub); text-align: center; margin-bottom: 18px; }
  .setup-section { margin-bottom: 16px; }
  .setup-label { font-size: 0.9rem; font-weight: bold; color: var(--gold); margin-bottom: 8px; display: block; }
  .city-options, .year-options { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
  .year-options { grid-template-columns: repeat(2, 1fr); }
  @media (min-width: 520px) { .year-options { grid-template-columns: repeat(3, 1fr); } }
  .option-card { background: var(--bg-panel); border: 2px solid var(--border-color); border-radius: 8px; padding: 10px 8px; text-align: center; cursor: pointer; transition: 0.15s; }
  .option-card.selected { border-color: var(--gold); background: rgba(245, 158, 11, 0.15); }
  .option-card .opt-title { font-weight: bold; font-size: 0.95rem; color: var(--text-main); }
  .option-card .opt-desc { font-size: 0.72rem; color: var(--text-sub); margin-top: 4px; }
  .btn-primary { width: 100%; padding: 13px; background: linear-gradient(135deg, #d97706, #b45309); color: #fff; font-weight: bold; font-size: 1.05rem; border: none; border-radius: 8px; cursor: pointer; margin-top: 8px; box-shadow: 0 4px 12px rgba(217, 119, 6, 0.4); }
  .btn-continue { width: 100%; padding: 11px; background: linear-gradient(135deg, #0284c7, #0369a1); color: #fff; font-weight: bold; font-size: 0.95rem; border: none; border-radius: 8px; cursor: pointer; margin-top: 10px; display: none; }
  #game-screen { display: none; max-width: 1280px; margin: 0 auto; padding: 8px; gap: 8px; }
  @media (min-width: 860px) { #game-screen { grid-template-columns: 1.35fr 1fr; align-items: start; padding: 12px; gap: 12px; } }
  .card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 10px; padding: 10px; margin-bottom: 8px; }
  .card-header { display: flex; justify-content: space-between; align-items: center; font-size: 0.85rem; font-weight: bold; color: var(--gold-light); margin-bottom: 6px; }
  .map-wrapper { position: relative; width: 100%; height: 360px; background: #0b1322; border-radius: 8px; overflow: hidden; border: 1px solid #475569; touch-action: none; }
  @media (min-width: 860px) { .map-wrapper { height: 540px; } }
  #map-canvas { width: 100%; height: 100%; display: block; cursor: grab; }
  .zoom-controls { position: absolute; right: 8px; bottom: 8px; display: flex; align-items: center; gap: 4px; background: rgba(15, 23, 42, 0.88); border: 1px solid var(--border-color); padding: 4px 6px; border-radius: 6px; font-size: 0.75rem; }
  .zoom-btn { background: var(--bg-card); color: var(--text-main); border: 1px solid var(--border-color); border-radius: 4px; padding: 4px 8px; font-weight: bold; cursor: pointer; }
  .map-hint { position: absolute; left: 8px; top: 8px; background: rgba(15, 23, 42, 0.8); padding: 3px 8px; border-radius: 4px; font-size: 0.72rem; color: var(--text-sub); pointer-events: none; }
  .top-stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; margin-bottom: 8px; }
  .stat-box { background: var(--bg-panel); border: 1px solid var(--border-color); border-radius: 6px; padding: 6px 8px; }
  .stat-label { font-size: 0.7rem; color: var(--text-sub); }
  .stat-val { font-size: 0.95rem; font-weight: bold; color: var(--text-main); }
  .stat-sub { font-size: 0.7rem; color: var(--accent-green); }
  .controls-row { display: flex; flex-wrap: wrap; gap: 6px; align-items: center; justify-content: space-between; margin-bottom: 8px; }
  select, .mini-btn { background: var(--bg-panel); color: var(--text-main); border: 1px solid var(--border-color); border-radius: 6px; padding: 6px 8px; font-size: 0.8rem; font-weight: bold; cursor: pointer; }
  .mini-btn.gold { border-color: var(--gold); color: var(--gold-light); }
  .mini-btn.blue { border-color: var(--accent-blue); color: var(--accent-blue); }
  .mini-btn.red { border-color: var(--accent-red); color: #fca5a5; }
  .gauge-list { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; }
  .gauge-item { background: var(--bg-panel); padding: 6px 8px; border-radius: 6px; border: 1px solid var(--border-color); }
  .gauge-head { display: flex; justify-content: space-between; font-size: 0.74rem; margin-bottom: 3px; }
  .gauge-bar-bg { width: 100%; height: 6px; background: #0f172a; border-radius: 3px; overflow: hidden; }
  .gauge-bar-fill { height: 100%; transition: width 0.25s; }
  .build-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; max-height: 230px; overflow-y: auto; padding-right: 2px; }
  @media (min-width: 520px) { .build-grid { grid-template-columns: repeat(3, 1fr); } }
  .build-card { background: var(--bg-panel); border: 2px solid var(--border-color); border-radius: 7px; padding: 7px; cursor: pointer; text-align: left; }
  .build-card.active { border-color: var(--gold); background: rgba(245, 158, 11, 0.14); }
  .build-name { font-size: 0.82rem; font-weight: bold; color: var(--text-main); }
  .build-cost { font-size: 0.72rem; color: var(--gold-light); }
  .build-tag { font-size: 0.68rem; color: var(--text-sub); margin-top: 2px; }
  .action-toolbar { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 8px; }
  .log-box { background: #0b1322; border: 1px solid var(--border-color); border-radius: 6px; padding: 6px 8px; font-size: 0.75rem; max-height: 76px; overflow-y: auto; color: #cbd5e1; }
  .log-entry { margin-bottom: 3px; border-bottom: 1px dashed #1e293b; padding-bottom: 2px; }
  .modal-backdrop { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.78); z-index: 100; align-items: center; justify-content: center; padding: 12px; }
  .modal-backdrop.open { display: flex; }
  .modal-box { background: var(--bg-card); border: 2px solid var(--gold); border-radius: 12px; max-width: 720px; width: 100%; max-height: 88vh; display: flex; flex-direction: column; overflow: hidden; }
  .modal-head { display: flex; justify-content: space-between; align-items: center; padding: 12px 14px; background: var(--bg-panel); border-bottom: 1px solid var(--border-color); font-weight: bold; color: var(--gold-light); }
  .modal-body { padding: 12px 14px; overflow-y: auto; font-size: 0.85rem; }
  .close-btn { background: #334155; color: #fff; border: none; border-radius: 5px; padding: 4px 10px; font-weight: bold; cursor: pointer; }
  table { width: 100%; border-collapse: collapse; font-size: 0.76rem; }
  th, td { border: 1px solid var(--border-color); padding: 6px 5px; text-align: left; }
  th { background: var(--bg-panel); color: var(--gold-light); }
</style>
</head>
<body>

<div id="title-screen">
  <div class="title-box">
    <div class="game-title">大江戸・三都都市運営伝</div>
    <div class="game-subtitle">〜近代技術なしで世界最大級のメガシティを築け〜</div>
    <div class="setup-section">
      <span class="setup-label">一、統治する都市を選択</span>
      <div class="city-options" id="city-select-group">
        <div class="option-card selected" data-city="edo"><div class="opt-title">江戸</div><div class="opt-desc">広大な関東平野と江戸湾。水運と城下町の均衡型</div></div>
        <div class="option-card" data-city="osaka"><div class="opt-title">大坂</div><div class="opt-desc">縦横無尽の河川網と大坂湾。商業・物流収入に強い</div></div>
        <div class="option-card" data-city="nagoya"><div class="opt-title">名古屋</div><div class="opt-desc">肥沃な濃尾平野と伊勢湾。食料生産と防衛に優れる</div></div>
      </div>
    </div>
    <div class="setup-section">
      <span class="setup-label">二、統治期間（目標年数）を選択</span>
      <div class="year-options" id="year-select-group">
        <div class="option-card selected" data-year="1868"><div class="opt-title">史実（1868年まで）</div><div class="opt-desc">268年間・明治維新まで</div></div>
        <div class="option-card" data-year="2100"><div class="opt-title">長期（2100年まで）</div><div class="opt-desc">500年間・現代を超える</div></div>
        <div class="option-card" data-year="2600"><div class="opt-title">千年王国（2600年）</div><div class="opt-desc">1000年間・超巨大都市へ</div></div>
        <div class="option-card" data-year="3600"><div class="opt-title">二千年史（3600年）</div><div class="opt-desc">2000年間・人類史の頂点</div></div>
        <div class="option-card" data-year="0"><div class="opt-title">無限モード</div><div class="opt-desc">期限なし・永遠に発展</div></div>
      </div>
    </div>
    <button id="btn-start" class="btn-primary">新たに都市を開府する</button>
    <button id="btn-continue" class="btn-continue">前回の続きから再開する（自動保存）</button>
  </div>
</div>

<div id="game-screen">
  <div>
    <div class="card">
      <div class="card-header">
        <span id="map-title">古地図：江戸（城・川・海・街道）</span>
        <span id="mode-badge" style="color:#38bdf8;font-size:0.76rem;">建造選択中：長屋</span>
      </div>
      <div class="map-wrapper">
        <canvas id="map-canvas"></canvas>
        <div class="map-hint">ドラッグで移動 / 拡大ボタンで地名・建物名表示</div>
        <div class="zoom-controls">
          <button id="btn-zoom-out" class="zoom-btn">－縮小</button>
          <span id="zoom-label">100%</span>
          <button id="btn-zoom-in" class="zoom-btn">＋拡大</button>
          <button id="btn-zoom-reset" class="zoom-btn">全体</button>
        </div>
      </div>
      <div class="action-toolbar">
        <button id="btn-batch-5" class="mini-btn gold">空き地に5棟まとめて建造</button>
        <button id="btn-batch-15" class="mini-btn gold">15棟まとめて建造</button>
        <button id="btn-up-type" class="mini-btn blue">選択種をまとめて強化</button>
        <button id="btn-up-all" class="mini-btn blue">全施設をまとめて強化</button>
        <button id="btn-demolish" class="mini-btn red">撤去モード切替</button>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <span>瓦版・都市動向</span>
        <span id="ship-tech-badge" style="font-size:0.75rem;color:#38bdf8;">造船技術：第一段階（和船）</span>
      </div>
      <div id="log-box" class="log-box"></div>
    </div>
  </div>

  <div>
    <div class="card">
      <div class="controls-row">
        <div>
          <b id="date-display" style="font-size:1rem;color:#fcd34d;">1600年 1月</b>
          <span id="target-display" style="font-size:0.75rem;color:#94a3b8;">(目標:1868年)</span>
        </div>
        <div style="display:flex;gap:4px;">
          <select id="speed-select">
            <option value="0">一時停止</option>
            <option value="1" selected>1倍速</option>
            <option value="2">2倍速</option>
            <option value="5">5倍速</option>
            <option value="10">10倍速</option>
          </select>
          <select id="tax-select">
            <option value="0.7">税率：低税（支持上昇）</option>
            <option value="1.0" selected>税率：標準（均衡）</option>
            <option value="1.4">税率：重税（収入増・支持減）</option>
            <option value="1.9">税率：苛斂誅求（超収入・支持激減）</option>
          </select>
        </div>
      </div>

      <div class="top-stats-grid">
        <div class="stat-box">
          <div class="stat-label">御金蔵（資金）</div>
          <div id="gold-display" class="stat-val">6,000 両</div>
          <div id="income-display" class="stat-sub">月収 +0 / 維持 -0</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">総人口 / 収容上限</div>
          <div id="pop-display" class="stat-val">60,000 人</div>
          <div id="maxpop-display" class="stat-sub">収容上限 80,000 人</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">町人の支持（0%で一揆敗北）</div>
          <div id="support-val" class="stat-val">82%</div>
          <div class="gauge-bar-bg" style="margin-top:4px;">
            <div id="support-bar" class="gauge-bar-fill" style="width:82%;background:#22c55e;"></div>
          </div>
        </div>
        <div class="stat-box">
          <div class="stat-label">総兵力 / 世界順位</div>
          <div id="mil-rank-display" class="stat-val">兵 600 / 世界 18位</div>
          <div id="top1-display" class="stat-sub">世界1位: 北京 (70万人)</div>
        </div>
      </div>

      <div class="action-toolbar" style="margin-top:4px;">
        <button id="btn-open-rank" class="mini-btn gold">世界順位30傑</button>
        <button id="btn-open-graph" class="mini-btn blue">詳細推移グラフ</button>
        <button id="btn-open-dip" class="mini-btn red">外交・軍備・造船</button>
        <button id="btn-open-bld" class="mini-btn">建物効果一覧表</button>
        <button id="btn-open-ach" class="mini-btn">実績図鑑 (<span id="ach-count">0</span>)</button>
        <button id="btn-open-save" class="mini-btn">記録・読込</button>
      </div>
    </div>

    <div class="card">
      <div class="card-header"><span>都市基盤・五分野の状況</span></div>
      <div class="gauge-list">
        <div class="gauge-item">
          <div class="gauge-head"><span>食料供給</span><span id="food-val">60%</span></div>
          <div class="gauge-bar-bg"><div id="food-bar" class="gauge-bar-fill" style="width:60%;background:#eab308;"></div></div>
        </div>
        <div class="gauge-item">
          <div class="gauge-head"><span>衛生環境</span><span id="hygiene-val">60%</span></div>
          <div class="gauge-bar-bg"><div id="hygiene-bar" class="gauge-bar-fill" style="width:60%;background:#38bdf8;"></div></div>
        </div>
        <div class="gauge-item">
          <div class="gauge-head"><span>治安維持</span><span id="order-val">60%</span></div>
          <div class="gauge-bar-bg"><div id="order-bar" class="gauge-bar-fill" style="width:60%;background:#a855f7;"></div></div>
        </div>
        <div class="gauge-item">
          <div class="gauge-head"><span>文化・教育</span><span id="culture-val">50%</span></div>
          <div class="gauge-bar-bg"><div id="culture-bar" class="gauge-bar-fill" style="width:50%;background:#ec4899;"></div></div>
        </div>
        <div class="gauge-item" style="grid-column: span 2;">
          <div class="gauge-head"><span>防災・海防力</span><span id="safety-val">55%</span></div>
          <div class="gauge-bar-bg"><div id="safety-bar" class="gauge-bar-fill" style="width:55%;background:#ef4444;"></div></div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <span>普請・建設メニュー</span>
        <select id="cat-filter">
          <option value="all">すべて表示</option>
          <option value="living">住居・商業</option>
          <option value="infra">インフラ・循環</option>
          <option value="culture">教育・文化・医療</option>
          <option value="military">軍事・防衛・造船</option>
        </select>
      </div>
      <div id="build-grid" class="build-grid"></div>
    </div>
  </div>
</div>

<div id="modal-backdrop" class="modal-backdrop">
  <div class="modal-box">
    <div class="modal-head">
      <span id="modal-title">詳細情報</span>
      <button id="modal-close" class="close-btn">閉じる</button>
    </div>
    <div id="modal-body" class="modal-body"></div>
  </div>
</div>

<script>
const BUILDINGS = [
  { id: 0, name: "長屋", cat: "living", cost: 120, maint: 4, pop: 1800, income: 18, food: -2, hygiene: -2, order: -1, culture: 0, safety: -2, mil: 0, waterOnly: false, color: "#d97706", roof: "#92400e", desc: "町人が暮らす集合住宅。人口上限を大きく増やす基本施設。" },
  { id: 1, name: "大店", cat: "living", cost: 450, maint: 18, pop: 900, income: 85, food: 0, hygiene: -1, order: 1, culture: 2, safety: -1, mil: 0, waterOnly: false, color: "#f59e0b", roof: "#b45309", desc: "繁盛する大商家。毎月の商業税収を大幅に引き上げる。" },
  { id: 2, name: "両替商", cat: "living", cost: 900, maint: 35, pop: 300, income: 160, food: 0, hygiene: 0, order: 2, culture: 1, safety: 0, mil: 0, waterOnly: false, color: "#eab308", roof: "#854d0e", desc: "金融の中核。全体の税収効率も底上げする経済施設。" },
  { id: 3, name: "玉川上水", cat: "infra", cost: 350, maint: 12, pop: 200, income: 10, food: 2, hygiene: 18, order: 1, culture: 0, safety: 4, mil: 0, waterOnly: false, color: "#0284c7", roof: "#0369a1", desc: "清らかな飲み水を供給し、衛生環境と消火力を高める。" },
  { id: 4, name: "下肥回収所", cat: "infra", cost: 260, maint: 8, pop: 150, income: 24, food: 14, hygiene: 14, order: 0, culture: 0, safety: 0, mil: 0, waterOnly: false, color: "#65a30d", roof: "#3f6212", desc: "し尿を肥料として農村へ循環。衛生と食料を同時に改善。" },
  { id: 5, name: "廻船問屋", cat: "infra", cost: 500, maint: 20, pop: 500, income: 65, food: 22, hygiene: 0, order: 0, culture: 1, safety: 0, mil: 50, waterOnly: true, color: "#0ea5e9", roof: "#075985", desc: "【水辺専用】全国から米や物資を運び込み食料と資金を増やす。" },
  { id: 6, name: "大倉庫", cat: "infra", cost: 400, maint: 14, pop: 100, income: 15, food: 18, hygiene: 2, order: 2, culture: 0, safety: 6, mil: 0, waterOnly: false, color: "#78716c", roof: "#44403c", desc: "米や物資を備蓄。飢饉や米騒動の被害を強力に防ぐ。" },
  { id: 7, name: "寺子屋", cat: "culture", cost: 280, maint: 10, pop: 250, income: 14, food: 0, hygiene: 2, order: 5, culture: 16, safety: 1, mil: 0, waterOnly: false, color: "#9333ea", roof: "#581c87", desc: "読み書き算盤を教え、文化・教育水準と治安を向上させる。" },
  { id: 8, name: "養生所", cat: "culture", cost: 550, maint: 22, pop: 400, income: 8, food: 0, hygiene: 24, order: 3, culture: 6, safety: 2, mil: 0, waterOnly: false, color: "#10b981", roof: "#065f46", desc: "町人のための医療施設。疫病被害を激減させ人口増を促す。" },
  { id: 9, name: "蘭学塾", cat: "culture", cost: 850, maint: 32, pop: 300, income: 30, food: 2, hygiene: 12, order: 2, culture: 24, safety: 4, mil: 80, waterOnly: false, color: "#6366f1", roof: "#312e81", desc: "西洋の医学・科学を研究。技術力と造船・医療水準を高める。" },
  { id: 10, name: "歌舞伎座", cat: "culture", cost: 680, maint: 26, pop: 600, income: 75, food: 0, hygiene: -1, order: 2, culture: 22, safety: -1, mil: 0, waterOnly: false, color: "#ec4899", roof: "#831843", desc: "江戸の華となる娯楽施設。町人の支持率と文化度を大きく上げる。" },
  { id: 11, name: "神社仏閣", cat: "culture", cost: 420, maint: 12, pop: 300, income: 25, food: 0, hygiene: 2, order: 8, culture: 14, safety: 4, mil: 0, waterOnly: false, color: "#f43f5e", roof: "#881337", desc: "人々の心の拠り所。治安安定と町人の支持維持に役立つ。" },
  { id: 12, name: "町火消し", cat: "military", cost: 320, maint: 14, pop: 200, income: 5, food: 0, hygiene: 1, order: 6, culture: 1, safety: 24, mil: 60, waterOnly: false, color: "#ef4444", roof: "#991b1b", desc: "火災から街を守る組織。大火イベント時の被害を大幅に抑える。" },
  { id: 13, name: "奉行所", cat: "military", cost: 480, maint: 18, pop: 250, income: 22, food: 0, hygiene: 2, order: 22, culture: 2, safety: 10, mil: 140, waterOnly: false, color: "#64748b", roof: "#334155", desc: "行政と警察の拠点。治安を強力に保ち一揆の発生を抑える。" },
  { id: 14, name: "武家屋敷", cat: "military", cost: 600, maint: 24, pop: 700, income: 40, food: -2, hygiene: 1, order: 14, culture: 4, safety: 8, mil: 320, waterOnly: false, color: "#475569", roof: "#1e293b", desc: "旗本・御家人の屋敷。兵力と治安を高め安定した税収をもたらす。" },
  { id: 15, name: "練兵所", cat: "military", cost: 800, maint: 34, pop: 400, income: 0, food: -4, hygiene: -1, order: 10, culture: 0, safety: 14, mil: 750, waterOnly: false, color: "#dc2626", roof: "#7f1d1d", desc: "精鋭部隊を鍛える軍事施設。総兵力を大きく引き上げる。" },
{ id: "upMax", name: "最高峰の建築群", desc: "第三段階の建物を20棟以上保有" },
{ id: "sup95", name: "名君の誉れ", desc: "町人の支持率95%以上を達成" },
{ id: "inf90", name: "理想郷の完成", desc: "五分野すべて85%以上を同時達成" },
{ id: "mil5k", name: "天下無双の軍団", desc: "総兵力5,000を突破" },
{ id: "mil30k", name: "世界最強の防衛網", desc: "総兵力30,000を突破" },
{ id: "ship3", name: "黒船を超える艦隊", desc: "造船技術を最高段階（第五段階）へ到達" },
{ id: "ally1", name: "開国の友好条約", desc: "外国と同盟を締結する" },
{ id: "allyAll", name: "万国博覧の盟主", desc: "全5カ国と同時同盟を達成" },
{ id: "warWin", name: "海を越えた大勝利", desc: "他国への遠征戦争に勝利する" },
{ id: "trade5", name: "南蛮・清国貿易王", desc: "貿易イベントで5回取引を行う" },
{ id: "daiba5", name: "鉄壁の海防線", desc: "お台場を5基以上建設" },
{ id: "yojo5", name: "命を救う仁術", desc: "養生所を5棟以上建設" },
{ id: "kabu5", name: "元禄文化の開花", desc: "歌舞伎座を5棟以上建設" },
{ id: "y1700", name: "元禄の繁栄", desc: "1700年まで都市を統治" },
{ id: "y1868", name: "大政奉還・歴史完走", desc: "1868年まで都市を守り抜く" },
{ id: "y2100", name: "未来へ続く都", desc: "2100年まで都市を発展させる" },
{ id: "y2600", name: "千年王国の創世神", desc: "2600年まで都市を繁栄させる" }
];
const GRID_W = 84;
const GRID_H = 64;
const TILE_SIZE = 28;

let state = {
  city: "edo",
  cityName: "江戸",
  year: 1600,
  month: 1,
  targetYear: 1868,
  speed: 1,
  gold: 6000,
  taxRate: 1.0,
  pop: 60000,
  maxPop: 80000,
  support: 82,
  food: 62,
  hygiene: 60,
  order: 62,
  culture: 52,
  safety: 58,
  military: 600,
  shipLevel: 1,
  tradeCount: 0,
  warWins: 0,
  infiniteMode: false,
  gameOver: false,
  selectedBuildId: 0,
  demolishMode: false,
  grid: [],
  diplomacy: {
    uk: { status: "中立", warPenalty: 0 },
    qing: { status: "中立", warPenalty: 0 },
    us: { status: "中立", warPenalty: 0 },
    fr: { status: "中立", warPenalty: 0 },
    ru: { status: "中立", warPenalty: 0 }
  },
  rivals: [],
  history: [],
  achievements: {},
  logs: []
};

let cam = {
  x: 0,
  y: 0,
  zoom: 1.0,
  vx: 0,
  vy: 0,
  isDragging: false,
  dragMoved: false,
  lastX: 0,
  lastY: 0
};

let terrainMap = [];
let cityLabels = [];
let bgCanvas = document.createElement("canvas");
let bgCtx = bgCanvas.getContext("2d");
const mapCanvas = document.getElementById("map-canvas");
const ctx = mapCanvas.getContext("2d");

function generateTerrain(city) {
  terrainMap = Array.from({ length: GRID_H }, () => Array(GRID_W).fill(0));
  cityLabels = [];
  const cx = Math.floor(GRID_W / 2);
  const cy = Math.floor(GRID_H / 2);

  for (let y = 0; y < GRID_H; y++) {
    for (let x = 0; x < GRID_W; x++) {
      const n = Math.sin(x * 0.27 + y * 0.19) + Math.cos(x * 0.13 - y * 0.31);
      if (n > 1.15) terrainMap[y][x] = 1;
    }
  }

  if (city === "edo") {
    for (let y = 0; y < GRID_H; y++) {
      for (let x = 0; x < GRID_W; x++) {
        if (x + y > GRID_W + GRID_H - 36 + Math.sin(y * 0.3) * 3) terrainMap[y][x] = 2;
      }
    }
    for (let y = 0; y < GRID_H; y++) {
      const rx = cx + 10 + Math.floor(Math.sin(y * 0.15) * 3);
      for (let dx = -1; dx <= 1; dx++) {
        if (rx + dx >= 0 && rx + dx < GRID_W) terrainMap[y][rx + dx] = 2;
      }
    }
    for (let x = 0; x <= cx + 10; x++) {
      const ry = cy - 6 + Math.floor(Math.cos(x * 0.12) * 2);
      if (ry >= 0 && ry < GRID_H) terrainMap[ry][x] = 2;
    }
    for (let y = cy + 2; y < GRID_H; y++) {
      const sx = cx - 2 - Math.floor((y - cy) * 0.35);
      if (sx >= 0 && terrainMap[y][sx] !== 2) terrainMap[y][sx] = 3;
    }
    for (let x = 0; x < cx - 2; x++) {
      if (terrainMap[cy][x] !== 2) terrainMap[cy][x] = 3;
    }
    cityLabels = [
      { text: "江戸城", x: cx, y: cy - 2, type: "castle" },
      { text: "隅田川", x: cx + 10, y: cy - 12, type: "water" },
      { text: "神田川", x: cx - 14, y: cy - 6, type: "water" },
      { text: "江戸湾", x: GRID_W - 14, y: GRID_H - 10, type: "water" },
      { text: "東海道", x: cx - 10, y: cy + 16, type: "road" },
      { text: "武蔵野台地", x: 14, y: 14, type: "land" }
    ];
  } else if (city === "osaka") {
    for (let y = 0; y < GRID_H; y++) {
      for (let x = 0; x < GRID_W; x++) {
        if (x < 16 + Math.sin(y * 0.25) * 3) terrainMap[y][x] = 2;
      }
    }
    for (let x = 14; x < GRID_W; x++) {
      const ry = cy - 9 + Math.floor(Math.sin(x * 0.14) * 2);
      for (let dy = -1; dy <= 1; dy++) {
        if (ry + dy >= 0 && ry + dy < GRID_H) terrainMap[ry + dy][x] = 2;
      }
    }
    for (let x = 15; x < cx + 18; x++) terrainMap[cy + 6][x] = 2;
    for (let y = cy - 8; y <= cy + 16; y++) {
      terrainMap[y][cx - 6] = 2;
      terrainMap[y][cx + 6] = 2;
    }
    for (let y = 0; y < GRID_H; y++) {
      if (terrainMap[y][cx + 12] !== 2) terrainMap[y][cx + 12] = 3;
    }
    cityLabels = [
      { text: "大坂城", x: cx + 4, y: cy - 2, type: "castle" },
      { text: "淀川", x: cx + 16, y: cy - 9, type: "water" },
      { text: "大坂湾", x: 8, y: cy + 4, type: "water" },
      { text: "道頓堀", x: cx, y: cy + 6, type: "water" },
      { text: "京街道", x: cx + 12, y: 12, type: "road" }
    ];
  } else {
    for (let y = 0; y < GRID_H; y++) {
      for (let x = 0; x < GRID_W; x++) {
        if (y > GRID_H - 14 + Math.cos(x * 0.2) * 2 && x < GRID_W - 14) terrainMap[y][x] = 2;
      }
    }
    for (let y = 0; y < GRID_H - 12; y++) {
      const rx = cx - 14 - Math.floor((y - cy) * 0.3);
      if (rx >= 1 && rx < GRID_W - 1) {
        terrainMap[y][rx] = 2;
        terrainMap[y][rx + 1] = 2;
      }
    }
    for (let y = cy - 4; y < GRID_H - 12; y++) terrainMap[y][cx - 3] = 2;
    for (let x = 0; x < GRID_W; x++) {
      if (terrainMap[cy + 10][x] !== 2) terrainMap[cy + 10][x] = 3;
    }
    cityLabels = [
      { text: "名古屋城", x: cx, y: cy - 2, type: "castle" },
      { text: "堀川", x: cx - 3, y: cy + 6, type: "water" },
      { text: "庄内川", x: cx - 15, y: cy - 10, type: "water" },
      { text: "伊勢湾", x: cx - 10, y: GRID_H - 7, type: "water" },
      { text: "東海道", x: cx + 16, y: cy + 10, type: "road" },
      { text: "濃尾平野", x: cx + 18, y: 14, type: "land" }
    ];
  }

  const castleX = city === "osaka" ? cx + 3 : cx - 1;
  const castleY = cy - 1;
  for (let dy = -1; dy <= 2; dy++) {
    for (let dx = -1; dx <= 2; dx++) {
      const ty = castleY + dy;
      const tx = castleX + dx;
      if (ty >= 0 && ty < GRID_H && tx >= 0 && tx < GRID_W) {
        terrainMap[ty][tx] = (dx >= 0 && dx <= 1 && dy >= 0 && dy <= 1) ? 4 : 2;
      }
    }
  }
  renderTerrainCache();
}

function renderTerrainCache() {
  bgCanvas.width = GRID_W * TILE_SIZE;
  bgCanvas.height = GRID_H * TILE_SIZE;
  const c = bgCtx;

  for (let y = 0; y < GRID_H; y++) {
    for (let x = 0; x < GRID_W; x++) {
      const px = x * TILE_SIZE;
      const py = y * TILE_SIZE;
      const t = terrainMap[y][x];

      if (t === 2) {
        c.fillStyle = (x + y) % 2 === 0 ? "#0c4a6e" : "#0e5a84";
        c.fillRect(px, py, TILE_SIZE, TILE_SIZE);
        c.strokeStyle = "rgba(125, 211, 252, 0.28)";
        c.lineWidth = 1;
        c.beginPath();
        c.moveTo(px + 4, py + 10);
        c.quadraticCurveTo(px + 10, py + 7, px + 16, py + 10);
        c.moveTo(px + 10, py + 20);
        c.quadraticCurveTo(px + 16, py + 17, px + 22, py + 20);
        c.stroke();
      } else if (t === 3) {
        c.fillStyle = "#785a3c";
        c.fillRect(px, py, TILE_SIZE, TILE_SIZE);
        c.fillStyle = "#92704d";
        c.fillRect(px + 3, py + 3, TILE_SIZE - 6, TILE_SIZE - 6);
      } else if (t === 4) {
        c.fillStyle = "#64748b";
        c.fillRect(px, py, TILE_SIZE, TILE_SIZE);
        c.fillStyle = "#f8fafc";
        c.fillRect(px + 4, py + 4, TILE_SIZE - 8, TILE_SIZE - 8);
        c.fillStyle = "#1e293b";
        c.beginPath();
        c.moveTo(px + TILE_SIZE / 2, py + 3);
        c.lineTo(px + TILE_SIZE - 4, py + 14);
        c.lineTo(px + 4, py + 14);
        c.closePath();
        c.fill();
      } else {
        c.fillStyle = t === 1 ? "#1b3b2b" : "#224634";
        c.fillRect(px, py, TILE_SIZE, TILE_SIZE);
        c.fillStyle = "rgba(74, 222, 128, 0.08)";
        c.fillRect(px + 2, py + 2, 6, 6);
        if (t === 1) {
          c.fillStyle = "#14532d";
          c.beginPath();
          c.arc(px + 9, py + 10, 6, 0, Math.PI * 2);
          c.arc(px + 19, py + 17, 5.5, 0, Math.PI * 2);
          c.fill();
          c.fillStyle = "#166534";
          c.beginPath();
          c.arc(px + 8, py + 9, 4, 0, Math.PI * 2);
          c.arc(px + 18, py + 16, 3.5, 0, Math.PI * 2);
          c.fill();
        }
      }
      c.strokeStyle = "rgba(255, 255, 255, 0.07)";
      c.lineWidth = 1;
      c.strokeRect(px, py, TILE_SIZE, TILE_SIZE);
    }
  }
}

function drawMap() {
  const rect = mapCanvas.parentElement.getBoundingClientRect();
  if (mapCanvas.width !== Math.floor(rect.width) || mapCanvas.height !== Math.floor(rect.height)) {
    mapCanvas.width = Math.floor(rect.width);
    mapCanvas.height = Math.floor(rect.height);
  }
  const w = mapCanvas.width;
  const h = mapCanvas.height;

  ctx.fillStyle = "#08101e";
  ctx.fillRect(0, 0, w, h);

  ctx.save();
  ctx.translate(cam.x, cam.y);
  ctx.scale(cam.zoom, cam.zoom);
  ctx.drawImage(bgCanvas, 0, 0);

  const startX = Math.max(0, Math.floor(-cam.x / (TILE_SIZE * cam.zoom)));
  const endX = Math.min(GRID_W - 1, Math.ceil((w - cam.x) / (TILE_SIZE * cam.zoom)));
  const startY = Math.max(0, Math.floor(-cam.y / (TILE_SIZE * cam.zoom)));
  const endY = Math.min(GRID_H - 1, Math.ceil((h - cam.y) / (TILE_SIZE * cam.zoom)));

  for (let y = startY; y <= endY; y++) {
    for (let x = startX; x <= endX; x++) {
      const cell = state.grid[y][x];
      if (!cell) continue;
      const b = BUILDINGS[cell.id];
      const px = x * TILE_SIZE;
      const py = y * TILE_SIZE;

      ctx.fillStyle = b.color;
      ctx.fillRect(px + 2, py + 3, TILE_SIZE - 4, TILE_SIZE - 5);
      ctx.fillStyle = b.roof;
      ctx.fillRect(px + 3, py + 3, TILE_SIZE - 6, (TILE_SIZE - 6) * 0.55);

      ctx.strokeStyle = cell.lv === 3 ? "#fde047" : cell.lv === 2 ? "#38bdf8" : "rgba(255,255,255,0.5)";
      ctx.lineWidth = cell.lv > 1 ? 1.8 : 1;
      ctx.strokeRect(px + 2, py + 3, TILE_SIZE - 4, TILE_SIZE - 5);

      if (cam.zoom >= 1.15) {
        const label = b.name;
        const lvText = cell.lv === 1 ? "一" : cell.lv === 2 ? "二" : "三";
        ctx.fillStyle = "rgba(15, 23, 42, 0.78)";
        ctx.fillRect(px + 2, py + TILE_SIZE - 12, TILE_SIZE - 4, 10);

        let fontSize = 7.5;
        ctx.font = `bold ${fontSize}px sans-serif`;
        const maxTextW = TILE_SIZE - 5;
        while (ctx.measureText(label).width > maxTextW && fontSize > 4.2) {
          fontSize -= 0.4;
          ctx.font = `bold ${fontSize}px sans-serif`;
        }
        ctx.fillStyle = "#ffffff";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText(label, px + TILE_SIZE / 2, py + TILE_SIZE - 7);

        ctx.fillStyle = cell.lv === 3 ? "#f59e0b" : "#0284c7";
        ctx.fillRect(px + TILE_SIZE - 9, py + 2, 7, 7);
        ctx.fillStyle = "#fff";
        ctx.font = "bold 5.5px sans-serif";
        ctx.fillText(lvText, px + TILE_SIZE - 5.5, py + 5.8);
      }
    }
  }

  if (cam.zoom >= 0.95) {
    cityLabels.forEach(lbl => {const lx = lbl.x * TILE_SIZE + TILE_SIZE / 2;
const ly = lbl.y * TILE_SIZE + TILE_SIZE / 2;
ctx.font = "bold 11px sans-serif";
const tw = ctx.measureText(lbl.text).width + 12;
ctx.fillStyle = lbl.type === "water" ? "rgba(7, 89, 133, 0.88)" :
lbl.type === "castle" ? "rgba(180, 83, 9, 0.92)" : "rgba(30, 41, 59, 0.86)";
ctx.fillRect(lx - tw / 2, ly - 9, tw, 18);
ctx.strokeStyle = "#fcd34d";
ctx.lineWidth = 1;
ctx.strokeRect(lx - tw / 2, ly - 9, tw, 18);
ctx.fillStyle = "#ffffff";
ctx.textAlign = "center";
ctx.textBaseline = "middle";
ctx.fillText(lbl.text, lx, ly);
});
}
ctx.restore();
}
function isNearWater(x, y) {
for (let dy = -1; dy <= 1; dy++) {
for (let dx = -1; dx <= 1; dx++) {
const ny = y + dy;
const nx = x + dx;
if (ny >= 0 && ny < GRID_H && nx >= 0 && nx < GRID_W && terrainMap[ny][nx] === 2) return true;
}
}
return false;
}
function canBuildAt(x, y, b) {
if (x < 0 || x >= GRID_W || y < 0 || y >= GRID_H) return false;
if (state.grid[y][x] !== null) return false;
const t = terrainMap[y][x];
if (t === 2 || t === 3 || t === 4) return false;
if (b.waterOnly && !isNearWater(x, y)) return false;
return true;
}
function buildSingle(x, y) {
const b = BUILDINGS[state.selectedBuildId];
if (state.demolishMode) {
if (state.grid[y][x]) {
const old = BUILDINGS[state.grid[y][x].id];
state.gold += Math.floor(old.cost * 0.4);
state.grid[y][x] = null;
addLog(${old.name}を撤去しました（資材回収）。);
recalcCity();
updateUI();
}
return;
}
if (state.grid[y][x]) {
const cell = state.grid[y][x];
const existing = BUILDINGS[cell.id];
if (cell.lv < 3) {
const upCost = Math.floor(existing.cost * (cell.lv === 1 ? 1.4 : 2.0));
if (state.gold >= upCost) {
state.gold -= upCost;
cell.lv++;
addLog(${existing.name}を第${cell.lv === 2 ? "二" : "三"}段階へ強化しました！);
checkAchievements();
recalcCity();
updateUI();
} else {
addLog(強化資金が不足しています（必要: ${upCost.toLocaleString()}両）。);
}
} else {
addLog(${existing.name}はすでに最高段階（第三段階）です。);
}
return;
}
if (!canBuildAt(x, y, b)) {
addLog(b.waterOnly ? ${b.name}は川や海のすぐ隣の平地にのみ建造できます。 : "その場所には建造できません（水辺・街道・城郭の上は不可）。");
return;
}
if (state.gold < b.cost) {
addLog(資金が不足しています（必要: ${b.cost.toLocaleString()}両）。);
return;
}
state.gold -= b.cost;
state.grid[y][x] = { id: b.id, lv: 1 };
recalcCity();
checkAchievements();
updateUI();
}
function batchBuild(count) {
const b = BUILDINGS[state.selectedBuildId];
const cx = Math.floor(GRID_W / 2);
const cy = Math.floor(GRID_H / 2);
const candidates = [];
for (let y = 0; y < GRID_H; y++) {
for (let x = 0; x < GRID_W; x++) {
if (canBuildAt(x, y, b)) candidates.push({ x, y, dist: Math.hypot(x - cx, y - cy) });
}
}
candidates.sort((a, z) => a.dist - z.dist);
let built = 0;
for (const pos of candidates) {
if (built >= count || state.gold < b.cost) break;
state.gold -= b.cost;
state.grid[pos.y][pos.x] = { id: b.id, lv: 1 };
built++;
}
if (built > 0) {
addLog(${b.name}を${built}棟まとめて建造しました！);
recalcCity();
checkAchievements();
updateUI();
} else {
addLog("建造できる空き地または資金が不足しています。");
}
}
function batchUpgrade(onlySelectedType) {
const targetId = state.selectedBuildId;
let upgraded = 0;
for (let y = 0; y < GRID_H; y++) {
for (let x = 0; x < GRID_W; x++) {
const cell = state.grid[y][x];
if (!cell || cell.lv >= 3) continue;
if (onlySelectedType && cell.id !== targetId) continue;
const b = BUILDINGS[cell.id];
const upCost = Math.floor(b.cost * (cell.lv === 1 ? 1.4 : 2.0));
if (state.gold >= upCost) {
state.gold -= upCost;
cell.lv++;
upgraded++;
}
}
}
if (upgraded > 0) {
addLog(${upgraded}棟の施設をまとめて段階強化しました！);
recalcCity();
checkAchievements();
updateUI();
} else {
addLog("強化可能な施設がないか、資金が不足しています。");
}
}
let netIncomeCache = 0;
let grossIncomeCache = 0;
let maintCache = 0;
function recalcCity() {
let maxP = state.city === "edo" ? 85000 : state.city === "osaka" ? 90000 : 80000;
let inc = state.city === "osaka" ? 220 : 160;
let maint = 40;
let f = state.city === "nagoya" ? 68 : 58;
let h = 58, o = 60, c = 50;
let s = state.city === "nagoya" ? 64 : 56;
let mil = 500, shipPts = 0, bankBonus = 0;
for (let y = 0; y < GRID_H; y++) {
for (let x = 0; x < GRID_W; x++) {
const cell = state.grid[y][x];
if (!cell) continue;
const b = BUILDINGS[cell.id];
const mult = cell.lv === 1 ? 1.0 : cell.lv === 2 ? 1.85 : 3.0;
maxP += Math.floor(b.pop * mult);
inc += Math.floor(b.income * mult);
maint += Math.floor(b.maint * (1 + (cell.lv - 1) * 0.55));
f += b.food * (1 + (cell.lv - 1) * 0.4);
h += b.hygiene * (1 + (cell.lv - 1) * 0.4);
o += b.order * (1 + (cell.lv - 1) * 0.4);
c += b.culture * (1 + (cell.lv - 1) * 0.4);
s += b.safety * (1 + (cell.lv - 1) * 0.4);
mil += Math.floor(b.mil * mult);
if (b.id === 2) bankBonus += 0.03 * cell.lv;
if (b.id === 18) shipPts += cell.lv;
if (b.id === 9) shipPts += 0.5 * cell.lv;
}
}
const rank = getRankingList().findIndex(item => item.isPlayer) + 1;
const allyCount = Object.values(state.diplomacy).filter(d => d.status === "同盟").length;
const unlock = (id) => {
if (!state.achievements[id]) {
state.achievements[id] = true;
const ach = ACHIEVEMENTS.find(a => a.id === id);
if (ach) addLog(★実績解除：【${ach.name}】);
}
};
if (state.pop >= 100000) unlock("p10");
if (state.pop >= 500000) unlock("p50");
if (state.pop >= 1000000) unlock("p100");
if (state.pop >= 3000000) unlock("p300");
if (state.pop >= 5000000) unlock("p500");
if (state.pop >= 10000000) unlock("p1000");
if (rank === 1) unlock("r1");
if (state.gold >= 10000) unlock("g10k");
if (state.gold >= 100000) unlock("g100k");
if (state.gold >= 1000000) unlock("g1m");
if (bCount >= 10) unlock("b10");
if (bCount >= 50) unlock("b50");
if (bCount >= 150) unlock("b150");
if (bCount >= 400) unlock("b400");
if (lv3Count >= 1) unlock("up1");
if (lv3Count >= 20) unlock("upMax");
if (state.support >= 95) unlock("sup95");
if (state.food >= 85 && state.hygiene >= 85 && state.order >= 85 && state.culture >= 85 && state.safety >= 85) unlock("inf90");
if (state.military >= 5000) unlock("mil5k");
if (state.military >= 30000) unlock("mil30k");
if (state.shipLevel >= 5) unlock("ship3");
if (allyCount >= 1) unlock("ally1");
if (allyCount >= 5) unlock("allyAll");
if (state.warWins >= 1) unlock("warWin");
if (state.tradeCount >= 5) unlock("trade5");
if (daibaCount >= 5) unlock("daiba5");
if (yojoCount >= 5) unlock("yojo5");
if (kabuCount >= 5) unlock("kabu5");
if (state.year >= 1700) unlock("y1700");
if (state.year >= 1868) unlock("y1868");
if (state.year >= 2100) unlock("y2100");
if (state.year >= 2600) unlock("y2600");
}
function getRankingList() {
const list = state.rivals.map(r => ({ name: r.name, country: r.country, pop: r.pop, isPlayer: false }));
list.push({ name: ${state.cityName}（自都市）, country: "日本", pop: state.pop, isPlayer: true });
list.sort((a, b) => b.pop - a.pop);
return list.slice(0, 30);
}
let currentGraphTab = "pop";
function openModal(type) {
const modal = document.getElementById("modal-backdrop");
const title = document.getElementById("modal-title");
const body = document.getElementById("modal-body");
modal.classList.add("open");
if (type === "ranking") {
title.textContent = 世界都市人口ランキング TOP30（${state.year}年現在）;
const list = getRankingList();
let html = <table><thead><tr><th>順位</th><th>都市名</th><th>国・地域</th><th>推計人口</th></tr></thead><tbody>;
list.forEach((item, idx) => {
const style = item.isPlayer ? style="background:rgba(245,158,11,0.22);font-weight:bold;color:#fcd34d;" : "";
html += <tr ${style}><td>第${idx + 1}位</td><td>${item.name}</td><td>${item.country}</td><td>${item.pop.toLocaleString()} 人</td></tr>;
});
html += </tbody></table>;
body.innerHTML = html;
} else if (type === "graph") {
title.textContent = "詳細推移グラフ（年代別データ分析）";
body.innerHTML = <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px;"> <button class="mini-btn ${currentGraphTab==='pop'?'gold':''}" onclick="switchGraphTab('pop')">人口推移（世界比較）</button> <button class="mini-btn ${currentGraphTab==='gold'?'gold':''}" onclick="switchGraphTab('gold')">御金蔵（資金）推移</button> <button class="mini-btn ${currentGraphTab==='mil'?'gold':''}" onclick="switchGraphTab('mil')">総兵力推移</button> <button class="mini-btn ${currentGraphTab==='support'?'gold':''}" onclick="switchGraphTab('support')">町人の支持率推移</button> </div> <canvas id="detail-graph-canvas" width="640" height="280" style="width:100%;background:#0b1322;border:1px solid #334155;border-radius:8px;"></canvas> <div id="graph-summary" style="margin-top:8px;font-size:0.8rem;color:#cbd5e1;"></div>;
drawDetailGraph();
} else if (type === "diplomacy") {
const myPower = Math.floor(state.military * (1 + (state.shipLevel - 1) * 0.25));
title.textContent = 外交・軍事・造船（自軍総合戦力: ${myPower.toLocaleString()} / 造船技術: 第${state.shipLevel}段階）;
let html = <p style="margin-bottom:8px;font-size:0.8rem;color:#94a3b8;">※他国へ攻撃するには造船技術「第二段階」以上が必要です。攻撃後は報復を受ける場合があります。</p>;
html += <table><thead><tr><th>相手国</th><th>関係</th><th>相手戦力</th><th>外交・軍事行動</th></tr></thead><tbody>;
FOREIGN_NATIONS.forEach(n => {
const dip = state.diplomacy[n.id];
const ep = getForeignPower(n);
html += <tr><td><b>${n.name}</b></td><td>${dip.status}</td><td>${ep.toLocaleString()}</td><td> <div style="display:flex;gap:4px;flex-wrap:wrap;"> <button class="mini-btn blue" onclick="doDiplomacy('${n.id}','ally')">同盟(2,500両)</button> <button class="mini-btn" onclick="doDiplomacy('${n.id}','truce')">停戦(1,500両)</button> <button class="mini-btn red" onclick="doDiplomacy('${n.id}','attack')">遠征攻撃</button> </div></td></tr>;
});
html += </tbody></table>;
body.innerHTML = html;
} else if (type === "buildings") {
title.textContent = "建物効果一覧表（全十九種・段階強化で最大3倍効果）";
let html = <table><thead><tr><th>施設名</th><th>費用 / 維持</th><th>人口 / 月収</th><th>主な効果・立地</th></tr></thead><tbody>;
BUILDINGS.forEach(b => {
html += <tr><td><b>${b.name}</b></td><td>${b.cost}両 / -${b.maint}両</td><td>+${b.pop}人 / +${b.income}両</td><td>${b.desc}</td></tr>;
});
html += <tr><td><b>${b.name}</b></td><td>${b.cost}両 / -${b.maint}両</td><td>+${b.pop}人 / +${b.income}両</td><td>${b.desc}</td></tr>;
});
html += </tbody></table>;
body.innerHTML = html;
} else if (type === "achievements") {
const unlockedCount = Object.keys(state.achievements).length;
title.textContent = 実績図鑑（達成: ${unlockedCount} / ${ACHIEVEMENTS.length}）;
let html = <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:6px;">;
ACHIEVEMENTS.forEach(a => {
const ok = !!state.achievements[a.id];
html += <div style="padding:8px;border-radius:6px;border:1px solid ${ok ? '#f59e0b' : '#334155'};background:${ok ? 'rgba(245,158,11,0.16)' : '#0f172a'};opacity:${ok ? 1 : 0.55};"> <div style="font-weight:bold;color:${ok ? '#fcd34d' : '#94a3b8'};">${ok ? '★ ' : '・ '}${a.name}</div> <div style="font-size:0.74rem;color:#cbd5e1;margin-top:2px;">${a.desc}</div></div>;
});
html += </div>;
body.innerHTML = html;
} else if (type === "saveload") {
title.textContent = "記録・読込（ブラウザ自動保存＆手動スロット）";
const slots = ["auto", "slot1", "slot2", "slot3"];
const names = { auto: "自動保存データ", slot1: "記録帳 一", slot2: "記録帳 二", slot3: "記録帳 三" };
let html = <div style="display:flex;flex-direction:column;gap:8px;">;
slots.forEach(s => {
const raw = localStorage.getItem("edo_sim_" + s);
let info = "記録なし";
if (raw) {
try {
const parsed = JSON.parse(raw);
info = ${parsed.cityName} / ${parsed.year}年${parsed.month}月 / 人口 ${parsed.pop.toLocaleString()}人 / 資金 ${parsed.gold.toLocaleString()}両;
} catch (e) {}
}
html += <div style="background:#0f172a;border:1px solid #334155;padding:10px;border-radius:8px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px;"> <div><div style="font-weight:bold;color:#fcd34d;">${names[s]}</div><div style="font-size:0.76rem;color:#94a3b8;">${info}</div></div> <div style="display:flex;gap:6px;"> ${s !== "auto" ? ここに記録: ""} ${raw ?続きから読込 : ""} </div></div>;
});
html += </div>;
body.innerHTML = html;
}
}
function switchGraphTab(tab) {
currentGraphTab = tab;
openModal("graph");
}
function drawDetailGraph() {
const c = document.getElementById("detail-graph-canvas");
if (!c) return;
const g = c.getContext("2d");
const w = c.width, h = c.height;
g.fillStyle = "#0b1322";
g.fillRect(0, 0, w, h);
const hist = state.history;
if (hist.length < 2) {
g.fillStyle = "#94a3b8";
g.font = "14px sans-serif";
g.fillText("年数が経過すると詳細な推移グラフが描画されます。", 30, 140);
return;
}
const padL = 65, padR = 20, padT = 25, padB = 30;
const gw = w - padL - padR, gh = h - padT - padB;
let maxVal = 100;
if (currentGraphTab === "pop") maxVal = Math.max(...hist.map(d => Math.max(d.pop, d.london, d.beijing)), 100000);
else if (currentGraphTab === "gold") maxVal = Math.max(...hist.map(d => d.gold), 10000);
else if (currentGraphTab === "mil") maxVal = Math.max(...hist.map(d => d.mil), 1000);
g.strokeStyle = "#1e293b";
g.lineWidth = 1;
g.fillStyle = "#94a3b8";
g.font = "11px sans-serif";
g.textAlign = "right";
for (let i = 0; i <= 4; i++) {
const y = padT + (gh * i) / 4;
const val = Math.round((maxVal * (4 - i)) / 4);
g.beginPath();
g.moveTo(padL, y);
g.lineTo(w - padR, y);
g.stroke();
g.fillText(val.toLocaleString(), padL - 6, y + 4);
}
const drawLine = (key, color) => {
g.strokeStyle = color;
g.lineWidth = 2.5;
g.beginPath();
hist.forEach((d, idx) => {
const x = padL + (gw * idx) / (hist.length - 1);
const val = Math.max(0, d[key]);
const y = padT + gh - (gh * val) / maxVal;
if (idx === 0) g.moveTo(x, y);
else g.lineTo(x, y);
});
g.stroke();
};
const sumEl = document.getElementById("graph-summary");
if (currentGraphTab === "pop") {
drawLine("pop", "#f59e0b");
drawLine("london", "#38bdf8");
drawLine("beijing", "#ef4444");
sumEl.innerHTML = <span style="color:#f59e0b;">■ ${state.cityName}</span>　<span style="color:#38bdf8;">■ ロンドン</span>　<span style="color:#ef4444;">■ 北京</span>（${hist[0].year}年〜${hist[hist.length-1].year}年）;
} else if (currentGraphTab === "gold") {
drawLine("gold", "#eab308");
sumEl.textContent = 現在の御金蔵残高: ${state.gold.toLocaleString()}両（${hist[0].year}年〜${hist[hist.length-1].year}年）;
} else if (currentGraphTab === "mil") {
drawLine("mil", "#ef4444");
sumEl.textContent = 現在の総兵力: ${state.military.toLocaleString()}人（造船技術 第${state.shipLevel}段階）;
} else {
drawLine("support", "#22c55e");
sumEl.textContent = 現在の町人の支持率: ${state.support}%;
}
}
function showGoalResult() {
const modal = document.getElementById("modal-backdrop");
const title = document.getElementById("modal-title");
const body = document.getElementById("modal-body");
modal.classList.add("open");
const rank = getRankingList().findIndex(i => i.isPlayer) + 1;
let honor = "名君の誉れ高き大名";
if (state.pop >= 5000000 && rank === 1) honor = "人類史を超越せし伝説の創世神";
else if (state.pop >= 3000000 && rank === 1) honor = "産業革命を超えた世界一のメガシティ覇王";
else if (state.pop >= 1000000) honor = "百万都市を築き上げた天下の名将軍";
title.textContent = 祝・目標年数（${state.year}年）到達！ 統治結果発表;
body.innerHTML = <div style="text-align:center;padding:10px;background:#0f172a;border-radius:8px;border:1px solid #f59e0b;margin-bottom:10px;"> <div style="font-size:0.85rem;color:#94a3b8;">統治評価称号</div> <div style="font-size:1.3rem;font-weight:bold;color:#fcd34d;margin:4px 0;">【${honor}】</div> <div style="font-size:1rem;">最終人口：<b>${state.pop.toLocaleString()} 人</b>（世界都市ランキング <b>第${rank}位</b>）</div> </div> <canvas id="detail-graph-canvas" width="640" height="240" style="width:100%;background:#0b1322;border:1px solid #334155;border-radius:8px;"></canvas> <div id="graph-summary" style="margin:6px 0 12px;font-size:0.8rem;"></div> <button class="btn-primary" onclick="state.infiniteMode=true;state.speed=1;closeModal();updateUI();">期限を超えて無限モードで統治を続ける</button>;
currentGraphTab = "pop";
drawDetailGraph();
}
function showGameOver(reason) {
const modal = document.getElementById("modal-backdrop");
const title = document.getElementById("modal-title");
const body = document.getElementById("modal-body");
modal.classList.add("open");
title.textContent = "御家断絶・ゲームオーバー";
body.innerHTML = `
${reason}
到達年号：\({state.year}年\){state.month}月 ／ 人口：${state.pop.toLocaleString()}人
直前の自動保存からやり直す
タイトル画面へ戻る

`;
}
function closeModal() {
document.getElementById("modal-backdrop").classList.remove("open");
}
function saveGame(slot, silent) {
try {
localStorage.setItem("edo_sim_" + slot, JSON.stringify(state));
if (!silent) addLog("現在の統治状況を記録しました。");
} catch (e) {}
}
function loadGame(slot) {
const raw = localStorage.getItem("edo_sim_" + slot);
if (!raw) return;
try {
const loaded = JSON.parse(raw);
state = Object.assign(state, loaded);
state.gameOver = false;
generateTerrain(state.city);
document.getElementById("title-screen").style.display = "none";
document.getElementById("game-screen").style.display = window.innerWidth >= 860 ? "grid" : "block";
renderBuildMenu();
recalcCity();
updateUI();
centerCamera();
addLog("記録データから都市運営を再開しました。");
} catch (e) {}
}
function addLog(msg) {
state.logs.unshift(${state.year}年${state.month}月：${msg});
if (state.logs.length > 25) state.logs.pop();
const box = document.getElementById("log-box");
if (box) box.innerHTML = state.logs.map(l => <div class="log-entry">${l}</div>).join("");
}
function renderBuildMenu() {
const cat = document.getElementById("cat-filter").value;
const grid = document.getElementById("build-grid");
grid.innerHTML = "";
BUILDINGS.forEach(b => {
if (cat !== "all" && b.cat !== cat) return;
const div = document.createElement("div");
div.className = "build-card" + (state.selectedBuildId === b.id && !state.demolishMode ? " active" : "");
div.innerHTML = <div class="build-name">${b.name}</div> <div class="build-cost">${b.cost}両（維持-${b.maint}）</div> <div class="build-tag">人口+${b.pop} / 収入+${b.income}${b.waterOnly ? " 【水辺】" : ""}</div>;
div.onclick = () => {
state.demolishMode = false;
state.selectedBuildId = b.id;
document.getElementById("mode-badge").textContent = 建造選択中：${b.name};
renderBuildMenu();
};
grid.appendChild(div);
});
}
function updateUI() {
document.getElementById("map-title").textContent = 古地図：${state.cityName}（城・川・海・街道）;
document.getElementById("date-display").textContent = ${state.year}年 ${state.month}月;
document.getElementById("target-display").textContent = state.infiniteMode ? "(無限モード)" : (目標:${state.targetYear}年);
document.getElementById("gold-display").textContent = ${state.gold.toLocaleString()} 両;
const sign = netIncomeCache >= 0 ? "+" : "";
document.getElementById("income-display").textContent = 月収 +${grossIncomeCache.toLocaleString()} / 維持 -${maintCache.toLocaleString()} (${sign}${netIncomeCache.toLocaleString()});
document.getElementById("pop-display").textContent = ${state.pop.toLocaleString()} 人;
document.getElementById("maxpop-display").textContent = 収容上限 ${state.maxPop.toLocaleString()} 人;
document.getElementById("support-val").textContent = ${state.support}%;
const supBar = document.getElementById("support-bar");
supBar.style.width = ${state.support}%;
supBar.style.background = state.support > 50 ? "#22c55e" : state.support > 25 ? "#f59e0b" : "#ef4444";
const rankList = getRankingList();
const rank = rankList.findIndex(i => i.isPlayer) + 1;
const top1 = rankList[0];
document.getElementById("mil-rank-display").textContent = 兵 ${state.military.toLocaleString()} / 世界 ${rank}位;
document.getElementById("top1-display").textContent = 世界1位: ${top1.name} (${Math.floor(top1.pop / 10000)}万人);
const shipNames = ["第一段階（和船）", "第二段階（大型廻船）", "第三段階（安宅・武装船）", "第四段階（西洋式帆船）", "第五段階（黒船・蒸気艦）"];
document.getElementById("ship-tech-badge").textContent = 造船技術：${shipNames[state.shipLevel - 1]};
document.getElementById("ach-count").textContent = Object.keys(state.achievements).length;
const setG = (id, val) => {
document.getElementById(id + "-val").textContent = ${val}%;
document.getElementById(id + "-bar").style.width = ${val}%;
};
setG("food", state.food);
setG("hygiene", state.hygiene);
setG("order", state.order);
setG("culture", state.culture);
setG("safety", state.safety);
}
function centerCamera() {
const rect = mapCanvas.parentElement.getBoundingClientRect();
cam.zoom = 1.0;
cam.x = rect.width / 2 - (GRID_W * TILE_SIZE) / 2;
cam.y = rect.height / 2 - (GRID_H * TILE_SIZE) / 2;
document.getElementById("zoom-label").textContent = "100%";
}
function setZoom(newZoom, centerX, centerY) {
const rect = mapCanvas.parentElement.getBoundingClientRect();
const cx = centerX !== undefined ? centerX : rect.width / 2;
const cy = centerY !== undefined ? centerY : rect.height / 2;
const clamped = Math.max(0.35, Math.min(3.6, newZoom));
const worldX = (cx - cam.x) / cam.zoom;
const worldY = (cy - cam.y) / cam.zoom;
cam.zoom = clamped;
cam.x = cx - worldX * cam.zoom;
cam.y = cy - worldY * cam.zoom;
document.getElementById("zoom-label").textContent = ${Math.round(cam.zoom * 100)}%;
}
let selectedSetupCity = "edo";
let selectedSetupYear = 1868;
document.querySelectorAll("#city-select-group .option-card").forEach(el => {
el.onclick = () => {
document.querySelectorAll("#city-select-group .option-card").forEach(c => c.classList.remove("selected"));
el.classList.add("selected");
selectedSetupCity = el.dataset.city;
};
});
document.querySelectorAll("#year-select-group .option-card").forEach(el => {
el.onclick = () => {
document.querySelectorAll("#year-select-group .option-card").forEach(c => c.classList.remove("selected"));
el.classList.add("selected");
selectedSetupYear = Number(el.dataset.year);
};
});
if (localStorage.getItem("edo_sim_auto")) {
const btnCont = document.getElementById("btn-continue");
btnCont.style.display = "block";
btnCont.onclick = () => loadGame("auto");
}
document.getElementById("btn-start").onclick = () => {
const names = { edo: "江戸", osaka: "大坂", nagoya: "名古屋" };
state.city = selectedSetupCity;
state.cityName = names[selectedSetupCity];
state.year = 1600;
state.month = 1;
state.infiniteMode = selectedSetupYear === 0;
state.targetYear = selectedSetupYear === 0 ? 9999 : selectedSetupYear;
state.speed = 1;
state.gold = 6000;
state.taxRate = 1.0;
state.pop = selectedSetupCity === "osaka" ? 110000 : selectedSetupCity === "nagoya" ? 50000 : 60000;
state.support = 82;
state.gameOver = false;
state.grid = Array.from({ length: GRID_H }, () => Array(GRID_W).fill(null));
state.rivals = WORLD_CITIES.map(c => ({ ...c, pop: c.base1600 }));
state.history = [{ year: 1600, pop: state.pop, london: 200000, beijing: 700000, gold: state.gold, mil: 500, support: 82 }];
state.logs = [];
generateTerrain(state.city);
document.getElementById("title-screen").style.display = "none";
document.getElementById("game-screen").style.display = window.innerWidth >= 860 ? "grid" : "block";
renderBuildMenu();
recalcCity();
updateUI();
centerCamera();
addLog(${state.cityName}に開府しました！まずは長屋や上水・廻船問屋を整備しましょう。);
};
mapCanvas.addEventListener("pointerdown", e => {
cam.isDragging = true;
cam.dragMoved = false;
cam.lastX = e.clientX;
cam.lastY = e.clientY;
cam.vx = 0;
cam.vy = 0;
mapCanvas.setPointerCapture(e.pointerId);
});
mapCanvas.addEventListener("pointermove", e => {
if (!cam.isDragging) return;
const dx = (e.clientX - cam.lastX) * 1.45;
const dy = (e.clientY - cam.lastY) * 1.45;
if (Math.hypot(dx, dy) > 4) cam.dragMoved = true;
cam.x += dx;
cam.y += dy;
cam.vx = dx * 0.45;
cam.vy = dy * 0.45;
cam.lastX = e.clientX;
cam.lastY = e.clientY;
});
mapCanvas.addEventListener("pointerup", e => {
if (cam.isDragging && !cam.dragMoved) {
const rect = mapCanvas.getBoundingClientRect();
const wx = (e.clientX - rect.left - cam.x) / cam.zoom;
const wy = (e.clientY - rect.top - cam.y) / cam.zoom;
const gx = Math.floor(wx / TILE_SIZE);
const gy = Math.floor(wy / TILE_SIZE);
if (gx >= 0 && gx < GRID_W && gy >= 0 && gy < GRID_H) buildSingle(gx, gy);
}
cam.isDragging = false;
});
mapCanvas.addEventListener("wheel", e => {
e.preventDefault();
const rect = mapCanvas.getBoundingClientRect();
const factor = e.deltaY < 0 ? 1.18 : 0.85;
setZoom(cam.zoom * factor, e.clientX - rect.left, e.clientY - rect.top);
}, { passive: false });
document.getElementById("btn-zoom-in").onclick = () => setZoom(cam.zoom * 1.25);
document.getElementById("btn-zoom-out").onclick = () => setZoom(cam.zoom * 0.8);
document.getElementById("btn-zoom-reset").onclick = () => centerCamera();
document.getElementById("speed-select").onchange = e => { state.speed = Number(e.target.value); };
document.getElementById("tax-select").onchange = e => { state.taxRate = Number(e.target.value); recalcCity(); updateUI(); };
document.getElementById("cat-filter").onchange = () => renderBuildMenu();
document.getElementById("btn-batch-5").onclick = () => batchBuild(5);
document.getElementById("btn-batch-15").onclick = () => batchBuild(15);
document.getElementById("btn-up-type").onclick = () => batchUpgrade(true);
document.getElementById("btn-up-all").onclick = () => batchUpgrade(false);
document.getElementById("btn-demolish").onclick = () => {
state.demolishMode = !state.demolishMode;
document.getElementById("mode-badge").textContent = state.demolishMode ? "【撤去モード中】建物をタップで解体" : 建造選択中：${BUILDINGS[state.selectedBuildId].name};
renderBuildMenu();
};
document.getElementById("btn-open-rank").onclick = () => openModal("ranking");
document.getElementById("btn-open-graph").onclick = () => openModal("graph");
document.getElementById("btn-open-dip").onclick = () => openModal("diplomacy");
document.getElementById("btn-open-bld").onclick = () => openModal("buildings");
document.getElementById("btn-open-ach").onclick = () => openModal("achievements");
document.getElementById("btn-open-save").onclick = () => openModal("saveload");
document.getElementById("modal-close").onclick = () => closeModal();
function renderLoop() {
if (!cam.isDragging && (Math.abs(cam.vx) > 0.1 || Math.abs(cam.vy) > 0.1)) {
cam.x += cam.vx;
cam.y += cam.vy;
cam.vx *= 0.88;
cam.vy *= 0.88;
}
if (document.getElementById("game-screen").style.display !== "none") drawMap();
requestAnimationFrame(renderLoop);
}
requestAnimationFrame(renderLoop);
setInterval(() => {
if (state.speed === 0 || state.gameOver) return;
const steps = state.speed === 10 ? 5 : state.speed === 5 ? 3 : state.speed === 2 ? 2 : 1;
for (let i = 0; i < steps; i++) stepMonth();
}, 550);
</script>
</body>
</html>
