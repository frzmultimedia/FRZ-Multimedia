<!DOCTYPE html><html lang="id"><head>
<meta charset="utf-8">
<meta content="width=device-width, initial-scale=1.0" name="viewport">
<title>FRZ Multimedia - Pricelist &amp; Rental Equipment Catalog</title>
<!-- Tailwind CSS v3 CDN with Forms and Container Queries -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brandNavy: '#0B1636',
            brandDarkNavy: '#060D22',
            brandRed: '#C51E26',
            brandRedHover: '#A6151C',
            brandAccentRed: '#FF2A38',
            brandBorder: '#E2E8F0',
            brandBg: '#F8FAFC'
          },
          fontFamily: {
            sans: ['Montserrat', 'system-ui', '-apple-system', 'Segoe UI', 'Roboto', 'sans-serif'],
            mono: ['JetBrains Mono', 'Menlo', 'monospace']
          }
        }
      }
    }
  </script>
<!-- Google Fonts: Montserrat for authentic FRZ branding typography -->
<link href="https://fonts.googleapis.com" rel="preconnect">
<link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,400;1,700&amp;display=swap" rel="stylesheet">
<style data-purpose="custom-branding-angles">
    .skew-header-badge {
      clip-path: polygon(0 0, 100% 0, 88% 100%, 0% 100%);
    }
    .skew-logo-tab {
      clip-path: polygon(12% 0, 100% 0, 100% 100%, 0% 100%);
    }
    .pill-category-badge {
      clip-path: polygon(10px 0%, 100% 0%, calc(100% - 10px) 100%, 0% 100%);
    }
    .catalog-sheet-shadow {
      box-shadow: 0 4px 20px -2px rgba(11, 22, 54, 0.08), 0 2px 6px -1px rgba(11, 22, 54, 0.04);
    }
  </style>
<style data-purpose="interactive-elements">
    .filter-tab.active {
      background-color: #0B1636;
      color: #ffffff;
      border-color: #0B1636;
    }
    .filter-tab:not(.active):hover {
      background-color: #F1F5F9;
      color: #0B1636;
    }
    .item-card {
      transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .item-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 28px -4px rgba(11, 22, 54, 0.12);
    }
  </style>
</head>
<body class="bg-[#F4F6F9] text-slate-800 antialiased font-sans flex flex-col min-h-screen">
<!-- BEGIN: TopNotificationBar -->
<!-- Operational contact ribbon and quick WhatsApp CTA -->
<div class="bg-brandDarkNavy text-slate-300 text-xs py-2 px-4 border-b border-white/10" data-purpose="top-contact-strip">
<div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
<div class="flex items-center space-x-6 flex-wrap gap-y-1">
<a class="hover:text-white flex items-center gap-1.5 transition-colors" href="tel:+6282134977970">
<svg class="w-3.5 h-3.5 text-brandAccentRed" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"></path></svg>
<span class="font-semibold text-slate-200">Phone / WA:</span> +62 821-3497-7970
        </a>
<a class="hover:text-white flex items-center gap-1.5 transition-colors" href="mailto:frzmultimedia@gmail.com">
<svg class="w-3.5 h-3.5 text-brandAccentRed" fill="currentColor" viewBox="0 0 24 24"><path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"></path></svg>
<span class="font-semibold text-slate-200">Email:</span> frzmultimedia@gmail.com
        </a>
<a class="hover:text-white flex items-center gap-1.5 transition-colors" href="https://instagram.com/fr_ztio" rel="noopener noreferrer" target="_blank">
<svg class="w-3.5 h-3.5 text-brandAccentRed" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"></path></svg>
<span class="font-semibold text-slate-200">Instagram:</span> @fr_ztio
        </a>
</div>
<div class="flex items-center space-x-3 text-xs">
<span class="inline-flex items-center px-2 py-0.5 rounded text-[10px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30">
<span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping mr-1"></span> UNIT READY YOGYAKARTA / JATENG
        </span>
<span class="text-slate-400 hidden sm:inline">Pricelist Active • Nov 2026</span>
</div>
</div>
</div>
<!-- END: TopNotificationBar -->
<!-- BEGIN: MainHeader -->
<!-- Authentic FRZ Multimedia Red/Navy Brand Header banner with navigation -->
<header class="bg-white sticky top-0 z-40 border-b border-slate-200 shadow-sm" data-purpose="site-header">
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
<div class="flex items-center justify-between h-20">
<!-- Left: Branding & Tagline -->
<div class="flex items-center gap-6">
<a class="flex items-center group focus:outline-none" href="#">
<!-- Exact FRZ Multimedia Header Graphic Motif -->
<div class="flex items-center shadow-md">
<div class="bg-brandRed text-white font-black tracking-widest text-lg sm:text-xl py-2 px-4 uppercase italic flex items-center">
                PRICELIST
              </div>
<div class="bg-brandDarkNavy text-white py-1 px-4 flex flex-col justify-center border-l-2 border-brandAccentRed">
<span class="text-xl sm:text-2xl font-extrabold tracking-tighter leading-none text-white flex items-center">
                  F<span class="text-brandAccentRed font-black italic">R</span>Z
                </span>
<span class="text-[9px] font-medium tracking-wider text-slate-300 uppercase leading-tight">Multimedia</span>
</div>
</div>
</a>
<!-- Internal Nav Links (Desktop) -->
<nav class="hidden lg:flex items-center space-x-1 pl-4 border-l border-slate-200 text-xs font-bold text-slate-700 uppercase tracking-wide">
<a class="px-3 py-2 rounded-md hover:text-brandRed hover:bg-slate-50 transition-colors" href="#catalog">Semua Gear</a>
<a class="px-3 py-2 rounded-md hover:text-brandRed hover:bg-slate-50 transition-colors" href="#camera-section">Camera &amp; Lensa</a>
<a class="px-3 py-2 rounded-md hover:text-brandRed hover:bg-slate-50 transition-colors" href="#lighting-section">Lighting</a>
<a class="px-3 py-2 rounded-md hover:text-brandRed hover:bg-slate-50 transition-colors" href="#audio-section">Audio</a>
<a class="px-3 py-2 rounded-md hover:text-brandRed hover:bg-slate-50 transition-colors" href="#visual-section">Visual &amp; Hub</a>
<a class="px-3 py-2 rounded-md hover:text-brandRed hover:bg-slate-50 transition-colors" href="#jaringan-section">Jaringan</a>
<a class="px-3 py-2 rounded-md text-brandRed hover:bg-red-50 transition-colors" href="#terms-section">Syarat Sewa</a>
</nav>
</div>
<!-- Right: Fast Inquire & Cart Trigger -->
<div class="flex items-center gap-3">
<a class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs uppercase px-4 py-2.5 rounded-lg shadow-sm transition-transform active:scale-95" href="https://wa.me/6282134977970?text=Halo%20FRZ%20Multimedia,%20saya%20ingin%20sewa%20peralatan%20..." rel="noopener noreferrer" target="_blank">
<svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.97.528 1.83.811 2.796.811 3.181 0 5.768-2.586 5.768-5.766 0-3.18-2.587-5.768-5.768-5.768zm0 10.364c-.878 0-1.745-.25-2.493-.722l-.178-.112-1.579.414.422-1.54-.117-.186c-.52-.828-.795-1.785-.795-2.452 0-2.535 2.062-4.597 4.74-4.597 2.678 0 4.74 2.062 4.74 4.597 0 2.536-2.062 4.598-4.739 4.598z"></path></svg>
<span class="hidden md:inline">WhatsApp Booking</span>
<span class="md:hidden">Booking</span>
</a>
<!-- Quick Cart Drawer Button -->
<button class="relative inline-flex items-center gap-2 bg-brandNavy hover:bg-brandDarkNavy text-white font-bold text-xs px-3.5 py-2.5 rounded-lg border border-slate-700 transition" id="open-cart-btn">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-linecap="round" stroke-linejoin="round"></path></svg>
<span class="hidden sm:inline">Keranjang Sewa</span>
<span class="bg-brandAccentRed text-white text-[11px] font-bold rounded-full h-5 w-5 flex items-center justify-center -ml-1" id="cart-counter-badge">0</span>
</button>
</div>
</div>
</div>
</header>
<!-- END: MainHeader -->
<!-- BEGIN: HeroPromoSection -->
<!-- Official Equipment Catalog Hero with Category Highlight Cards -->
<section class="bg-gradient-to-r from-brandDarkNavy via-brandNavy to-[#14234f] text-white pt-8 pb-10 px-4 sm:px-6 lg:px-8 relative overflow-hidden" data-purpose="catalog-hero">
<!-- Diagonal background decorative stripe matching FRZ print header -->
<div class="absolute -right-20 -top-24 w-96 h-96 bg-brandRed/15 rotate-12 blur-2xl pointer-events-none"></div>
<div class="absolute left-1/3 bottom-0 w-80 h-32 bg-blue-500/10 -skew-x-12 pointer-events-none"></div>
<div class="max-w-7xl mx-auto relative z-10">
<div class="flex flex-col md:flex-row md:items-end justify-between gap-6 pb-6 border-b border-white/10">
<div>
<div class="inline-flex items-center gap-2 px-3 py-1 bg-brandRed text-white text-[11px] font-extrabold uppercase tracking-widest rounded-sm mb-3">
            Katalog Sewa Resmi • Yogyakarta &amp; Jawa Tengah
          </div>
<h1 class="text-3xl sm:text-4xl lg:text-5xl font-black tracking-tight text-white uppercase">
            Equipment Rental <span class="text-brandAccentRed font-italic">FRZ Multimedia</span>
