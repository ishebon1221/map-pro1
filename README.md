<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#080c14" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="ReviewPro" />
  <meta name="description" content="نظام ذكي لإدارة تقييمات Google Maps للعيادات الطبية" />

  <!-- PWA -->
  <link rel="manifest" href="/manifest.json" />
  <link rel="apple-touch-icon" href="/icons/icon-192.png" />

  <!-- Open Graph -->
  <meta property="og:title" content="ReviewPro - إدارة تقييمات العيادات" />
  <meta property="og:description" content="نظام ذكي بالذكاء الاصطناعي لتحسين تقييمات Google Maps" />
  <meta property="og:type" content="website" />

  <title>ReviewPro ⭐</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Almarai:wght@300;400;700;800&family=IBM+Plex+Mono:wght@500&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg: #080c14;
      --bg2: #0d1117;
      --bg3: #111827;
      --border: rgba(255,255,255,0.07);
      --border2: rgba(255,255,255,0.12);
      --text: #e2e8f0;
      --text2: #94a3b8;
      --text3: #475569;
      --blue: #0ea5e9;
      --blue2: #38bdf8;
      --green: #10b981;
      --green2: #34d399;
      --yellow: #f59e0b;
      --red: #ef4444;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
    html, body { height: 100%; overflow: hidden; }
    body {
      font-family: 'Almarai', sans-serif;
      background: var(--bg);
      color: var(--text);
      overscroll-behavior: none;
    }
    #app { height: 100%; display: flex; flex-direction: column; }

    /* ── SCROLLABLE AREA ── */
    .page { flex: 1; overflow-y: auto; -webkit-overflow-scrolling: touch; padding-bottom: calc(80px + var(--safe-bottom)); }
    .page::-webkit-scrollbar { display: none; }

    /* ── TOP BAR ── */
    .topbar {
      padding: calc(var(--safe-top) + 12px) 16px 12px;
      background: rgba(8,12,20,0.97);
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      position: sticky; top: 0; z-index: 100;
      display: flex; align-items: center; gap: 12px;
    }
    .topbar-title { flex: 1; }
    .topbar-title h1 { font-size: 17px; font-weight: 800; color: var(--text); }
    .topbar-title p { font-size: 11px; color: var(--text3); margin-top: 1px; }
    .logo { width: 36px; height: 36px; border-radius: 10px; background: linear-gradient(135deg, var(--blue), #0284c7); display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }

    /* ── BOTTOM NAV ── */
    .bottom-nav {
      position: fixed; bottom: 0; left: 0; right: 0;
      padding: 10px 0 calc(10px + var(--safe-bottom));
      background: rgba(8,12,20,0.97);
      border-top: 1px solid var(--border);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      display: flex; z-index: 100;
    }
    .nav-btn { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 3px; padding: 6px 4px; cursor: pointer; border: none; background: none; color: var(--text3); font-family: 'Almarai', sans-serif; font-size: 10px; font-weight: 700; transition: color .2s; }
    .nav-btn.active { color: var(--blue2); }
    .nav-btn .nav-icon { font-size: 20px; }

    /* ── CARDS ── */
    .card { background: rgba(255,255,255,0.03); border: 1px solid var(--border); border-radius: 16px; }
    .card-blue { background: rgba(56,189,248,0.05); border: 1px solid rgba(56,189,248,0.15); border-radius: 16px; }
    .card-green { background: rgba(16,185,129,0.05); border: 1px solid rgba(16,185,129,0.15); border-radius: 16px; }

    /* ── INPUTS ── */
    .inp { width: 100%; padding: 12px 14px; border-radius: 10px; border: 1px solid rgba(255,255,255,0.1); background: rgba(255,255,255,0.05); color: var(--text); font-family: 'Almarai', sans-serif; font-size: 15px; outline: none; transition: all .2s; resize: none; }
    .inp:focus { border-color: var(--blue); background: rgba(14,165,233,0.07); }
    .inp::placeholder { color: var(--text3); }
    select.inp { appearance: none; cursor: pointer; }
    select.inp option { background: var(--bg2); }

    /* ── BUTTONS ── */
    .btn { padding: 13px 20px; border-radius: 12px; border: none; cursor: pointer; font-family: 'Almarai', sans-serif; font-size: 15px; font-weight: 700; transition: all .2s; display: flex; align-items: center; justify-content: center; gap: 8px; }
    .btn:active { transform: scale(0.97); }
    .btn-primary { background: linear-gradient(135deg, #0ea5e9, #0284c7); color: #fff; box-shadow: 0 4px 15px rgba(14,165,233,0.25); }
    .btn-primary:disabled { opacity: .5; cursor: not-allowed; transform: none; }
    .btn-ghost { background: rgba(255,255,255,0.05); color: var(--text2); border: 1px solid var(--border); }
    .btn-sm { padding: 7px 14px; font-size: 12px; border-radius: 8px; }
    .btn-full { width: 100%; }

    /* ── TAGS ── */
    .tag { display: inline-block; padding: 3px 10px; border-radius: 20px; font-size: 11px; font-weight: 700; }
    .tag-green { background: rgba(52,211,153,0.12); color: var(--green2); border: 1px solid rgba(52,211,153,0.2); }
    .tag-red { background: rgba(248,113,113,0.12); color: #f87171; border: 1px solid rgba(248,113,113,0.2); }
    .tag-yellow { background: rgba(251,191,36,0.12); color: #fbbf24; border: 1px solid rgba(251,191,36,0.2); }
    .tag-blue { background: rgba(56,189,248,0.12); color: var(--blue2); border: 1px solid rgba(56,189,248,0.2); }

    /* ── RESULT BOXES ── */
    .result { padding: 16px; border-radius: 12px; font-size: 14px; line-height: 1.9; white-space: pre-wrap; color: #cbd5e1; animation: fadeUp .3s ease; }
    .result-green { background: rgba(16,185,129,0.05); border: 1px solid rgba(16,185,129,0.15); }
    .result-blue { background: rgba(56,189,248,0.05); border: 1px solid rgba(56,189,248,0.15); }

    /* ── STEP TABS ── */
    .steps { display: flex; overflow-x: auto; gap: 0; border-bottom: 1px solid var(--border); }
    .steps::-webkit-scrollbar { display: none; }
    .step-tab { flex-shrink: 0; padding: 10px 14px; font-size: 12px; font-weight: 700; cursor: pointer; border-bottom: 2px solid transparent; color: var(--text3); white-space: nowrap; transition: all .2s; }
    .step-tab.active { color: var(--blue2); border-bottom-color: var(--blue2); }

    /* ── CLINIC CARD ── */
    .clinic-row { padding: 14px 16px; border-radius: 12px; border: 1px solid var(--border); background: rgba(255,255,255,0.02); cursor: pointer; transition: all .2s; margin-bottom: 10px; }
    .clinic-row:active, .clinic-row.active { border-color: rgba(56,189,248,0.3); background: rgba(56,189,248,0.04); }

    /* ── STARS ── */
    .star-row { display: flex; gap: 6px; }
    .star { font-size: 26px; cursor: pointer; transition: transform .1s; user-select: none; }
    .star:active { transform: scale(1.3); }

    /* ── INSTALL BANNER ── */
    #install-banner { display: none; margin: 12px 16px 0; padding: 14px 16px; border-radius: 14px; background: linear-gradient(135deg, rgba(14,165,233,0.1), rgba(2,132,199,0.08)); border: 1px solid rgba(14,165,233,0.25); align-items: center; gap: 12px; }
    #install-banner.show { display: flex; }

    /* ── SPINNER ── */
    .spinner { width: 18px; height: 18px; border: 2px solid rgba(255,255,255,0.15); border-top-color: var(--blue2); border-radius: 50%; animation: spin .7s linear infinite; }

    /* ── EMPTY STATE ── */
    .empty { text-align: center; padding: 48px 20px; }
    .empty .icon { font-size: 48px; margin-bottom: 14px; }
    .empty h3 { font-size: 16px; color: var(--text2); margin-bottom: 8px; }
    .empty p { font-size: 13px; color: var(--text3); }

    /* ── SECTION LABEL ── */
    .lbl { display: block; color: var(--text3); font-size: 12px; font-weight: 700; margin-bottom: 7px; letter-spacing: .5px; }

    /* ── DIVIDER ── */
    .divider { height: 1px; background: var(--border); margin: 18px 0; }

    /* ── STAT GRID ── */
    .stat-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    .stat-box { text-align: center; padding: 12px 8px; border-radius: 12px; background: rgba(255,255,255,0.03); border: 1px solid var(--border); }
    .stat-num { font-size: 22px; font-weight: 800; }
    .stat-lbl { font-size: 10px; color: var(--text3); margin-top: 3px; }

    /* ── ANIMATIONS ── */
    @keyframes fadeUp { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes spin { to { transform: rotate(360deg); } }
    @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.4} }
    .pulsing { animation: pulse 1.5s infinite; }

    /* ── REVIEW ITEM ── */
    .review-item { background: rgba(255,255,255,0.03); border: 1px solid var(--border); border-radius: 12px; padding: 14px; margin-bottom: 10px; }

    /* ── TOAST ── */
    #toast { position: fixed; bottom: calc(90px + var(--safe-bottom)); left: 50%; transform: translateX(-50%) translateY(20px); background: rgba(16,185,129,0.15); border: 1px solid rgba(16,185,129,0.3); color: var(--green2); padding: 10px 20px; border-radius: 30px; font-size: 13px; font-weight: 700; opacity: 0; transition: all .3s; pointer-events: none; white-space: nowrap; z-index: 200; }
    #toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    /* ── PRICING ── */
    .price-card { padding: 18px; border-radius: 14px; border: 1px solid var(--border); background: rgba(255,255,255,0.02); margin-bottom: 12px; }
    .price-card.featured { border-color: rgba(14,165,233,0.35); background: rgba(14,165,233,0.05); }
    .price-amount { font-size: 28px; font-weight: 800; color: var(--blue2); }
    .price-period { font-size: 13px; color: var(--text3); }
  </style>
</head>
<body>
<div id="app">

  <!-- TOP BAR -->
  <div class="topbar" id="topbar">
    <div class="logo">⭐</div>
    <div class="topbar-title">
      <h1 id="page-title">ReviewPro</h1>
      <p id="page-sub">نظام إدارة تقييمات Google Maps</p>
    </div>
    <button class="btn btn-ghost btn-sm" id="top-action" style="display:none"></button>
  </div>

  <!-- INSTALL BANNER -->
  <div id="install-banner">
    <span style="font-size:22px">📲</span>
    <div style="flex:1">
      <div style="font-size:13px;font-weight:700;color:var(--blue2)">ثبّت التطبيق</div>
      <div style="font-size:11px;color:var(--text3)">أضفه لشاشتك الرئيسية</div>
    </div>
    <button class="btn btn-primary btn-sm" id="install-btn">تثبيت</button>
    <button class="btn btn-ghost btn-sm" id="dismiss-banner" style="padding:7px 10px">✕</button>
  </div>

  <!-- PAGES -->
  <div class="page" id="page-content"></div>

  <!-- BOTTOM NAV -->
  <nav class="bottom-nav">
    <button class="nav-btn active" data-page="home">
      <span class="nav-icon">🏥</span>العيادات
    </button>
    <button class="nav-btn" data-page="workspace">
      <span class="nav-icon">⚡</span>الأدوات
    </button>
    <button class="nav-btn" data-page="pricing">
      <span class="nav-icon">💰</span>الأسعار
    </button>
    <button class="nav-btn" data-page="settings">
      <span class="nav-icon">⚙️</span>الإعدادات
    </button>
  </nav>

  <div id="toast"></div>
</div>

<script>
// ══════════════════════════════════════════════
// STATE
// ══════════════════════════════════════════════
const state = {
  page: 'home',
  step: 'search',
  clinics: JSON.parse(localStorage.getItem('rp_clinics') || '[]'),
  activeClinic: null,
  loading: false,
  // workspace
  clinicName: '', clinicType: 'عيادة عامة', clinicCity: '',
  searchQuery: '', searchResult: '',
  reviews: [{ id: 1, text: '', rating: 1, response: '' }],
  analysis: '', strategy: '', report: '',
};

const CLINIC_TYPES = ['عيادة عامة','عيادة أسنان','عيادة جلدية','عيادة نساء وولادة','عيادة أطفال','مركز طبي'];
const STEPS = [
  { id:'search', icon:'🔍', label:'البحث' },
  { id:'analyze', icon:'📊', label:'التحليل' },
  { id:'respond', icon:'💬', label:'الردود' },
  { id:'strategy', icon:'🎯', label:'الاستراتيجية' },
  { id:'report', icon:'📋', label:'التقرير' },
];

// ══════════════════════════════════════════════
// CLAUDE API
// ══════════════════════════════════════════════
async function callClaude(system, user) {
  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
'x-api-key': 'sk-ant-api03-...',
'anthropic-version': '2023-06-01',
    body: JSON.stringify({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 1000,
      system,
      messages: [{ role: 'user', content: user }]
    })
  });
  const data = await res.json();
  return data.content?.find(b => b.type === 'text')?.text || 'حدث خطأ';
}

// ══════════════════════════════════════════════
// UTILS
// ══════════════════════════════════════════════
function saveClinics() { localStorage.setItem('rp_clinics', JSON.stringify(state.clinics)); }
function ratingColor(r) { return r >= 4 ? '#34d399' : r === 3 ? '#fbbf24' : '#f87171'; }
function ratingLabel(r) { return r >= 4 ? 'إيجابي' : r === 3 ? 'محايد' : 'سلبي'; }
function avgRating() {
  const filled = state.reviews.filter(r => r.text);
  return filled.length ? (filled.reduce((s,r)=>s+r.rating,0)/filled.length).toFixed(1) : '0';
}
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}
function copyText(text) {
  navigator.clipboard.writeText(text).then(() => showToast('✓ تم النسخ!'));
}
function setLoading(val) { state.loading = val; render(); }

// ══════════════════════════════════════════════
// ACTIONS
// ══════════════════════════════════════════════
async function doSearch() {
  if (!state.searchQuery.trim() || state.loading) return;
  setLoading(true);
  state.searchResult = await callClaude(
    'أنت مساعد متخصص في تحليل سوق العيادات الطبية. أجب بالعربية بشكل منظم ومختصر.',
    `حلل وضع هذه العيادة من حيث تقييمات Google Maps:\nالعيادة: ${state.searchQuery} - ${state.clinicType} في ${state.clinicCity||'المملكة'}\n\n1. 🏥 نبذة عن مكانتها في السوق\n2. ⭐ تقدير وضع تقييماتها الحالي\n3. 🔍 أبرز نقاط الضعف الشائعة\n4. 💡 أهم 3 فرص للتحسين\n5. 🎯 مدى احتياجها للخدمة (عالي/متوسط/منخفض)`
  );
  state.clinicName = state.searchQuery;
  setLoading(false);
}

async function doAnalyze() {
  const filled = state.reviews.filter(r => r.text.trim());
  if (!filled.length || state.loading) return;
  setLoading(true);
  const txt = filled.map((r,i) => `تقييم ${i+1} (${r.rating}★): "${r.text}"`).join('\n');
  state.analysis = await callClaude(
    'أنت محلل متخصص في تقييمات العيادات. أجب بالعربية.',
    `حلل هذه التقييمات لـ ${state.clinicName||'العيادة'} (متوسط: ${avgRating()}/5):\n${txt}\n\n1. 📊 ملخص عام\n2. ✅ نقاط القوة\n3. ⚠️ نقاط الضعف\n4. 😤 أكثر ما يزعج المرضى\n5. 🚨 تقييمات تحتاج رداً عاجلاً\n6. 📈 توقع التقييم بعد 3 أشهر`
  );
  setLoading(false);
}

async function doRespond(id) {
  if (state.loading) return;
  const rev = state.reviews.find(r => r.id === id);
  if (!rev?.text.trim()) return;
  setLoading(true);
  rev.response = await callClaude(
    'أنت متخصص في إدارة سمعة العيادات. اكتب رداً احترافياً دافئاً بالعربية. 3-4 جمل فقط. أنهِ باسم العيادة.',
    `اكتب رداً على: ${state.clinicName||'عيادتنا'} (${state.clinicType})\nالتقييم: ${rev.rating}/5 (${ratingLabel(rev.rating)})\n"${rev.text}"`
  );
  setLoading(false);
}

async function doRespondAll() {
  const pending = state.reviews.filter(r => r.text.trim() && !r.response);
  for (const r of pending) { await doRespond(r.id); }
}

async function doStrategy() {
  if (state.loading) return;
  setLoading(true);
  state.strategy = await callClaude(
    'أنت استراتيجي متخصص في تحسين تقييمات Google Maps للعيادات. أجب بالعربية.',
    `ضع خطة تحسين لـ ${state.clinicName||'العيادة'} (${state.clinicType}) في ${state.clinicCity||'المملكة'}:\nالتقييم الحالي: ${avgRating()}/5\n\n1. 🎯 الهدف خلال 90 يوم\n2. 📅 خطة الشهر الأول أسبوعياً\n3. 📅 خطة الشهر الثاني\n4. 📅 خطة الشهر الثالث\n5. 📱 رسالة WhatsApp جاهزة للمرضى\n6. 🗣️ نص طلب التقييم الشفهي\n7. ⚡ 5 إجراءات فورية اليوم`
  );
  setLoading(false);
}

async function doReport() {
  if (state.loading) return;
  setLoading(true);
  const filled = state.reviews.filter(r=>r.text);
  state.report = await callClaude(
    'أنت محترف في إعداد التقارير الطبية. اكتب تقارير احترافية بالعربية.',
    `أعد تقريراً شهرياً لـ ${state.clinicName||'العيادة'} (${state.clinicType}):\n- متوسط التقييم: ${avgRating()}/5\n- إجمالي التقييمات: ${filled.length}\n- إيجابية: ${filled.filter(r=>r.rating>=4).length}\n- سلبية: ${filled.filter(r=>r.rating<=2).length}\n- ردود منجزة: ${filled.filter(r=>r.response).length}/${filled.length}\n\n📋 ملخص تنفيذي\n📊 أبرز الأرقام\n✅ إنجازات الشهر\n⚠️ التحديات\n💡 توصيات الشهر القادم\n⭐ تقييم عام من 10`
  );
  // Save clinic
  const clinic = { id: Date.now(), name: state.clinicName, type: state.clinicType, city: state.clinicCity, avgRating: parseFloat(avgRating()), reviewCount: filled.length, date: new Date().toLocaleDateString('ar-SA') };
  state.clinics = [...state.clinics.filter(c=>c.name!==clinic.name), clinic];
  saveClinics();
  setLoading(false);
  showToast('✓ تم حفظ التقرير!');
}

// ══════════════════════════════════════════════
// RENDER
// ══════════════════════════════════════════════
function render() {
  const content = document.getElementById('page-content');
  const title = document.getElementById('page-title');
  const sub = document.getElementById('page-sub');
  const topBtn = document.getElementById('top-action');

  document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.dataset.page === state.page));

  if (state.page === 'home') {
    title.textContent = 'ReviewPro';
    sub.textContent = `${state.clinics.length} عيادة مسجلة`;
    topBtn.style.display = 'block'; topBtn.textContent = '+ جديد';
    topBtn.onclick = () => { state.page = 'workspace'; state.step = 'search'; state.searchResult=''; state.analysis=''; state.strategy=''; state.report=''; state.reviews=[{id:1,text:'',rating:1,response:''}]; state.clinicName=''; state.searchQuery=''; render(); };
    content.innerHTML = renderHome();
  } else if (state.page === 'workspace') {
    title.textContent = state.clinicName || 'عيادة جديدة';
    sub.textContent = state.clinicType;
    topBtn.style.display = 'none';
    content.innerHTML = renderWorkspace();
    bindWorkspace();
  } else if (state.page === 'pricing') {
    title.textContent = 'الأسعار'; sub.textContent = 'باقات الخدمة'; topBtn.style.display='none';
    content.innerHTML = renderPricing();
  } else if (state.page === 'settings') {
    title.textContent = 'الإعدادات'; sub.textContent = 'ReviewPro'; topBtn.style.display='none';
    content.innerHTML = renderSettings();
    bindSettings();
  }
}

// ── HOME ──────────────────────────────────────
function renderHome() {
  const totalReviews = state.clinics.reduce((s,c)=>s+c.reviewCount,0);
  const avgAll = state.clinics.length ? (state.clinics.reduce((s,c)=>s+c.avgRating,0)/state.clinics.length).toFixed(1) : '—';
  return `
  <div style="padding:16px">
    <div class="stat-grid" style="margin-bottom:16px">
      <div class="stat-box"><div class="stat-num" style="color:var(--blue2)">${state.clinics.length}</div><div class="stat-lbl">العيادات</div></div>
      <div class="stat-box"><div class="stat-num" style="color:var(--yellow)">${avgAll}${state.clinics.length?'★':''}</div><div class="stat-lbl">متوسط التقييم</div></div>
      <div class="stat-box"><div class="stat-num" style="color:var(--green2)">${totalReviews}</div><div class="stat-lbl">تقييمات</div></div>
    </div>
    ${state.clinics.length === 0 ? `
      <div class="empty">
        <div class="icon">🏥</div>
        <h3>لا توجد عيادات بعد</h3>
        <p>اضغط + جديد لإضافة عيادتك الأولى</p>
      </div>
    ` : state.clinics.map(c => `
      <div class="clinic-row" onclick="openClinic(${c.id})">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div style="font-weight:800;font-size:15px">${c.name}</div>
            <div style="font-size:12px;color:var(--text3);margin-top:3px">${c.type}${c.city?' • '+c.city:''}</div>
          </div>
          <div style="text-align:left">
            <div style="font-size:20px;font-weight:800;color:${ratingColor(c.avgRating)}">${c.avgRating}★</div>
            <div class="tag tag-blue" style="font-size:10px;margin-top:4px">${c.reviewCount} تقييم</div>
          </div>
        </div>
        <div style="font-size:11px;color:var(--text3);margin-top:8px">📅 ${c.date}</div>
      </div>
    `).join('')}
  </div>`;
}

function openClinic(id) {
  const c = state.clinics.find(x=>x.id===id);
  if (!c) return;
  state.clinicName = c.name; state.clinicType = c.type; state.clinicCity = c.city;
  state.page = 'workspace'; state.step = 'analyze';
  state.reviews = [{id:1,text:'',rating:1,response:''}];
  state.analysis=''; state.strategy=''; state.report=''; state.searchResult='';
  render();
}
window.openClinic = openClinic;

// ── WORKSPACE ─────────────────────────────────
function renderWorkspace() {
  return `
  <div>
    <div class="steps">
      ${STEPS.map(s=>`<div class="step-tab ${state.step===s.id?'active':''}" data-step="${s.id}">${s.icon} ${s.label}</div>`).join('')}
    </div>
    <div style="padding:16px" id="step-content">
      ${renderStep()}
    </div>
  </div>`;
}

function renderStep() {
  if (state.step === 'search') return renderSearch();
  if (state.step === 'analyze') return renderAnalyze();
  if (state.step === 'respond') return renderRespond();
  if (state.step === 'strategy') return renderStrategy();
  if (state.step === 'report') return renderReport();
  return '';
}

function renderSearch() { return `
  <h2 style="font-size:17px;font-weight:800;margin-bottom:4px">🔍 البحث وتحليل العيادة</h2>
  <p style="font-size:13px;color:var(--text3);margin-bottom:16px">ابدأ بإدخال اسم العيادة</p>
  <div style="display:flex;flex-direction:column;gap:12px;margin-bottom:14px">
    <div><span class="lbl">اسم العيادة أو الدكتور</span>
      <input class="inp" id="sq" placeholder="مثال: عيادة د. محمد العمري" value="${state.searchQuery}" /></div>
    <div><span class="lbl">المدينة</span>
      <input class="inp" id="city" placeholder="مثال: الرياض" value="${state.clinicCity}" /></div>
    <div><span class="lbl">نوع العيادة</span>
      <select class="inp" id="ctype">${CLINIC_TYPES.map(t=>`<option ${state.clinicType===t?'selected':''}>${t}</option>`).join('')}</select></div>
  </div>
  <button class="btn btn-primary btn-full" id="do-search" ${state.loading?'disabled':''}>
    ${state.loading ? '<span class="spinner"></span> جاري التحليل...' : '🔍 تحليل بالذكاء الاصطناعي'}
  </button>
  ${state.searchResult ? `
    <div class="divider"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
      <span class="lbl" style="margin:0">نتيجة التحليل</span>
      <button class="btn btn-ghost btn-sm" onclick="copyText(\`${state.searchResult.replace(/`/g,"'")}\`)">نسخ</button>
    </div>
    <div class="result result-blue">${state.searchResult}</div>
    <button class="btn btn-primary btn-full" style="margin-top:14px" onclick="goStep('analyze')">التالي: إدخال التقييمات ←</button>
  ` : ''}
`; }

function renderAnalyze() { return `
  <h2 style="font-size:17px;font-weight:800;margin-bottom:4px">📊 تحليل التقييمات</h2>
  <p style="font-size:13px;color:var(--text3);margin-bottom:16px">أدخل التقييمات من Google Maps</p>
  <div id="reviews-list">
    ${state.reviews.map((r,i) => `
      <div class="review-item">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
          <span style="font-size:13px;font-weight:700;color:var(--text3)">تقييم ${i+1}</span>
          <div style="display:flex;align-items:center;gap:8px">
            <span class="tag" style="background:${ratingColor(r.rating)}18;color:${ratingColor(r.rating)};border:1px solid ${ratingColor(r.rating)}30;font-size:10px">${ratingLabel(r.rating)}</span>
            ${state.reviews.length>1 ? `<button class="btn btn-ghost btn-sm" style="padding:4px 8px;color:#f87171" onclick="removeReview(${r.id})">✕</button>` : ''}
          </div>
        </div>
        <div class="star-row" style="margin-bottom:10px">
          ${[1,2,3,4,5].map(s=>`<span class="star" onclick="setRating(${r.id},${s})" style="color:${s<=r.rating?'#f59e0b':'#1e2d40'}">★</span>`).join('')}
        </div>
        <textarea class="inp" rows="3" placeholder="الصق نص التقييم..." onchange="updateReview(${r.id},'text',this.value)" onblur="updateReview(${r.id},'text',this.value)">${r.text}</textarea>
      </div>
    `).join('')}
  </div>
  <div style="display:flex;gap:10px;margin-bottom:14px">
    <button class="btn btn-ghost" style="flex:1" onclick="addReview()">+ إضافة</button>
    <button class="btn btn-primary" style="flex:2" id="do-analyze" ${state.loading?'disabled':''}>
      ${state.loading ? '<span class="spinner"></span> جاري...' : '📊 تحليل الآن'}
    </button>
  </div>
  ${state.analysis ? `
    <div class="divider"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
      <span class="lbl" style="margin:0">نتائج التحليل</span>
      <button class="btn btn-ghost btn-sm" onclick="copyText(\`${state.analysis.replace(/`/g,"'")}\`)">نسخ</button>
    </div>
    <div class="result result-green">${state.analysis}</div>
    <button class="btn btn-primary btn-full" style="margin-top:14px" onclick="goStep('respond')">التالي: توليد الردود ←</button>
  ` : ''}
`; }

function renderRespond() {
  const filled = state.reviews.filter(r=>r.text.trim());
  return `
  <h2 style="font-size:17px;font-weight:800;margin-bottom:4px">💬 توليد الردود</h2>
  <p style="font-size:13px;color:var(--text3);margin-bottom:16px">رد احترافي على كل تقييم</p>
  ${filled.length === 0 ? `<div class="empty"><div class="icon">💬</div><h3>لا توجد تقييمات</h3><p>أدخل التقييمات أولاً</p><button class="btn btn-ghost" style="margin-top:12px" onclick="goStep('analyze')">← العودة</button></div>` : ''}
  ${filled.length > 1 ? `<button class="btn btn-primary btn-full" style="margin-bottom:14px" id="do-respond-all" ${state.loading?'disabled':''}>${state.loading?'<span class="spinner"></span> جاري...':'⚡ رد على الكل دفعة واحدة'}</button>` : ''}
  ${filled.map(r => `
    <div class="review-item">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <div style="display:flex;gap:3px">${[1,2,3,4,5].map(s=>`<span style="color:${s<=r.rating?'#f59e0b':'#1e2d40'};font-size:16px">★</span>`).join('')}</div>
        <span class="tag" style="background:${ratingColor(r.rating)}18;color:${ratingColor(r.rating)};border:1px solid ${ratingColor(r.rating)}30;font-size:10px">${ratingLabel(r.rating)}</span>
      </div>
      <div style="background:rgba(255,255,255,0.03);border-radius:8px;padding:10px;font-size:13px;color:var(--text2);margin-bottom:10px;line-height:1.7">"${r.text}"</div>
      ${r.response ? `
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
          <span class="tag tag-green" style="font-size:10px">✓ جاهز</span>
          <button class="btn btn-ghost btn-sm" onclick="copyText(\`${r.response.replace(/`/g,"'")}\`)">نسخ</button>
        </div>
        <div class="result result-green" style="font-size:13px">${r.response}</div>
      ` : `<button class="btn btn-primary btn-full do-respond" data-id="${r.id}" ${state.loading?'disabled':''}>${state.loading?'<span class="spinner"></span>':'💬 ولّد الرد'}</button>`}
    </div>
  `).join('')}
  ${filled.some(r=>r.response) ? `<button class="btn btn-primary btn-full" style="margin-top:8px" onclick="goStep('strategy')">التالي: الاستراتيجية ←</button>` : ''}
`; }

