[choya-car-index (2).html](https://github.com/user-attachments/files/36607580/choya-car-index.2.html)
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
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Inter:wght@500;700;800&display=swap" rel="stylesheet" />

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

    /* العلامة المائية للشعار في الخلفية */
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

    /* تمييز الحجوزات ذات المبلغ المتبقي باللون الأحمر الخفيف */
    .card-unpaid-red {
      background-color: rgba(239, 68, 68, 0.14);
      border-color: rgba(239, 68, 68, 0.45);
    }
    .dark .card-unpaid-red {
      background-color: rgba(185, 28, 28, 0.28);
      border-color: rgba(248, 113, 113, 0.42);
    }

    /* تمييز الحجوزات المكتملة باللون الأخضر الخفيف */
    .card-completed-green {
      background-color: rgba(34, 197, 94, 0.14);
      border-color: rgba(34, 197, 94, 0.45);
    }
    .dark .card-completed-green {
      background-color: rgba(21, 128, 61, 0.28);
      border-color: rgba(74, 222, 128, 0.42);
    }

    /* تحسين شريط التمرير */
    ::-webkit-scrollbar { width: 5px; height: 5px; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.45); border-radius: 9999px; }
  </style>
</head>

<body class="bg-gradient-to-br from-slate-50 via-amber-50/35 to-teal-50/50 dark:from-slate-950 dark:via-slate-900 dark:to-slate-950 text-slate-800 dark:text-slate-100 min-h-screen transition-colors duration-200 relative">

  <!-- العلامة المائية -->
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
          <input type="text" id="login-email" required autocomplete="username" placeholder="username أو name@gmail.com"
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

    <!-- الشريط العلوي -->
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
          <!-- قائمة التقارير الشهرية -->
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

          <!-- زر الضبط -->
          <button type="button" onclick="App.settings.open()" title="الضبط"
            class="w-11 h-11 rounded-2xl bg-slate-100 hover:bg-teal-50 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 flex items-center justify-center text-slate-700 dark:text-slate-200 active:scale-95 transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.604.852.997 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/>
            </svg>
          </button>
        </div>
      </div>
    </header>

    <!-- المحتوى الرئيسي -->
    <main class="flex-1 max-w-3xl w-full mx-auto px-3.5 pt-4 space-y-4">

      <!-- ==================== التبويب 1: الرئيسية ==================== -->
      <section id="view-home" class="tab-view space-y-4">
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
          <button type="button" onclick="App.ui.setHomeFilter('all')" id="card-stat-all"
            class="text-right p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border-2 border-teal-500 shadow-sm active:scale-[0.98] transition">
            <span class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 block">عدد الحجوزات</span>
            <p id="stat-all" class="text-2xl font-black mt-1">0</p>
          </button>

          <button type="button" onclick="App.ui.setHomeFilter('today')" id="card-stat-today"
            class="text-right p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 shadow-sm active:scale-[0.98] transition">
            <span class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 block">حجوزات اليوم</span>
            <p id="stat-today" class="text-2xl font-black text-rose-600 dark:text-rose-400 mt-1">0</p>
          </button>

          <button type="button" onclick="App.ui.setHomeFilter('upcoming')" id="card-stat-upcoming"
            class="text-right p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 shadow-sm active:scale-[0.98] transition">
            <span class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 block">الحجوزات القادمة</span>
            <p id="stat-upcoming" class="text-2xl font-black text-amber-600 dark:text-amber-400 mt-1">0</p>
          </button>

          <button type="button" onclick="App.ui.switchTab('completed')" id="card-stat-completed"
            class="text-right p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 shadow-sm active:scale-[0.98] transition">
            <span class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 block">الحجوزات المكتملة</span>
            <p id="stat-completed" class="text-2xl font-black text-emerald-600 dark:text-emerald-400 mt-1">0</p>
          </button>
        </div>

        <!-- شريط البحث وفلتر التاريخ -->
        <div class="p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-2.5">
          <div class="flex flex-col sm:flex-row gap-2">
            <input type="search" id="home-search" oninput="App.render.home()" placeholder="ابحث بالاسم، التلفون، السيارة، الباقة، أو الملاحظات..."
              class="flex-1 px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />

            <div class="flex items-center gap-2 shrink-0">
              <div class="relative inline-flex items-center gap-1.5 px-3 py-2.5 rounded-xl bg-teal-50 dark:bg-teal-950/60 border border-teal-200 dark:border-teal-800 text-teal-800 dark:text-teal-200 text-xs font-black cursor-pointer">
                <svg class="w-4 h-4 text-teal-600 dark:text-teal-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>
                </svg>
                <span id="home-date-label" class="font-en">التاريخ</span>
                <input type="date" id="home-date-input" onchange="App.ui.onHomeDateChange()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
              </div>

              <button type="button" onclick="App.ui.clearHomeFilters()"
                class="px-2.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-extrabold hover:bg-rose-100 hover:text-rose-600 transition">
                الكل
              </button>

              <button type="button" id="home-new-btn" onclick="App.ui.goToNewBooking()"
                class="px-3.5 py-2.5 rounded-xl bg-gradient-to-r from-teal-600 to-emerald-600 text-white text-xs font-black shadow-md active:scale-95 transition">
                + حجز جديد
              </button>
            </div>
          </div>

          <div class="flex items-center justify-between text-[11px] font-bold text-slate-500 dark:text-slate-400 px-0.5">
            <span>الحجوزات الفعّالة مرتبة حسب التاريخ والوقت</span>
            <span id="home-count-text">0 حجز</span>
          </div>
        </div>

        <div id="home-list" class="space-y-3"></div>
      </section>

      <!-- ==================== التبويب 2: حجز جديد / تعديل شامل ==================== -->
      <section id="view-new-booking" class="tab-view hidden space-y-4">
        <div class="p-4 sm:p-5 rounded-3xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-3">
            <div>
              <h2 id="nb-title" class="text-lg font-black">إضافة حجز سيارة جديد</h2>
              <p class="text-xs font-semibold text-slate-500 dark:text-slate-400">أدخل أو عدّل تفاصيل الزبون والسيارة والموعد والمبالغ</p>
            </div>
            <button type="button" id="nb-cancel-edit" onclick="App.bookings.resetForm()" class="hidden px-3 py-1.5 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-extrabold">
              إلغاء التعديل
            </button>
          </div>

          <form id="booking-form" onsubmit="App.bookings.submit(event)" class="space-y-3.5">
            <input type="hidden" id="nb-edit-id" />

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-extrabold mb-1">اسم الزبون *</label>
                <input type="text" id="nb-customer" required placeholder="مثال: علي حسين"
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>

              <div>
                <label class="block text-xs font-extrabold mb-1">رقم التلفون *</label>
                <input type="tel" id="nb-phone" required placeholder="07700000000"
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-extrabold mb-1">نوع ولون السيارة *</label>
                <input type="text" id="nb-car" required placeholder="مثال: كامري 2024 أبيض"
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>

              <div>
                <label class="block text-xs font-extrabold mb-1">نوع التزيين / الباقة</label>
                <input type="text" id="nb-package" placeholder="مثال: باقة ملكية ورد طبيعي"
                  class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>
            </div>

            <div class="grid grid-cols-12 gap-2.5">
              <div class="col-span-7">
                <label class="block text-xs font-extrabold mb-1">تاريخ الحجز *</label>
                <div class="relative h-11 px-3 rounded-xl bg-teal-50 dark:bg-slate-800 border border-teal-200 dark:border-slate-700 flex items-center gap-2 cursor-pointer">
                  <svg class="w-4 h-4 text-teal-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>
                  </svg>
                  <span id="nb-date-label" class="text-xs sm:text-sm font-black font-en truncate">اختر التاريخ</span>
                  <input type="date" id="nb-date" required onchange="App.ui.syncDateLabels()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
                </div>
              </div>

              <div class="col-span-5">
                <label class="block text-xs font-extrabold mb-1">الوقت *</label>
                <div class="relative h-11 px-2.5 rounded-xl bg-amber-50 dark:bg-slate-800 border border-amber-200 dark:border-slate-700 flex items-center gap-1.5 cursor-pointer">
                  <svg class="w-4 h-4 text-amber-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>
                  </svg>
                  <span id="nb-time-label" class="text-xs font-black font-en truncate">الوقت</span>
                  <input type="time" id="nb-time" required onchange="App.ui.syncDateLabels()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
                </div>
              </div>
            </div>

            <div class="grid grid-cols-3 gap-2">
              <div>
                <label class="block text-xs font-extrabold mb-1">السعر الكلي</label>
                <input type="text" inputmode="decimal" id="nb-total" oninput="App.bookings.updateRemainingPreview()" placeholder="0"
                  class="w-full px-3 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>

              <div>
                <label class="block text-xs font-extrabold mb-1">الواصل (العربون)</label>
                <input type="text" inputmode="decimal" id="nb-paid" oninput="App.bookings.updateRemainingPreview()" placeholder="0"
                  class="w-full px-3 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>

              <div>
                <label class="block text-xs font-extrabold mb-1">المتبقي</label>
                <div id="nb-rem-preview" class="h-[42px] px-3 rounded-xl bg-slate-100/70 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700 flex items-center text-sm font-black font-en text-rose-600 dark:text-rose-400">
                  0
                </div>
              </div>
            </div>

            <!-- تحكم المدير بحالة الحجز عند التعديل -->
            <div id="nb-status-wrapper" class="hidden">
              <label class="block text-xs font-extrabold mb-1 text-amber-700 dark:text-amber-300">حالة الحجز (تحكم المدير العام)</label>
              <select id="nb-status"
                class="w-full px-3.5 py-2.5 rounded-xl bg-amber-50 dark:bg-slate-800 border border-amber-300 dark:border-amber-700 text-xs font-black">
                <option value="booked">محجوز (قيد الانتظار)</option>
                <option value="pickup">منجز (قيد استلام الورد)</option>
                <option value="completed">مكتمل نهائياً</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-extrabold mb-1">ملاحظات إضافية</label>
              <input type="text" id="nb-notes" placeholder="العنوان، نوع الورد، أو أي ملاحظة..."
                class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
            </div>

            <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-dashed border-slate-300 dark:border-slate-600 flex items-center justify-between gap-3">
              <div class="flex items-center gap-3 min-w-0">
                <img id="nb-photo-preview" alt="صورة السيارة" class="w-14 h-14 rounded-xl object-cover bg-slate-200 dark:bg-slate-700 shrink-0" />
                <div class="min-w-0">
                  <p class="text-xs font-extrabold">صورة السيارة</p>
                  <p class="text-[11px] text-slate-500 dark:text-slate-400 truncate">اختياري — يتم ضغطها تلقائياً</p>
                </div>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                <label class="px-3 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-extrabold cursor-pointer transition">
                  <span>اختيار</span>
                  <input type="file" id="nb-photo-input" accept="image/*" onchange="App.bookings.handlePhoto(event)" class="hidden" />
                </label>
                <button type="button" onclick="App.bookings.clearPhoto()" class="px-2.5 py-2 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-bold">
                  مسح
                </button>
              </div>
            </div>

            <button type="submit" id="nb-submit-btn"
              class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-teal-600 to-emerald-600 hover:from-teal-700 hover:to-emerald-700 text-white font-black text-sm shadow-lg active:scale-[0.99] transition">
              حفظ الحجز
            </button>
          </form>
        </div>

        <div class="p-4 rounded-3xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 space-y-3">
          <div class="flex items-center justify-between gap-2">
            <h3 class="text-sm font-black">السيارات المحجوزة</h3>
            <div class="flex items-center gap-1.5">
              <div class="relative inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-teal-50 dark:bg-teal-950/60 border border-teal-200 dark:border-teal-800 text-xs font-black cursor-pointer">
                <svg class="w-3.5 h-3.5 text-teal-600" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>
                </svg>
                <span id="nb-filter-date-label" class="font-en">كل التواريخ</span>
                <input type="date" id="nb-filter-date" onchange="App.render.bookedList()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
              </div>
              <button type="button" onclick="App.ui.clearNbFilter()" class="px-2 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-[11px] font-extrabold">
                الكل
              </button>
            </div>
          </div>
          <div id="nb-booked-list" class="space-y-2"></div>
        </div>
      </section>

      <!-- ==================== التبويب 3: المنجز (سجل دائم لا يختفي) ==================== -->
      <section id="view-executed" class="tab-view hidden space-y-3">
        <div class="p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 flex items-center justify-between">
          <div>
            <h2 class="text-base font-black">سجل الحجوزات المنجزة الدائم</h2>
            <p class="text-xs font-semibold text-slate-500 dark:text-slate-400">تبقى جميع الحجوزات المنجزة ظاهرة هنا بشكل دائم ولا تختفي</p>
          </div>
          <span id="executed-badge" class="px-3 py-1 rounded-xl bg-indigo-600 text-white text-xs font-black">0</span>
        </div>
        <div id="executed-list" class="space-y-2.5"></div>
      </section>

      <!-- ==================== أرشيف المكتملة ==================== -->
      <section id="view-completed" class="tab-view hidden space-y-3">
        <div class="p-3.5 rounded-2xl bg-emerald-50/95 dark:bg-emerald-950/45 border border-emerald-200 dark:border-emerald-800 flex items-center justify-between">
          <div>
            <h2 class="text-base font-black text-emerald-950 dark:text-emerald-100">الحجوزات المكتملة نهائياً</h2>
            <p class="text-xs font-semibold text-emerald-700 dark:text-emerald-300">تم استلام الورد والمبلغ بالكامل</p>
          </div>
          <div class="flex items-center gap-2">
            <span id="completed-badge" class="px-3 py-1 rounded-xl bg-emerald-600 text-white text-xs font-black">0</span>
            <button type="button" onclick="App.ui.switchTab('home')" class="px-3 py-1.5 rounded-xl bg-white dark:bg-slate-900 text-xs font-extrabold border border-emerald-300 dark:border-emerald-700">
              رجوع
            </button>
          </div>
        </div>
        <div id="completed-list" class="space-y-2.5"></div>
      </section>

      <!-- ==================== التبويب 4: استلام ==================== -->
      <section id="view-pickup" class="tab-view hidden space-y-3">
        <div class="p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 flex items-center justify-between">
          <div>
            <h2 class="text-base font-black">استلام الورد</h2>
            <p class="text-xs font-semibold text-slate-500 dark:text-slate-400">الحجوزات ذات اللون الأحمر الخفيف يوجد عليها مبلغ متبقٍ</p>
          </div>
          <span id="pickup-badge" class="px-3 py-1 rounded-xl bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 text-xs font-black">0</span>
        </div>
        <div id="pickup-list" class="space-y-3"></div>
      </section>

      <!-- ==================== التبويب 5: الحسابات ==================== -->
      <section id="view-accounts" class="tab-view hidden space-y-4">
        <div class="grid grid-cols-2 gap-2.5">
          <div class="p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 shadow-sm">
            <span class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 block">الوارد الكلي (المكتملة)</span>
            <p id="acc-revenue" class="text-lg sm:text-xl font-black font-en text-teal-600 dark:text-teal-400 mt-1">0</p>
            <span class="text-[10px] font-bold text-slate-400">نسبة 30%: <strong id="acc-30pct" class="font-en">0</strong></span>
          </div>

          <div class="p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 shadow-sm">
            <span class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 block">مجموع المصاريف</span>
            <p id="acc-expenses-sum" class="text-lg sm:text-xl font-black font-en text-rose-600 dark:text-rose-400 mt-1">0</p>
            <span class="text-[10px] font-bold text-slate-400">إجمالي جدول المصاريف</span>
          </div>

          <div class="p-3.5 rounded-2xl bg-emerald-50/90 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800 shadow-sm">
            <span class="text-[11px] font-extrabold text-emerald-800 dark:text-emerald-300 block">صافي الربح (بعد طرح 30%)</span>
            <p id="acc-net-profit" class="text-lg sm:text-xl font-black font-en text-emerald-700 dark:text-emerald-300 mt-1">0</p>
            <span class="text-[10px] font-bold text-emerald-700/80 dark:text-emerald-400/80">الوارد − 30% من الوارد</span>
          </div>

          <div class="p-3.5 rounded-2xl bg-amber-50/90 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 shadow-sm">
            <span class="text-[11px] font-extrabold text-amber-800 dark:text-amber-300 block">صافي مبلغ المصاريف</span>
            <p id="acc-net-expenses" class="text-lg sm:text-xl font-black font-en text-amber-700 dark:text-amber-300 mt-1" dir="ltr">0</p>
            <span class="text-[10px] font-bold text-amber-700/80 dark:text-amber-400/80">30% من الوارد − مجموع المصاريف</span>
          </div>
        </div>

        <!-- نموذج إضافة/تعديل المصاريف -->
        <div id="expense-form-card" class="p-4 rounded-3xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-3">
          <div class="flex items-center justify-between">
            <h3 id="exp-form-title" class="text-sm font-black">إضافة مصروف جديد</h3>
            <button type="button" id="exp-cancel-edit" onclick="App.expenses.resetForm()" class="hidden px-2.5 py-1 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-bold">
              إلغاء التعديل
            </button>
          </div>
          <form id="expense-form" onsubmit="App.expenses.submit(event)" class="space-y-3">
            <input type="hidden" id="exp-edit-id" />
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <div>
                <label class="block text-xs font-extrabold mb-1">التاريخ *</label>
                <div class="relative h-10 px-3 rounded-xl bg-teal-50 dark:bg-slate-800 border border-teal-200 dark:border-slate-700 flex items-center gap-2 cursor-pointer">
                  <svg class="w-4 h-4 text-teal-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>
                  </svg>
                  <span id="exp-date-label" class="text-xs font-black font-en truncate">اختر التاريخ</span>
                  <input type="date" id="exp-date" required onchange="App.ui.syncDateLabels()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
                </div>
              </div>

              <div>
                <label class="block text-xs font-extrabold mb-1">اسم المادة *</label>
                <input type="text" id="exp-item" required placeholder="مثال: ورد، شرائط، بنزين"
                  class="w-full px-3 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <div>
                <label class="block text-xs font-extrabold mb-1">القائم بالصرف *</label>
                <input type="text" id="exp-spender" required placeholder="اسم الشخص"
                  class="w-full px-3 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>

              <div>
                <label class="block text-xs font-extrabold mb-1">المبلغ *</label>
                <input type="text" inputmode="decimal" id="exp-amount" required placeholder="أدخل المبلغ"
                  class="w-full px-3 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-teal-500" />
              </div>
            </div>

            <button type="submit" id="exp-submit-btn"
              class="w-full py-3 rounded-2xl bg-gradient-to-r from-rose-600 to-amber-600 text-white text-xs font-black shadow-md active:scale-[0.99] transition">
              + إضافة إلى جدول المصاريف
            </button>
          </form>
        </div>

        <!-- جدول المصاريف -->
        <div class="rounded-3xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 shadow-sm overflow-hidden">
          <div class="px-4 py-3 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
            <h3 class="text-sm font-black">جدول المصاريف</h3>
            <span id="exp-count" class="text-xs font-bold text-slate-500">0 سجل</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-right border-collapse text-xs">
              <thead>
                <tr class="bg-slate-100 dark:bg-slate-800 font-extrabold">
                  <th class="py-2.5 px-3">التاريخ</th>
                  <th class="py-2.5 px-3">اسم المادة</th>
                  <th class="py-2.5 px-3">القائم بالصرف</th>
                  <th class="py-2.5 px-3">المبلغ</th>
                  <th class="py-2.5 px-2 text-center">إجراء</th>
                </tr>
              </thead>
              <tbody id="expenses-tbody" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
              <tfoot id="expenses-tfoot" class="bg-amber-50/80 dark:bg-slate-800/80 border-t-2 border-amber-300/70 dark:border-slate-700"></tfoot>
            </table>
          </div>
        </div>
      </section>
    </main>

    <!-- ==================== شريط التنقل السفلي ==================== -->
    <nav class="fixed bottom-0 inset-x-0 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur-xl border-t border-slate-200 dark:border-slate-800 shadow-[0_-6px_24px_rgba(15,23,42,0.08)]">
      <div class="max-w-3xl mx-auto grid grid-cols-5 px-1 py-1.5">
        <button type="button" data-tab="home" onclick="App.ui.switchTab('home')"
          class="nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-teal-600 dark:text-teal-400 bg-teal-50 dark:bg-teal-950/60 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M3 10.5L12 3l9 7.5V20a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1v-9.5z"/></svg>
          <span class="text-[11px] font-black mt-0.5">الرئيسية</span>
        </button>

        <button type="button" data-tab="new-booking" onclick="App.ui.switchTab('new-booking')"
          class="nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-slate-500 dark:text-slate-400 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="3"/><path d="M12 10v6M9 13h6M16 2v4M8 2v4"/></svg>
          <span class="text-[11px] font-extrabold mt-0.5">حجز جديد</span>
        </button>

        <button type="button" data-tab="executed" onclick="App.ui.switchTab('executed')"
          class="nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-slate-500 dark:text-slate-400 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
          <span class="text-[11px] font-extrabold mt-0.5">المنجز</span>
        </button>

        <button type="button" data-tab="pickup" onclick="App.ui.switchTab('pickup')"
          class="nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-slate-500 dark:text-slate-400 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M12 7.5a4.5 4.5 0 1 1 4.5 4.5M12 7.5A4.5 4.5 0 1 0 7.5 12M12 7.5V9m-4.5 3a4.5 4.5 0 1 0 4.5 4.5M7.5 12H9m7.5 0a4.5 4.5 0 1 1-4.5 4.5m4.5-4.5H15m-3 4.5V15"/><circle cx="12" cy="12" r="2.5"/></svg>
          <span class="text-[11px] font-extrabold mt-0.5">استلام</span>
        </button>

        <button type="button" data-tab="accounts" onclick="App.ui.switchTab('accounts')"
          class="nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-slate-500 dark:text-slate-400 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><rect x="4" y="2" width="16" height="20" rx="2"/><path d="M8 6h8M8 10h2M14 10h2M8 14h2M14 14h2M8 18h2M14 18h2"/></svg>
          <span class="text-[11px] font-extrabold mt-0.5">الحسابات</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- ==================== نافذة الضبط وصلاحيات المدير العام ==================== -->
  <div id="settings-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="w-full max-w-lg max-h-[92vh] overflow-y-auto rounded-t-3xl sm:rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-5">
      <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-3">
        <h2 class="text-base font-black">الضبط وصلاحيات الإدارة</h2>
        <button type="button" onclick="App.ui.closeModal('settings-modal')" class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-black">
          إغلاق
        </button>
      </div>

      <!-- 1. صورة البروفايل (حصري للمدير العام) -->
      <div id="admin-profile-section" class="hidden p-3.5 rounded-2xl bg-amber-50/70 dark:bg-amber-950/30 border border-amber-300/70 dark:border-amber-800 space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="text-xs font-black text-amber-800 dark:text-amber-300">صورة البروفايل والشعار (المدير العام)</h3>
          <span class="text-[10px] font-black px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-800 dark:text-amber-300">حصري للمدير</span>
        </div>
        <div class="flex items-center justify-between gap-3">
          <div class="flex items-center gap-3 min-w-0">
            <img id="settings-avatar-preview" alt="صورة البروفايل" class="w-14 h-14 rounded-2xl object-cover bg-slate-950 border-2 border-amber-500 shrink-0" />
            <p class="text-[11px] font-semibold text-slate-600 dark:text-slate-300">تحديث صورة حساب المدير والشريط العلوي</p>
          </div>
          <div class="flex items-center gap-1.5 shrink-0">
            <label class="px-3 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-black cursor-pointer">
              <span>تغيير الصورة</span>
              <input type="file" accept="image/*" onchange="App.settings.uploadAvatar(event)" class="hidden" />
            </label>
            <button type="button" onclick="App.settings.resetAvatar()" class="px-2.5 py-2 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-bold">
              الافتراضي
            </button>
          </div>
        </div>
      </div>

      <!-- 2. المظهر -->
      <div class="space-y-2">
        <label class="block text-xs font-extrabold text-slate-600 dark:text-slate-300">المظهر (حسب الجهاز أو يدوي)</label>
        <div class="grid grid-cols-3 gap-2">
          <button type="button" data-theme="system" onclick="App.settings.setTheme('system')" class="theme-btn py-2.5 rounded-xl border text-xs font-black">تلقائي</button>
          <button type="button" data-theme="light" onclick="App.settings.setTheme('light')" class="theme-btn py-2.5 rounded-xl border text-xs font-black">أبيض</button>
          <button type="button" data-theme="dark" onclick="App.settings.setTheme('dark')" class="theme-btn py-2.5 rounded-xl border text-xs font-black">داكن</button>
        </div>
      </div>

      <!-- 3. الإشعارات والنغمات -->
      <div class="p-3.5 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700 space-y-3">
        <div class="flex items-center justify-between gap-3">
          <div>
            <p class="text-xs font-black">الإشعارات</p>
            <p class="text-[11px] text-slate-500 dark:text-slate-400">تشغيل أو إطفاء تنبيهات العمليات</p>
          </div>
          <label dir="ltr" class="relative inline-flex items-center cursor-pointer shrink-0">
            <input type="checkbox" id="settings-notif-chk" onchange="App.settings.toggleNotif(this.checked)" class="sr-only peer" />
            <div class="w-12 h-6 bg-slate-300 dark:bg-slate-600 rounded-full peer-checked:bg-teal-600 transition-colors"></div>
            <span class="absolute left-0.5 top-0.5 w-5 h-5 bg-white rounded-full shadow transition-transform peer-checked:translate-x-6"></span>
          </label>
        </div>

        <div class="space-y-1.5">
          <label class="block text-xs font-extrabold text-slate-600 dark:text-slate-300">نغمة الإشعارات</label>
          <div class="flex gap-2">
            <select id="settings-tone" dir="ltr" onchange="App.settings.changeTone(this.value)"
              class="flex-1 px-3 py-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-bold font-en">
              <option value="asiacell">Asiacell</option>
              <option value="tritone">Tri-tone</option>
              <option value="aurora">Aurora</option>
              <option value="chime">Chime</option>
              <option value="note">Note</option>
              <option value="horizon">Over the Horizon</option>
              <option value="spaceline">Spaceline</option>
              <option value="popcorn">Popcorn</option>
              <option value="whistle">Whistle</option>
              <option value="crystal">Crystal</option>
            </select>
            <button type="button" onclick="App.audio.play(true)"
              class="px-3.5 py-2.5 rounded-xl bg-teal-600 text-white text-xs font-extrabold">
              تشغيل
            </button>
          </div>
        </div>
      </div>

      <!-- 4. إدارة حسابات التيم والصلاحيات (حصري للمدير العام) -->
      <div id="admin-accounts-section" class="hidden p-3.5 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700 space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="text-xs font-black">إدارة حسابات التيم والصلاحيات</h3>
          <span id="accounts-count-tag" class="px-2.5 py-0.5 rounded-full bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 text-[11px] font-black">
            عدد الحسابات: 1
          </span>
        </div>

        <form id="account-form" onsubmit="App.team.submit(event)" class="space-y-2.5">
          <input type="hidden" id="acc-edit-id" />
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            <input type="text" id="acc-name" required placeholder="الاسم"
              class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-semibold" />
            <input type="text" id="acc-username" placeholder="يوزر إنجليزي (مثال: reda_ali)"
              class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-semibold font-en" />
            <input type="email" id="acc-email" required placeholder="الجيميل (name@gmail.com)"
              class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-semibold font-en" />
            <input type="text" id="acc-pass" required placeholder="الباسوورد"
              class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-semibold" />
          </div>

          <div id="perm-checkboxes-box" class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 space-y-1.5">
            <p class="text-[11px] font-black text-teal-700 dark:text-teal-400">تحديد صلاحيات هذا الحساب:</p>
            <div class="grid grid-cols-2 gap-1.5 text-[11px] font-bold">
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-addBooking" checked /> <span>إضافة حجز جديد</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-editBooking" checked /> <span>تعديل الأسماء والبيانات</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-editAmounts" /> <span>تعديل المبالغ والأسعار</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-deleteBooking" /> <span>حذف الحجوزات</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-executePickup" checked /> <span>إنجاز واستلام الورد</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-viewAccounts" /> <span>الاطلاع على الحسابات</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-manageExpenses" /> <span>إضافة/تعديل/حذف المصاريف</span></label>
              <label class="flex items-center gap-1.5 cursor-pointer"><input type="checkbox" id="perm-resetData" /> <span>تصفير البيانات</span></label>
            </div>
          </div>

          <div class="flex gap-2">
            <button type="submit" id="acc-save-btn" class="flex-1 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-black">
              إضافة حساب وصلاحياته
            </button>
            <button type="button" id="acc-cancel-btn" onclick="App.team.resetForm()" class="hidden px-3 py-2 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-bold">
              إلغاء
            </button>
          </div>
        </form>

        <div id="accounts-list" class="space-y-2 max-h-52 overflow-y-auto"></div>
      </div>

      <!-- 5. تصفير البيانات -->
      <div id="admin-reset-section" class="hidden p-3.5 rounded-2xl bg-rose-50/75 dark:bg-rose-950/35 border border-rose-300 dark:border-rose-800 space-y-2.5">
        <div class="flex items-center justify-between">
          <h3 class="text-xs font-black text-rose-700 dark:text-rose-300">تصفير الحسابات والحجوزات (المدير العام)</h3>
          <span class="text-[10px] font-black px-2 py-0.5 rounded-full bg-rose-600 text-white">خطر</span>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <button type="button" onclick="App.settings.askReset('bookings')"
            class="py-2.5 px-2 rounded-xl bg-white dark:bg-slate-900 border border-rose-300 dark:border-rose-700 text-rose-700 dark:text-rose-300 text-xs font-black hover:bg-rose-100 transition">
            تصفير الحجوزات
          </button>
          <button type="button" onclick="App.settings.askReset('accounts')"
            class="py-2.5 px-2 rounded-xl bg-white dark:bg-slate-900 border border-rose-300 dark:border-rose-700 text-rose-700 dark:text-rose-300 text-xs font-black hover:bg-rose-100 transition">
            تصفير الحسابات والمصاريف
          </button>
          <button type="button" onclick="App.settings.askReset('all')"
            class="py-2.5 px-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-black transition">
            تصفير الكل
          </button>
        </div>
      </div>

      <!-- تسجيل الخروج -->
      <button type="button" onclick="App.auth.logout()"
        class="w-full py-3 rounded-2xl bg-slate-100 dark:bg-slate-800 text-rose-600 dark:text-rose-400 border border-slate-200 dark:border-slate-700 text-xs font-black">
        تسجيل الخروج
      </button>
    </div>
  </div>

  <!-- ==================== نافذة التقارير الشهرية ==================== -->
  <div id="reports-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="w-full max-w-xl max-h-[92vh] overflow-y-auto rounded-t-3xl sm:rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-3">
        <h2 id="report-heading" class="text-base font-black">التقرير الشهري</h2>
        <button type="button" onclick="App.ui.closeModal('reports-modal')" class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-black">
          إغلاق
        </button>
      </div>

      <div class="space-y-3 p-3.5 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
        <div class="grid grid-cols-2 gap-2">
          <button type="button" id="rep-btn-accounts" onclick="App.reports.switchType('accounts')" class="py-2 rounded-xl text-xs font-black bg-teal-600 text-white">
            الحسابات
          </button>
          <button type="button" id="rep-btn-cars" onclick="App.reports.switchType('cars')" class="py-2 rounded-xl text-xs font-black bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">
            السيارات المنجزة خلال الفترة
          </button>
        </div>

        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label class="block text-[11px] font-extrabold mb-1">من تاريخ</label>
            <div class="relative h-11 px-3 rounded-xl bg-white dark:bg-slate-900 border border-teal-300 dark:border-teal-700 flex items-center justify-between gap-2 cursor-pointer">
              <div class="flex items-center gap-2 min-w-0">
                <svg class="w-4 h-4 text-teal-600 dark:text-teal-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>
                </svg>
                <span id="rep-from-label" class="text-xs font-black font-en truncate">—</span>
              </div>
              <input type="date" id="rep-from" onchange="App.reports.render()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
            </div>
          </div>

          <div>
            <label class="block text-[11px] font-extrabold mb-1">إلى تاريخ</label>
            <div class="relative h-11 px-3 rounded-xl bg-white dark:bg-slate-900 border border-teal-300 dark:border-teal-700 flex items-center justify-between gap-2 cursor-pointer">
              <div class="flex items-center gap-2 min-w-0">
                <svg class="w-4 h-4 text-teal-600 dark:text-teal-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>
                </svg>
                <span id="rep-to-label" class="text-xs font-black font-en truncate">—</span>
              </div>
              <input type="date" id="rep-to" onchange="App.reports.render()" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
            </div>
          </div>
        </div>
      </div>

      <div id="report-body" class="space-y-3"></div>
    </div>
  </div>

  <!-- ==================== نافذة تأكيد الإنجاز ==================== -->
  <div id="exec-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-sm rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-black">تأكيد إنجاز الحجز</h3>
        <button type="button" onclick="App.ui.closeModal('exec-modal')" class="px-2.5 py-1 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">✕</button>
      </div>
      <div id="exec-summary" class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800 text-xs space-y-1 font-bold"></div>
      <div>
        <label class="block text-xs font-extrabold mb-1">المبلغ المستلم (كامل أو المتبقي عند الإنجاز)</label>
        <input type="text" inputmode="decimal" id="exec-paid-input"
          class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-black" />
      </div>
      <button type="button" onclick="App.workflow.confirmExecute()"
        class="w-full py-3 rounded-2xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-black">
        تم — حفظ في سجل المنجز ونقل إلى استلام الورد
      </button>
    </div>
  </div>

  <!-- ==================== نافذة استلام الورد ==================== -->
  <div id="pickup-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-sm rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-black">استلام الورد</h3>
        <button type="button" onclick="App.ui.closeModal('pickup-modal')" class="px-2.5 py-1 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">✕</button>
      </div>
      <div id="pickup-summary" class="p-3 rounded-2xl bg-rose-50/75 dark:bg-rose-950/35 border border-rose-200 dark:border-rose-800 text-xs space-y-1 font-bold"></div>
      <div>
        <label class="block text-xs font-extrabold mb-1">المبلغ المتبقي المستلم عند استلام الورد</label>
        <input type="text" inputmode="decimal" id="pickup-rem-input"
          class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-black disabled:opacity-50" />
      </div>
      <button type="button" onclick="App.workflow.confirmPickup()"
        class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-black">
        تأكيد استلام الورد ونقل إلى مكتملة
      </button>
    </div>
  </div>

  <!-- ==================== نافذة تأكيد الحذف / التصفير ==================== -->
  <div id="delete-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-xs rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4 text-center">
      <h3 id="delete-title" class="text-base font-black text-rose-600">تأكيد الإجراء</h3>
      <p id="delete-desc" class="text-xs font-semibold text-slate-600 dark:text-slate-300">هل أنت متأكد من المتابعة؟</p>
      <div class="grid grid-cols-2 gap-2">
        <button type="button" onclick="App.ui.closeModal('delete-modal')" class="py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-extrabold">إلغاء</button>
        <button type="button" onclick="App.ui.confirmDelete()" class="py-2.5 rounded-xl bg-rose-600 text-white text-xs font-black">تأكيد</button>
      </div>
    </div>
  </div>

  <!-- ==================== نافذة استرجاع كلمة المرور عبر الجيميل ==================== -->
  <div id="forgot-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-sm rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-2.5">
        <h3 class="text-base font-black">استرجاع كلمة المرور (Gmail)</h3>
        <button type="button" onclick="App.ui.closeModal('forgot-modal')" class="px-2.5 py-1 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">✕</button>
      </div>
      <form id="forgot-form" onsubmit="App.auth.recoverPassword(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-extrabold mb-1">أدخل البريد الإلكتروني المسجل (Gmail)</label>
          <input type="text" id="forgot-email" required placeholder="name@gmail.com"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-bold font-en focus:outline-none focus:ring-2 focus:ring-teal-500" />
        </div>
        <button type="submit" class="w-full py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-black">
          إرسال رابط / رمز الاسترجاع إلى الجيميل
        </button>
      </form>
      <div id="forgot-result" class="hidden p-3 rounded-2xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800 text-xs space-y-2">
        <p id="forgot-msg" class="font-bold text-emerald-800 dark:text-emerald-200"></p>
        <div id="forgot-reset-box" class="hidden space-y-2 pt-1 border-t border-emerald-200/70 dark:border-emerald-800">
          <label class="block text-[11px] font-extrabold">تعيين كلمة مرور جديدة مباشرة:</label>
          <input type="text" id="forgot-new-pass" placeholder="كلمة المرور الجديدة"
            class="w-full px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-emerald-300 dark:border-emerald-700 text-xs font-bold" />
          <button type="button" onclick="App.auth.applyNewPassword()" class="w-full py-2 rounded-xl bg-emerald-600 text-white text-xs font-black">
            حفظ كلمة المرور الجديدة
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== إشعار منبثق (Toast) ==================== -->
  <div id="toast" class="fixed top-16 left-1/2 -translate-x-1/2 z-[60] hidden px-4 py-2.5 rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-xs font-black shadow-xl max-w-[90vw] truncate"></div>

  <script>
    /**
     * بنية تطبيق Choya Car المنظمة (Modular Architecture)
     */
    const App = (() => {
      // مفاتيح التخزين المحلي
      const STORAGE_KEYS = {
        ACCOUNTS: 'choya_pro_v2_accounts',
        USER: 'choya_pro_v2_user',
        BOOKINGS: 'choya_pro_v2_bookings',
        EXPENSES: 'choya_pro_v2_expenses',
        SETTINGS: 'choya_pro_v2_settings',
        AVATAR: 'choya_pro_v2_avatar'
      };

      // مصفوفات الصلاحيات
      const FULL_PERMISSIONS = {
        addBooking: true,
        editBooking: true,
        editAmounts: true,
        deleteBooking: true,
        executePickup: true,
        viewAccounts: true,
        manageExpenses: true,
        resetData: true,
        manageTeam: true,
        editProfile: true
      };

      const DEFAULT_STAFF_PERMISSIONS = {
        addBooking: true,
        editBooking: true,
        editAmounts: false,
        deleteBooking: false,
        executePickup: true,
        viewAccounts: false,
        manageExpenses: false,
        resetData: false,
        manageTeam: false,
        editProfile: false
      };

      const ADMIN_EMAIL = 'redaalali96@gmail.com';
      const ADMIN_TEMPLATE = {
        id: 'acc_admin',
        name: 'المدير العام',
        username: 'redaalali96',
        email: ADMIN_EMAIL,
        password: '123456',
        role: 'admin',
        permissions: { ...FULL_PERMISSIONS }
      };

      function toEnglishUsername(val) {
        return Utils.toEnDigits(val || '')
          .replace(/[^a-zA-Z0-9._-]/g, '')
          .replace(/\s+/g, '')
          .trim()
          .toLowerCase();
      }

      // أدوات مساعدة عامة
      const Utils = {
        read(key, fallback) {
          try {
            const raw = localStorage.getItem(key);
            if (!raw) return fallback;
            const parsed = JSON.parse(raw);
            return parsed ?? fallback;
          } catch {
            return fallback;
          }
        },
        write(key, val) {
          try {
            localStorage.setItem(key, JSON.stringify(val));
          } catch {}
        },
        toEnDigits(str) {
          const ar = '٠١٢٣٤٥٦٧٨٩';
          const fa = '۰۱۲۳۴۵۶۷۸۹';
          let out = String(str ?? '');
          for (let i = 0; i < 10; i++) {
            out = out.split(ar[i]).join(String(i)).split(fa[i]).join(String(i));
          }
          return out;
        },
        parseNum(val) {
          if (typeof val === 'number') return Number.isFinite(val) ? val : 0;
          const clean = Utils.toEnDigits(val).trim().replace(/,/g, '').replace(/[^\d.-]/g, '');
          const n = parseFloat(clean);
          return Number.isFinite(n) ? n : 0;
        },
        fmtMoney(n) {
          return (Number(n) || 0).toLocaleString('en-US', { maximumFractionDigits: 2 });
        },
        esc(s) {
          return String(s ?? '')
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
        },
        todayISO() {
          const d = new Date();
          return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
        },
        waUrl(phone) {
          const d = Utils.toEnDigits(phone).replace(/\D/g, '');
          if (!d) return 'https://wa.me/';
          if (d.startsWith('07') && d.length === 11) return `https://wa.me/964${d.slice(1)}`;
          return `https://wa.me/${d}`;
        },
        remBalance(b) {
          return Math.max(0, Utils.parseNum(b.total) - Utils.parseNum(b.paid));
        },
        sortByDateTime(arr) {
          return [...arr].sort((a, b) => {
            const ka = `${a.date || '9999-12-31'}T${a.time || '23:59'}`;
            const kb = `${b.date || '9999-12-31'}T${b.time || '23:59'}`;
            return ka.localeCompare(kb);
          });
        }
      };

      // توليد شعار Choya Car المدمج
      function generateBrandLogo() {
        try {
          const c = document.createElement('canvas');
          c.width = 400;
          c.height = 400;
          const ctx = c.getContext('2d');

          const bg = ctx.createRadialGradient(200, 180, 20, 200, 200, 280);
          bg.addColorStop(0, '#222831');
          bg.addColorStop(1, '#0b0e12');
          ctx.fillStyle = bg;
          ctx.fillRect(0, 0, 400, 400);

          ctx.beginPath();
          ctx.moveTo(200, 68);
          ctx.lineTo(340, 108);
          ctx.lineTo(308, 268);
          ctx.lineTo(200, 364);
          ctx.lineTo(92, 268);
          ctx.lineTo(60, 108);
          ctx.closePath();

          const shieldGrad = ctx.createLinearGradient(60, 80, 340, 320);
          shieldGrad.addColorStop(0, '#d1d5db');
          shieldGrad.addColorStop(0.49, '#6b7280');
          shieldGrad.addColorStop(0.51, '#181c22');
          shieldGrad.addColorStop(1, '#262b33');
          ctx.fillStyle = shieldGrad;
          ctx.fill();

          const rim = ctx.createLinearGradient(0, 0, 400, 400);
          rim.addColorStop(0, '#e5c19c');
          rim.addColorStop(0.5, '#faedcd');
          rim.addColorStop(1, '#b08968');
          ctx.lineWidth = 9;
          ctx.strokeStyle = rim;
          ctx.stroke();

          const crown = ctx.createLinearGradient(135, 25, 265, 95);
          crown.addColorStop(0, '#d4a373');
          crown.addColorStop(0.5, '#faedcd');
          crown.addColorStop(1, '#b08968');
          ctx.fillStyle = crown;
          ctx.beginPath();
          ctx.moveTo(144, 92);
          ctx.lineTo(132, 44);
          ctx.lineTo(168, 64);
          ctx.lineTo(200, 32);
          ctx.lineTo(232, 64);
          ctx.lineTo(268, 44);
          ctx.lineTo(256, 92);
          ctx.closePath();
          ctx.fill();

          ctx.strokeStyle = '#e5c19c';
          ctx.lineWidth = 4.5;
          ctx.beginPath();
          ctx.moveTo(74, 172);
          ctx.quadraticCurveTo(125, 164, 154, 136);
          ctx.quadraticCurveTo(216, 128, 284, 156);
          ctx.quadraticCurveTo(324, 160, 332, 180);
          ctx.stroke();

          ctx.strokeStyle = '#d4a373';
          ctx.lineWidth = 3.5;
          ctx.beginPath();
          ctx.moveTo(100, 188);
          ctx.bezierCurveTo(152, 156, 220, 208, 296, 136);
          ctx.stroke();

          const txtGrad = ctx.createLinearGradient(72, 0, 328, 0);
          txtGrad.addColorStop(0, '#d4a373');
          txtGrad.addColorStop(0.45, '#faedcd');
          txtGrad.addColorStop(0.65, '#e2e8f0');
          txtGrad.addColorStop(1, '#9ca3af');
          ctx.fillStyle = txtGrad;
          ctx.font = '900 58px Georgia, serif';
          ctx.textAlign = 'center';
          ctx.shadowColor = 'rgba(0,0,0,0.85)';
          ctx.shadowBlur = 10;
          ctx.fillText('choya.car', 200, 236);

          ctx.fillStyle = '#e6ccb2';
          ctx.font = '800 27px Cairo, sans-serif';
          ctx.fillText('چويا لتزيين السيارات', 200, 276);

          ctx.fillStyle = '#d4a373';
          ctx.font = '700 14px Inter, sans-serif';
          ctx.fillText('EST. 2023', 200, 312);

          return c.toDataURL('image/png');
        } catch {
          return '';
        }
      }

      const BRAND_LOGO = generateBrandLogo();

      function normalizeAccount(acc) {
        const cleanEmail = Utils.toEnDigits(acc.email || '').replace(/\s+/g, '').trim().toLowerCase();
        const isAdm = acc.id === 'acc_admin' || cleanEmail === ADMIN_EMAIL;
        const rawUser = acc.username || (isAdm ? 'redaalali96' : cleanEmail.split('@')[0] || '');
        const cleanUser = toEnglishUsername(rawUser);
        return {
          id: isAdm ? 'acc_admin' : (acc.id || `acc_${Date.now()}`),
          name: (acc.name || (isAdm ? 'المدير العام' : 'موظف')).trim(),
          username: cleanUser,
          email: isAdm ? ADMIN_EMAIL : cleanEmail,
          password: Utils.toEnDigits(acc.password || '').trim(),
          role: isAdm ? 'admin' : 'staff',
          permissions: isAdm
            ? { ...FULL_PERMISSIONS }
            : { ...DEFAULT_STAFF_PERMISSIONS, ...(acc.permissions || {}) }
        };
      }

      function ensureAdmin(list) {
        const valid = Array.isArray(list) ? list.filter(a => a && a.email).map(normalizeAccount) : [];
        const existingAdmin = valid.find(a => a.id === 'acc_admin');
        const others = valid.filter(a => a.id !== 'acc_admin' && a.email !== ADMIN_EMAIL);
        const finalAdmin = normalizeAccount({
          ...(existingAdmin || ADMIN_TEMPLATE),
          id: 'acc_admin',
          email: ADMIN_EMAIL,
          username: (existingAdmin && existingAdmin.username) || 'redaalali96',
          password: (existingAdmin && existingAdmin.password) || ADMIN_TEMPLATE.password,
          role: 'admin',
          permissions: { ...FULL_PERMISSIONS }
        });
        return [finalAdmin, ...others];
      }

      // الحالة المركزية للتطبيق
      const state = {
        accounts: ensureAdmin(Utils.read(STORAGE_KEYS.ACCOUNTS, [ADMIN_TEMPLATE])),
        user: Utils.read(STORAGE_KEYS.USER, null),
        bookings: Utils.read(STORAGE_KEYS.BOOKINGS, []),
        expenses: Utils.read(STORAGE_KEYS.EXPENSES, []),
        settings: Utils.read(STORAGE_KEYS.SETTINGS, { theme: 'system', notifications: true, tone: 'asiacell' }),
        adminAvatar: Utils.read(STORAGE_KEYS.AVATAR, ''),
        activeTab: 'home',
        homeFilter: 'all',
        reportType: 'accounts',
        tempPhoto: '',
        activeModalBookingId: null,
        pendingDeleteCallback: null
      };

      function persist() {
        state.accounts = ensureAdmin(state.accounts);
        Utils.write(STORAGE_KEYS.ACCOUNTS, state.accounts);
        Utils.write(STORAGE_KEYS.USER, state.user);
        Utils.write(STORAGE_KEYS.BOOKINGS, state.bookings);
        Utils.write(STORAGE_KEYS.EXPENSES, state.expenses);
        Utils.write(STORAGE_KEYS.SETTINGS, state.settings);
        Utils.write(STORAGE_KEYS.AVATAR, state.adminAvatar);
      }

      function isAdmin() {
        if (!state.user) return false;
        const uEmail = Utils.toEnDigits(state.user.email || '').trim().toLowerCase();
        return state.user.id === 'acc_admin' || uEmail === ADMIN_EMAIL;
      }

      function can(perm) {
        if (isAdmin()) return true;
        if (!state.user) return false;
        const found = state.accounts.find(a => a.id === state.user.id);
        const perms = (found && found.permissions) || state.user.permissions || DEFAULT_STAFF_PERMISSIONS;
        return Boolean(perms[perm]);
      }

      function getAvatar() {
        return state.adminAvatar || BRAND_LOGO;
      }

      // نظام الصوت والإشعارات
      const audio = {
        _timer: null,
        play(forcePreview = false) {
          if (!forcePreview && !state.settings.notifications) return;
          try {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (!AudioCtx) return;
            const ctx = new AudioCtx();
            const t = ctx.currentTime;
            const tone = state.settings.tone || 'asiacell';

            const beep = (freq, start, dur, type = 'sine') => {
              const o = ctx.createOscillator();
              const g = ctx.createGain();
              o.type = type;
              o.frequency.setValueAtTime(freq, start);
              g.gain.setValueAtTime(0.001, start);
              g.gain.exponentialRampToValueAtTime(0.22, start + 0.02);
              g.gain.exponentialRampToValueAtTime(0.0001, start + dur);
              o.connect(g);
              g.connect(ctx.destination);
              o.start(start);
              o.stop(start + dur + 0.02);
            };

            const patterns = {
              asiacell: () => { beep(784, t, 0.12, 'triangle'); beep(1046.5, t + 0.12, 0.14, 'triangle'); beep(1318.5, t + 0.24, 0.24, 'triangle'); },
              tritone: () => { beep(987.77, t, 0.11); beep(1318.5, t + 0.11, 0.11); beep(1975.5, t + 0.22, 0.24); },
              aurora: () => { beep(523.25, t, 0.16); beep(659.25, t + 0.14, 0.2); beep(987.77, t + 0.28, 0.28); },
              chime: () => { beep(1046.5, t, 0.2); beep(1568, t + 0.15, 0.3); },
              note: () => { beep(880, t, 0.24, 'triangle'); },
              horizon: () => { beep(659.25, t, 0.14); beep(880, t + 0.14, 0.14); beep(1174.66, t + 0.28, 0.28); },
              spaceline: () => { beep(440, t, 0.12, 'triangle'); beep(659.25, t + 0.12, 0.14, 'triangle'); beep(987.77, t + 0.25, 0.26, 'triangle'); },
              popcorn: () => { beep(698.46, t, 0.09); beep(1046.5, t + 0.1, 0.09); beep(1396.9, t + 0.2, 0.16); },
              whistle: () => { beep(1174.66, t, 0.14); beep(1567.98, t + 0.15, 0.22); },
              crystal: () => { beep(1318.5, t, 0.12); beep(1760, t + 0.12, 0.24); }
            };
            (patterns[tone] || patterns.asiacell)();
          } catch {}
        },
        notify(msg, sound = false) {
          const el = document.getElementById('toast');
          el.textContent = msg;
          el.classList.remove('hidden');
          if (sound) audio.play(false);
          clearTimeout(audio._timer);
          audio._timer = setTimeout(() => el.classList.add('hidden'), 2700);
        }
      };

      // واجهة المستخدم والتنقل
      const ui = {
        applyPermissions() {
          const adm = isAdmin();
          document.getElementById('role-badge').textContent = adm ? 'المدير العام' : 'حساب تيم';
          document.getElementById('header-user-info').textContent = `${state.user.name} • ${state.user.email}`;
          document.getElementById('header-avatar').src = getAvatar();

          document.getElementById('home-new-btn').classList.toggle('hidden', !can('addBooking'));

          const navAcc = document.querySelector('[data-tab="accounts"]');
          if (navAcc) navAcc.classList.toggle('hidden', !can('viewAccounts'));
          document.getElementById('menu-rep-accounts')?.classList.toggle('hidden', !can('viewAccounts'));
          document.getElementById('rep-btn-accounts')?.classList.toggle('hidden', !can('viewAccounts'));
          document.getElementById('expense-form-card')?.classList.toggle('hidden', !can('manageExpenses'));

          document.getElementById('admin-profile-section').classList.toggle('hidden', !adm);
          document.getElementById('admin-accounts-section').classList.toggle('hidden', !adm);
          document.getElementById('admin-reset-section').classList.toggle('hidden', !(adm || can('resetData')));
        },
        enterApp() {
          document.getElementById('login-screen').classList.add('hidden');
          document.getElementById('main-app').classList.remove('hidden');
          ui.applyPermissions();
          render.all();
        },
        switchTab(tab) {
          if (tab === 'accounts' && !can('viewAccounts')) {
            audio.notify('ليس لديك صلاحية الاطلاع على الحسابات', false);
            return;
          }
          state.activeTab = tab;
          document.querySelectorAll('.tab-view').forEach(v => v.classList.add('hidden'));
          document.getElementById(`view-${tab}`)?.classList.remove('hidden');

          document.querySelectorAll('.nav-btn').forEach(btn => {
            const isCurrent = btn.getAttribute('data-tab') === tab;
            const hiddenCls = btn.classList.contains('hidden') ? ' hidden' : '';
            btn.className = (isCurrent
              ? 'nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-teal-600 dark:text-teal-400 bg-teal-50 dark:bg-teal-950/60 transition'
              : 'nav-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl text-slate-500 dark:text-slate-400 transition') + hiddenCls;
          });
          render.all();
        },
        goToNewBooking() {
          if (!can('addBooking')) {
            audio.notify('ليس لديك صلاحية إضافة حجز جديد', false);
            return;
          }
          bookings.resetForm();
          ui.switchTab('new-booking');
        },
        closeModal(id) {
          document.getElementById(id)?.classList.add('hidden');
        },
        syncDateLabels() {
          document.getElementById('nb-date-label').textContent = document.getElementById('nb-date').value || 'اختر التاريخ';
          document.getElementById('nb-time-label').textContent = document.getElementById('nb-time').value || 'الوقت';
          document.getElementById('exp-date-label').textContent = document.getElementById('exp-date').value || 'اختر التاريخ';
        },
        setHomeFilter(filter) {
          state.homeFilter = filter;
          render.home();
        },
        onHomeDateChange() {
          const val = document.getElementById('home-date-input').value;
          document.getElementById('home-date-label').textContent = val || 'التاريخ';
          render.home();
        },
        clearHomeFilters() {
          document.getElementById('home-date-input').value = '';
          document.getElementById('home-date-label').textContent = 'التاريخ';
          document.getElementById('home-search').value = '';
          state.homeFilter = 'all';
          render.home();
        },
        clearNbFilter() {
          document.getElementById('nb-filter-date').value = '';
          render.bookedList();
        },
        confirmDelete() {
          if (typeof state.pendingDeleteCallback === 'function') {
            state.pendingDeleteCallback();
            state.pendingDeleteCallback = null;
          }
          ui.closeModal('delete-modal');
        }
      };

      // المصادقة واسترجاع كلمة المرور (أولاً يوزر إنجليزي، ثم الجيميل)
      const auth = {
        _recoverTargetId: null,
        login(e) {
          if (e) e.preventDefault();
          const rawId = Utils.toEnDigits(document.getElementById('login-email').value).replace(/\s+/g, '').trim().toLowerCase();
          const password = Utils.toEnDigits(document.getElementById('login-password').value).trim();

          state.accounts = ensureAdmin(state.accounts);

          // 1) البحث أولاً باليوزر الإنجليزي
          const userCandidate = toEnglishUsername(rawId);
          let matched = userCandidate
            ? state.accounts.find(a => a.username && a.username === userCandidate && a.password === password)
            : null;

          // 2) إذا لم يطابق يوزراً، التحويل إلى البحث بالجيميل (email)
          if (!matched) {
            matched = state.accounts.find(a => a.email === rawId && a.password === password);
          }

          if (!matched) {
            document.getElementById('login-error').classList.remove('hidden');
            return;
          }
          document.getElementById('login-error').classList.add('hidden');
          state.user = normalizeAccount(matched);
          persist();
          ui.enterApp();
          audio.notify(`مرحباً بك ${state.user.name}`, true);
        },
        openForgotModal() {
          const curVal = Utils.toEnDigits(document.getElementById('login-email').value).replace(/\s+/g, '').trim().toLowerCase();
          document.getElementById('forgot-email').value = curVal.includes('@') ? curVal : '';
          document.getElementById('forgot-result').classList.add('hidden');
          document.getElementById('forgot-reset-box').classList.add('hidden');
          document.getElementById('forgot-new-pass').value = '';
          auth._recoverTargetId = null;
          document.getElementById('forgot-modal').classList.remove('hidden');
        },
        async recoverPassword(e) {
          e.preventDefault();
          const email = Utils.toEnDigits(document.getElementById('forgot-email').value).replace(/\s+/g, '').trim().toLowerCase();
          state.accounts = ensureAdmin(state.accounts);
          const found = state.accounts.find(a => a.email === email);

          const resBox = document.getElementById('forgot-result');
          const msgEl = document.getElementById('forgot-msg');
          const resetBox = document.getElementById('forgot-reset-box');
          resBox.classList.remove('hidden');

          if (!found) {
            auth._recoverTargetId = null;
            resetBox.classList.add('hidden');
            msgEl.className = 'font-bold text-rose-700 dark:text-rose-300';
            msgEl.textContent = 'هذا البريد الإلكتروني غير مسجل ضمن الحسابات في التطبيق.';
            return;
          }

          auth._recoverTargetId = found.id;
          let sentFirebase = false;
          if (window.App && window.App.cloud && typeof window.App.cloud.sendPasswordReset === 'function') {
            sentFirebase = await window.App.cloud.sendPasswordReset(found.email);
          }

          msgEl.className = 'font-bold text-emerald-800 dark:text-emerald-200';
          msgEl.textContent = sentFirebase
            ? `تم إرسال رابط إعادة تعيين كلمة المرور إلى الجيميل (${found.email})، ويمكنك أيضاً تعيين كلمة مرور جديدة هنا فوراً:`
            : `تم العثور على الحساب (${found.name} • ${found.email}). يمكنك تعيين كلمة مرور جديدة فوراً أدناه:`;
          resetBox.classList.remove('hidden');
        },
        applyNewPassword() {
          const newPass = Utils.toEnDigits(document.getElementById('forgot-new-pass').value).trim();
          if (!auth._recoverTargetId || newPass.length < 3) {
            audio.notify('أدخل كلمة مرور جديدة صالحة', false);
            return;
          }
          state.accounts = state.accounts.map(a =>
            a.id === auth._recoverTargetId ? normalizeAccount({ ...a, password: newPass }) : a
          );
          const updatedAcc = state.accounts.find(a => a.id === auth._recoverTargetId);
          persist();
          if (updatedAcc && window.App && window.App.cloud) {
            cloud.syncRecord('choya_accounts', updatedAcc);
          }
          document.getElementById('login-email').value = updatedAcc.username || updatedAcc.email;
          document.getElementById('login-password').value = newPass;
          document.getElementById('login-error').classList.add('hidden');
          ui.closeModal('forgot-modal');
          audio.notify('تم تحديث كلمة المرور بنجاح، يمكنك الدخول الآن', true);
        },
        logout() {
          state.user = null;
          persist();
          ui.closeModal('settings-modal');
          document.getElementById('main-app').classList.add('hidden');
          document.getElementById('login-screen').classList.remove('hidden');
        }
      };

      // إدارة الحجوزات
      const bookings = {
        handlePhoto(e) {
          const file = e.target.files?.[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = ev => {
            const img = new Image();
            img.onload = () => {
              const canvas = document.createElement('canvas');
              const scale = Math.min(1, 360 / Math.max(img.width, img.height));
              canvas.width = Math.max(1, Math.round(img.width * scale));
              canvas.height = Math.max(1, Math.round(img.height * scale));
              canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
              state.tempPhoto = canvas.toDataURL('image/jpeg', 0.65);
              document.getElementById('nb-photo-preview').src = state.tempPhoto;
            };
            img.src = ev.target.result;
          };
          reader.readAsDataURL(file);
        },
        clearPhoto() {
          state.tempPhoto = '';
          document.getElementById('nb-photo-input').value = '';
          document.getElementById('nb-photo-preview').src = BRAND_LOGO;
        },
        updateRemainingPreview() {
          const t = Utils.parseNum(document.getElementById('nb-total').value);
          const p = Utils.parseNum(document.getElementById('nb-paid').value);
          document.getElementById('nb-rem-preview').textContent = Utils.fmtMoney(Math.max(0, t - p));
        },
        resetForm() {
          document.getElementById('booking-form').reset();
          document.getElementById('nb-edit-id').value = '';
          document.getElementById('nb-title').textContent = 'إضافة حجز سيارة جديد';
          document.getElementById('nb-submit-btn').textContent = 'حفظ الحجز';
          document.getElementById('nb-cancel-edit').classList.add('hidden');
          document.getElementById('nb-status-wrapper').classList.add('hidden');
          document.getElementById('nb-total').disabled = false;
          document.getElementById('nb-paid').disabled = false;
          document.getElementById('nb-date').value = Utils.todayISO();
          document.getElementById('nb-time').value = '';
          ui.syncDateLabels();
          bookings.updateRemainingPreview();
          bookings.clearPhoto();
        },
        startEdit(id) {
          if (!can('editBooking')) {
            audio.notify('ليس لديك صلاحية تعديل الحجوزات', false);
            return;
          }
          const b = state.bookings.find(x => x.id === id);
          if (!b) return;
          ui.switchTab('new-booking');
          document.getElementById('nb-edit-id').value = b.id;
          document.getElementById('nb-customer').value = b.customer || '';
          document.getElementById('nb-phone').value = b.phone || '';
          document.getElementById('nb-car').value = b.car || '';
          document.getElementById('nb-package').value = b.package || '';
          document.getElementById('nb-date').value = b.date || Utils.todayISO();
          document.getElementById('nb-time').value = b.time || '';
          document.getElementById('nb-total').value = b.total || '';
          document.getElementById('nb-paid').value = b.paid || '';
          document.getElementById('nb-notes').value = b.notes || '';

          const canAmounts = can('editAmounts');
          document.getElementById('nb-total').disabled = !canAmounts;
          document.getElementById('nb-paid').disabled = !canAmounts;

          if (isAdmin()) {
            document.getElementById('nb-status-wrapper').classList.remove('hidden');
            document.getElementById('nb-status').value = b.status || 'booked';
          } else {
            document.getElementById('nb-status-wrapper').classList.add('hidden');
          }

          state.tempPhoto = b.photo || '';
          document.getElementById('nb-photo-preview').src = b.photo || BRAND_LOGO;
          document.getElementById('nb-title').textContent = 'تعديل بيانات ومبالغ الحجز';
          document.getElementById('nb-submit-btn').textContent = 'حفظ التعديلات';
          document.getElementById('nb-cancel-edit').classList.remove('hidden');
          ui.syncDateLabels();
          bookings.updateRemainingPreview();
        },
        submit(e) {
          e.preventDefault();
          const editId = document.getElementById('nb-edit-id').value;
          if (editId && !can('editBooking')) {
            audio.notify('ليس لديك صلاحية التعديل', false);
            return;
          }
          if (!editId && !can('addBooking')) {
            audio.notify('ليس لديك صلاحية إضافة حجز', false);
            return;
          }

          const customer = document.getElementById('nb-customer').value.trim();
          const phone = Utils.toEnDigits(document.getElementById('nb-phone').value).trim();
          const car = document.getElementById('nb-car').value.trim();
          const pkg = document.getElementById('nb-package').value.trim();
          const date = document.getElementById('nb-date').value;
          const time = document.getElementById('nb-time').value;
          const total = Utils.parseNum(document.getElementById('nb-total').value);
          const paid = Utils.parseNum(document.getElementById('nb-paid').value);
          const notes = document.getElementById('nb-notes').value.trim();

          if (!customer || !phone || !car || !date || !time) {
            audio.notify('يرجى إكمال الحقول المطلوبة', false);
            return;
          }

          if (editId) {
            state.bookings = state.bookings.map(b => {
              if (b.id !== editId) return b;
              return {
                ...b,
                customer,
                phone,
                car,
                package: pkg,
                date,
                time,
                total: can('editAmounts') ? total : b.total,
                paid: can('editAmounts') ? paid : b.paid,
                notes,
                photo: state.tempPhoto || b.photo || '',
                status: isAdmin() ? document.getElementById('nb-status').value : b.status
              };
            });
            audio.notify('تم حفظ التعديلات بنجاح', true);
          } else {
            state.bookings.push({
              id: `bk_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
              customer,
              phone,
              car,
              package: pkg,
              date,
              time,
              total,
              paid,
              notes,
              photo: state.tempPhoto || '',
              status: 'booked',
              executedAt: '',
              createdBy: state.user ? state.user.name : 'التيم'
            });
            audio.notify('تم حفظ الحجز الجديد', true);
          }

          persist();
          if (editId) { const saved = state.bookings.find(x => x.id === editId); if (saved) cloud.syncRecord('choya_bookings', saved); } else { const last = state.bookings[state.bookings.length - 1]; if (last) cloud.syncRecord('choya_bookings', last); }
          bookings.resetForm();
          render.all();
        },
        askDelete(id) {
          if (!can('deleteBooking')) {
            audio.notify('صلاحية الحذف متاحة للمدير العام أو المخولين فقط', false);
            return;
          }
          const b = state.bookings.find(x => x.id === id);
          if (!b) return;
          document.getElementById('delete-title').textContent = 'تأكيد الحذف النهائي';
          document.getElementById('delete-desc').textContent = `حذف حجز "${b.customer}" (${b.car}) نهائياً؟`;
          state.pendingDeleteCallback = () => {
            state.bookings = state.bookings.filter(x => x.id !== id);
            persist();
            cloud.deleteRecord('choya_bookings', id);
            render.all();
            audio.notify('تم حذف الحجز نهائياً', true);
          };
          document.getElementById('delete-modal').classList.remove('hidden');
        }
      };

      // سير العمل (إنجاز واستلام الورد)
      const workflow = {
        openExecute(id) {
          if (!can('executePickup')) {
            audio.notify('ليس لديك صلاحية تنفيذ الإنجاز', false);
            return;
          }
          const b = state.bookings.find(x => x.id === id);
          if (!b) return;
          state.activeModalBookingId = id;
          const rem = Utils.remBalance(b);
          document.getElementById('exec-summary').innerHTML = `
            <p>الزبون: <span class="text-teal-700 dark:text-teal-300">${Utils.esc(b.customer)}</span> (${Utils.esc(b.car)})</p>
            <p>الكلي: <span class="font-en">${Utils.fmtMoney(b.total)}</span> • الواصل: <span class="font-en">${Utils.fmtMoney(b.paid)}</span></p>
            <p>المتبقي: <span class="font-en text-rose-600">${Utils.fmtMoney(rem)}</span></p>
          `;
          const paidInput = document.getElementById('exec-paid-input');
          paidInput.value = b.paid || '';
          paidInput.disabled = !can('editAmounts');
          document.getElementById('exec-modal').classList.remove('hidden');
        },
        confirmExecute() {
          const b = state.bookings.find(x => x.id === state.activeModalBookingId);
          if (!b) return;
          const entered = Math.max(0, Utils.parseNum(document.getElementById('exec-paid-input').value));
          const total = Utils.parseNum(b.total);
          const newPaid = can('editAmounts') ? (total > 0 ? Math.min(total, entered) : entered) : Utils.parseNum(b.paid);

          state.bookings = state.bookings.map(x =>
            x.id === b.id
              ? { ...x, paid: newPaid, status: 'pickup', executedAt: x.executedAt || Utils.todayISO() }
              : x
          );
          persist();
          const execItem = state.bookings.find(x => x.id === b.id);
          if (execItem) cloud.syncRecord('choya_bookings', execItem);
          ui.closeModal('exec-modal');
          render.all();
          audio.notify('تم إنجاز الحجز وتثبيته في سجل المنجز ونقله لاستلام الورد', true);
        },
        openPickup(id) {
          if (!can('executePickup')) {
            audio.notify('ليس لديك صلاحية استلام الورد', false);
            return;
          }
          const b = state.bookings.find(x => x.id === id);
          if (!b) return;
          state.activeModalBookingId = id;
          const rem = Utils.remBalance(b);
          const input = document.getElementById('pickup-rem-input');

          document.getElementById('pickup-summary').innerHTML = `
            <p>الزبون: <span>${Utils.esc(b.customer)}</span> (${Utils.esc(b.car)})</p>
            <p>الكلي: <span class="font-en">${Utils.fmtMoney(b.total)}</span> • الواصل: <span class="font-en">${Utils.fmtMoney(b.paid)}</span></p>
            <p class="${rem > 0 ? 'text-rose-600' : 'text-emerald-600'}">المبلغ المتبقي: <span class="font-en">${Utils.fmtMoney(rem)}</span></p>
          `;

          if (rem > 0) {
            input.disabled = false;
            input.value = rem;
          } else {
            input.disabled = true;
            input.value = 'لا يوجد مبلغ متبقي (0)';
          }
          document.getElementById('pickup-modal').classList.remove('hidden');
        },
        confirmPickup() {
          const b = state.bookings.find(x => x.id === state.activeModalBookingId);
          if (!b) return;
          const rem = Utils.remBalance(b);
          let newPaid = Utils.parseNum(b.paid);
          if (rem > 0) {
            const added = Math.max(0, Utils.parseNum(document.getElementById('pickup-rem-input').value));
            const total = Utils.parseNum(b.total);
            newPaid = total > 0 ? Math.min(total, newPaid + added) : newPaid + added;
          }

          state.bookings = state.bookings.map(x =>
            x.id === b.id
              ? { ...x, paid: newPaid, status: 'completed', executedAt: x.executedAt || Utils.todayISO() }
              : x
          );
          persist();
          const pickItem = state.bookings.find(x => x.id === b.id);
          if (pickItem) cloud.syncRecord('choya_bookings', pickItem);
          ui.closeModal('pickup-modal');
          render.all();
          audio.notify('تم استلام الورد ونقل الحجز إلى المكتملة (مع بقائه في سجل المنجز)', true);
        }
      };

      // المصاريف
      const expenses = {
        edit(id) {
          if (!can('manageExpenses')) return;
          const ex = state.expenses.find(x => x.id === id);
          if (!ex) return;
          document.getElementById('exp-edit-id').value = ex.id;
          document.getElementById('exp-date').value = ex.date || Utils.todayISO();
          document.getElementById('exp-item').value = ex.item || '';
          document.getElementById('exp-spender').value = ex.spender || '';
          document.getElementById('exp-amount').value = ex.amount || '';
          document.getElementById('exp-form-title').textContent = 'تعديل سجل المصروف';
          document.getElementById('exp-submit-btn').textContent = 'حفظ تعديل المصروف';
          document.getElementById('exp-cancel-edit').classList.remove('hidden');
          ui.syncDateLabels();
        },
        resetForm() {
          document.getElementById('expense-form').reset();
          document.getElementById('exp-edit-id').value = '';
          document.getElementById('exp-date').value = Utils.todayISO();
          document.getElementById('exp-form-title').textContent = 'إضافة مصروف جديد';
          document.getElementById('exp-submit-btn').textContent = '+ إضافة إلى جدول المصاريف';
          document.getElementById('exp-cancel-edit').classList.add('hidden');
          ui.syncDateLabels();
        },
        submit(e) {
          e.preventDefault();
          if (!can('manageExpenses')) {
            audio.notify('ليس لديك صلاحية إدارة المصاريف', false);
            return;
          }
          const editId = document.getElementById('exp-edit-id').value;
          const date = document.getElementById('exp-date').value || Utils.todayISO();
          const item = document.getElementById('exp-item').value.trim();
          const spender = document.getElementById('exp-spender').value.trim();
          const amount = Utils.parseNum(document.getElementById('exp-amount').value);

          if (!item || !spender || amount <= 0) {
            audio.notify('يرجى إدخال المادة والقائم بالصرف ومبلغ صحيح', false);
            return;
          }

          if (editId) {
            state.expenses = state.expenses.map(x =>
              x.id === editId ? { id: x.id, date, item, spender, amount } : x
            );
            audio.notify('تم تعديل المصروف بنجاح', true);
          } else {
            state.expenses.push({
              id: `exp_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
              date,
              item,
              spender,
              amount
            });
            audio.notify('تمت إضافة المصروف', true);
          }

          persist();
          const expTarget = editId ? state.expenses.find(x => x.id === editId) : state.expenses[state.expenses.length - 1];
          if (expTarget) cloud.syncRecord('choya_expenses', expTarget);
          expenses.resetForm();
          render.accounts();
        },
        remove(id) {
          if (!can('manageExpenses')) return;
          state.expenses = state.expenses.filter(x => x.id !== id);
          persist();
          cloud.deleteRecord('choya_expenses', id);
          render.accounts();
          audio.notify('تم حذف المصروف', true);
        }
      };

      // التقارير الشهرية
      const reports = {
        toggleMenu(e) {
          if (e) e.stopPropagation();
          document.getElementById('reports-dropdown').classList.toggle('hidden');
        },
        open(type = 'accounts') {
          let target = type;
          if (target === 'accounts' && !can('viewAccounts')) target = 'cars';
          state.reportType = target;

          const d = new Date();
          const y = d.getFullYear();
          const m = String(d.getMonth() + 1).padStart(2, '0');
          const last = new Date(y, d.getMonth() + 1, 0).getDate();
          document.getElementById('rep-from').value = `${y}-${m}-01`;
          document.getElementById('rep-to').value = `${y}-${m}-${String(last).padStart(2, '0')}`;
          document.getElementById('reports-modal').classList.remove('hidden');
          reports.render();
        },
        switchType(type) {
          if (type === 'accounts' && !can('viewAccounts')) {
            audio.notify('ليس لديك صلاحية الاطلاع على تقرير الحسابات', false);
            return;
          }
          state.reportType = type;
          reports.render();
        },
        render() {
          const from = document.getElementById('rep-from').value || '0000-01-01';
          const to = document.getElementById('rep-to').value || '9999-12-31';
          document.getElementById('rep-from-label').textContent = from;
          document.getElementById('rep-to-label').textContent = to;

          const btnAcc = document.getElementById('rep-btn-accounts');
          const btnCars = document.getElementById('rep-btn-cars');
          const body = document.getElementById('report-body');

          if (state.reportType === 'accounts' && can('viewAccounts')) {
            document.getElementById('report-heading').textContent = 'تقرير الحسابات للفترة';
            btnAcc.className = 'py-2 rounded-xl text-xs font-black bg-teal-600 text-white';
            btnCars.className = 'py-2 rounded-xl text-xs font-black bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700';

            const comp = state.bookings.filter(b => b.status === 'completed' && (b.date || '') >= from && (b.date || '') <= to);
            const exps = state.expenses.filter(x => (x.date || '') >= from && (x.date || '') <= to);
            const rev = comp.reduce((s, b) => s + Utils.parseNum(b.paid), 0);
            const ded = Math.round(rev * 0.30);
            const expTotal = exps.reduce((s, x) => s + Utils.parseNum(x.amount), 0);
            const netExp = ded - expTotal;
            const netExpColor = netExp < 0 ? 'text-rose-600 dark:text-rose-400' : 'text-emerald-700 dark:text-emerald-300';

            body.innerHTML = `
              <div class="grid grid-cols-2 gap-2.5">
                <div class="p-3 rounded-2xl bg-teal-50 dark:bg-teal-950/40 border border-teal-200 dark:border-teal-800"><span class="text-[11px] font-bold text-slate-500">الوارد</span><p class="text-lg font-black font-en text-teal-700 dark:text-teal-300">${Utils.fmtMoney(rev)}</p></div>
                <div class="p-3 rounded-2xl bg-rose-50 dark:bg-rose-950/40 border border-rose-200 dark:border-rose-800"><span class="text-[11px] font-bold text-slate-500">المصاريف</span><p class="text-lg font-black font-en text-rose-700 dark:text-rose-300">${Utils.fmtMoney(expTotal)}</p></div>
                <div class="p-3 rounded-2xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800"><span class="text-[11px] font-bold text-emerald-800 dark:text-emerald-300">صافي الربح (بعد 30%)</span><p class="text-lg font-black font-en text-emerald-700 dark:text-emerald-300">${Utils.fmtMoney(rev - ded)}</p></div>
                <div class="p-3 rounded-2xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800"><span class="text-[11px] font-bold text-amber-800 dark:text-amber-300">صافي مبلغ المصاريف</span><p class="text-lg font-black font-en ${netExpColor}" dir="ltr">${Utils.fmtMoney(netExp)}</p></div>
              </div>
              <div class="space-y-1.5">
                ${exps.length === 0
                  ? '<p class="text-xs text-center text-slate-400 py-4">لا توجد مصاريف في هذه الفترة</p>'
                  : exps.map(x => `
                    <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 flex items-center justify-between text-xs">
                      <span><strong>${Utils.esc(x.item)}</strong> (${Utils.esc(x.spender)} • ${Utils.esc(x.date)})</span>
                      <span class="font-black font-en text-rose-600">${Utils.fmtMoney(x.amount)}</span>
                    </div>
                  `).join('')}
              </div>
            `;
          } else {
            document.getElementById('report-heading').textContent = 'السيارات المنجزة خلال الفترة';
            btnCars.className = 'py-2 rounded-xl text-xs font-black bg-emerald-600 text-white';
            const accHidden = !can('viewAccounts') ? ' hidden' : '';
            btnAcc.className = 'py-2 rounded-xl text-xs font-black bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700' + accHidden;

            const cars = Utils.sortByDateTime(state.bookings.filter(b =>
              (b.status === 'completed' || b.status === 'pickup' || Boolean(b.executedAt)) && (b.date || '') >= from && (b.date || '') <= to
            ));
            const sum = cars.reduce((s, b) => s + Utils.parseNum(b.paid), 0);

            body.innerHTML = `
              <div class="p-3 rounded-2xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800 flex justify-between text-xs font-black">
                <span>عدد السيارات المنجزة: <strong class="font-en">${cars.length}</strong></span>
                <span>مجموع الواصل: <strong class="font-en">${Utils.fmtMoney(sum)}</strong></span>
              </div>
              <div class="space-y-2">
                ${cars.length === 0
                  ? '<p class="text-xs text-center text-slate-400 py-4">لا توجد سيارات منجزة في هذه الفترة</p>'
                  : cars.map(b => {
                      const isDone = b.status === 'completed';
                      return `
                        <div class="p-3 rounded-2xl ${isDone ? 'card-completed-green' : 'bg-slate-50 dark:bg-slate-800'} border flex items-center justify-between text-xs">
                          <div><p class="font-black">${Utils.esc(b.car)} — ${Utils.esc(b.customer)}</p><p class="text-[11px] font-en mt-0.5">${Utils.esc(b.date)} • ${isDone ? 'مكتمل' : 'بانتظار الاستلام'}</p></div>
                          <span class="font-black font-en">${Utils.fmtMoney(b.paid)}</span>
                        </div>
                      `;
                    }).join('')}
              </div>
            `;
          }
        }
      };

      // إدارة حسابات التيم والصلاحيات
      const team = {
        readPerms() {
          return {
            addBooking: document.getElementById('perm-addBooking').checked,
            editBooking: document.getElementById('perm-editBooking').checked,
            editAmounts: document.getElementById('perm-editAmounts').checked,
            deleteBooking: document.getElementById('perm-deleteBooking').checked,
            executePickup: document.getElementById('perm-executePickup').checked,
            viewAccounts: document.getElementById('perm-viewAccounts').checked,
            manageExpenses: document.getElementById('perm-manageExpenses').checked,
            resetData: document.getElementById('perm-resetData').checked,
            manageTeam: false,
            editProfile: false
          };
        },
        fillPerms(perms) {
          const p = { ...DEFAULT_STAFF_PERMISSIONS, ...(perms || {}) };
          document.getElementById('perm-addBooking').checked = Boolean(p.addBooking);
          document.getElementById('perm-editBooking').checked = Boolean(p.editBooking);
          document.getElementById('perm-editAmounts').checked = Boolean(p.editAmounts);
          document.getElementById('perm-deleteBooking').checked = Boolean(p.deleteBooking);
          document.getElementById('perm-executePickup').checked = Boolean(p.executePickup);
          document.getElementById('perm-viewAccounts').checked = Boolean(p.viewAccounts);
          document.getElementById('perm-manageExpenses').checked = Boolean(p.manageExpenses);
          document.getElementById('perm-resetData').checked = Boolean(p.resetData);
        },
        render() {
          const visibleAccounts = state.accounts.filter(a => a.id !== 'acc_admin');
          document.getElementById('accounts-count-tag').textContent = `حسابات التيم: ${visibleAccounts.length}`;
          document.getElementById('accounts-list').innerHTML = visibleAccounts.length === 0
            ? '<p class="text-[11px] text-center text-slate-400 py-2 font-bold">لم تُضف حسابات تيم بعد</p>'
            : visibleAccounts.map(a => {
                const p = a.permissions || {};
                const tags = [];
                if (p.addBooking) tags.push('إضافة حجز');
                if (p.editBooking) tags.push('تعديل بيانات');
                if (p.editAmounts) tags.push('تعديل مبالغ');
                if (p.deleteBooking) tags.push('حذف');
                if (p.executePickup) tags.push('منجز/استلام');
                if (p.viewAccounts) tags.push('حسابات');
                if (p.manageExpenses) tags.push('مصاريف');
                return `
                  <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 space-y-1.5 text-xs">
                    <div class="flex items-center justify-between gap-2">
                      <div class="min-w-0">
                        <p class="font-black truncate">${Utils.esc(a.name)}${a.username ? ` • <span class="font-en text-teal-600">@${Utils.esc(a.username)}</span>` : ''}</p>
                        <p class="text-[11px] text-slate-500 font-en truncate">${Utils.esc(a.email)} • ${Utils.esc(a.password)}</p>
                      </div>
                      <div class="flex items-center gap-1 shrink-0">
                        <button type="button" onclick="App.team.edit('${a.id}')" class="px-2 py-1 rounded-lg bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 font-bold">تعديل</button>
                        <button type="button" onclick="App.team.remove('${a.id}')" class="px-2 py-1 rounded-lg bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 font-bold">حذف</button>
                      </div>
                    </div>
                    <p class="text-[10px] font-bold text-teal-700 dark:text-teal-400">${tags.join(' • ')}</p>
                  </div>
                `;
              }).join('');
        },
        edit(id) {
          if (!isAdmin() || id === 'acc_admin') return;
          const a = state.accounts.find(x => x.id === id);
          if (!a) return;
          document.getElementById('acc-edit-id').value = a.id;
          document.getElementById('acc-name').value = a.name;
          document.getElementById('acc-username').value = a.username || '';
          document.getElementById('acc-email').value = a.email;
          document.getElementById('acc-pass').value = a.password;
          document.getElementById('perm-checkboxes-box').classList.remove('hidden');
          team.fillPerms(a.permissions);
          document.getElementById('acc-save-btn').textContent = 'حفظ تعديل الحساب والصلاحيات';
          document.getElementById('acc-cancel-btn').classList.remove('hidden');
        },
        resetForm() {
          document.getElementById('account-form').reset();
          document.getElementById('acc-edit-id').value = '';
          document.getElementById('acc-username').value = '';
          document.getElementById('perm-checkboxes-box').classList.remove('hidden');
          team.fillPerms(DEFAULT_STAFF_PERMISSIONS);
          document.getElementById('acc-save-btn').textContent = 'إضافة حساب وصلاحياته';
          document.getElementById('acc-cancel-btn').classList.add('hidden');
        },
        remove(id) {
          if (!isAdmin() || id === 'acc_admin') return;
          state.accounts = state.accounts.filter(x => x.id !== id);
          persist();
          cloud.deleteRecord('choya_accounts', id);
          team.render();
          audio.notify('تم حذف الحساب', true);
        },
        submit(e) {
          e.preventDefault();
          if (!isAdmin()) return;
          const editId = document.getElementById('acc-edit-id').value;
          const name = document.getElementById('acc-name').value.trim();
          const username = toEnglishUsername(document.getElementById('acc-username').value);
          const email = Utils.toEnDigits(document.getElementById('acc-email').value).replace(/\s+/g, '').trim().toLowerCase();
          const password = Utils.toEnDigits(document.getElementById('acc-pass').value).trim();
          if (!name || !email || !password) return;

          const perms = team.readPerms();
          if (editId) {
            state.accounts = state.accounts.map(a => {
              if (a.id !== editId) return a;
              return normalizeAccount({
                id: a.id,
                name,
                username: username || email.split('@')[0],
                email,
                password,
                role: 'staff',
                permissions: perms
              });
            });
            if (state.user && state.user.id === editId) {
              state.user = state.accounts.find(x => x.id === editId);
              ui.applyPermissions();
            }
            audio.notify('تم تعديل الحساب وصلاحياته بنجاح', true);
          } else {
            state.accounts.push(normalizeAccount({
              id: `acc_${Date.now()}`,
              name,
              username: username || email.split('@')[0],
              email,
              password,
              role: 'staff',
              permissions: perms
            }));
            audio.notify('تم إضافة الحساب الجديد بصلاحياته', true);
          }
          persist();
          const accTarget = editId ? state.accounts.find(x => x.id === editId) : state.accounts[state.accounts.length - 1];
          if (accTarget) cloud.syncRecord('choya_accounts', accTarget);
          team.resetForm();
          team.render();
        }
      };

      // الضبط والمظهر والتصفير
      const settings = {
        applyTheme() {
          const mode = state.settings.theme || 'system';
          const sysDark = window.matchMedia?.('(prefers-color-scheme: dark)').matches;
          const dark = mode === 'dark' || (mode === 'system' && sysDark);
          document.documentElement.classList.toggle('dark', dark);

          document.querySelectorAll('.theme-btn').forEach(btn => {
            const active = btn.getAttribute('data-theme') === mode;
            btn.className = active
              ? 'theme-btn py-2.5 rounded-xl border-2 border-teal-600 bg-teal-50 dark:bg-teal-950/60 text-teal-700 dark:text-teal-300 text-xs font-black'
              : 'theme-btn py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 text-xs font-bold';
          });
        },
        setTheme(mode) {
          state.settings.theme = mode;
          persist();
          settings.applyTheme();
        },
        toggleNotif(enabled) {
          state.settings.notifications = Boolean(enabled);
          persist();
        },
        changeTone(tone) {
          state.settings.tone = tone;
          persist();
          audio.play(true);
        },
        open() {
          document.getElementById('settings-notif-chk').checked = Boolean(state.settings.notifications);
          document.getElementById('settings-tone').value = state.settings.tone || 'asiacell';
          document.getElementById('settings-avatar-preview').src = getAvatar();
          ui.applyPermissions();
          settings.applyTheme();
          if (isAdmin()) team.render();
          document.getElementById('settings-modal').classList.remove('hidden');
        },
        uploadAvatar(e) {
          if (!isAdmin()) return;
          const file = e.target.files?.[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = ev => {
            const img = new Image();
            img.onload = () => {
              const canvas = document.createElement('canvas');
              canvas.width = 256;
              canvas.height = 256;
              canvas.getContext('2d').drawImage(img, 0, 0, 256, 256);
              state.adminAvatar = canvas.toDataURL('image/jpeg', 0.8);
              persist();
              document.getElementById('settings-avatar-preview').src = state.adminAvatar;
              document.getElementById('header-avatar').src = state.adminAvatar;
              audio.notify('تم تحديث صورة البروفايل بنجاح', true);
            };
            img.src = ev.target.result;
          };
          reader.readAsDataURL(file);
        },
        resetAvatar() {
          if (!isAdmin()) return;
          state.adminAvatar = '';
          persist();
          document.getElementById('settings-avatar-preview').src = BRAND_LOGO;
          document.getElementById('header-avatar').src = BRAND_LOGO;
          audio.notify('تمت استعادة الشعار الافتراضي', true);
        },
        askReset(scope) {
          if (!can('resetData')) {
            audio.notify('صلاحية التصفير متاحة للمدير العام فقط', false);
            return;
          }
          const titles = {
            bookings: 'تصفير جميع الحجوزات',
            accounts: 'تصفير الحسابات والمصاريف',
            all: 'تصفير شامل للحجوزات والحسابات'
          };
          const descs = {
            bookings: 'سيتم حذف جميع الحجوزات (الفعّالة والمنجزة والمكتملة) نهائياً. هل أنت متأكد؟',
            accounts: 'سيتم حذف جميع المصاريف والحسابات المالية المسجلة نهائياً. هل أنت متأكد؟',
            all: 'سيتم تصفير جميع الحجوزات والمصاريف والحسابات بالكامل مع الإبقاء على حسابات الدخول. هل أنت متأكد؟'
          };
          document.getElementById('delete-title').textContent = titles[scope];
          document.getElementById('delete-desc').textContent = descs[scope];
          state.pendingDeleteCallback = () => {
            if (scope === 'bookings' || scope === 'all') { cloud.clearCollection('choya_bookings'); state.bookings = []; }
            if (scope === 'accounts' || scope === 'all') {
              cloud.clearCollection('choya_expenses');
              state.expenses = [];
              if (scope === 'accounts') {
                state.bookings = state.bookings.map(b => ({ ...b, total: 0, paid: 0 }));
              }
            }
            persist();
            render.all();
            audio.notify('تم تنفيذ التصفير بنجاح', true);
          };
          document.getElementById('delete-modal').classList.remove('hidden');
        }
      };

      // العرض والتصيير (Rendering)
      const render = {
        dateBadge(dateStr, timeStr) {
          return `
            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-xl bg-teal-50 dark:bg-teal-950/60 border border-teal-200/70 dark:border-teal-800 text-[11px] font-black text-teal-800 dark:text-teal-200 font-en">
              <svg class="w-3.5 h-3.5 text-teal-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>
              <span>${Utils.esc(dateStr || '—')}</span>
              ${timeStr ? `<span>•</span><svg class="w-3.5 h-3.5 text-amber-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg><span>${Utils.esc(timeStr)}</span>` : ''}
            </span>
          `;
        },
        actionButtons(b, showExecBtn) {
          const btns = [];
          if (showExecBtn && can('executePickup')) {
            btns.push(`<button type="button" onclick="App.workflow.openExecute('${b.id}')" class="px-3 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-black">منجز</button>`);
          }
          if (can('editBooking')) {
            btns.push(`<button type="button" onclick="App.bookings.startEdit('${b.id}')" class="px-2.5 py-1.5 rounded-xl bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 text-xs font-extrabold">تعديل</button>`);
          }
          if (can('deleteBooking')) {
            btns.push(`<button type="button" onclick="App.bookings.askDelete('${b.id}')" class="px-2.5 py-1.5 rounded-xl bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 text-xs font-extrabold">حذف</button>`);
          }
          return btns.join('');
        },
        home() {
          const today = Utils.todayISO();
          const active = state.bookings.filter(b => b.status === 'booked');
          const todayList = active.filter(b => b.date === today);
          const upcoming = active.filter(b => (b.date || '') >= today);
          const completed = state.bookings.filter(b => b.status === 'completed');

          document.getElementById('stat-all').textContent = active.length;
          document.getElementById('stat-today').textContent = todayList.length;
          document.getElementById('stat-upcoming').textContent = upcoming.length;
          document.getElementById('stat-completed').textContent = completed.length;

          ['all', 'today', 'upcoming'].forEach(k => {
            const card = document.getElementById(`card-stat-${k}`);
            if (!card) return;
            card.className = state.homeFilter === k
              ? 'text-right p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border-2 border-teal-500 shadow-sm active:scale-[0.98] transition'
              : 'text-right p-3.5 rounded-2xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 shadow-sm active:scale-[0.98] transition';
          });

          let list = active;
          if (state.homeFilter === 'today') list = todayList;
          else if (state.homeFilter === 'upcoming') list = upcoming;

          const dateVal = document.getElementById('home-date-input').value;
          if (dateVal) list = list.filter(b => b.date === dateVal);

          const q = Utils.toEnDigits(document.getElementById('home-search').value).trim().toLowerCase();
          if (q) {
            list = list.filter(b => [b.customer, b.phone, b.car, b.package, b.date, b.notes].some(f => Utils.toEnDigits(f).toLowerCase().includes(q)));
          }

          list = Utils.sortByDateTime(list);
          document.getElementById('home-count-text').textContent = `${list.length} حجز`;

          const container = document.getElementById('home-list');
          if (list.length === 0) {
            container.innerHTML = '<div class="p-8 rounded-3xl bg-white/90 dark:bg-slate-900/90 border border-dashed border-slate-300 dark:border-slate-700 text-center text-xs font-bold text-slate-400">لا توجد حجوزات فعّالة مطابقة</div>';
            return;
          }

          container.innerHTML = list.map(b => {
            const rem = Utils.remBalance(b);
            const tel = `tel:${Utils.toEnDigits(b.phone).replace(/[^\d+]/g, '')}`;
            const wa = Utils.waUrl(b.phone);
            const photo = b.photo || BRAND_LOGO;

            return `
              <div class="p-3.5 rounded-3xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-3">
                <div class="flex items-start gap-3">
                  <img src="${photo}" alt="${Utils.esc(b.car)}" class="w-20 h-20 rounded-2xl object-cover bg-slate-100 border border-slate-200 dark:border-slate-700 shrink-0" />
                  <div class="flex-1 min-w-0 space-y-1.5">
                    <div class="flex items-start justify-between gap-2">
                      <div class="min-w-0">
                        <h4 class="text-sm font-black truncate">${Utils.esc(b.customer)}</h4>
                        <p class="text-xs font-bold text-slate-600 dark:text-slate-300 truncate">${Utils.esc(b.car)}${b.package ? ` • ${Utils.esc(b.package)}` : ''}</p>
                      </div>
                      <span class="px-2.5 py-0.5 rounded-full text-[11px] font-black bg-amber-100 text-amber-800 dark:bg-amber-950 dark:text-amber-300 shrink-0">محجوز</span>
                    </div>
                    <div>${render.dateBadge(b.date, b.time)}</div>
                    <div class="pt-1 space-y-1.5">
                      <div class="text-xs font-extrabold font-en text-slate-700 dark:text-slate-200" dir="ltr">${Utils.esc(b.phone)}</div>
                      <div class="flex items-center gap-2">
                        <a href="${tel}" class="inline-flex items-center gap-1 px-3 py-1.5 rounded-xl bg-teal-600 text-white text-xs font-extrabold active:scale-95 transition">اتصال</a>
                        <a href="${wa}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 px-3 py-1.5 rounded-xl bg-emerald-600 text-white text-xs font-extrabold active:scale-95 transition">واتساب</a>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="pt-2.5 border-t border-slate-200/70 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2 text-xs">
                  <div class="flex items-center gap-2.5 font-extrabold">
                    <span>الكلي: <strong class="font-en">${Utils.fmtMoney(b.total)}</strong></span>
                    <span>الواصل: <strong class="font-en text-teal-600">${Utils.fmtMoney(b.paid)}</strong></span>
                    <span>الباقي: <strong class="font-en ${rem > 0 ? 'text-rose-600' : 'text-emerald-600'}">${Utils.fmtMoney(rem)}</strong></span>
                  </div>
                  <div class="flex items-center gap-1.5">${render.actionButtons(b, true)}</div>
                </div>
              </div>
            `;
          }).join('');
        },
        bookedList() {
          const dateFilter = document.getElementById('nb-filter-date').value;
          document.getElementById('nb-filter-date-label').textContent = dateFilter || 'كل التواريخ';
          let list = state.bookings.filter(b => b.status === 'booked');
          if (dateFilter) list = list.filter(b => b.date === dateFilter);
          list = Utils.sortByDateTime(list);

          const box = document.getElementById('nb-booked-list');
          if (list.length === 0) {
            box.innerHTML = '<p class="text-xs text-center text-slate-400 py-4 font-bold">لا توجد سيارات محجوزة في هذا التاريخ</p>';
            return;
          }
          box.innerHTML = list.map(b => `
            <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/85 border border-slate-200/80 dark:border-slate-700 space-y-2.5">
              <div class="flex items-center gap-3">
                <img src="${b.photo || BRAND_LOGO}" class="w-12 h-12 rounded-xl object-cover border border-slate-200 dark:border-slate-700 shrink-0" />
                <div class="flex-1 min-w-0 space-y-1">
                  <p class="text-xs sm:text-sm font-black break-words leading-snug">${Utils.esc(b.car)} — <span class="text-slate-600 dark:text-slate-300 font-bold">${Utils.esc(b.customer)}</span></p>
                  <div class="flex flex-wrap items-center gap-1.5">
                    <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg bg-teal-50 dark:bg-teal-950/60 border border-teal-200/70 dark:border-teal-800 text-[11px] font-black text-teal-800 dark:text-teal-200 font-en whitespace-nowrap">
                      ${Utils.esc(b.date || '—')}
                    </span>
                    ${b.time ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg bg-amber-50 dark:bg-amber-950/60 border border-amber-200/70 dark:border-amber-800 text-[11px] font-black text-amber-800 dark:text-amber-200 font-en whitespace-nowrap">${Utils.esc(b.time)}</span>` : ''}
                  </div>
                </div>
              </div>
              <div class="pt-2 border-t border-slate-200/70 dark:border-slate-700/80 flex items-center justify-end gap-1.5 flex-wrap">
                ${render.actionButtons(b, true)}
              </div>
            </div>
          `).join('');
        },
        executedAndCompleted() {
          const execList = Utils.sortByDateTime(state.bookings.filter(b => b.status === 'pickup' || b.status === 'completed' || Boolean(b.executedAt)));
          document.getElementById('executed-badge').textContent = execList.length;
          const execBox = document.getElementById('executed-list');
          execBox.innerHTML = execList.length === 0
            ? '<div class="p-7 rounded-3xl bg-white/90 dark:bg-slate-900/90 text-center text-xs font-bold text-slate-400">لا توجد حجوزات منجزة مسجلة بعد</div>'
            : execList.map(b => {
                const isDone = b.status === 'completed';
                const rem = Utils.remBalance(b);
                const cardCls = isDone
                  ? 'p-3.5 rounded-3xl border card-completed-green space-y-2.5'
                  : 'p-3.5 rounded-3xl bg-white/95 dark:bg-slate-900/95 border border-slate-200 dark:border-slate-800 space-y-2.5';
                const stageTag = isDone
                  ? '<span class="px-2.5 py-1 rounded-xl bg-emerald-600 text-white text-[11px] font-black shrink-0">مكتمل ومستلم</span>'
                  : '<span class="px-2.5 py-1 rounded-xl bg-indigo-100 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 text-[11px] font-black shrink-0">منجز • بانتظار الاستلام</span>';

                return `
                  <div class="${cardCls}">
                    <div class="flex items-center justify-between gap-2">
                      <div class="flex items-center gap-3 min-w-0">
                        <img src="${b.photo || BRAND_LOGO}" class="w-14 h-14 rounded-2xl object-cover shrink-0" />
                        <div class="min-w-0 space-y-1">
                          <p class="text-sm font-black truncate">${Utils.esc(b.customer)} — ${Utils.esc(b.car)}</p>
                          <div>${render.dateBadge(b.date, b.time)}</div>
                        </div>
                      </div>
                      ${stageTag}
                    </div>
                    <div class="pt-2 border-t border-slate-200/70 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2 text-xs">
                      <div class="flex items-center gap-2.5 font-extrabold">
                        <span>الكلي: <strong class="font-en">${Utils.fmtMoney(b.total)}</strong></span>
                        <span>الواصل: <strong class="font-en text-teal-600">${Utils.fmtMoney(b.paid)}</strong></span>
                        <span>الباقي: <strong class="font-en ${rem > 0 ? 'text-rose-600' : 'text-emerald-600'}">${Utils.fmtMoney(rem)}</strong></span>
                      </div>
                      <div class="flex items-center gap-1.5">${render.actionButtons(b, false)}</div>
                    </div>
                  </div>
                `;
              }).join('');

          const compList = Utils.sortByDateTime(state.bookings.filter(b => b.status === 'completed'));
          document.getElementById('completed-badge').textContent = compList.length;
          const compBox = document.getElementById('completed-list');
          compBox.innerHTML = compList.length === 0
            ? '<div class="p-7 rounded-3xl bg-white/90 dark:bg-slate-900/90 text-center text-xs font-bold text-slate-400">لا توجد حجوزات مكتملة بعد</div>'
            : compList.map(b => `
                <div class="p-3.5 rounded-3xl border card-completed-green space-y-2.5">
                  <div class="flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                      <img src="${b.photo || BRAND_LOGO}" class="w-14 h-14 rounded-2xl object-cover shrink-0" />
                      <div class="min-w-0 space-y-1">
                        <p class="text-sm font-black truncate">${Utils.esc(b.customer)} — ${Utils.esc(b.car)}</p>
                        <div>${render.dateBadge(b.date, b.time)}</div>
                        <p class="text-xs font-extrabold text-emerald-800 dark:text-emerald-200">الواصل: <span class="font-en">${Utils.fmtMoney(b.paid)}</span></p>
                      </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">${render.actionButtons(b, false)}</div>
                  </div>
                </div>
              `).join('');
        },
        pickup() {
          const list = Utils.sortByDateTime(state.bookings.filter(b => b.status === 'pickup'));
          document.getElementById('pickup-badge').textContent = list.length;
          const box = document.getElementById('pickup-list');
          if (list.length === 0) {
            box.innerHTML = '<div class="p-7 rounded-3xl bg-white/90 dark:bg-slate-900/90 text-center text-xs font-bold text-slate-400">لا توجد سيارات في قائمة استلام الورد</div>';
            return;
          }
          box.innerHTML = list.map(b => {
            const rem = Utils.remBalance(b);
            const cls = rem > 0 ? 'card-unpaid-red' : 'bg-white/95 dark:bg-slate-900/95 border-slate-200 dark:border-slate-800';
            return `
              <div class="p-3.5 rounded-3xl border shadow-sm space-y-2.5 ${cls}">
                <div class="flex items-center justify-between gap-3">
                  <div class="min-w-0 space-y-1">
                    <p class="text-sm font-black truncate">${Utils.esc(b.customer)} — <span class="text-xs font-bold">${Utils.esc(b.car)}</span></p>
                    <div>${render.dateBadge(b.date, b.time)}</div>
                    <p class="text-xs font-extrabold ${rem > 0 ? 'text-rose-700 dark:text-rose-300' : 'text-emerald-700 dark:text-emerald-300'}">
                      الواصل: <span class="font-en">${Utils.fmtMoney(b.paid)}</span> • المتبقي: <span class="font-en">${Utils.fmtMoney(rem)}</span>
                    </p>
                  </div>
                  <div class="flex flex-col sm:flex-row items-end sm:items-center gap-1.5 shrink-0">
                    ${can('executePickup') ? `<button type="button" onclick="App.workflow.openPickup('${b.id}')" class="px-3.5 py-2 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-black">استلام الورد</button>` : ''}
                    <div class="flex items-center gap-1">${render.actionButtons(b, false)}</div>
                  </div>
                </div>
              </div>
            `;
          }).join('');
        },
        accounts() {
          const completed = state.bookings.filter(b => b.status === 'completed');
          const revenue = completed.reduce((s, b) => s + Utils.parseNum(b.paid), 0);
          const pct30 = Math.round(revenue * 0.30);
          const expSum = state.expenses.reduce((s, x) => s + Utils.parseNum(x.amount), 0);
          const netProfit = revenue - pct30;
          const netExpensesAmount = pct30 - expSum;

          document.getElementById('acc-revenue').textContent = Utils.fmtMoney(revenue);
          document.getElementById('acc-30pct').textContent = Utils.fmtMoney(pct30);
          document.getElementById('acc-expenses-sum').textContent = Utils.fmtMoney(expSum);
          document.getElementById('acc-net-profit').textContent = Utils.fmtMoney(netProfit);

          const netExpEl = document.getElementById('acc-net-expenses');
          netExpEl.textContent = Utils.fmtMoney(netExpensesAmount);
          netExpEl.className = netExpensesAmount < 0
            ? 'text-lg sm:text-xl font-black font-en text-rose-600 dark:text-rose-400 mt-1'
            : 'text-lg sm:text-xl font-black font-en text-emerald-700 dark:text-emerald-300 mt-1';

          document.getElementById('exp-count').textContent = `${state.expenses.length} سجل`;

          const tbody = document.getElementById('expenses-tbody');
          const tfoot = document.getElementById('expenses-tfoot');

          if (state.expenses.length === 0) {
            tbody.innerHTML = '<tr><td colspan="5" class="py-6 text-center text-xs font-bold text-slate-400">لا توجد مصاريف مسجلة</td></tr>';
            tfoot.innerHTML = '';
            return;
          }

          const canExp = can('manageExpenses');
          tbody.innerHTML = state.expenses.map(ex => {
            const actions = canExp
              ? `<div class="inline-flex items-center gap-1">
                  <button type="button" onclick="App.expenses.edit('${ex.id}')" class="px-2 py-1 rounded-lg bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 font-bold">تعديل</button>
                  <button type="button" onclick="App.expenses.remove('${ex.id}')" class="px-2 py-1 rounded-lg bg-rose-100 dark:bg-rose-950 text-rose-600 font-bold">حذف</button>
                </div>`
              : '—';
            return `
              <tr>
                <td class="py-2.5 px-3 whitespace-nowrap">${render.dateBadge(ex.date)}</td>
                <td class="py-2.5 px-3 font-extrabold">${Utils.esc(ex.item)}</td>
                <td class="py-2.5 px-3 font-bold">${Utils.esc(ex.spender)}</td>
                <td class="py-2.5 px-3 font-black font-en text-rose-600">${Utils.fmtMoney(ex.amount)}</td>
                <td class="py-2.5 px-2 text-center">${actions}</td>
              </tr>
            `;
          }).join('');

          const grouped = {};
          state.expenses.forEach(ex => {
            const name = (ex.spender || 'غير محدد').trim();
            grouped[name] = (grouped[name] || 0) + Utils.parseNum(ex.amount);
          });

          const rows = Object.keys(grouped).map(name => `
            <div class="flex items-center justify-between py-1 px-2.5 rounded-xl bg-white/85 dark:bg-slate-900 border border-amber-200/60 dark:border-slate-700 text-xs">
              <span class="font-extrabold">${Utils.esc(name)}</span>
              <span class="font-black font-en text-rose-700 dark:text-rose-400">${Utils.fmtMoney(grouped[name])}</span>
            </div>
          `).join('');

          tfoot.innerHTML = `
            <tr><td colspan="5" class="p-3 space-y-2">
              <div class="flex items-center justify-between text-xs font-black text-amber-900 dark:text-amber-200">
                <span>مجموع المصاريف حسب القائم بالصرف:</span>
                <span class="font-en">المجموع: ${Utils.fmtMoney(expSum)}</span>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5">${rows}</div>
            </td></tr>
          `;
        },
        all() {
          render.home();
          render.bookedList();
          render.executedAndCompleted();
          render.pickup();
          if (can('viewAccounts')) render.accounts();
        }
      };

      // إعداد PWA وتشغيل التطبيق
      function initPWA() {
        try {
          if (!BRAND_LOGO) return;
          const appleIcon = document.getElementById('pwa-apple-icon');
          if (appleIcon) appleIcon.href = BRAND_LOGO;

          const manifestObj = {
            name: 'Choya Car — إدارة حجوزات وصلاحيات التيم',
            short_name: 'Choya Car',
            start_url: './',
            display: 'standalone',
            background_color: '#0f172a',
            theme_color: '#0f172a',
            icons: [
              { src: BRAND_LOGO, sizes: '192x192', type: 'image/png' },
              { src: BRAND_LOGO, sizes: '512x512', type: 'image/png' }
            ]
          };
          const blob = new Blob([JSON.stringify(manifestObj)], { type: 'application/manifest+json' });
          const link = document.getElementById('pwa-manifest-link');
          if (link) link.href = URL.createObjectURL(blob);
        } catch {}
      }

      document.addEventListener('click', () => {
        const dd = document.getElementById('reports-dropdown');
        if (dd && !dd.classList.contains('hidden')) dd.classList.add('hidden');
      });

      window.addEventListener('DOMContentLoaded', () => {
        try {
          initPWA();
          document.getElementById('login-logo').src = getAvatar();
          document.getElementById('header-avatar').src = getAvatar();
          document.getElementById('watermark-logo').src = BRAND_LOGO;
          document.getElementById('nb-photo-preview').src = BRAND_LOGO;

          document.getElementById('nb-date').value = Utils.todayISO();
          document.getElementById('exp-date').value = Utils.todayISO();
          ui.syncDateLabels();
          settings.applyTheme();

          if (state.user && state.user.email) {
            state.user = normalizeAccount(state.user);
            ui.enterApp();
          }
        } catch (err) {
          console.error('Initialization error:', err);
        }
      });

      // جسر المزامنة السحابية مع Firebase Firestore
      const cloud = {
        _fs: null,
        _unsubs: [],
        _syncingFromCloud: false,
        status: 'محلي فقط',
        setStatus(msg) {
          cloud.status = msg;
        },
        async sendPasswordReset(email) {
          if (!cloud._fs || !cloud._fs.authClient || !cloud._fs.sendPasswordResetEmail) return false;
          try {
            await cloud._fs.sendPasswordResetEmail(cloud._fs.authClient, email);
            return true;
          } catch {
            return false;
          }
        },
        async pushAllLocalToCloud() {
          if (!cloud._fs) return;
          const { db, doc, writeBatch } = cloud._fs;
          try {
            const batch = writeBatch(db);
            (state.bookings || []).forEach(b => {
              if (b && b.id) batch.set(doc(db, 'choya_bookings', String(b.id)), b, { merge: true });
            });
            (state.expenses || []).forEach(ex => {
              if (ex && ex.id) batch.set(doc(db, 'choya_expenses', String(ex.id)), ex, { merge: true });
            });
            (state.accounts || []).forEach(acc => {
              if (acc && acc.id) batch.set(doc(db, 'choya_accounts', String(acc.id)), acc, { merge: true });
            });
            await batch.commit();
          } catch (err) {
            console.error('Firebase pushAll error:', err);
          }
        },
        async syncRecord(colName, item) {
          if (cloud._syncingFromCloud || !cloud._fs || !item || !item.id) return;
          const { db, doc, setDoc } = cloud._fs;
          try {
            await setDoc(doc(db, colName, String(item.id)), item, { merge: true });
          } catch (err) {
            console.error('Firebase syncRecord error:', err);
          }
        },
        async deleteRecord(colName, id) {
          if (cloud._syncingFromCloud || !cloud._fs || !id) return;
          const { db, doc, deleteDoc } = cloud._fs;
          try {
            await deleteDoc(doc(db, colName, String(id)));
          } catch (err) {
            console.error('Firebase deleteRecord error:', err);
          }
        },
        async clearCollection(colName) {
          if (cloud._syncingFromCloud || !cloud._fs) return;
          // يمسح السجلات الحالية المتزامنة من الذاكرة
          if (colName === 'choya_bookings') {
            for (const b of state.bookings) await cloud.deleteRecord('choya_bookings', b.id);
          } else if (colName === 'choya_expenses') {
            for (const ex of state.expenses) await cloud.deleteRecord('choya_expenses', ex.id);
          }
        },
        attachFirestore(fsApi) {
          cloud._fs = fsApi;
          cloud.status = 'متصل بـ Firebase';
          cloud._unsubs.forEach(fn => { try { fn(); } catch {} });
          cloud._unsubs = [];

          const { db, collection, onSnapshot } = fsApi;

          // 1. الاستماع لتغييرات الحجوزات لحظياً
          const unsubBookings = onSnapshot(collection(db, 'choya_bookings'), snap => {
            cloud._syncingFromCloud = true;
            try {
              const items = [];
              snap.forEach(d => items.push({ id: d.id, ...d.data() }));
              if (items.length > 0 || snap.metadata.hasPendingWrites === false) {
                state.bookings = items;
                Utils.write(STORAGE_KEYS.BOOKINGS, state.bookings);
                render.all();
              }
            } finally {
              cloud._syncingFromCloud = false;
            }
          }, err => console.error('Bookings snapshot error:', err));

          // 2. الاستماع لتغييرات المصاريف لحظياً
          const unsubExpenses = onSnapshot(collection(db, 'choya_expenses'), snap => {
            cloud._syncingFromCloud = true;
            try {
              const items = [];
              snap.forEach(d => items.push({ id: d.id, ...d.data() }));
              state.expenses = items;
              Utils.write(STORAGE_KEYS.EXPENSES, state.expenses);
              if (can('viewAccounts')) render.accounts();
            } finally {
              cloud._syncingFromCloud = false;
            }
          }, err => console.error('Expenses snapshot error:', err));

          // 3. الاستماع لتغييرات حسابات التيم والصلاحيات لحظياً
          const unsubAccounts = onSnapshot(collection(db, 'choya_accounts'), snap => {
            cloud._syncingFromCloud = true;
            try {
              const items = [];
              snap.forEach(d => items.push(normalizeAccount({ id: d.id, ...d.data() })));
              if (items.length > 0) {
                state.accounts = ensureAdmin(items);
                Utils.write(STORAGE_KEYS.ACCOUNTS, state.accounts);
                if (state.user) {
                  const updatedMe = state.accounts.find(a => a.id === state.user.id);
                  if (updatedMe) {
                    state.user = updatedMe;
                    Utils.write(STORAGE_KEYS.USER, state.user);
                  }
                  ui.applyPermissions();
                }
                if (isAdmin()) team.render();
              } else {
                cloud.pushAllLocalToCloud();
              }
            } finally {
              cloud._syncingFromCloud = false;
            }
          }, err => console.error('Accounts snapshot error:', err));

          cloud._unsubs.push(unsubBookings, unsubExpenses, unsubAccounts);
          cloud.pushAllLocalToCloud();
        }
      };

      return { auth, ui, bookings, workflow, expenses, reports, team, settings, audio, render, cloud };
    })();
  </script>
  <!-- ==================== ربط Firebase Firestore السحابي ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getFirestore,
      collection,
      doc,
      setDoc,
      deleteDoc,
      onSnapshot,
      writeBatch
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
    import {
      getAuth,
      sendPasswordResetEmail
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

    // بيانات مشروع Choya Car الكاملة من Firebase Console
    const firebaseConfig = {
      apiKey: "AIzaSyDs9gwcX5Cygi_FP2ytz90W-GAUl96_Cmw",
      authDomain: "choyacar-d1b2e.firebaseapp.com",
      projectId: "choyacar-d1b2e",
      storageBucket: "choyacar-d1b2e.firebasestorage.app",
      messagingSenderId: "582740455520",
      appId: "1:582740455520:web:9bc34976fafd0967379305"
    };

    const isConfigured = firebaseConfig.apiKey && !firebaseConfig.apiKey.startsWith("YOUR_");

    if (isConfigured && window.App && window.App.cloud) {
      const app = initializeApp(firebaseConfig);
      const db = getFirestore(app);
      const authClient = getAuth(app);
      window.App.cloud.attachFirestore({ db, collection, doc, setDoc, deleteDoc, onSnapshot, writeBatch, authClient, sendPasswordResetEmail });
    } else if (window.App && window.App.cloud) {
      window.App.cloud.setStatus("محلي (بانتظار مفاتيح Firebase)");
    }
  </script>
</body>
</html>