</h1>
<p class="mt-2 text-slate-300 max-w-2xl text-sm sm:text-base leading-relaxed">
            Sewa Kamera Sony Alpha &amp; Canon, Lensa G-Master, Gimbal Stabilizer, Lighting Studio, Mixer Audio Digital Midas, Sound Card Roland, Converter Video hingga Jaringan Siaran Langsung.
          </p>
</div>
<!-- Fast Specs Summary -->
<div class="flex items-center gap-3 self-start md:self-auto">
<div class="bg-white/10 backdrop-blur-sm border border-white/15 px-4 py-2.5 rounded-lg text-center">
<span class="block text-2xl font-black text-white">40+</span>
<span class="text-[10px] text-slate-300 uppercase tracking-wider font-semibold">Ready Gear</span>
</div>
<div class="bg-white/10 backdrop-blur-sm border border-white/15 px-4 py-2.5 rounded-lg text-center">
<span class="block text-2xl font-black text-emerald-400">100%</span>
<span class="text-[10px] text-slate-300 uppercase tracking-wider font-semibold">QC Tested</span>
</div>
<div class="bg-white/10 backdrop-blur-sm border border-white/15 px-4 py-2.5 rounded-lg text-center">
<span class="block text-2xl font-black text-brandAccentRed">24/7</span>
<span class="text-[10px] text-slate-300 uppercase tracking-wider font-semibold">Fast Response</span>
</div>
</div>
</div>
<!-- Quick Highlights Strip -->
<div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 mt-6 text-xs">
<div class="bg-white/5 border border-white/10 rounded-lg p-2.5 flex items-center gap-2">
<span class="w-2 h-2 rounded-full bg-brandAccentRed"></span>
<span class="font-medium text-slate-200">Sony Full-Frame A7C</span>
</div>
<div class="bg-white/5 border border-white/10 rounded-lg p-2.5 flex items-center gap-2">
<span class="w-2 h-2 rounded-full bg-brandAccentRed"></span>
<span class="font-medium text-slate-200">DJI RS 3 Mini Stabilizer</span>
</div>
<div class="bg-white/5 border border-white/10 rounded-lg p-2.5 flex items-center gap-2">
<span class="w-2 h-2 rounded-full bg-brandAccentRed"></span>
<span class="font-medium text-slate-200">Godox SL60W Bowens</span>
</div>
<div class="bg-white/5 border border-white/10 rounded-lg p-2.5 flex items-center gap-2">
<span class="w-2 h-2 rounded-full bg-brandAccentRed"></span>
<span class="font-medium text-slate-200">Midas MR18 Digital Mixer</span>
</div>
<div class="bg-white/5 border border-white/10 rounded-lg p-2.5 flex items-center gap-2">
<span class="w-2 h-2 rounded-full bg-brandAccentRed"></span>
<span class="font-medium text-slate-200">Roland Rubix 22 Audio</span>
</div>
<div class="bg-white/5 border border-white/10 rounded-lg p-2.5 flex items-center gap-2">
<span class="w-2 h-2 rounded-full bg-brandAccentRed"></span>
<span class="font-medium text-slate-200">HDMI &amp; BNC Live Feed</span>
</div>
</div>
</div>
</section>
<!-- END: HeroPromoSection -->
<!-- BEGIN: CatalogControlsSection -->
<!-- Search bar, live category tabs filter, sorting and availability toggles -->
<section class="bg-white border-b border-slate-200 sticky top-20 z-30 shadow-sm" data-purpose="catalog-controls" id="catalog">
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
<!-- Top Bar: Search and Sort Controls -->
<div class="flex flex-col md:flex-row items-stretch md:items-center justify-between gap-4 pb-3">
<!-- Search Input -->
<div class="relative flex-1">
<div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
<svg class="h-4 w-4 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" stroke-linecap="round" stroke-linejoin="round"></path></svg>
</div>
<input class="block w-full pl-10 pr-4 py-2.5 text-sm bg-slate-50 border border-slate-300 rounded-lg focus:ring-2 focus:ring-brandDarkNavy focus:border-brandDarkNavy focus:bg-white text-slate-800 placeholder-slate-400 transition" id="equipment-search" placeholder="Cari kamera, lensa, gimbal, mic, lighting, kabel, converter..." type="text">
</div>
<!-- Sort and Availability Toggle -->
<div class="flex items-center gap-3">
<div class="flex items-center bg-slate-100 p-1 rounded-lg border border-slate-200">
<label class="text-xs font-semibold text-slate-600 px-2" for="sort-select">Urutkan:</label>
<select class="text-xs font-medium bg-transparent border-0 py-1 pl-1 pr-7 text-slate-800 focus:ring-0 cursor-pointer" id="sort-select">
<option value="featured">Rekomendasi / Populer</option>
<option value="price-asc">Harga: Terendah ke Tertinggi</option>
<option value="price-desc">Harga: Tertinggi ke Terendah</option>
<option value="name-asc">Nama Alat (A-Z)</option>
</select>
</div>
<label class="flex items-center gap-2 cursor-pointer bg-slate-50 hover:bg-slate-100 border border-slate-200 px-3 py-2 rounded-lg text-xs font-semibold text-slate-700 select-none">
<input checked="" class="rounded text-brandRed focus:ring-brandRed h-3.5 w-3.5" id="filter-stock-only" type="checkbox">
<span>Ready Unit</span>
</label>
</div>
</div>
<!-- Category Filter Pills matching original catalog headings -->
<div class="flex items-center gap-2 overflow-x-auto pt-1 pb-1 text-xs no-scrollbar">
<button class="filter-tab active px-3.5 py-1.5 rounded-full font-bold border border-slate-300 transition-all shrink-0" data-category="all">
          Semua Peralatan <span class="ml-1 opacity-70">(32+)</span>
</button>
<button class="filter-tab px-3.5 py-1.5 rounded-full font-bold bg-white text-slate-700 border border-slate-300 transition-all shrink-0" data-category="camera">
          📷 Camera &amp; Lensa <span class="ml-1 opacity-70">(12)</span>
</button>
<button class="filter-tab px-3.5 py-1.5 rounded-full font-bold bg-white text-slate-700 border border-slate-300 transition-all shrink-0" data-category="lighting">
          💡 Lighting &amp; FX <span class="ml-1 opacity-70">(7)</span>
</button>
<button class="filter-tab px-3.5 py-1.5 rounded-full font-bold bg-white text-slate-700 border border-slate-300 transition-all shrink-0" data-category="audio">
          🎙️ Audio &amp; Sound <span class="ml-1 opacity-70">(5)</span>
</button>
<button class="filter-tab px-3.5 py-1.5 rounded-full font-bold bg-white text-slate-700 border border-slate-300 transition-all shrink-0" data-category="visual">
          🔌 Visual &amp; Converter <span class="ml-1 opacity-70">(8)</span>
</button>
<button class="filter-tab px-3.5 py-1.5 rounded-full font-bold bg-white text-slate-700 border border-slate-300 transition-all shrink-0" data-category="jaringan">
          🌐 Jaringan / Router <span class="ml-1 opacity-70">(4)</span>
</button>
<button class="filter-tab px-3.5 py-1.5 rounded-full font-bold bg-white text-slate-700 border border-slate-300 transition-all shrink-0" data-category="kabel-audio">
          🎛️ Audio Cables &amp; Adapters <span class="ml-1 opacity-70">(8)</span>
</button>
</div>
</div>
</section>
<!-- END: CatalogControlsSection -->
<!-- BEGIN: MainContentCatalog -->
<main class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 w-full">
<!-- Active Filter Counter & Live State Status -->
<div class="flex items-center justify-between mb-6 pb-2 border-b border-slate-200">
<div>
<h2 class="text-xl font-extrabold text-brandDarkNavy tracking-tight flex items-center gap-2" id="active-category-title">
<span>Katalog Seluruh Peralatan</span>
<span class="text-xs bg-brandNavy/10 text-brandNavy font-semibold px-2.5 py-0.5 rounded-full">Nov 2026 Pricelist</span>
</h2>
<p class="text-xs text-slate-500 mt-0.5">Semua tarif sewa tertera dihitung per 24 jam (1 Hari) pemakaian.</p>
</div>
<div class="text-xs font-semibold text-slate-600">
        Menampilkan <span class="font-bold text-brandRed" id="item-count-display">28</span> item peralatan
      </div>
</div>
<!-- Catalog Cards Grid -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6" id="equipment-grid">
<!-- ITEM 1: Sony A7C & Sony 50mm Set (Image 4) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="Sony A7C &amp; Sony 50mm f1.8 Set" data-price="350000" data-purpose="equipment-card">
<div class="p-4">
<!-- Card Header & Badge -->
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              CAMERA
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full flex items-center gap-1">
<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Ready Unit
            </span>