function renderStrategy() { return `
  <h2 style="font-size:17px;font-weight:800;margin-bottom:4px">🎯 استراتيجية التحسين</h2>
  <p style="font-size:13px;color:var(--text3);margin-bottom:16px">خطة 90 يوم لتحسين التقييمات</p>
  <div class="stat-grid" style="margin-bottom:14px">
    <div class="stat-box"><div class="stat-num" style="color:var(--yellow)">${avgRating()}★</div><div class="stat-lbl">المتوسط</div></div>
    <div class="stat-box"><div class="stat-num" style="color:var(--green2)">${state.reviews.filter(r=>r.rating>=4&&r.text).length}</div><div class="stat-lbl">إيجابية</div></div>
    <div class="stat-box"><div class="stat-num" style="color:#f87171">${state.reviews.filter(r=>r.rating<=2&&r.text).length}</div><div class="stat-lbl">سلبية</div></div>
  </div>
  <button class="btn btn-primary btn-full" id="do-strategy" ${state.loading?'disabled':''}>
    ${state.loading ? '<span class="spinner"></span> جاري...' : '🎯 ولّد خطة التحسين'}
  </button>
  ${state.strategy ? `
    <div class="divider"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
      <span class="lbl" style="margin:0">خطة التحسين</span>
      <button class="btn btn-ghost btn-sm" onclick="copyText(\`${state.strategy.replace(/`/g,"'")}\`)">نسخ</button>
    </div>
    <div class="result result-blue">${state.strategy}</div>
    <button class="btn btn-primary btn-full" style="margin-top:14px" onclick="goStep('report')">التالي: التقرير ←</button>
  ` : ''}
`; }

