<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>لجنة الأمن // EMPIRE SECURITY VAULT</title>
  <style>
    :root {
      --bg-void: #030709;
      --surface: rgba(8, 18, 23, 0.94);
      --teal-glow: #00F0FF;
      --text: #ECFEFF;
      --muted: #64748B;
      --amber: #F59E0B;
      --danger: #EF4444;
      --hex-clip: polygon(12px 0%, calc(100% - 12px) 0%, 100% 50%, calc(100% - 12px) 100%, 12px 100%, 0% 50%);
      --card-clip: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 16px 100%, 0 calc(100% - 16px));
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Tahoma, system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg-void);
      background-image:
        radial-gradient(circle at 50% 12%, rgba(0, 240, 255, 0.16), transparent 45%),
        radial-gradient(circle at 15% 85%, rgba(8, 145, 178, 0.14), transparent 45%),
        radial-gradient(circle at 85% 80%, rgba(0, 240, 255, 0.08), transparent 45%),
        linear-gradient(rgba(0, 240, 255, 0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 240, 255, 0.03) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 100% 100%, 36px 36px, 36px 36px;
      color: var(--text);
      min-height: 100vh;
      padding: 18px 14px 80px;
    }

    body.locked { overflow: hidden; }
    body.locked .container {
      filter: blur(10px);
      pointer-events: none;
      user-select: none;
    }

    .lock-screen {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 8, 0.96);
      backdrop-filter: blur(10px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 2000;
    }

    .lock-screen.active { display: flex; }

    .lock-card {
      width: 100%;
      max-width: 390px;
      background: linear-gradient(160deg, #09161C 0%, #050C0F 100%);
      border: 1px solid rgba(0, 240, 255, 0.45);
      box-shadow: 0 0 35px rgba(0, 240, 255, 0.18), inset 0 0 24px rgba(0, 240, 255, 0.05);
      clip-path: var(--card-clip);
      padding: 26px 22px;
      text-align: center;
    }

    .lock-crest {
      display: inline-block;
      font-family: monospace, sans-serif;
      font-size: 0.72rem;
      letter-spacing: 1px;
      color: var(--teal-glow);
      background: rgba(0, 240, 255, 0.1);
      border: 1px solid rgba(0, 240, 255, 0.35);
      padding: 4px 12px;
      clip-path: var(--hex-clip);
      margin-bottom: 12px;
    }

    .lock-card h2 {
      font-size: 1.3rem;
      margin-bottom: 6px;
      background: linear-gradient(180deg, #FFFFFF 0%, #94A3B8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .lock-card p { font-size: 0.84rem; color: #7DD3FC; opacity: 0.8; margin-bottom: 16px; }

    .pin-input {
      text-align: center;
      font-size: 1.1rem;
      letter-spacing: 3px;
      font-weight: 700;
      margin-bottom: 12px;
      direction: ltr;
    }

    .lock-error {
      color: #FCA5A5;
      font-size: 0.8rem;
      min-height: 20px;
      margin-bottom: 10px;
    }

    .container {
      max-width: 1180px;
      margin: 0 auto;
      transition: filter 0.2s ease;
    }

    .top-bar {
      background: linear-gradient(135deg, rgba(8, 20, 26, 0.96), rgba(4, 11, 15, 0.96));
      border: 1px solid rgba(0, 240, 255, 0.32);
      box-shadow: 0 0 28px rgba(0, 240, 255, 0.1);
      clip-path: var(--card-clip);
      padding: 18px 22px;
      margin-bottom: 16px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
      position: relative;
    }

    .top-bar::after {
      content: "";
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--teal-glow), #CBD5E1, var(--teal-glow), transparent);
      opacity: 0.7;
    }

    .brand-wrap { display: flex; align-items: center; gap: 14px; }

    .emblem-hex {
      width: 48px;
      height: 48px;
      background: linear-gradient(145deg, #0E2A33, #051014);
      border: 1px solid var(--teal-glow);
      box-shadow: 0 0 16px rgba(0, 240, 255, 0.3);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--teal-glow);
      font-size: 1.3rem;
      clip-path: polygon(50% 0%, 95% 25%, 95% 75%, 50% 100%, 5% 75%, 5% 25%);
    }

    .brand h1 {
      font-size: 1.35rem;
      font-weight: 800;
      background: linear-gradient(180deg, #FFFFFF 10%, #CBD5E1 55%, #64748B 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .brand small {
      display: block;
      color: #67E8F9;
      opacity: 0.78;
      font-size: 0.8rem;
      margin-top: 3px;
    }

    .actions { display: flex; flex-wrap: wrap; gap: 8px; }

    button, .btn-label {
      cursor: pointer;
      border: none;
      border-radius: 7px;
      padding: 9px 14px;
      font-size: 0.85rem;
      font-weight: 700;
      transition: all 0.2s ease;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
    }

    .btn-primary {
      background: linear-gradient(135deg, #067A8E 0%, #00B8CC 100%);
      color: #021014;
      border: 1px solid var(--teal-glow);
      box-shadow: 0 0 16px rgba(0, 240, 255, 0.28);
    }

    .btn-primary:hover {
      background: linear-gradient(135deg, #00C8DF 0%, #22F3FF 100%);
      box-shadow: 0 0 22px rgba(0, 240, 255, 0.45);
    }

    .btn-cyan {
      background: rgba(0, 240, 255, 0.09);
      color: var(--teal-glow);
      border: 1px solid rgba(0, 240, 255, 0.4);
    }

    .btn-cyan:hover { background: rgba(0, 240, 255, 0.19); }

    .btn-dark {
      background: linear-gradient(180deg, #132229, #0A1318);
      color: #E2E8F0;
      border: 1px solid rgba(148, 163, 184, 0.24);
    }

    .btn-dark:hover { border-color: var(--teal-glow); color: var(--teal-glow); }

    .btn-danger {
      background: rgba(239, 68, 68, 0.12);
      color: #FCA5A5;
      border: 1px solid rgba(239, 68, 68, 0.35);
    }

    .btn-sm { padding: 6px 10px; font-size: 0.78rem; }

    .dev-panel {
      display: none;
      background: linear-gradient(145deg, #07171E, #040B0F);
      border: 1px solid var(--teal-glow);
      box-shadow: 0 0 25px rgba(0, 240, 255, 0.16);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 18px;
    }

    .dev-panel.open { display: block; }

    .dev-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid rgba(0, 240, 255, 0.2);
    }

    .dev-header h3 { font-size: 0.96rem; color: var(--teal-glow); }

    .dev-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 10px;
      margin-bottom: 12px;
    }

    .dev-stat {
      background: #04090C;
      border: 1px solid rgba(0, 240, 255, 0.18);
      border-radius: 8px;
      padding: 10px 12px;
      font-family: monospace, sans-serif;
      font-size: 0.8rem;
      color: #99F6E4;
    }

    .dev-actions { display: flex; flex-wrap: wrap; gap: 8px; }

    .main-nav {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 18px;
    }

    .nav-icon-btn {
      background: linear-gradient(180deg, rgba(10, 22, 29, 0.95), rgba(5, 12, 16, 0.95));
      border: 1px solid rgba(0, 240, 255, 0.2);
      border-radius: 10px;
      padding: 13px 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
      color: #94A3B8;
      font-size: 0.92rem;
      font-weight: 700;
    }

    .nav-icon-btn .ico { font-size: 1.35rem; }

    .nav-icon-btn.active {
      background: linear-gradient(180deg, rgba(0, 240, 255, 0.18), rgba(6, 78, 94, 0.25));
      border-color: var(--teal-glow);
      color: #FFFFFF;
      box-shadow: 0 0 18px rgba(0, 240, 255, 0.22), inset 0 0 12px rgba(0, 240, 255, 0.08);
    }

    .composer {
      background: var(--surface);
      border: 1px solid rgba(0, 240, 255, 0.3);
      clip-path: var(--card-clip);
      padding: 20px;
      margin-bottom: 20px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.5);
    }

    .composer h2 {
      font-size: 1.02rem;
      color: var(--teal-glow);
      margin-bottom: 14px;
      padding-bottom: 8px;
      border-bottom: 1px solid rgba(0, 240, 255, 0.16);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 12px;
      margin-bottom: 14px;
    }

    .field { display: flex; flex-direction: column; gap: 6px; }
    .field.full { grid-column: 1 / -1; }

    .field label.main-label {
      font-size: 0.83rem;
      font-weight: 700;
      color: #CBD5E1;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .label-right-actions { display: flex; align-items: center; gap: 8px; }

    .opt {
      font-size: 0.72rem;
      color: var(--amber);
      background: rgba(245, 158, 11, 0.12);
      padding: 1px 7px;
      border-radius: 4px;
    }

    .multi-links-box {
      background: #04090C;
      border: 1px solid rgba(0, 240, 255, 0.22);
      border-radius: 8px;
      padding: 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .link-row { display: flex; gap: 8px; align-items: center; }
    .link-row input { direction: ltr; text-align: left; }

    input, textarea {
      width: 100%;
      padding: 10px 13px;
      border-radius: 7px;
      border: 1px solid rgba(0, 240, 255, 0.24);
      background: #04090C;
      color: var(--text);
      font-size: 0.88rem;
      outline: none;
    }

    textarea { min-height: 70px; resize: vertical; }
    input:focus, textarea:focus {
      border-color: var(--teal-glow);
      box-shadow: 0 0 10px rgba(0, 240, 255, 0.18);
    }

    .media-drop {
      background: #04090C;
      border: 1px dashed rgba(0, 240, 255, 0.42);
      border-radius: 8px;
      padding: 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .media-row { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    .media-info { font-size: 0.78rem; color: #5EEAD4; font-family: monospace, sans-serif; }

    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 16px;
    }

    .search-input { max-width: 340px; width: 100%; }
    .stats-mini { font-size: 0.82rem; color: #67E8F9; font-family: monospace, sans-serif; }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(295px, 1fr));
      gap: 16px;
    }

    .item-card {
      background: linear-gradient(180deg, rgba(9, 21, 28, 0.96), rgba(5, 11, 15, 0.96));
      border: 1px solid rgba(0, 240, 255, 0.22);
      clip-path: var(--card-clip);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .item-card:hover {
      transform: translateY(-3px);
      border-color: var(--teal-glow);
      box-shadow: 0 8px 24px rgba(0, 240, 255, 0.14);
    }

    .item-media {
      width: 100%;
      height: 185px;
      background: #030709;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      border-bottom: 1px solid rgba(0, 240, 255, 0.16);
    }

    .item-media img, .item-media video, .item-media iframe {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border: none;
    }

    .item-media img { cursor: pointer; }

    .no-media {
      color: var(--muted);
      font-size: 0.8rem;
      font-family: monospace, sans-serif;
      padding: 14px;
      text-align: center;
    }

    .item-body {
      padding: 15px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .tag-pill {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      color: var(--teal-glow);
      background: rgba(0, 240, 255, 0.1);
      border: 1px solid rgba(0, 240, 255, 0.35);
      padding: 2px 10px;
      clip-path: var(--hex-clip);
      margin-bottom: 6px;
    }

    .item-title { font-size: 1rem; font-weight: 700; margin-bottom: 8px; color: #F8FAFC; }

    .links-stack { display: flex; flex-direction: column; gap: 6px; margin-bottom: 8px; }

    .link-chip {
      background: rgba(0, 240, 255, 0.06);
      border: 1px solid rgba(0, 240, 255, 0.2);
      border-radius: 6px;
      padding: 6px 8px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .link-url {
      font-family: monospace, sans-serif;
      font-size: 0.76rem;
      color: var(--teal-glow);
      word-break: break-all;
      direction: ltr;
      text-align: left;
    }

    .link-btns { display: flex; gap: 6px; flex-wrap: wrap; }

    .item-notes {
      font-size: 0.84rem;
      color: #CBD5E1;
      background: rgba(245, 158, 11, 0.07);
      border-right: 2px solid var(--amber);
      padding: 6px 9px;
      border-radius: 5px;
      white-space: pre-wrap;
      margin-bottom: 7px;
    }

    .item-meta { font-size: 0.74rem; color: var(--muted); font-family: monospace, sans-serif; }
    .item-actions { display: flex; flex-wrap: wrap; gap: 7px; align-items: center; }

    .chat-stream { display: flex; flex-direction: column; gap: 12px; }

    .chat-bubble {
      background: linear-gradient(135deg, rgba(9, 22, 29, 0.96), rgba(5, 12, 16, 0.96));
      border: 1px solid rgba(0, 240, 255, 0.24);
      border-right: 4px solid var(--teal-glow);
      border-radius: 10px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .chat-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    .chat-text {
      font-size: 0.92rem;
      line-height: 1.5;
      white-space: pre-wrap;
      color: #F8FAFC;
    }

    .chat-media-box {
      max-width: 340px;
      border-radius: 8px;
      overflow: hidden;
      border: 1px solid rgba(0, 240, 255, 0.25);
    }

    .chat-media-box img, .chat-media-box video {
      width: 100%;
      max-height: 220px;
      object-fit: cover;
      display: block;
      cursor: pointer;
    }

    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      padding: 46px 16px;
      color: #67E8F9;
      opacity: 0.75;
      background: var(--surface);
      border-radius: 12px;
      border: 1px dashed rgba(0, 240, 255, 0.3);
    }

    .modal {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 8, 0.93);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 999;
    }

    .modal.open { display: flex; }

    .modal img, .modal video {
      max-width: 92vw;
      max-height: 85vh;
      border-radius: 10px;
      border: 1px solid var(--teal-glow);
      box-shadow: 0 0 25px rgba(0, 240, 255, 0.25);
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: #07171E;
      color: var(--teal-glow);
      border: 1px solid var(--teal-glow);
      box-shadow: 0 0 18px rgba(0, 240, 255, 0.28);
      padding: 10px 18px;
      border-radius: 8px;
      font-size: 0.85rem;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
      z-index: 3000;
    }

    .toast.show { opacity: 1; }
  </style>
</head>
<body class="locked">
  <div id="lockScreen" class="lock-screen active">
    <form class="lock-card" onsubmit="unlockVault(event)">
      <div class="lock-crest">SECURITY COMMITTEE // LOCK</div>
      <h2>🔒 لجنة الأمن</h2>
      <p>أدخل الرمز السري لفتح الخزنة والوصول إلى السجلات</p>
      <input
        type="password"
        id="pinInput"
        class="pin-input"
        placeholder="••••••••••"
        autocomplete="off"
        required
      />
      <div id="lockError" class="lock-error"></div>
      <button type="submit" class="btn-primary" style="width:100%; justify-content:center;">فتح القفل</button>
    </form>
  </div>

  <div class="container">
    <header class="top-bar">
      <div class="brand-wrap">
        <div class="emblem-hex">🛡</div>
        <div class="brand">
          <h1>لجنة الأمن // SECURITY VAULT</h1>
          <small>الدردشات • المنشورات • الحسابات • روابط اختيارية بلا حدود • سكرين صور وفيديو</small>
        </div>
      </div>
      <div class="actions">
        <button type="button" class="btn-dark" onclick="lockVault()">🔒 قفل الآن</button>
        <button type="button" class="btn-cyan" onclick="openDevPanel()">🛠 أدوات المطور</button>
        <button type="button" class="btn-cyan" onclick="exportBackup()">⬇ تصدير JSON</button>
        <label class="btn-label btn-dark">
          ⬆ استيراد JSON
          <input type="file" accept="application/json" style="display:none" onchange="importBackup(event)" />
        </label>
      </div>
    </header>

    <section id="devPanel" class="dev-panel">
      <div class="dev-header">
        <h3>🛠 لوحة تحكم المطور الخاصة</h3>
        <button type="button" class="btn-dark btn-sm" onclick="closeDevPanel()">إغلاق اللوحة</button>
      </div>
      <div class="dev-grid" id="devStatsGrid"></div>
      <div class="dev-actions">
        <button type="button" class="btn-cyan btn-sm" onclick="changePasscode()">🔑 تغيير رمز القفل</button>
        <button type="button" class="btn-danger btn-sm" onclick="clearCurrentTabData()">🗑 مسح بيانات التبويب الحالي</button>
      </div>
    </section>

    <nav class="main-nav">
      <button type="button" class="nav-icon-btn" data-tab="chats" onclick="switchMainTab('chats')">
        <span class="ico">💬</span>
        <span>الدردشات</span>
      </button>
      <button type="button" class="nav-icon-btn active" data-tab="posts" onclick="switchMainTab('posts')">
        <span class="ico">📌</span>
        <span>المنشورات</span>
      </button>
      <button type="button" class="nav-icon-btn" data-tab="accounts" onclick="switchMainTab('accounts')">
        <span class="ico">👤</span>
        <span>الحسابات</span>
      </button>
    </nav>

    <section class="composer">
      <h2 id="composerTitle">🛡 إضافة منشور / سجل جديد</h2>
      <form id="entryForm" onsubmit="createEntry(event)">
        <div class="form-grid">
          <div class="field full">
            <label class="main-label" for="entryTitle">
              <span id="titleLabelText">العنوان</span>
            </label>
            <input type="text" id="entryTitle" placeholder="اكتب العنوان..." required />
          </div>

          <div class="field full">
            <label class="main-label">
              <span id="linksLabelText">الروابط (يمكنك تركها فارغة أو إضافة عدد غير محدود من الروابط)</span>
              <span class="label-right-actions">
                <span class="opt">اختياري</span>
                <button type="button" class="btn-cyan btn-sm" onclick="addLinkField()">+ إضافة رابط</button>
              </span>
            </label>
            <div class="multi-links-box" id="linksContainer"></div>
          </div>

          <div class="field full">
            <label class="main-label">
              <span>سكرين المخالفة أو الوسائط (صور أو فيديو)</span>
              <span class="opt">اختياري</span>
            </label>
            <div class="media-drop">
              <div class="media-row">
                <label class="btn-label btn-cyan">
                  📁 اختيار صورة أو فيديو (سكرين)
                  <input type="file" id="mediaFileInput" accept="image/*,video/*" style="display:none" onchange="onMediaFile(event)" />
                </label>
                <button type="button" class="btn-dark" onclick="clearMediaFile()">إزالة الملف</button>
                <span class="media-info" id="mediaStatus">لم يتم اختيار ملف</span>
              </div>
              <input type="text" id="mediaUrlInput" placeholder="أو ضع رابط مباشر لصورة أو فيديو (اختياري)..." />
            </div>
          </div>

          <div class="field full">
            <label class="main-label" for="entryNotes">
              <span id="notesLabelText">ملاحظات</span>
              <span class="opt">اختياري</span>
            </label>
            <textarea id="entryNotes" placeholder="أضف ملاحظات إضافية هنا (اختياري)..."></textarea>
          </div>
        </div>

        <button type="submit" class="btn-primary" id="submitBtnText">+ حفظ في المنشورات</button>
      </form>
    </section>

    <div class="filter-bar">
      <input type="search" id="searchInput" class="search-input" placeholder="🔍 ابحث في أسماء الحسابات، العناوين، الروابط، أو الملاحظات..." oninput="renderActiveView()" />
      <div class="stats-mini" id="itemsCounter">العدد: 0</div>
    </div>

    <div id="viewContainer"></div>
  </div>

  <div id="modal" class="modal" onclick="closeModal()">
    <div id="modalBox" onclick="event.stopPropagation()"></div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    const DATA_KEY = "empire_hub_platform_v3";
    const PIN_KEY = "empire_hub_passcode_v2";
    const DEV_KEY = "empire_hub_devkey_v1";
    const DEFAULT_PIN = "lk5s6uvj8q";
    const DEFAULT_DEV_PIN = "xvi978g95n";
    let devUnlocked = false;

    function getPasscode() {
      return localStorage.getItem(PIN_KEY) || DEFAULT_PIN;
    }

    function getDevPasscode() {
      return localStorage.getItem(DEV_KEY) || DEFAULT_DEV_PIN;
    }

    function unlockVault(e) {
      e.preventDefault();
      const input = document.getElementById("pinInput");
      const err = document.getElementById("lockError");
      if (input.value.trim() === getPasscode()) {
        err.textContent = "";
        input.value = "";
        document.getElementById("lockScreen").classList.remove("active");
        document.body.classList.remove("locked");
        showToast("تم فتح قفل لجنة الأمن");
      } else {
        err.textContent = "الرمز السري غير صحيح، حاول مرة أخرى.";
        input.value = "";
        input.focus();
      }
    }

    function lockVault() {
      devUnlocked = false;
      closeDevPanel();
      document.body.classList.add("locked");
      document.getElementById("lockScreen").classList.add("active");
      document.getElementById("lockError").textContent = "";
      setTimeout(() => document.getElementById("pinInput").focus(), 100);
    }

    function openDevPanel() {
      if (!devUnlocked) {
        const key = prompt("أدخل رمز أدوات المطور:");
        if (key === null) return;
        if (key.trim() !== getDevPasscode()) {
          showToast("تم رفض الوصول: رمز المطور غير صحيح");
          return;
        }
        devUnlocked = true;
      }
      renderDevStats();
      document.getElementById("devPanel").classList.add("open");
    }

    function closeDevPanel() {
      document.getElementById("devPanel").classList.remove("open");
    }

    function renderDevStats() {
      const raw = localStorage.getItem(DATA_KEY) || "";
      const kb = (new Blob([raw]).size / 1024).toFixed(1);
      document.getElementById("devStatsGrid").innerHTML = `
        <div class="dev-stat">CHATS: ${(state.chats || []).length}</div>
        <div class="dev-stat">POSTS: ${(state.posts || []).length}</div>
        <div class="dev-stat">ACCOUNTS: ${(state.accounts || []).length}</div>
        <div class="dev-stat">STORAGE: ${kb} KB</div>
      `;
    }

    function changePasscode() {
      if (!devUnlocked) return;
      const next = prompt("أدخل رمز قفل المنصة الجديد (4 أحرف/أرقام أو أكثر):");
      if (!next || next.trim().length < 4) {
        showToast("يجب أن يتكون الرمز من 4 خانات على الأقل");
        return;
      }
      localStorage.setItem(PIN_KEY, next.trim());
      showToast("تم تحديث رمز قفل المنصة بنجاح");
    }

    function clearCurrentTabData() {
      if (!devUnlocked) return;
      const tab = state.activeTab;
      if (!confirm("هل أنت متأكد من مسح جميع سجلات هذا القسم؟")) return;
      state[tab] = [];
      saveState();
      renderDevStats();
      renderActiveView();
      showToast("تم مسح سجلات القسم الحالي");
    }

    let state = JSON.parse(localStorage.getItem(DATA_KEY) || "null") || {
      activeTab: "posts",
      chats: [],
      posts: [],
      accounts: []
    };

    let pickedMedia = { dataUrl: "", kind: "" };

    function saveState() {
      try {
        localStorage.setItem(DATA_KEY, JSON.stringify(state));
        return true;
      } catch {
        showToast("مساحة التخزين المحلية ممتلئة! استخدم روابط أو ملفات أصغر.");
        return false;
      }
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2400);
    }

    function syncComposerLabels() {
      const tab = state.activeTab;
      const composerTitle = document.getElementById("composerTitle");
      const titleLabel = document.getElementById("titleLabelText");
      const titleInput = document.getElementById("entryTitle");
      const notesLabel = document.getElementById("notesLabelText");
      const notesInput = document.getElementById("entryNotes");
      const submitBtn = document.getElementById("submitBtnText");

      if (tab === "chats") {
        composerTitle.textContent = "💬 إضافة رسالة / سجل دردشة جديد";
        titleLabel.textContent = "عنوان الدردشة أو المرسل";
        titleInput.placeholder = "مثال: دردشة لجنة الأمن / ملاحظة فورية...";
        notesLabel.textContent = "نص الرسالة / ملاحظات";
        notesInput.placeholder = "اكتب نص الدردشة أو الملاحظات هنا (اختياري)...";
        submitBtn.textContent = "+ إرسال وحفظ في الدردشات";
      } else if (tab === "accounts") {
        composerTitle.textContent = "👤 إضافة حساب مع سكرين";
        titleLabel.textContent = "اسم الحساب / المعرف";
        titleInput.placeholder = "اكتب اسم الحساب أو المعرف...";
        notesLabel.textContent = "ملاحظات الحساب";
        notesInput.placeholder = "أضف ملاحظات عن الحساب هنا (اختياري)...";
        submitBtn.textContent = "+ حفظ الحساب مع السكرين";
      } else {
        composerTitle.textContent = "🛡 إضافة منشور / سجل جديد";
        titleLabel.textContent = "العنوان";
        titleInput.placeholder = "اكتب العنوان...";
        notesLabel.textContent = "ملاحظات";
        notesInput.placeholder = "أضف ملاحظات إضافية هنا (اختياري)...";
        submitBtn.textContent = "+ حفظ في المنشورات";
      }
    }

    function switchMainTab(tab) {
      state.activeTab = tab;
      saveState();
      document.querySelectorAll(".nav-icon-btn").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.tab === tab);
      });
      syncComposerLabels();
      renderActiveView();
    }

    function initLinkFields(count = 1) {
      const box = document.getElementById("linksContainer");
      box.innerHTML = "";
      for (let i = 0; i < count; i++) {
        addLinkField(i > 0);
      }
    }

    function addLinkField(allowRemove = true) {
      const box = document.getElementById("linksContainer");
      const index = box.children.length + 1;
      const row = document.createElement("div");
      row.className = "link-row";

      const input = document.createElement("input");
      input.type = "text";
      input.className = "multi-link-input";
      input.placeholder = `اختياري: https://... (رابط #${index})`;
      row.appendChild(input);

      if (allowRemove || box.children.length > 0) {
        const removeBtn = document.createElement("button");
        removeBtn.type = "button";
        removeBtn.className = "btn-danger btn-sm";
        removeBtn.textContent = "✖";
        removeBtn.onclick = () => row.remove();
        row.appendChild(removeBtn);
      }

      box.appendChild(row);
    }

    function getCollectedLinks() {
      return Array.from(document.querySelectorAll(".multi-link-input"))
        .map(el => el.value.trim())
        .filter(Boolean);
    }

    function onMediaFile(e) {
      const file = e.target.files[0];
      if (!file) return;
      const isVid = file.type.startsWith("video/");
      const isImg = file.type.startsWith("image/");
      if (!isVid && !isImg) {
        showToast("اختر صورة أو فيديو فقط");
        return;
      }
      const reader = new FileReader();
      reader.onload = () => {
        pickedMedia = { dataUrl: reader.result, kind: isVid ? "video" : "image" };
        document.getElementById("mediaStatus").textContent = `محدد (${isVid ? "فيديو" : "سكرين/صورة"}): ${file.name}`;
        document.getElementById("mediaUrlInput").value = "";
      };
      reader.readAsDataURL(file);
    }

    function clearMediaFile() {
      pickedMedia = { dataUrl: "", kind: "" };
      document.getElementById("mediaFileInput").value = "";
      document.getElementById("mediaStatus").textContent = "لم يتم اختيار ملف";
    }

    function detectKindFromUrl(url) {
      if (!url) return "none";
      if (/\.(mp4|webm|ogg|mov)(\?.*)?$/i.test(url) || /youtube\.com|youtu\.be|vimeo\.com/i.test(url)) {
        return "video";
      }
      return "image";
    }

    function getYT(url) {
      const m = url.match(/(?:youtube\.com\/(?:watch\?v=|shorts\/|embed\/)|youtu\.be\/)([a-zA-Z0-9_-]{11})/);
      return m ? `https://www.youtube.com/embed/${m[1]}` : null;
    }

    function createEntry(e) {
      e.preventDefault();
      const title = document.getElementById("entryTitle").value.trim();
      const links = getCollectedLinks();
      const mediaUrlInput = document.getElementById("mediaUrlInput").value.trim();
      const notes = document.getElementById("entryNotes").value.trim();

      let mediaUrl = "";
      let mediaKind = "none";

      if (pickedMedia.dataUrl) {
        mediaUrl = pickedMedia.dataUrl;
        mediaKind = pickedMedia.kind;
      } else if (mediaUrlInput) {
        mediaUrl = mediaUrlInput;
        mediaKind = detectKindFromUrl(mediaUrlInput);
      }

      const targetBucket = state.activeTab;
      const prefix = targetBucket === "chats" ? "CHAT-" : targetBucket === "accounts" ? "ACC-" : "SEC-";

      const record = {
        id: prefix + Date.now().toString(36).toUpperCase(),
        title,
        links,
        mediaUrl,
        mediaKind,
        notes,
        likes: 0,
        createdAt: new Date().toLocaleDateString("ar-IQ")
      };

      state[targetBucket].unshift(record);
      if (!saveState()) {
        state[targetBucket].shift();
        return;
      }

      document.getElementById("entryForm").reset();
      initLinkFields(1);
      clearMediaFile();
      renderActiveView();
      if (devUnlocked) renderDevStats();
      showToast("تم الحفظ بنجاح");
    }

    function likeItem(bucket, id) {
      const item = (state[bucket] || []).find(x => x.id === id);
      if (!item) return;
      item.likes = (item.likes || 0) + 1;
      saveState();
      renderActiveView();
    }

    function deleteItem(bucket, id) {
      state[bucket] = (state[bucket] || []).filter(x => x.id !== id);
      saveState();
      renderActiveView();
      if (devUnlocked) renderDevStats();
      showToast("تم الحذف");
    }

    function copyVal(text) {
      navigator.clipboard.writeText(text).then(() => showToast("تم النسخ"));
    }

    function openModal(kind, src) {
      const box = document.getElementById("modalBox");
      box.innerHTML = kind === "video"
        ? `<video src="${src}" controls autoplay></video>`
        : `<img src="${src}" alt="معاينة" />`;
      document.getElementById("modal").classList.add("open");
    }

    function closeModal() {
      document.getElementById("modalBox").innerHTML = "";
      document.getElementById("modal").classList.remove("open");
    }

    function exportBackup() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "security-vault-backup.json";
      a.click();
      showToast("تم تصدير النسخة الاحتياطية");
    }

    function importBackup(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (parsed && typeof parsed === "object") {
            ["chats", "posts", "accounts"].forEach(k => {
              if (Array.isArray(parsed[k])) {
                state[k] = [...parsed[k], ...(state[k] || [])];
              }
            });
            saveState();
            renderActiveView();
            if (devUnlocked) renderDevStats();
            showToast("تم استيراد البيانات بنجاح");
          }
        } catch {
          showToast("ملف JSON غير صالح");
        }
      };
      reader.readAsText(file);
    }

    function escapeHtml(s) {
      return (s || "").replace(/[&<>"']/g, c => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[c]));
    }

    function getItemLinks(item) {
      if (Array.isArray(item.links)) return item.links.filter(Boolean);
      if (item.link) return [item.link];
      return [];
    }

    function renderLinksHtml(links) {
      if (!links.length) return "";
      return `
        <div class="links-stack">
          ${links.map((u, idx) => {
            const safeU = escapeHtml(u);
            return `
              <div class="link-chip">
                <div class="link-url">#${idx + 1} • ${safeU}</div>
                <div class="link-btns">
                  <a class="btn-cyan btn-sm" href="${safeU}" target="_blank" rel="noopener noreferrer">فتح الرابط</a>
                  <button type="button" class="btn-dark btn-sm" onclick="copyVal('${safeU}')">نسخ</button>
                </div>
              </div>
            `;
          }).join("")}
        </div>
      `;
    }

    function renderActiveView() {
      const bucket = state.activeTab;
      const container = document.getElementById("viewContainer");
      const q = document.getElementById("searchInput").value.trim().toLowerCase();

      const rawList = state[bucket] || [];
      const list = rawList.filter(item => {
        const itemLinks = getItemLinks(item);
        return !q ||
          (item.title && item.title.toLowerCase().includes(q)) ||
          itemLinks.some(u => u.toLowerCase().includes(q)) ||
          (item.notes && item.notes.toLowerCase().includes(q));
      });

      document.getElementById("itemsCounter").textContent = `العدد: ${list.length}`;

      if (!list.length) {
        container.innerHTML = `<div class="cards-grid"><div class="empty-state">لا توجد عناصر في هذا القسم حالياً. أضف عنصراً جديداً من النموذج بالأعلى.</div></div>`;
        return;
      }

      if (bucket === "chats") {
        container.className = "chat-stream";
        container.innerHTML = list.map(c => {
          const title = escapeHtml(c.title);
          const notes = escapeHtml(c.notes);
          const media = escapeHtml(c.mediaUrl);
          const links = getItemLinks(c);

          let mediaBlock = "";
          if (c.mediaKind === "image" && media) {
            mediaBlock = `<div class="chat-media-box"><img src="${media}" alt="${title}" onclick="openModal('image', '${media}')" /></div>`;
          } else if (c.mediaKind === "video" && media) {
            mediaBlock = `<div class="chat-media-box"><video src="${media}" controls preload="metadata"></video></div>`;
          }

          return `
            <article class="chat-bubble">
              <div class="chat-head">
                <strong>${title}</strong>
                <span class="item-meta">${c.id} • ${c.createdAt || ""}</span>
              </div>
              ${notes ? `<div class="chat-text">${notes}</div>` : ""}
              ${mediaBlock}
              ${renderLinksHtml(links)}
              <div class="item-actions">
                <button type="button" class="btn-dark btn-sm" onclick="likeItem('chats', '${c.id}')">⚡ ${c.likes || 0}</button>
                <button type="button" class="btn-danger btn-sm" onclick="deleteItem('chats', '${c.id}')">حذف</button>
              </div>
            </article>
          `;
        }).join("");
        return;
      }

      container.className = "cards-grid";
      container.innerHTML = list.map(item => {
        const title = escapeHtml(item.title);
        const notes = escapeHtml(item.notes);
        const media = escapeHtml(item.mediaUrl);
        const isData = item.mediaUrl && item.mediaUrl.startsWith("data:");
        const links = getItemLinks(item);

        let mediaHtml = `<div class="no-media">[ بدون صورة أو فيديو ]</div>`;
        let extraMediaBtn = "";

        if (item.mediaKind === "image" && media) {
          mediaHtml = `<img src="${media}" alt="${title}" onclick="openModal('image', '${media}')" onerror="this.parentElement.innerHTML='<div class=no-media>تعذر تحميل الصورة</div>'" />`;
          extraMediaBtn = `<button type="button" class="btn-cyan" onclick="openModal('image', '${media}')">تكبير</button>`;
        } else if (item.mediaKind === "video" && media) {
          const yt = getYT(item.mediaUrl);
          if (yt) {
            mediaHtml = `<iframe src="${yt}" allowfullscreen loading="lazy"></iframe>`;
          } else if (isData || /\.(mp4|webm|ogg|mov)(\?.*)?$/i.test(item.mediaUrl)) {
            mediaHtml = `<video src="${media}" preload="metadata" onclick="openModal('video', '${media}')" style="cursor:pointer"></video>`;
            extraMediaBtn = `<button type="button" class="btn-cyan" onclick="openModal('video', '${media}')">تشغيل</button>`;
          } else {
            mediaHtml = `<div class="no-media">▶ رابط فيديو محفوظ</div>`;
          }
        }

        const notesBox = notes ? `<div class="item-notes">${notes}</div>` : "";

        return `
          <article class="item-card">
            <div class="item-media">${mediaHtml}</div>
            <div class="item-body">
              <div>
                <span class="tag-pill">${bucket === "accounts" ? "ACCOUNT" : "SECURITY"}</span>
                <div class="item-title">${title}</div>
                ${renderLinksHtml(links)}
                ${notesBox}
                <div class="item-meta">${item.id} • ${item.createdAt || ""}</div>
              </div>
              <div class="item-actions">
                <button type="button" class="btn-dark" onclick="likeItem('${bucket}', '${item.id}')">⚡ ${item.likes || 0}</button>
                ${extraMediaBtn}
                <button type="button" class="btn-danger" onclick="deleteItem('${bucket}', '${item.id}')">حذف</button>
              </div>
            </div>
          </article>
        `;
      }).join("");
    }

    initLinkFields(1);
    switchMainTab(state.activeTab || "posts");
    setTimeout(() => document.getElementById("pinInput").focus(), 100);
  </script>
</body>
</html>
