# Amazon-India-dashboard-
Build an interactive Amazon India Dashboard to analyze sales, profit, products, orders, customer order status, payment methods, fulfillment, and geographic performance. Students will transform business data into clear KPIs, charts, and visual insights to help management understand overall performance and support better business decision-making.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Amazon India — Executive Business Analytics Dashboard</title>

  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            amz: {
              navy: '#131921',
              slate: '#232F3E',
              orange: '#FF9900',
              orangeDark: '#E68A00',
              teal: '#007185',
              emerald: '#10B981',
              rose: '#EF4444',
              bg: '#F4F6F8',
            }
          }
        }
      }
    }
  </script>

  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>

  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #F4F6F8;
      color: #131921;
    }

    /* Custom subtle scrollbars */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }

    /* Smooth tab transition */
    .tab-panel {
      animation: fadeIn 0.28s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Interactive card hover */
    .kpi-card {
      transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
    }
    .kpi-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 25px -5px rgba(19, 25, 33, 0.08), 0 8px 10px -6px rgba(19, 25, 33, 0.04);
      border-color: #cbd5e1;
    }

    /* Active nav indicator */
    .nav-btn.active {
      background-color: #232F3E;
      color: #FFFFFF;
      border-left: 3px solid #FF9900;
    }
    .nav-btn {
      border-left: 3px solid transparent;
    }

    /* Heatmap tile subtle hover */
    .state-tile {
      transition: all 0.2s ease;
    }
    .state-tile:hover {
      transform: scale(1.02);
      box-shadow: 0 8px 20px -4px rgba(0, 113, 133, 0.18);
    }
  </style>