</div>
<!-- Product Media Image from Provided Dataset -->
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Sony A7C dan Sony 50mm f1.8 Set" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAc_m5DV7Bcpdktjq-5VEH_3e8Yjsn9OoBkB44r9jfU4pcmQSriRgt7wXtu_dTHsUxTLOQtEK3r3px3nSfRpTQHjB68p3mtjZQIorLatrZiHHHWxG3LS6pcJkijZA2i01NuKElGJuxruhys36-2GKN5nBt8E8cJjl2d4DKErPVNK3DANR3A1u6JI13OZW3oCZRDA4gF0cm-HgAhwxI-s6Vixrgim9FXstVOc5WAYuBDX-wmUP_xC9vN">
</div>
<!-- Title and Specs from Sheet -->
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SONY A7C &amp; SONY 50mm f1,8 <span class="text-xs text-brandRed font-bold">(set)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Body Sony Alpha 7C Full-Frame</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Lensa Sony FE 50mm f/1.8 Prime</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Charger &amp; Baterai Original</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 350.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Sony A7C &amp; Sony 50mm f1.8 (set)', 350000, 'CAMERA')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 2: Sony A7C Body (Image 5) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="Sony A7C Body" data-price="285000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              CAMERA
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full flex items-center gap-1">
<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Ready Unit
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Sony A7C Body Kamera FRZ Multimedia" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDH21Sq7-gevor8iTGIMHvfenq7EEyHJzeXCRxGO3ez40_-Ay3TjtbidKaD61-YgE8ptF8M-hHmd3akgDtPU0spNe7Ua-OWWQhLj2B9Xx4tW9S442Y1I8t8MnUpLLUe_-A59gNEaTZCXN5w0K4oA4vEXA-G5P2y9keoGAYS7jcee6dchfmFgCdAz_6m4NkCUW3PZ1FdHGXHaYv6KrTPjrSRSusjDhu6xRyLvxvS8_ndEOJr6GMSh8qr">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SONY A7C <span class="text-xs text-slate-500 font-bold">(BODY)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Charger External/Direct</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Baterai NP-FZ100</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Strap &amp; Body Cap</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 285.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Sony A7C (BODY)', 285000, 'CAMERA')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 3: Sony A6700 Body (Image 7) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="Sony A6700 Body" data-price="230000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              CAMERA
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full flex items-center gap-1">
<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Ready Unit
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Sony A6700 Body Kamera" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBnhcPi_1C260XrlMQ7PW8nSHt-zhXqqvl9XYgnzOq24Z2hJ1pp54ua44uYj2oJAxqqM5C3ubBWRxiCJzZk3cGy4SymEV8Oq5562tSA0Pt9lr0mxUd13L_ntfbTAARTOmSWTSHdeyOV7gh_GWRzRvsaJ8e1xOzyb0L67wxKkX6fD0XtGJR8MO246rEiIPLzIaCXhmZcjyDiXpF37Dp4sH1byQDr_hEHNMY3y5sh9A-GPv049dHCcEiC">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SONY A6700 <span class="text-xs text-slate-500 font-bold">(BODY)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Charger &amp; Kabel Data</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Baterai Original NP-FZ100</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 4K 120p / AI Autofocus Sensor</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 230.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Sony A6700 (BODY)', 230000, 'CAMERA')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 4: Canon 60D Body (Image 10) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="Canon 60D Body" data-price="110000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              CAMERA
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full flex items-center gap-1">
<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Ready Unit
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Canon 60D Body Kamera" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDpJoh5CzONwu81WR1SlFsiQjJdJf0-x6NSZfPCbVPCH5hYrQHtJ4NPE31oXZj5GysqLUUvJk9-u6f4TyGeqGwMREXfH_Ncuo_lMK8P_sIzNFEGSAYQkdFVgfdWG3lJEgTj-HuDAwV_JJMt7Ng_1DI8mmjdy2kjRVjf0nWfECjyY6OC0tjy8yWuMIxy2OZceYUXPBF7xxFuIhNon47A027Jb9d95pCtsVAq24GiHo-a8Xi1lJ2QNJ5u">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            CANON 60D <span class="text-xs text-slate-500 font-bold">(BODY)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Charger Canon LP-E6</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Baterai LP-E6</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Strap &amp; Tutup Body</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 110.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Canon 60D (BODY)', 110000, 'CAMERA')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 5: Sony 24-70 GM II Unit (Image 5) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="Sony 24-70 GM ii Unit" data-price="280000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              LENS (FE MOUNT)
            </span>
<span class="text-[10px] font-bold text-amber-700 bg-amber-50 border border-amber-200 px-2 py-0.5 rounded-full">
              Flagship GM
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Sony 24-70 GM II Lens" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDH21Sq7-gevor8iTGIMHvfenq7EEyHJzeXCRxGO3ez40_-Ay3TjtbidKaD61-YgE8ptF8M-hHmd3akgDtPU0spNe7Ua-OWWQhLj2B9Xx4tW9S442Y1I8t8MnUpLLUe_-A59gNEaTZCXN5w0K4oA4vEXA-G5P2y9keoGAYS7jcee6dchfmFgCdAz_6m4NkCUW3PZ1FdHGXHaYv6KrTPjrSRSusjDhu6xRyLvxvS8_ndEOJr6GMSh8qr">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SONY 24-70 GM ii <span class="text-xs text-slate-500 font-bold">(UNIT)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Lensa G Master Generasi II</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Lens Hood &amp; Lens Caps</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Aperture f/2.8 Constant</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 280.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Sony 24-70 GM ii (UNIT)', 280000, 'LENS')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 6: DJI RS 3 MINI (Image 7) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="DJI RS 3 Mini Set" data-price="140000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              GIMBAL STABILIZER
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full">
              Full Set
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="DJI RS 3 Mini Gimbal Stabilizer" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBnhcPi_1C260XrlMQ7PW8nSHt-zhXqqvl9XYgnzOq24Z2hJ1pp54ua44uYj2oJAxqqM5C3ubBWRxiCJzZk3cGy4SymEV8Oq5562tSA0Pt9lr0mxUd13L_ntfbTAARTOmSWTSHdeyOV7gh_GWRzRvsaJ8e1xOzyb0L67wxKkX6fD0XtGJR8MO246rEiIPLzIaCXhmZcjyDiXpF37Dp4sH1byQDr_hEHNMY3y5sh9A-GPv049dHCcEiC">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            DJI RS 3 MINI <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> DJI RS 3 MINI SET &amp; Tripod</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> USB TYPE C TO C &amp; A TO C</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Baut Cadangan &amp; Quick Plate</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 140.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('DJI RS 3 MINI (1 SET)', 140000, 'GIMBAL')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 7: Zhiyun Weebill S (Image 5) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="Zhiyun Weebill S" data-price="150000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              GIMBAL STABILIZER
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full">
              Full Set
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Zhiyun Weebill S Gimbal" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDH21Sq7-gevor8iTGIMHvfenq7EEyHJzeXCRxGO3ez40_-Ay3TjtbidKaD61-YgE8ptF8M-hHmd3akgDtPU0spNe7Ua-OWWQhLj2B9Xx4tW9S442Y1I8t8MnUpLLUe_-A59gNEaTZCXN5w0K4oA4vEXA-G5P2y9keoGAYS7jcee6dchfmFgCdAz_6m4NkCUW3PZ1FdHGXHaYv6KrTPjrSRSusjDhu6xRyLvxvS8_ndEOJr6GMSh8qr">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            Zhiyun Weebill S <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Zhiyun Weebill S Unit</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Baterai &amp; Charger External</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Tas Hardcase Bawaan</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 150.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Zhiyun Weebill S (1 set)', 150000, 'GIMBAL')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 8: Godox SL60W Set (Image 20) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="lighting" data-name="Godox SL60W 1 Set" data-price="100000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              LIGHTING
            </span>
<span class="text-[10px] font-bold text-blue-600 bg-blue-50 border border-blue-200 px-2 py-0.5 rounded-full">
              Studio Continuous
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Godox SL60W Lampu Studio" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuANzC1Uq-4vdQo7PqlDlNDv_faP63JOmm7jU9ew1gljCh7PMQA-YijEv0CYoL-cBy1mr-3rAZ9eg_BiKB0og7z0WRTQSdYn0SmRspCl4bE4f1naYqinH9lSC9RGmfd82eI5x0zvZx0V17lFVbLhhMIIWPeyTsBeotgjklLnf2DwVxAmqReWvj-qP2n1fJ6ZcR7w2hAgkeG_0Vgyn4qfhjtU2OzKDIg6yMDUqEYJgDwncYod5xvCv0ja">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            GODOX SL60W <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> GODOX SL60W + Kabel Power</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Reflector + Penutup Lampu</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Lightstand Takara spirit 3 + Overlength</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 100.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('GODOX SL60W (1 SET)', 100000, 'LIGHTING')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 9: Inbex IL100S (Image 20) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="lighting" data-name="INBEX IL100S 1 Set" data-price="60000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              LIGHTING
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Single Set
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="INBEX IL100S Light" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuANzC1Uq-4vdQo7PqlDlNDv_faP63JOmm7jU9ew1gljCh7PMQA-YijEv0CYoL-cBy1mr-3rAZ9eg_BiKB0og7z0WRTQSdYn0SmRspCl4bE4f1naYqinH9lSC9RGmfd82eI5x0zvZx0V17lFVbLhhMIIWPeyTsBeotgjklLnf2DwVxAmqReWvj-qP2n1fJ6ZcR7w2hAgkeG_0Vgyn4qfhjtU2OzKDIg6yMDUqEYJgDwncYod5xvCv0ja">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            INBEX IL100S <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> INBEX IL100S + Kabel Power</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Softbox Lantern / Bowens</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Lightstand + Overlength</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 60.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('INBEX IL100S (1 SET)', 60000, 'LIGHTING')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 10: Inbex IL100S (2 Set) (Image 20) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="lighting" data-name="INBEX IL100S 2 Set" data-price="100000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              LIGHTING
            </span>