function renderReport() { return `
  <h2 style="font-size:17px;font-weight:800;margin-bottom:4px">📋 التقرير الشهري</h2>
  <p style="font-size:13px;color:var(--text3);margin-bottom:16px">تقرير احترافي جاهز للعميل</p>
  <div class="card-blue" style="padding:14px;margin-bottom:14px;display:grid;grid-template-columns:1fr 1fr;gap:10px">
    <div><div class="lbl">العيادة</div><div style="font-size:14px;font-weight:700;color:var(--blue2)">${state.clinicName||'غير محدد'}</div></div>
    <div><div class="lbl">الشهر</div><div style="font-size:14px;font-weight:700;color:var(--blue2)">${new Date().toLocaleDateString('ar-SA',{month:'long',year:'numeric'})}</div></div>
  </div>
  <button class="btn btn-primary btn-full" id="do-report" ${state.loading?'disabled':''}>
    ${state.loading ? '<span class="spinner"></span> جاري...' : '📋 ولّد التقرير الكامل'}
  </button>
  ${state.report ? `
    <div class="divider"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
      <span class="lbl" style="margin:0">التقرير الشهري</span>
      <button class="btn btn-ghost btn-sm" onclick="copyText(\`${state.report.replace(/`/g,"'")}\`)">نسخ</button>
    </div>
    <div class="result result-green">${state.report}</div>
    <div class="card-blue" style="padding:16px;margin-top:16px;text-align:center">
      <div style="font-size:24px;margin-bottom:8px">✅</div>
      <div style="font-size:14px;font-weight:800;color:var(--blue2);margin-bottom:4px">تم الحفظ!</div>
      <button class="btn btn-primary" style="margin-top:10px" onclick="goPage('home')">العودة للرئيسية</button>
    </div>
  ` : ''}
`; }