</head>
<body class="antialiased overflow-x-hidden">

  <!-- Toast Notification Box (never uses alert()) -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 bg-amz-navy text-white text-sm font-medium px-4 py-3 rounded-xl shadow-xl border border-slate-700 transition-all duration-300">
    <svg class="w-4 h-4 text-amz-emerald shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
    </svg>
    <span id="toast-message">Action completed</span>
  </div>

  <!-- Mobile Sidebar Overlay -->
  <div id="sidebar-overlay" onclick="toggleMobileSidebar()" class="fixed inset-0 bg-black/50 z-30 hidden lg:hidden backdrop-blur-xs"></div>

  <div class="flex min-h-screen">
    <!-- ==================== LEFT SIDEBAR NAVIGATION ==================== -->
    <aside id="sidebar" class="fixed inset-y-0 left-0 z-40 w-64 bg-amz-navy text-slate-300 flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-250 ease-in-out">
      <!-- Brand Header -->
      <div class="h-16 flex items-center justify-between px-5 border-b border-slate-800 shrink-0">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-amz-orange to-amber-600 flex items-center justify-center shadow-md shadow-amber-500/20">
            <svg class="w-5 h-5 text-amz-navy" fill="currentColor" viewBox="0 0 24 24">
              <path d="M13 3L4 14h7v7l9-11h-7V3z"/>
            </svg>
          </div>
          <div>
            <div class="flex items-baseline gap-1">
              <span class="text-white font-bold text-base tracking-tight">amazon</span>
              <span class="text-amz-orange font-bold text-xs uppercase tracking-wider">.in</span>
            </div>
            <p class="text-[10px] text-slate-400 font-medium -mt-0.5 tracking-wide">EXECUTIVE BI SUITE</p>
          </div>
        </div>
        <button onclick="toggleMobileSidebar()" class="lg:hidden text-slate-400 hover:text-white p-1">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <!-- Navigation Menu -->
      <nav class="flex-1 py-5 px-2.5 space-y-1 overflow-y-auto">
        <p class="px-3 text-[10px] font-semibold uppercase tracking-widest text-slate-500 mb-2">Analytics Views</p>

        <button data-tab="overview" onclick="switchTab('overview')" class="nav-btn active w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-colors hover:bg-amz-slate/70 hover:text-white">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>
          </svg>
          <span>Executive Overview</span>
        </button>

        <button data-tab="products" onclick="switchTab('products')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-colors hover:bg-amz-slate/70 hover:text-white">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
          </svg>
          <span>Products & Categories</span>
        </button>

        <button data-tab="orders" onclick="switchTab('orders')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-colors hover:bg-amz-slate/70 hover:text-white">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"/>
          </svg>
          <span>Orders & Fulfillment</span>
        </button>

        <button data-tab="geography" onclick="switchTab('geography')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-colors hover:bg-amz-slate/70 hover:text-white">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          <span>Geography & Insights</span>
        </button>

        <div class="pt-6 px-3">
          <div class="rounded-xl bg-amz-slate/80 border border-slate-700/80 p-3.5">
            <div class="flex items-center gap-2 mb-1.5">
              <span class="w-2 h-2 rounded-full bg-amz-emerald animate-pulse"></span>
              <span class="text-xs font-semibold text-white">Live Dataset</span>
            </div>
            <p class="text-[11px] text-slate-400 leading-relaxed">
              Analyzing <span id="sidebar-order-count" class="text-amz-orange font-semibold">750</span> orders across 10 Indian states (FY 2025–26).
            </p>
            <div class="mt-2.5 pt-2.5 border-t border-slate-700/70 flex items-center justify-between text-[10px] text-slate-400">
              <span>Currency: INR (₹)</span>
              <span class="text-slate-300 font-medium">Seller Central</span>
            </div>
          </div>
        </div>
      </nav>

      <!-- Student Lab Footer -->
      <div class="p-4 border-t border-slate-800 text-[11px] text-slate-400">
        <p class="font-medium text-slate-300">Student Analytics Lab</p>
        <p class="mt-0.5">Use global filters to test hypotheses & build executive recommendations.</p>
      </div>
    </aside>

    <!-- ==================== MAIN CONTENT AREA ==================== -->
    <div class="flex-1 lg:pl-64 flex flex-col min-w-0">

      <!-- TOP HEADER & GLOBAL FILTER BAR -->
      <header class="sticky top-0 z-20 bg-white/95 backdrop-blur border-b border-slate-200 shadow-xs">
        <!-- Top Row: Title + Quick Actions -->
        <div class="px-4 sm:px-6 h-16 flex items-center justify-between gap-4 border-b border-slate-100">
          <div class="flex items-center gap-3 min-w-0">
            <button onclick="toggleMobileSidebar()" class="lg:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
              </svg>
            </button>
            <div class="min-w-0">
              <h1 id="page-title" class="text-base sm:text-lg font-bold text-amz-navy truncate">Executive Overview</h1>
              <p class="text-xs text-slate-500 hidden sm:block">Amazon India Marketplace Performance &bull; Cross-Filtered KPIs & Insights</p>
            </div>
          </div>

          <div class="flex items-center gap-2 shrink-0">
            <button onclick="resetFilters()" class="inline-flex items-center gap-1.5 px-3 py-2 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
              </svg>
              <span class="hidden sm:inline">Reset Filters</span>
            </button>
            <button onclick="exportFilteredCSV()" class="inline-flex items-center gap-1.5 px-3 py-2 text-xs font-semibold text-white bg-amz-navy hover:bg-amz-slate rounded-lg shadow-xs transition-colors">
              <svg class="w-3.5 h-3.5 text-amz-orange" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
              </svg>
              <span>Export CSV</span>
            </button>
          </div>
        </div>

        <!-- Filter Bar Row -->
        <div class="px-4 sm:px-6 py-2.5 bg-slate-50/80 flex flex-wrap items-center gap-2.5 text-xs">
          <div class="flex items-center gap-1.5 text-slate-500 font-semibold mr-1">
            <svg class="w-3.5 h-3.5 text-amz-teal" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 4a1 1 0 011-1h16a1 1 0 011 1v2.586a1 1 0 01-.293.707l-6.414 6.414a1 1 0 00-.293.707V17l-4 4v-6.586a1 1 0 00-.293-.707L3.293 7.293A1 1 0 013 6.586V4z"/>
            </svg>
            <span>Filters:</span>
          </div>

          <select id="filter-period" onchange="applyFilters()" class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-amz-teal/40">
            <option value="ALL">All 2025/2026 (12M)</option>
            <option value="Q1">Q1 (Apr–Jun)</option>
            <option value="Q2">Q2 (Jul–Sep)</option>
            <option value="Q3">Q3 (Oct–Dec)</option>
            <option value="Q4">Q4 (Jan–Mar)</option>
            <optgroup label="Individual Months">
              <option value="2025-04">Apr 2025</option>
              <option value="2025-05">May 2025</option>
              <option value="2025-06">Jun 2025</option>
              <option value="2025-07">Jul 2025</option>
              <option value="2025-08">Aug 2025</option>
              <option value="2025-09">Sep 2025</option>
              <option value="2025-10">Oct 2025 (Festive)</option>
              <option value="2025-11">Nov 2025</option>
              <option value="2025-12">Dec 2025</option>
              <option value="2026-01">Jan 2026</option>
              <option value="2026-02">Feb 2026</option>
              <option value="2026-03">Mar 2026</option>
            </optgroup>
          </select>

          <select id="filter-category" onchange="applyFilters()" class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-amz-teal/40">
            <option value="ALL">All Categories</option>
            <option value="Electronics">Electronics</option>
            <option value="Clothing & Apparel">Clothing & Apparel</option>
            <option value="Home & Kitchen">Home & Kitchen</option>
            <option value="Beauty & Personal Care">Beauty & Personal Care</option>
            <option value="Books & Stationery">Books & Stationery</option>
          </select>

          <select id="filter-fulfillment" onchange="applyFilters()" class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-amz-teal/40">
            <option value="ALL">All Fulfillment</option>
            <option value="FBA">FBA (Fulfilled by Amazon)</option>
            <option value="Easy Ship">Easy Ship / Merchant</option>
          </select>

          <select id="filter-state" onchange="applyFilters()" class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-amz-teal/40">
            <option value="ALL">All States (India)</option>
            <option value="Maharashtra">Maharashtra</option>
            <option value="Karnataka">Karnataka</option>
            <option value="Delhi">Delhi</option>
            <option value="Tamil Nadu">Tamil Nadu</option>
            <option value="Uttar Pradesh">Uttar Pradesh</option>
            <option value="Gujarat">Gujarat</option>
            <option value="West Bengal">West Bengal</option>
            <option value="Telangana">Telangana</option>
            <option value="Rajasthan">Rajasthan</option>
            <option value="Bihar">Bihar</option>
          </select>

          <select id="filter-status" onchange="applyFilters()" class="bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-amz-teal/40">
            <option value="ALL">All Order Statuses</option>
            <option value="Delivered">Delivered</option>
            <option value="Shipped">Shipped</option>
            <option value="Pending">Pending</option>
            <option value="Cancelled">Cancelled</option>
            <option value="Returned">Returned</option>
          </select>

          <span id="active-filter-badge" class="ml-auto hidden sm:inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-teal-50 text-amz-teal border border-teal-200 font-semibold">
            Showing <span id="filtered-count-pill">750</span> orders
          </span>
        </div>
      </header>

      <!-- MAIN WORKSPACE -->
      <main class="flex-1 p-4 sm:p-6 space-y-6 max-w-[1600px] w-full mx-auto">

        <!-- Empty State Banner (if filters match 0 orders) -->
        <div id="empty-state" class="hidden bg-white rounded-2xl border border-slate-200 p-10 text-center">
          <div class="w-12 h-12 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
          </div>
          <h3 class="text-base font-bold text-amz-navy">No matching orders found</h3>
          <p class="text-sm text-slate-500 mt-1">Try broadening one or more of your global filters to view performance data.</p>
          <button onclick="resetFilters()" class="mt-4 px-4 py-2 bg-amz-navy text-white text-xs font-semibold rounded-lg hover:bg-amz-slate">Reset All Filters</button>
        </div>

        <!-- ==================== TAB 1: EXECUTIVE OVERVIEW ==================== -->
        <section id="tab-overview" class="tab-panel space-y-6">
          <!-- 5 KPI Cards -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-5 gap-4">
            <!-- KPI 1: Revenue -->
            <div class="kpi-card bg-white rounded-xl border border-slate-200 p-4 shadow-xs">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Total Revenue</span>
                <span class="w-8 h-8 rounded-lg bg-amber-50 text-amz-orange flex items-center justify-center font-bold text-sm">₹</span>
              </div>
              <div id="kpi-revenue" class="mt-2 text-2xl font-extrabold text-amz-navy tracking-tight">₹0</div>
              <div class="mt-2 flex items-center justify-between text-xs">
                <span id="kpi-revenue-delta" class="inline-flex items-center gap-0.5 font-semibold text-amz-emerald">▲ 12.4%</span>
                <span class="text-slate-400">vs prior period</span>
              </div>
            </div>

            <!-- KPI 2: Net Profit & Margin -->
            <div class="kpi-card bg-white rounded-xl border border-slate-200 p-4 shadow-xs">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Net Profit</span>
                <span class="w-8 h-8 rounded-lg bg-emerald-50 text-amz-emerald flex items-center justify-center">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"/>
                  </svg>
                </span>
              </div>
              <div class="mt-2 flex items-baseline gap-2">
                <span id="kpi-profit" class="text-2xl font-extrabold text-amz-navy tracking-tight">₹0</span>
                <span id="kpi-margin-pill" class="text-[11px] font-bold px-1.5 py-0.5 rounded bg-emerald-50 text-emerald-700">0%</span>
              </div>
              <div class="mt-2 flex items-center justify-between text-xs">
                <span id="kpi-profit-delta" class="inline-flex items-center gap-0.5 font-semibold text-amz-emerald">▲ 8.2%</span>
                <span class="text-slate-400">margin health</span>
              </div>
            </div>

            <!-- KPI 3: Total Orders -->
            <div class="kpi-card bg-white rounded-xl border border-slate-200 p-4 shadow-xs">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Total Orders</span>
                <span class="w-8 