<span class="text-[10px] font-bold text-brandRed bg-red-50 border border-red-200 px-2 py-0.5 rounded-full">
              Hemat 2 Set
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="INBEX IL100S 2 Set Package" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuANzC1Uq-4vdQo7PqlDlNDv_faP63JOmm7jU9ew1gljCh7PMQA-YijEv0CYoL-cBy1mr-3rAZ9eg_BiKB0og7z0WRTQSdYn0SmRspCl4bE4f1naYqinH9lSC9RGmfd82eI5x0zvZx0V17lFVbLhhMIIWPeyTsBeotgjklLnf2DwVxAmqReWvj-qP2n1fJ6ZcR7w2hAgkeG_0Vgyn4qfhjtU2OzKDIg6yMDUqEYJgDwncYod5xvCv0ja">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            INBEX IL100S <span class="text-xs text-brandRed font-bold">(2 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> INBEX IL100S (2) + Power (2)</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Softbox (2 unit)</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Lightstand (2) + Overlength (2)</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 100.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('INBEX IL100S (2 SET)', 100000, 'LIGHTING')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 11: TL24W (1 Set) (Image 20) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="lighting" data-name="TL24W RGB Tube Light Set" data-price="100000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              LIGHTING &amp; FX
            </span>
<span class="text-[10px] font-bold text-purple-600 bg-purple-50 px-2 py-0.5 rounded-full">
              Tube FX
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="TL24W Tube Light Set" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuANzC1Uq-4vdQo7PqlDlNDv_faP63JOmm7jU9ew1gljCh7PMQA-YijEv0CYoL-cBy1mr-3rAZ9eg_BiKB0og7z0WRTQSdYn0SmRspCl4bE4f1naYqinH9lSC9RGmfd82eI5x0zvZx0V17lFVbLhhMIIWPeyTsBeotgjklLnf2DwVxAmqReWvj-qP2n1fJ6ZcR7w2hAgkeG_0Vgyn4qfhjtU2OzKDIg6yMDUqEYJgDwncYod5xvCv0ja">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            TL24W <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kabel Type C + Diffuser Buram</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Diffuser Antiglare + Honeycomb grid</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Storage Protective Bag</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 100.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('TL24W (1 SET)', 100000, 'LIGHTING')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 12: PAR LED 54x3 FULL COLOR (Image 19) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="lighting" data-name="PAR LED 54X3 Full Color" data-price="100000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              STAGE LIGHTING
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              RGB Color
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Par LED 54x3 Full Color" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuArnoXC4an9005wiHFy0xxAKea90qwD9jSovKrfFJ0zczXLd57TRxIrci4jixFTZkSD7zkaTdC2n1k7SwnwsmZJn4q-bjDfPLz7Z1c1cpzAr3WeWRVLl5DbC3KUMkfMJtM-gO8-qCYdut95a51rJxkX56sWHKpIAu-l2gYMsoVjOjDmkTRqUA7jtMZ5ZDqyKHbJ1pckF54CvEEwRXngrKZUlOaIxeGcT7DcxrrXkMhe81L6bOmNz997">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            PAR LED 54X3 FULL COLOR
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> PAR LED 54X3 FULL COLOUR</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kabel Power + DMX Loop Ready</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Floor Bracket Included</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 100.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('PAR LED 54X3 FULL COLOR', 100000, 'LIGHTING')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 13: Smoke Mesin 400W (Image 19) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="lighting" data-name="Smoke Mesin 400W Support" data-price="50000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              SUPPORT / FX
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Stage Effect
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Mesin Asap Smoke Machine 400W" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuArnoXC4an9005wiHFy0xxAKea90qwD9jSovKrfFJ0zczXLd57TRxIrci4jixFTZkSD7zkaTdC2n1k7SwnwsmZJn4q-bjDfPLz7Z1c1cpzAr3WeWRVLl5DbC3KUMkfMJtM-gO8-qCYdut95a51rJxkX56sWHKpIAu-l2gYMsoVjOjDmkTRqUA7jtMZ5ZDqyKHbJ1pckF54CvEEwRXngrKZUlOaIxeGcT7DcxrrXkMhe81L6bOmNz997">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            Smoke Mesin 400W
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Smoke Mesin 400W Unit</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kabel Power</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Remote Wired Trigger</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 50.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Smoke Mesin 400W', 50000, 'SUPPORT')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 14: SOUND CARD ROLAND RUBIX 22 (Image 18) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="audio" data-name="Sound Card Roland Rubix 22" data-price="100000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              AUDIO INTERFACE
            </span>
