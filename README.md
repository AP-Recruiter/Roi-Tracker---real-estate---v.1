```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Real Estate Marketing &amp; Sales ROI Operating System</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      /* Samsung One UI Light + Human Color Psychology Tokens */
      --bg-canvas: #F2F4F8;
      --bg-surface: #FFFFFF;
      --bg-surface-alt: #F7F9FC;
      --bg-pill: #E8EEF7;
      --border-subtle: rgba(15, 23, 42, 0.06);
      --shadow-card: 0 2px 16px rgba(15, 23, 42, 0.045), 0 1px 2px rgba(15, 23, 42, 0.03);
      --shadow-elevated: 0 14px 36px rgba(15, 23, 42, 0.12);

      --text-primary: #111827;
      --text-secondary: #526074;
      --text-muted: #7C8B9E;

      /* Color Psychology Semantic Palette */
      --psy-trust: #1259C3;        /* Samsung One UI Blue: Trust, Stability, Cognitive Focus */
      --psy-trust-soft: #EBF2FE;
      --psy-growth: #0D9488;       /* Calm Emerald Teal: Sustainable Profit, Healthy ROI */
      --psy-growth-soft: #E6F7F5;
      --psy-caution: #D97706;      /* Warm Amber: Attention Without Alarm Fatigue */
      --psy-caution-soft: #FEF4E4;
      --psy-alert: #DC2626;        /* Muted Coral Red: Over-Target Spend / Anomaly */
      --psy-alert-soft: #FEECEB;
      --psy-luxury: #5B5BD6;       /* Deep Indigo: High-Value Real Estate Inventory */
      --psy-luxury-soft: #EEF0FF;
    }

    html.dark {
      /* Samsung One UI AMOLED Dark Mode */
      --bg-canvas: #090B10;
      --bg-surface: #151821;
      --bg-surface-alt: #1D212D;
      --bg-pill: #232837;
      --border-subtle: rgba(255, 255, 255, 0.07);
      --shadow-card: 0 4px 20px rgba(0, 0, 0, 0.35);
      --shadow-elevated: 0 18px 44px rgba(0, 0, 0, 0.55);

      --text-primary: #F3F6FB;
      --text-secondary: #A6B3C6;
      --text-muted: #768499;

      --psy-trust: #4D8EF7;
      --psy-trust-soft: rgba(77, 142, 247, 0.15);
      --psy-growth: #2DD4BF;
      --psy-growth-soft: rgba(45, 212, 191, 0.14);
      --psy-caution: #FBBF24;
      --psy-caution-soft: rgba(251, 191, 36, 0.14);
      --psy-alert: #F87171;
      --psy-alert-soft: rgba(248, 113, 113, 0.15);
      --psy-luxury: #818CF8;
      --psy-luxury-soft: rgba(129, 140, 248, 0.15);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      transition: background-color 0.25s ease, color 0.25s ease;
      overflow-x: hidden;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* Samsung One UI Squircle Cards */
    .oneui-card {
      background-color: var(--bg-surface);
      border-radius: 26px;
      border: 1px solid var(--border-subtle);
      box-shadow: var(--shadow-card);
      transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.25s ease;
    }

    .oneui-card-interactive:hover {
      transform: translateY(-2px);
    }

    .oneui-subcard {
      background-color: var(--bg-surface-alt);
      border-radius: 20px;
      border: 1px solid var(--border-subtle);
    }

    .oneui-pill {
      border-radius: 9999px;
      transition: all 0.18s ease;
    }

    .oneui-input {
      background-color: var(--bg-surface-alt);
      color: var(--text-primary);
      border: 1px solid var(--border-subtle);
      border-radius: 16px;
      transition: border-color 0.18s ease, box-shadow 0.18s ease;
    }

    .oneui-input:focus {
      outline: none;
      border-color: var(--psy-trust);
      box-shadow: 0 0 0 3px var(--psy-trust-soft);
    }

    .tab-btn {
      color: var(--text-secondary);
      border-radius: 9999px;
      transition: all 0.2s ease;
    }

    .tab-btn:hover {
      color: var(--text-primary);
      background-color: var(--bg-surface-alt);
    }

    .tab-btn.active {
      background-color: var(--psy-trust);
      color: #FFFFFF;
      box-shadow: 0 4px 14px rgba(18, 89, 195, 0.28);
    }

    .badge-growth {
      background-color: var(--psy-growth-soft);
      color: var(--psy-growth);
    }

    .badge-trust {
      background-color: var(--psy-trust-soft);
      color: var(--psy-trust);
    }

    .badge-caution {
      background-color: var(--psy-caution-soft);
      color: var(--psy-caution);
    }

    .badge-alert {
      background-color: var(--psy-alert-soft);
      color: var(--psy-alert);
    }

    .badge-luxury {
      background-color: var(--psy-luxury-soft);
      color: var(--psy-luxury);
    }

    /* Clean Scrollbars */
    .table-scroll::-webkit-scrollbar {
      height: 8px;
      width: 8px;
    }
    .table-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .table-scroll::-webkit-scrollbar-thumb {
      background: rgba(124, 139, 158, 0.28);
      border-radius: 999px;
    }

    /* Modal Backdrop */
    .modal-backdrop {
      background: rgba(9, 11, 16, 0.56);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
    }

    .toast-enter {
      animation: slideUpFade 0.26s ease forwards;
    }
    @keyframes slideUpFade {
      from { opacity: 0; transform: translate(-50%, 16px); }
      to { opacity: 1; transform: translate(-50%, 0); }
    }
  </style>
</head>
<body class="min-h-screen pb-16">
  <!-- Top Sticky Utility Bar (Samsung One UI Clean Action Bar) -->
  <header class="sticky top-0 z-30 backdrop-blur-xl border-b" style="background-color: color-mix(in srgb, var(--bg-canvas) 84%, transparent); border-color: var(--border-subtle);">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-10 h-10 rounded-2xl flex items-center justify-center text-white shrink-0 shadow-sm" style="background: linear-gradient(135deg, #1259C3 0%, #0D9488 100%);">
          <i data-lucide="building-2" class="w-5 h-5"></i>
        </div>
        <div class="min-w-0">
          <div id="topbarCompany" class="font-bold text-sm sm:text-base truncate tracking-tight">Apex Realty Group</div>
          <div id="topbarSubtitle" class="text-xs truncate" style="color: var(--text-secondary);">FY 2026-27 • Real Estate ROI OS</div>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button id="btnOpenAddTop" class="oneui-pill px-3.5 py-2 text-xs sm:text-sm font-semibold text-white flex items-center gap-1.5 shadow-sm hover:opacity-95 active:scale-95" style="background-color: var(--psy-trust);">
          <i data-lucide="plus" class="w-4 h-4"></i>
          <span class="hidden sm:inline">Log Week</span>
        </button>
        <button id="btnOpenShare" class="oneui-pill px-3.5 py-2 text-xs sm:text-sm font-semibold flex items-center gap-1.5 border hover:opacity-90 active:scale-95" style="background-color: var(--bg-surface); border-color: var(--border-subtle); color: var(--text-primary);">
          <i data-lucide="share-2" class="w-4 h-4" style="color: var(--psy-trust);"></i>
          <span class="hidden sm:inline">Share / Use Own</span>
        </button>
        <button id="btnThemeToggle" aria-label="Toggle Dark Mode" class="oneui-pill w-9 h-9 sm:w-10 sm:h-10 flex items-center justify-center border hover:opacity-90 active:scale-95" style="background-color: var(--bg-surface); border-color: var(--border-subtle); color: var(--text-primary);">
          <i id="themeIcon" data-lucide="moon" class="w-4 h-4"></i>
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 sm:px-6 pt-6 sm:pt-8">
    <!-- Samsung One UI Viewing Area (Spacious Hero Focus Block) -->
    <section class="mb-6 sm:mb-8 flex flex-col xl:flex-row xl:items-end xl:justify-between gap-4">
      <div class="min-w-0">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold mb-2.5 badge-trust">
          <span class="w-2 h-2 rounded-full" style="background-color: var(--psy-trust);"></span>
          <span id="heroPeriodBadge">FY 2026-27 • Private Local Workspace</span>
        </div>
        <h1 id="heroTitle" class="text-2xl sm:text-4xl font-extrabold tracking-tight leading-tight">
          Apex Realty Group
        </h1>
        <p class="mt-1.5 text-sm sm:text-base max-w-xl" style="color: var(--text-secondary);">
          Real Estate Marketing &amp; Sales ROI Command Center — track ad spend, lead qualification, site visits, closed bookings, and unit economics in real time.
        </p>
      </div>

      <!-- Segmented Pill Navigation (One UI Interaction Zone) -->
      <nav aria-label="Primary Views" class="oneui-card p-1.5 inline-flex items-center gap-1 overflow-x-auto max-w-full shrink-0 self-start xl:self-end">
        <button data-tab="dashboard" class="tab-btn active px-3.5 py-2 text-xs sm:text-sm font-semibold whitespace-nowrap flex items-center gap-1.5">
          <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
          <span>Live Dashboard</span>
        </button>
        <button data-tab="log" class="tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold whitespace-nowrap flex items-center gap-1.5">
          <i data-lucide="table-2" class="w-4 h-4"></i>
          <span>Weekly Log</span>
        </button>
        <button data-tab="matrix" class="tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold whitespace-nowrap flex items-center gap-1.5">
          <i data-lucide="grid-2x2" class="w-4 h-4"></i>
          <span>ROI Matrix</span>
        </button>
        <button data-tab="setup" class="tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold whitespace-nowrap flex items-center gap-1.5">
          <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
          <span>Setup &amp; Branding</span>
        </button>
      </nav>
    </section>

    <!-- Global Filter Strip (Visible on Dashboard, Log, Matrix) -->
    <section id="globalFilterBar" class="oneui-card p-4 mb-6 flex flex-wrap items-center justify-between gap-3">
      <div class="flex flex-wrap items-center gap-2.5 flex-1 min-w-0">
        <div class="flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider mr-1" style="color: var(--text-muted);">
          <i data-lucide="filter" class="w-3.5 h-3.5"></i>
          <span>Filters</span>
        </div>
        <select id="filterMonth" aria-label="Filter by Month" class="oneui-input px-3.5 py-2 text-xs sm:text-sm font-medium min-w-[130px]">
          <option value="ALL">All Months</option>
        </select>
        <select id="filterProject" aria-label="Filter by Project" class="oneui-input px-3.5 py-2 text-xs sm:text-sm font-medium min-w-[170px]">
          <option value="ALL">All Projects</option>
        </select>
        <select id="filterChannel" aria-label="Filter by Channel" class="oneui-input px-3.5 py-2 text-xs sm:text-sm font-medium min-w-[170px]">
          <option value="ALL">All Channels</option>
        </select>
        <button id="btnResetFilters" class="oneui-pill px-3 py-2 text-xs font-semibold hover:opacity-80" style="background-color: var(--bg-pill); color: var(--text-secondary);">
          Reset
        </button>
      </div>
      <div id="filterStatusText" class="text-xs font-medium tabular-nums" style="color: var(--text-muted);">
        Showing 24 entries
      </div>
    </section>

    <!-- ==================== TAB 1: LIVE DASHBOARD ==================== -->
    <section id="view-dashboard" class="space-y-6">
      <!-- Gross Deal Value + Overall ROI Spotlight Strip -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
        <div class="oneui-card p-6 lg:col-span-2 flex flex-col sm:flex-row sm:items-center justify-between gap-5 relative overflow-hidden">
          <div class="relative z-10">
            <div class="flex items-center gap-2 mb-1.5">
              <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold badge-growth">Net Portfolio ROI</span>
              <span id="dashRoiStatusPill" class="px-2.5 py-0.5 rounded-full text-xs font-semibold badge-trust">High Performer</span>
            </div>
            <div class="flex items-baseline gap-3 flex-wrap">
              <div id="kpiOverallRoi" class="text-4xl sm:text-5xl font-extrabold tracking-tight tabular-nums" style="color: var(--psy-growth);">784.6%</div>
              <div class="text-sm font-medium" style="color: var(--text-secondary);">
                Return on Ad Spend (<span id="kpiRoasMultiple" class="font-bold tabular-nums" style="color: var(--text-primary);">8.8x</span>)
              </div>
            </div>
            <p class="mt-2 text-xs sm:text-sm" style="color: var(--text-secondary);">
              Net Revenue Earned <strong id="kpiHeroRevenue" class="tabular-nums" style="color: var(--text-primary);">₹1,42,42,500</strong> on <strong id="kpiHeroSpend" class="tabular-nums" style="color: var(--text-primary);">₹16,10,000</strong> total campaign spend.
            </p>
          </div>
          <div class="oneui-subcard p-4 sm:min-w-[220px] relative z-10">
            <div class="text-xs font-semibold uppercase tracking-wider mb-1" style="color: var(--psy-luxury);">Gross Deal Value Sold</div>
            <div id="kpiGrossDealValue" class="text-2xl sm:text-3xl font-extrabold tabular-nums" style="color: var(--text-primary);">₹66.50 Cr</div>
            <div id="kpiGrossDealExact" class="text-xs mt-1 tabular-nums" style="color: var(--text-muted);">₹66,50,00,000 inventory value</div>
          </div>
        </div>

        <!-- Funnel Efficiency Mini-Card -->
        <div class="oneui-card p-6 flex flex-col justify-between">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold tracking-tight">Funnel Conversion Health</h2>
            <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full badge-trust">vs. Target</span>
          </div>
          <div id="funnelHealthList" class="space-y-2.5 text-xs"></div>
        </div>
      </div>

      <!-- 6 Core KPI Squircle Cards (Mirrors Live Dashboard Rows 5-11) -->
      <div id="kpiGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>

      <!-- Charts Row 1 -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
        <div class="oneui-card p-6 lg:col-span-2">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="text-base font-bold tracking-tight">Weekly Ad Spend vs. Net Revenue</h2>
              <p class="text-xs" style="color: var(--text-secondary);">Track capital efficiency and brokerage return week over week</p>
            </div>
            <span class="px-2.5 py-1 rounded-full text-xs font-semibold badge-growth">Trend</span>
          </div>
          <div class="relative h-72">
            <canvas id="chartWeeklyTrend"></canvas>
          </div>
        </div>

        <div class="oneui-card p-6">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="text-base font-bold tracking-tight">Budget Spend Share</h2>
              <p class="text-xs" style="color: var(--text-secondary);">Allocation across marketing channels</p>
            </div>
            <span class="px-2.5 py-1 rounded-full text-xs font-semibold badge-trust">Mix</span>
          </div>
          <div class="relative h-72">
            <canvas id="chartSpendShare"></canvas>
          </div>
        </div>
      </div>

      <!-- Charts Row 2 -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
        <div class="oneui-card p-6">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="text-base font-bold tracking-tight">Channel Net ROI % Comparison</h2>
              <p class="text-xs" style="color: var(--text-secondary);">Highest-returning acquisition channels ranked by ROI</p>
            </div>
            <span class="px-2.5 py-1 rounded-full text-xs font-semibold badge-growth">ROI %</span>
          </div>
          <div class="relative h-72">
            <canvas id="chartChannelRoi"></canvas>
          </div>
        </div>

        <div class="oneui-card p-6">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="text-base font-bold tracking-tight">Project Revenue vs. Ad Spend</h2>
              <p class="text-xs" style="color: var(--text-secondary);">Unit economics across active real estate projects</p>
            </div>
            <span class="px-2.5 py-1 rounded-full text-xs font-semibold badge-luxury">Projects</span>
          </div>
          <div class="relative h-72">
            <canvas id="chartProjectPerf"></canvas>
          </div>
        </div>
      </div>

      <!-- Leaderboards Row (Mirrors Live Dashboard Rows 47-56) -->
      <div class="grid grid-cols-1 xl:grid-cols-2 gap-5">
        <div class="oneui-card p-6">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-base font-bold tracking-tight">Channel Performance Leaderboard</h2>
            <span class="text-xs font-medium" style="color: var(--text-muted);">Sorted by Net ROI %</span>
          </div>
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead>
                <tr class="border-b text-xs uppercase tracking-wider" style="border-color: var(--border-subtle); color: var(--text-muted);">
                  <th class="pb-3 pr-3 font-semibold">Channel</th>
                  <th class="pb-3 px-2 font-semibold text-right">Spend</th>
                  <th class="pb-3 px-2 font-semibold text-right">Leads</th>
                  <th class="pb-3 px-2 font-semibold text-right">Bookings</th>
                  <th class="pb-3 px-2 font-semibold text-right">Revenue</th>
                  <th class="pb-3 pl-2 font-semibold text-right">Net ROI</th>
                </tr>
              </thead>
              <tbody id="dashChannelLeaderboard" class="divide-y tabular-nums" style="border-color: var(--border-subtle);"></tbody>
            </table>
          </div>
        </div>

        <div class="oneui-card p-6">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-base font-bold tracking-tight">Project Unit Economics Leaderboard</h2>
            <span class="text-xs font-medium" style="color: var(--text-muted);">Sorted by Net ROI %</span>
          </div>
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead>
                <tr class="border-b text-xs uppercase tracking-wider" style="border-color: var(--border-subtle); color: var(--text-muted);">
                  <th class="pb-3 pr-3 font-semibold">Project</th>
                  <th class="pb-3 px-2 font-semibold text-right">Spend</th>
                  <th class="pb-3 px-2 font-semibold text-right">Bookings</th>
                  <th class="pb-3 px-2 font-semibold text-right">CPA</th>
                  <th class="pb-3 px-2 font-semibold text-right">Revenue</th>
                  <th class="pb-3 pl-2 font-semibold text-right">Net ROI</th>
                </tr>
              </thead>
              <tbody id="dashProjectLeaderboard" class="divide-y tabular-nums" style="border-color: var(--border-subtle);"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: WEEKLY PERFORMANCE LOG ==================== -->
    <section id="view-log" class="hidden space-y-5">
      <div class="oneui-card p-5 sm:p-6">
        