// ── PRICING ───────────────────────────────────
function renderPricing() { return `
  <div style="padding:16px">
    <h2 style="font-size:18px;font-weight:800;margin-bottom:6px">💰 باقات الخدمة</h2>
    <p style="font-size:13px;color:var(--text3);margin-bottom:20px">قدمها للعيادات كخدمة شهرية</p>
    <div class="price-card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <span style="font-size:15px;font-weight:800">أساسية</span>
        <span class="tag tag-blue">مناسب للبداية</span>
      </div>
      <div><span class="price-amount">500</span><span class="price-period"> ريال / شهر</span></div>
      <div class="divider"></div>
      <div style="display:flex;flex-direction:column;gap:8px;font-size:13px;color:var(--text2)">
        <div>✅ تقرير شهري احترافي</div>
        <div>✅ ردود على جميع التقييمات</div>
        <div>✅ تحليل التقييمات</div>
        <div style="color:var(--text3)">✗ استراتيجية التحسين</div>
      </div>
    </div>
    <div class="price-card featured">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <span style="font-size:15px;font-weight:800">احترافية</span>
        <span class="tag tag-green">الأكثر طلباً</span>
      </div>
      <div><span class="price-amount">900</span><span class="price-period"> ريال / شهر</span></div>
      <div class="divider"></div>
      <div style="display:flex;flex-direction:column;gap:8px;font-size:13px;color:var(--text2)">
        <div>✅ كل ما في الأساسية</div>
        <div>✅ استراتيجية تحسين 90 يوم</div>
        <div>✅ رسائل WhatsApp جاهزة</div>
        <div>✅ متابعة أسبوعية</div>
      </div>
    </div>
    <div class="price-card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <span style="font-size:15px;font-weight:800">متكاملة</span>
        <span class="tag tag-yellow">للمراكز الكبيرة</span>
      </div>
      <div><span class="price-amount">1,500</span><span class="price-period"> ريال / شهر</span></div>
      <div class="divider"></div>
      <div style="display:flex;flex-direction:column;gap:8px;font-size:13px;color:var(--text2)">
        <div>✅ كل ما في الاحترافية</div>
        <div>✅ إدارة كاملة للردود</div>
        <div>✅ تقرير تفصيلي مع رسوم بيانية</div>
        <div>✅ أولوية الرد خلال ساعة</div>
      </div>
    </div>
    <div class="card" style="padding:16px;margin-top:4px">
      <div style="font-size:13px;font-weight:800;color:var(--text2);margin-bottom:10px">📈 حسابات الربح</div>
      <div style="display:flex;flex-direction:column;gap:8px;font-size:13px;color:var(--text3)">
        <div>5 عيادات أساسية = <span style="color:var(--green2);font-weight:700">2,500 ريال/شهر</span></div>
        <div>10 عيادات مختلطة = <span style="color:var(--green2);font-weight:700">~8,000 ريال/شهر</span></div>
        <div>تكاليف الأدوات = <span style="color:#f87171;font-weight:700">~430 ريال/شهر</span></div>
      </div>
    </div>
  </div>
`; }