<span class="text-[10px] font-bold text-emerald-600 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full">
              Studio Grade
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Sound Card Roland Rubix 22" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCCeXkCC_sqSU8bZQdTnoqGd8tjZXgA4TJ-HWrilSYqynudIa05kjUyXgCci_c7UkuEJMnBmbc6oo6e8ykVt7EHTibbs2U1cqtkoofcFwrxW_MpTsjylwV0RwsENIT8W92Qz7PipnTV0zvNplTkLl6vKJjJ9fHztBfe79v-Ev-5nHiJ5vR01Q9XLEHmndjufcPV_vjhZY9skbMoQBY070eHBbJiUmDQJlJ6kgEluU-iP7M8GijHZEpG">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SOUND CARD ROLAND RUBIX 22
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> ROLAND RUBIX 22 (2 In / 2 Out)</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kabel Data USB</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Storage Bag Bagian Dalam</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 100.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Sound Card Roland Rubix 22', 100000, 'AUDIO')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 15: SHURE SM58 Dynamic Mic (Image 18) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="audio" data-name="Shure SM58 Mic" data-price="55000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              AUDIO MICROPHONE
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Industry Standard
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Shure SM58 Vocal Microphone" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCCeXkCC_sqSU8bZQdTnoqGd8tjZXgA4TJ-HWrilSYqynudIa05kjUyXgCci_c7UkuEJMnBmbc6oo6e8ykVt7EHTibbs2U1cqtkoofcFwrxW_MpTsjylwV0RwsENIT8W92Qz7PipnTV0zvNplTkLl6vKJjJ9fHztBfe79v-Ev-5nHiJ5vR01Q9XLEHmndjufcPV_vjhZY9skbMoQBY070eHBbJiUmDQJlJ6kgEluU-iP7M8GijHZEpG">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SHURE SM58
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> SHURE SM58 Original</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Swivel Stand Adapter</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Storage Zipper Bag</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 55.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('SHURE SM58', 55000, 'AUDIO')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 16: M-VAVE SMC-PAD (Image 11) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="audio" data-name="M-VAVE SMC-PAD Midi Controller" data-price="30000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              MIDI CONTROLLER
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              1 Set
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="M-VAVE SMC-PAD Controller" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuACRAulCAUoCkRon79lmu6a1UU522NRqt4K3C629OVQR3P00Dwjrzm0iZNo7cm2r_cqbQKaoG6z7pa0USDDV6WlyfQfQvflxy4RkxZIirGss4ogZZ-2MwNGNWqN9qPWv3w0hLpepV-9_vWZwXNBwDKn8nQ6Mm7m6_wk2nBTCKE9WjQ6zhb1daax_9Xuv9ENAADRs7pF_dMfN2K04Z715NWOe3_I2GmGJ664b564SCDdxX2_G4OEaVF7">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            M-VAVE SMC-PAD <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> M-VAVE SMC-PAD Controller</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> USB A TO TYPE C Cable</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 16 RGB Drum Pads</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 30.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('M-VAVE SMC-PAD (1 SET)', 30000, 'AUDIO')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 17: M-VAVE SMC-MIXER (Image 11) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="audio" data-name="M-VAVE SMC-MIXER" data-price="30000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              MIDI CONTROLLER
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              1 Set
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="M-VAVE SMC-MIXER Controller" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuACRAulCAUoCkRon79lmu6a1UU522NRqt4K3C629OVQR3P00Dwjrzm0iZNo7cm2r_cqbQKaoG6z7pa0USDDV6WlyfQfQvflxy4RkxZIirGss4ogZZ-2MwNGNWqN9qPWv3w0hLpepV-9_vWZwXNBwDKn8nQ6Mm7m6_wk2nBTCKE9WjQ6zhb1daax_9Xuv9ENAADRs7pF_dMfN2K04Z715NWOe3_I2GmGJ664b564SCDdxX2_G4OEaVF7">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            M-VAVE SMC-MIXER <span class="text-xs text-brandRed font-bold">(1 SET)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> M-VAVE SMC-MIXER Unit</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> USB A TO TYPE C</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Motorized Style Fader Control</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 30.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('M-VAVE SMC-MIXER (1 SET)', 30000, 'AUDIO')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 18: USB CAPTURE CARD WITH AUDIO (Image 12) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="visual" data-name="USB Capture Card With Audio" data-price="15000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              VISUAL / CAPTURE
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Full HD 1080p
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="USB Capture Card with Audio" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCPnkYU6yuN9_X5wGFcqrLNz2kWsmEN_uyR7-2q_rYCm0rYdcvRoSErn7zhSevCVDVRn--t5CULUXBYahamMbGNGw5R7sxKcWBhjy_ryAImBYr5G3bPHsZTP3mnhgO4d1q7wQ6vcbn1Jt1sK6DRWSPbJ8achBJR-lsS2b6HAoe9TJ6Q4GY_WXBAFUWDgk55sQlHSLFlTvv-rxU-F5b7nYezfIFAhXgWK6B56tDAeqG3FU2nwbMtO-6P">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            USB CAPTURE CARD WITH AUDIO <span class="text-xs text-brandRed font-bold">(1 UNIT)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> USB CAPTURE CARD Unit</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> USB TO USB Cable</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> USB TO MICRO USB</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 15.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('USB CAPTURE CARD WITH AUDIO', 15000, 'VISUAL')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 19: Converter BNC TO HDMI (Image 12) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="visual" data-name="Converter BNC TO HDMI" data-price="15000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              CONVERTER
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              1 Unit
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Converter BNC TO HDMI" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCPnkYU6yuN9_X5wGFcqrLNz2kWsmEN_uyR7-2q_rYCm0rYdcvRoSErn7zhSevCVDVRn--t5CULUXBYahamMbGNGw5R7sxKcWBhjy_ryAImBYr5G3bPHsZTP3mnhgO4d1q7wQ6vcbn1Jt1sK6DRWSPbJ8achBJR-lsS2b6HAoe9TJ6Q4GY_WXBAFUWDgk55sQlHSLFlTvv-rxU-F5b7nYezfIFAhXgWK6B56tDAeqG3FU2nwbMtO-6P">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            Converter BNC TO HDMI <span class="text-xs text-brandRed font-bold">(1 UNIT)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Converter BNC TO HDMI Hardware</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kabel USB Power Dedicated</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Low Latency Broadcast Output</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 15.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Converter BNC TO HDMI (1 UNIT)', 15000, 'VISUAL')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 20: Tplink TL-WR844N Router (Image 16) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="jaringan" data-name="Tplink TL-WR844N Router" data-price="20000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              JARINGAN
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              300 Mbps
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Tplink TL-WR844N Router" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBiwnBEK3InOmFjIw-j3rbfn5p5dIXjODAkGPTuh27cxOLxq-vtM1qS_Rf3Avg-OZvGz3ar2hk0k9_zwPXc670FMbWpe7nibXragkps0ZEyT5eQYrBAW6ldYn7I_edKRKo1mheekEAn6zfYP4zQLni4xhpVqDuJR7k72Mw4_RSl0vKPKL-3fisp5zuNEAM7kwiXCmaE1ue47nbJgOKjEHWu6Y4FDK5VkQqrjgJuoJzcZ3lEeCcLckzY">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            Tplink TL-WR844N Router
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Tplink TL-WR844N Wireless N</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Power adaptor original</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kabel Lan Cat 5 Included</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 20.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Tplink TL-WR844N Router', 20000, 'JARINGAN')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 21: Tplink Switch Hub 8 Port (Image 16) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="jaringan" data-name="Tplink swich hub 8 port" data-price="15000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              JARINGAN
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              8 Port Hub
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Tplink Switch hub 8 port" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBiwnBEK3InOmFjIw-j3rbfn5p5dIXjODAkGPTuh27cxOLxq-vtM1qS_Rf3Avg-OZvGz3ar2hk0k9_zwPXc670FMbWpe7nibXragkps0ZEyT5eQYrBAW6ldYn7I_edKRKo1mheekEAn6zfYP4zQLni4xhpVqDuJR7k72Mw4_RSl0vKPKL-3fisp5zuNEAM7kwiXCmaE1ue47nbJgOKjEHWu6Y4FDK5VkQqrjgJuoJzcZ3lEeCcLckzY">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            Tplink swich hub 8 port <span class="text-xs text-brandRed font-bold">(1 unit)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Tplink swich hub 8 port</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Power adaptor original</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 10/100 Mbps RJ45 Ports</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 15.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('Tplink swich hub 8 port (1 unit)', 15000, 'JARINGAN')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 22: HDMI TO HDMI PREMIUM 1-1,5m (Image 14) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="visual" data-name="HDMI TO HDMI PREMIUM 1-1.5M" data-price="10000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              VISUAL CABLE
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Braided 4K
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="HDMI TO HDMI PREMIUM Cable" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBtK4u13W1cjaB6GmmwXAdtTlD-RwGoJn7Cr3D_014xT-ehJbI6FAREgvc46kRSrIg4YXtrGNS9c_iujBuqP8cgoLgmJbilVYRsdxIh0iStdD4JXBIVhn1MHBNIAs4AURrdFCCTib0HFOqhFUlEicGGDzM3Hhrcl3mlYr8692ul6Jg6Z4Uq-kvmGQusrq9_0Z-lF1UcEUIQzBXvYgnePGd4eD40hijdC2yLWnf2F9wmd8RTjfkSilBM">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            HDMI TO HDMI PREMIUM <span class="text-xs text-brandRed font-bold">(1 UNIT)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Panjang: 1 - 1,5 METER</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Gold Plated Connector</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> High Speed Nylon Braided</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 10.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('HDMI TO HDMI PREMIUM (1 UNIT)', 10000, 'VISUAL')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 23: XLR M TO F 7M & 15-20M (Image 18) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="kabel-audio" data-name="XLR M TO F Cable" data-price="15000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              AUDIO CABLE
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Balanced Mic
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="XLR Male to Female Audio Cable" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCCeXkCC_sqSU8bZQdTnoqGd8tjZXgA4TJ-HWrilSYqynudIa05kjUyXgCci_c7UkuEJMnBmbc6oo6e8ykVt7EHTibbs2U1cqtkoofcFwrxW_MpTsjylwV0RwsENIT8W92Qz7PipnTV0zvNplTkLl6vKJjJ9fHztBfe79v-Ev-5nHiJ5vR01Q9XLEHmndjufcPV_vjhZY9skbMoQBY070eHBbJiUmDQJlJ6kgEluU-iP7M8GijHZEpG">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            XLR M TO F <span class="text-xs text-slate-500 font-bold">(7M / 15-20M)</span>
</h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 7 METER: <strong class="text-brandNavy">RP 15.000</strong></li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 15 - 20 METER: <strong class="text-brandNavy">RP 30.000</strong></li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Low Noise Audio Screening</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Mulai Dari:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 15.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('XLR M TO F (7 METER)', 15000, 'AUDIO CABLE')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 24: XLR Female TO TS (Image 2) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="kabel-audio" data-name="XLR Female TO TS Cable" data-price="15000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              AUDIO CABLE
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Mic to Jack
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="XLR Female TO TS Cable" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAd5su75LAtewK6rh5RxikeD9oHyiYnMePibKE8dtQFSfq0zIjlNjedYQf8BBSAqHM45b6jF8dkGEegh4nIRokFdAmb2bb6lnF-Jp7RzdMVKYY3Gy8Dk8jKtsYCkqVs9Yb4LiwBRmuXQMfh8MoB1iI_B94u4aFCA5Q7abN4kKveYYLJ4iLt0Ed9jwoHkkzfYTW0GpzGdfIntty1KSnVbfoF_K9e2VHOpUq_twk5dDHqGCfLtnomLEsk">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            XLR Female TO TS
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> XLR Female to 6.35mm TS Mono</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Solderan Presisi &amp; Heavy-Duty</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Panjang Standar Stage</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 15.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('XLR Female TO TS', 15000, 'AUDIO CABLE')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 25: STEREO XLR Male TO Male 3.5mm (Image 3) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="kabel-audio" data-name="STEREO XLR Male TO Male 3.5 mm" data-price="15000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              AUDIO CONVERTER
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Stereo Splitter
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Stereo XLR Male to Male 3.5mm" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuD6br3_if-H5S4q7odGwY1eyzxOWgZAGSo8pKKSuR1z9ZSUeA7ZlNvq2PPnMYiaRcelezKt9U1lzlne-G0VyejY3CWzyJjogjTaBd17YbhbDTW69KF3znMIoLb_uTAlxtSVjieonvqxe6NFAJ33hMbYsnBLIEIBaeQyYU1Iz_K92pEgpoJIIXx3SmCHEGColvIGlZ9u2Yj6U6-xwdpxcwuPOqLpLIWjeUM84yhF2oIzeB2u3BytIKa1">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            STEREO XLR Male TO Male 3,5 mm
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Dual XLR Male ke Mini Jack 3.5mm</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Ideal dari Audio Mixer ke Kamera</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Jack Gold-Plated</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 15.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('STEREO XLR Male TO Male 3.5mm', 15000, 'AUDIO CABLE')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 26: 3.5 mm extension & 3.5mm to 3.5mm (Image 3) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="kabel-audio" data-name="3.5 mm extension Cable" data-price="5000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              AUDIO CABLE
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              Aux Jack
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="3.5mm extension aux cable" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuD6br3_if-H5S4q7odGwY1eyzxOWgZAGSo8pKKSuR1z9ZSUeA7ZlNvq2PPnMYiaRcelezKt9U1lzlne-G0VyejY3CWzyJjogjTaBd17YbhbDTW69KF3znMIoLb_uTAlxtSVjieonvqxe6NFAJ33hMbYsnBLIEIBaeQyYU1Iz_K92pEgpoJIIXx3SmCHEGColvIGlZ9u2Yj6U6-xwdpxcwuPOqLpLIWjeUM84yhF2oIzeB2u3BytIKa1">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            3.5 mm extension / AUX Cable
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 3.5 mm extension male to female</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Opsi: 3.5mm to 3.5mm male-male</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> TRS To 3.5mm Female adapter</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 5.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('3.5 mm extension / AUX Cable', 5000, 'AUDIO CABLE')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 27: SDHC SANDISK EXTREME PRO 32 GB (Image 4) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="SDHC Sandisk Extreme Pro 32 GB" data-price="30000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              STORAGE / SD CARD
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              95 MB/s V30
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="SDHC SanDisk Extreme Pro 32GB" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAc_m5DV7Bcpdktjq-5VEH_3e8Yjsn9OoBkB44r9jfU4pcmQSriRgt7wXtu_dTHsUxTLOQtEK3r3px3nSfRpTQHjB68p3mtjZQIorLatrZiHHHWxG3LS6pcJkijZA2i01NuKElGJuxruhys36-2GKN5nBt8E8cJjl2d4DKErPVNK3DANR3A1u6JI13OZW3oCZRDA4gF0cm-HgAhwxI-s6Vixrgim9FXstVOc5WAYuBDX-wmUP_xC9vN">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            SDHC SANDISK EXTREME PRO 32 GB
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Kecepatan 95 MB/s Class 10 U3 V30</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Sangat stabil untuk 4K Video Shooting</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Original SanDisk Case Included</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 30.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('SDHC SANDISK EXTREME PRO 32 GB', 30000, 'STORAGE')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
<!-- ITEM 28: MICRO SD LEXAR BLUE PLUS 32 GB (Image 4) -->
<article class="item-card bg-white rounded-xl border border-slate-200 catalog-sheet-shadow flex flex-col justify-between overflow-hidden relative group" data-category="camera" data-name="MICRO SD LEXAR BLUE PLUS 32 GB" data-price="25000" data-purpose="equipment-card">
<div class="p-4">
<div class="flex items-center justify-between mb-3">
<span class="inline-block bg-brandDarkNavy text-white text-[10px] font-black uppercase tracking-wider px-2.5 py-1 rounded">
              STORAGE / MICRO SD
            </span>
