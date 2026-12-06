<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PAE</title>
  <meta property="og:title" content="PAE" />
  <meta name="twitter:title" content="PAE" />
  <meta property="og:description" content="Seguiment mensual i classificació PAE 5è i 6è" />
  <link id="mobile-apple-icon" rel="apple-touch-icon" sizes="180x180" href="" />
  <link id="mobile-favicon-icon" rel="icon" type="image/png" sizes="192x192" href="" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.2/dist/confetti.browser.min.js"></script>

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

  <!-- Cabecera Principal Compacta -->
  <header class="bg-white/95 backdrop-blur-md border-b border-slate-200 sticky top-0 z-30 shadow-2xs">
    <div class="max-w-7xl mx-auto px-2.5 sm:px-6 lg:px-8 py-2.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2.5">

        <!-- Marca, Selector de Grupo (5è / 6è) y Mes Editable -->
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2.5">
            <input type="file" id="logo-file-input" accept="image/*" class="hidden" onchange="handleLogoUpload(event)" />
            <button type="button" onclick="openLogoModal()" id="app-logo-container"
                    title="Haz clic para poner o cambiar la foto del logo"
                    class="group relative w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-emerald-600 to-teal-600 text-white flex items-center justify-center text-base sm:text-lg shadow-xs shrink-0 overflow-hidden border border-slate-200/80 hover:ring-2 hover:ring-emerald-400 transition cursor-pointer">
              <img id="app-logo-img" src="" alt="Logo Liga PAE" class="hidden w-full h-full object-cover" />
              <i id="app-logo-icon" class="fa-solid fa-futbol"></i>
              <span class="absolute inset-0 bg-slate-900/45 text-white text-[9px] font-bold opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                <i class="fa-solid fa-camera"></i>
              </span>
            </button>

            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <h1 class="font-display text-lg sm:text-xl font-bold text-slate-900 tracking-tight leading-none">
                  Liga PAE
                </h1>
                <!-- Selector 5è / 6è con bloqueo temporal de sincronización al cambiar -->
                <div class="inline-flex rounded-lg bg-slate-100 p-0.5 border border-slate-200">
                  <button type="button" id="btn-group-5e" onclick="switchGroup('5e')"
                          class="px-2 py-0.5 rounded-md text-[11px] font-display font-bold transition cursor-pointer text-slate-600 hover:text-slate-900">
                    PAE 5è
                  </button>
                  <button type="button" id="btn-group-6e" onclick="switchGroup('6e')"
                          class="px-2 py-0.5 rounded-md text-[11px] font-display font-bold transition cursor-pointer bg-emerald-600 text-white shadow-2xs">
                    PAE 6è
                  </button>
                </div>
              </div>
              <div class="flex items-center gap-1 mt-1">
                <i class="fa-regular fa-calendar text-slate-400 text-[11px]"></i>
                <input type="text" id="block-label-input" value="Diciembre · 5 Semanas PAE (L / X)"
                       title="Haz clic para cambiar el nombre del mes o bloque"
                       class="text-[11px] sm:text-xs font-medium text-slate-600 bg-slate-100 hover:bg-slate-200/70 focus:bg-white focus:ring-2 focus:ring-emerald-500 rounded-md px-1.5 py-0.5 outline-none transition w-44 sm:w-56" />
              </div>
            </div>
          </div>

          <button onclick="toggleSound()" id="btn-sound-mobile" title="Activar o silenciar sonidos"
                  class="lg:hidden p-2 rounded-lg border border-slate-200 bg-white text-slate-600 hover:bg-slate-50 transition cursor-pointer">
            <i id="sound-icon-mobile" class="fa-solid fa-volume-high text-xs"></i>
          </button>
        </div>

        <!-- Utilidades Compactas -->
        <div class="flex flex-wrap items-center gap-1.5">
          <button onclick="togglePrivacyMode()" id="btn-privacy"
                  title="Mostrar solo las 2 primeras letras de cada nombre"
                  class="px-2.5 py-1.5 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-[11px] font-semibold transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-user-secret text-slate-500"></i>
            <span id="privacy-btn-text">Nombres / Iniciales</span>
          </button>

          <button onclick="openAddModal()"
                  class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-[11px] font-semibold shadow-2xs transition flex items-center gap-1 cursor-pointer">
            <i class="fa-solid fa-user-plus"></i>
            <span>Añadir alumnos</span>
          </button>

          <button onclick="toggleSound()" id="btn-sound" title="Activar o silenciar sonidos"
                  class="hidden lg:inline-flex p-1.5 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-600 transition cursor-pointer">
            <i id="sound-icon" class="fa-solid fa-volume-high text-xs"></i>
          </button>
        </div>
      </div>

      <!-- Pestañas de Navegación Compactas -->
      <nav aria-label="Vistas de la Liga PAE" class="grid grid-cols-3 gap-1 bg-slate-100 p-1 rounded-xl border border-slate-200/80 mt-2.5">
        <button id="tab-daily" onclick="switchTab('daily')"
                class="py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer bg-emerald-600 text-white shadow-2xs">
          <i class="fa-solid fa-table-cells"></i>
          <span>Registro Mensual</span>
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
  <main class="max-w-[1600px] mx-auto px-2 sm:px-5 lg:px-7 py-3.5 flex-1 w-full">

    <!-- VISTA 1: REGISTRO MENSUAL -->
    <section id="view-daily" class="space-y-3">
      <div class="bg-white rounded-2xl border border-slate-200 p-2.5 sm:p-3 shadow-2xs flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-1.5 text-[11px] font-bold">
          <span class="text-slate-700 flex items-center gap-1 mr-0.5">
            <i class="fa-solid fa-palette text-emerald-600"></i> Leyenda:
          </span>
          <span class="px-2 py-0.5 rounded-lg bg-emerald-50 text-emerald-900 border border-emerald-200">
            <strong class="px-1 rounded bg-emerald-600 text-white mr-1">Trab.</strong> Trabajar: +10 / −10 (1 toque = +10 · 2 toques = −10 · 3 = 0)
          </span>
          <span class="px-2 py-0.5 rounded-lg bg-sky-50 text-sky-900 border border-sky-200">
            <strong class="px-1 rounded bg-sky-600 text-white mr-1">Comp.</strong> Comportamiento: botones −5 y +5
          </span>
          <span class="px-2 py-0.5 rounded-lg bg-amber-50 text-amber-900 border border-amber-200">
            <strong class="px-1 rounded bg-amber-600 text-white mr-1">Extra</strong> Extra / Racha: botones −5 y +5
          </span>
        </div>

        <div class="flex flex-wrap items-center gap-1.5">
          <select id="week-filter" onchange="renderDailyTable()"
                  class="px-2 py-1.5 rounded-lg border border-slate-200 bg-slate-50 text-slate-700 text-[11px] font-bold outline-none focus:ring-2 focus:ring-emerald-500 cursor-pointer">
            <option value="all">Todas las semanas (S1–S5)</option>
            <option value="1">Semana 1</option>
            <option value="2">Semana 2</option>
            <option value="3">Semana 3</option>
            <option value="4">Semana 4</option>
            <option value="5">Semana 5</option>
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
                <th rowspan="2" class="sticky left-0 z-20 bg-slate-900 text-left px-2 sm:px-2.5 py-2 min-w-[104px] sm:min-w-[155px] border-r border-slate-700 shadow-[4px_0_8px_-2px_rgba(0,0,0,0.25)]">
                  Alumno/a (<span id="tableHeaderGroup">PAE 6è</span>)
                </th>
                <th colspan="4" data-week-col="1" class="py-1 px-1 border-r border-slate-600 bg-blue-900/95">Sem 1</th>
                <th colspan="4" data-week-col="2" class="py-1 px-1 border-r border-slate-600 bg-indigo-900/95">Sem 2</th>
                <th colspan="4" data-week-col="3" class="py-1 px-1 border-r border-slate-600 bg-violet-900/95">Sem 3</th>
                <th colspan="4" data-week-col="4" class="py-1 px-1 border-r border-slate-600 bg-teal-900/95">Sem 4</th>
                <th colspan="4" data-week-col="5" class="py-1 px-1 border-r border-slate-600 bg-cyan-900/95">Sem 5</th>
                <th rowspan="2" class="px-1.5 py-1 bg-amber-600 text-white min-w-[96px] border-r border-amber-500 text-[10px] leading-tight">
                  Extra / Racha<br><span class="text-[9px] font-sans font-normal text-amber-100">(−5 / +5)</span>
                </th>
                <th rowspan="2" class="sticky right-0 z-20 px-1.5 py-1 bg-emerald-700 text-white min-w-[78px] sm:min-w-[92px] border-l border-emerald-800 shadow-[-3px_0_6px_-2px_rgba(0,0,0,0.25)] text-[10px] leading-tight">
                  Total Mes<br><span class="text-[9px] font-sans font-normal text-emerald-100">(Fijo)</span>
                </th>
                <th rowspan="2" class="px-1.5 py-1 bg-slate-800 text-slate-300 w-12 text-[10px]">Edit</th>
              </tr>
              <tr id="session-subheaders-row" class="bg-slate-700 text-slate-100 text-[9px] font-semibold"></tr>
            </thead>
            <tbody id="daily-tbody" class="divide-y divide-slate-200 text-xs sm:text-sm"></tbody>
          </table>
        </div>

        <div class="bg-slate-50 border-t border-slate-200 px-3 py-2 flex flex-col sm:flex-row items-center justify-between gap-2">
          <div class="flex items-center gap-1.5 w-full sm:w-auto">
            <input type="text" id="quick-name-input" placeholder="Añadir alumno nuevo..."
                   onkeypress="if(event.key === 'Enter') handleQuickAdd()"
                   class="px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:ring-2 focus:ring-emerald-500 outline-none bg-white flex-1 sm:w-48" />
            <button onclick="handleQuickAdd()"
                    class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold transition cursor-pointer">
              + Añadir
            </button>
          </div>

          <button onclick="exportCSV()"
                  class="px-3 py-1.5 rounded-lg border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-file-csv"></i>
            <span>Exportar Excel (CSV)</span>
          </button>
        </div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 p-3 shadow-2xs">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2 pb-2 border-b border-slate-100 text-xs">
          <span class="font-display font-bold text-slate-800">
            <i class="fa-solid fa-bullseye text-emerald-600 mr-1"></i> Niveles Mensuales PAE (Objetivo: 130 p · Máx: 150 p)
          </span>
          <span class="text-[11px] text-slate-500">10 sesiones PAE: L y X · Total Mes: fijo</span>
        </div>
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-2 text-[11px]">
          <div class="flex items-center gap-2 p-2 rounded-xl bg-slate-50 border border-slate-200">
            <span class="text-lg">🌱</span>
            <div>
              <div class="font-bold text-slate-800">Inicial (0–59 p)</div>
              <div class="text-slate-500">Empezando el mes</div>
            </div>
          </div>
          <div class="flex items-center gap-2 p-2 rounded-xl bg-sky-50/70 border border-sky-200">
            <span class="text-lg">🧭</span>
            <div>
              <div class="font-bold text-sky-900">En camino (60–129 p)</div>
              <div class="text-sky-700">Acercándose a 130 p</div>
            </div>
          </div>
          <div class="flex items-center gap-2 p-2 rounded-xl bg-emerald-50/70 border border-emerald-200">
            <span class="text-lg">🎯</span>
            <div>
              <div class="font-bold text-emerald-900">Meta 130p (130–144 p)</div>
              <div class="text-emerald-700">Objetivo mensual logrado</div>
            </div>
          </div>
          <div class="flex items-center gap-2 p-2 rounded-xl bg-amber-50/70 border border-amber-200">
            <span class="text-lg">⭐</span>
            <div>
              <div class="font-bold text-amber-900">Estrella PAE (145–150 p)</div>
              <div class="text-amber-700">Mes excelente</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- VISTA 2: CLASIFICACIÓN DEL MES -->
    <section id="view-monthly" class="hidden space-y-4">
      <div class="bg-white rounded-2xl border border-slate-200 p-3 shadow-2xs flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-2">
          <button onclick="switchTab('daily')"
                  class="px-3.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-arrow-left text-emerald-600"></i>
            <span>Volver al Registro Mensual</span>
          </button>
          <a href="https://la-liga-del-estudio.web.app/" target="_blank" rel="noopener noreferrer"
             class="px-3 py-1.5 rounded-lg border border-sky-200 bg-sky-50 hover:bg-sky-100 text-sky-800 text-xs font-bold transition flex items-center gap-1.5">
            <i class="fa-solid fa-link"></i>
            <span>la-liga-del-estudio.web.app</span>
          </a>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="exportCSV()"
                  class="px-3 py-1.5 rounded-lg border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-bold transition flex items-center gap-1 cursor-pointer">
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

      <div class="bg-gradient-to-br from-slate-900 via-emerald-950 to-teal-900 rounded-2xl p-5 text-white shadow-md">
        <div class="text-center mb-4">
          <span class="inline-block px-2.5 py-0.5 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/30 text-[11px] font-bold uppercase tracking-wider mb-1">
            Podio Mensual · <span id="monthlyPodioGroup">PAE 6è</span>
          </span>
          <h2 class="font-display text-xl sm:text-2xl font-bold">Campeones del Mes PAE</h2>
          <p class="text-xs text-emerald-100 mt-0.5">Objetivo mensual: 130 puntos · Máximo mensual: 150 puntos</p>
        </div>
        <div id="monthly-podium" class="grid grid-cols-1 md:grid-cols-3 gap-3 items-end max-w-4xl mx-auto"></div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
          <h3 class="font-display text-base font-bold text-slate-800">Clasificación Mensual Completa</h3>
          <span class="text-xs font-semibold text-slate-500">Meta: 130 p</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/70 text-slate-600 text-[11px] uppercase tracking-wider border-b border-slate-200">
                <th class="py-2.5 px-3 font-bold w-16 text-center">Puesto</th>
                <th class="py-2.5 px-3 font-bold">Alumno / a</th>
                <th class="py-2.5 px-3 font-bold text-center">Sesiones (trab / comp)</th>
                <th class="py-2.5 px-3 font-bold">Nivel Mes</th>
                <th class="py-2.5 px-3 font-bold min-w-[170px]">Progreso (130 p)</th>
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
        <div class="flex flex-wrap items-center gap-2">
          <button onclick="switchTab('daily')"
                  class="px-3.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-arrow-left text-emerald-600"></i>
            <span>Volver al Registro Mensual</span>
          </button>
          <a href="https://la-liga-del-estudio.web.app/" target="_blank" rel="noopener noreferrer"
             class="px-3 py-1.5 rounded-lg border border-sky-200 bg-sky-50 hover:bg-sky-100 text-sky-800 text-xs font-bold transition flex items-center gap-1.5">
            <i class="fa-solid fa-link"></i>
            <span>la-liga-del-estudio.web.app</span>
          </a>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="exportCSV()"
                  class="px-3 py-1.5 rounded-lg border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-bold transition flex items-center gap-1 cursor-pointer">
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
            Liga Acumulada PAE · <span id="generalPodioGroup">PAE 6è</span>
          </span>
          <h2 class="font-display text-xl sm:text-2xl font-bold">Clasificación General Acumulada</h2>
          <p class="text-xs text-indigo-200 mt-0.5">Suma los meses anteriores + el mes actual</p>
        </div>
        <div id="general-podium" class="grid grid-cols-1 md:grid-cols-3 gap-3 items-end max-w-4xl mx-auto"></div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
          <h3 class="font-display text-base font-bold text-slate-800">Ranking General del Curso</h3>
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

  <footer class="max-w-7xl mx-auto px-4 py-3 text-center text-[11px] text-slate-400 flex items-center justify-center gap-2">
    <span>Guardado automático activo entre móvil y ordenador</span>
    <span>·</span>
    <span id="firebase-status-badge" class="inline-flex items-center gap-1 text-emerald-600/90 font-medium select-none">
      <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
      <span id="firebase-status-label">Conectando...</span>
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
        <button id="modal-confirm-btn" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-2xs cursor-pointer">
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
          <div class="w-8 h-8 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center text-sm">
            <i class="fa-solid fa-user-plus"></i>
          </div>
          <div>
            <h3 class="font-display text-base font-bold text-slate-900">Añadir alumnos (<span id="addModalGroupLabel">PAE 6è</span>)</h3>
            <p class="text-[11px] text-slate-500">Uno por línea o separados por comas</p>
          </div>
        </div>
        <button onclick="closeAddModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <textarea id="bulk-names-textarea" rows="5" placeholder="Ej. Sofía&#10;Mateo&#10;Valeria"
                class="w-full p-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none text-xs sm:text-sm text-slate-700 mb-3"></textarea>
      <label class="flex items-center gap-2 text-xs font-semibold text-slate-600 mb-4 cursor-pointer">
        <input type="checkbox" id="sort-alpha-checkbox" class="rounded border-slate-300 text-emerald-600 focus:ring-emerald-500" />
        <span>Ordenar lista alfabéticamente (A–Z)</span>
      </label>
      <div class="flex justify-end gap-2">
        <button onclick="closeAddModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
          Cancelar
        </button>
        <button onclick="handleBulkAdd()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-2xs cursor-pointer">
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
             class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none text-sm font-semibold text-slate-800 mb-4" />
      <div class="flex justify-end gap-2">
        <button onclick="closeEditModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold cursor-pointer">
          Cancelar
        </button>
        <button onclick="saveEditStudent()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-2xs cursor-pointer">
          Guardar
        </button>
      </div>
    </div>
  </div>

  <!-- Modal Logo -->
  <div id="logo-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl border border-slate-200 animate-pop">
      <div class="flex items-center justify-between mb-3">
        <h3 class="font-display text-base font-bold text-slate-900">Foto del Logo</h3>
        <button onclick="closeLogoModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="space-y-3 text-xs text-slate-600">
        <button type="button" onclick="document.getElementById('logo-file-input').click()"
                class="w-full py-2.5 px-3 rounded-xl border-2 border-dashed border-emerald-300 bg-emerald-50/60 hover:bg-emerald-100/70 text-emerald-800 font-bold transition flex items-center justify-center gap-2 cursor-pointer">
          <i class="fa-solid fa-upload"></i>
          <span>Elegir foto desde mi dispositivo</span>
        </button>
        <div>
          <label class="block font-bold text-slate-700 mb-1">O pegar enlace de imagen</label>
          <input type="url" id="logo-url-input" placeholder="https://ejemplo.com/logo.png"
                 class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none text-xs text-slate-800" />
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
          <button type="button" onclick="saveLogoUrl()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-xs cursor-pointer">
            Guardar enlace
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Contenedor Firebase -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyB6iMPSIVk9-6q5gyVR_3g-tBxoLzyWfMw",
      authDomain: "la-liga-del-estudio.firebaseapp.com",
      projectId: "la-liga-del-estudio",
      storageBucket: "la-liga-del-estudio.firebasestorage.app",
      messagingSenderId: "245177501637",
      appId: "1:245177501637:web:09ba677b90e4ac79a2edac",
      measurementId: "G-CL6PXX9DN8"
    };

    const DOC_ID = "aula_MariAyKankeL10_pae_5e_6e";
    const FALLBACK_STORAGE_KEY = "liga_pae_5e_6e_v1";
    const fbApp = initializeApp(firebaseConfig);
    const fbAuth = getAuth(fbApp);
    const fbDb = getFirestore(fbApp);

    let fbUser = null;
    let fbUnsubscribe = null;
    let fbWriteTimer = null;
    let lastRemoteHash = "";

    function getDocRef() {
      return doc(fbDb, "artifacts", "la-liga-del-estudio", "public", "data", "clases", DOC_ID);
    }

    function getActiveStorageKey() {
      return typeof STORAGE_KEY === "string" ? STORAGE_KEY : FALLBACK_STORAGE_KEY;
    }

    function getCurrentAppState() {
      if (typeof appState !== "undefined" && appState) {
        return appState;
      }
      if (window.__paeAppState) {
        return window.__paeAppState;
      }
      try {
        const raw = localStorage.getItem(getActiveStorageKey());
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && parsed.groups) {
            window.__paeAppState = parsed;
            return parsed;
          }
        }
      } catch (e) {
        console.warn("No se pudo leer appState desde localStorage:", e);
      }
      return null;
    }

    function setCurrentAppState(nextState) {
      window.__paeAppState = nextState;
      if (typeof appState !== "undefined") {
        appState = nextState;
      }
    }

    function updateFirebaseBadge(text, ok) {
      const badge = document.getElementById("firebase-status-badge");
      const label = document.getElementById("firebase-status-label");
      if (!badge || !label) return;
      label.textContent = text;
      badge.className = ok
        ? "inline-flex items-center gap-1 text-emerald-600/90 font-medium select-none"
        : "inline-flex items-center gap-1 text-amber-600/90 font-medium select-none";
    }

    window.pushStateToFirebase = async function () {
      const stateRef = getCurrentAppState();
      if (!fbUser || !stateRef) return false;
      try {
        const payload = {
          updatedAt: Date.now(),
          logoDataUrl: stateRef.logoDataUrl || "",
          privacyMode: !!stateRef.privacyMode,
          soundEnabled: stateRef.soundEnabled !== undefined ? stateRef.soundEnabled : true,
          groups: stateRef.groups
        };
        lastRemoteHash = JSON.stringify(payload.groups) + "|" + (payload.logoDataUrl || "");
        await setDoc(getDocRef(), payload);
        updateFirebaseBadge("Firebase Activo (5è y 6è)", true);
        return true;
      } catch (err) {
        console.error("Error guardando en Firestore:", err);
        updateFirebaseBadge("Revisar Reglas FB", false);
        return false;
      }
    };

    window.scheduleFirebasePush = function () {
      if (!fbUser) return;
      clearTimeout(fbWriteTimer);
      fbWriteTimer = setTimeout(() => {
        window.pushStateToFirebase();
      }, 450);
    };

    function subscribeToFirebase() {
      if (!fbUser) return;
      if (fbUnsubscribe) fbUnsubscribe();

      fbUnsubscribe = onSnapshot(
        getDocRef(),
        (snap) => {
          updateFirebaseBadge("Firebase Activo (5è y 6è)", true);
          if (!snap.exists()) {
            window.pushStateToFirebase();
            return;
          }
          const data = snap.data();
          if (!data || !data.groups || !data.groups["5e"] || !data.groups["6e"]) return;

          // Evita que una actualización remota pise el grupo que acabas de seleccionar
          if (typeof lastLocalEditTime !== "undefined" && Date.now() - lastLocalEditTime < 2500) {
            return;
          }
          if (typeof groupSwitchLockUntil !== "undefined" && Date.now() < groupSwitchLockUntil) {
            return;
          }

          const incomingHash = JSON.stringify(data.groups) + "|" + (data.logoDataUrl || "");
          if (incomingHash !== lastRemoteHash) {
            lastRemoteHash = incomingHash;
            const currentState = getCurrentAppState() || {};
            const lockedGroup = (currentState.activeGroup === "5e" || currentState.activeGroup === "6e")
              ? currentState.activeGroup
              : "6e";

            const mergedState = {
              currentTab: currentState.currentTab || "daily",
              activeGroup: lockedGroup,
              logoDataUrl: data.logoDataUrl !== undefined ? data.logoDataUrl : (currentState.logoDataUrl || ""),
              privacyMode: !!data.privacyMode,
              soundEnabled: data.soundEnabled !== undefined ? data.soundEnabled : true,
              groups: data.groups
            };
            setCurrentAppState(mergedState);
            try {
              localStorage.setItem(getActiveStorageKey(), JSON.stringify(mergedState));
            } catch (storageErr) {
              console.warn("No se pudo guardar en localStorage:", storageErr);
            }
            if (typeof syncGroupUI === "function") syncGroupUI();
            if (typeof renderLogo === "function") renderLogo();
            if (typeof updatePrivacyButton === "function") updatePrivacyButton();
            if (typeof updateSoundIcon === "function") updateSoundIcon();
            if (typeof renderAll === "function") renderAll();
          }
        },
        (error) => {
          console.error("Error leyendo Firestore:", error);
          updateFirebaseBadge("Revisar Reglas FB", false);
        }
      );
    }

    onAuthStateChanged(fbAuth, (user) => {
      if (user) {
        fbUser = user;
        subscribeToFirebase();
      }
    });

    signInAnonymously(fbAuth).catch(() => {
      updateFirebaseBadge("Guardado local activo", false);
    });
  </script>

  <script>
    const STORAGE_KEY = 'liga_pae_5e_6e_v1';
    const MONTHLY_GOAL = 130;
    const MONTHLY_MAX = 150;
    const PAE_SESSIONS = [
      { key: 's1_l', week: 1, day: 'L', shortHeader: 'S1 · L' },
      { key: 's1_x', week: 1, day: 'X', shortHeader: 'S1 · X' },
      { key: 's2_l', week: 2, day: 'L', shortHeader: 'S2 · L' },
      { key: 's2_x', week: 2, day: 'X', shortHeader: 'S2 · X' },
      { key: 's3_l', week: 3, day: 'L', shortHeader: 'S3 · L' },
      { key: 's3_x', week: 3, day: 'X', shortHeader: 'S3 · X' },
      { key: 's4_l', week: 4, day: 'L', shortHeader: 'S4 · L' },
      { key: 's4_x', week: 4, day: 'X', shortHeader: 'S4 · X' },
      { key: 's5_l', week: 5, day: 'L', shortHeader: 'S5 · L' },
      { key: 's5_x', week: 5, day: 'X', shortHeader: 'S5 · X' }
    ];

    let lastLocalEditTime = 0;
    let groupSwitchLockUntil = 0;
    let manualGroupLock = null;

    let appState = window.__paeAppState || {
      currentTab: 'daily',
      activeGroup: '6e',
      logoDataUrl: '',
      privacyMode: false,
      soundEnabled: true,
      groups: {
        '5e': { blockLabel: 'Diciembre · PAE 5è', students: [] },
        '6e': { blockLabel: 'Diciembre · PAE 6è', students: [] }
      }
    };
    window.__paeAppState = appState;

    function markLocalAction() {
      lastLocalEditTime = Date.now();
    }

    function createEmptySessions() {
      const map = {};
      PAE_SESSIONS.forEach(s => {
        map[s.key] = { trab: 0, compPts: 0 };
      });
      return map;
    }

    function createStudent(name, idx = 0) {
      return {
        id: `stu_${Date.now()}_${idx}_${Math.random().toString(36).slice(2, 6)}`,
        name: String(name || '').trim(),
        sessions: createEmptySessions(),
        extraAdjust: 0,
        pastGeneralPoints: 0
      };
    }

    function getCurrentGroup() {
      const grpKey = (manualGroupLock === '5e' || manualGroupLock === '6e')
        ? manualGroupLock
        : (appState.activeGroup === '5e' ? '5e' : '6e');
      appState.activeGroup = grpKey;
      if (!appState.groups[grpKey]) {
        appState.groups[grpKey] = { blockLabel: `Diciembre · PAE ${grpKey}`, students: [] };
      }
      return appState.groups[grpKey];
    }

    function getGroupNameLabel() {
      const grpKey = (manualGroupLock === '5e' || manualGroupLock === '6e')
        ? manualGroupLock
        : (appState.activeGroup === '5e' ? '5e' : '6e');
      return grpKey === '5e' ? 'PAE 5è' : 'PAE 6è';
    }
      return appState.groups[grpKey];
    }

    function getGroupNameLabel() {
      return appState.activeGroup === '5e' ? 'PAE 5è' : 'PAE 6è';
    }

    function getStudentMetrics(student) {
      let posTrab = 0;
      let trabPoints = 0;
      let compTotal = 0;
      PAE_SESSIONS.forEach(s => {
        const cell = (student.sessions && student.sessions[s.key]) || { trab: 0, compPts: 0 };
        const trabVal = Number(cell.trab) || 0;
        if (trabVal === 1) {
          posTrab++;
          trabPoints += 10;
        } else if (trabVal === -1) {
          trabPoints -= 10;
        }
        compTotal += Number(cell.compPts) || 0;
      });
      const extraAdjust = Number(student.extraAdjust) || 0;
      const monthlyPoints = trabPoints + compTotal + extraAdjust;
      const goalMet = monthlyPoints >= MONTHLY_GOAL;
      const generalPoints = (Number(student.pastGeneralPoints) || 0) + monthlyPoints;
      return { posTrab, trabPoints, compTotal, extraAdjust, monthlyPoints, goalMet, generalPoints };
    }

    function getMonthlyLevel(pts) {
      if (pts >= 145) return { emoji: '⭐', label: 'Estrella PAE', badge: 'bg-amber-100 text-amber-800 border-amber-300', bar: 'bg-amber-500' };
      if (pts >= MONTHLY_GOAL) return { emoji: '🎯', label: 'Meta 130p', badge: 'bg-emerald-100 text-emerald-800 border-emerald-300', bar: 'bg-emerald-500' };
      if (pts >= 60) return { emoji: '🧭', label: 'En camino', badge: 'bg-sky-100 text-sky-800 border-sky-300', bar: 'bg-sky-500' };
      return { emoji: '🌱', label: 'Inicial', badge: 'bg-slate-100 text-slate-700 border-slate-300', bar: 'bg-slate-400' };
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

    function syncGroupUI() {
      const currentKey = (manualGroupLock === '5e' || manualGroupLock === '6e')
        ? manualGroupLock
        : (appState.activeGroup === '5e' ? '5e' : '6e');
      appState.activeGroup = currentKey;
      const is5e = currentKey === '5e';
      const b5 = document.getElementById('btn-group-5e');
      const b6 = document.getElementById('btn-group-6e');
      if (b5) b5.className = `px-2 py-0.5 rounded-md text-[11px] font-display font-bold transition cursor-pointer ${is5e ? 'bg-emerald-600 text-white shadow-2xs' : 'text-slate-600 hover:text-slate-900'}`;
      if (b6) b6.className = `px-2 py-0.5 rounded-md text-[11px] font-display font-bold transition cursor-pointer ${!is5e ? 'bg-emerald-600 text-white shadow-2xs' : 'text-slate-600 hover:text-slate-900'}`;
      const label = getGroupNameLabel();
      const hdr = document.getElementById('tableHeaderGroup');
      const mPod = document.getElementById('monthlyPodioGroup');
      const gPod = document.getElementById('generalPodioGroup');
      const addLbl = document.getElementById('addModalGroupLabel');
      const blkInp = document.getElementById('block-label-input');
      if (hdr) hdr.textContent = label;
      if (mPod) mPod.textContent = label;
      if (gPod) gPod.textContent = label;
      if (addLbl) addLbl.textContent = label;
      if (blkInp) blkInp.value = getCurrentGroup().blockLabel || `Diciembre · ${label}`;
    }

    function switchGroup(grp) {
      markLocalAction();
      groupSwitchLockUntil = Date.now() + 10000;
      const targetGroup = grp === '5e' ? '5e' : '6e';
      manualGroupLock = targetGroup;
      appState.activeGroup = targetGroup;
      syncGroupUI();
      saveState();
      renderAll();
    }

    function saveState() {
      markLocalAction();
      if (manualGroupLock === '5e' || manualGroupLock === '6e') {
        appState.activeGroup = manualGroupLock;
      }
      window.__paeAppState = appState;
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {}
      if (typeof window.scheduleFirebasePush === 'function') window.scheduleFirebasePush();
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && parsed.groups) {
            appState = Object.assign({}, appState, parsed);
            window.__paeAppState = appState;
          }
        }
      } catch (e) {}
    }

    function unlockMobileAudioOnGesture() {}
    function updatePrivacyButton() {}
    function updateSoundIcon() {}
    function toggleSound() { markLocalAction(); appState.soundEnabled = !appState.soundEnabled; saveState(); }
    function togglePrivacyMode() { markLocalAction(); appState.privacyMode = !appState.privacyMode; saveState(); renderAll(); }

    function cycleSessionCriterion(studentId, sessionKey, field) {
      markLocalAction();
      const s = getCurrentGroup().students.find(x => x.id === studentId);
      if (!s) return;
      s.sessions = s.sessions || createEmptySessions();
      s.sessions[sessionKey] = s.sessions[sessionKey] || { trab: 0, compPts: 0 };
      const cur = Number(s.sessions[sessionKey][field]) || 0;
      s.sessions[sessionKey][field] = cur === 0 ? 1 : (cur === 1 ? -1 : 0);
      saveState();
      renderAll();
    }

    function changeSessionComp(studentId, sessionKey, delta) {
      markLocalAction();
      const s = getCurrentGroup().students.find(x => x.id === studentId);
      if (!s) return;
      s.sessions = s.sessions || createEmptySessions();
      s.sessions[sessionKey] = s.sessions[sessionKey] || { trab: 0, compPts: 0 };
      s.sessions[sessionKey].compPts = (Number(s.sessions[sessionKey].compPts) || 0) + Number(delta);
      saveState();
      renderAll();
    }

    function changeExtraAdjust(studentId, delta) {
      markLocalAction();
      const s = getCurrentGroup().students.find(x => x.id === studentId);
      if (!s) return;
      s.extraAdjust = (Number(s.extraAdjust) || 0) + Number(delta);
      saveState();
      renderAll();
    }

    function generateDefaultPaePngIcon() {
      try {
        const canvas = document.createElement('canvas');
        canvas.width = 192;
        canvas.height = 192;
        const ctx = canvas.getContext('2d');
        if (!ctx) return '';
        const grad = ctx.createLinearGradient(0, 0, 192, 192);
        grad.addColorStop(0, '#059669');
        grad.addColorStop(1, '#0d9488');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, 192, 192);
        ctx.strokeStyle = 'rgba(255, 255, 255, 0.35)';
        ctx.lineWidth = 6;
        ctx.beginPath();
        ctx.arc(96, 96, 78, 0, Math.PI * 2);
        ctx.stroke();
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 54px "Fredoka", sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('PAE', 96, 86);
        ctx.fillStyle = '#fef08a';
        ctx.font = 'bold 20px "Inter", sans-serif';
        ctx.fillText('5è · 6è', 96, 134);
        return canvas.toDataURL('image/png');
      } catch (e) {
        return '';
      }
    }

    function applyMobileIcons(srcUrl) {
      const finalUrl = srcUrl || generateDefaultPaePngIcon();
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
        container.classList.remove('bg-gradient-to-br', 'from-emerald-600', 'to-teal-600', 'text-white');
        container.classList.add('bg-white');
      } else {
        img.src = '';
        img.classList.add('hidden');
        icon.classList.remove('hidden');
        container.classList.remove('bg-white');
        container.classList.add('bg-gradient-to-br', 'from-emerald-600', 'to-teal-600', 'text-white');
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
      markLocalAction();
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
            tabEl.className = 'py-1.5 px-2 rounded-lg font-display font-bold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer bg-emerald-600 text-white shadow-2xs';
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

    function renderSessionSubheaders(weekFilter) {
      const row = document.getElementById('session-subheaders-row');
      if (!row) return;
      row.innerHTML = '';
      PAE_SESSIONS.forEach(s => {
        const hidden = (weekFilter !== 'all' && String(s.week) !== String(weekFilter)) ? 'hidden' : '';
        const thTrab = document.createElement('th');
        thTrab.setAttribute('data-session-col', s.key);
        thTrab.className = `py-1 px-0.5 border-r border-slate-600/70 bg-slate-700 leading-tight w-[52px] min-w-[52px] max-w-[52px] ${hidden}`;
        thTrab.innerHTML = `<div class="text-[9px] font-bold text-emerald-200">Trab.</div>`;
        row.appendChild(thTrab);

        const thComp = document.createElement('th');
        thComp.setAttribute('data-session-col', s.key);
        thComp.className = `py-1 px-0.5 border-r border-slate-600 bg-slate-700/95 leading-tight w-[72px] min-w-[72px] max-w-[72px] ${hidden}`;
        thComp.innerHTML = `<div class="text-[9px] font-bold text-sky-200">Comp.</div>`;
        row.appendChild(thComp);
      });
    }

    function getTrabajarStyle(val) {
      if (val === 1) return 'bg-emerald-600 text-white border-emerald-700 shadow-2xs';
      if (val === -1) return 'bg-rose-600 text-white border-rose-700 shadow-2xs';
      return 'bg-emerald-50/90 hover:bg-emerald-100 text-emerald-900 border-emerald-300';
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

      renderSessionSubheaders(weekFilter);
      const grp = getCurrentGroup();
      const tbody = document.getElementById('daily-tbody');
      tbody.innerHTML = '';

      grp.students.forEach((student, idx) => {
        const m = getStudentMetrics(student);
        const lvl = getMonthlyLevel(m.monthlyPoints);
        const displayName = formatDisplayName(student.name);
        const tr = document.createElement('tr');
        tr.className = m.goalMet
          ? 'bg-emerald-50/45 hover:bg-emerald-100/45 transition-colors'
          : 'hover:bg-slate-50/80 transition-colors';

        let sessionCellsHtml = '';
        PAE_SESSIONS.forEach(s => {
          const hiddenCls = (weekFilter === 'all' || weekFilter === String(s.week)) ? '' : 'hidden';
          const cell = (student.sessions && student.sessions[s.key]) || { trab: 0, compPts: 0 };
          const trabVal = cell.trab || 0;
          const trabStyle = getTrabajarStyle(trabVal);
          const trabText = trabVal === 1 ? '+10' : (trabVal === -1 ? '−10' : '0');
          const compPts = Number(cell.compPts) || 0;
          const compLabel = compPts > 0 ? `+${compPts}` : `${compPts}`;

          sessionCellsHtml += `
            <td class="py-1 px-0.5 text-center border-r border-slate-100 bg-emerald-50/20 w-[52px] min-w-[52px] ${hiddenCls}">
              <button onclick="cycleSessionCriterion('${student.id}', '${s.key}', 'trab', this)"
                      title="${s.shortHeader} · Trab. (Trabajar): 1 toque = +10, 2 toques = −10, 3 toques = 0"
                      class="habit-btn w-11 h-7 rounded-md border font-display font-bold text-[10px] leading-none inline-flex items-center justify-center cursor-pointer ${trabStyle}">
                ${trabText}
              </button>
            </td>
            <td class="py-1 px-0.5 text-center border-r border-slate-200/80 bg-sky-50/20 w-[72px] min-w-[72px] ${hiddenCls}">
              <div class="inline-flex items-center justify-center gap-0.5 bg-white/90 border border-sky-200 rounded-md px-0.5 py-0.5"
                   title="${s.shortHeader} · Comp. (Comportamiento: −5 / +5)">
                <button onclick="changeSessionComp('${student.id}', '${s.key}', -5, this)"
                        title="${s.shortHeader} · Comp. −5"
                        class="habit-btn w-4 h-5 rounded bg-rose-100 hover:bg-rose-200 text-rose-700 font-display font-bold text-[9px] leading-none flex items-center justify-center cursor-pointer">
                  −5
                </button>
                <span class="min-w-[20px] font-display font-bold text-[11px] text-sky-950 leading-none">
                  ${compLabel}
                </span>
                <button onclick="changeSessionComp('${student.id}', '${s.key}', 5, this)"
                        title="${s.shortHeader} · Comp. +5"
                        class="habit-btn w-4 h-5 rounded bg-emerald-100 hover:bg-emerald-200 text-emerald-700 font-display font-bold text-[9px] leading-none flex items-center justify-center cursor-pointer">
                  +5
                </button>
              </div>
            </td>
          `;
        });

        tr.innerHTML = `
          <td class="sticky left-0 z-10 bg-white/95 px-2 py-1.5 font-bold text-slate-800 border-r border-slate-200 shadow-[3px_0_6px_-2px_rgba(0,0,0,0.08)]">
            <div class="flex items-center justify-between gap-1">
              <div class="flex items-center gap-1 flex-wrap leading-tight">
                <span class="text-[10px] font-extrabold text-slate-400">${idx + 1}.</span>
                <span class="text-xs">${escapeHtml(displayName)}</span>
                ${m.goalMet ? '<span class="text-[9px] px-1 py-0.2 rounded-full bg-emerald-500 text-white font-bold">Obj</span>' : ''}
              </div>
              <span title="${lvl.label}" class="inline-flex items-center justify-center w-5 h-5 rounded-lg border text-xs shrink-0 ${lvl.badge}">
                ${lvl.emoji}
              </span>
            </div>
          </td>
          ${sessionCellsHtml}
          <td class="py-1.5 px-1 text-center bg-amber-50/40 border-r border-amber-200">
            <div class="inline-flex items-center justify-center gap-0.5">
              <button onclick="changeExtraAdjust('${student.id}', -5, this)" title="Restar 5 a Extra / Racha"
                      class="habit-btn w-5 h-5 rounded bg-rose-100 hover:bg-rose-200 text-rose-700 border border-rose-200 font-bold text-[10px] flex items-center justify-center cursor-pointer">
                −5
              </button>
              <span class="min-w-[2.1rem] px-1 py-0.5 rounded-md font-display font-extrabold text-[11px] bg-white text-amber-900 border border-amber-200">
                ${m.extraAdjust >= 0 ? '+' + m.extraAdjust : m.extraAdjust}
              </span>
              <button onclick="changeExtraAdjust('${student.id}', 5, this)" title="Sumar 5 a Extra / Racha"
                      class="habit-btn w-5 h-5 rounded bg-emerald-100 hover:bg-emerald-200 text-emerald-700 border border-emerald-200 font-bold text-[10px] flex items-center justify-center cursor-pointer">
                +5
              </button>
            </div>
          </td>
          <td class="sticky right-0 z-10 py-1.5 px-1 text-center bg-emerald-50/95 border-l border-emerald-300 shadow-[-3px_0_6px_-2px_rgba(0,0,0,0.12)]">
            <span class="inline-block min-w-[2.6rem] px-1.5 py-0.5 rounded-lg font-display font-extrabold text-[11px] border ${m.goalMet ? 'bg-emerald-600 text-white border-emerald-700' : 'bg-white text-emerald-950 border-emerald-300'}">
              ${m.monthlyPoints}p
            </span>
          </td>
          <td class="py-1.5 px-1 text-center">
            <div class="inline-flex items-center gap-0.5">
              <button onclick="openEditModal('${student.id}')" title="Editar nombre"
                      class="p-1 rounded text-slate-400 hover:text-emerald-600 hover:bg-emerald-50 transition cursor-pointer">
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
      const grp = getCurrentGroup();
      const ranked = grp.students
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
              <div class="text-[11px] text-emerald-100">${lvl.emoji} ${lvl.label}</div>
            </div>
            <div class="font-display text-xl font-extrabold text-amber-300">${item.m.monthlyPoints} <span class="text-xs font-sans text-emerald-100">p</span></div>
          `;
        } else {
          card.innerHTML = `
            <div class="opacity-60">
              <div class="text-2xl mb-0.5">${slot.medal}</div>
              <span class="px-2 py-0.5 rounded-full bg-white/10 text-[10px] font-bold">${slot.title}</span>
            </div>
            <div class="my-2 text-xs text-emerald-100 opacity-70">Puesto disponible</div>
            <div class="font-display text-sm font-bold text-emerald-100 opacity-60">0 p</div>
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
          <td class="py-2.5 px-3 font-bold text-slate-800">
            <div class="flex items-center gap-1.5 flex-wrap">
              <span>${escapeHtml(formatDisplayName(student.name))}</span>
              ${m.goalMet ? '<span class="text-[10px] px-1.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800 border border-emerald-300 font-bold">🎯 Meta</span>' : ''}
            </div>
          </td>
          <td class="py-2.5 px-3 text-center text-xs font-bold">
            <span class="px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-800">Trab.:${m.posTrab}/10</span>
            <span class="px-1.5 py-0.5 rounded ml-1 bg-sky-100 text-sky-800">Comp.:${m.compTotal >= 0 ? '+' + m.compTotal : m.compTotal}p</span>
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
            <span class="text-xs text-slate-400 font-semibold">/ ${MONTHLY_MAX} p</span>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function renderGeneralView() {
      const grp = getCurrentGroup();
      const ranked = grp.students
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

    let confirmCallback = null;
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
      const grp = getCurrentGroup();
      openConfirmModal({
        title: `¿Cerrar mes en ${getGroupNameLabel()}?`,
        desc: 'Los puntos del mes se sumarán a la Clasificación General y las casillas de las 5 semanas volverán a 0.',
        confirmText: 'Sí, nuevo mes',
        confirmCls: 'bg-amber-500 hover:bg-amber-600',
        onConfirm: () => {
          grp.students.forEach(s => {
            const m = getStudentMetrics(s);
            s.pastGeneralPoints = m.generalPoints;
            s.sessions = createEmptySessions();
            s.extraAdjust = 0;
          });
          saveState();
          renderAll();
          showToast(`Nuevo mes iniciado en ${getGroupNameLabel()}`, 'positive');
        }
      });
    }

    function confirmResetAll() {
      const grp = getCurrentGroup();
      openConfirmModal({
        title: `¿Reiniciar todo en ${getGroupNameLabel()}?`,
        desc: 'Se pondrán a 0 los puntos del mes y los acumulados generales de este grupo.',
        confirmText: 'Sí, poner a 0',
        confirmCls: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => {
          grp.students.forEach(s => {
            s.pastGeneralPoints = 0;
            s.sessions = createEmptySessions();
            s.extraAdjust = 0;
          });
          saveState();
          renderAll();
          showToast(`Marcadores reiniciados a 0 en ${getGroupNameLabel()}`, 'info');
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
      markLocalAction();
      const grp = getCurrentGroup();
      const raw = document.getElementById('bulk-names-textarea').value;
      const sortAlpha = document.getElementById('sort-alpha-checkbox').checked;
      const names = raw.split(/[\n,]+/).map(n => n.trim()).filter(Boolean);
      if (!names.length) {
        showToast('Escribe al menos un nombre', 'negative');
        return;
      }
      names.forEach((n, i) => grp.students.push(createStudent(n, i)));
      if (sortAlpha) {
        grp.students.sort((a, b) => a.name.localeCompare(b.name, 'es', { sensitivity: 'base' }));
      }
      saveState();
      renderAll();
      closeAddModal();
      showToast(`Añadido(s) ${names.length} alumno(s) a ${getGroupNameLabel()}`, 'positive');
    }

    function handleQuickAdd() {
      markLocalAction();
      const grp = getCurrentGroup();
      const input = document.getElementById('quick-name-input');
      const name = input.value.trim();
      if (!name) return;
      grp.students.push(createStudent(name));
      input.value = '';
      saveState();
      renderAll();
      showToast(`${name} añadido a ${getGroupNameLabel()}`, 'positive');
    }

    function openEditModal(id) {
      const grp = getCurrentGroup();
      const s = grp.students.find(x => x.id === id);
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
      markLocalAction();
      const grp = getCurrentGroup();
      const id = document.getElementById('edit-student-id').value;
      const newName = document.getElementById('edit-student-input').value.trim();
      if (!newName) return;
      const s = grp.students.find(x => x.id === id);
      if (s) {
        s.name = newName;
        saveState();
        renderAll();
        showToast('Nombre actualizado', 'info');
      }
      closeEditModal();
    }

    function confirmDeleteStudent(id) {
      const grp = getCurrentGroup();
      const s = grp.students.find(x => x.id === id);
      if (!s) return;
      openConfirmModal({
        title: `¿Eliminar a ${s.name}?`,
        desc: 'Se eliminará este alumno y sus puntos de este grupo.',
        confirmText: 'Eliminar',
        confirmCls: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => {
          markLocalAction();
          grp.students = grp.students.filter(x => x.id !== id);
          saveState();
          renderAll();
          showToast(`${s.name} eliminado`, 'info');
        }
      });
    }

    function exportCSV() {
      const grp = getCurrentGroup();
      let csv = '\uFEFF';
      csv += 'Grupo;Bloque;Alumno/a;Trabajar;Comportamiento;Extra / Racha;Total Mes;Total General\n';
      grp.students.forEach(s => {
        const m = getStudentMetrics(s);
        csv += [
          `"${getGroupNameLabel()}"`,
          `"${grp.blockLabel.replace(/"/g, '""')}"`,
          `"${s.name.replace(/"/g, '""')}"`,
          m.trabPoints,
          m.compTotal,
          m.extraAdjust,
          m.monthlyPoints,
          m.generalPoints
        ].join(';') + '\n';
      });
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `liga_${appState.activeGroup}e_pae.csv`;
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
      document.addEventListener('pointerdown', unlockMobileAudioOnGesture, { passive: true });
      document.addEventListener('touchstart', unlockMobileAudioOnGesture, { passive: true });
      document.addEventListener('click', unlockMobileAudioOnGesture, { passive: true });
      loadState();
      const blockInput = document.getElementById('block-label-input');
      if (blockInput) {
        blockInput.addEventListener('change', (e) => {
          markLocalAction();
          getCurrentGroup().blockLabel = e.target.value.trim() || `Diciembre · ${getGroupNameLabel()}`;
          saveState();
        });
      }
      syncGroupUI();
      renderLogo();
      updatePrivacyButton();
      updateSoundIcon();
      switchTab(appState.currentTab || 'daily');
    };
  </script>
</body>
</html>
