<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Liga 4t</title>
  <meta property="og:title" content="Liga 4t" />
  <meta name="twitter:title" content="Liga 4t" />
  <meta property="og:description" content="Seguimiento semanal (L-V) y clasificación de 4t" />
  <!-- Iconos PNG en pantalla de inicio y pestaña del navegador -->
  <link id="mobile-apple-icon" rel="apple-touch-icon" sizes="180x180" href="" />
  <link id="mobile-favicon-icon" rel="icon" type="image/png" sizes="192x192" href="" />
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fuentes tipográficas -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Iconos FontAwesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Fredoka', 'sans-serif']
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #f8fafc;
      background-image: radial-gradient(#cbd5e1 0.85px, transparent 0.85px);
      background-size: 22px 22px;
    }
    .habit-btn {
      transition: transform 0.12s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.15s ease, border-color 0.15s ease;
      user-select: none;
    }
    .habit-btn:active {
      transform: scale(0.92);
    }
    .progress-fill {
      transition: width 0.45s cubic-bezier(0.4, 0, 0.2, 1);
    }
    @keyframes popScale {
      0% { transform: scale(0.95); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popScale 0.2s ease-out forwards;
    }
  </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

  <!-- Cabecera Principal -->
  <header class="bg-white/95 backdrop-blur-md border-b border-slate-200 sticky top-0 z-30 shadow-2xs">
    <div class="max-w-7xl mx-auto px-2.5 sm:px-6 lg:px-8 py-2.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2.5">

        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2.5">
            <input type="file" id="logo-file-input" accept="image/*" class="hidden" onchange="handleLogoUpload(event)" />
            <button type="button" onclick="openLogoModal()" id="app-logo-container"
                    title="Haz clic para poner o cambiar la foto del logo"
                    class="group relative w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-indigo-600 to-blue-600 text-white flex items-center justify-center text-base sm:text-lg shadow-xs shrink-0 overflow-hidden border border-slate-200/80 hover:ring-2 hover:ring-indigo-400 transition cursor-pointer">
              <img id="app-logo-img" src="" alt="Logo Liga 4t" class="hidden w-full h-full object-cover" />
              <i id="app-logo-icon" class="fa-solid fa-medal"></i>
              <span class="absolute inset-0 bg-slate-900/45 text-white text-[9px] font-bold opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                <i class="fa-solid fa-camera"></i>
              </span>
            </button>

            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <h1 class="font-display text-lg sm:text-xl font-bold text-slate-900 tracking-tight leading-none">
                  Liga 4t
                </h1>
                <span class="px-2 py-0.5 rounded-md text-[11px] font-display font-bold bg-indigo-100 text-indigo-800 border border-indigo-200">
                  Grupo 4t · L–V
                </span>
              </div>
              <div class="flex items-center gap-1 mt-1">
                <i class="fa-regular fa-calendar text-slate-400 text-[11px]"></i>
                <input type="text" id="block-label-input" value="Diciembre · Semanas 4t (L–V)"
                       title="Haz clic para cambiar el nombre del mes o bloque"
                       class="text-[11px] sm:text-xs font-medium text-slate-600 bg-slate-100 hover:bg-slate-200/70 focus:bg-white focus:ring-2 focus:ring-indigo-500 rounded-md px-1.5 py-0.5 outline-none transition w-44 sm:w-56" />
              </div>
            </div>
          </div>
        </div>

        <!-- Utilidades -->
        <div class="flex flex-wrap items-center gap-1.5">
          <button onclick="togglePrivacyMode()" id="btn-privacy"
                  title="Mostrar solo las 2 primeras letras de cada nombre"
                  class="px-2.5 py-1.5 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-[11px] font-semibold transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-user-secret text-slate-500"></i>
            <span id="privacy-btn-text">Nombres: Completos</span>
          </button>

          <button onclick="openAddModal()"
                  class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-[11px] font-semibold shadow-2xs transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-user-plus"></i>
            <span>Añadir alumnos</span>
          </button>
        </div>
      </div>

      <!-- Pestañas de Navegación -->
      <nav aria-label="Vistas de la Liga 4t" class="grid grid-cols-3 gap-1 bg-slate-100 p-1 rounded-xl border border-slate-200/80 mt-2.5">
        <button id="tab-daily" onclick="switchTab('daily')"
                class="py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer bg-indigo-600 text-white shadow-2xs">
          <i class="fa-solid fa-table-cells"></i>
          <span>Registro Semanal (L–V)</span>
        </button>

        <button id="tab-monthly" onclick="switchTab('monthly')"
                class="py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer text-slate-700 hover:bg-white/80">
          <i class="fa-solid fa-trophy text-amber-500"></i>
          <span>Clasificación Mes</span>
        </button>

        <button id="tab-general" onclick="switchTab('general')"
                class="py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer text-slate-700 hover:bg-white/80">
          <i class="fa-solid fa-crown text-purple-600"></i>
          <span>Clasificación General</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Contenido Principal -->
  <main class="max-w-[1700px] mx-auto px-2 sm:px-5 lg:px-7 py-3.5 flex-1 w-full">

    <!-- VISTA 1: REGISTRO SEMANAL (LUNES A VIERNES) -->
    <section id="view-daily" class="space-y-3">
      <div class="bg-white rounded-2xl border border-slate-200 p-2.5 sm:p-3 shadow-2xs flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-1.5 text-[11px] font-bold">
          <span class="text-slate-700 flex items-center gap-1 mr-0.5">
            <i class="fa-solid fa-palette text-indigo-600"></i> Puntuación por día (L–V):
          </span>
          <span class="px-2 py-0.5 rounded-lg bg-emerald-50 text-emerald-900 border border-emerald-200">
            <strong class="px-1 rounded bg-emerald-600 text-white mr-1">Deb.</strong> Deberes: +10 / −10 (1 toque = +10 · 2 = −10 · 3 = 0)
          </span>
          <span class="px-2 py-0.5 rounded-lg bg-sky-50 text-sky-900 border border-sky-200">
            <strong class="px-1 rounded bg-sky-600 text-white mr-1">Est.</strong> Estudio: +15 / −15 (1 toque = +15 · 2 = −15 · 3 = 0)
          </span>
          <span class="px-2 py-0.5 rounded-lg bg-violet-50 text-violet-900 border border-violet-200">
            <strong class="px-1 rounded bg-violet-600 text-white mr-1">Ord.</strong> Orden y limpieza: +5 / −5 (1 toque = +5 · 2 = −5 · 3 = 0)
          </span>
        </div>

        <div class="flex flex-wrap items-center gap-1.5">
          <select id="week-filter" onchange="renderDailyTable()"
                  class="px-2 py-1.5 rounded-lg border border-slate-200 bg-slate-50 text-slate-700 text-[11px] font-bold outline-none focus:ring-2 focus:ring-indigo-500 cursor-pointer">
            <option value="all">Todas las semanas (S1–S5)</option>
            <option value="1">Semana 1 (L–V)</option>
            <option value="2">Semana 2 (L–V)</option>
            <option value="3">Semana 3 (L–V)</option>
            <option value="4">Semana 4 (L–V)</option>
            <option value="5">Semana 5 (L–V)</option>
          </select>

          <button onclick="confirmCloseMonth()"
                  class="px-2.5 py-1.5 rounded-lg bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-600 hover:to-orange-600 text-white text-[11px] font-bold shadow-2xs transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-arrows-rotate"></i>
            <span>Nuevo mes / Cerrar mes</span>
          </button>
        </div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-800 text-white text-center font-display text-xs sm:text-sm">
                <th rowspan="3" class="sticky left-0 z-20 bg-slate-900 text-left px-2 sm:px-2.5 py-2 min-w-[108px] sm:min-w-[155px] border-r border-slate-700 shadow-[4px_0_8px_-2px_rgba(0,0,0,0.25)]">
                  Alumno/a (4t)
                </th>
                <th colspan="15" data-week-col="1" class="py-1 px-1 border-r border-slate-600 bg-blue-900/95">Semana 1 (L–V)</th>
                <th colspan="15" data-week-col="2" class="py-1 px-1 border-r border-slate-600 bg-indigo-900/95">Semana 2 (L–V)</th>
                <th colspan="15" data-week-col="3" class="py-1 px-1 border-r border-slate-600 bg-violet-900/95">Semana 3 (L–V)</th>
                <th colspan="15" data-week-col="4" class="py-1 px-1 border-r border-slate-600 bg-teal-900/95">Semana 4 (L–V)</th>
                <th colspan="15" data-week-col="5" class="py-1 px-1 border-r border-slate-600 bg-cyan-900/95">Semana 5 (L–V)</th>
                <th rowspan="3" class="px-1.5 py-1 bg-amber-600 text-white min-w-[92px] border-r border-amber-500 text-[10px] leading-tight">
                  Extra / Racha<br><span class="text-[9px] font-sans font-normal text-amber-100">(−5 / +5)</span>
                </th>
                <th rowspan="3" class="sticky right-0 z-20 px-1.5 py-1 bg-indigo-700 text-white min-w-[78px] sm:min-w-[92px] border-l border-indigo-800 shadow-[-3px_0_6px_-2px_rgba(0,0,0,0.25)] text-[10px] leading-tight">
                  Total Mes<br><span class="text-[9px] font-sans font-normal text-indigo-100">(Obj. 130p)</span>
                </th>
                <th rowspan="3" class="px-1.5 py-1 bg-slate-800 text-slate-300 w-12 text-[10px]">Edit</th>
              </tr>
              <tr id="day-headers-row" class="bg-slate-700 text-amber-200 text-[10px] font-bold"></tr>
              <tr id="criteria-subheaders-row" class="bg-slate-700/95 text-slate-100 text-[9px] font-semibold"></tr>
            </thead>
            <tbody id="daily-tbody" class="divide-y divide-slate-200 text-xs sm:text-sm"></tbody>
          </table>
        </div>

        <div id="empty-students-banner" class="hidden px-4 py-6 text-center bg-slate-50/70 border-t border-slate-100">
          <p class="font-display text-sm font-bold text-slate-700">Aún no hay alumnos añadidos en Liga 4t</p>
          <p class="text-xs text-slate-500 mt-1">Escribe un nombre abajo o pulsa «Añadir alumnos» para empezar el registro semanal de lunes a viernes.</p>
        </div>

        <div class="bg-slate-50 border-t border-slate-200 px-3 py-2 flex flex-col sm:flex-row items-center justify-between gap-2">
          <div class="flex items-center gap-1.5 w-full sm:w-auto">
            <input type="text" id="quick-name-input" placeholder="Añadir alumno nuevo a 4t..."
                   onkeypress="if(event.key === 'Enter') handleQuickAdd()"
                   class="px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:ring-2 focus:ring-indigo-500 outline-none bg-white flex-1 sm:w-48" />
            <button onclick="handleQuickAdd()"
                    class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold transition cursor-pointer">
              + Añadir
            </button>
          </div>

          <button onclick="exportCSV()"
                  class="px-3 py-1.5 rounded-lg border border-indigo-200 bg-indigo-50 hover:bg-indigo-100 text-indigo-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-file-csv"></i>
            <span>Exportar Excel (CSV)</span>
          </button>
        </div>
      </div>

      <!-- Leyenda inferior con niveles de progreso, emojis y objetivo mínimo 130p -->
      <div class="bg-white rounded-2xl border-2 border-indigo-200 p-3 shadow-2xs space-y-2.5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span class="inline-flex items-center justify-center w-7 h-7 rounded-lg bg-indigo-600 text-white text-xs font-bold">
              <i class="fa-solid fa-bullseye"></i>
            </span>
            <div>
              <p class="font-display text-xs sm:text-sm font-bold text-slate-900">
                Leyenda · Objetivo mínimo: 130p
              </p>
              <p class="text-[11px] text-slate-600">
                Deberes: +10 / −10 p · Estudio: +15 / −15 p · Orden y limpieza: +5 / −5 p (Registro semanal de lunes a viernes)
              </p>
            </div>
          </div>
          <span class="px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-900 border border-emerald-300 text-[11px] font-display font-bold">
            Objetivo mínimo: 130p
          </span>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2 text-[11px]">
          <div class="flex items-center gap-2 p-2 rounded-xl bg-slate-50 border border-slate-200">
            <span class="text-base">🌱</span>
            <div>
              <div class="font-bold text-slate-800">Principiante</div>
              <div class="text-slate-500">0–19 puntos</div>
            </div>
          </div>
          <div class="flex items-center gap-2 p-2 rounded-xl bg-sky-50/70 border border-sky-200">
            <span class="text-base">⚡</span>
            <div>
              <div class="font-bold text-sky-900">Nivel Aprendiz</div>
              <div class="text-sky-700">20–59 puntos</div>
            </div>
          </div>
          <div class="flex items-center gap-2 p-2 rounded-xl bg-indigo-50/70 border border-indigo-200">
            <span class="text-base">🚀</span>
            <div>
              <div class="font-bold text-indigo-900">Nivel Avance</div>
              <div class="text-indigo-700">60–99 puntos</div>
            </div>
          </div>
          <div class="flex items-center gap-2 p-2 rounded-xl bg-amber-50/70 border border-amber-200">
            <span class="text-base">🔥</span>
            <div>
              <div class="font-bold text-amber-900">Nivel Constancia</div>
              <div class="text-amber-700">100–129 puntos</div>
            </div>
          </div>
          <div class="col-span-2 sm:col-span-1 flex items-center gap-2 p-2 rounded-xl bg-emerald-50/80 border border-emerald-300">
            <span class="text-base">🏆</span>
            <div>
              <div class="font-bold text-emerald-900">Objetivo 130p+</div>
              <div class="text-emerald-700">130 puntos o más</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- VISTA 2: CLASIFICACIÓN DEL MES -->
    <section id="view-monthly" class="hidden space-y-4">
      <div class="bg-white rounded-2xl border border-slate-200 p-3 shadow-2xs flex flex-wrap items-center justify-between gap-2">
        <button onclick="switchTab('daily')"
                class="px-3.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
          <i class="fa-solid fa-arrow-left text-indigo-600"></i>
          <span>Volver al Registro Semanal (L–V)</span>
        </button>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="exportCSV()"
                  class="px-3 py-1.5 rounded-lg border border-indigo-200 bg-indigo-50 hover:bg-indigo-100 text-indigo-800 text-xs font-bold transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-file-csv"></i>
            <span>Exportar CSV</span>
          </button>
          <button onclick="confirmCloseMonth()"
                  class="px-3.5 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold shadow-2xs transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-arrows-rotate"></i>
            <span>Nuevo mes / Cerrar mes</span>
          </button>
        </div>
      </div>

      <div class="bg-gradient-to-br from-slate-900 via-indigo-950 to-blue-900 rounded-2xl p-5 text-white shadow-md">
        <div class="text-center mb-4">
          <span class="inline-block px-2.5 py-0.5 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/30 text-[11px] font-bold uppercase tracking-wider mb-1">
            Podio Mensual · 4t
          </span>
          <h2 class="font-display text-xl sm:text-2xl font-bold">Campeones del Mes · 4t</h2>
          <p class="text-xs text-indigo-100 mt-0.5">Objetivo mínimo: 130p · Deberes (±10) · Estudio (±15) · Orden y limpieza (±5)</p>
        </div>
        <div id="monthly-podium" class="grid grid-cols-1 md:grid-cols-3 gap-3 items-end max-w-4xl mx-auto"></div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
          <h3 class="font-display text-base font-bold text-slate-800">Clasificación Mensual Completa · 4t</h3>
          <span class="text-xs font-semibold text-slate-500">Objetivo mínimo: 130p</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/70 text-slate-600 text-[11px] uppercase tracking-wider border-b border-slate-200">
                <th class="py-2.5 px-3 font-bold w-16 text-center">Puesto</th>
                <th class="py-2.5 px-3 font-bold">Alumno / a</th>
                <th class="py-2.5 px-3 font-bold text-center">Desglose (Deb / Est / Ord)</th>
                <th class="py-2.5 px-3 font-bold">Nivel Mes</th>
                <th class="py-2.5 px-3 font-bold min-w-[170px]">Progreso (Obj. 130p)</th>
                <th class="py-2.5 px-4 font-bold text-right">Total Mes</th>
              </tr>
            </thead>
            <tbody id="monthly-ranking-tbody" class="divide-y divide-slate-100 text-xs sm:text-sm"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- VISTA 3: CLASIFICACIÓN GENERAL ACUMULADA -->
    <section id="view-general" class="hidden space-y-4">
      <div class="bg-white rounded-2xl border border-slate-200 p-3 shadow-2xs flex flex-wrap items-center justify-between gap-2">
        <button onclick="switchTab('daily')"
                class="px-3.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
          <i class="fa-solid fa-arrow-left text-indigo-600"></i>
          <span>Volver al Registro Semanal (L–V)</span>
        </button>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="exportCSV()"
                  class="px-3 py-1.5 rounded-lg border border-indigo-200 bg-indigo-50 hover:bg-indigo-100 text-indigo-800 text-xs font-bold transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-file-csv"></i>
            <span>Exportar Histórico CSV</span>
          </button>
          <button onclick="confirmResetAll()"
                  class="px-3.5 py-1.5 rounded-lg border border-rose-200 bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-rotate-left"></i>
            <span>Reiniciar Todo</span>
          </button>
        </div>
      </div>

      <div class="bg-gradient-to-br from-purple-950 via-indigo-950 to-slate-900 rounded-2xl p-5 text-white shadow-md">
        <div class="text-center mb-4">
          <span class="inline-block px-2.5 py-0.5 rounded-full bg-purple-400/20 text-purple-200 border border-purple-400/30 text-[11px] font-bold uppercase tracking-wider mb-1">
            Liga Acumulada · 4t
          </span>
          <h2 class="font-display text-xl sm:text-2xl font-bold">Clasificación General Acumulada · 4t</h2>
          <p class="text-xs text-indigo-200 mt-0.5">Suma los meses anteriores + el mes actual</p>
        </div>
        <div id="general-podium" class="grid grid-cols-1 md:grid-cols-3 gap-3 items-end max-w-4xl mx-auto"></div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
          <h3 class="font-display text-base font-bold text-slate-800">Ranking General del Curso · 4t</h3>
          <span class="text-xs font-semibold text-slate-500">🥉 Bronce · 🥈 Plata · 🥇 Oro · 💎 Leyenda</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/70 text-slate-600 text-[11px] uppercase tracking-wider border-b border-slate-200">
                <th class="py-2.5 px-3 font-bold w-16 text-center">Puesto</th>
                <th class="py-2.5 px-3 font-bold">Alumno / a</th>
                <th class="py-2.5 px-3 font-bold">Liga</th>
                <th class="py-2.5 px-3 font-bold text-center">Meses Anteriores</th>
                <th class="py-2.5 px-3 font-bold text-center">Mes Actual</th>
                <th class="py-2.5 px-4 font-bold text-right">Total General</th>
              </tr>
            </thead>
            <tbody id="general-ranking-tbody" class="divide-y divide-slate-100 text-xs sm:text-sm"></tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <footer class="max-w-7xl mx-auto px-4 py-3 text-center text-[11px] text-slate-400 flex flex-col sm:flex-row items-center justify-center gap-1.5 sm:gap-2">
    <span>Leyenda: Objetivo mínimo 130p</span>
    <span class="hidden sm:inline">·</span>
    <span>la-classe-de-4t.web.app</span>
    <span class="hidden sm:inline">·</span>
    <span id="sync-status-badge" class="inline-flex items-center gap-1 text-indigo-600/90 font-medium select-none">
      <span class="w-1.5 h-1.5 rounded-full bg-indigo-500"></span>
      <span id="sync-status-label">Conectando con la-classe-de-4t...</span>
    </span>
  </footer>

  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- Modal Confirmación -->
  <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl border border-slate-200 animate-pop">
      <div class="flex items-start gap-3">
        <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center text-base shrink-0">
          <i class="fa-solid fa-triangle-exclamation"></i>
        </div>
        <div>
          <h3 id="modal-title" class="font-display text-base font-bold text-slate-900">Confirmar</h3>
          <p id="modal-desc" class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">¿Continuar?</p>
        </div>
      </div>
      <div class="flex justify-end gap-2 mt-5">
        <button onclick="closeConfirmModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
          Cancelar
        </button>
        <button id="modal-confirm-btn" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-2xs cursor-pointer">
          Confirmar
        </button>
      </div>
    </div>
  </div>

  <!-- Modal Añadir Alumnos -->
  <div id="add-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl border border-slate-200 animate-pop">
      <div class="flex items-center justify-between mb-3">
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 rounded-lg bg-indigo-100 text-indigo-700 flex items-center justify-center text-sm">
            <i class="fa-solid fa-user-plus"></i>
          </div>
          <div>
            <h3 class="font-display text-base font-bold text-slate-900">Añadir alumnos (4t)</h3>
            <p class="text-[11px] text-slate-500">Uno por línea o separados por comas</p>
          </div>
        </div>
        <button onclick="closeAddModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <textarea id="bulk-names-textarea" rows="5" placeholder="Ej. Lucía&#10;Pablo&#10;Elena"
                class="w-full p-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-indigo-500 outline-none text-xs sm:text-sm text-slate-700 mb-3"></textarea>
      <label class="flex items-center gap-2 text-xs font-semibold text-slate-600 mb-4 cursor-pointer">
        <input type="checkbox" id="sort-alpha-checkbox" class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500" />
        <span>Ordenar lista alfabéticamente (A–Z)</span>
      </label>
      <div class="flex justify-end gap-2">
        <button onclick="closeAddModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
          Cancelar
        </button>
        <button onclick="handleBulkAdd()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-2xs cursor-pointer">
          Guardar alumnos
        </button>
      </div>
    </div>
  </div>

  <!-- Modal Editar Alumno -->
  <div id="edit-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-xl border border-slate-200 animate-pop">
      <div class="flex items-center justify-between mb-3">
        <h3 class="font-display text-base font-bold text-slate-900">Editar nombre</h3>
        <button onclick="closeEditModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <input type="hidden" id="edit-student-id" />
      <input type="text" id="edit-student-input"
             onkeypress="if(event.key === 'Enter') saveEditStudent()"
             class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-indigo-500 outline-none text-sm font-semibold text-slate-800 mb-4" />
      <div class="flex justify-end gap-2">
        <button onclick="closeEditModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
          Cancelar
        </button>
        <button onclick="saveEditStudent()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-2xs cursor-pointer">
          Guardar
        </button>
      </div>
    </div>
  </div>

  <!-- Modal Logo -->
  <div id="logo-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl border border-slate-200 animate-pop">
      <div class="flex items-center justify-between mb-3">
        <h3 class="font-display text-base font-bold text-slate-900">Foto del Logo · 4t</h3>
        <button onclick="closeLogoModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="space-y-3 text-xs text-slate-600">
        <button type="button" onclick="document.getElementById('logo-file-input').click()"
                class="w-full py-2.5 px-3 rounded-xl border-2 border-dashed border-indigo-300 bg-indigo-50/60 hover:bg-indigo-100/70 text-indigo-800 font-bold transition flex items-center justify-center gap-2 cursor-pointer">
          <i class="fa-solid fa-upload"></i>
          <span>Elegir foto desde mi dispositivo</span>
        </button>
        <div>
          <label class="block font-bold text-slate-700 mb-1">O pegar enlace de imagen</label>
          <input type="url" id="logo-url-input" placeholder="https://ejemplo.com/logo.png"
                 class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-indigo-500 outline-none text-xs text-slate-800" />
        </div>
      </div>
      <div class="flex flex-wrap items-center justify-between gap-2 mt-4">
        <button type="button" onclick="resetAppLogo()" class="px-3 py-2 rounded-xl border border-rose-200 bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold cursor-pointer">
          Quitar foto
        </button>
        <div class="flex items-center gap-2">
          <button type="button" onclick="closeLogoModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
            Cancelar
          </button>
          <button type="button" onclick="saveLogoUrl()" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-xs cursor-pointer">
            Guardar enlace
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Sincronización con Firestore y respaldo automático en Realtime Database (europe-west1) -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
    import { getDatabase, ref, set, onValue } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-database.js";

    const firebaseConfig = {
      apiKey: "AIzaSyB6iMPSIVk9-6q5gyVR_3g-tBxoLzyWfMw",
      authDomain: "la-classe-de-4t.firebaseapp.com",
      projectId: "la-classe-de-4t",
      databaseURL: "https://la-classe-de-4t-default-rtdb.europe-west1.firebasedatabase.app",
      storageBucket: "la-classe-de-4t.firebasestorage.app",
      messagingSenderId: "245177501637",
      appId: "1:245177501637:web:09ba677b90e4ac79a2edac",
      measurementId: "G-CL6PXX9DN8"
    };

    const DOC_4T_ID = "aula_MariAyKankeL10_liga_4t_lv";
    const fbApp = initializeApp(firebaseConfig);
    const fbAuth = getAuth(fbApp);
    const fbDb = getFirestore(fbApp);
    const fbRtdb = getDatabase(fbApp, "https://la-classe-de-4t-default-rtdb.europe-west1.firebasedatabase.app");

    let fbUser = null;
    let fsUnsub = null;
    let rtdbUnsub = null;
    let fbTimer = null;
    let lastHash = "";
    let useRtdbFallback = false;
    let initialRemoteLoaded = false;

    function setSyncBadge(text, ok) {
      const badge = document.getElementById("sync-status-badge");
      const label = document.getElementById("sync-status-label");
      if (!badge || !label) return;
      label.textContent = text;
      badge.className = ok
        ? "inline-flex items-center gap-1 text-emerald-600/90 font-medium select-none"
        : "inline-flex items-center gap-1 text-rose-600/90 font-medium select-none";
    }

    function get4tDocRef() {
      return doc(fbDb, "artifacts", "la-classe-de-4t", "public", "data", "clases", DOC_4T_ID);
    }

    function get4tRtdbRef() {
      return ref(fbRtdb, `liga4t/${DOC_4T_ID}`);
    }

    function computeStateHash(st) {
      return JSON.stringify({
        blockLabel: st.blockLabel || "",
        logoDataUrl: st.logoDataUrl || "",
        privacyMode: !!st.privacyMode,
        students: Array.isArray(st.students) ? st.students : []
      });
    }

    function buildPayload() {
      return {
        updatedAt: Date.now(),
        blockLabel: appState.blockLabel || "Diciembre · Semanas 4t (L–V)",
        logoDataUrl: appState.logoDataUrl || "",
        privacyMode: !!appState.privacyMode,
        students: Array.isArray(appState.students) ? appState.students : []
      };
    }

    function applyRemotePayload(remote) {
      if (!remote || !Array.isArray(remote.students) || typeof appState === "undefined") return;
      const localStudents = Array.isArray(appState.students) ? appState.students : [];
      const remoteUpdatedAt = Number(remote.updatedAt) || 0;
      const localUpdatedAt = Number(appState.updatedAt) || 0;

      if (!initialRemoteLoaded || remote.students.length > 0 || localStudents.length === 0 || remoteUpdatedAt >= localUpdatedAt) {
        initialRemoteLoaded = true;
        appState.students = remote.students;
        appState.updatedAt = remoteUpdatedAt || Date.now();
        if (remote.blockLabel) {
          appState.blockLabel = remote.blockLabel;
          const blkInp = document.getElementById("block-label-input");
          if (blkInp && document.activeElement !== blkInp) {
            blkInp.value = appState.blockLabel;
          }
        }
        if (remote.logoDataUrl !== undefined) {
          appState.logoDataUrl = remote.logoDataUrl;
          if (typeof renderLogo === "function") renderLogo();
        }
        appState.privacyMode = !!remote.privacyMode;
        if (typeof updatePrivacyButton === "function") updatePrivacyButton();

        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        } catch (e) {}

        if (typeof renderAll === "function") renderAll();
      }
    }

    function listenRtdbFallback() {
      if (!fbUser) return;
      useRtdbFallback = true;
      if (rtdbUnsub) {
        try { rtdbUnsub(); } catch (e) {}
      }
      rtdbUnsub = onValue(get4tRtdbRef(), (snap) => {
        setSyncBadge("Sincronizado en móvil y web (RTDB)", true);
        if (!snap.exists()) {
          initialRemoteLoaded = true;
          if (typeof appState !== "undefined" && Array.isArray(appState.students) && appState.students.length > 0) {
            window.push4tToFirebase();
          }
          return;
        }
        const remote = snap.val();
        if (!remote || !Array.isArray(remote.students)) return;
        const incomingHash = computeStateHash(remote);
        if (incomingHash !== lastHash || !initialRemoteLoaded) {
          lastHash = incomingHash;
          applyRemotePayload(remote);
        }
      }, (err) => {
        const code = err && err.code ? ` (${err.code})` : "";
        setSyncBadge(`Error de conexión${code}`, false);
      });
    }

    window.push4tToFirebase = async function () {
      if (!fbUser || typeof appState === "undefined" || !appState) return false;
      const payload = buildPayload();
      lastHash = computeStateHash(payload);

      if (!useRtdbFallback) {
        try {
          await setDoc(get4tDocRef(), payload);
          setSyncBadge("Sincronizado en móvil y web", true);
          return true;
        } catch (err) {
          listenRtdbFallback();
        }
      }

      try {
        await set(get4tRtdbRef(), payload);
        setSyncBadge("Sincronizado en móvil y web (RTDB)", true);
        return true;
      } catch (err2) {
        const code = err2 && err2.code ? ` (${err2.code})` : "";
        setSyncBadge(`Error de conexión${code}`, false);
        return false;
      }
    };

    window.schedule4tFirebasePush = function () {
      if (!fbUser) return;
      clearTimeout(fbTimer);
      fbTimer = setTimeout(() => {
        window.push4tToFirebase();
      }, 300);
    };

    function listen4tFirebase() {
      if (!fbUser) return;
      if (useRtdbFallback) {
        listenRtdbFallback();
        return;
      }
      if (fsUnsub) fsUnsub();

      fsUnsub = onSnapshot(get4tDocRef(), (snap) => {
        setSyncBadge("Sincronizado en móvil y web", true);
        if (!snap.exists()) {
          initialRemoteLoaded = true;
          if (typeof appState !== "undefined" && Array.isArray(appState.students) && appState.students.length > 0) {
            window.push4tToFirebase();
          }
          return;
        }
        const remote = snap.data();
        if (!remote || !Array.isArray(remote.students)) return;

        const incomingHash = computeStateHash(remote);
        if (incomingHash !== lastHash || !initialRemoteLoaded) {
          lastHash = incomingHash;
          applyRemotePayload(remote);
        }
      }, () => {
        listenRtdbFallback();
      });
    }

    document.addEventListener("visibilitychange", () => {
      if (!document.hidden && fbUser) {
        initialRemoteLoaded = false;
        listen4tFirebase();
      }
    });

    window.addEventListener("focus", () => {
      if (fbUser) {
        initialRemoteLoaded = false;
        listen4tFirebase();
      }
    });

    onAuthStateChanged(fbAuth, (user) => {
      if (user) {
        fbUser = user;
        initialRemoteLoaded = false;
        listen4tFirebase();
      }
    });

    signInAnonymously(fbAuth).catch((err) => {
      const code = err && err.code ? ` (${err.code})` : "";
      setSyncBadge(`Error auth${code}`, false);
    });
  </script>

  <script>
    const STORAGE_KEY = 'liga_4t_lv_v1';
    const MONTHLY_GOAL = 130;
    const MONTHLY_MAX = 150;

    // Puntuaciones por criterio (1 toque = +pts, 2 toques = -pts, 3 toques = 0)
    const CRITERIA_CONFIG = {
      deb: { label: 'Deb.', title: 'Deberes (+10 / −10 / 0)', pts: 10 },
      est: { label: 'Est.', title: 'Estudio (+15 / −15 / 0)', pts: 15 },
      ord: { label: 'Ord.', title: 'Orden y limpieza (+5 / −5 / 0)', pts: 5 }
    };

    const WEEKDAYS = [
      { code: 'l', label: 'Lun' },
      { code: 'm', label: 'Mar' },
      { code: 'x', label: 'Mié' },
      { code: 'j', label: 'Jue' },
      { code: 'v', label: 'Vie' }
    ];

    // 5 semanas x 5 días (Lunes a Viernes)
    const DAY_SLOTS = [];
    for (let w = 1; w <= 5; w++) {
      WEEKDAYS.forEach(d => {
        DAY_SLOTS.push({
          key: `s${w}_${d.code}`,
          week: w,
          dayLabel: d.label,
          shortHeader: `Sem ${w} · ${d.label}`
        });
      });
    }

    let appState = {
      currentTab: 'daily',
      blockLabel: 'Diciembre · Semanas 4t (L–V)',
      logoDataUrl: '',
      privacyMode: false,
      updatedAt: 0,
      students: []
    };

    let confirmCallback = null;

    function createEmptyDays() {
      const map = {};
      DAY_SLOTS.forEach(slot => {
        map[slot.key] = { deb: 0, est: 0, ord: 0 };
      });
      return map;
    }

    function createStudent(name, idx = 0) {
      return {
        id: `stu4t_${Date.now()}_${idx}_${Math.random().toString(36).slice(2, 6)}`,
        name: String(name || '').trim(),
        days: createEmptyDays(),
        extraAdjust: 0,
        pastGeneralPoints: 0
      };
    }

    function saveState() {
      appState.updatedAt = Date.now();
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        console.warn('No se pudo guardar en localStorage:', e);
      }
      if (typeof window.schedule4tFirebasePush === 'function') {
        window.schedule4tFirebasePush();
      }
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.students)) {
            appState = Object.assign({}, appState, parsed);
          }
        }
      } catch (e) {
        console.warn('No se pudo leer el estado guardado:', e);
      }
    }

    function getStudentMetrics(student) {
      let debPoints = 0;
      let estPoints = 0;
      let ordPoints = 0;

      DAY_SLOTS.forEach(slot => {
        const cell = (student.days && student.days[slot.key]) || { deb: 0, est: 0, ord: 0 };
        debPoints += (Number(cell.deb) || 0) * CRITERIA_CONFIG.deb.pts;
        estPoints += (Number(cell.est) || 0) * CRITERIA_CONFIG.est.pts;
        ordPoints += (Number(cell.ord) || 0) * CRITERIA_CONFIG.ord.pts;
      });

      const extraAdjust = Number(student.extraAdjust) || 0;
      const monthlyPoints = debPoints + estPoints + ordPoints + extraAdjust;
      const goalMet = monthlyPoints >= MONTHLY_GOAL;
      const generalPoints = (Number(student.pastGeneralPoints) || 0) + monthlyPoints;

      return {
        debPoints,
        estPoints,
        ordPoints,
        extraAdjust,
        monthlyPoints,
        goalMet,
        generalPoints
      };
    }

    function getMonthlyLevel(pts) {
      if (pts >= 130) return { emoji: '🏆', label: 'Objetivo 130p+', badge: 'bg-emerald-100 text-emerald-900 border-emerald-300', bar: 'bg-emerald-500' };
      if (pts >= 100) return { emoji: '🔥', label: 'Nivel Constancia', badge: 'bg-amber-100 text-amber-900 border-amber-300', bar: 'bg-amber-500' };
      if (pts >= 60) return { emoji: '🚀', label: 'Nivel Avance', badge: 'bg-indigo-100 text-indigo-900 border-indigo-300', bar: 'bg-indigo-500' };
      if (pts >= 20) return { emoji: '⚡', label: 'Nivel Aprendiz', badge: 'bg-sky-100 text-sky-900 border-sky-300', bar: 'bg-sky-500' };
      return { emoji: '🌱', label: 'Principiante', badge: 'bg-slate-100 text-slate-800 border-slate-300', bar: 'bg-slate-400' };
    }

    function getGeneralLeague(pts) {
      if (pts >= 770) return { emoji: '💎', label: 'Leyenda', badge: 'bg-purple-100 text-purple-800 border-purple-300' };
      if (pts >= 440) return { emoji: '🥇', label: 'Oro', badge: 'bg-amber-100 text-amber-800 border-amber-300' };
      if (pts >= 220) return { emoji: '🥈', label: 'Plata', badge: 'bg-slate-200 text-slate-800 border-slate-300' };
      return { emoji: '🥉', label: 'Bronce', badge: 'bg-orange-100 text-orange-800 border-orange-300' };
    }

    function formatDisplayName(name) {
      if (!appState.privacyMode) return name;
      const clean = String(name || '').trim();
      return clean.length <= 2 ? clean.toUpperCase() : clean.substring(0, 2).toUpperCase() + '.';
    }

    function updatePrivacyButton() {
      const txt = document.getElementById('privacy-btn-text');
      if (txt) {
        txt.textContent = appState.privacyMode ? 'Nombres: Iniciales' : 'Nombres: Completos';
      }
    }

    function togglePrivacyMode() {
      appState.privacyMode = !appState.privacyMode;
      updatePrivacyButton();
      saveState();
      renderAll();
    }

    function cycleDayCriterion(studentId, dayKey, critKey) {
      const s = appState.students.find(x => x.id === studentId);
      if (!s || !CRITERIA_CONFIG[critKey]) return;
      s.days = s.days || createEmptyDays();
      s.days[dayKey] = s.days[dayKey] || { deb: 0, est: 0, ord: 0 };
      const cur = Number(s.days[dayKey][critKey]) || 0;
      s.days[dayKey][critKey] = cur === 0 ? 1 : (cur === 1 ? -1 : 0);
      saveState();
      renderAll();
    }

    function changeExtraAdjust(studentId, delta) {
      const s = appState.students.find(x => x.id === studentId);
      if (!s) return;
      s.extraAdjust = (Number(s.extraAdjust) || 0) + Number(delta);
      saveState();
      renderAll();
    }

    function generateDefaultIcon() {
      try {
        const canvas = document.createElement('canvas');
        canvas.width = 192;
        canvas.height = 192;
        const ctx = canvas.getContext('2d');
        if (!ctx) return '';
        const grad = ctx.createLinearGradient(0, 0, 192, 192);
        grad.addColorStop(0, '#4f46e5');
        grad.addColorStop(1, '#2563eb');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, 192, 192);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 64px "Fredoka", sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('4t', 96, 98);
        return canvas.toDataURL('image/png');
      } catch (e) {
        return '';
      }
    }

    function applyMobileIcons(srcUrl) {
      const finalUrl = srcUrl || generateDefaultIcon();
      if (!finalUrl) return;
      const appleIcon = document.getElementById('mobile-apple-icon');
      const favIcon = document.getElementById('mobile-favicon-icon');
      if (appleIcon) appleIcon.href = finalUrl;
      if (favIcon) favIcon.href = finalUrl;
    }

    function renderLogo() {
      const container = document.getElementById('app-logo-container');
      const img = document.getElementById('app-logo-img');
      const icon = document.getElementById('app-logo-icon');
      applyMobileIcons(appState.logoDataUrl || '');
      if (!container || !img || !icon) return;
      if (appState.logoDataUrl) {
        img.src = appState.logoDataUrl;
        img.classList.remove('hidden');
        icon.classList.add('hidden');
        container.classList.remove('bg-gradient-to-br', 'from-indigo-600', 'to-blue-600', 'text-white');
        container.classList.add('bg-white');
      } else {
        img.src = '';
        img.classList.add('hidden');
        icon.classList.remove('hidden');
        container.classList.remove('bg-white');
        container.classList.add('bg-gradient-to-br', 'from-indigo-600', 'to-blue-600', 'text-white');
      }
    }

    function openLogoModal() {
      const urlInput = document.getElementById('logo-url-input');
      if (urlInput) {
        urlInput.value = (appState.logoDataUrl && appState.logoDataUrl.startsWith('http')) ? appState.logoDataUrl : '';
      }
      const modal = document.getElementById('logo-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLogoModal() {
      const modal = document.getElementById('logo-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function handleLogoUpload(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        const tempImg = new Image();
        tempImg.onload = function () {
          const canvas = document.createElement('canvas');
          const size = 192;
          canvas.width = size;
          canvas.height = size;
          const ctx = canvas.getContext('2d');
          const minSide = Math.min(tempImg.width, tempImg.height);
          const sx = (tempImg.width - minSide) / 2;
          const sy = (tempImg.height - minSide) / 2;
          ctx.drawImage(tempImg, sx, sy, minSide, minSide, 0, 0, size, size);
          appState.logoDataUrl = canvas.toDataURL('image/png');
          renderLogo();
          saveState();
          closeLogoModal();
          showToast('Foto del logo actualizada', 'positive');
        };
        tempImg.src = e.target.result;
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }

    function saveLogoUrl() {
      const url = document.getElementById('logo-url-input').value.trim();
      if (!url) {
        showToast('Pega un enlace válido o sube una foto', 'negative');
        return;
      }
      appState.logoDataUrl = url;
      renderLogo();
      saveState();
      closeLogoModal();
      showToast('Logo actualizado con enlace', 'positive');
    }

    function resetAppLogo() {
      appState.logoDataUrl = '';
      renderLogo();
      saveState();
      closeLogoModal();
      showToast('Logo restaurado', 'info');
    }

    function switchTab(tab) {
      appState.currentTab = ['daily', 'monthly', 'general'].includes(tab) ? tab : 'daily';
      ['daily', 'monthly', 'general'].forEach(t => {
        const viewEl = document.getElementById(`view-${t}`);
        const tabEl = document.getElementById(`tab-${t}`);
        if (viewEl) {
          if (t === appState.currentTab) viewEl.classList.remove('hidden');
          else viewEl.classList.add('hidden');
        }
        if (tabEl) {
          if (t === appState.currentTab) {
            tabEl.className = 'py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer bg-indigo-600 text-white shadow-2xs';
          } else {
            tabEl.className = 'py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer text-slate-700 hover:bg-white/80';
          }
        }
      });
      saveState();
      renderAll();
    }

    function escapeHtml(str) {
      const div = document.createElement('div');
      div.textContent = str;
      return div.innerHTML;
    }

    function renderDayAndCriteriaSubheaders(weekFilter) {
      const dayRow = document.getElementById('day-headers-row');
      const critRow = document.getElementById('criteria-subheaders-row');
      if (!dayRow || !critRow) return;
      dayRow.innerHTML = '';
      critRow.innerHTML = '';

      DAY_SLOTS.forEach(slot => {
        const hidden = (weekFilter !== 'all' && String(slot.week) !== String(weekFilter)) ? 'hidden' : '';

        const thDay = document.createElement('th');
        thDay.colSpan = 3;
        thDay.className = `py-0.5 px-0.5 border-r border-slate-600 bg-slate-700/90 text-center leading-tight ${hidden}`;
        thDay.textContent = slot.dayLabel;
        dayRow.appendChild(thDay);

        const thDeb = document.createElement('th');
        thDeb.className = `py-1 px-0.5 border-r border-slate-600/70 bg-slate-700 leading-tight w-[44px] min-w-[44px] ${hidden}`;
        thDeb.innerHTML = `<div class="text-[8px] font-bold text-emerald-200">Deb.</div>`;
        critRow.appendChild(thDeb);

        const thEst = document.createElement('th');
        thEst.className = `py-1 px-0.5 border-r border-slate-600/70 bg-slate-700 leading-tight w-[44px] min-w-[44px] ${hidden}`;
        thEst.innerHTML = `<div class="text-[8px] font-bold text-sky-200">Est.</div>`;
        critRow.appendChild(thEst);

        const thOrd = document.createElement('th');
        thOrd.className = `py-1 px-0.5 border-r border-slate-600 bg-slate-700/95 leading-tight w-[44px] min-w-[44px] ${hidden}`;
        thOrd.innerHTML = `<div class="text-[8px] font-bold text-violet-200">Ord.</div>`;
        critRow.appendChild(thOrd);
      });
    }

    function getCriterionStyle(val, critKey) {
      if (val === 1) return 'bg-emerald-600 text-white border-emerald-700 shadow-2xs';
      if (val === -1) return 'bg-rose-600 text-white border-rose-700 shadow-2xs';
      if (critKey === 'est') return 'bg-sky-50/90 hover:bg-sky-100 text-sky-900 border-sky-200';
      if (critKey === 'ord') return 'bg-violet-50/90 hover:bg-violet-100 text-violet-900 border-violet-200';
      return 'bg-emerald-50/90 hover:bg-emerald-100 text-emerald-900 border-emerald-200';
    }

    function renderAll() {
      renderDailyTable();
      renderMonthlyView();
      renderGeneralView();
    }

    function renderDailyTable() {
      const weekFilter = document.getElementById('week-filter').value;
      document.querySelectorAll('[data-week-col]').forEach(th => {
        const w = th.getAttribute('data-week-col');
        if (weekFilter === 'all' || weekFilter === w) th.classList.remove('hidden');
        else th.classList.add('hidden');
      });

      renderDayAndCriteriaSubheaders(weekFilter);
      const tbody = document.getElementById('daily-tbody');
      tbody.innerHTML = '';

      const emptyBanner = document.getElementById('empty-students-banner');
      if (emptyBanner) {
        if (appState.students.length === 0) emptyBanner.classList.remove('hidden');
        else emptyBanner.classList.add('hidden');
      }

      appState.students.forEach((student, idx) => {
        const m = getStudentMetrics(student);
        const lvl = getMonthlyLevel(m.monthlyPoints);
        const displayName = formatDisplayName(student.name);
        const tr = document.createElement('tr');
        tr.className = m.goalMet
          ? 'bg-emerald-50/45 hover:bg-emerald-100/45 transition-colors'
          : 'hover:bg-slate-50/80 transition-colors';

        let dayCellsHtml = '';
        DAY_SLOTS.forEach(slot => {
          const hiddenCls = (weekFilter === 'all' || weekFilter === String(slot.week)) ? '' : 'hidden';
          const cell = (student.days && student.days[slot.key]) || { deb: 0, est: 0, ord: 0 };

          ['deb', 'est', 'ord'].forEach((critKey, cIdx) => {
            const cfg = CRITERIA_CONFIG[critKey];
            const val = Number(cell[critKey]) || 0;
            const pts = cfg.pts;
            const text = val === 1 ? `+${pts}` : (val === -1 ? `−${pts}` : '0');
            const style = getCriterionStyle(val, critKey);
            const borderCls = cIdx === 2 ? 'border-r border-slate-200/80' : 'border-r border-slate-100';

            dayCellsHtml += `
              <td class="py-1 px-0.5 text-center ${borderCls} w-[44px] min-w-[44px] ${hiddenCls}">
                <button onclick="cycleDayCriterion('${student.id}', '${slot.key}', '${critKey}')"
                        title="${slot.shortHeader} · ${cfg.title}"
                        class="habit-btn w-9 h-7 rounded-md border font-display font-bold text-[10px] leading-none inline-flex items-center justify-center cursor-pointer ${style}">
                  ${text}
                </button>
              </td>
            `;
          });
        });

        tr.innerHTML = `
          <td class="sticky left-0 z-10 bg-white/95 px-2 py-1.5 font-bold text-slate-800 border-r border-slate-200 shadow-[3px_0_6px_-2px_rgba(0,0,0,0.08)]">
            <div class="flex items-center justify-between gap-1">
              <div class="flex items-center gap-1 flex-wrap leading-tight">
                <span class="text-[10px] font-extrabold text-slate-400">${idx + 1}.</span>
                <span class="text-xs">${escapeHtml(displayName)}</span>
                ${m.goalMet ? '<span class="text-[9px] px-1 py-0.2 rounded-full bg-emerald-500 text-white font-bold">130p</span>' : ''}
              </div>
              <span title="${lvl.label}" class="inline-flex items-center justify-center w-5 h-5 rounded-lg border text-xs shrink-0 ${lvl.badge}">
                ${lvl.emoji}
              </span>
            </div>
          </td>
          ${dayCellsHtml}
          <td class="py-1.5 px-1 text-center bg-amber-50/40 border-r border-amber-200">
            <div class="inline-flex items-center justify-center gap-0.5">
              <button onclick="changeExtraAdjust('${student.id}', -5)" title="Restar 5 a Extra / Racha"
                      class="habit-btn w-5 h-5 rounded bg-rose-100 hover:bg-rose-200 text-rose-700 border border-rose-200 font-bold text-[10px] flex items-center justify-center cursor-pointer">
                −5
              </button>
              <span class="min-w-[2.1rem] px-1 py-0.5 rounded-md font-display font-extrabold text-[11px] bg-white text-amber-900 border border-amber-200">
                ${m.extraAdjust >= 0 ? '+' + m.extraAdjust : m.extraAdjust}
              </span>
              <button onclick="changeExtraAdjust('${student.id}', 5)" title="Sumar 5 a Extra / Racha"
                      class="habit-btn w-5 h-5 rounded bg-emerald-100 hover:bg-emerald-200 text-emerald-700 border border-emerald-200 font-bold text-[10px] flex items-center justify-center cursor-pointer">
                +5
              </button>
            </div>
          </td>
          <td class="sticky right-0 z-10 py-1.5 px-1 text-center bg-indigo-50/95 border-l border-indigo-300 shadow-[-3px_0_6px_-2px_rgba(0,0,0,0.12)]">
            <span class="inline-block min-w-[2.6rem] px-1.5 py-0.5 rounded-lg font-display font-extrabold text-[11px] border ${m.goalMet ? 'bg-emerald-600 text-white border-emerald-700' : 'bg-white text-indigo-950 border-indigo-300'}">
              ${m.monthlyPoints}p
            </span>
          </td>
          <td class="py-1.5 px-1 text-center">
            <div class="inline-flex items-center gap-0.5">
              <button onclick="openEditModal('${student.id}')" title="Editar nombre"
                      class="p-1 rounded text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 transition cursor-pointer">
                <i class="fa-solid fa-pen text-[10px]"></i>
              </button>
              <button onclick="confirmDeleteStudent('${student.id}')" title="Eliminar alumno"
                      class="p-1 rounded text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition cursor-pointer">
                <i class="fa-solid fa-trash-can text-[10px]"></i>
              </button>
            </div>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function renderMonthlyView() {
      const ranked = appState.students
        .map(s => ({ student: s, m: getStudentMetrics(s) }))
        .sort((a, b) => b.m.monthlyPoints - a.m.monthlyPoints || b.m.generalPoints - a.m.generalPoints || a.student.name.localeCompare(b.student.name, 'es'));

      const podiumEl = document.getElementById('monthly-podium');
      podiumEl.innerHTML = '';
      const slots = [
        { idx: 1, medal: '🥈', title: '2.º Puesto', order: 'order-2 md:order-1', h: 'md:min-h-[145px]', cls: 'bg-white/10 border-slate-300/40' },
        { idx: 0, medal: '🥇', title: '1.er Puesto', order: 'order-1 md:order-2', h: 'md:min-h-[175px]', cls: 'bg-amber-400/20 border-amber-400 ring-2 ring-amber-400/40' },
        { idx: 2, medal: '🥉', title: '3.er Puesto', order: 'order-3 md:order-3', h: 'md:min-h-[135px]', cls: 'bg-white/10 border-orange-400/40' }
      ];

      slots.forEach(slot => {
        const item = ranked[slot.idx];
        const card = document.createElement('div');
        card.className = `${slot.order} ${slot.h} ${slot.cls} rounded-2xl border p-3.5 flex flex-col items-center justify-between text-center`;
        if (item && item.m.monthlyPoints > 0) {
          const lvl = getMonthlyLevel(item.m.monthlyPoints);
          card.innerHTML = `
            <div>
              <div class="text-3xl mb-0.5">${slot.medal}</div>
              <span class="px-2 py-0.5 rounded-full bg-white/15 text-[10px] font-bold uppercase">${slot.title}</span>
            </div>
            <div class="my-1.5">
              <div class="font-display text-lg font-bold text-white">${escapeHtml(formatDisplayName(item.student.name))}</div>
              <div class="text-[11px] text-indigo-100">${lvl.emoji} ${lvl.label}</div>
            </div>
            <div class="font-display text-xl font-extrabold text-amber-300">${item.m.monthlyPoints} <span class="text-xs font-sans text-indigo-100">p</span></div>
          `;
        } else {
          card.innerHTML = `
            <div class="opacity-60">
              <div class="text-2xl mb-0.5">${slot.medal}</div>
              <span class="px-2 py-0.5 rounded-full bg-white/10 text-[10px] font-bold">${slot.title}</span>
            </div>
            <div class="my-2 text-xs text-indigo-100 opacity-70">Puesto disponible</div>
            <div class="font-display text-sm font-bold text-indigo-100 opacity-60">0 p</div>
          `;
        }
        podiumEl.appendChild(card);
      });

      const tbody = document.getElementById('monthly-ranking-tbody');
      tbody.innerHTML = '';
      ranked.forEach((item, index) => {
        const rank = index + 1;
        const { student, m } = item;
        const lvl = getMonthlyLevel(m.monthlyPoints);
        const pctMax = Math.min(100, Math.round((m.monthlyPoints / MONTHLY_MAX) * 100));
        const pctGoal = Math.min(100, Math.round((m.monthlyPoints / MONTHLY_GOAL) * 100));
        let badge = `<span class="font-display font-bold text-slate-500">${rank}.º</span>`;
        if (m.monthlyPoints > 0) {
          if (rank === 1) badge = '<span class="text-lg">🥇</span>';
          else if (rank === 2) badge = '<span class="text-lg">🥈</span>';
          else if (rank === 3) badge = '<span class="text-lg">🥉</span>';
        }
        const tr = document.createElement('tr');
        tr.className = 'hover:bg-slate-50 transition-colors';
        tr.innerHTML = `
          <td class="py-2.5 px-3 text-center">${badge}</td>
          <td class="py-2.5 px-3 font-bold text-slate-800">${escapeHtml(formatDisplayName(student.name))}</td>
          <td class="py-2.5 px-3 text-center text-xs font-bold">
            <span class="px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-800">Deb:${m.debPoints >= 0 ? '+' + m.debPoints : m.debPoints}p</span>
            <span class="px-1.5 py-0.5 rounded ml-1 bg-sky-100 text-sky-800">Est:${m.estPoints >= 0 ? '+' + m.estPoints : m.estPoints}p</span>
            <span class="px-1.5 py-0.5 rounded ml-1 bg-violet-100 text-violet-800">Ord:${m.ordPoints >= 0 ? '+' + m.ordPoints : m.ordPoints}p</span>
          </td>
          <td class="py-2.5 px-3">
            <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs font-bold border ${lvl.badge}">
              ${lvl.emoji} ${lvl.label}
            </span>
          </td>
          <td class="py-2.5 px-3">
            <div class="flex items-center gap-2">
              <div class="relative flex-1 h-3 bg-slate-100 rounded-full overflow-hidden border border-slate-200">
                <div class="h-full progress-fill ${lvl.bar}" style="width: ${pctMax}%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">${pctGoal}%</span>
            </div>
          </td>
          <td class="py-2.5 px-4 text-right">
            <span class="font-display font-extrabold text-base ${m.goalMet ? 'text-emerald-600' : 'text-slate-800'}">${m.monthlyPoints}</span>
            <span class="text-xs text-slate-400 font-semibold">/ ${MONTHLY_GOAL}p mín.</span>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function renderGeneralView() {
      const ranked = appState.students
        .map(s => ({ student: s, m: getStudentMetrics(s) }))
        .sort((a, b) => b.m.generalPoints - a.m.generalPoints || b.m.monthlyPoints - a.m.monthlyPoints || a.student.name.localeCompare(b.student.name, 'es'));

      const podiumEl = document.getElementById('general-podium');
      podiumEl.innerHTML = '';
      const slots = [
        { idx: 1, medal: '🥈', title: '2.º General', order: 'order-2 md:order-1', h: 'md:min-h-[145px]', cls: 'bg-white/10 border-slate-300/40' },
        { idx: 0, medal: '👑', title: '1.º General', order: 'order-1 md:order-2', h: 'md:min-h-[175px]', cls: 'bg-purple-400/20 border-purple-400 ring-2 ring-purple-400/50' },
        { idx: 2, medal: '🥉', title: '3.er General', order: 'order-3 md:order-3', h: 'md:min-h-[135px]', cls: 'bg-white/10 border-orange-400/40' }
      ];

      slots.forEach(slot => {
        const item = ranked[slot.idx];
        const card = document.createElement('div');
        card.className = `${slot.order} ${slot.h} ${slot.cls} rounded-2xl border p-3.5 flex flex-col items-center justify-between text-center`;
        if (item && item.m.generalPoints > 0) {
          const league = getGeneralLeague(item.m.generalPoints);
          card.innerHTML = `
            <div>
              <div class="text-3xl mb-0.5">${slot.medal}</div>
              <span class="px-2 py-0.5 rounded-full bg-white/15 text-[10px] font-bold uppercase">${slot.title}</span>
            </div>
            <div class="my-1.5">
              <div class="font-display text-lg font-bold text-white">${escapeHtml(formatDisplayName(item.student.name))}</div>
              <div class="text-[11px] text-purple-200">${league.emoji} ${league.label}</div>
            </div>
            <div class="font-display text-xl font-extrabold text-amber-300">${item.m.generalPoints} <span class="text-xs font-sans text-purple-200">p</span></div>
          `;
        } else {
          card.innerHTML = `
            <div class="opacity-60">
              <div class="text-2xl mb-0.5">${slot.medal}</div>
              <span class="px-2 py-0.5 rounded-full bg-white/10 text-[10px] font-bold">${slot.title}</span>
            </div>
            <div class="my-2 text-xs text-purple-200 opacity-70">Puesto disponible</div>
            <div class="font-display text-sm font-bold text-purple-200 opacity-60">0 p</div>
          `;
        }
        podiumEl.appendChild(card);
      });

      const tbody = document.getElementById('general-ranking-tbody');
      tbody.innerHTML = '';
      ranked.forEach((item, index) => {
        const rank = index + 1;
        const { student, m } = item;
        const league = getGeneralLeague(m.generalPoints);
        let badge = `<span class="font-display font-bold text-slate-500">${rank}.º</span>`;
        if (m.generalPoints > 0) {
          if (rank === 1) badge = '<span class="text-lg">👑</span>';
          else if (rank === 2) badge = '<span class="text-lg">🥈</span>';
          else if (rank === 3) badge = '<span class="text-lg">🥉</span>';
        }
        const tr = document.createElement('tr');
        tr.className = 'hover:bg-slate-50 transition-colors';
        tr.innerHTML = `
          <td class="py-2.5 px-3 text-center">${badge}</td>
          <td class="py-2.5 px-3 font-bold text-slate-800">${escapeHtml(formatDisplayName(student.name))}</td>
          <td class="py-2.5 px-3">
            <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs font-bold border ${league.badge}">
              ${league.emoji} ${league.label}
            </span>
          </td>
          <td class="py-2.5 px-3 text-center font-semibold text-slate-500">${student.pastGeneralPoints || 0} p</td>
          <td class="py-2.5 px-3 text-center font-semibold text-emerald-600">+${m.monthlyPoints} p</td>
          <td class="py-2.5 px-4 text-right">
            <span class="font-display font-extrabold text-base text-purple-700">${m.generalPoints}</span>
            <span class="text-xs text-slate-400 font-semibold">p</span>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function openConfirmModal({ title, desc, confirmText, confirmCls, onConfirm }) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-desc').textContent = desc;
      const btn = document.getElementById('modal-confirm-btn');
      btn.textContent = confirmText;
      btn.className = `px-3.5 py-2 rounded-xl text-white text-xs font-bold shadow-2xs cursor-pointer ${confirmCls}`;
      confirmCallback = onConfirm;
      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirmModal() {
      const modal = document.getElementById('confirm-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      confirmCallback = null;
    }

    document.getElementById('modal-confirm-btn').addEventListener('click', () => {
      if (confirmCallback) confirmCallback();
      closeConfirmModal();
    });

    function confirmCloseMonth() {
      openConfirmModal({
        title: '¿Cerrar mes en 4t?',
        desc: 'Los puntos del mes se sumarán a la Clasificación General y las casillas de lunes a viernes volverán a 0.',
        confirmText: 'Sí, nuevo mes',
        confirmCls: 'bg-amber-500 hover:bg-amber-600',
        onConfirm: () => {
          appState.students.forEach(s => {
            const m = getStudentMetrics(s);
            s.pastGeneralPoints = m.generalPoints;
            s.days = createEmptyDays();
            s.extraAdjust = 0;
          });
          saveState();
          renderAll();
          showToast('Nuevo mes iniciado en 4t', 'positive');
        }
      });
    }

    function confirmResetAll() {
      openConfirmModal({
        title: '¿Reiniciar todo en 4t?',
        desc: 'Se pondrán a 0 los puntos del mes y los acumulados generales de 4t.',
        confirmText: 'Sí, poner a 0',
        confirmCls: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => {
          appState.students.forEach(s => {
            s.pastGeneralPoints = 0;
            s.days = createEmptyDays();
            s.extraAdjust = 0;
          });
          saveState();
          renderAll();
          showToast('Marcadores reiniciados a 0 en 4t', 'info');
        }
      });
    }

    function openAddModal() {
      document.getElementById('bulk-names-textarea').value = '';
      const modal = document.getElementById('add-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('bulk-names-textarea').focus(), 50);
    }

    function closeAddModal() {
      const modal = document.getElementById('add-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function handleBulkAdd() {
      const raw = document.getElementById('bulk-names-textarea').value;
      const sortAlpha = document.getElementById('sort-alpha-checkbox').checked;
      const names = raw.split(/[\n,]+/).map(n => n.trim()).filter(Boolean);
      if (!names.length) {
        showToast('Escribe al menos un nombre', 'negative');
        return;
      }
      names.forEach((n, i) => appState.students.push(createStudent(n, i)));
      if (sortAlpha) {
        appState.students.sort((a, b) => a.name.localeCompare(b.name, 'es', { sensitivity: 'base' }));
      }
      saveState();
      renderAll();
      closeAddModal();
      showToast(`Añadido(s) ${names.length} alumno(s) a 4t`, 'positive');
    }

    function handleQuickAdd() {
      const input = document.getElementById('quick-name-input');
      const name = input.value.trim();
      if (!name) return;
      appState.students.push(createStudent(name));
      input.value = '';
      saveState();
      renderAll();
      showToast(`${name} añadido a 4t`, 'positive');
    }

    function openEditModal(id) {
      const s = appState.students.find(x => x.id === id);
      if (!s) return;
      document.getElementById('edit-student-id').value = id;
      document.getElementById('edit-student-input').value = s.name;
      const modal = document.getElementById('edit-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('edit-student-input').focus(), 50);
    }

    function closeEditModal() {
      const modal = document.getElementById('edit-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function saveEditStudent() {
      const id = document.getElementById('edit-student-id').value;
      const newName = document.getElementById('edit-student-input').value.trim();
      if (!newName) return;
      const s = appState.students.find(x => x.id === id);
      if (s) {
        s.name = newName;
        saveState();
        renderAll();
        showToast('Nombre actualizado', 'info');
      }
      closeEditModal();
    }

    function confirmDeleteStudent(id) {
      const s = appState.students.find(x => x.id === id);
      if (!s) return;
      openConfirmModal({
        title: `¿Eliminar a ${s.name}?`,
        desc: 'Se eliminará este alumno y sus puntos de 4t.',
        confirmText: 'Eliminar',
        confirmCls: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => {
          appState.students = appState.students.filter(x => x.id !== id);
          saveState();
          renderAll();
          showToast(`${s.name} eliminado`, 'info');
        }
      });
    }

    function exportCSV() {
      let csv = '\uFEFF';
      csv += 'Grupo;Bloque;Alumno/a;Deberes;Estudio;Orden y limpieza;Extra / Racha;Total Mes;Total General\n';
      appState.students.forEach(s => {
        const m = getStudentMetrics(s);
        csv += [
          '"4t"',
          `"${String(appState.blockLabel || '').replace(/"/g, '""')}"`,
          `"${s.name.replace(/"/g, '""')}"`,
          m.debPoints,
          m.estPoints,
          m.ordPoints,
          m.extraAdjust,
          m.monthlyPoints,
          m.generalPoints
        ].join(';') + '\n';
      });
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'liga_4t_lv.csv';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('CSV descargado', 'positive');
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const toast = document.createElement('div');
      const cls = type === 'positive'
        ? 'bg-emerald-600 text-white'
        : (type === 'negative' ? 'bg-rose-600 text-white' : 'bg-slate-800 text-white');
      toast.className = `${cls} px-3.5 py-2 rounded-xl shadow-lg text-xs font-bold animate-pop pointer-events-auto`;
      toast.textContent = message;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.25s ease';
        setTimeout(() => toast.remove(), 260);
      }, 2400);
    }

    window.onload = function () {
      loadState();
      const blockInput = document.getElementById('block-label-input');
      if (blockInput) {
        blockInput.value = appState.blockLabel || 'Diciembre · Semanas 4t (L–V)';
        blockInput.addEventListener('change', (e) => {
          appState.blockLabel = e.target.value.trim() || 'Diciembre · Semanas 4t (L–V)';
          saveState();
        });
      }
      renderLogo();
      updatePrivacyButton();
      switchTab(appState.currentTab || 'daily');
    };
  </script>
</body>
</html>
