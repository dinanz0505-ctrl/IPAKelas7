# IPAKelas7<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Petualangan Menjelajahi Sistem Pernapasan Manusia - IPA Kelas VII</title>
  <!-- Google Font: Plus Jakarta Sans & Nunito untuk keterbacaan optimal anak SMP -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@500;600;700;800&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <style>
    /* ==========================================================================
       1. VARIABEL TEMA & RESET DASAR (Palet Biru, Putih, Hijau Modern & Ramah SMP)
       ========================================================================== */
    :root {
      --primary: #0284c7;         /* Biru Langit Cerah */
      --primary-dark: #0369a1;    /* Biru Tua */
      --primary-light: #e0f2fe;   /* Biru Muda Lembut */
      --secondary: #10b981;       /* Hijau Zamrud Segar */
      --secondary-dark: #059669;  /* Hijau Tua */
      --secondary-light: #d1fae5; /* Hijau Muda Lembut */
      --accent: #f59e0b;          /* Kuning Hangat untuk Highlight */
      --accent-light: #fef3c7;
      --danger: #ef4444;
      --danger-light: #fee2e2;
      --bg-page: #f0f9ff;
      --bg-card: #ffffff;
      --text-main: #0f172a;
      --text-muted: #475569;
      --border-color: #cbd5e1;
      --shadow-sm: 0 2px 8px rgba(2, 132, 199, 0.08);
      --shadow-md: 0 8px 24px rgba(2, 132, 199, 0.12);
      --shadow-lg: 0 16px 36px rgba(2, 132, 199, 0.16);
      --radius-sm: 10px;
      --radius-md: 16px;
      --radius-lg: 24px;
      --transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Plus Jakarta Sans', 'Nunito', sans-serif;
      background: linear-gradient(135deg, #e0f2fe 0%, #f0fdf4 50%, #e0f2fe 100%);
      color: var(--text-main);
      min-height: 100vh;
      line-height: 1.6;
      overflow-x: hidden;
    }

    /* ==========================================================================
       2. KOMPONEN HEADER & NAVIGASI RESPONSIF
       ========================================================================== */
    .app-header {
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 2px solid var(--primary-light);
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: var(--shadow-sm);
    }

    .header-top {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0.75rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      cursor: pointer;
    }

    .brand-icon {
      width: 42px;
      height: 42px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 1.35rem;
      box-shadow: 0 4px 10px rgba(2, 132, 199, 0.25);
      flex-shrink: 0;
    }

    .brand-text h1 {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--primary-dark);
      line-height: 1.2;
    }

    .brand-text span {
      font-size: 0.78rem;
      color: var(--secondary-dark);
      font-weight: 700;
      display: block;
    }

    .student-badge-area {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .student-pill {
      background: var(--primary-light);
      color: var(--primary-dark);
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 0.4rem;
      border: 1px solid #bae6fd;
    }

    .btn-icon-sm {
      background: #f8fafc;
      border: 1px solid var(--border-color);
      color: var(--text-muted);
      padding: 0.4rem 0.7rem;
      border-radius: 10px;
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      transition: var(--transition);
    }

    .btn-icon-sm:hover {
      background: var(--primary-light);
      color: var(--primary-dark);
      border-color: var(--primary);
    }

    /* Bar Navigasi Utama */
    .main-nav {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0.5rem 1.25rem 0.75rem;
      display: flex;
      gap: 0.45rem;
      overflow-x: auto;
      scrollbar-width: thin;
    }

    .nav-btn {
      background: #f1f5f9;
      color: var(--text-muted);
      border: 2px solid transparent;
      padding: 0.55rem 0.95rem;
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      transition: var(--transition);
      min-height: 42px;
    }

    .nav-btn:hover {
      background: var(--primary-light);
      color: var(--primary-dark);
      transform: translateY(-1px);
    }

    .nav-btn.active {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(2, 132, 199, 0.25);
    }

    .nav-btn .check-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--secondary);
      display: none;
    }

    .nav-btn.completed .check-dot {
      display: inline-block;
    }

    .nav-btn.active.completed .check-dot {
      background: #ffffff;
    }

    /* Progress Bar Keseluruhan */
    .global-progress-wrap {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 1.25rem 0.6rem;
    }

    .progress-info {
      display: flex;
      justify-content: space-between;
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 0.25rem;
    }

    .progress-track {
      width: 100%;
      height: 8px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--primary), var(--secondary));
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    /* ==========================================================================
       3. KONTAINER UTAMA & SECTION HALAMAN
       ========================================================================== */
    .app-container {
      max-width: 1140px;
      margin: 1.5rem auto 3rem;
      padding: 0 1.25rem;
    }

    .page-section {
      display: none;
      animation: fadeSlideUp 0.35s ease forwards;
    }

    .page-section.active {
      display: block;
    }

    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(14px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .card {
      background: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 1.75rem;
      box-shadow: var(--shadow-md);
      border: 1px solid rgba(255, 255, 255, 0.9);
      margin-bottom: 1.5rem;
    }

    .section-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 1.5rem;
      padding-bottom: 1rem;
      border-bottom: 2px dashed #e2e8f0;
    }

    .section-title-group {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .section-badge-icon {
      width: 48px;
      height: 48px;
      border-radius: 14px;
      background: linear-gradient(135deg, var(--primary-light), var(--secondary-light));
      color: var(--primary-dark);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
      flex-shrink: 0;
    }

    .section-title-group h2 {
      font-size: 1.4rem;
      font-weight: 800;
      color: var(--primary-dark);
    }

    .section-title-group p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    /* ==========================================================================
       4. TOMBOL & ELEMEN INTERAKTIF UMUM
       ========================================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.75rem 1.35rem;
      border-radius: 14px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      border: none;
      cursor: pointer;
      transition: var(--transition);
      min-height: 46px;
      text-decoration: none;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--primary), #0ea5e9);
      color: white;
      box-shadow: 0 6px 16px rgba(2, 132, 199, 0.28);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 22px rgba(2, 132, 199, 0.35);
    }

    .btn-secondary {
      background: linear-gradient(135deg, var(--secondary), #34d399);
      color: white;
      box-shadow: 0 6px 16px rgba(16, 185, 129, 0.28);
    }

    .btn-secondary:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 22px rgba(16, 185, 129, 0.35);
    }

    .btn-outline {
      background: white;
      color: var(--primary-dark);
      border: 2px solid #bae6fd;
    }

    .btn-outline:hover {
      background: var(--primary-light);
      border-color: var(--primary);
    }

    .btn-danger-outline {
      background: white;
      color: var(--danger);
      border: 2px solid #fecaca;
    }

    .btn-danger-outline:hover {
      background: var(--danger-light);
    }

    .btn-lg {
      padding: 0.95rem 1.85rem;
      font-size: 1.05rem;
      border-radius: 16px;
    }

    .section-footer-nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
      margin-top: 1.75rem;
      padding-top: 1.25rem;
      border-top: 2px solid #f1f5f9;
    }

    /* ==========================================================================
       5. HALAMAN A: HALAMAN PEMBUKA (WELCOME / LANDING)
       ========================================================================== */
    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 2rem;
      align-items: center;
    }

    .hero-tag {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      background: var(--secondary-light);
      color: var(--secondary-dark);
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 800;
      margin-bottom: 1rem;
    }

    .hero-title {
      font-size: clamp(1.75rem, 3.2vw, 2.5rem);
      font-weight: 800;
      color: var(--primary-dark);
      line-height: 1.2;
      margin-bottom: 0.85rem;
    }

    .hero-title span {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-desc {
      color: var(--text-muted);
      font-size: 1rem;
      margin-bottom: 1.35rem;
    }

    .student-form-box {
      background: #f8fafc;
      border: 2px solid #e0f2fe;
      border-radius: var(--radius-md);
      padding: 1.35rem;
      margin-bottom: 1.25rem;
    }

    .form-row {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 0.85rem;
      margin-bottom: 1rem;
    }

    .form-group label {
      display: block;
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--primary-dark);
      margin-bottom: 0.35rem;
    }

    .form-control {
      width: 100%;
      padding: 0.72rem 0.95rem;
      border: 2px solid #cbd5e1;
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      background: white;
      transition: var(--transition);
    }

    .form-control:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 4px rgba(2, 132, 199, 0.14);
    }

    .google-quick-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
      margin-top: 1rem;
      padding-top: 1rem;
      border-top: 1px dashed #cbd5e1;
    }

    .hero-illustration-card {
      background: linear-gradient(160deg, #e0f2fe 0%, #d1fae5 100%);
      border-radius: var(--radius-lg);
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      position: relative;
      border: 2px solid white;
      box-shadow: inset 0 0 30px rgba(255, 255, 255, 0.7);
    }

    .float-anim {
      animation: floatGentle 3.5s ease-in-out infinite;
    }

    @keyframes floatGentle {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }

    .cp-tp-box {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
      margin-top: 1.5rem;
    }

    .info-pill-card {
      background: #f8fafc;
      border-left: 5px solid var(--primary);
      padding: 1rem 1.2rem;
      border-radius: 12px;
    }

    .info-pill-card.green {
      border-left-color: var(--secondary);
    }

    .info-pill-card h4 {
      font-size: 0.95rem;
      color: var(--primary-dark);
      margin-bottom: 0.4rem;
    }

    .info-pill-card.green h4 {
      color: var(--secondary-dark);
    }

    .info-pill-card ul {
      padding-left: 1.15rem;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* ==========================================================================
       6. HALAMAN B: PETUNJUK PENGGUNAAN
       ========================================================================== */
    .guide-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.15rem;
    }

    .guide-card {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: var(--radius-md);
      padding: 1.25rem;
      transition: var(--transition);
    }

    .guide-card:hover {
      border-color: var(--primary);
      background: #f0f9ff;
      transform: translateY(-3px);
    }

    .guide-step-num {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: var(--primary);
      color: white;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 0.75rem;
    }

    .guide-card h3 {
      font-size: 1.02rem;
      color: var(--primary-dark);
      margin-bottom: 0.4rem;
    }

    .guide-card p {
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* ==========================================================================
       7. HALAMAN C: MENU MATERI BERTAHAP
       ========================================================================== */
    .materi-tabs {
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
      margin-bottom: 1.5rem;
    }

    .materi-tab-btn {
      padding: 0.65rem 1rem;
      border-radius: 12px;
      border: 2px solid #e2e8f0;
      background: #f8fafc;
      color: var(--text-muted);
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      transition: var(--transition);
    }

    .materi-tab-btn.active {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
      box-shadow: 0 4px 12px rgba(2, 132, 199, 0.25);
    }

    .materi-panel {
      display: none;
      background: #f8fafc;
      border-radius: var(--radius-md);
      padding: 1.5rem;
      border: 1px solid #e2e8f0;
      animation: fadeSlideUp 0.25s ease;
    }

    .materi-panel.active {
      display: block;
    }

    .materi-panel h3 {
      color: var(--primary-dark);
      font-size: 1.25rem;
      margin-bottom: 0.85rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .concept-highlight {
      background: linear-gradient(135deg, #e0f2fe, #d1fae5);
      border-radius: 14px;
      padding: 1.15rem;
      margin: 1rem 0;
      border-left: 5px solid var(--secondary);
      font-weight: 600;
      color: var(--text-main);
    }

    .organ-cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 1rem;
      margin-top: 1rem;
    }

    .organ-mini-card {
      background: white;
      border-radius: 14px;
      padding: 1.1rem;
      border: 1px solid #e2e8f0;
      box-shadow: var(--shadow-sm);
    }

    .organ-mini-card h4 {
      color: var(--primary-dark);
      font-size: 1rem;
      margin-bottom: 0.35rem;
      display: flex;
      align-items: center;
      gap: 0.4rem;
    }

    .organ-mini-card p {
      font-size: 0.87rem;
      color: var(--text-muted);
    }

    /* Alur Perjalanan Udara Visual */
    .airway-flow {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      margin: 1.25rem 0;
      padding: 1.25rem;
      background: white;
      border-radius: 16px;
      border: 2px solid #bae6fd;
    }

    .flow-node {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: white;
      padding: 0.55rem 0.95rem;
      border-radius: 12px;
      font-weight: 800;
      font-size: 0.9rem;
      box-shadow: 0 3px 8px rgba(2, 132, 199, 0.2);
    }

    .flow-arrow {
      font-weight: 800;
      color: var(--primary);
      font-size: 1.2rem;
    }

    /* Tabel Inspirasi vs Ekspirasi */
    .comparison-table-wrap {
      overflow-x: auto;
      margin-top: 1rem;
      border-radius: 14px;
      border: 1px solid #cbd5e1;
    }

    table.ipa-table {
      width: 100%;
      border-collapse: collapse;
      background: white;
      font-size: 0.9rem;
    }

    table.ipa-table th {
      background: var(--primary);
      color: white;
      padding: 0.85rem;
      text-align: left;
    }

    table.ipa-table td {
      padding: 0.8rem 0.85rem;
      border-bottom: 1px solid #e2e8f0;
    }

    table.ipa-table tr:nth-child(even) td {
      background: #f8fafc;
    }

    /* ==========================================================================
       8. HALAMAN D: ANIMASI INTERAKTIF ANATOMI
       ========================================================================== */
    .anatomy-workspace {
      display: grid;
      grid-template-columns: 1.05fr 0.95fr;
      gap: 1.5rem;
      align-items: start;
    }

    .svg-stage {
      background: linear-gradient(180deg, #f0f9ff 0%, #ecfdf5 100%);
      border: 2px solid #bae6fd;
      border-radius: var(--radius-lg);
      padding: 1rem;
      position: relative;
      text-align: center;
    }

    .sim-controls {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 0.85rem;
    }

    .sim-btn {
      padding: 0.5rem 0.9rem;
      border-radius: 10px;
      border: 2px solid var(--primary);
      background: white;
      color: var(--primary-dark);
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
      transition: var(--transition);
    }

    .sim-btn.active, .sim-btn:hover {
      background: var(--primary);
      color: white;
    }

    .sim-btn.green {
      border-color: var(--secondary);
      color: var(--secondary-dark);
    }

    .sim-btn.green.active, .sim-btn.green:hover {
      background: var(--secondary);
      color: white;
    }

    #anatomySvg {
      width: 100%;
      max-width: 440px;
      height: auto;
      margin: 0 auto;
      display: block;
      user-select: none;
    }

    .organ-hotspot {
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .organ-hotspot:hover {
      filter: brightness(1.08) drop-shadow(0 0 6px rgba(2, 132, 199, 0.6));
    }

    .organ-hotspot.selected {
      filter: drop-shadow(0 0 10px rgba(245, 158, 11, 0.95));
      stroke: #f59e0b !important;
      stroke-width: 3.5px !important;
    }

    .hotspot-pin {
      cursor: pointer;
      transition: transform 0.2s ease;
    }

    .hotspot-pin:hover circle {
      fill: #f59e0b;
    }

    /* Animasi Partikel Udara & Diafragma */
    .air-particle {
      opacity: 0;
    }

    .animating-airflow .air-particle {
      animation: moveAirFlow 4.2s linear infinite;
    }

    @keyframes moveAirFlow {
      0% { opacity: 0; offset-distance: 0%; }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% { opacity: 0; offset-distance: 100%; }
    }

    .breathing-lungs {
      transform-origin: 220px 270px;
      transition: transform 1.2s ease-in-out;
    }

    .state-inspirasi .breathing-lungs {
      transform: scale(1.07);
    }

    .state-ekspirasi .breathing-lungs {
      transform: scale(0.95);
    }

    .diaphragm-curve {
      transition: d 1.2s ease-in-out, transform 1.2s ease-in-out;
    }

    .state-inspirasi .diaphragm-curve {
      transform: translateY(14px) scaleY(0.65);
      transform-origin: 220px 365px;
    }

    .state-ekspirasi .diaphragm-curve {
      transform: translateY(-6px) scaleY(1.12);
      transform-origin: 220px 365px;
    }

    .organ-detail-panel {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: var(--radius-lg);
      padding: 1.5rem;
    }

    .organ-chip-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-bottom: 1.15rem;
    }

    .organ-chip {
      padding: 0.42rem 0.78rem;
      border-radius: 999px;
      border: 1.5px solid #cbd5e1;
      background: white;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--text-muted);
      cursor: pointer;
      transition: var(--transition);
    }

    .organ-chip.active, .organ-chip:hover {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }

    .organ-detail-card {
      background: white;
      border-radius: 16px;
      padding: 1.35rem;
      border: 1px solid #bae6fd;
      box-shadow: var(--shadow-sm);
    }

    .organ-detail-header {
      display: flex;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1rem;
      padding-bottom: 0.85rem;
      border-bottom: 1px solid #f1f5f9;
    }

    .organ-detail-svg-box {
      width: 68px;
      height: 68px;
      border-radius: 16px;
      background: linear-gradient(135deg, #e0f2fe, #d1fae5);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .organ-detail-header h3 {
      font-size: 1.25rem;
      color: var(--primary-dark);
    }

    .organ-order-tag {
      display: inline-block;
      background: var(--secondary-light);
      color: var(--secondary-dark);
      font-size: 0.75rem;
      font-weight: 800;
      padding: 0.2rem 0.65rem;
      border-radius: 999px;
      margin-top: 0.2rem;
    }

    .detail-block {
      margin-bottom: 0.85rem;
    }

    .detail-block strong {
      display: block;
      font-size: 0.84rem;
      color: var(--primary);
      text-transform: uppercase;
      letter-spacing: 0.4px;
      margin-bottom: 0.2rem;
    }

    .detail-block p {
      font-size: 0.92rem;
      color: var(--text-main);
    }

    /* ==========================================================================
       9. HALAMAN E: 3 PERMAINAN EDUKATIF INTERAKTIF
       ========================================================================== */
    .game-selector-tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0.75rem;
      margin-bottom: 1.5rem;
    }

    .game-tab-card {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: 16px;
      padding: 1rem;
      text-align: center;
      cursor: pointer;
      transition: var(--transition);
    }

    .game-tab-card:hover {
      border-color: var(--primary);
    }

    .game-tab-card.active {
      background: linear-gradient(135deg, #e0f2fe, #d1fae5);
      border-color: var(--primary);
      box-shadow: var(--shadow-sm);
    }

    .game-tab-card .g-icon {
      font-size: 1.65rem;
      margin-bottom: 0.35rem;
    }

    .game-tab-card h4 {
      font-size: 0.95rem;
      color: var(--primary-dark);
    }

    .game-tab-card span {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--secondary-dark);
    }

    .game-panel {
      display: none;
      background: #f8fafc;
      border-radius: var(--radius-md);
      padding: 1.5rem;
      border: 1px solid #e2e8f0;
    }

    .game-panel.active {
      display: block;
      animation: fadeSlideUp 0.25s ease;
    }

    /* Game 1: Susun Urutan Organ (Drag & Drop + Tombol Naik/Turun ramah layar sentuh) */
    .sortable-list {
      list-style: none;
      max-width: 620px;
      margin: 1.25rem auto;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    .sortable-item {
      background: white;
      border: 2px solid #cbd5e1;
      border-radius: 14px;
      padding: 0.75rem 1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      cursor: grab;
      transition: var(--transition);
      user-select: none;
    }

    .sortable-item:active {
      cursor: grabbing;
    }

    .sortable-item.dragging {
      opacity: 0.5;
      border-style: dashed;
      border-color: var(--primary);
    }

    .sortable-item.correct-pos {
      border-color: var(--secondary);
      background: #ecfdf5;
    }

    .sortable-item.wrong-pos {
      border-color: var(--danger);
      background: #fef2f2;
    }

    .item-left {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    .pos-num {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      background: var(--primary-light);
      color: var(--primary-dark);
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.85rem;
    }

    .move-btns {
      display: flex;
      gap: 0.35rem;
    }

    .move-btn {
      width: 36px;
      height: 36px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      background: #f1f5f9;
      color: var(--text-main);
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .move-btn:hover {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }

    /* Game 2: Tebak Nama Organ */
    .guess-box {
      max-width: 660px;
      margin: 0 auto;
      background: white;
      border-radius: 18px;
      padding: 1.5rem;
      border: 1px solid #bae6fd;
      text-align: center;
    }

    .guess-svg-preview {
      width: 130px;
      height: 130px;
      margin: 0 auto 1rem;
      background: linear-gradient(135deg, #e0f2fe, #d1fae5);
      border-radius: 22px;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 2px solid white;
      box-shadow: var(--shadow-sm);
    }

    .guess-options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.75rem;
      margin-top: 1.15rem;
    }

    .guess-opt-btn {
      padding: 0.85rem 1rem;
      border-radius: 12px;
      border: 2px solid #cbd5e1;
      background: #f8fafc;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text-main);
      cursor: pointer;
      transition: var(--transition);
    }

    .guess-opt-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .guess-opt-btn.correct {
      background: var(--secondary);
      color: white;
      border-color: var(--secondary-dark);
    }

    .guess-opt-btn.wrong {
      background: var(--danger);
      color: white;
      border-color: #b91c1c;
    }

    /* Game 3: Benar atau Salah */
    .tf-card {
      max-width: 660px;
      margin: 0 auto;
      background: white;
      border-radius: 18px;
      padding: 1.65rem;
      border: 1px solid #bae6fd;
      text-align: center;
    }

    .tf-statement {
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--text-main);
      margin: 1rem 0 1.4rem;
      line-height: 1.5;
    }

    .tf-actions {
      display: flex;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .tf-btn {
      min-width: 150px;
      padding: 0.9rem 1.5rem;
      border-radius: 14px;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 800;
      border: none;
      cursor: pointer;
      transition: var(--transition);
    }

    .tf-btn.true-btn {
      background: var(--secondary-light);
      color: var(--secondary-dark);
      border: 2px solid var(--secondary);
    }

    .tf-btn.true-btn:hover:not(:disabled) {
      background: var(--secondary);
      color: white;
    }

    .tf-btn.false-btn {
      background: var(--danger-light);
      color: #b91c1c;
      border: 2px solid var(--danger);
    }

    .tf-btn.false-btn:hover:not(:disabled) {
      background: var(--danger);
      color: white;
    }

    .feedback-banner {
      margin-top: 1.15rem;
      padding: 1rem 1.2rem;
      border-radius: 12px;
      font-size: 0.92rem;
      text-align: left;
      display: none;
    }

    .feedback-banner.show {
      display: block;
      animation: fadeSlideUp 0.2s ease;
    }

    .feedback-banner.success {
      background: #ecfdf5;
      border: 1.5px solid var(--secondary);
      color: #065f46;
    }

    .feedback-banner.error {
      background: #fef2f2;
      border: 1.5px solid var(--danger);
      color: #991b1b;
    }

    /* ==========================================================================
       10. HALAMAN F: KUIS EVALUASI (10 SOAL PILIHAN GANDA)
       ========================================================================== */
    .quiz-topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 1.25rem;
      background: #f8fafc;
      padding: 0.85rem 1.15rem;
      border-radius: 14px;
    }

    .quiz-dots {
      display: flex;
      gap: 0.35rem;
      flex-wrap: wrap;
    }

    .q-dot {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      background: #e2e8f0;
      color: var(--text-muted);
      font-size: 0.78rem;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .q-dot.current {
      background: var(--primary);
      color: white;
      box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.2);
    }

    .q-dot.done-correct {
      background: var(--secondary);
      color: white;
    }

    .q-dot.done-wrong {
      background: var(--danger);
      color: white;
    }

    .quiz-question-card {
      background: #f8fafc;
      border: 2px solid #e0f2fe;
      border-radius: 18px;
      padding: 1.5rem;
    }

    .quiz-question-text {
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 1.25rem;
    }

    .quiz-options-list {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .quiz-opt {
      background: white;
      border: 2px solid #cbd5e1;
      border-radius: 14px;
      padding: 0.9rem 1.15rem;
      text-align: left;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 0.85rem;
      transition: var(--transition);
    }

    .quiz-opt:hover:not(:disabled) {
      border-color: var(--primary);
      background: #f0f9ff;
      transform: translateX(4px);
    }

    .opt-letter {
      width: 32px;
      height: 32px;
      border-radius: 9px;
      background: var(--primary-light);
      color: var(--primary-dark);
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .quiz-opt.selected-correct {
      border-color: var(--secondary);
      background: #ecfdf5;
    }

    .quiz-opt.selected-correct .opt-letter {
      background: var(--secondary);
      color: white;
    }

    .quiz-opt.selected-wrong {
      border-color: var(--danger);
      background: #fef2f2;
    }

    .quiz-opt.selected-wrong .opt-letter {
      background: var(--danger);
      color: white;
    }

    /* Hasil Evaluasi */
    .result-summary-box {
      text-align: center;
      background: linear-gradient(135deg, #e0f2fe 0%, #d1fae5 100%);
      border-radius: 20px;
      padding: 2rem 1.5rem;
      margin-bottom: 1.5rem;
      border: 2px solid white;
    }

    .score-circle {
      width: 130px;
      height: 130px;
      border-radius: 50%;
      background: white;
      margin: 0 auto 1rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: var(--shadow-md);
      border: 6px solid var(--secondary);
    }

    .score-circle .score-val {
      font-size: 2.3rem;
      font-weight: 800;
      color: var(--primary-dark);
      line-height: 1;
    }

    .score-circle .score-label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--text-muted);
    }

    .review-list {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      margin-top: 1rem;
    }

    .review-item {
      background: #f8fafc;
      border-radius: 12px;
      padding: 0.9rem 1.1rem;
      border-left: 5px solid var(--secondary);
      font-size: 0.88rem;
    }

    .review-item.wrong {
      border-left-color: var(--danger);
    }

    /* ==========================================================================
       11. HALAMAN G & H: REFLEKSI & PENUTUP
       ========================================================================== */
    .reflection-card {
      background: #f8fafc;
      border: 1.5px solid #e2e8f0;
      border-radius: 16px;
      padding: 1.25rem;
      margin-bottom: 1rem;
    }

    .reflection-card label {
      display: block;
      font-weight: 800;
      color: var(--primary-dark);
      margin-bottom: 0.5rem;
      font-size: 0.98rem;
    }

    textarea.form-control {
      min-height: 92px;
      resize: vertical;
    }

    .health-tips-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin: 1.25rem 0;
    }

    .health-tip-item {
      background: linear-gradient(135deg, #f0f9ff, #ecfdf5);
      border: 1.5px solid #bae6fd;
      border-radius: 16px;
      padding: 1.15rem;
      text-align: center;
    }

    .health-tip-item .tip-emoji {
      font-size: 2rem;
      margin-bottom: 0.4rem;
    }

    .health-tip-item h4 {
      color: var(--primary-dark);
      font-size: 0.98rem;
      margin-bottom: 0.3rem;
    }

    .health-tip-item p {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* ==========================================================================
       12. MODAL CUSTOM & TOAST NOTIFIKASI (Pengganti alert/confirm)
       ========================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: 1rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: white;
      border-radius: 22px;
      max-width: 540px;
      width: 100%;
      padding: 1.65rem;
      box-shadow: var(--shadow-lg);
      animation: fadeSlideUp 0.25s ease;
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1rem;
      padding-bottom: 0.75rem;
      border-bottom: 1px solid #e2e8f0;
    }

    .modal-header h3 {
      color: var(--primary-dark);
      font-size: 1.15rem;
    }

    .close-modal-btn {
      background: #f1f5f9;
      border: none;
      width: 34px;
      height: 34px;
      border-radius: 10px;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
    }

    .toast-container {
      position: fixed;
      bottom: 1.25rem;
      right: 1.25rem;
      z-index: 1000;
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
      max-width: 360px;
    }

    .toast {
      background: #0f172a;
      color: white;
      padding: 0.85rem 1.15rem;
      border-radius: 14px;
      font-size: 0.88rem;
      font-weight: 600;
      box-shadow: var(--shadow-lg);
      border-left: 5px solid var(--secondary);
      animation: fadeSlideUp 0.25s ease;
    }

    .toast.warn {
      border-left-color: var(--accent);
    }

    /* ==========================================================================
       13. MEDIA QUERIES RESPONSIF & MODE CETAK PDF
       ========================================================================== */
    @media (max-width: 860px) {
      .hero-grid,
      .anatomy-workspace {
        grid-template-columns: 1fr;
      }

      .game-selector-tabs {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 560px) {
      .form-row,
      .guess-options {
        grid-template-columns: 1fr;
      }

      .card {
        padding: 1.25rem;
      }

      .section-title-group h2 {
        font-size: 1.18rem;
      }
    }

    @media print {
      body {
        background: white !important;
      }
      .app-header,
      .section-footer-nav,
      .no-print,
      .toast-container,
      .modal-backdrop {
        display: none !important;
      }
      .app-container {
        margin: 0;
        padding: 0;
        max-width: 100%;
      }
      .card {
        box-shadow: none;
        border: 1px solid #cbd5e1;
      }
      #section-kuis {
        display: block !important;
      }
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       HEADER & NAVIGASI UTAMA
       ======================================================================== -->
  <header class="app-header">
    <div class="header-top">
      <div class="brand" onclick="navigateTo('pembuka')" title="Kembali ke Halaman Pembuka">
        <div class="brand-icon">🫁</div>
        <div class="brand-text">
          <h1>Sistem Pernapasan Manusia</h1>
          <span>IPA Kelas VII SMP • Media Interaktif</span>
        </div>
      </div>

      <div class="student-badge-area">
        <div class="student-pill" id="headerStudentBadge">
          <span>👤</span>
          <span id="headerStudentName">Peserta Didik (Belum Diisi)</span>
        </div>
        <button type="button" class="btn-icon-sm" onclick="openTeacherModal()" title="Konfigurasi URL Google Docs & Google Spreadsheet untuk Guru">
          ⚙️ Pengaturan Guru
        </button>
        <button type="button" class="btn-icon-sm" onclick="confirmResetApp()" title="Ulangi pembelajaran dari awal">
          🔄 Ulangi
        </button>
      </div>
    </div>

    <nav class="main-nav" aria-label="Navigasi Pembelajaran">
      <button type="button" class="nav-btn active" data-target="pembuka" onclick="navigateTo('pembuka')">
        🏠 Beranda <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="petunjuk" onclick="navigateTo('petunjuk')">
        🧭 Petunjuk <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="materi" onclick="navigateTo('materi')">
        📖 Materi <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="anatomi" onclick="navigateTo('anatomi')">
        🔬 Eksplorasi Anatomi <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="permainan" onclick="navigateTo('permainan')">
        🎮 Permainan Edukatif <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="kuis" onclick="navigateTo('kuis')">
        📝 Kuis Evaluasi <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="refleksi" onclick="navigateTo('refleksi')">
        💭 Refleksi <span class="check-dot"></span>
      </button>
      <button type="button" class="nav-btn" data-target="penutup" onclick="navigateTo('penutup')">
        🏆 Penutup <span class="check-dot"></span>
      </button>
    </nav>

    <div class="global-progress-wrap">
      <div class="progress-info">
        <span>Progres Belajar Kamu</span>
        <span id="progressPercentText">0% Selesai</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="globalProgressBar"></div>
      </div>
    </div>
  </header>

  <!-- ========================================================================
       KONTAINER UTAMA APLIKASI
       ======================================================================== -->
  <main class="app-container">

    <!-- ======================================================================
         A. HALAMAN PEMBUKA
         ====================================================================== -->
    <section id="section-pembuka" class="page-section active">
      <div class="card">
        <div class="hero-grid">
          <div>
            <div class="hero-tag">🌿 Ilmu Pengetahuan Alam • Kelas VII SMP</div>
            <h2 class="hero-title">Petualangan Menjelajahi <span>Sistem Pernapasan Manusia</span></h2>
            <p class="hero-desc">
              Selamat datang, Penjelajah Sains! Mari kenali organ-organ pernapasan, ikuti perjalanan oksigen masuk ke paru-paru, bermain tantangan seru, dan uji pemahamanmu secara interaktif.
            </p>

            <div class="student-form-box">
              <div class="form-row">
                <div class="form-group">
                  <label for="inputNamaSiswa">Nama Lengkap Peserta Didik *</label>
                  <input type="text" id="inputNamaSiswa" class="form-control" placeholder="Contoh: Raka Pratama" />
                </div>
                <div class="form-group">
                  <label for="inputKelasSiswa">Kelas *</label>
                  <input type="text" id="inputKelasSiswa" class="form-control" placeholder="Contoh: VII-A" />
                </div>
              </div>
              <button type="button" class="btn btn-primary btn-lg" style="width: 100%;" onclick="startLearning()">
                🚀 MULAI BELAJAR SEKARANG
              </button>

              <!-- Tautan Google Docs Guru (LKPD & Materi Tambahan) -->
              <div class="google-quick-bar">
                <button type="button" class="btn btn-outline" style="flex: 1; font-size: 0.85rem;" onclick="openGoogleDoc('lkpd')">
                  📄 Buka LKPD (Google Docs)
                </button>
                <button type="button" class="btn btn-outline" style="flex: 1; font-size: 0.85rem;" onclick="openGoogleDoc('materi')">
                  📚 Buka Materi Tambahan
                </button>
              </div>
            </div>
          </div>

          <div class="hero-illustration-card">
            <!-- Ilustrasi SVG Sistem Pernapasan Ramah SMP -->
            <svg class="float-anim" viewBox="0 0 320 330" width="275" height="285" aria-label="Ilustrasi Sistem Pernapasan Manusia">
              <defs>
                <linearGradient id="heroLungGrad" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="#fb7185" />
                  <stop offset="100%" stop-color="#f43f5e" />
                </linearGradient>
                <linearGradient id="heroPipeGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#38bdf8" />
                  <stop offset="100%" stop-color="#0284c7" />
                </linearGradient>
              </defs>
              <!-- Siluet Kepala & Dada -->
              <path d="M125,35 C125,15 195,15 195,35 C205,55 202,80 185,95 L185,115 C235,125 275,165 280,235 L280,305 L40,305 L40,235 C45,165 85,125 135,115 L135,95 C118,80 115,55 125,35 Z" fill="#ffffff" stroke="#7dd3fc" stroke-width="3" />
              <!-- Rongga Hidung & Faring -->
              <path d="M142,58 Q160,52 166,70 L166,112 L154,112 L154,72 Q146,68 142,58 Z" fill="#0ea5e9" />
              <!-- Trakea -->
              <rect x="153" y="110" width="14" height="58" rx="5" fill="url(#heroPipeGrad)" />
              <line x1="153" y1="122" x2="167" y2="122" stroke="#e0f2fe" stroke-width="2.5" />
              <line x1="153" y1="134" x2="167" y2="134" stroke="#e0f2fe" stroke-width="2.5" />
              <line x1="153" y1="146" x2="167" y2="146" stroke="#e0f2fe" stroke-width="2.5" />
              <line x1="153" y1="158" x2="167" y2="158" stroke="#e0f2fe" stroke-width="2.5" />
              <!-- Paru-paru Kanan & Kiri -->
              <path d="M148,162 C110,162 72,195 72,248 C72,272 95,278 125,274 C142,272 148,260 148,242 Z" fill="url(#heroLungGrad)" opacity="0.92" />
              <path d="M172,162 C210,162 248,195 248,248 C248,272 225,278 195,274 C178,272 172,260 172,242 Z" fill="url(#heroLungGrad)" opacity="0.92" />
              <!-- Bronkus & Bronkiolus -->
              <path d="M160,165 L130,192 M130,192 L106,214 M130,192 L122,226 M160,165 L190,192 M190,192 L214,214 M190,192 L198,226" stroke="#fef08a" stroke-width="4" stroke-linecap="round" />
              <!-- Alveolus titik bercahaya -->
              <circle cx="104" cy="216" r="5" fill="#fef08a" />
              <circle cx="122" cy="228" r="5" fill="#fef08a" />
              <circle cx="216" cy="216" r="5" fill="#fef08a" />
              <circle cx="198" cy="228" r="5" fill="#fef08a" />
              <!-- Diafragma -->
              <path d="M72,282 Q160,256 248,282" fill="none" stroke="#10b981" stroke-width="7" stroke-linecap="round" />
              <!-- Label O2 & CO2 -->
              <rect x="26" y="42" width="76" height="28" rx="14" fill="#0284c7" />
              <text x="64" y="60" text-anchor="middle" fill="#fff" font-size="12" font-weight="bold">O₂ Masuk</text>
              <rect x="218" y="42" width="82" height="28" rx="14" fill="#10b981" />
              <text x="259" y="60" text-anchor="middle" fill="#fff" font-size="12" font-weight="bold">CO₂ Keluar</text>
            </svg>
            <p style="font-size: 0.83rem; font-weight: 700; color: var(--primary-dark); text-align: center;">
              Ilustrasi Anatomi Paru-paru &amp; Diafragma Manusia
            </p>
          </div>
        </div>

        <div class="cp-tp-box">
          <div class="info-pill-card">
            <h4>🎯 Capaian Pembelajaran (CP)</h4>
            <p style="font-size: 0.88rem; color: var(--text-muted);">
              Peserta didik mampu memahami struktur, fungsi, dan urutan sistem pernapasan pada manusia serta kaitannya dengan upaya menjaga kesehatan sistem pernapasan dengan benar.
            </p>
          </div>
          <div class="info-pill-card green">
            <h4>✨ Tujuan Pembelajaran</h4>
            <ul>
              <li>Mengidentifikasi organ-organ pernapasan manusia.</li>
              <li>Menjelaskan fungsi setiap organ pernapasan.</li>
              <li>Mengurutkan jalannya udara pernapasan dengan tepat.</li>
              <li>Membedakan mekanisme inspirasi dan ekspirasi.</li>
              <li>Menyelesaikan evaluasi pemahaman sistem pernapasan.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         B. MENU PETUNJUK
         ====================================================================== -->
    <section id="section-petunjuk" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">🧭</div>
            <div>
              <h2>Petunjuk Penggunaan Media</h2>
              <p>Pahami fungsi tombol dan alur petualangan belajarmu agar hasil maksimal!</p>
            </div>
          </div>
        </div>

        <div class="guide-grid">
          <div class="guide-card">
            <div class="guide-step-num">1</div>
            <h3>🏠 Isi Identitas Siswa</h3>
            <p>Pada halaman <strong>Beranda</strong>, isi Nama Lengkap dan Kelas kamu. Data tersimpan otomatis di perangkat sehingga progres belajarmu aman.</p>
          </div>
          <div class="guide-card">
            <div class="guide-step-num">2</div>
            <h3>📖 Pelajari Materi Bertahap</h3>
            <p>Buka menu <strong>Materi</strong> dan klik setiap tab dari bagian 1 hingga 5 untuk memahami konsep dasar, fungsi organ, hingga inspirasi &amp; ekspirasi.</p>
          </div>
          <div class="guide-card">
            <div class="guide-step-num">3</div>
            <h3>🔬 Eksplorasi Anatomi 3D/SVG</h3>
            <p>Klik bagian organ pada gambar anatomi untuk melihat detail fungsinya. Jalankan juga tombol <strong>Simulasi Aliran Udara</strong>, <strong>Inspirasi</strong>, dan <strong>Ekspirasi</strong>.</p>
          </div>
          <div class="guide-card">
            <div class="guide-step-num">4</div>
            <h3>🎮 Selesaikan 3 Permainan</h3>
            <p>Mainkan <em>Susun Urutan Organ</em>, <em>Tebak Nama Organ</em>, dan <em>Benar atau Salah</em> untuk melatih ingatanmu dengan umpan balik langsung.</p>
          </div>
          <div class="guide-card">
            <div class="guide-step-num">5</div>
            <h3>📝 Kerjakan Kuis Evaluasi</h3>
            <p>Jawab 10 soal pilihan ganda secara teliti. Nilai otomatis muncul (skala 0–100) lengkap dengan pembahasan dan tombol <strong>Cetak / Simpan PDF</strong>.</p>
          </div>
          <div class="guide-card">
            <div class="guide-step-num">6</div>
            <h3>💭 Refleksi &amp; Penutup</h3>
            <p>Tuliskan refleksi belajarmu, kirim rekap nilai ke Google Spreadsheet guru, dan baca pesan penting menjaga kesehatan paru-paru.</p>
          </div>
        </div>

        <div class="section-footer-nav">
          <button type="button" class="btn btn-outline" onclick="navigateTo('pembuka')">⬅️ Kembali ke Beranda</button>
          <button type="button" class="btn btn-primary" onclick="navigateTo('materi')">Lanjut ke Materi ➡️</button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         C. MENU MATERI (BERTAHAP & INTERAKTIF)
         ====================================================================== -->
    <section id="section-materi" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">📖</div>
            <div>
              <h2>Materi Sistem Pernapasan Manusia</h2>
              <p>Klik setiap tab materi di bawah ini secara berurutan untuk menguasai konsep IPA.</p>
            </div>
          </div>
        </div>

        <div class="materi-tabs" role="tablist">
          <button type="button" class="materi-tab-btn active" onclick="switchMateriTab(0)">1. Pengertian Pernapasan</button>
          <button type="button" class="materi-tab-btn" onclick="switchMateriTab(1)">2. Organ Pernapasan</button>
          <button type="button" class="materi-tab-btn" onclick="switchMateriTab(2)">3. Fungsi Setiap Organ</button>
          <button type="button" class="materi-tab-btn" onclick="switchMateriTab(3)">4. Urutan Jalannya Udara</button>
          <button type="button" class="materi-tab-btn" onclick="switchMateriTab(4)">5. Inspirasi &amp; Ekspirasi</button>
        </div>

        <!-- Tab 1: Pengertian -->
        <div class="materi-panel active" id="materi-panel-0">
          <h3>🌬️ 1. Pengertian Sistem Pernapasan Manusia</h3>
          <p>
            <strong>Bernapas (Respirasi)</strong> adalah proses menghirup udara yang mengandung <strong>oksigen (O₂)</strong> dari lingkungan ke dalam tubuh serta mengembuskan udara yang mengandung <strong>karbon dioksida (CO₂)</strong> dan uap air (H₂O) keluar dari tubuh.
          </p>
          <div class="concept-highlight">
            💡 <strong>Mengapa tubuh kita membutuhkan oksigen?</strong><br />
            Oksigen digunakan oleh sel-sel tubuh untuk membakar sari-sari makanan (glukosa) guna menghasilkan <strong>energi</strong> yang kita pakai untuk bergerak, berpikir, tumbuh, dan beraktivitas sehari-hari.
          </div>
          <p>
            <strong>Sistem pernapasan manusia</strong> adalah sekumpulan organ yang bekerja sama untuk melakukan pertukaran gas antara udara luar dengan darah di dalam tubuh.
          </p>
        </div>

        <!-- Tab 2: Organ-organ -->
        <div class="materi-panel" id="materi-panel-1">
          <h3>🫁 2. Organ-Organ Pernapasan Manusia</h3>
          <p>Sistem pernapasan manusia tersusun atas saluran pernapasan dan organ utama pertukaran gas:</p>
          <div class="organ-cards-grid">
            <div class="organ-mini-card">
              <h4>1️⃣ Rongga Hidung</h4>
              <p>Pintu masuk pertama udara pernapasan dari luar tubuh menuju saluran berikutnya.</p>
            </div>
            <div class="organ-mini-card">
              <h4>2️⃣ Faring (Tekak)</h4>
              <p>Persimpangan antara saluran pernapasan (tenggorokan) dan saluran pencernaan (kerongkongan).</p>
            </div>
            <div class="organ-mini-card">
              <h4>3️⃣ Laring (Pangkal Tenggorokan)</h4>
              <p>Menghubungkan faring dengan trakea; di dalamnya terdapat epiglotis dan pita suara.</p>
            </div>
            <div class="organ-mini-card">
              <h4>4️⃣ Trakea (Batang Tenggorokan)</h4>
              <p>Saluran berupa pipa berlapis cincin tulang rawan yang membentang dari leher ke rongga dada.</p>
            </div>
            <div class="organ-mini-card">
              <h4>5️⃣ Bronkus</h4>
              <p>Dua cabang utama dari trakea yang masing-masing menuju paru-paru kanan dan paru-paru kiri.</p>
            </div>
            <div class="organ-mini-card">
              <h4>6️⃣ Bronkiolus</h4>
              <p>Cabang-cabang kecil dari bronkus di dalam paru-paru yang ujungnya bermuara pada alveolus.</p>
            </div>
            <div class="organ-mini-card">
              <h4>7️⃣ Alveolus</h4>
              <p>Gelembung-gelembung udara sangat kecil berdinding tipis yang dikelilingi kapiler darah di paru-paru.</p>
            </div>
            <div class="organ-mini-card">
              <h4>8️⃣ Paru-paru &amp; Diafragma</h4>
              <p>Paru-paru dilindungi selaput pleura, sedangkan diafragma adalah otot pemisah rongga dada dan perut.</p>
            </div>
          </div>
        </div>

        <!-- Tab 3: Fungsi setiap organ -->
        <div class="materi-panel" id="materi-panel-2">
          <h3>⚙️ 3. Fungsi Setiap Organ Pernapasan</h3>
          <div class="comparison-table-wrap">
            <table class="ipa-table">
              <thead>
                <tr>
                  <th style="width: 24%;">Nama Organ</th>
                  <th>Fungsi Utama dalam Sistem Pernapasan</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><strong>Hidung</strong></td>
                  <td>Menyaring debu/kotoran oleh <em>rambut hidung</em>, melembapkan udara oleh <em>selaput lendir</em>, dan menghangatkan udara oleh pembuluh darah.</td>
                </tr>
                <tr>
                  <td><strong>Faring</strong></td>
                  <td>Menyalurkan udara dari rongga hidung menuju laring serta menjadi ruang resonansi suara.</td>
                </tr>
                <tr>
                  <td><strong>Laring</strong></td>
                  <td>Melindungi saluran napas saat menelan makanan menggunakan katup <em>epiglotis</em> dan menghasilkan suara melalui getaran <em>pita suara</em>.</td>
                </tr>
                <tr>
                  <td><strong>Trakea</strong></td>
                  <td>Menyalurkan udara ke bronkus serta menyaring debu halus dengan <em>silia</em> (rambut getar) yang mendorong kotoran keluar.</td>
                </tr>
                <tr>
                  <td><strong>Bronkus</strong></td>
                  <td>Membagi aliran udara dari trakea masuk ke paru-paru kanan dan paru-paru kiri.</td>
                </tr>
                <tr>
                  <td><strong>Bronkiolus</strong></td>
                  <td>Menyalurkan udara dari bronkus menuju gelembung-gelembung alveolus.</td>
                </tr>
                <tr>
                  <td><strong>Alveolus</strong></td>
                  <td>Tempat terjadinya <strong>pertukaran gas oksigen (O₂) dan karbon dioksida (CO₂) secara difusi</strong> dengan pembuluh kapiler darah.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Tab 4: Urutan perjalanan udara -->
        <div class="materi-panel" id="materi-panel-3">
          <h3>🛤️ 4. Urutan Perjalanan Udara Saat Bernapas</h3>
          <p>Ketika kamu menarik napas (inspirasi), udara bergerak mengikuti urutan saluran berikut secara sistematis:</p>
          <div class="airway-flow" aria-label="Urutan Aliran Udara">
            <span class="flow-node">1. Hidung</span>
            <span class="flow-arrow">➔</span>
            <span class="flow-node">2. Faring</span>
            <span class="flow-arrow">➔</span>
            <span class="flow-node">3. Laring</span>
            <span class="flow-arrow">➔</span>
            <span class="flow-node">4. Trakea</span>
            <span class="flow-arrow">➔</span>
            <span class="flow-node">5. Bronkus</span>
            <span class="flow-arrow">➔</span>
            <span class="flow-node">6. Bronkiolus</span>
            <span class="flow-arrow">➔</span>
            <span class="flow-node">7. Alveolus</span>
          </div>
          <div class="concept-highlight">
            🔄 <strong>Saat Mengembuskan Napas (Ekspirasi):</strong><br />
            Udara yang kaya karbon dioksida (CO₂) bergerak dengan arah sebaliknya, yaitu dari:<br />
            <strong>Alveolus ➔ Bronkiolus ➔ Bronkus ➔ Trakea ➔ Laring ➔ Faring ➔ Hidung</strong>.
          </div>
        </div>

        <!-- Tab 5: Inspirasi & Ekspirasi -->
        <div class="materi-panel" id="materi-panel-4">
          <h3>🎈 5. Mekanisme Inspirasi dan Ekspirasi</h3>
          <p>Dalam satu kali siklus bernapas terjadi dua fase, yaitu <strong>inspirasi</strong> (menghirup udara) dan <strong>ekspirasi</strong> (mengembuskan udara), yang melibatkan pernapasan dada (otot antartulang rusuk) dan pernapasan perut (otot diafragma).</p>

          <div class="comparison-table-wrap">
            <table class="ipa-table">
              <thead>
                <tr>
                  <th>Aspek Perbedaan</th>
                  <th>Inspirasi (Menghirup Udara)</th>
                  <th>Ekspirasi (Mengembuskan Udara)</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><strong>Otot Antartulang Rusuk</strong></td>
                  <td>Berkontraksi ➔ tulang rusuk terangkat ke atas.</td>
                  <td>Berelaksasi ➔ tulang rusuk turun kembali.</td>
                </tr>
                <tr>
                  <td><strong>Otot Diafragma</strong></td>
                  <td>Berkontraksi ➔ posisi diafragma menjadi <strong>mendatar</strong>.</td>
                  <td>Berelaksasi ➔ posisi diafragma kembali <strong>melengkung ke atas</strong>.</td>
                </tr>
                <tr>
                  <td><strong>Volume Rongga Dada</strong></td>
                  <td><strong>Membesar</strong> (mengembang).</td>
                  <td><strong>Mengecil</strong> (menyempit).</td>
                </tr>
                <tr>
                  <td><strong>Tekanan Udara Paru-paru</strong></td>
                  <td>Lebih <strong>kecil</strong> daripada tekanan udara luar.</td>
                  <td>Lebih <strong>besar</strong> daripada tekanan udara luar.</td>
                </tr>
                <tr>
                  <td><strong>Arah Aliran Udara</strong></td>
                  <td>Udara luar <strong>masuk</strong> ke dalam paru-paru.</td>
                  <td>Udara dari paru-paru <strong>keluar</strong> ke lingkungan.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="section-footer-nav">
          <button type="button" class="btn btn-outline" onclick="navigateTo('petunjuk')">⬅️ Petunjuk</button>
          <button type="button" class="btn btn-primary" onclick="navigateTo('anatomi')">Lanjut ke Eksplorasi Anatomi ➡️</button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         D. ANIMASI INTERAKTIF ANATOMI
         ====================================================================== -->
    <section id="section-anatomi" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">🔬</div>
            <div>
              <h2>Eksplorasi Anatomi Interaktif</h2>
              <p>Klik bagian organ pada gambar anatomi untuk mempelajari fungsinya, atau jalankan simulasi!</p>
            </div>
          </div>
        </div>

        <div class="anatomy-workspace">
          <!-- Kanvas SVG Interaktif -->
          <div class="svg-stage" id="anatomyStage">
            <div class="sim-controls">
              <button type="button" class="sim-btn" id="btnSimAirflow" onclick="toggleAirflowSim()">
                🌬️ Simulasi Aliran Udara
              </button>
              <button type="button" class="sim-btn green" id="btnSimInspirasi" onclick="setBreathingState('inspirasi')">
                ⬆️ Simulasi Inspirasi
              </button>
              <button type="button" class="sim-btn green" id="btnSimEkspirasi" onclick="setBreathingState('ekspirasi')">
                ⬇️ Simulasi Ekspirasi
              </button>
            </div>

            <div id="simStatusBanner" style="font-size: 0.82rem; font-weight: 700; color: var(--primary-dark); margin-bottom: 0.5rem; min-height: 22px;">
              Klik salah satu organ (nomor 1–7) pada gambar di bawah ini!
            </div>

            <svg id="anatomySvg" viewBox="0 0 440 430" xmlns="http://www.w3.org/2000/svg" aria-label="Diagram Interaktif Sistem Pernapasan Manusia">
              <defs>
                <linearGradient id="bodySkin" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#ffffff" />
                  <stop offset="100%" stop-color="#e0f2fe" />
                </linearGradient>
                <linearGradient id="lungFill" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="#fda4af" />
                  <stop offset="100%" stop-color="#fb7185" />
                </linearGradient>
              </defs>

              <!-- Siluet Tubuh Atas -->
              <path d="M165,25 C165,8 265,8 272,38 C280,68 272,96 248,112 L248,136 C315,148 365,192 372,272 L372,405 L68,405 L68,272 C75,192 125,148 192,136 L192,112 C175,98 165,62 165,25 Z" fill="url(#bodySkin)" stroke="#93c5fd" stroke-width="3" />

              <!-- Kelompok Paru-paru & Diafragma yang ikut bergerak saat Inspirasi/Ekspirasi -->
              <g class="breathing-lungs">
                <!-- Paru-paru Kanan (di kiri layar) -->
                <path d="M204,195 C152,195 104,238 104,308 C104,338 134,348 175,342 C196,338 204,322 204,298 Z" fill="url(#lungFill)" stroke="#e11d48" stroke-width="2.5" opacity="0.88" />
                <!-- Paru-paru Kiri (di kanan layar) -->
                <path d="M236,195 C288,195 336,238 336,308 C336,338 306,348 265,342 C244,338 236,322 236,298 Z" fill="url(#lungFill)" stroke="#e11d48" stroke-width="2.5" opacity="0.88" />

                <!-- 5. BRONKUS -->
                <g id="organ-bronkus" class="organ-hotspot" onclick="selectOrgan('bronkus')">
                  <path d="M220,196 L184,228 M220,196 L256,228" stroke="#0284c7" stroke-width="11" stroke-linecap="round" />
                  <path d="M220,196 L184,228 M220,196 L256,228" stroke="#bae6fd" stroke-width="4" stroke-linecap="round" />
                </g>

                <!-- 6. BRONKIOLUS -->
                <g id="organ-bronkiolus" class="organ-hotspot" onclick="selectOrgan('bronkiolus')">
                  <path d="M184,228 L152,256 M184,228 L174,274 M152,256 L136,280 M256,228 L288,256 M256,228 L266,274 M288,256 L304,280" stroke="#0ea5e9" stroke-width="5.5" stroke-linecap="round" />
                </g>

                <!-- 7. ALVEOLUS -->
                <g id="organ-alveolus" class="organ-hotspot" onclick="selectOrgan('alveolus')">
                  <circle cx="134" cy="284" r="9" fill="#fef08a" stroke="#eab308" stroke-width="2" />
                  <circle cx="146" cy="292" r="8" fill="#fef08a" stroke="#eab308" stroke-width="2" />
                  <circle cx="174" cy="278" r="9" fill="#fef08a" stroke="#eab308" stroke-width="2" />
                  <circle cx="306" cy="284" r="9" fill="#fef08a" stroke="#eab308" stroke-width="2" />
                  <circle cx="294" cy="292" r="8" fill="#fef08a" stroke="#eab308" stroke-width="2" />
                  <circle cx="266" cy="278" r="9" fill="#fef08a" stroke="#eab308" stroke-width="2" />
                </g>
              </g>

              <!-- 1. HIDUNG -->
              <g id="organ-hidung" class="organ-hotspot" onclick="selectOrgan('hidung')">
                <path d="M166,58 C184,52 212,54 220,68 L220,82 C202,82 184,78 168,72 Z" fill="#38bdf8" stroke="#0369a1" stroke-width="2.5" />
              </g>

              <!-- 2. FARING -->
              <g id="organ-faring" class="organ-hotspot" onclick="selectOrgan('faring')">
                <rect x="211" y="74" width="18" height="32" rx="6" fill="#0ea5e9" stroke="#0369a1" stroke-width="2.5" />
              </g>

              <!-- 3. LARING -->
              <g id="organ-laring" class="organ-hotspot" onclick="selectOrgan('laring')">
                <rect x="209" y="106" width="22" height="24" rx="7" fill="#10b981" stroke="#047857" stroke-width="2.5" />
              </g>

              <!-- 4. TRAKEA -->
              <g id="organ-trakea" class="organ-hotspot" onclick="selectOrgan('trakea')">
                <rect x="211" y="130" width="18" height="68" rx="6" fill="#0284c7" stroke="#0369a1" stroke-width="2.5" />
                <line x1="212" y1="143" x2="228" y2="143" stroke="#e0f2fe" stroke-width="2.5" />
                <line x1="212" y1="156" x2="228" y2="156" stroke="#e0f2fe" stroke-width="2.5" />
                <line x1="212" y1="169" x2="228" y2="169" stroke="#e0f2fe" stroke-width="2.5" />
                <line x1="212" y1="182" x2="228" y2="182" stroke="#e0f2fe" stroke-width="2.5" />
              </g>

              <!-- DIAFRAGMA -->
              <path class="diaphragm-curve" d="M104,356 Q220,318 336,356" fill="none" stroke="#10b981" stroke-width="9" stroke-linecap="round" />
              <text x="220" y="378" text-anchor="middle" fill="#047857" font-size="12" font-weight="800">Otot Diafragma</text>

              <!-- Jalur & Partikel Animasi Aliran Udara -->
              <path id="airflowPathLeft" d="M168,65 L220,76 L220,196 L184,228 L152,256 L136,284" fill="none" stroke="#f59e0b" stroke-width="3" stroke-dasharray="6 6" opacity="0.55" />
              <path id="airflowPathRight" d="M168,65 L220,76 L220,196 L256,228 L288,256 L304,284" fill="none" stroke="#f59e0b" stroke-width="3" stroke-dasharray="6 6" opacity="0.55" />

              <circle class="air-particle" r="6" fill="#f59e0b" stroke="#fff" stroke-width="1.5" style="offset-path: path('M168,65 L220,76 L220,196 L184,228 L152,256 L136,284');" />
              <circle class="air-particle" r="6" fill="#10b981" stroke="#fff" stroke-width="1.5" style="offset-path: path('M168,65 L220,76 L220,196 L256,228 L288,256 L304,284'); animation-delay: 0.7s;" />
              <circle class="air-particle" r="6" fill="#f59e0b" stroke="#fff" stroke-width="1.5" style="offset-path: path('M168,65 L220,76 L220,196 L184,228 L152,256 L136,284'); animation-delay: 1.4s;" />
              <circle class="air-particle" r="6" fill="#10b981" stroke="#fff" stroke-width="1.5" style="offset-path: path('M168,65 L220,76 L220,196 L256,228 L288,256 L304,284'); animation-delay: 2.1s;" />

              <!-- Pin Nomor Interaktif (1-7) -->
              <g class="hotspot-pin" onclick="selectOrgan('hidung')">
                <line x1="175" y1="64" x2="112" y2="54" stroke="#0369a1" stroke-width="1.5" />
                <circle cx="100" cy="52" r="13" fill="#0284c7" stroke="#fff" stroke-width="2" />
                <text x="100" y="56" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">1</text>
              </g>
              <g class="hotspot-pin" onclick="selectOrgan('faring')">
                <line x1="229" y1="90" x2="305" y2="82" stroke="#0369a1" stroke-width="1.5" />
                <circle cx="318" cy="80" r="13" fill="#0284c7" stroke="#fff" stroke-width="2" />
                <text x="318" y="84" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">2</text>
              </g>
              <g class="hotspot-pin" onclick="selectOrgan('laring')">
                <line x1="231" y1="118" x2="315" y2="118" stroke="#047857" stroke-width="1.5" />
                <circle cx="328" cy="118" r="13" fill="#10b981" stroke="#fff" stroke-width="2" />
                <text x="328" y="122" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">3</text>
              </g>
              <g class="hotspot-pin" onclick="selectOrgan('trakea')">
                <line x1="211" y1="162" x2="115" y2="156" stroke="#0369a1" stroke-width="1.5" />
                <circle cx="102" cy="155" r="13" fill="#0284c7" stroke="#fff" stroke-width="2" />
                <text x="102" y="159" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">4</text>
              </g>
              <g class="hotspot-pin" onclick="selectOrgan('bronkus')">
                <line x1="256" y1="222" x2="352" y2="205" stroke="#0369a1" stroke-width="1.5" />
                <circle cx="364" cy="203" r="13" fill="#0284c7" stroke="#fff" stroke-width="2" />
                <text x="364" y="207" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">5</text>
              </g>
              <g class="hotspot-pin" onclick="selectOrgan('bronkiolus')">
                <line x1="292" y1="256" x2="368" y2="256" stroke="#0369a1" stroke-width="1.5" />
                <circle cx="380" cy="256" r="13" fill="#0284c7" stroke="#fff" stroke-width="2" />
                <text x="380" y="260" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">6</text>
              </g>
              <g class="hotspot-pin" onclick="selectOrgan('alveolus')">
                <line x1="306" y1="290" x2="368" y2="312" stroke="#b45309" stroke-width="1.5" />
                <circle cx="380" cy="316" r="13" fill="#f59e0b" stroke="#fff" stroke-width="2" />
                <text x="380" y="320" text-anchor="middle" fill="#fff" font-size="11" font-weight="bold">7</text>
              </g>
            </svg>
          </div>

          <!-- Panel Detail Organ Terpilih -->
          <div class="organ-detail-panel">
            <p style="font-size: 0.85rem; font-weight: 700; color: var(--text-muted); margin-bottom: 0.6rem;">
              Pilih Organ Pernapasan (Urutan 1 ➔ 7):
            </p>
            <div class="organ-chip-list" id="organChipList"></div>

            <div class="organ-detail-card" id="organDetailCard">
              <!-- Diisi dinamis lewat JS -->
            </div>

            <div class="concept-highlight" style="margin-top: 1rem; font-size: 0.86rem;">
              <strong>Alur Perjalanan Udara Masuk:</strong><br />
              Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus
            </div>
          </div>
        </div>

        <div class="section-footer-nav">
          <button type="button" class="btn btn-outline" onclick="navigateTo('materi')">⬅️ Kembali ke Materi</button>
          <button type="button" class="btn btn-primary" onclick="navigateTo('permainan')">Lanjut ke Permainan Edukatif ➡️</button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         E. PERMAINAN EDUKATIF (3 AKTIVITAS INTERAKTIF)
         ====================================================================== -->
    <section id="section-permainan" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">🎮</div>
            <div>
              <h2>Permainan Edukatif Pernapasan</h2>
              <p>Selesaikan ketiga tantangan seru ini untuk menguji pemahamanmu!</p>
            </div>
          </div>
        </div>

        <div class="game-selector-tabs">
          <div class="game-tab-card active" id="gtab-0" onclick="switchGameTab(0)">
            <div class="g-icon">🧩</div>
            <h4>1. Susun Urutan Organ</h4>
            <span id="gstatus-0">Belum Selesai</span>
          </div>
          <div class="game-tab-card" id="gtab-1" onclick="switchGameTab(1)">
            <div class="g-icon">🔍</div>
            <h4>2. Tebak Nama Organ</h4>
            <span id="gstatus-1">Skor: 0/5</span>
          </div>
          <div class="game-tab-card" id="gtab-2" onclick="switchGameTab(2)">
            <div class="g-icon">⚖️</div>
            <h4>3. Benar atau Salah</h4>
            <span id="gstatus-2">Skor: 0/6</span>
          </div>
        </div>

        <!-- PERMAINAN 1: SUSUN URUTAN ORGAN -->
        <div class="game-panel active" id="game-panel-0">
          <h3 style="color: var(--primary-dark); text-align: center;">🧩 Susun Urutan Jalannya Udara Pernapasan</h3>
          <p style="text-align: center; font-size: 0.9rem; color: var(--text-muted); max-width: 600px; margin: 0.35rem auto 0;">
            Seret kartu organ <strong>atau</strong> gunakan tombol panah <strong>▲ / ▼</strong> untuk mengurutkan jalur masuknya udara dari luar tubuh (No. 1) hingga tempat pertukaran gas (No. 7).
          </p>

          <ul class="sortable-list" id="sortableOrganList"></ul>

          <div style="display: flex; justify-content: center; gap: 0.75rem; flex-wrap: wrap;">
            <button type="button" class="btn btn-secondary" onclick="checkOrderGame()">✅ Periksa Urutan</button>
            <button type="button" class="btn btn-outline" onclick="initOrderGame()">🔀 Acak Ulang</button>
          </div>

          <div id="orderGameFeedback" class="feedback-banner" style="max-width: 620px; margin: 1rem auto 0;"></div>
        </div>

        <!-- PERMAINAN 2: TEBAK NAMA ORGAN -->
        <div class="game-panel" id="game-panel-1">
          <div class="guess-box">
            <div style="display: flex; justify-content: space-between; font-size: 0.85rem; font-weight: 800; color: var(--primary-dark); margin-bottom: 0.75rem;">
              <span id="guessProgressText">Soal 1 dari 5</span>
              <span id="guessScoreText">Skor: 0</span>
            </div>

            <div class="guess-svg-preview" id="guessSvgContainer"></div>
            <p id="guessClueText" style="font-weight: 700; font-size: 1rem; color: var(--text-main);"></p>

            <div class="guess-options" id="guessOptionsContainer"></div>

            <div id="guessFeedback" class="feedback-banner"></div>

            <div style="margin-top: 1.15rem;">
              <button type="button" class="btn btn-primary" id="btnNextGuess" style="display: none;" onclick="nextGuessQuestion()">
                Soal Berikutnya ➡️
              </button>
              <button type="button" class="btn btn-outline" id="btnRestartGuess" style="display: none;" onclick="initGuessGame()">
                🔄 Main Lagi
              </button>
            </div>
          </div>
        </div>

        <!-- PERMAINAN 3: BENAR ATAU SALAH -->
        <div class="game-panel" id="game-panel-2">
          <div class="tf-card">
            <div style="display: flex; justify-content: space-between; font-size: 0.85rem; font-weight: 800; color: var(--primary-dark); margin-bottom: 0.5rem;">
              <span id="tfProgressText">Pernyataan 1 dari 6</span>
              <span id="tfScoreText">Skor: 0</span>
            </div>

            <div class="tf-statement" id="tfStatementText"></div>

            <div class="tf-actions">
              <button type="button" class="tf-btn true-btn" id="btnTfTrue" onclick="answerTrueFalse(true)">✔️ BENAR</button>
              <button type="button" class="tf-btn false-btn" id="btnTfFalse" onclick="answerTrueFalse(false)">✖️ SALAH</button>
            </div>

            <div id="tfFeedback" class="feedback-banner"></div>

            <div style="margin-top: 1.15rem;">
              <button type="button" class="btn btn-primary" id="btnNextTf" style="display: none;" onclick="nextTfQuestion()">
                Pernyataan Berikutnya ➡️
              </button>
              <button type="button" class="btn btn-outline" id="btnRestartTf" style="display: none;" onclick="initTfGame()">
                🔄 Main Lagi
              </button>
            </div>
          </div>
        </div>

        <div class="section-footer-nav">
          <button type="button" class="btn btn-outline" onclick="navigateTo('anatomi')">⬅️ Kembali ke Anatomi</button>
          <button type="button" class="btn btn-primary" onclick="navigateTo('kuis')">Lanjut ke Kuis Evaluasi ➡️</button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         F. KUIS EVALUASI (10 SOAL PILIHAN GANDA + SKOR OTOMATIS + PDF + SHEETS)
         ====================================================================== -->
    <section id="section-kuis" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">📝</div>
            <div>
              <h2>Kuis Evaluasi Sistem Pernapasan</h2>
              <p>Jawab 10 soal pilihan ganda berikut untuk mengukur penguasaan materimu!</p>
            </div>
          </div>
        </div>

        <!-- Area Soal Aktif -->
        <div id="quizActiveArea">
          <div class="quiz-topbar">
            <span style="font-weight: 800; color: var(--primary-dark);" id="quizQuestionCounter">Soal 1 dari 10</span>
            <div class="quiz-dots" id="quizProgressDots"></div>
          </div>

          <div class="quiz-question-card">
            <div class="quiz-question-text" id="quizQuestionText"></div>
            <div class="quiz-options-list" id="quizOptionsList"></div>

            <div id="quizImmediateFeedback" class="feedback-banner"></div>

            <div style="margin-top: 1.25rem; display: flex; justify-content: flex-end;">
              <button type="button" class="btn btn-primary" id="btnQuizNext" style="display: none;" onclick="nextQuizQuestion()">
                Lanjut Soal Berikutnya ➡️
              </button>
            </div>
          </div>
        </div>

        <!-- Area Hasil Akhir Evaluasi -->
        <div id="quizResultArea" style="display: none;">
          <div class="result-summary-box">
            <div class="score-circle">
              <span class="score-val" id="finalScoreValue">0</span>
              <span class="score-label">NILAI AKHIR</span>
            </div>
            <h3 id="finalPredicateTitle" style="font-size: 1.4rem; color: var(--primary-dark); margin-bottom: 0.4rem;"></h3>
            <p id="finalMotivationText" style="max-width: 600px; margin: 0 auto 1rem; color: var(--text-muted); font-weight: 600;"></p>

            <div style="display: inline-flex; flex-wrap: wrap; justify-content: center; gap: 0.75rem; background: white; padding: 0.65rem 1.15rem; border-radius: 12px; font-size: 0.85rem; font-weight: 700; color: var(--text-main);">
              <span id="resStudentName">Nama: -</span>
              <span>•</span>
              <span id="resStudentClass">Kelas: -</span>
              <span>•</span>
              <span id="resTimestamp">Waktu: -</span>
            </div>

            <div class="no-print" style="display: flex; flex-wrap: wrap; justify-content: center; gap: 0.75rem; margin-top: 1.35rem;">
              <button type="button" class="btn btn-secondary" id="btnSendToSheets" onclick="sendResultToGoogleSheets()">
                ☁️ Kirim Nilai ke Google Sheets
              </button>
              <button type="button" class="btn btn-primary" onclick="window.print()">
                🖨️ Cetak / Simpan PDF
              </button>
              <button type="button" class="btn btn-outline" onclick="restartQuiz()">
                🔄 Ulangi Kuis
              </button>
            </div>
            <p id="sheetsStatusText" style="font-size: 0.82rem; font-weight: 700; margin-top: 0.65rem; color: var(--primary-dark);"></p>
          </div>

          <h4 style="color: var(--primary-dark); margin-bottom: 0.5rem;">📋 Rincian Pembahasan Jawabanmu:</h4>
          <div class="review-list" id="quizReviewList"></div>
        </div>

        <div class="section-footer-nav">
          <button type="button" class="btn btn-outline" onclick="navigateTo('permainan')">⬅️ Kembali ke Permainan</button>
          <button type="button" class="btn btn-primary" onclick="navigateTo('refleksi')">Lanjut ke Refleksi ➡️</button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         G. REFLEKSI PEMBELAJARAN
         ====================================================================== -->
    <section id="section-refleksi" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">💭</div>
            <div>
              <h2>Refleksi Pembelajaran</h2>
              <p>Tuliskan pendapat dan pengalaman belajarmu setelah menjelajahi sistem pernapasan!</p>
            </div>
          </div>
        </div>

        <div class="reflection-card">
          <label for="refQ1">1. Apa pengetahuan baru yang kamu dapatkan hari ini?</label>
          <textarea id="refQ1" class="form-control" placeholder="Tuliskan hal baru yang kamu pelajari tentang sistem pernapasan manusia..."></textarea>
        </div>

        <div class="reflection-card">
          <label for="refQ2">2. Organ pernapasan apa yang paling menarik untuk kamu pelajari? Mengapa?</label>
          <textarea id="refQ2" class="form-control" placeholder="Contoh: Alveolus, karena bentuknya seperti gelembung kecil tempat pertukaran O2 dan CO2..."></textarea>
        </div>

        <div class="reflection-card">
          <label for="refQ3">3. Mengapa kita harus menjaga kesehatan organ pernapasan kita?</label>
          <textarea id="refQ3" class="form-control" placeholder="Tuliskan alasan pentingnya merawat paru-paru dan saluran pernapasan..."></textarea>
        </div>

        <div style="display: flex; gap: 0.75rem; flex-wrap: wrap;">
          <button type="button" class="btn btn-secondary" onclick="saveReflection()">
            💾 Simpan Refleksi
          </button>
          <button type="button" class="btn btn-outline" onclick="sendResultToGoogleSheets(true)">
            ☁️ Kirim Refleksi &amp; Nilai ke Guru
          </button>
        </div>

        <div class="section-footer-nav">
          <button type="button" class="btn btn-outline" onclick="navigateTo('kuis')">⬅️ Kembali ke Kuis</button>
          <button type="button" class="btn btn-primary" onclick="navigateTo('penutup')">Lanjut ke Halaman Penutup ➡️</button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         H. HALAMAN PENUTUP
         ====================================================================== -->
    <section id="section-penutup" class="page-section">
      <div class="card">
        <div class="section-header">
          <div class="section-title-group">
            <div class="section-badge-icon">🏆</div>
            <div>
              <h2>Selamat! Petualangan Belajar Selesai</h2>
              <p>Rangkuman pembelajaran dan pesan menjaga kesehatan sistem pernapasan.</p>
            </div>
          </div>
        </div>

        <div class="concept-highlight">
          <h3 style="color: var(--primary-dark); margin-bottom: 0.5rem;">📌 Kesimpulan Pembelajaran</h3>
          <ul style="padding-left: 1.25rem; display: flex; flex-direction: column; gap: 0.4rem;">
            <li>Sistem pernapasan manusia berfungsi mengambil <strong>oksigen (O₂)</strong> untuk menghasilkan energi dan mengeluarkan <strong>karbon dioksida (CO₂)</strong>.</li>
            <li>Urutan jalannya udara masuk: <strong>Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus</strong>.</li>
            <li>Pertukaran gas O₂ dan CO₂ berlangsung secara difusi pada gelembung <strong>alveolus</strong> di dalam paru-paru.</li>
            <li><strong>Inspirasi</strong> terjadi saat otot diafragma berkontraksi (mendatar) sehingga volume rongga dada membesar dan udara masuk. <strong>Ekspirasi</strong> terjadi saat diafragma berelaksasi (melengkung) sehingga udara keluar.</li>
          </ul>
        </div>

        <h3 style="color: var(--secondary-dark); margin: 1.5rem 0 0.75rem; text-align: center;">
          💚 Mari Jaga Kesehatan Organ Pernapasan Kita!
        </h3>

        <div class="health-tips-grid">
          <div class="health-tip-item">
            <div class="tip-emoji">🚭</div>
            <h4>Hindari Asap Rokok &amp; Polusi</h4>
            <p>Asap rokok dan polusi udara mengandung zat beracun yang dapat merusak silia dan alveolus paru-paru.</p>
          </div>
          <div class="health-tip-item">
            <div class="tip-emoji">🏃‍♂️</div>
            <h4>Olahraga Secara Teratur</h4>
            <p>Aktivitas fisik melatih otot pernapasan dan meningkatkan kapasitas vital paru-paru agar tetap bugar.</p>
          </div>
          <div class="health-tip-item">
            <div class="tip-emoji">😷</div>
            <h4>Gunakan Masker Saat Berdebu</h4>
            <p>Melindungi saluran pernapasan dari debu, virus, bakteri, dan partikel berbahaya di udara.</p>
          </div>
          <div class="health-tip-item">
            <div class="tip-emoji">🥦</div>
            <h4>Konsumsi Makanan Bergizi</h4>
            <p>Buah dan sayur kaya antioksidan membantu memperkuat daya tahan sistem pernapasan tubuh.</p>
          </div>
        </div>

        <div style="text-align: center; margin-top: 1.75rem; display: flex; justify-content: center; gap: 0.85rem; flex-wrap: wrap;">
          <button type="button" class="btn btn-primary" onclick="navigateTo('kuis')">📊 Lihat Rekap Nilai Kuis</button>
          <button type="button" class="btn btn-danger-outline" onclick="confirmResetApp()">🔄 Ulangi Pembelajaran dari Awal</button>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       MODAL PENGATURAN GURU (INTEGRASI GOOGLE DOCS & GOOGLE SHEETS)
       ======================================================================== -->
  <div class="modal-backdrop" id="teacherModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>⚙️ Konfigurasi Integrasi Google (Khusus Guru)</h3>
        <button type="button" class="close-modal-btn" onclick="closeTeacherModal()">✕</button>
      </div>
      <p style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 1rem;">
        Tempelkan tautan Google Docs dan URL Web App Google Apps Script di bawah ini. Pengaturan tersimpan di browser perangkat ini, atau dapat juga diisi permanen pada variabel <code>GOOGLE_CONFIG</code> di bagian atas kode JavaScript.
      </p>

      <div class="form-group" style="margin-bottom: 0.85rem;">
        <label for="cfgAppsScriptUrl">URL Web App Google Apps Script (Rekap Nilai ke Google Sheets)</label>
        <input type="url" id="cfgAppsScriptUrl" class="form-control" placeholder="https://script.google.com/macros/s/AKfycb.../exec" />
      </div>

      <div class="form-group" style="margin-bottom: 0.85rem;">
        <label for="cfgLkpdUrl">URL Google Docs LKPD Peserta Didik</label>
        <input type="url" id="cfgLkpdUrl" class="form-control" placeholder="https://docs.google.com/document/d/..." />
      </div>

      <div class="form-group" style="margin-bottom: 1.15rem;">
        <label for="cfgMateriUrl">URL Google Docs Materi Tambahan</label>
        <input type="url" id="cfgMateriUrl" class="form-control" placeholder="https://docs.google.com/document/d/..." />
      </div>

      <div style="display: flex; justify-content: flex-end; gap: 0.65rem;">
        <button type="button" class="btn btn-outline" onclick="closeTeacherModal()">Batal</button>
        <button type="button" class="btn btn-primary" onclick="saveTeacherConfig()">💾 Simpan Pengaturan</button>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       MODAL KONFIRMASI RESET (PENGGANTI confirm() BROWSER)
       ======================================================================== -->
  <div class="modal-backdrop" id="resetModal">
    <div class="modal-box" style="max-width: 420px; text-align: center;">
      <div style="font-size: 2.5rem; margin-bottom: 0.5rem;">🔄</div>
      <h3 style="color: var(--primary-dark); margin-bottom: 0.5rem;">Ulangi Pembelajaran?</h3>
      <p style="font-size: 0.9rem; color: var(--text-muted); margin-bottom: 1.25rem;">
        Semua progres belajar, skor permainan, jawaban kuis, dan catatan refleksi di perangkat ini akan diatur ulang ke awal.
      </p>
      <div style="display: flex; justify-content: center; gap: 0.75rem;">
        <button type="button" class="btn btn-outline" onclick="closeResetModal()">Batal</button>
        <button type="button" class="btn btn-danger-outline" style="background: var(--danger); color: white; border-color: var(--danger);" onclick="executeResetApp()">
          Ya, Ulangi Sekarang
        </button>
      </div>
    </div>
  </div>

  <!-- Wadah Toast Notifikasi -->
  <div class="toast-container" id="toastContainer"></div>

  <!-- ========================================================================
       JAVASCRIPT: LOGIKA INTERAKTIF, DATA IPA, LOCALSTORAGE & INTEGRASI GOOGLE
       ======================================================================== -->
  <script>
    /**
     * =========================================================================
     * KONFIGURASI INTEGRASI GOOGLE (UNTUK DIISI GURU)
     * =========================================================================
     * Petunjuk untuk Guru:
     * 1. APPS_SCRIPT_URL : Isi dengan URL Web App dari Google Apps Script yang
     *    terhubung ke Google Spreadsheet rekap nilai siswa.
     * 2. LKPD_DOCS_URL   : Isi dengan tautan berbagi (Anyone with link can view)
     *    dokumen Google Docs LKPD peserta didik.
     * 3. MATERI_DOCS_URL : Isi dengan tautan berbagi dokumen Google Docs Materi Tambahan.
     *
     * Catatan: Jika dibiarkan kosong, media pembelajaran tetap berjalan 100%
     * lancar secara mandiri/offline tanpa error.
     */
    const GOOGLE_CONFIG = {
      APPS_SCRIPT_URL: "", // <-- GANTI DENGAN URL WEB APP GOOGLE APPS SCRIPT ANDA
      LKPD_DOCS_URL: "",   // <-- GANTI DENGAN URL GOOGLE DOCS LKPD ANDA
      MATERI_DOCS_URL: ""  // <-- GANTI DENGAN URL GOOGLE DOCS MATERI TAMBAHAN ANDA
    };

    const STORAGE_KEY = "ipa7_sistem_pernapasan_v1";
    const TEACHER_CFG_KEY = "ipa7_google_config_v1";

    /* =========================================================================
       DATA KONSEP ORGAN PERNAPASAN (LENGKAP DENGAN IKON SVG KUSTOM)
       ========================================================================= */
    const ORGANS_DATA = [
      {
        id: "hidung",
        order: 1,
        name: "Rongga Hidung",
        mainFunction: "Pintu masuk udara; menyaring, menghangatkan, dan melembapkan udara.",
        description: "Di dalam rongga hidung terdapat rambut-rambut hidung untuk menyaring debu kasar, selaput lendir (mukus) untuk melembapkan udara serta menangkap kotoran, dan konka yang kaya pembuluh kapiler untuk menghangatkan suhu udara.",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><path d="M26,12 C34,12 44,26 46,42 C46,48 38,50 28,48 C22,46 18,48 16,44" fill="#bae6fd" stroke="#0284c7" stroke-width="4" stroke-linecap="round"/><circle cx="28" cy="42" r="3" fill="#0369a1"/></svg>`
      },
      {
        id: "faring",
        order: 2,
        name: "Faring (Tekak)",
        mainFunction: "Menyalurkan udara dari rongga hidung menuju laring.",
        description: "Faring merupakan hulu kerongkongan yang menjadi persimpangan antara saluran pernapasan (bagian depan) dan saluran pencernaan (bagian belakang).",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><rect x="22" y="10" width="20" height="44" rx="8" fill="#7dd3fc" stroke="#0284c7" stroke-width="3.5"/><path d="M26,22 L38,22 M26,32 L38,32 M26,42 L38,42" stroke="#0369a1" stroke-width="2.5" stroke-linecap="round"/></svg>`
      },
      {
        id: "laring",
        order: 3,
        name: "Laring (Pangkal Tenggorokan)",
        mainFunction: "Menghubungkan faring dengan trakea, melindungi saluran napas, dan menghasilkan suara.",
        description: "Laring dilengkapi katup epiglotis yang menutup saluran napas saat kita menelan makanan agar tidak tersedak, serta pita suara yang bergetar saat udara melewatinya.",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><rect x="18" y="14" width="28" height="36" rx="10" fill="#a7f3d0" stroke="#059669" stroke-width="3.5"/><path d="M22,32 Q32,24 42,32 Q32,40 22,32 Z" fill="#059669"/></svg>`
      },
      {
        id: "trakea",
        order: 4,
        name: "Trakea (Batang Tenggorokan)",
        mainFunction: "Menyalurkan udara ke bronkus dan menyaring debu halus dengan silia.",
        description: "Trakea berbentuk pipa memanjang yang dindingnya diperkuat cincin-cincin tulang rawan agar saluran tetap terbuka. Dinding dalamnya dilapisi sel bersilia yang mendorong debu keluar.",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><rect x="23" y="8" width="18" height="48" rx="6" fill="#38bdf8" stroke="#0369a1" stroke-width="3"/><line x1="23" y1="18" x2="41" y2="18" stroke="#fff" stroke-width="3"/><line x1="23" y1="28" x2="41" y2="28" stroke="#fff" stroke-width="3"/><line x1="23" y1="38" x2="41" y2="38" stroke="#fff" stroke-width="3"/><line x1="23" y1="48" x2="41" y2="48" stroke="#fff" stroke-width="3"/></svg>`
      },
      {
        id: "bronkus",
        order: 5,
        name: "Bronkus (Cabang Batang Tenggorokan)",
        mainFunction: "Membagi aliran udara dari trakea menuju paru-paru kanan dan kiri.",
        description: "Bronkus merupakan percabangan trakea menjadi dua saluran utama: bronkus kanan menuju paru-paru kanan (lebih vertikal dan lebar) dan bronkus kiri menuju paru-paru kiri.",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><path d="M32,10 L32,28 L14,50 M32,28 L50,50" fill="none" stroke="#0284c7" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/></svg>`
      },
      {
        id: "bronkiolus",
        order: 6,
        name: "Bronkiolus",
        mainFunction: "Menyalurkan udara dari bronkus ke gelembung-gelembung alveolus.",
        description: "Bronkiolus adalah cabang-cabang halus dari bronkus di dalam paru-paru yang tidak lagi memiliki cincin tulang rawan dan berakhir pada kantong alveolus.",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><path d="M32,10 L32,24 L18,38 M18,38 L10,50 M18,38 L24,52 M32,24 L46,38 M46,38 L40,52 M46,38 L54,50" fill="none" stroke="#0ea5e9" stroke-width="4" stroke-linecap="round"/></svg>`
      },
      {
        id: "alveolus",
        order: 7,
        name: "Alveolus",
        mainFunction: "Tempat terjadinya pertukaran gas oksigen (O₂) dan karbon dioksida (CO₂).",
        description: "Alveolus berupa kumpulan gelembung udara sangat kecil berdinding sangat tipis (selapis sel) dan dikelilingi jaringan kapiler darah sehingga gas O₂ dan CO₂ mudah berdifusi.",
        svg: `<svg viewBox="0 0 64 64" width="46" height="46"><circle cx="24" cy="24" r="10" fill="#fef08a" stroke="#eab308" stroke-width="3"/><circle cx="40" cy="24" r="10" fill="#fef08a" stroke="#eab308" stroke-width="3"/><circle cx="20" cy="40" r="10" fill="#fef08a" stroke="#eab308" stroke-width="3"/><circle cx="36" cy="42" r="10" fill="#fef08a" stroke="#eab308" stroke-width="3"/></svg>`
      }
    ];

    /* =========================================================================
       DATA PERMAINAN 2: TEBAK NAMA ORGAN
       ========================================================================= */
    const GUESS_QUESTIONS = [
      {
        organId: "alveolus",
        clue: "Aku berbentuk seperti kumpulan buah anggur kecil di ujung bronkiolus dan menjadi tempat pertukaran O₂ dengan CO₂. Siapakah aku?",
        options: ["Trakea", "Alveolus", "Laring", "Faring"],
        answer: "Alveolus",
        explanation: "Alveolus adalah gelembung udara mikroskopis berdinding tipis tempat pertukaran gas O₂ dan CO₂ secara difusi."
      },
      {
        organId: "trakea",
        clue: "Aku berupa pipa memanjang di tenggorokan yang tersusun atas cincin-cincin tulang rawan dan memiliki silia. Siapakah aku?",
        options: ["Trakea", "Bronkus", "Rongga Hidung", "Alveolus"],
        answer: "Trakea",
        explanation: "Trakea (batang tenggorokan) diperkuat cincin tulang rawan agar saluran napas tidak mengempis."
      },
      {
        organId: "laring",
        clue: "Di dalamku terdapat pita suara dan katup epiglotis yang mencegah makanan masuk ke saluran napas. Siapakah aku?",
        options: ["Bronkiolus", "Alveolus", "Laring", "Rongga Hidung"],
        answer: "Laring",
        explanation: "Laring (pangkal tenggorokan) memiliki epiglotis dan pita suara."
      },
      {
        organId: "bronkus",
        clue: "Aku adalah percabangan batang tenggorokan yang terbagi dua menuju paru-paru kanan dan paru-paru kiri. Siapakah aku?",
        options: ["Faring", "Bronkus", "Alveolus", "Laring"],
        answer: "Bronkus",
        explanation: "Bronkus merupakan cabang trakea yang mengarahkan udara masuk ke paru-paru kanan dan kiri."
      },
      {
        organId: "hidung",
        clue: "Aku adalah pintu pertama udara masuk yang dilengkapi rambut penyaring debu dan selaput lendir. Siapakah aku?",
        options: ["Rongga Hidung", "Trakea", "Bronkiolus", "Alveolus"],
        answer: "Rongga Hidung",
        explanation: "Rongga hidung menyaring, melembapkan, dan menghangatkan udara sebelum masuk ke faring."
      }
    ];

    /* =========================================================================
       DATA PERMAINAN 3: BENAR ATAU SALAH
       ========================================================================= */
    const TF_STATEMENTS = [
      {
        text: "Pertukaran gas oksigen (O₂) dan karbon dioksida (CO₂) terjadi di dalam trakea.",
        isTrue: false,
        explanation: "Salah. Pertukaran gas O₂ dan CO₂ berlangsung di dalam alveolus paru-paru, bukan di trakea."
      },
      {
        text: "Saat fase inspirasi (menghirup udara), otot diafragma berkontraksi sehingga posisinya menjadi mendatar.",
        isTrue: true,
        explanation: "Benar! Kontraksi otot diafragma membuatnya mendatar, volume rongga dada membesar, dan udara luar masuk ke paru-paru."
      },
      {
        text: "Epiglotis berfungsi menutup saluran pernapasan ketika kita sedang menelan makanan.",
        isTrue: true,
        explanation: "Benar! Katup epiglotis di laring menutup tenggorokan saat menelan agar makanan masuk ke kerongkongan dan tidak tersedak."
      },
      {
        text: "Urutan jalannya udara masuk yang benar adalah Hidung ➔ Laring ➔ Faring ➔ Trakea.",
        isTrue: false,
        explanation: "Salah. Udara dari hidung melewati faring terlebih dahulu baru menuju laring (Hidung ➔ Faring ➔ Laring ➔ Trakea)."
      },
      {
        text: "Rambut hidung dan selaput lendir berfungsi menyaring debu serta melembapkan udara yang masuk.",
        isTrue: true,
        explanation: "Benar! Rambut hidung menyaring partikel debu dan selaput lendir melembapkan udara pernapasan."
      },
      {
        text: "Pada saat ekspirasi, volume rongga dada membesar dan tekanan udara di dalam paru-paru mengecil.",
        isTrue: false,
        explanation: "Salah. Saat ekspirasi, volume rongga dada mengecil sehingga tekanan udara paru-paru membesar dan mendorong udara keluar."
      }
    ];

    /* =========================================================================
       DATA KUIS EVALUASI (10 SOAL PILIHAN GANDA)
       ========================================================================= */
    const QUIZ_QUESTIONS = [
      {
        q: "Tujuan utama manusia bernapas menghirup oksigen (O₂) adalah untuk...",
        options: [
          "Mendinginkan suhu darah di dalam pembuluh arteri",
          "Membakar sari makanan di dalam sel untuk menghasilkan energi",
          "Mengubah karbon dioksida menjadi glukosa di paru-paru",
          "Membersihkan saluran pencernaan dari sisa makanan"
        ],
        correct: 1,
        explanation: "Oksigen digunakan dalam proses respirasi sel untuk mengoksidasi zat makanan sehingga menghasilkan energi bagi tubuh."
      },
      {
        q: "Di dalam rongga hidung, udara pernapasan mengalami penyesuaian suhu dan kelembapan serta penyaringan kotoran oleh...",
        options: [
          "Katup epiglotis dan pita suara",
          "Cincin tulang rawan dan alveolus",
          "Rambut hidung, selaput lendir, dan pembuluh darah",
          "Otot diafragma dan tulang rusuk"
        ],
        correct: 2,
        explanation: "Rambut hidung menyaring debu, selaput lendir melembapkan udara, dan pembuluh kapiler menghangatkan udara."
      },
      {
        q: "Organ pernapasan yang menjadi persimpangan antara saluran pernapasan dan saluran pencernaan disebut...",
        options: [
          "Faring",
          "Trakea",
          "Bronkus",
          "Alveolus"
        ],
        correct: 0,
        explanation: "Faring (tekak) terletak di belakang rongga hidung dan mulut serta menjadi persimpangan saluran napas dan saluran cerna."
      },
      {
        q: "Mengapa kita tidak boleh berbicara atau tertawa terbahak-bahak saat sedang mengunyah dan menelan makanan?",
        options: [
          "Karena alveolus akan berhenti menyerap oksigen",
          "Karena katup epiglotis dapat terbuka sehingga makanan masuk ke laring/trakea",
          "Karena otot diafragma akan berkontraksi terus-menerus",
          "Karena bronkus kiri lebih pendek daripada bronkus kanan"
        ],
        correct: 1,
        explanation: "Saat berbicara, epiglotis terbuka untuk aliran udara; jika bersamaan dengan menelan, makanan bisa masuk ke saluran napas dan menyebabkan tersedak."
      },
      {
        q: "Urutan jalannya udara pernapasan dari luar tubuh sampai ke tempat pertukaran gas yang paling tepat adalah...",
        options: [
          "Hidung ➔ Laring ➔ Faring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus",
          "Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkiolus ➔ Bronkus ➔ Alveolus",
          "Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus",
          "Hidung ➔ Trakea ➔ Faring ➔ Laring ➔ Bronkus ➔ Bronkiolus ➔ Alveolus"
        ],
        correct: 2,
        explanation: "Urutan baku saluran pernapasan manusia adalah Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus."
      },
      {
        q: "Dinding batang tenggorokan (trakea) tersusun atas cincin-cincin tulang rawan yang berfungsi untuk...",
        options: [
          "Menghasilkan suara nyaring saat berbicara",
          "Menjaga agar saluran trakea tetap terbuka dan tidak mengempis",
          "Mengikat oksigen secara langsung dari udara luar",
          "Memisahkan rongga dada dengan rongga perut"
        ],
        correct: 1,
        explanation: "Cincin tulang rawan menjaga bentuk pipa trakea tetap kokoh dan terbuka sehingga aliran udara lancar."
      },
      {
        q: "Pertukaran gas oksigen (O₂) masuk ke kapiler darah dan karbon dioksida (CO₂) keluar terjadi secara difusi pada bagian...",
        options: [
          "Bronkus",
          "Laring",
          "Alveolus",
          "Faring"
        ],
        correct: 2,
        explanation: "Alveolus memiliki dinding sangat tipis dan dikelilingi banyak pembuluh kapiler darah sehingga ideal untuk difusi gas O₂ dan CO₂."
      },
      {
        q: "Perhatikan pernyataan berikut:\n(1) Otot diafragma berkontraksi dan mendatar\n(2) Volume rongga dada mengecil\n(3) Tekanan udara dalam paru-paru lebih kecil dari udara luar\n(4) Udara masuk ke dalam paru-paru\nPernyataan yang benar mengenai fase inspirasi pernapasan perut adalah...",
        options: [
          "(1), (2), dan (3)",
          "(1), (3), dan (4)",
          "(2), (3), dan (4)",
          "(1), (2), dan (4)"
        ],
        correct: 1,
        explanation: "Saat inspirasi pernapasan perut, diafragma berkontraksi (mendatar), volume rongga dada membesar, tekanan paru-paru mengecil, dan udara luar masuk."
      },
      {
        q: "Ketika seseorang mengembuskan napas (ekspirasi), kondisi otot antartulang rusuk dan rongga dada yang terjadi adalah...",
        options: [
          "Otot antartulang rusuk relaksasi, tulang rusuk turun, volume rongga dada mengecil",
          "Otot antartulang rusuk kontraksi, tulang rusuk terangkat, volume rongga dada membesar",
          "Otot antartulang rusuk relaksasi, tulang rusuk terangkat, udara masuk ke paru-paru",
          "Otot antartulang rusuk kontraksi, diafragma mendatar, tekanan udara mengecil"
        ],
        correct: 0,
        explanation: "Saat ekspirasi, otot antartulang rusuk berelaksasi sehingga tulang rusuk turun, rongga dada menyempit, dan udara terdorong keluar."
      },
      {
        q: "Kebiasaan merokok dan menghirup asap kendaraan bermotor dalam jangka panjang dapat membahayakan sistem pernapasan karena...",
        options: [
          "Mempercepat pertumbuhan tulang rawan pada trakea",
          "Menambah jumlah gelembung alveolus secara berlebihan",
          "Merusak silia saluran napas serta menurunkan elastisitas alveolus",
          "Membuat katup epiglotis menutup secara permanen"
        ],
        correct: 2,
        explanation: "Zat berbahaya pada asap rokok dan polusi merusak rambut getar (silia) pembersih saluran napas serta merusak dinding alveolus."
      }
    ];

    /* =========================================================================
       STATE APLIKASI & PENYIMPANAN LOKAL (localStorage)
       ========================================================================= */
    let appState = {
      studentName: "",
      studentClass: "",
      visitedSections: ["pembuka"],
      selectedOrgan: "hidung",
      game1Completed: false,
      game2Score: 0,
      game3Score: 0,
      quizAnswers: [], // array indeks jawaban siswa (length 10)
      quizCompleted: false,
      quizScore: 0,
      quizTimestamp: "",
      reflection: {
        q1: "",
        q2: "",
        q3: ""
      }
    };

    let teacherConfig = {
      APPS_SCRIPT_URL: GOOGLE_CONFIG.APPS_SCRIPT_URL,
      LKPD_DOCS_URL: GOOGLE_CONFIG.LKPD_DOCS_URL,
      MATERI_DOCS_URL: GOOGLE_CONFIG.MATERI_DOCS_URL
    };

    // Variabel runtime permainan & kuis
    let currentOrderItems = [];
    let guessIdx = 0;
    let guessScore = 0;
    let guessAnswered = false;

    let tfIdx = 0;
    let tfScore = 0;
    let tfAnswered = false;

    let currentQuizIdx = 0;
    let currentQuizAnswered = false;
    let airflowSimActive = false;

    /* =========================================================================
       INISIALISASI SAAT HALAMAN DIMUAT
       ========================================================================= */
    window.addEventListener("DOMContentLoaded", () => {
      loadStateFromStorage();
      loadTeacherConfig();
      syncUIWithState();
      renderOrganChips();
      selectOrgan(appState.selectedOrgan || "hidung");
      initOrderGame();
      initGuessGame();
      initTfGame();
      initQuiz();
      updateProgressUI();
    });

    function loadStateFromStorage() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          appState = { ...appState, ...parsed };
        }
      } catch (e) {
        console.warn("Gagal memuat localStorage:", e);
      }
    }

    function saveStateToStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        updateProgressUI();
      } catch (e) {
        console.warn("Gagal menyimpan ke localStorage:", e);
      }
    }

    function loadTeacherConfig() {
      try {
        const savedCfg = localStorage.getItem(TEACHER_CFG_KEY);
        if (savedCfg) {
          const parsed = JSON.parse(savedCfg);
          teacherConfig = {
            APPS_SCRIPT_URL: parsed.APPS_SCRIPT_URL || GOOGLE_CONFIG.APPS_SCRIPT_URL,
            LKPD_DOCS_URL: parsed.LKPD_DOCS_URL || GOOGLE_CONFIG.LKPD_DOCS_URL,
            MATERI_DOCS_URL: parsed.MATERI_DOCS_URL || GOOGLE_CONFIG.MATERI_DOCS_URL
          };
        }
      } catch (e) {
        console.warn("Gagal memuat konfigurasi guru:", e);
      }
    }

    function syncUIWithState() {
      document.getElementById("inputNamaSiswa").value = appState.studentName || "";
      document.getElementById("inputKelasSiswa").value = appState.studentClass || "";
      updateHeaderBadge();

      document.getElementById("refQ1").value = appState.reflection.q1 || "";
      document.getElementById("refQ2").value = appState.reflection.q2 || "";
      document.getElementById("refQ3").value = appState.reflection.q3 || "";

      if (appState.game1Completed) {
        document.getElementById("gstatus-0").textContent = "✅ Selesai!";
      }
    }

    function updateHeaderBadge() {
      const badgeText = document.getElementById("headerStudentName");
      if (appState.studentName && appState.studentClass) {
        badgeText.textContent = `${appState.studentName} (${appState.studentClass})`;
      } else {
        badgeText.textContent = "Peserta Didik (Belum Diisi)";
      }
    }

    /* =========================================================================
       NAVIGASI & PROGRES BELAJAR
       ========================================================================= */
    function navigateTo(sectionId) {
      // Sembunyikan semua section
      document.querySelectorAll(".page-section").forEach((sec) => {
        sec.classList.remove("active");
      });
      // Tampilkan section tujuan
      const targetSec = document.getElementById(`section-${sectionId}`);
      if (targetSec) {
        targetSec.classList.add("active");
      }

      // Perbarui status aktif tombol navigasi
      document.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.classList.toggle("active", btn.dataset.target === sectionId);
      });

      // Catat kunjungan section
      if (!appState.visitedSections.includes(sectionId)) {
        appState.visitedSections.push(sectionId);
        saveStateToStorage();
      }

      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function updateProgressUI() {
      const allSections = ["pembuka", "petunjuk", "materi", "anatomi", "permainan", "kuis", "refleksi", "penutup"];
      let completedCount = 0;

      allSections.forEach((sec) => {
        const isDone = appState.visitedSections.includes(sec);
        const btn = document.querySelector(`.nav-btn[data-target="${sec}"]`);
        if (btn) {
          btn.classList.toggle("completed", isDone);
        }
        if (isDone) completedCount++;
      });

      const pct = Math.round((completedCount / allSections.length) * 100);
      document.getElementById("globalProgressBar").style.width = `${pct}%`;
      document.getElementById("progressPercentText").textContent = `${pct}% Selesai`;
    }

    /* =========================================================================
       HALAMAN A: MULAI BELAJAR
       ========================================================================= */
    function startLearning() {
      const nama = document.getElementById("inputNamaSiswa").value.trim();
      const kelas = document.getElementById("inputKelasSiswa").value.trim();

      if (!nama || !kelas) {
        showToast("Silakan isi Nama Lengkap dan Kelas kamu terlebih dahulu ya!", "warn");
        if (!nama) document.getElementById("inputNamaSiswa").focus();
        else document.getElementById("inputKelasSiswa").focus();
        return;
      }

      appState.studentName = nama;
      appState.studentClass = kelas;
      saveStateToStorage();
      updateHeaderBadge();
      showToast(`Selamat belajar, ${nama} (${kelas})! 🎉`);
      navigateTo("petunjuk");
    }

    /* =========================================================================
       HALAMAN C: TAB MATERI BERTAHAP
       ========================================================================= */
    function switchMateriTab(index) {
      document.querySelectorAll(".materi-tab-btn").forEach((btn, idx) => {
        btn.classList.toggle("active", idx === index);
      });
      document.querySelectorAll(".materi-panel").forEach((panel, idx) => {
        panel.classList.toggle("active", idx === index);
      });
    }

    /* =========================================================================
       HALAMAN D: ANIMASI INTERAKTIF ANATOMI
       ========================================================================= */
    function renderOrganChips() {
      const container = document.getElementById("organChipList");
      container.innerHTML = ORGANS_DATA.map(
        (org) => `
        <button type="button" class="organ-chip" id="chip-${org.id}" onclick="selectOrgan('${org.id}')">
          ${org.order}. ${org.name.split(" ")[0]}
        </button>`
      ).join("");
    }

    function selectOrgan(organId) {
      const organ = ORGANS_DATA.find((o) => o.id === organId);
      if (!organ) return;

      appState.selectedOrgan = organId;
      saveStateToStorage();

      // Sorot chip aktif
      document.querySelectorAll(".organ-chip").forEach((chip) => {
        chip.classList.toggle("active", chip.id === `chip-${organId}`);
      });

      // Sorot organ di SVG
      document.querySelectorAll(".organ-hotspot").forEach((el) => {
        el.classList.toggle("selected", el.id === `organ-${organId}`);
      });

      // Render kartu detail organ
      const detailCard = document.getElementById("organDetailCard");
      detailCard.innerHTML = `
        <div class="organ-detail-header">
          <div class="organ-detail-svg-box">${organ.svg}</div>
          <div>
            <h3>${organ.name}</h3>
            <span class="organ-order-tag">Urutan Jalur Udara ke-${organ.order}</span>
          </div>
        </div>
        <div class="detail-block">
          <strong>Fungsi Utama</strong>
          <p>${organ.mainFunction}</p>
        </div>
        <div class="detail-block" style="margin-bottom: 0;">
          <strong>Penjelasan Konsep IPA</strong>
          <p>${organ.description}</p>
        </div>
      `;
    }

    function toggleAirflowSim() {
      const stage = document.getElementById("anatomyStage");
      const btn = document.getElementById("btnSimAirflow");
      const banner = document.getElementById("simStatusBanner");

      airflowSimActive = !airflowSimActive;
      stage.classList.toggle("animating-airflow", airflowSimActive);
      btn.classList.toggle("active", airflowSimActive);

      if (airflowSimActive) {
        banner.textContent = "🌬️ Aliran udara O₂ bergerak: Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus";
      } else {
        banner.textContent = "Simulasi aliran udara dihentikan. Klik organ untuk eksplorasi!";
      }
    }

    function setBreathingState(mode) {
      const stage = document.getElementById("anatomyStage");
      const btnIns = document.getElementById("btnSimInspirasi");
      const btnEks = document.getElementById("btnSimEkspirasi");
      const banner = document.getElementById("simStatusBanner");

      stage.classList.remove("state-inspirasi", "state-ekspirasi");
      btnIns.classList.remove("active");
      btnEks.classList.remove("active");

      if (mode === "inspirasi") {
        stage.classList.add("state-inspirasi");
        btnIns.classList.add("active");
        banner.textContent = "⬆️ INSPIRASI: Diafragma berkontraksi (mendatar), rongga dada mengembang, udara O₂ masuk!";
      } else if (mode === "ekspirasi") {
        stage.classList.add("state-ekspirasi");
        btnEks.classList.add("active");
        banner.textContent = "⬇️ EKSPIRASI: Diafragma berelaksasi (melengkung ke atas), rongga dada mengecil, CO₂ keluar!";
      }
    }

    /* =========================================================================
       HALAMAN E: 3 PERMAINAN EDUKATIF INTERAKTIF
       ========================================================================= */
    function switchGameTab(idx) {
      document.querySelectorAll(".game-tab-card").forEach((t, i) => {
        t.classList.toggle("active", i === idx);
      });
      document.querySelectorAll(".game-panel").forEach((p, i) => {
        p.classList.toggle("active", i === idx);
      });
    }

    // --- PERMAINAN 1: SUSUN URUTAN ORGAN ---
    function initOrderGame() {
      const baseList = ORGANS_DATA.map((o) => ({ id: o.id, name: o.name, order: o.order }));
      // Acak hingga tidak langsung urut
      do {
        currentOrderItems = [...baseList].sort(() => Math.random() - 0.5);
      } while (currentOrderItems.every((item, idx) => item.order === idx + 1));

      document.getElementById("orderGameFeedback").className = "feedback-banner";
      renderOrderList();
    }

    function renderOrderList(validationResults = null) {
      const ul = document.getElementById("sortableOrganList");
      ul.innerHTML = currentOrderItems
        .map((item, idx) => {
          let statusClass = "";
          if (validationResults) {
            statusClass = validationResults[idx] ? "correct-pos" : "wrong-pos";
          }
          return `
            <li class="sortable-item ${statusClass}" draggable="true" data-index="${idx}">
              <div class="item-left">
                <span class="pos-num">${idx + 1}</span>
                <strong>${item.name}</strong>
              </div>
              <div class="move-btns">
                <button type="button" class="move-btn" onclick="moveOrderItem(${idx}, -1)" title="Geser ke Atas" ${idx === 0 ? "disabled" : ""}>▲</button>
                <button type="button" class="move-btn" onclick="moveOrderItem(${idx}, 1)" title="Geser ke Bawah" ${idx === currentOrderItems.length - 1 ? "disabled" : ""}>▼</button>
              </div>
            </li>
          `;
        })
        .join("");

      attachDragHandlers();
    }

    function moveOrderItem(index, delta) {
      const targetIdx = index + delta;
      if (targetIdx < 0 || targetIdx >= currentOrderItems.length) return;
      const temp = currentOrderItems[index];
      currentOrderItems[index] = currentOrderItems[targetIdx];
      currentOrderItems[targetIdx] = temp;
      renderOrderList();
    }

    function attachDragHandlers() {
      const items = document.querySelectorAll("#sortableOrganList .sortable-item");
      let dragSrcIndex = null;

      items.forEach((item) => {
        item.addEventListener("dragstart", function () {
          dragSrcIndex = Number(this.dataset.index);
          this.classList.add("dragging");
        });

        item.addEventListener("dragend", function () {
          this.classList.remove("dragging");
        });

        item.addEventListener("dragover", function (e) {
          e.preventDefault();
        });

        item.addEventListener("drop", function (e) {
          e.preventDefault();
          const targetIndex = Number(this.dataset.index);
          if (dragSrcIndex !== null && dragSrcIndex !== targetIndex) {
            const moved = currentOrderItems.splice(dragSrcIndex, 1)[0];
            currentOrderItems.splice(targetIndex, 0, moved);
            renderOrderList();
          }
        });
      });
    }

    function checkOrderGame() {
      const results = currentOrderItems.map((item, idx) => item.order === idx + 1);
      const correctCount = results.filter(Boolean).length;
      renderOrderList(results);

      const fb = document.getElementById("orderGameFeedback");
      if (correctCount === currentOrderItems.length) {
        fb.className = "feedback-banner success show";
        fb.innerHTML = `<strong>🎉 Hebat Sekali! Semua Urutan Benar (7/7)!</strong><br/>Udara masuk melalui <em>Hidung ➔ Faring ➔ Laring ➔ Trakea ➔ Bronkus ➔ Bronkiolus ➔ Alveolus</em>.`;
        appState.game1Completed = true;
        document.getElementById("gstatus-0").textContent = "✅ Selesai!";
        saveStateToStorage();
      } else {
        fb.className = "feedback-banner error show";
        fb.innerHTML = `<strong>💡 Masih ada ${7 - correctCount} posisi organ yang belum tepat.</strong><br/>Kartu berwarna hijau sudah benar posisinya, sedangkan yang merah silakan tukar urutannya lalu periksa lagi!`;
      }
    }

    // --- PERMAINAN 2: TEBAK NAMA ORGAN ---
    function initGuessGame() {
      guessIdx = 0;
      guessScore = 0;
      renderGuessQuestion();
    }

    function renderGuessQuestion() {
      guessAnswered = false;
      const q = GUESS_QUESTIONS[guessIdx];
      const organObj = ORGANS_DATA.find((o) => o.id === q.organId);

      document.getElementById("guessProgressText").textContent = `Soal ${guessIdx + 1} dari ${GUESS_QUESTIONS.length}`;
      document.getElementById("guessScoreText").textContent = `Skor: ${guessScore}`;
      document.getElementById("guessSvgContainer").innerHTML = organObj ? organObj.svg : "🫁";
      document.getElementById("guessClueText").textContent = q.clue;

      const optWrap = document.getElementById("guessOptionsContainer");
      optWrap.innerHTML = q.options
        .map(
          (opt) => `
          <button type="button" class="guess-opt-btn" onclick="answerGuess(this, '${opt}')">${opt}</button>
        `
        )
        .join("");

      document.getElementById("guessFeedback").className = "feedback-banner";
      document.getElementById("btnNextGuess").style.display = "none";
      document.getElementById("btnRestartGuess").style.display = "none";
    }

    function answerGuess(btnEl, chosen) {
      if (guessAnswered) return;
      guessAnswered = true;

      const q = GUESS_QUESTIONS[guessIdx];
      const isCorrect = chosen === q.answer;
      const allBtns = document.querySelectorAll(".guess-opt-btn");

      allBtns.forEach((b) => {
        b.disabled = true;
        if (b.textContent === q.answer) b.classList.add("correct");
      });

      const fb = document.getElementById("guessFeedback");
      if (isCorrect) {
        btnEl.classList.add("correct");
        guessScore++;
        fb.className = "feedback-banner success show";
        fb.innerHTML = `<strong>✅ Tepat Sekali!</strong> ${q.explanation}`;
      } else {
        btnEl.classList.add("wrong");
        fb.className = "feedback-banner error show";
        fb.innerHTML = `<strong>❌ Kurang Tepat.</strong> Jawaban yang benar adalah <strong>${q.answer}</strong>. ${q.explanation}`;
      }

      document.getElementById("guessScoreText").textContent = `Skor: ${guessScore}`;
      appState.game2Score = Math.max(appState.game2Score, guessScore);
      document.getElementById("gstatus-1").textContent = `Skor: ${appState.game2Score}/${GUESS_QUESTIONS.length}`;
      saveStateToStorage();

      if (guessIdx < GUESS_QUESTIONS.length - 1) {
        document.getElementById("btnNextGuess").style.display = "inline-flex";
      } else {
        document.getElementById("btnRestartGuess").style.display = "inline-flex";
      }
    }

    function nextGuessQuestion() {
      if (guessIdx < GUESS_QUESTIONS.length - 1) {
        guessIdx++;
        renderGuessQuestion();
      }
    }

    // --- PERMAINAN 3: BENAR ATAU SALAH ---
    function initTfGame() {
      tfIdx = 0;
      tfScore = 0;
      renderTfQuestion();
    }

    function renderTfQuestion() {
      tfAnswered = false;
      const item = TF_STATEMENTS[tfIdx];

      document.getElementById("tfProgressText").textContent = `Pernyataan ${tfIdx + 1} dari ${TF_STATEMENTS.length}`;
      document.getElementById("tfScoreText").textContent = `Skor: ${tfScore}`;
      document.getElementById("tfStatementText").textContent = `"${item.text}"`;

      document.getElementById("btnTfTrue").disabled = false;
      document.getElementById("btnTfFalse").disabled = false;
      document.getElementById("tfFeedback").className = "feedback-banner";
      document.getElementById("btnNextTf").style.display = "none";
      document.getElementById("btnRestartTf").style.display = "none";
    }

    function answerTrueFalse(userChoice) {
      if (tfAnswered) return;
      tfAnswered = true;

      const item = TF_STATEMENTS[tfIdx];
      const isCorrect = userChoice === item.isTrue;

      document.getElementById("btnTfTrue").disabled = true;
      document.getElementById("btnTfFalse").disabled = true;

      const fb = document.getElementById("tfFeedback");
      if (isCorrect) {
        tfScore++;
        fb.className = "feedback-banner success show";
        fb.innerHTML = `<strong>🎉 Jawabanmu Benar!</strong> ${item.explanation}`;
      } else {
        fb.className = "feedback-banner error show";
        fb.innerHTML = `<strong>💡 Belum Tepat!</strong> ${item.explanation}`;
      }

      document.getElementById("tfScoreText").textContent = `Skor: ${tfScore}`;
      appState.game3Score = Math.max(appState.game3Score, tfScore);
      document.getElementById("gstatus-2").textContent = `Skor: ${appState.game3Score}/${TF_STATEMENTS.length}`;
      saveStateToStorage();

      if (tfIdx < TF_STATEMENTS.length - 1) {
        document.getElementById("btnNextTf").style.display = "inline-flex";
      } else {
        document.getElementById("btnRestartTf").style.display = "inline-flex";
      }
    }

    function nextTfQuestion() {
      if (tfIdx < TF_STATEMENTS.length - 1) {
        tfIdx++;
        renderTfQuestion();
      }
    }

    /* =========================================================================
       HALAMAN F: KUIS EVALUASI OTOMATIS (10 SOAL PILIHAN GANDA)
       ========================================================================= */
    function initQuiz() {
      if (appState.quizCompleted && appState.quizAnswers.length === QUIZ_QUESTIONS.length) {
        showQuizResults();
      } else {
        currentQuizIdx = 0;
        appState.quizAnswers = [];
        appState.quizCompleted = false;
        document.getElementById("quizActiveArea").style.display = "block";
        document.getElementById("quizResultArea").style.display = "none";
        renderQuizQuestion();
      }
    }

    function renderQuizDots() {
      const dotsWrap = document.getElementById("quizProgressDots");
      dotsWrap.innerHTML = QUIZ_QUESTIONS.map((_, idx) => {
        let cls = "q-dot";
        if (idx === currentQuizIdx) cls += " current";
        else if (appState.quizAnswers[idx] !== undefined) {
          const isRight = appState.quizAnswers[idx] === QUIZ_QUESTIONS[idx].correct;
          cls += isRight ? " done-correct" : " done-wrong";
        }
        return `<span class="${cls}">${idx + 1}</span>`;
      }).join("");
    }

    function renderQuizQuestion() {
      currentQuizAnswered = false;
      renderQuizDots();

      const qObj = QUIZ_QUESTIONS[currentQuizIdx];
      document.getElementById("quizQuestionCounter").textContent = `Soal ${currentQuizIdx + 1} dari ${QUIZ_QUESTIONS.length}`;
      document.getElementById("quizQuestionText").innerText = `${currentQuizIdx + 1}. ${qObj.q}`;

      const letters = ["A", "B", "C", "D"];
      const optList = document.getElementById("quizOptionsList");
      optList.innerHTML = qObj.options
        .map(
          (optText, idx) => `
          <button type="button" class="quiz-opt" onclick="selectQuizOption(${idx})">
            <span class="opt-letter">${letters[idx]}</span>
            <span>${optText}</span>
          </button>
        `
        )
        .join("");

      document.getElementById("quizImmediateFeedback").className = "feedback-banner";
      const nextBtn = document.getElementById("btnQuizNext");
      nextBtn.style.display = "none";
      nextBtn.textContent = currentQuizIdx === QUIZ_QUESTIONS.length - 1 ? "🏁 Lihat Hasil Akhir" : "Lanjut Soal Berikutnya ➡️";
    }

    function selectQuizOption(selectedIdx) {
      if (currentQuizAnswered) return;
      currentQuizAnswered = true;

      const qObj = QUIZ_QUESTIONS[currentQuizIdx];
      const isCorrect = selectedIdx === qObj.correct;
      appState.quizAnswers[currentQuizIdx] = selectedIdx;

      const optBtns = document.querySelectorAll("#quizOptionsList .quiz-opt");
      optBtns.forEach((btn, idx) => {
        btn.disabled = true;
        if (idx === qObj.correct) {
          btn.classList.add("selected-correct");
        } else if (idx === selectedIdx && !isCorrect) {
          btn.classList.add("selected-wrong");
        }
      });

      const fb = document.getElementById("quizImmediateFeedback");
      if (isCorrect) {
        fb.className = "feedback-banner success show";
        fb.innerHTML = `<strong>✅ Jawaban Benar! (+10 Poin)</strong><br/>${qObj.explanation}`;
      } else {
        const letters = ["A", "B", "C", "D"];
        fb.className = "feedback-banner error show";
        fb.innerHTML = `<strong>❌ Jawaban Kurang Tepat.</strong> Kunci jawaban: <strong>${letters[qObj.correct]}</strong>.<br/>${qObj.explanation}`;
      }

      renderQuizDots();
      document.getElementById("btnQuizNext").style.display = "inline-flex";
    }

    function nextQuizQuestion() {
      if (currentQuizIdx < QUIZ_QUESTIONS.length - 1) {
        currentQuizIdx++;
        renderQuizQuestion();
      } else {
        finalizeQuiz();
      }
    }

    function finalizeQuiz() {
      let correctTotal = 0;
      QUIZ_QUESTIONS.forEach((q, idx) => {
        if (appState.quizAnswers[idx] === q.correct) correctTotal++;
      });

      const finalScore = correctTotal * 10;
      const now = new Date();
      const formattedTime = now.toLocaleString("id-ID", {
        day: "2-digit",
        month: "short",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit"
      });

      appState.quizCompleted = true;
      appState.quizScore = finalScore;
      appState.quizTimestamp = formattedTime;
      saveStateToStorage();

      showQuizResults();
    }

    function showQuizResults() {
      document.getElementById("quizActiveArea").style.display = "none";
      document.getElementById("quizResultArea").style.display = "block";

      const score = appState.quizScore;
      document.getElementById("finalScoreValue").textContent = score;

      let predicate = "";
      let motivation = "";
      if (score >= 90) {
        predicate = "🌟 Sangat Baik (Master Sistem Pernapasan!)";
        motivation = "Luar biasa! Pemahamanmu tentang organ, urutan jalur udara, dan mekanisme pernapasan manusia sangat matang. Pertahankan semangat belajarmu!";
      } else if (score >= 75) {
        predicate = "👏 Baik (Lulus KKM dengan Memuaskan!)";
        motivation = "Bagus sekali! Kamu sudah memahami sebagian besar konsep sistem pernapasan. Tinjau kembali pembahasan soal yang keliru agar makin sempurna.";
      } else if (score >= 60) {
        predicate = "💪 Cukup (Terus Berlatih!)";
        motivation = "Usaha yang baik! Coba eksplorasi kembali menu Materi dan Animasi Anatomi, lalu ulangi kuis untuk meraih nilai di atas 80.";
      } else {
        predicate = "📚 Perlu Bimbingan & Latihan Ulang";
        motivation = "Jangan menyerah! Pelajari kembali urutan organ dari Hidung hingga Alveolus pada menu Materi, lalu coba kerjakan kuis kembali.";
      }

      document.getElementById("finalPredicateTitle").textContent = predicate;
      document.getElementById("finalMotivationText").textContent = motivation;
      document.getElementById("resStudentName").textContent = `Nama: ${appState.studentName || "Peserta Didik"}`;
      document.getElementById("resStudentClass").textContent = `Kelas: ${appState.studentClass || "-"}`;
      document.getElementById("resTimestamp").textContent = `Waktu: ${appState.quizTimestamp || "-"}`;

      // Render rincian pembahasan
      const letters = ["A", "B", "C", "D"];
      const reviewWrap = document.getElementById("quizReviewList");
      reviewWrap.innerHTML = QUIZ_QUESTIONS.map((q, idx) => {
        const userAnsIdx = appState.quizAnswers[idx];
        const isRight = userAnsIdx === q.correct;
        const userAnsText = userAnsIdx !== undefined ? `${letters[userAnsIdx]}. ${q.options[userAnsIdx]}` : "Tidak dijawab";
        const correctText = `${letters[q.correct]}. ${q.options[q.correct]}`;
        return `
          <div class="review-item ${isRight ? "" : "wrong"}">
            <strong>Soal ${idx + 1}:</strong> ${q.q.replace(/\n/g, " ")}<br/>
            <span style="color: ${isRight ? "#065f46" : "#991b1b"}; font-weight: 700;">
              ${isRight ? "✅" : "❌"} Jawabanmu: ${userAnsText}
            </span>
            ${!isRight ? `<br/><span style="color: #065f46; font-weight: 700;">✔️ Jawaban Benar: ${correctText}</span>` : ""}
            <br/><span style="color: var(--text-muted);">Pembahasan: ${q.explanation}</span>
          </div>
        `;
      }).join("");
    }

    function restartQuiz() {
      appState.quizCompleted = false;
      appState.quizAnswers = [];
      appState.quizScore = 0;
      saveStateToStorage();
      initQuiz();
      showToast("Kuis dimulai ulang. Semoga mendapat nilai 100! 💪");
    }

    /* =========================================================================
       HALAMAN G: REFLEKSI PEMBELAJARAN
       ========================================================================= */
    function saveReflection() {
      appState.reflection = {
        q1: document.getElementById("refQ1").value.trim(),
        q2: document.getElementById("refQ2").value.trim(),
        q3: document.getElementById("refQ3").value.trim()
      };
      saveStateToStorage();
      showToast("Refleksi belajarmu berhasil disimpan! 💾");
    }

    /* =========================================================================
       INTEGRASI GOOGLE DOCS & GOOGLE SHEETS (GOOGLE APPS SCRIPT)
       ========================================================================= */
    function openGoogleDoc(type) {
      const url = type === "lkpd" ? teacherConfig.LKPD_DOCS_URL : teacherConfig.MATERI_DOCS_URL;
      const label = type === "lkpd" ? "LKPD Peserta Didik" : "Materi Tambahan";

      if (!url || url.trim() === "") {
        showToast(
          `Tautan Google Docs (${label}) belum diisi oleh guru. Guru dapat mengisinya melalui tombol ⚙️ Pengaturan Guru di pojok kanan atas.`,
          "warn"
        );
        return;
      }

      window.open(url, "_blank", "noopener,noreferrer");
    }

    async function sendResultToGoogleSheets(includeReflectionToast = false) {
      const scriptUrl = (teacherConfig.APPS_SCRIPT_URL || "").trim();
      const statusEl = document.getElementById("sheetsStatusText");

      if (!scriptUrl) {
        const msg = "ℹ️ URL Google Apps Script belum dikonfigurasi guru. Hasil belajar tetap tersimpan aman di perangkat ini dan dapat dicetak ke PDF.";
        if (statusEl) statusEl.textContent = msg;
        showToast("URL Google Apps Script belum diatur guru. Gunakan tombol Cetak / Simpan PDF jika diperlukan.", "warn");
        return;
      }

      const payload = {
        nama: appState.studentName || "Anonim",
        kelas: appState.studentClass || "-",
        nilaiKuis: appState.quizScore,
        skorTebakOrgan: appState.game2Score,
        skorBenarSalah: appState.game3Score,
        waktuPengerjaan: appState.quizTimestamp || new Date().toLocaleString("id-ID"),
        refleksi1: appState.reflection.q1 || "-",
        refleksi2: appState.reflection.q2 || "-",
        refleksi3: appState.reflection.q3 || "-"
      };

      try {
        if (statusEl) statusEl.textContent = "⏳ Sedang mengirim data ke Google Spreadsheet guru...";
        // Menggunakan mode no-cors agar kompatibel dengan Google Apps Script Web App standar
        await fetch(scriptUrl, {
          method: "POST",
          mode: "no-cors",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify(payload)
        });

        const okMsg = "✅ Data hasil belajar berhasil dikirim ke Google Spreadsheet guru!";
        if (statusEl) statusEl.textContent = okMsg;
        showToast(includeReflectionToast ? "Refleksi & nilai berhasil dikirim ke Google Sheets! ☁️" : okMsg);
      } catch (err) {
        const errMsg = "⚠️ Gagal terhubung ke server Google Sheets. Periksa koneksi internet atau URL Apps Script.";
        if (statusEl) statusEl.textContent = errMsg;
        showToast(errMsg, "warn");
      }
    }

    /* =========================================================================
       MODAL PENGATURAN GURU & RESET PEMBELAJARAN
       ========================================================================= */
    function openTeacherModal() {
      document.getElementById("cfgAppsScriptUrl").value = teacherConfig.APPS_SCRIPT_URL || "";
      document.getElementById("cfgLkpdUrl").value = teacherConfig.LKPD_DOCS_URL || "";
      document.getElementById("cfgMateriUrl").value = teacherConfig.MATERI_DOCS_URL || "";
      document.getElementById("teacherModal").classList.add("open");
    }

    function closeTeacherModal() {
      document.getElementById("teacherModal").classList.remove("open");
    }

    function saveTeacherConfig() {
      teacherConfig = {
        APPS_SCRIPT_URL: document.getElementById("cfgAppsScriptUrl").value.trim(),
        LKPD_DOCS_URL: document.getElementById("cfgLkpdUrl").value.trim(),
        MATERI_DOCS_URL: document.getElementById("cfgMateriUrl").value.trim()
      };
      try {
        localStorage.setItem(TEACHER_CFG_KEY, JSON.stringify(teacherConfig));
      } catch (e) {
        console.warn(e);
      }
      closeTeacherModal();
      showToast("Pengaturan integrasi Google berhasil disimpan! ⚙️");
    }

    function confirmResetApp() {
      document.getElementById("resetModal").classList.add("open");
    }

    function closeResetModal() {
      document.getElementById("resetModal").classList.remove("open");
    }

    function executeResetApp() {
      localStorage.removeItem(STORAGE_KEY);
      appState = {
        studentName: "",
        studentClass: "",
        visitedSections: ["pembuka"],
        selectedOrgan: "hidung",
        game1Completed: false,
        game2Score: 0,
        game3Score: 0,
        quizAnswers: [],
        quizCompleted: false,
        quizScore: 0,
        quizTimestamp: "",
        reflection: { q1: "", q2: "", q3: "" }
      };

      syncUIWithState();
      document.getElementById("gstatus-0").textContent = "Belum Selesai";
      document.getElementById("gstatus-1").textContent = "Skor: 0/5";
      document.getElementById("gstatus-2").textContent = "Skor: 0/6";
      selectOrgan("hidung");
      initOrderGame();
      initGuessGame();
      initTfGame();
      initQuiz();
      updateProgressUI();
      closeResetModal();
      navigateTo("pembuka");
      showToast("Pembelajaran telah diulang dari awal! 🔄");
    }

    /* =========================================================================
       HELPER TOAST NOTIFIKASI
       ========================================================================= */
    function showToast(message, type = "info") {
      const container = document.getElementById("toastContainer");
      const toast = document.createElement("div");
      toast.className = `toast ${type === "warn" ? "warn" : ""}`;
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = "0";
        toast.style.transform = "translateY(10px)";
        toast.style.transition = "all 0.25s ease";
        setTimeout(() => toast.remove(), 260);
      }, 3600);
    }
  </script>
</body>
</html>
