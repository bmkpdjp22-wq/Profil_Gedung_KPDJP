<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Informasi &amp; Profil Gedung KPDJP</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif']
          },
          colors: {
            djp: {
              navy: '#0B192C',
              blue: '#1E3E62',
              gold: '#F59E0B'
            }
          }
        }
      }
    };
  </script>
  <style>
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .hero-pattern {
      background-color: #0B192C;
      background-image:
        radial-gradient(at 88% 12%, rgba(30, 64, 175, 0.45) 0px, transparent 55%),
        radial-gradient(at 12% 85%, rgba(245, 158, 11, 0.16) 0px, transparent 50%);
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #ffffff !important; padding: 0 !important; }
      .qr-card { break-inside: avoid; border: 2px solid #cbd5e1 !important; box-shadow: none !important; }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-blue-600 selection:text-white pb-20">

  <header class="hero-pattern text-white pt-7 pb-14 px-4 sm:px-6 relative overflow-hidden shadow-xl no-print">
    <div class="max-w-4xl mx-auto relative z-10">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md border border-white/15 text-xs font-semibold text-amber-300">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          BUILDING MANAGEMENT KPDJP
        </div>
        <div class="flex items-center gap-2">
          <span id="sync-badge" class="text-[11px] text-slate-300 bg-white/5 px-2.5 py-1 rounded-full border border-white/10">
            Menghubungkan...
          </span>
          <button onclick="forceRefresh()" title="Perbarui data terbaru" class="p-1.5 rounded-full bg-white/10 hover:bg-white/20 text-white transition cursor-pointer">
            <svg id="refresh-icon" class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
          </button>
          <button onclick="toggleQrView()" class="px-3 py-1 rounded-full bg-amber-400 text-slate-950 hover:bg-amber-300 text-xs font-extrabold transition cursor-pointer">
            QR Code
          </button>
        </div>
      </div>

      <h1 id="hero-title" class="text-2xl sm:text-4xl font-extrabold tracking-tight text-white leading-tight">
        Kawasan Kompleks KPDJP
      </h1>
      <p id="hero-subtitle" class="text-slate-300 text-xs sm:text-sm mt-1.5 max-w-2xl">
        Kantor Pusat Direktorat Jenderal Pajak &bull; Jl. Jend. Gatot Subroto Kav. 40&ndash;42, Jakarta Selatan
      </p>
    </div>
  </header>

  <!-- QR Generator Section -->
  <section id="qr-section" class="hidden max-w-5xl mx-auto px-4 sm:px-6 pt-8">
    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 mb-6 flex flex-wrap items-center justify-between gap-4 no-print">
      <div>
        <button onclick="toggleQrView(false)" class="text-xs font-bold text-blue-700 hover:underline cursor-pointer">
          &larr; Kembali ke Portal Gedung
        </button>
        <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-1">
          Generator QR Code Profil &amp; Direktori Gedung KPDJP
        </h2>
        <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
          Cetak atau simpan sebagai PDF untuk ditempel di area lobi masing-masing gedung.
        </p>
      </div>
      <button onclick="window.print()" class="px-5 py-2.5 bg-slate-900 hover:bg-slate-800 text-white font-bold rounded-xl text-xs sm:text-sm shadow transition cursor-pointer">
        Cetak / Simpan PDF
      </button>
    </div>
    <div id="qr-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
  </section>

  <!-- Main Portal Section -->
  <main id="portal-section" class="max-w-4xl mx-auto px-4 sm:px-6 -mt-8 relative z-20">
    <div class="bg-white/95 backdrop-blur-md p-1.5 rounded-2xl shadow-lg border border-slate-200/80 mb-5 overflow-x-auto no-scrollbar">
      <div class="flex gap-1.5 min-w-max" id="building-selector">
        <button onclick="selectBuilding('all')" data-id="all" class="bld-btn px-4 py-2.5 rounded-xl text-xs font-bold transition-all cursor-pointer">Semua Kawasan</button>
        <button onclick="selectBuilding('marie')" data-id="marie" class="bld-btn px-4 py-2.5 rounded-xl text-xs font-bold transition-all cursor-pointer">Gd. Mar'ie Muhammad</button>
        <button onclick="selectBuilding('cakti')" data-id="cakti" class="bld-btn px-4 py-2.5 rounded-xl text-xs font-bold transition-all cursor-pointer">Gd. Cakti</button>
        <button onclick="selectBuilding('buddhi')" data-id="buddhi" class="bld-btn px-4 py-2.5 rounded-xl text-xs font-bold transition-all cursor-pointer">Gd. Buddhi</button>
        <button onclick="selectBuilding('bhakti')" data-id="bhakti" class="bld-btn px-4 py-2.5 rounded-xl text-xs font-bold transition-all cursor-pointer">Gd. Bhakti</button>
      </div>
    </div>

    <section id="highlights-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-6"></section>

    <nav class="bg-white rounded-2xl p-1.5 shadow-sm border border-slate-200/80 mb-4 grid grid-cols-4 gap-1">
      <button onclick="switchTab('profil')" id="tab-profil" class="tab-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer">Spesifikasi</button>
      <button onclick="switchTab('peralatan')" id="tab-peralatan" class="tab-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer">Utilitas</button>
      <button onclick="switchTab('telepon')" id="tab-telepon" class="tab-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer">Telepon</button>
      <button onclick="switchTab('kawasan')" id="tab-kawasan" class="tab-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer">Kawasan</button>
    </nav>

    <div class="flex flex-col sm:flex-row gap-2.5 mb-5">
      <div class="relative flex-1">
        <input type="text" id="search-input" onkeyup="renderContent()"
          placeholder="Cari spesifikasi, merk peralatan, unit kerja, atau nomor ekstensi..."
          class="w-full pl-10 pr-4 py-3 bg-white border border-slate-200 rounded-xl text-sm shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-600 focus:border-transparent transition" />
        <svg class="w-4 h-4 text-slate-400 absolute left-3.5 top-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
        </svg>
      </div>
      <select id="floor-filter" onchange="renderContent()"
        class="hidden px-4 py-3 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm font-semibold text-slate-700 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-600">
        <option value="all">Semua Lantai</option>
      </select>
    </div>

    <div id="warning-box" class="hidden mb-4 p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-amber-800 text-xs"></div>

    <div id="loader" class="space-y-3">
      <div class="h-28 bg-white rounded-2xl animate-pulse border border-slate-200/60"></div>
      <div class="h-36 bg-white rounded-2xl animate-pulse border border-slate-200/60"></div>
      <div class="h-36 bg-white rounded-2xl animate-pulse border border-slate-200/60"></div>
    </div>

    <div id="content-area" class="space-y-4 hidden"></div>
  </main>

  <footer class="max-w-4xl mx-auto px-4 sm:px-6 mt-12 pt-6 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-400 no-print">
    <div>&copy; 2026 Building Management KPDJP &bull; PT Provices Indonesia</div>
    <button onclick="toggleQrView(true)" class="text-blue-600 hover:underline font-semibold cursor-pointer">Buka Generator QR Code Gedung &rarr;</button>
  </footer>

  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-slate-900/95 text-white text-xs font-semibold px-4 py-2.5 rounded-full shadow-xl opacity-0 pointer-events-none transition-all duration-200 z-50">
    Nomor disalin
  </div>

  <script>
    const APPS_SCRIPT_API_URL = "GANTI_DENGAN_URL_WEB_APP_APPS_SCRIPT_ANDA";
    const CACHE_KEY = "kpdjp_building_data_v1";

    const urlParams = new URLSearchParams(window.location.search);
    const paramGedung = (urlParams.get("gedung") || "all").toLowerCase();
    const paramTab = (urlParams.get("tab") || "profil").toLowerCase();

    let appData = null;
    let currentBuilding = ["all", "marie", "cakti", "buddhi", "bhakti"].includes(paramGedung) ? paramGedung : "all";
    let currentTab = ["profil", "peralatan", "telepon", "kawasan"].includes(paramTab) ? paramTab : "profil";

    const BUILDING_META = {
      all: { title: "Kawasan Kompleks KPDJP", subtitle: "Rekapitulasi 4 Gedung Utama • Jl. Gatot Subroto Kav. 40–42", alatFilter: null },
      marie: { title: "Gedung Mar'ie Muhammad", subtitle: "Gedung Perkantoran Utama • 27 Lantai Atas + 3 Basement", alatFilter: "marie" },
      cakti: { title: "Gedung Cakti", subtitle: "Perkantoran & Pelayanan • 6 Lantai", alatFilter: "cakti" },
      buddhi: { title: "Gedung Buddhi", subtitle: "Perkantoran • 6 Lantai", alatFilter: "buddhi" },
      bhakti: { title: "Gedung Bhakti", subtitle: "Perkantoran • 16 Lantai", alatFilter: "bhakti" }
    };

    window.addEventListener("DOMContentLoaded", function () {
      renderQrCards();
      updateBuildingButtons();
      updateTabButtons();
      loadData(false);
    });

    function toggleQrView(forceState) {
      const qrSec = document.getElementById("qr-section");
      const portalSec = document.getElementById("portal-section");
      const showQr = typeof forceState === "boolean" ? forceState : qrSec.classList.contains("hidden");
      if (showQr) {
        qrSec.classList.remove("hidden");
        portalSec.classList.add("hidden");
      } else {
        qrSec.classList.add("hidden");
        portalSec.classList.remove("hidden");
      }
    }

    function renderQrCards() {
      const grid = document.getElementById("qr-grid");
      if (!grid || grid.children.length > 0) return;
      const origin = window.location.origin;
      const targets = [
        { id: "all", path: "/", title: "KAWASAN KPDJP", desc: "Profil Lengkap Semua Gedung & Direktori Telepon" },
        { id: "marie", path: "/?gedung=marie", title: "GD. MAR'IE MUHAMMAD", desc: "Spesifikasi, Peralatan Utama & No. Telepon Gedung" },
        { id: "cakti", path: "/?gedung=cakti", title: "GEDUNG CAKTI", desc: "Spesifikasi, Peralatan Utama & No. Telepon Gedung" },
        { id: "buddhi", path: "/?gedung=buddhi", title: "GEDUNG BUDDHI", desc: "Spesifikasi, Peralatan Utama & No. Telepon Gedung" },
        { id: "bhakti", path: "/?gedung=bhakti", title: "GEDUNG BHAKTI", desc: "Spesifikasi, Peralatan Utama & No. Telepon Gedung" },
        { id: "telp", path: "/?tab=telepon", title: "DIREKTORI TELEPON", desc: "Pencarian Cepat Ekstensi Intern, Ekstern & Fax" }
      ];
      targets.forEach(function (t) {
        const fullUrl = origin + t.path;
        const card = document.createElement("div");
        card.className = "qr-card bg-white p-7 rounded-3xl border border-slate-200 flex flex-col items-center text-center shadow-sm";
        card.innerHTML = `
          <span class="px-3 py-1 rounded-full bg-slate-900 text-amber-400 text-[10px] font-extrabold tracking-widest uppercase mb-3">BUILDING MANAGEMENT KPDJP</span>
          <h3 class="text-lg font-extrabold text-slate-900 leading-snug">${t.title}</h3>
          <p class="text-xs text-slate-500 mt-1 mb-5 max-w-[230px]">${t.desc}</p>
          <div id="qr-${t.id}" class="p-3.5 bg-white border-2 border-slate-900 rounded-2xl mb-4"></div>
          <div class="text-xs font-bold text-slate-800">Scan QR dengan Kamera HP</div>
          <div class="text-[10px] text-slate-400 mt-1 break-all">${fullUrl}</div>
        `;
        grid.appendChild(card);
        new QRCode(document.getElementById("qr-" + t.id), {
          text: fullUrl,
          width: 170,
          height: 170,
          colorDark: "#0B192C",
          colorLight: "#ffffff",
          correctLevel: QRCode.CorrectLevel.H
        });
      });
    }

    async function loadData(skipCache) {
      if (!APPS_SCRIPT_API_URL || APPS_SCRIPT_API_URL.includes("GANTI_DENGAN_URL")) {
        showError("URL Web App Google Apps Script belum diisi di index.html.");
        return;
      }
      if (!skipCache) {
        try {
          const cached = localStorage.getItem(CACHE_KEY);
          if (cached) {
            const parsed = JSON.parse(cached);
            if (parsed && parsed.data) applyData(parsed.data, true);
          }
        } catch (e) {}
      }
      try {
        document.getElementById("refresh-icon").classList.add("animate-spin");
        const res = await fetch(APPS_SCRIPT_API_URL);
        if (!res.ok) throw new Error("HTTP " + res.status);
        const json = await res.json();
        localStorage.setItem(CACHE_KEY, JSON.stringify({ timestamp: Date.now(), data: json }));
        applyData(json, false);
      } catch (err) {
        if (!appData) showError("Gagal mengambil data dari Google Sheets: " + err.message);
      } finally {
        document.getElementById("refresh-icon").classList.remove("animate-spin");
      }
    }

    function forceRefresh() {
      loadData(true);
      showToast("Memperbarui data dari Google Sheets...");
    }

    function applyData(data, fromCache) {
      appData = data;
      document.getElementById("sync-badge").innerText = (fromCache ? "Cache • " : "Live • ") + (data.lastUpdated || "");
      if (data.warnings && data.warnings.length > 0) {
        const wb = document.getElementById("warning-box");
        wb.classList.remove("hidden");
        wb.innerText = "Catatan sinkronisasi: " + data.warnings.join(" | ");
      }
      document.getElementById("loader").classList.add("hidden");
      document.getElementById("content-area").classList.remove("hidden");
      populateFloorDropdown();
      renderAll();
    }

    function showError(msg) {
      document.getElementById("loader").classList.remove("hidden");
      document.getElementById("loader").innerHTML = `<div class="bg-red-50 border border-red-200 text-red-700 p-5 rounded-2xl text-sm font-medium">${msg}</div>`;
    }

    function selectBuilding(id) {
      currentBuilding = id;
      updateBuildingButtons();
      const newUrl = new URL(window.location);
      if (id === "all") newUrl.searchParams.delete("gedung");
      else newUrl.searchParams.set("gedung", id);
      window.history.replaceState({}, "", newUrl);
      if (appData) {
        populateFloorDropdown();
        renderAll();
      }
    }

    function switchTab(tab) {
      currentTab = tab;
      updateTabButtons();
      const newUrl = new URL(window.location);
      if (tab === "profil") newUrl.searchParams.delete("tab");
      else newUrl.searchParams.set("tab", tab);
      window.history.replaceState({}, "", newUrl);
      const floorSelect = document.getElementById("floor-filter");
      if (tab === "telepon") floorSelect.classList.remove("hidden");
      else floorSelect.classList.add("hidden");
      if (appData) renderContent();
    }

    function updateBuildingButtons() {
      const meta = BUILDING_META[currentBuilding];
      document.getElementById("hero-title").innerText = meta.title;
      document.getElementById("hero-subtitle").innerText = meta.subtitle;
      document.querySelectorAll(".bld-btn").forEach(function (btn) {
        btn.className = btn.dataset.id === currentBuilding
          ? "bld-btn px-4 py-2.5 rounded-xl text-xs font-bold transition-all bg-djp-navy text-white shadow-md cursor-pointer"
          : "bld-btn px-4 py-2.5 rounded-xl text-xs font-semibold transition-all text-slate-600 hover:bg-slate-100 cursor-pointer";
      });
    }

    function updateTabButtons() {
      document.querySelectorAll(".tab-btn").forEach(function (btn) {
        btn.className = btn.id === "tab-" + currentTab
          ? "tab-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-blue-600 text-white shadow-sm cursor-pointer"
          : "tab-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:bg-slate-100 cursor-pointer";
      });
      const floorSelect = document.getElementById("floor-filter");
      if (currentTab === "telepon") floorSelect.classList.remove("hidden");
      else floorSelect.classList.add("hidden");
    }

    function populateFloorDropdown() {
      const select = document.getElementById("floor-filter");
      const floors = Array.from(new Set(
        (appData.telepon || [])
          .filter(function (t) { return currentBuilding === "all" || t.gedung === currentBuilding; })
          .map(function (t) { return t.lantai; })
          .filter(function (l) { return l && l !== "-"; })
      ));
      select.innerHTML = '<option value="all">Semua Lantai</option>' +
        floors.map(function (f) { return `<option value="${f}">${f}</option>`; }).join("");
    }

    function findParam(keyword) {
      const item = (appData.profil || []).find(function (p) {
        return p.parameter.toLowerCase().includes(keyword.toLowerCase());
      });
      if (!item) return "-";
      return currentBuilding === "all" ? item.rekap : (item[currentBuilding] || "-");
    }

    function renderAll() {
      renderHighlights();
      renderContent();
    }

    function renderHighlights() {
      const lantaiAtas = findParam("Jumlah Lantai Atas");
      const basement = findParam("Jumlah Lantai Basement");
      const tinggi = findParam("Ketinggian Gedung");
      const cards = [
        { label: "Peruntukan", val: findParam("Fungsi / Peruntukan"), accent: "border-l-blue-600 text-slate-900" },
        { label: "Lantai Atas", val: currentBuilding === "all" ? lantaiAtas : `${lantaiAtas} Lantai`, accent: "border-l-indigo-600 text-slate-900" },
        { label: "Basement", val: (currentBuilding === "all" || basement === "-") ? basement : `${basement} Lantai`, accent: "border-l-slate-600 text-slate-900" },
        { label: "Ketinggian", val: (currentBuilding === "all" || tinggi === "-") ? tinggi : `${tinggi} m`, accent: "border-l-amber-500 text-slate-900" }
      ];
      document.getElementById("highlights-grid").innerHTML = cards.map(function (c) {
        return `
          <div class="bg-white p-3.5 sm:p-4 rounded-2xl shadow-sm border border-slate-200/80 border-l-4 ${c.accent}">
            <div class="text-[11px] font-semibold text-slate-400 uppercase tracking-wider">${c.label}</div>
            <div class="text-sm sm:text-base font-extrabold mt-1 truncate" title="${c.val}">${c.val}</div>
          </div>
        `;
      }).join("");
    }

    function renderContent() {
      const q = document.getElementById("search-input").value.toLowerCase().trim();
      const selectedFloor = document.getElementById("floor-filter").value;
      const container = document.getElementById("content-area");

      if (currentTab === "profil") {
        const filtered = (appData.profil || []).filter(function (item) {
          return item.parameter.toLowerCase().includes(q) || item.kategori.toLowerCase().includes(q);
        });
        const grouped = {};
        filtered.forEach(function (item) {
          const cat = item.kategori || "Umum";
          if (!grouped[cat]) grouped[cat] = [];
          grouped[cat].push(item);
        });
        let html = "";
        Object.keys(grouped).forEach(function (kategori) {
          const items = grouped[kategori];
          html += `
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
              <div class="bg-slate-50/90 px-4 py-3 border-b border-slate-200/80 flex items-center justify-between">
                <h2 class="text-xs font-extrabold uppercase tracking-wider text-djp-navy">${kategori}</h2>
                <span class="text-[11px] font-semibold text-slate-400">${items.length} parameter</span>
              </div>
              <div class="divide-y divide-slate-100">
                ${items.map(function (item) {
                  if (currentBuilding === "all") {
                    return `
                      <div class="p-4 hover:bg-slate-50/50 transition">
                        <div class="text-xs sm:text-sm font-bold text-slate-800 mb-2.5">${item.parameter}</div>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                          <div class="bg-blue-50/70 border border-blue-100 p-2.5 rounded-xl"><span class="text-[10px] font-semibold text-blue-700 block">Mar'ie Muhammad</span><span class="font-extrabold text-slate-900">${item.marie}</span></div>
                          <div class="bg-slate-50 border border-slate-100 p-2.5 rounded-xl"><span class="text-[10px] font-semibold text-slate-500 block">Gd. Cakti</span><span class="font-bold text-slate-800">${item.cakti}</span></div>
                          <div class="bg-slate-50 border border-slate-100 p-2.5 rounded-xl"><span class="text-[10px] font-semibold text-slate-500 block">Gd. Buddhi</span><span class="font-bold text-slate-800">${item.buddhi}</span></div>
                          <div class="bg-slate-50 border border-slate-100 p-2.5 rounded-xl"><span class="text-[10px] font-semibold text-slate-500 block">Gd. Bhakti</span><span class="font-bold text-slate-800">${item.bhakti}</span></div>
                        </div>
                      </div>
                    `;
                  }
                  const val = item[currentBuilding];
                  return `
                    <div class="px-4 py-3.5 flex items-center justify-between gap-4 hover:bg-slate-50/50 transition">
                      <div>
                        <div class="text-xs sm:text-sm font-semibold text-slate-700">${item.parameter}</div>
                        ${item.keterangan ? `<div class="text-[11px] text-slate-400 mt-0.5">${item.keterangan}</div>` : ""}
                      </div>
                      <div class="text-xs sm:text-sm font-extrabold text-djp-navy text-right shrink-0 bg-slate-100/80 px-3 py-1.5 rounded-xl">${val}</div>
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          `;
        });
        container.innerHTML = html || emptyState();
      } else if (currentTab === "peralatan") {
        const filterKey = BUILDING_META[currentBuilding].alatFilter;
        const filtered = (appData.peralatan || []).filter(function (item) {
          const matchBld = !filterKey || item.lokasiGedung.toLowerCase().includes(filterKey) || item.lokasiGedung.toLowerCase().includes("kawasan");
          const matchQ = !q || item.nama.toLowerCase().includes(q) || item.merk.toLowerCase().includes(q) || item.sistem.toLowerCase().includes(q) || item.ruang.toLowerCase().includes(q);
          return matchBld && matchQ;
        });
        container.innerHTML = filtered.map(function (item) {
          return `
            <div class="bg-white p-4 sm:p-5 rounded-2xl shadow-sm border border-slate-200/80 hover:border-blue-200 transition">
              <div class="flex items-start justify-between gap-3 mb-3">
                <div>
                  <span class="inline-block px-2.5 py-0.5 rounded-lg text-[10px] font-bold bg-blue-50 text-blue-700 border border-blue-100 mb-1.5">${item.sistem}</span>
                  <h3 class="text-sm sm:text-base font-extrabold text-slate-900">${item.nama}</h3>
                  <p class="text-xs font-medium text-slate-500 mt-0.5">${item.merk}</p>
                </div>
                <span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 shrink-0">${item.kondisi}</span>
              </div>
              <div class="grid grid-cols-3 gap-2 pt-3 border-t border-slate-100 text-xs">
                <div class="bg-slate-50 p-2.5 rounded-xl"><span class="text-[10px] text-slate-400 block">Kapasitas</span><span class="font-bold text-slate-800">${item.kapasitas}</span></div>
                <div class="bg-slate-50 p-2.5 rounded-xl"><span class="text-[10px] text-slate-400 block">Jumlah</span><span class="font-bold text-slate-800">${item.jumlah} Unit</span></div>
                <div class="bg-slate-50 p-2.5 rounded-xl"><span class="text-[10px] text-slate-400 block">Penempatan</span><span class="font-bold text-slate-800">${item.lokasiGedung} &bull; ${item.ruang}</span></div>
              </div>
            </div>
          `;
        }).join("") || emptyState();
      } else if (currentTab === "telepon") {
        const filtered = (appData.telepon || []).filter(function (item) {
          const matchBld = currentBuilding === "all" || item.gedung === currentBuilding;
          const matchFloor = selectedFloor === "all" || item.lantai === selectedFloor;
          const matchQ = !q || item.uraian.toLowerCase().includes(q) || item.unit.toLowerCase().includes(q) || item.lantai.toLowerCase().includes(q) || item.intern.toLowerCase().includes(q) || item.ekstern.toLowerCase().includes(q);
          return matchBld && matchFloor && matchQ;
        });
        const grouped = {};
        filtered.forEach(function (item) {
          const key = `${item.gedungLabel} • ${item.lantai} — ${item.unit}`;
          if (!grouped[key]) grouped[key] = [];
          grouped[key].push(item);
        });
        let html = "";
        Object.keys(grouped).forEach(function (groupTitle) {
          const items = grouped[groupTitle];
          html += `
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
              <div class="bg-slate-50/90 px-4 py-3 border-b border-slate-200/80">
                <h2 class="text-xs font-extrabold uppercase tracking-wider text-djp-navy">${groupTitle}</h2>
              </div>
              <div class="divide-y divide-slate-100">
                ${items.map(function (item) {
                  return `
                    <div class="px-4 py-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 hover:bg-slate-50/50 transition">
                      <div>
                        <div class="text-xs sm:text-sm font-semibold text-slate-800">${item.uraian}</div>
                        ${item.keterangan ? `<div class="text-[11px] text-slate-400 mt-0.5">${item.keterangan}</div>` : ""}
                      </div>
                      <div class="flex flex-wrap items-center gap-1.5 shrink-0">
                        ${item.intern !== "-" ? `<button onclick="copyPhone('${item.intern}')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-50 text-blue-700 hover:bg-blue-100 border border-blue-200/70 transition cursor-pointer">Ext: ${item.intern}</button>` : ""}
                        ${item.ekstern !== "-" ? `<button onclick="copyPhone('${item.ekstern}')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-50 text-emerald-700 hover:bg-emerald-100 border border-emerald-200/70 transition cursor-pointer">Telp: ${item.ekstern}</button>` : ""}
                        ${item.fax !== "-" ? `<span class="px-2.5 py-1.5 rounded-xl text-[11px] font-semibold bg-slate-100 text-slate-600">Fax: ${item.fax}</span>` : ""}
                      </div>
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          `;
        });
        container.innerHTML = html || emptyState();
      } else if (currentTab === "kawasan") {
        const filtered = (appData.kawasan || []).filter(function (item) {
          return item.parameter.toLowerCase().includes(q) || item.kategori.toLowerCase().includes(q) || item.isian.toLowerCase().includes(q);
        });
        const grouped = {};
        filtered.forEach(function (item) {
          const cat = item.kategori || "Kawasan";
          if (!grouped[cat]) grouped[cat] = [];
          grouped[cat].push(item);
        });
        let html = "";
        Object.keys(grouped).forEach(function (kategori) {
          const items = grouped[kategori];
          html += `
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
              <div class="bg-slate-50/90 px-4 py-3 border-b border-slate-200/80">
                <h2 class="text-xs font-extrabold uppercase tracking-wider text-djp-navy">${kategori}</h2>
              </div>
              <div class="divide-y divide-slate-100">
                ${items.map(function (item) {
                  return `
                    <div class="px-4 py-3.5 flex items-center justify-between gap-4 hover:bg-slate-50/50 transition">
                      <div>
                        <div class="text-xs sm:text-sm font-semibold text-slate-700">${item.parameter}</div>
                        ${item.satuan ? `<div class="text-[11px] text-slate-400 mt-0.5">${item.satuan}</div>` : ""}
                      </div>
                      <div class="text-xs sm:text-sm font-extrabold text-djp-navy text-right shrink-0">${item.isian}</div>
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          `;
        });
        container.innerHTML = html || emptyState();
      }
    }

    function copyPhone(raw) {
      const clean = raw.replace(/[^0-9]/g, "");
      if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(clean || raw);
      showToast("Nomor disalin: " + (clean || raw));
    }

    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.innerText = msg;
      toast.classList.remove("opacity-0");
      setTimeout(function () { toast.classList.add("opacity-0"); }, 2000);
    }

    function emptyState() {
      return `<div class="bg-white p-10 rounded-2xl text-center border border-slate-200/80"><p class="text-sm font-semibold text-slate-500">Data tidak ditemukan untuk filter atau kata kunci ini.</p></div>`;
    }
  </script>
</body>
</html>