// ── SETTINGS ──────────────────────────────────
function renderSettings() { return `
  <div style="padding:16px">
    <h2 style="font-size:18px;font-weight:800;margin-bottom:20px">⚙️ الإعدادات</h2>
    <div class="card" style="padding:16px;margin-bottom:12px">
      <div style="font-size:13px;font-weight:700;color:var(--text2);margin-bottom:12px">البيانات</div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--border)">
        <span style="font-size:14px">العيادات المحفوظة</span>
        <span class="tag tag-blue">${state.clinics.length}</span>
      </div>
      <button class="btn btn-ghost btn-full" style="margin-top:12px;color:#f87171;border-color:rgba(239,68,68,0.2)" id="clear-data">🗑️ مسح جميع البيانات</button>
    </div>
    <div class="card" style="padding:16px;margin-bottom:12px">
      <div style="font-size:13px;font-weight:700;color:var(--text2);margin-bottom:12px">التطبيق</div>
      <div style="font-size:13px;color:var(--text3);display:flex;flex-direction:column;gap:8px">
        <div style="display:flex;justify-content:space-between"><span>الإصدار</span><span>1.0.0</span></div>
        <div style="display:flex;justify-content:space-between"><span>النوع</span><span>PWA</span></div>
        <div style="display:flex;justify-content:space-between"><span>الذكاء الاصطناعي</span><span>Claude Sonnet 4</span></div>
      </div>
    </div>
    <div class="card-green" style="padding:14px">
      <div style="font-size:13px;font-weight:700;color:var(--green2);margin-bottom:6px">📲 تثبيت التطبيق</div>
      <div style="font-size:12px;color:var(--text3);margin-bottom:10px">أضفه لشاشتك الرئيسية للوصول السريع بدون متصفح</div>
      <div style="font-size:12px;color:var(--text2)">
        <div style="margin-bottom:4px">iOS: شارك ← إضافة للشاشة الرئيسية</div>
        <div>Android: القائمة ← تثبيت التطبيق</div>
      </div>
    </div>
  </div>
`; }

