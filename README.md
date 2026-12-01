<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Generator QR Code Gedung KPDJP</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
        padding: 0 !important;
      }
      .qr-card {
        break-inside: avoid;
        border: 2px solid #cbd5e1 !important;
        box-shadow: none !important;
      }
    }
  </style>
</head>
<body class="bg-slate-100 min-h-screen p-4 sm:p-8 text-slate-800">
  <div class="max-w-5xl mx-auto">

    <!-- Top Action Bar -->
    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 mb-6 flex flex-wrap items-center justify-between gap-4 no-print">
      <div>
        <a href="/" class="inline-flex items-center gap-1 text-xs font-bold text-blue-700 hover:underline">
          <span>&larr;</span>
          <span>Kembali ke Portal Gedung</span>
        </a>
        <h1 class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-1">
          Generator QR Code Profil &amp; Direktori Gedung KPDJP
        </h1>
        <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
          Cetak atau simpan sebagai PDF untuk ditempel di area lobi masing-masing gedung.
        </p>
      </div>
      <button onclick="window.print()" class="px-5 py-2.5 bg-slate-900 hover:bg-slate-800 text-white font-bold rounded-xl text-xs sm:text-sm shadow transition cursor-pointer">
        Cetak / Simpan PDF
      </button>
    </div>

    <!-- QR Code Grid -->
    <div id="qr-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
  </div>

  <script>
    const baseUrl = window.location.origin;

    const targets = [
      {
        id: 'all',
        path: '/',
        title: 'KAWASAN KPDJP',
        desc: 'Profil Lengkap Semua Gedung, Utilitas & Direktori Telepon'
      },
      {
        id: 'marie',
        path: '/?gedung=marie',
        title: "GD. MAR'IE MUHAMMAD",
        desc: 'Spesifikasi, Peralatan Utama & No. Telepon Gedung'
      },
      {
        id: 'cakti',
        path: '/?gedung=cakti',
        title: 'GEDUNG CAKTI',
        desc: 'Spesifikasi, Peralatan Utama & No. Telepon Gedung'
      },
      {
        id: 'buddhi',
        path: '/?gedung=buddhi',
        title: 'GEDUNG BUDDHI',
        desc: 'Spesifikasi, Peralatan Utama & No. Telepon Gedung'
      },
      {
        id: 'bhakti',
        path: '/?gedung=bhakti',
        title: 'GEDUNG BHAKTI',
        desc: 'Spesifikasi, Peralatan Utama & No. Telepon Gedung'
      },
      {
        id: 'telp',
        path: '/?tab=telepon',
        title: 'DIREKTORI TELEPON',
        desc: 'Pencarian Cepat Ekstensi Intern, Ekstern & Fax KPDJP'
      }
    ];

    const grid = document.getElementById('qr-grid');

    targets.forEach(function (t) {
      const fullUrl = baseUrl + t.path;
      const card = document.createElement('div');
      card.className = 'qr-card bg-white p-7 rounded-3xl border border-slate-200 flex flex-col items-center text-center shadow-sm';
      card.innerHTML = `
        <span class="px-3 py-1 rounded-full bg-slate-900 text-amber-400 text-[10px] font-extrabold tracking-widest uppercase mb-3">
          BUILDING MANAGEMENT KPDJP
        </span>
        <h2 class="text-lg font-extrabold text-slate-900 leading-snug">${t.title}</h2>
        <p class="text-xs text-slate-500 mt-1 mb-5 max-w-[230px]">${t.desc}</p>
        <div id="qr-${t.id}" class="p-3.5 bg-white border-2 border-slate-900 rounded-2xl mb-4"></div>
        <div class="text-xs font-bold text-slate-800">Scan QR dengan Kamera HP</div>
        <div class="text-[10px] text-slate-400 mt-1 break-all">${fullUrl}</div>
      `;
      grid.appendChild(card);

      new QRCode(document.getElementById('qr-' + t.id), {
        text: fullUrl,
        width: 175,
        height: 175,
        colorDark: '#0B192C',
        colorLight: '#ffffff',
        correctLevel: QRCode.CorrectLevel.H
      });
    });
  </script>
</body>
</html>