<span class="text-[10px] font-bold text-slate-600 bg-slate-100 px-2 py-0.5 rounded-full">
              100 MB/s
            </span>
</div>
<div class="h-44 bg-slate-50 rounded-lg flex items-center justify-center p-2 mb-3 border border-slate-100 overflow-hidden">
<img alt="Lexar Blue Plus 32GB Micro SD" class="max-h-full max-w-full object-contain group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAc_m5DV7Bcpdktjq-5VEH_3e8Yjsn9OoBkB44r9jfU4pcmQSriRgt7wXtu_dTHsUxTLOQtEK3r3px3nSfRpTQHjB68p3mtjZQIorLatrZiHHHWxG3LS6pcJkijZA2i01NuKElGJuxruhys36-2GKN5nBt8E8cJjl2d4DKErPVNK3DANR3A1u6JI13OZW3oCZRDA4gF0cm-HgAhwxI-s6Vixrgim9FXstVOc5WAYuBDX-wmUP_xC9vN">
</div>
<h3 class="font-extrabold text-brandDarkNavy text-base leading-tight mb-2">
            MICRO SD LEXAR BLUE PLUS 32 GB
          </h3>
<ul class="text-xs text-slate-600 space-y-1 mb-4">
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Termasuk SD Adapter Original</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> 100MB/s Speed Read C10/UHS-I</li>
<li class="flex items-center gap-1.5"><span class="w-1 h-1 bg-brandRed rounded-full"></span> Cocok untuk Action Cam, Drone &amp; Audio</li>
</ul>
</div>
<div class="p-4 bg-slate-50 border-t border-slate-100 flex flex-col gap-3">
<div class="flex items-baseline justify-between">
<span class="text-[11px] font-medium text-slate-500 uppercase">Tarif Sewa:</span>
<div class="text-right">
<span class="text-lg font-black text-brandNavy">RP 25.000</span>
<span class="text-[10px] text-slate-500 font-bold uppercase">/Day</span>
</div>
</div>
<button class="w-full bg-brandNavy hover:bg-brandDarkNavy text-white text-xs font-bold py-2.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-2" onclick="addToCart('MICRO SD LEXAR BLUE PLUS 32 GB', 25000, 'STORAGE')">
<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 4v16m8-8H4" stroke-linecap="round" stroke-linejoin="round"></path></svg>
            Tambah ke Keranjang
          </button>
</div>
</article>
</div>
<!-- Empty State for Search Filter -->
<div class="hidden py-16 text-center bg-white rounded-xl border border-dashed border-slate-300 mt-6" id="no-results-banner">
<svg class="w-12 h-12 text-slate-400 mx-auto mb-3" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M9.75 9.75l4.5 4.5m0-4.5l-4.5 4.5M21 12a9 9 0 11-18 0 9 9 0 0118 0z" stroke-linecap="round" stroke-linejoin="round"></path></svg>
<h3 class="text-lg font-bold text-slate-700">Gear Tidak Ditemukan</h3>
<p class="text-sm text-slate-500 mt-1">Coba gunakan kata kunci lain atau hubungi admin via WhatsApp untuk ketersediaan unit khusus.</p>
<button class="mt-4 px-4 py-2 bg-brandNavy text-white text-xs font-bold rounded-lg hover:bg-brandDarkNavy transition" onclick="resetFilters()">
        Reset Pencarian
      </button>
</div>
</main>
<!-- END: MainContentCatalog -->
<!-- BEGIN: StickyCartDrawer -->
<!-- Fast booking slide drawer with rental day multiplier and direct WhatsApp pre-filled format -->
<aside class="fixed inset-y-0 right-0 max-w-md w-full bg-white shadow-2xl z-50 transform translate-x-full transition-transform duration-300 ease-in-out flex flex-col border-l border-slate-200" data-purpose="rental-cart-modal" id="cart-drawer">
<!-- Drawer Header -->
<div class="p-5 bg-brandDarkNavy text-white flex items-center justify-between border-b border-brandRed">
<div class="flex items-center gap-2">
<svg class="w-5 h-5 text-brandAccentRed" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-linecap="round" stroke-linejoin="round"></path></svg>
<h3 class="font-black text-base uppercase tracking-wider">Daftar Sewa Anda</h3>
</div>
<button class="p-1 rounded text-slate-400 hover:text-white transition" id="close-cart-btn">
<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M6 18L18 6M6 6l12 12" stroke-linecap="round" stroke-linejoin="round"></path></svg>
</button>
</div>
<!-- Duration Multiplier Selector -->
<div class="p-4 bg-slate-50 border-b border-slate-200">
<label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Pilih Durasi Sewa:</label>
<div class="grid grid-cols-3 gap-2 text-xs">
<button class="py-2 px-3 rounded-lg border font-bold text-center bg-brandNavy text-white border-brandNavy shadow-sm transition" id="btn-duration-1" onclick="setDuration(1)">
          1 Hari <span class="block text-[10px] font-normal opacity-80">(Normal)</span>
</button>
<button class="py-2 px-3 rounded-lg border font-bold text-center bg-white text-slate-700 border-slate-300 hover:bg-slate-100 transition" id="btn-duration-3" onclick="setDuration(3)">
          3 Hari <span class="block text-[10px] text-brandRed font-semibold">-5% Diskon</span>
</button>
<button class="py-2 px-3 rounded-lg border font-bold text-center bg-white text-slate-700 border-slate-300 hover:bg-slate-100 transition" id="btn-duration-7" onclick="setDuration(7)">
          1 Minggu <span class="block text-[10px] text-brandRed font-semibold">-12% Diskon</span>
</button>
</div>
</div>
<!-- Cart Item List Container -->
<div class="flex-1 overflow-y-auto p-4 space-y-3" id="cart-items-container">
<!-- Injected dynamically by JavaScript -->
</div>
<!-- Drawer Footer / Summary Calculation -->
<div class="p-5 bg-white border-t border-slate-200 shadow-inner">
<div class="space-y-2 mb-4 text-xs">
<div class="flex justify-between text-slate-500">
<span>Subtotal Harian:</span>
<span class="font-semibold text-slate-800" id="cart-daily-subtotal">RP 0</span>
</div>
<div class="flex justify-between text-slate-500">
<span>Durasi:</span>
<span class="font-semibold text-slate-800" id="cart-duration-label">1 Hari</span>
</div>
<div class="flex justify-between text-slate-500">
<span>Potongan Durasi:</span>
<span class="font-semibold text-emerald-600" id="cart-discount-label">RP 0</span>
</div>
<div class="flex justify-between text-sm font-black text-brandDarkNavy pt-2 border-t border-slate-200">
<span class="uppercase">Estimasi Total:</span>
<span class="text-base text-brandRed font-black" id="cart-grand-total">RP 0</span>
</div>
</div>
<!-- Submit Order via Official WhatsApp -->
<button class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 px-4 rounded-xl shadow-lg transition flex items-center justify-center gap-2 uppercase tracking-wide text-xs" onclick="checkoutViaWhatsApp()">
<svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.97.528 1.83.811 2.796.811 3.181 0 5.768-2.586 5.768-5.766 0-3.18-2.587-5.768-5.768-5.768zm0 10.364c-.878 0-1.745-.25-2.493-.722l-.178-.112-1.579.414.422-1.54-.117-.186c-.52-.828-.795-1.785-.795-2.452 0-2.535 2.062-4.597 4.74-4.597 2.678 0 4.74 2.062 4.74 4.597 0 2.536-2.062 4.598-4.739 4.598z"></path></svg>
        Pesan Sekarang via WhatsApp
      </button>
<p class="text-[10px] text-center text-slate-400 mt-2">Nomor Admin: +62 821-3497-7970 • Respon cepat dalam 5-15 menit</p>
</div>
</aside>
<!-- Backdrop for Drawer -->
<div class="fixed inset-0 bg-black/50 z-40 hidden transition-opacity" id="cart-backdrop"></div>
<!-- END: StickyCartDrawer -->
<!-- BEGIN: FloatingPillCTA -->
<!-- Always visible mobile floating quick summary -->
<div class="fixed bottom-6 left-1/2 transform -translate-x-1/2 z-30 hidden md:hidden" id="floating-cart-pill">
<button class="bg-brandDarkNavy text-white px-5 py-3 rounded-full shadow-2xl flex items-center gap-3 border border-brandAccentRed/40 text-xs font-bold" onclick="toggleCartDrawer(true)">
<span class="bg-brandRed px-2 py-0.5 rounded-full text-[10px]" id="pill-count">0 Item</span>
<span>Lihat Sewaan</span>
<span class="text-brandAccentRed font-mono" id="pill-total">RP 0</span>
</button>
</div>
<!-- END: FloatingPillCTA -->
<!-- BEGIN: RentalTermsSection -->
<!-- Syarat & Ketentuan Sewa FRZ Multimedia -->
<section class="bg-white border-t border-slate-200 py-12 px-4 sm:px-6 lg:px-8" data-purpose="terms-and-conditions" id="terms-section">
<div class="max-w-7xl mx-auto">
<div class="text-center max-w-2xl mx-auto mb-10">
<span class="text-xs font-extrabold text-brandRed tracking-widest uppercase">Prosedur &amp; Keamanan</span>
<h2 class="text-2xl sm:text-3xl font-black text-brandDarkNavy uppercase tracking-tight mt-1">
          Syarat &amp; Ketentuan Sewa FRZ Multimedia
        </h2>
