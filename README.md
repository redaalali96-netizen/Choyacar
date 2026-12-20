[Uploading index.html…]()
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>Choya Car — إدارة حجوزات وصلاحيات التيم</title>
  <link id="pwa-manifest-link" rel="manifest" />
  <link id="pwa-apple-icon" rel="apple-touch-icon" />
  <script src="https://tailwindcss.com"></script>
  <link rel="preconnect" href="https://googleapis.com" />
  <link rel="preconnect" href="https://gstatic.com" crossorigin />
  <link href="https://googleapis.com" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Cairo', 'Inter', 'sans-serif'],
            en: ['Inter', 'sans-serif']
          }
        }
      }
    };
  </script>

  <style>
    * { -webkit-tap-highlight-color: transparent; }
    body {
      font-family: 'Cairo', 'Inter', sans-serif;
      overscroll-behavior-y: none;
    }
    .app-watermark {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .app-watermark img {
      width: min(76vw, 380px);
      height: min(76vw, 380px);
      object-fit: contain;
      border-radius: 2.25rem;
      opacity: 0.11;
    }
    .card-unpaid-red {
      background-color: rgba(239, 68, 68, 0.14);
      border-color: rgba(239, 68, 68, 0.45);
    }
    .dark .card-unpaid-red {
      background-color: rgba(185, 28, 28, 0.28);
      border-color: rgba(248, 113, 113, 0.42);
    }
    .card-completed-green {
      background-color: rgba(34, 197, 94, 0.14);
      border-color: rgba(34, 197, 94, 0.45);
    }
    .dark .card-completed-green {
      background-color: rgba(21, 128, 61, 0.28);
      border-color: rgba(74, 222, 128, 0.42);
    }
    ::-webkit-scrollbar { width: 5px; height: 5px; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.45); border-radius: 9999px; }
  </style>
</head>