// ══════════════════════════════════════════════
// BIND EVENTS
// ══════════════════════════════════════════════
function bindWorkspace() {
  document.querySelectorAll('.step-tab').forEach(t =>
    t.addEventListener('click', () => { state.step = t.dataset.step; render(); })
  );
  // Search
  const sq = document.getElementById('sq');
  if (sq) { sq.addEventListener('input', e => state.searchQuery = e.target.value); sq.addEventListener('keydown', e => e.key==='Enter' && doSearch().then(render)); }
  const city = document.getElementById('city');
  if (city) city.addEventListener('input', e => state.clinicCity = e.target.value);
  const ctype = document.getElementById('ctype');
  if (ctype) ctype.addEventListener('change', e => state.clinicType = e.target.value);
  const ds = document.getElementById('do-search');
  if (ds) ds.addEventListener('click', () => doSearch().then(render));
  // Analyze
  const da = document.getElementById('do-analyze');
  if (da) da.addEventListener('click', () => doAnalyze().then(render));
  // Respond
  const dra = document.getElementById('do-respond-all');
  if (dra) dra.addEventListener('click', () => doRespondAll().then(render));
  document.querySelectorAll('.do-respond').forEach(b =>
    b.addEventListener('click', () => doRespond(parseInt(b.dataset.id)).then(render))
  );
  // Strategy
  const dst = document.getElementById('do-strategy');
  if (dst) dst.addEventListener('click', () => doStrategy().then(render));
  // Report
  const dr = document.getElementById('do-report');
  if (dr) dr.addEventListener('click', () => doReport().then(render));
}