<p class="text-xs text-slate-500 mt-2">Mohon membaca seluruh persyaratan jaminan identitas (KYC) demi kenyamanan transaksi sewa alat.</p>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
<!-- Term 1 -->
<div class="bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-brandDarkNavy transition">
<div class="w-10 h-10 rounded-lg bg-brandDarkNavy text-white flex items-center justify-center font-bold mb-4">
            01
          </div>
<h4 class="font-extrabold text-brandDarkNavy text-sm mb-2">Jaminan Identitas Asli (KYC)</h4>
<p class="text-xs text-slate-600 leading-relaxed">
            Wajib menitipkan minimal 2 identitas asli yang masih berlaku (KTP / SIM / NPWP / Kartu Mahasiswa / STNK) atas nama penyewa yang sama.
          </p>
</div>
<!-- Term 2 -->
<div class="bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-brandDarkNavy transition">
<div class="w-10 h-10 rounded-lg bg-brandRed text-white flex items-center justify-center font-bold mb-4">
            02
          </div>
<h4 class="font-extrabold text-brandDarkNavy text-sm mb-2">Booking &amp; Down Payment</h4>
<p class="text-xs text-slate-600 leading-relaxed">
            Booking jadwal dianggap sah setelah konfirmasi Down Payment (DP) 30% dari total nilai transaksi sewa.
          </p>
</div>
<!-- Term 3 -->
<div class="bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-brandDarkNavy transition">
<div class="w-10 h-10 rounded-lg bg-brandDarkNavy text-white flex items-center justify-center font-bold mb-4">
            03
          </div>
<h4 class="font-extrabold text-brandDarkNavy text-sm mb-2">Uji Fisik &amp; Fungsi Alat</h4>
<p class="text-xs text-slate-600 leading-relaxed">
            Penyewa wajib melakukan pengecekan fungsi, kebersihan sensor, dan kelengkapan aksesoris bersama kru kami saat pengambilan unit.
          </p>
</div>
<!-- Term 4 -->
<div class="bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-brandDarkNavy transition">
<div class="w-10 h-10 rounded-lg bg-brandRed text-white flex items-center justify-center font-bold mb-4">
            04
          </div>
<h4 class="font-extrabold text-brandDarkNavy text-sm mb-2">Toleransi Waktu Pengembalian</h4>
<p class="text-xs text-slate-600 leading-relaxed">
            Waktu sewa dihitung 24 jam. Toleransi keterlambatan maksimal 1 jam. Keterlambatan melebihi batas dikenakan biaya overtime per jam.
          </p>
</div>
</div>
</div>
</section>
<!-- END: RentalTermsSection -->
<!-- BEGIN: MainFooter -->
<!-- Official Footer with Contacts, Socials & Branding Identifiers -->
<footer class="bg-brandDarkNavy text-white border-t border-slate-800 mt-auto" data-purpose="site-footer">
<!-- Top Footer Ribbon -->
<div class="bg-brandNavy border-b border-white/5 py-8 px-4 sm:px-6 lg:px-8">
<div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6">
<div class="flex items-center gap-4">
<div class="bg-brandRed text-white font-black tracking-widest text-lg py-1 px-3 uppercase italic">
            PRICELIST
          </div>
<div>
<span class="text-xl font-extrabold tracking-tight">FRZ Multimedia</span>
<p class="text-xs text-slate-400">Penyedia Rental Kamera, Audio, Lighting &amp; Live Streaming Terlengkap</p>
</div>
</div>
<div class="flex items-center gap-4">
<a class="px-4 py-2 bg-white/10 hover:bg-white/20 text-white rounded-lg text-xs font-bold transition flex items-center gap-2" href="https://wa.me/6282134977970" rel="noopener noreferrer" target="_blank">
<svg class="w-4 h-4 text-emerald-400" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.97.528 1.83.811 2.796.811 3.181 0 5.768-2.586 5.768-5.766 0-3.18-2.587-5.768-5.768-5.768z"></path></svg>
            Chat WhatsApp
          </a>
<a class="px-4 py-2 bg-brandRed hover:bg-brandRedHover text-white rounded-lg text-xs font-bold transition" href="mailto:frzmultimedia@gmail.com">
            Kirim Penawaran
          </a>