<body class="bg-gradient-to-br from-slate-50 via-amber-50/35 to-teal-50/50 dark:from-slate-950 dark:via-slate-900 dark:to-slate-950 text-slate-800 dark:text-slate-100 min-h-screen transition-colors duration-200 relative">

  <div class="app-watermark" aria-hidden="true">
    <img id="watermark-logo" alt="" />
  </div>

  <!-- ==================== 1. شاشة تسجيل الدخول ==================== -->
  <section id="login-screen" class="relative z-10 min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl bg-white/95 dark:bg-slate-900/95 backdrop-blur-xl shadow-2xl border border-slate-200/80 dark:border-slate-800 p-6 sm:p-7 space-y-5">
      <div class="flex flex-col items-center text-center space-y-2.5">
        <div class="w-28 h-28 rounded-3xl bg-slate-950 p-1 shadow-xl border-2 border-amber-500/75 overflow-hidden">
          <img id="login-logo" alt="Choya Car" class="w-full h-full object-cover rounded-2xl" />
        </div>
        <div>
          <h1 class="text-2xl font-black tracking-tight bg-gradient-to-r from-teal-700 via-amber-600 to-rose-600 dark:from-teal-400 dark:via-amber-400 dark:to-rose-400 bg-clip-text text-transparent">
            Choya Car
          </h1>
          <p class="text-xs font-bold text-slate-500 dark:text-slate-400 mt-0.5">
            چويا لتزيين السيارات — إدارة حجوزات وصلاحيات التيم
          </p>
        </div>
      </div>

      <form id="login-form" onsubmit="App.auth.login(event)" class="space-y-3.5">
        <div>
          <label class="block text-xs font-extrabold text-slate-700 dark:text-slate-300 mb-1">اليوزر نيم (إنجليزي) أو الجيميل (Gmail)</label>
          <input type="text" id="login-email" required autocomplete="username" placeholder="admin@choya.com"
            class="w-full px-4 py-3 rounded-2xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold font-en focus:outline-none focus:ring-2 focus:ring-teal-500" />
        </div>

        <div>
          <div class="flex items-center justify-between mb-1">
            <label class="block text-xs font-extrabold text-slate-700 dark:text-slate-300">كلمة المرور</label>
            <button type="button" onclick="App.auth.openForgotModal()" class="text-[11px] font-black text-teal-600 dark:text-teal-400 hover:underline">
              نسيت كلمة المرور؟ (عبر الجيميل)
            </button>
          </div>
          <input type="password" id="login-password" required autocomplete="current-password" placeholder="••••••••"
            class="w-full px-4 py-3 rounded-2xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold font-en focus:outline-none focus:ring-2 focus:ring-teal-500" />
        </div>

        <p id="login-error" class="hidden text-xs font-bold text-rose-600 dark:text-rose-400 bg-rose-50 dark:bg-rose-950/60 border border-rose-200 dark:border-rose-800 rounded-xl px-3 py-2">
          اليوزر أو الجيميل أو كلمة المرور غير صحيحة.
        </p>

        <button type="submit"
          class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-teal-600 to-emerald-600 hover:from-teal-700 hover:to-emerald-700 text-white font-black text-sm shadow-lg shadow-teal-600/25 active:scale-[0.99] transition">
          تسجيل الدخول
        </button>
      </form>
    </div>
  </section>

  <!-- ==================== 2. هيكل التطبيق الرئيسي ==================== -->
  <div id="main-app" class="relative z-10 hidden min-h-screen flex flex-col pb-24">
    <header class="sticky top-0 z-30 bg-white/92 dark:bg-slate-900/92 backdrop-blur-xl border-b border-slate-200/80 dark:border-slate-800 px-3.5 py-2.5">
      <div class="max-w-3xl mx-auto flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-11 h-11 rounded-2xl bg-slate-950 p-0.5 border border-amber-500/75 shrink-0 overflow-hidden">
            <img id="header-avatar" alt="Choya Car" class="w-full h-full object-cover rounded-xl" />
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <span class="text-base font-black tracking-tight truncate">Choya Car</span>
              <span id="role-badge" class="px-2 py-0.5 rounded-full text-[10px] font-black bg-amber-100 text-amber-800 dark:bg-amber-950 dark:text-amber-300">
                المدير العام
              </span>
            </div>
            <p id="header-user-info" class="text-[11px] font-bold text-slate-500 dark:text-slate-400 truncate"></p>
          </div>
        </div>

        <div class="flex items-center gap-2 shrink-0 relative">
          <div class="relative">
            <button type="button" onclick="App.reports.toggleMenu(event)" title="التقارير الشهرية"
              class="w-11 h-11 rounded-2xl bg-amber-50 hover:bg-amber-100 dark:bg-amber-950/60 dark:hover:bg-amber-900/60 border border-amber-200 dark:border-amber-800 flex items-center justify-center text-amber-700 dark:text-amber-300 active:scale-95 transition">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18M8 14h.01M12 14h.01M16 14h.01M8 18h.01M12 18h.01"/>
              </svg>
            </button>
            <div id="reports-dropdown" class="hidden absolute left-0 mt-2 w-60 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 shadow-2xl p-1.5 z-50 space-y-1">
              <div class="px-3 py-1.5 text-[10px] font-black text-slate-400 border-b border-slate-100 dark:border-slate-800">
                التقارير الشهرية والفترة
              </div>
              <button type="button" id="menu-rep-accounts" onclick="App.reports.open('accounts')"
                class="w-full text-right px-3 py-2.5 rounded-xl hover:bg-teal-50 dark:hover:bg-slate-800 text-xs font-black flex items-center gap-2 transition">
                <span class="w-2 h-2 rounded-full bg-teal-500"></span>
                <span>تقرير الحسابات</span>
              </button>
              <button type="button" onclick="App.reports.open('cars')"
                class="w-full text-right px-3 py-2.5 rounded-xl hover:bg-emerald-50 dark:hover:bg-slate-800 text-xs font-black flex items-center gap-2 transition">
                <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                <span>السيارات المنجزة خلال الفترة</span>
              </button>
            </div>
          </div>

          <button type="button" onclick="App.settings.open()" title="الضبط"
            class="w-11 h-11 rounded-2xl bg-slate-100 hover:bg-teal-50 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 flex items-center justify-center text-slate-700 dark:text-slate-200 active:scale-95 transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
  <script>
    const App = (() => {
      const BRAND_LOGO = "data:image/svg+xml;utf8," + encodeURIComponent(`<svg xmlns="http://w3.org" viewBox="0 0 200 200"><rect width="200" height="200" rx="40" fill="#0f172a"/><circle cx="100" cy="100" r="78" fill="none" stroke="#f59e0b" stroke-width="5"/><text x="100" y="96" text-anchor="middle" fill="#f59e0b" font-family="sans-serif" font-weight="900" font-size="34">CHOYA</text><text x="100" y="130" text-anchor="middle" fill="#14b8a6" font-family="sans-serif" font-weight="800" font-size="18">CAR DECOR</text></svg>`);

      const STORAGE_KEYS = {
        BOOKINGS: 'choya_bookings_v2',
        EXPENSES: 'choya_expenses_v2',
        ACCOUNTS: 'choya_accounts_v2',
        USER: 'choya_current_user_v2',
        SETTINGS: 'choya_settings_v2'
      };

      const DEFAULT_PERMS = {
        createBooking: true,
        editDetails: true,
        editFinancials: false,
        deleteBooking: false,
        executePickup: true,
        viewAccounts: false,
        manageExpenses: false,
        resetData: false
      };

      const ADMIN_PERMS = {
        createBooking: true,
        editDetails: true,
        editFinancials: true,
        deleteBooking: true,
        executePickup: true,
        viewAccounts: true,
        manageExpenses: true,
        resetData: true
      };

      const Utils = {
        read(key, fallback) {
          try {
            const raw = localStorage.getItem(key);
            return raw ? JSON.parse(raw) : fallback;
          } catch { return fallback; }
        },
        write(key, val) {
          try { localStorage.setItem(key, JSON.stringify(val)); } catch {}
        },
        uid() {
          return Date.now().toString(36) + Math.random().toString(36).substring(2, 7);
        },
        todayISO() {
          const d = new Date();
          return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
        },
        parseNum(v) {
          if (typeof v === 'number') return isNaN(v) ? 0 : v;
          const cleaned = String(v || '').replace(/[^\d.-]/g, '');
          const n = parseFloat(cleaned);
          return isNaN(n) ? 0 : n;
        },
        fmtMoney(n) {
          return Math.round(Utils.parseNum(n)).toLocaleString('en-US');
        },
        remBalance(b) {
          return Math.max(0, Utils.parseNum(b.total) - Utils.parseNum(b.paid));
        },
        esc(str) {
          return String(str || '').replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
        },
        sortByDateTime(list) {
          return [...list].sort((a, b) => {
            const da = `${a.date || '9999-12-31'}T${a.time || '23:59'}`;
            const db = `${b.date || '9999-12-31'}T${b.time || '23:59'}`;
            return da.localeCompare(db);
          });
        }
      };

      function normalizeAccount(acc) {
        if (!acc) return null;
        const isMainAdmin = (acc.email || '').toLowerCase() === 'admin@choya.com' || acc.role === 'admin';
        return {
          ...acc,
          role: isMainAdmin ? 'admin' : 'staff',
          perms: isMainAdmin ? { ...ADMIN_PERMS } : { ...DEFAULT_PERMS, ...(acc.perms || {}) }
        };
      }

      function ensureAdmin(list) {
        const clean = (list || []).map(normalizeAccount).filter(Boolean);
        if (!clean.some(a => (a.email || '').toLowerCase() === 'admin@choya.com')) {
          clean.unshift({
            id: 'admin_default',
            name: 'المدير العام',
            username: 'admin',
            email: 'admin@choya.com',
            password: '123456',
            role: 'admin',
            perms: { ...ADMIN_PERMS }
          });
        }
        return clean;
      }

      const state = {
        bookings: Utils.read(STORAGE_KEYS.BOOKINGS, []),
        expenses: Utils.read(STORAGE_KEYS.EXPENSES, []),
        accounts: ensureAdmin(Utils.read(STORAGE_KEYS.ACCOUNTS, [])),
        user: Utils.read(STORAGE_KEYS.USER, null),
        settings: Utils.read(STORAGE_KEYS.SETTINGS, {
          theme: 'auto',
          soundEnabled: true,
          tone: 'Asiacell',
          adminAvatar: ''
        }),
        homeFilter: 'all',
        currentTab: 'home',
        reportType: 'accounts',
        pendingAction: null,
        modalBookingId: null,
        tempPhoto: ''
      };

      function isAdmin() {
        return state.user && state.user.role === 'admin';
      }

      function can(perm) {
        if (!state.user) return false;
        if (isAdmin()) return true;
        return Boolean(state.user.perms && state.user.perms[perm]);
      }

      function getAvatar() {
        return state.settings.adminAvatar || BRAND_LOGO;
      }

      const audio = {
        play(force = false) {
          if (!force && !state.settings.soundEnabled) return;
          try {
            const ctx = new (window.AudioContext || window.webkitAudioContext)();
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            const tones = {
              'Asiacell': [587.33, 880],
              'Tri-tone': [523.25, 659.25, 783.99],
              'Aurora': [440, 554.37, 659.25],
              'Chime': [783.99, 1046.5],
              'Note': [659.25],
              'Over the Horizon': [392, 523.25, 659.25],
              'Spaceline': [329.63, 659.25],
              'Popcorn': [523.25, 587.33, 659.25],
              'Whistle': [987.77, 1318.5],
              'Crystal': [1046.5, 1567.98]
            };
            const freqs = tones[state.settings.tone] || [587.33, 880];
            osc.type = 'sine';
            let t = ctx.currentTime;
            freqs.forEach(f => {
              osc.frequency.setValueAtTime(f, t);
              t += 0.11;
            });
            gain.gain.setValueAtTime(0.18, ctx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, t + 0.15);
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start();
            osc.stop(t + 0.16);
          } catch {}
        }
      };

      const auth = {
        login(e) {
          e.preventDefault();
          const input = document.getElementById('login-email').value.trim().toLowerCase();
          const pass = document.getElementById('login-password').value;
          const found = state.accounts.find(a =>
            ((a.email || '').toLowerCase() === input || (a.username || '').toLowerCase() === input) &&
            String(a.password) === String(pass)
          );
          const errEl = document.getElementById('login-error');
          if (!found) {
            errEl.classList.remove('hidden');
            return;
          }
          errEl.classList.add('hidden');
          state.user = normalizeAccount(found);
          Utils.write(STORAGE_KEYS.USER, state.user);
          audio.play();
          ui.enterApp();
        },
        logout() {
          state.user = null;
          localStorage.removeItem(STORAGE_KEYS.USER);
          document.getElementById('settings-modal').classList.add('hidden');
          document.getElementById('main-app').classList.add('hidden');
          document.getElementById('login-screen').classList.remove('hidden');
        },
        openForgotModal() {
          document.getElementById('forgot-msg').classList.add('hidden');
          document.getElementById('forgot-reset-box').classList.add('hidden');
          document.getElementById('forgot-modal').classList.remove('hidden');
        },
        closeForgotModal() {
          document.getElementById('forgot-modal').classList.add('hidden');
        },
        async sendReset() {
          const email = document.getElementById('forgot-email').value.trim().toLowerCase();
          const msg = document.getElementById('forgot-msg');
          const acc = state.accounts.find(a => (a.email || '').toLowerCase() === email);
          msg.classList.remove('hidden');
          if (!acc) {
            msg.className = 'text-xs font-bold p-2.5 rounded-xl bg-rose-50 dark:bg-rose-950/60 text-rose-600';
            msg.textContent = 'هذا البريد غير مسجل في النظام.';
            return;
          }
          const sent = await cloud.sendPasswordReset(email);
          msg.className = 'text-xs font-bold p-2.5 rounded-xl bg-teal-50 dark:bg-teal-950/60 text-teal-700 dark:text-teal-300';
          msg.textContent = sent
            ? 'تم إرسال رابط الاسترجاع إلى بريدك Gmail بنجاح.'
            : 'يمكنك تعيين كلمة مرور جديدة مباشرة أدناه:';
          document.getElementById('forgot-reset-box').classList.remove('hidden');
        },
        saveNewPassword() {
          const email = document.getElementById('forgot-email').value.trim().toLowerCase();
          const newPass = document.getElementById('forgot-new-pass').value.trim();
          if (!newPass) return;
          const acc = state.accounts.find(a => (a.email || '').toLowerCase() === email);
          if (acc) {
            acc.password = newPass;
            Utils.write(STORAGE_KEYS.ACCOUNTS, state.accounts);
            cloud.syncRecord('choya_accounts', acc);
            auth.closeForgotModal();
            alert('تم تحديث كلمة المرور بنجاح!');
          }
        }
      };

      const ui = {
        enterApp() {
          document.getElementById('login-screen').classList.add('hidden');
          document.getElementById('main-app').classList.remove('hidden');
          document.getElementById('header-avatar').src = getAvatar();
          document.getElementById('role-badge').textContent = isAdmin() ? 'المدير العام' : 'فريق العمل';
          document.getElementById('header-user-info').textContent = `${state.user.name || state.user.username} • ${cloud.status}`;
          ui.applyPermissions();
          render.all();
          ui.switchTab('home');
        },
        applyPermissions() {