function bindSettings() {
  const cd = document.getElementById('clear-data');
  if (cd) cd.addEventListener('click', () => {
    if (confirm('هل تريد مسح جميع البيانات؟')) {
      state.clinics = []; saveClinics(); showToast('تم المسح'); render();
    }
  });
}

// ══════════════════════════════════════════════
// GLOBAL HELPERS (called from inline onclick)
// ══════════════════════════════════════════════
window.goStep = (s) => { state.step = s; render(); };
window.goPage = (p) => { state.page = p; render(); };
window.copyText = copyText;

window.addReview = () => {
  state.reviews.push({ id: Date.now(), text: '', rating: 1, response: '' });
  render();
};
window.removeReview = (id) => {
  state.reviews = state.reviews.filter(r => r.id !== id);
  render();
};
window.setRating = (id, val) => {
  state.reviews = state.reviews.map(r => r.id === id ? { ...r, rating: val } : r);
  render();
};
window.updateReview = (id, field, val) => {
  state.reviews = state.reviews.map(r => r.id === id ? { ...r, [field]: val } : r);
};

// ══════════════════════════════════════════════
// NAV
// ══════════════════════════════════════════════
document.querySelectorAll('.nav-btn').forEach(b =>
  b.addEventListener('click', () => { state.page = b.dataset.page; render(); })
);

// ══════════════════════════════════════════════
// PWA INSTALL
// ══════════════════════════════════════════════
let deferredPrompt = null;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  if (!localStorage.getItem('rp_install_dismissed')) {
    document.getElementById('install-banner').classList.add('show');
  }
});
document.getElementById('install-btn').addEventListener('click', async () => {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    if (outcome === 'accepted') showToast('🎉 تم التثبيت!');
    deferredPrompt = null;
  }
  document.getElementById('install-banner').classList.remove('show');
});
document.getElementById('dismiss-banner').addEventListener('click', () => {
  document.getElementById('install-banner').classList.remove('show');
  localStorage.setItem('rp_install_dismissed', '1');
});

// ══════════════════════════════════════════════
// SERVICE WORKER
// ══════════════════════════════════════════════
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js').catch(() => {});
}

// ══════════════════════════════════════════════
// INIT
// ══════════════════════════════════════════════
render();
</script>
</body>
</html>