</div>
</div>
</div>
<!-- Verbatim Footer Details as specified in Catalog Sheets -->
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
<!-- Contact block 1: Phone -->
<div class="flex items-start gap-4">
<div class="w-10 h-10 rounded-lg bg-white/5 border border-white/10 flex items-center justify-center text-brandAccentRed shrink-0">
<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" stroke-linecap="round" stroke-linejoin="round"></path></svg>
</div>
<div>
<h5 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Phone Number</h5>
<p class="text-sm font-bold text-white mt-1">+62 821-3497-7970</p>
<p class="text-xs text-slate-400 mt-0.5">Call &amp; WhatsApp Hotline Fast Support</p>
</div>
</div>
<!-- Contact block 2: Email -->
<div class="flex items-start gap-4">
<div class="w-10 h-10 rounded-lg bg-white/5 border border-white/10 flex items-center justify-center text-brandAccentRed shrink-0">
<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" stroke-linecap="round" stroke-linejoin="round"></path></svg>
</div>
<div>
<h5 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Email Address</h5>
<p class="text-sm font-bold text-white mt-1">frzmultimedia@gmail.com</p>
<p class="text-xs text-slate-400 mt-0.5">Kerjasama Produksi, Invoice &amp; PO Resmi</p>
</div>
</div>
<!-- Contact block 3: Instagram -->
<div class="flex items-start gap-4">
<div class="w-10 h-10 rounded-lg bg-white/5 border border-white/10 flex items-center justify-center text-brandAccentRed shrink-0">
<svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073z"></path></svg>
</div>
<div>
<h5 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Instagram Official</h5>
<p class="text-sm font-bold text-white mt-1">@fr_ztio</p>
<p class="text-xs text-slate-400 mt-0.5">Portofolio Shooting &amp; Behind The Scenes</p>
</div>
</div>
</div>
<!-- Bottom Copyright & Disclaimer -->
<div class="border-t border-white/10 mt-8 pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-4">
<p>© 2026 FRZ Multimedia. Seluruh hak cipta dilindungi undang-undang.</p>
<p class="flex items-center gap-3">
<span class="text-slate-400">Pricelist Edisi: November 2026</span>
<span class="w-1 h-1 bg-slate-600 rounded-full"></span>
<span class="text-slate-400">Studio &amp; Gear Hub Yogyakarta</span>
</p>
</div>
</div>
</footer>
<!-- END: MainFooter -->
<!-- BEGIN: ClientSideInteractivity -->
<!-- Search, Category Filtering, Sort, Cart Logic and WhatsApp Deep Linking -->
<script data-purpose="catalog-cart-interactions">
    // State management
    let cart = [];
    let rentalDurationDays = 1;

    // Indonesian Rupiah formatting helper
    function formatRupiah(amount) {
      return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        minimumFractionDigits: 0,
        maximumFractionDigits: 0
      }).format(amount).replace('IDR', 'RP');
    }

    // Add item to cart
    function addToCart(title, pricePerDay, category) {
      const existingIndex = cart.findIndex(item => item.title === title);
      if (existingIndex > -1) {
        cart[existingIndex].qty += 1;
      } else {
        cart.push({
          title: title,
          price: pricePerDay,
          category: category,
          qty: 1
        });
      }
      renderCart();
      toggleCartDrawer(true);
    }

    // Change Item quantity
    function updateQty(title, delta) {
      const index = cart.findIndex(item => item.title === title);
      if (index > -1) {
        cart[index].qty += delta;
        if (cart[index].qty <= 0) {
          cart.splice(index, 1);
        }
      }
      renderCart();
    }

    // Remove single item
    function removeItem(title) {
      cart = cart.filter(item => item.title !== title);
      renderCart();
    }

    // Duration switcher
    function setDuration(days) {
      rentalDurationDays = days;
      // Update UI button highlights
      [1, 3, 7].forEach(d => {
        const btn = document.getElementById(`btn-duration-${d}`);
        if (d === days) {
          btn.className = "py-2 px-3 rounded-lg border font-bold text-center bg-brandNavy text-white border-brandNavy shadow-sm transition";
        } else {
          btn.className = "py-2 px-3 rounded-lg border font-bold text-center bg-white text-slate-700 border-slate-300 hover:bg-slate-100 transition";
        }
      });
      renderCart();
    }

    // Render cart items & totals
    function renderCart() {
      const container = document.getElementById('cart-items-container');
      const counterBadge = document.getElementById('cart-counter-badge');
      const dailySubtotalEl = document.getElementById('cart-daily-subtotal');
      const durationLabelEl = document.getElementById('cart-duration-label');
      const discountLabelEl = document.getElementById('cart-discount-label');
      const grandTotalEl = document.getElementById('cart-grand-total');

      const pillCount = document.getElementById('pill-count');
      const pillTotal = document.getElementById('pill-total');
      const floatingPill = document.getElementById('floating-cart-pill');

      const totalItemsCount = cart.reduce((acc, curr) => acc + curr.qty, 0);
      counterBadge.textContent = totalItemsCount;

      if (totalItemsCount > 0) {
        floatingPill.classList.remove('hidden');
        pillCount.textContent = `${totalItemsCount} Unit`;
      } else {
        floatingPill.classList.add('hidden');
      }

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="h-full flex flex-col items-center justify-center text-center py-12 text-slate-400">
            <svg class="w-12 h-12 mb-3 text-slate-300" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/></svg>
            <p class="font-bold text-sm text-slate-600">Keranjang Masih Kosong</p>
            <p class="text-xs mt-1">Pilih kamera, audio atau lighting dari katalog untuk menghitung estimasi sewa.</p>
          </div>
        `;
        dailySubtotalEl.textContent = 'RP 0';
        durationLabelEl.textContent = `${rentalDurationDays} Hari`;
        discountLabelEl.textContent = 'RP 0';
        grandTotalEl.textContent = 'RP 0';
        pillTotal.textContent = 'RP 0';
        return;
      }

      // Calculate amounts
      let dailySum = 0;
      let html = '';

      cart.forEach(item => {
        const itemDailyTotal = item.price * item.qty;
        dailySum += itemDailyTotal;

        html += `
          <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-xs flex flex-col gap-2">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="text-[9px] font-bold uppercase tracking-wider text-brandNavy bg-slate-200 px-1.5 py-0.5 rounded">${item.category}</span>
                <h4 class="font-bold text-slate-800 text-xs mt-1 leading-snug">${item.title}</h4>
                <span class="text-[11px] text-slate-500 font-semibold">${formatRupiah(item.price)} /hari</span>
              </div>
              <button onclick="removeItem('${item.title}')" class="text-slate-400 hover:text-brandRed p-1 transition" title="Hapus">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
              </button>
            </div>
            
            <div class="flex items-center justify-between border-t border-slate-200 pt-2">
              <div class="flex items-center border border-slate-300 rounded bg-white overflow-hidden">
                <button onclick="updateQty('${item.title}', -1)" class="px-2 py-0.5 text-slate-600 hover:bg-slate-100 font-bold">-</button>
                <span class="px-2 font-bold text-slate-800">${item.qty}</span>
                <button onclick="updateQty('${item.title}', 1)" class="px-2 py-0.5 text-slate-600 hover:bg-slate-100 font-bold">+</button>
              </div>
              <span class="font-bold text-slate-800">${formatRupiah(itemDailyTotal)} /hari</span>
            </div>
          </div>
        `;
      });

      container.innerHTML = html;

      // Apply Multiplier & Discount
      let discountRate = 0;
      if (rentalDurationDays === 3) discountRate = 0.05;
      if (rentalDurationDays === 7) discountRate = 0.12;

      const rawTotal = dailySum * rentalDurationDays;
      const discountAmount = rawTotal * discountRate;
      const grandTotal = rawTotal - discountAmount;

      dailySubtotalEl.textContent = formatRupiah(dailySum);
      durationLabelEl.textContent = `${rentalDurationDays} Hari`;
      discountLabelEl.textContent = discountAmount > 0 ? `- ${formatRupiah(discountAmount)}` : 'RP 0';
      grandTotalEl.textContent = formatRupiah(grandTotal);
      pillTotal.textContent = formatRupiah(grandTotal);
    }

    // Toggle Drawer UI
    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cart-drawer');
      const backdrop = document.getElementById('cart-backdrop');
      if (open) {
        drawer.classList.remove('translate-x-full');
        backdrop.classList.remove('hidden');
      } else {
        drawer.classList.add('translate-x-full');
        backdrop.classList.add('hidden');
      }
    }

    // Direct WhatsApp booking message builder
    function checkoutViaWhatsApp() {
      if (cart.length === 0) {
        alert('Keranjang sewa Anda masih kosong. Silakan pilih alat terlebih dahulu.');
        return;
      }

      let message = `*HALO FRZ MULTIMEDIA (ORDER SEWA ALAT)*%0A`;
      message += `---------------------------------------%0A`;
      message += `*Durasi Sewa:* ${rentalDurationDays} Hari%0A`;
      message += `*Daftar Peralatan yang disewa:*%0A`;

      let dailySum = 0;
      cart.forEach((item, index) => {
        const linePrice = item.price * item.qty;
        dailySum += linePrice;
        message += `${index + 1}. ${item.title} (${item.qty} unit) - ${formatRupiah(item.price)}/day%0A`;
      });

      let discountRate = 0;
      if (rentalDurationDays === 3) discountRate = 0.05;
      if (rentalDurationDays === 7) discountRate = 0.12;
      const rawTotal = dailySum * rentalDurationDays;
      const discountAmount = rawTotal * discountRate;
      const grandTotal = rawTotal - discountAmount;

      message += `---------------------------------------%0A`;
      message += `*Total Harian:* ${formatRupiah(dailySum)}%0A`;
      if (discountAmount > 0) {
        message += `*Diskon Durasi:* -${formatRupiah(discountAmount)}%0A`;
      }
      message += `*ESTIMASI TOTAL:* ${formatRupiah(grandTotal)}%0A%0A`;
      message += `*Data Penyewa:*%0A`;
      message += `Nama: %0A`;
      message += `Tgl Mulai Sewa: %0A`;
      message += `Tgl Kembali: %0A`;
      message += `Jaminan ID (KTP/SIM): %0A%0A`;
      message += `Mohon konfirmasi ketersediaan unit. Terima kasih!`;

      const whatsappUrl = `https://wa.me/6282134977970?text=${message}`;
      window.open(whatsappUrl, '_blank');
    }

    // DOM Ready Event Listeners
    document.addEventListener('DOMContentLoaded', () => {
      // Cart toggle buttons
      document.getElementById('open-cart-btn').addEventListener('click', () => toggleCartDrawer(true));
      document.getElementById('close-cart-btn').addEventListener('click', () => toggleCartDrawer(false));
      document.getElementById('cart-backdrop').addEventListener('click', () => toggleCartDrawer(false));

      // Category tab filtering
      const filterTabs = document.querySelectorAll('.filter-tab');
      const cards = document.querySelectorAll('#equipment-grid article');
      const searchInput = document.getElementById('equipment-search');
      const sortSelect = document.getElementById('sort-select');
      const noResultsBanner = document.getElementById('no-results-banner');
      const itemCountDisplay = document.getElementById('item-count-display');
      const activeCategoryTitle = document.getElementById('active-category-title');

      let currentCategory = 'all';

      function applyFilters() {
        const query = searchInput.value.toLowerCase().trim();
        let visibleCount = 0;

        cards.forEach(card => {
          const cardCategory = card.getAttribute('data-category');
          const cardName = card.getAttribute('data-name').toLowerCase();
          const cardText = card.textContent.toLowerCase();

          const matchesCategory = (currentCategory === 'all') || (cardCategory === currentCategory);
          const matchesSearch = query === '' || cardName.includes(query) || cardText.includes(query);

          if (matchesCategory && matchesSearch) {
            card.style.display = 'flex';
            visibleCount++;
          } else {
            card.style.display = 'none';
          }
        });

        itemCountDisplay.textContent = visibleCount;
        if (visibleCount === 0) {
          noResultsBanner.classList.remove('hidden');
        } else {
          noResultsBanner.classList.add('hidden');
        }
      }

      filterTabs.forEach(tab => {
        tab.addEventListener('click', () => {
          filterTabs.forEach(t => t.classList.remove('active'));
          tab.classList.add('active');
          currentCategory = tab.getAttribute('data-category');
          
          // Update category header
          const categoryLabels = {
            'all': 'Katalog Seluruh Peralatan',
            'camera': 'Camera, Lensa & Gimbal Stabilizer',
            'lighting': 'Lighting Studio & Stage FX',
            'audio': 'Audio Mixer, Soundcard & Mic',
            'visual': 'Visual Capture & Video Converters',
            'jaringan': 'Perangkat Jaringan & Switch Hub',
            'kabel-audio': 'Kabel Audio XLR & Jack Adapter'
          };
          activeCategoryTitle.firstElementChild.textContent = categoryLabels[currentCategory] || 'Katalog Peralatan';

          applyFilters();
        });
      });

      // Search input event
      searchInput.addEventListener('input', applyFilters);

      // Sorting functionality
      sortSelect.addEventListener('change', () => {
        const grid = document.getElementById('equipment-grid');
        const cardArray = Array.from(cards);

        const val = sortSelect.value;
        cardArray.sort((a, b) => {
          const priceA = parseInt(a.getAttribute('data-price'), 10);
          const priceB = parseInt(b.getAttribute('data-price'), 10);
          const nameA = a.getAttribute('data-name');
          const nameB = b.getAttribute('data-name');

          if (val === 'price-asc') return priceA - priceB;
          if (val === 'price-desc') return priceB - priceA;
          if (val === 'name-asc') return nameA.localeCompare(nameB);
          return 0; // default featured order
        });

        cardArray.forEach(card => grid.appendChild(card));
      });

      // Initialize empty cart state
      renderCart();
    });

    function resetFilters() {
      document.getElementById('equipment-search').value = '';
      document.querySelector('.filter-tab[data-category="all"]').click();
    }
  </script>
<!-- END: ClientSideInteractivity -->
</body></html>
