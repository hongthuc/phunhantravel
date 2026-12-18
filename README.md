<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Phú Nhân Travel - Thuê Xe Tự Lái &amp; Có Tài Xế Tại Hội An, Đà Nẵng</title>
  <meta name="description" content="Phú Nhân Travel (phunhantravel.com) chuyên cho thuê xe tự lái 4, 5, 7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ, Limousine và đưa đón sân bay Đà Nẵng - Hội An - Bà Nà - Huế uy tín giá tốt. Hotline: 0971.778.044.">
  <meta name="keywords" content="thuê xe tự lái hội an, thuê xe tự lái đà nẵng, thuê xe có tài xế đà nẵng, thuê xe vinfast đà nẵng, đưa đón sân bay đà nẵng, phú nhân travel, phunhantravel.com">

  <!-- Open Graph / Thumbnail chia sẻ link trang web (sử dụng Logo) -->
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="Phú Nhân Travel">
  <meta property="og:title" content="Phú Nhân Travel - Thuê Xe Tự Lái &amp; Có Tài Hội An, Đà Nẵng">
  <meta property="og:description" content="Thuê xe đời mới 4-5-7 chỗ, xe điện VinFast, xe có tài 4-29 chỗ, Limousine &amp; tour tuyến điểm Hội An - Đà Nẵng. Hotline/Zalo: 0971.778.044.">
  <meta property="og:url" content="https://phunhantravel.com/">
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w1000">
  <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w1000">
  <meta property="og:image:alt" content="Logo Phú Nhân Travel - phunhantravel.com">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Phú Nhân Travel - Thuê Xe Tự Lái &amp; Có Tài Hội An, Đà Nẵng">
  <meta name="twitter:description" content="Thuê xe đời mới tại Hội An, Đà Nẵng giá tốt trọn gói. Hotline: 0971.778.044.">
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w1000">
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w200">
  <link rel="apple-touch-icon" href="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w200">

  <!-- Tailwind CSS CDN & Fonts -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

  <script>
    // Cấu hình Tailwind phù hợp bộ màu thương hiệu Phú Nhân Travel
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              dark: '#062c52',
              primary: '#0b4f8c',
              light: '#166ab5',
              accent: '#f39c12',
              accentDark: '#d98200',
              sale: '#c82333',
              soft: '#f2f6fb',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ============================================================
       BIẾN MÀU THƯƠNG HIỆU (Dễ thay đổi theo đúng mã màu Logo trong Flatsome)
       ============================================================ */
    :root {
      --brand-primary: #0b4f8c;      /* Xanh navy du lịch chủ đạo */
      --brand-primary-dark: #062c52; /* Xanh đậm */
      --brand-accent: #f39c12;       /* Vàng cam điểm nhấn */
      --brand-accent-hover: #d98200;
      --brand-sale: #c82333;         /* Đỏ badge giảm giá chuẩn Flatsome */
      --brand-bg-light: #f5f7fa;
      --text-main: #222222;
      --text-muted: #666666;
      --border-soft: #e6ebf1;
    }

    /* Reset an toàn giúp bố cục chuẩn xác 100% không bị lệch hoặc tràn viền */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
      color: var(--text-main);
      background-color: #f8fafc;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      -webkit-font-smoothing: antialiased;
    }

    img {
      max-width: 100%;
      height: auto;
      display: block;
    }

    /* Khung container 98% màn hình máy tính theo đúng yêu cầu */
    .flatsome-container {
      width: 98%;
      max-width: 98%;
      margin-left: auto;
      margin-right: auto;
    }

    /* Ngăn các phần tử flex/grid đẩy rộng gây tràn ngang */
    .no-overflow-child {
      min-width: 0;
      max-width: 100%;
    }

    /* ============================================================
       HEADER & MENU DANH MỤC CHUẨN FLATSOME (KHÔNG XUỐNG DÒNG TÊN MỤC)
       ============================================================ */
    .site-header {
      background: #ffffff;
      border-bottom: 1px solid var(--border-soft);
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: 0 2px 10px rgba(6, 44, 82, 0.06);
      width: 100%;
    }

    .nav-bar-wrap {
      background-color: var(--brand-primary);
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      width: 100%;
    }

    .nav-menu-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      list-style: none;
      margin: 0;
      padding: 0;
      gap: 2px 14px;
    }

    @media (min-width: 1280px) {
      .nav-menu-list {
        gap: 0 22px;
      }
    }

    .nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.01em;
      text-transform: uppercase;
      color: #ffffff;
      padding: 10px 6px;
      text-decoration: none;
      transition: color 0.2s ease, opacity 0.2s ease;
    }

    @media (min-width: 1280px) {
      .nav-link {
        font-size: 12.5px;
        padding: 11px 8px;
      }
    }

    .nav-link:hover,
    .nav-link.active {
      color: var(--brand-accent);
    }

    /* Submenu dropdown trên máy tính */
    .nav-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 255px;
      background: #ffffff;
      border: 1px solid var(--border-soft);
      border-top: 3px solid var(--brand-accent);
      border-radius: 0 0 10px 10px;
      box-shadow: 0 14px 28px rgba(6, 44, 82, 0.14);
      padding: 6px 0;
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      z-index: 60;
      list-style: none;
      margin: 0;
    }

    .nav-item:hover > .nav-dropdown,
    .nav-item:focus-within > .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .nav-dropdown a {
      display: block;
      padding: 9px 15px;
      font-size: 13px;
      font-weight: 500;
      color: #2b3a4a;
      text-decoration: none;
      white-space: nowrap;
      transition: background-color 0.15s ease, color 0.15s ease, padding-left 0.15s ease;
    }

    .nav-dropdown a:hover {
      background-color: #f0f6fc;
      color: var(--brand-primary);
      padding-left: 19px;
    }

    /* ============================================================
       HERO BANNER SLIDER
       - Máy tính: đúng tỉ lệ 1920 x 1000 px
       - Điện thoại: đúng tỉ lệ 300 x 250 px
       - Chữ nổi bật, nằm trọn trong banner và cách xa viền
       ============================================================ */
    .hero-slider-wrapper {
      width: 100%;
      position: relative;
      overflow: hidden;
      background: #062c52;
    }

    .hero-slider-aspect {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250; /* Tỉ lệ chuẩn điện thoại 300 x 250 px */
      overflow: hidden;
    }

    @media (min-width: 768px) {
      .hero-slider-aspect {
        aspect-ratio: 1920 / 1000; /* Tỉ lệ chuẩn máy tính 1920 x 1000 px */
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
      display: flex;
      align-items: center;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    .hero-slide-bg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
    }

    .hero-slide-overlay {
      position: absolute;
      inset: 0;
      z-index: 1;
    }

    /* Khoảng cách an toàn cách xa viền banner trên mọi kích thước màn hình */
    .hero-safe-content {
      position: relative;
      z-index: 3;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      padding: 20px 38px;
    }

    @media (min-width: 640px) {
      .hero-safe-content {
        padding: 32px 64px;
      }
    }

    @media (min-width: 1024px) {
      .hero-safe-content {
        padding: 56px 96px;
      }
    }

    @media (min-width: 1440px) {
      .hero-safe-content {
        padding: 72px 130px;
      }
    }

    .hero-title {
      font-size: clamp(16px, 4.4vw, 48px);
      line-height: 1.22;
      font-weight: 800;
      color: #ffffff;
      text-shadow: 0 3px 14px rgba(0, 0, 0, 0.45);
      margin: 0 0 8px 0;
    }

    .hero-subtitle {
      font-size: clamp(11px, 2.7vw, 20px);
      line-height: 1.45;
      color: #f1f5f9;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.45);
      margin: 0 0 12px 0;
    }

    @media (min-width: 768px) {
      .hero-title {
        font-size: clamp(28px, 3.2vw, 56px);
        margin-bottom: 16px;
      }
      .hero-subtitle {
        font-size: clamp(15px, 1.35vw, 22px);
        margin-bottom: 24px;
      }
    }

    .hero-kicker {
      display: inline-block;
      font-size: clamp(9.5px, 2.2vw, 13px);
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #062c52;
      background-color: var(--brand-accent);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    @media (min-width: 768px) {
      .hero-kicker {
        font-size: 13px;
        padding: 6px 16px;
        margin-bottom: 14px;
      }
    }

    .hero-cta-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--brand-accent);
      color: #062c52;
      font-weight: 700;
      font-size: clamp(11px, 2.5vw, 15px);
      padding: 7px 14px;
      border-radius: 999px;
      text-decoration: none;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.25);
      transition: transform 0.2s ease, background-color 0.2s ease;
    }

    @media (min-width: 768px) {
      .hero-cta-btn {
        padding: 12px 26px;
        font-size: 15px;
      }
    }

    .hero-cta-btn:hover {
      background: #ffb336;
      transform: translateY(-2px);
    }

    /* Nút điều hướng banner nhỏ gọn sát viền an toàn */
    .slider-arrow {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      z-index: 10;
      width: 28px;
      height: 28px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.22);
      backdrop-filter: blur(4px);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: background-color 0.2s ease;
      font-size: 12px;
    }

    @media (min-width: 768px) {
      .slider-arrow {
        width: 44px;
        height: 44px;
        font-size: 16px;
      }
    }

    .slider-arrow:hover {
      background: rgba(243, 156, 18, 0.92);
      color: #062c52;
      border-color: transparent;
    }

    /* ============================================================
       TIÊU ĐỀ DANH MỤC & THẺ SẢN PHẨM CHUẨN FLATSOME
       ============================================================ */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid var(--border-soft);
      margin-bottom: 16px;
      gap: 10px;
    }

    .flatsome-section-title h2 {
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary);
      padding-bottom: 8px;
      margin: 0 0 -2px 0;
      border-bottom: 2px solid var(--brand-primary);
      line-height: 1.3;
    }

    @media (min-width: 640px) {
      .flatsome-section-title h2 {
        font-size: 17px;
      }
    }

    .product-card {
      background: #ffffff;
      border: 1px solid var(--border-soft);
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
      min-width: 0;
    }

    .product-card:hover {
      box-shadow: 0 10px 24px rgba(11, 79, 140, 0.12);
      transform: translateY(-2px);
      border-color: #cbd8e6;
    }

    .product-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #edf2f7;
      overflow: hidden;
    }

    .product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
      transition: transform 0.4s ease;
    }

    .product-card:hover .product-img-wrap img {
      transform: scale(1.04);
    }

    /* Badge giảm giá chuẩn Flatsome nằm góc trái bên trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 3;
      background-color: var(--brand-sale);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 5px 8px;
      border-radius: 999px;
      box-shadow: 0 2px 6px rgba(200, 35, 51, 0.35);
    }

    .product-body {
      padding: 10px;
      display: flex;
      flex-direction: column;
      flex: 1 1 auto;
      min-width: 0;
    }

    @media (min-width: 640px) {
      .product-body {
        padding: 12px 14px;
      }
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền hay mất chữ */
    .product-title {
      font-size: 12.5px;
      font-weight: 600;
      line-height: 1.4;
      color: #1f2937;
      margin: 0 0 6px 0;
      word-break: break-word;
      overflow-wrap: anywhere;
      display: block;
    }

    @media (min-width: 640px) {
      .product-title {
        font-size: 13px;
      }
    }

    .product-title:hover {
      color: var(--brand-primary);
    }

    .price-regular {
      font-size: 11.5px;
      color: #8c98a4;
      text-decoration: line-through;
      margin-right: 6px;
      white-space: nowrap;
    }

    .price-sale {
      font-size: 13px;
      font-weight: 700;
      color: var(--brand-sale);
      white-space: nowrap;
    }

    @media (min-width: 640px) {
      .price-sale {
        font-size: 14px;
      }
    }

    .price-unit {
      font-size: 11px;
      color: #6b7280;
      font-weight: 500;
    }

    /* ============================================================
       NÚT LIÊN HỆ NỔI ZALO - FACEBOOK - HOTLINE
       ============================================================ */
    .floating-contact-bar {
      position: fixed;
      right: 12px;
      bottom: 16px;
      z-index: 45;
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: flex-end;
    }

    @media (min-width: 640px) {
      .floating-contact-bar {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .fc-btn {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 46px;
      height: 46px;
      border-radius: 999px;
      color: #ffffff;
      text-decoration: none;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    @media (min-width: 640px) {
      .fc-btn {
        width: 50px;
        height: 50px;
      }
    }

    .fc-btn:hover {
      transform: scale(1.08);
      box-shadow: 0 10px 22px rgba(0, 0, 0, 0.28);
    }

    .fc-label {
      position: absolute;
      right: 58px;
      background: #111827;
      color: #ffffff;
      font-size: 12px;
      font-weight: 600;
      padding: 5px 10px;
      border-radius: 8px;
      white-space: nowrap;
      opacity: 0;
      pointer-events: none;
      transform: translateX(6px);
      transition: all 0.2s ease;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.18);
    }

    @media (min-width: 768px) {
      .fc-btn:hover .fc-label {
        opacity: 1;
        transform: translateX(0);
      }
    }

    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.7; }
      100% { transform: scale(1.55); opacity: 0; }
    }

    .fc-pulse::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 999px;
      background: inherit;
      z-index: -1;
      animation: pulseRing 1.9s infinite ease-out;
    }

    @keyframes phoneShake {
      0%, 100% { transform: rotate(0); }
      15% { transform: rotate(-14deg); }
      30% { transform: rotate(12deg); }
      45% { transform: rotate(-10deg); }
      60% { transform: rotate(8deg); }
      75% { transform: rotate(0); }
    }

    .fc-phone-icon {
      animation: phoneShake 2.2s infinite ease-in-out;
    }
  </style>
</head>
<body>

  <!-- =================================================================
       [header] HEADER 2 HÀNG CHUẨN FLATSOME
       - Hàng trên: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay)
       - Hàng dưới: Danh mục 1 hàng ngang chuẩn, không xuống dòng tên danh mục
       ================================================================= -->
  <header class="site-header" id="siteHeader">
    <!-- Hàng trên -->
    <div class="flatsome-container py-2.5 sm:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4 no-overflow-child">
        <!-- Nút menu mobile + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 sm:gap-3 flex-shrink-0">
          <button type="button" id="mobileMenuOpenBtn" aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-soft transition">
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" onclick="scrollToSection('trang-chu'); return false;" class="flex items-center gap-2 no-underline group flex-shrink-0">
            <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-lg overflow-hidden bg-white border border-slate-100 flex items-center justify-center flex-shrink-0 shadow-sm">
              <img
                id="headerLogo"
                data-drive-id="1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ"
                src="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w300"
                alt="Logo Phú Nhân Travel"
                class="w-full h-full object-contain p-0.5"
                loading="eager">
            </div>
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-[14px] md:text-[15px] font-extrabold text-brand-primary tracking-tight uppercase">Phú Nhân Travel</span>
              <span class="text-[11px] font-medium text-slate-500">phunhantravel.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở giữa -->
        <div class="flex-1 min-w-0 max-w-xl mx-1 sm:mx-4">
          <form id="headerSearchForm" class="relative flex items-center w-full" onsubmit="handleSearchSubmit(event)">
            <input
              type="text"
              id="headerSearchInput"
              placeholder="Tìm xe (Vios, VF5, Carnival, sân bay...)"
              class="w-full h-9 sm:h-10 pl-3 pr-10 sm:pl-4 sm:pr-11 text-[12.5px] sm:text-[13px] rounded-full border border-slate-300 bg-slate-50 text-slate-800 placeholder-slate-400 focus:outline-none focus:border-brand-primary focus:bg-white transition min-w-0">
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary hover:bg-brand-dark text-white flex items-center justify-center transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
        </div>

        <!-- Giỏ hàng bên phải (KHÔNG đặt nút Gọi ngay trên header) -->
        <div class="flex items-center flex-shrink-0">
          <button
            type="button"
            id="openCartBtn"
            aria-label="Mở giỏ hàng"
            class="inline-flex items-center gap-2 h-9 sm:h-10 px-2.5 sm:px-4 rounded-full border border-slate-200 bg-white hover:bg-brand-soft text-brand-primary transition shadow-sm flex-shrink-0">
            <span class="relative inline-flex items-center justify-center">
              <i class="fa-solid fa-cart-shopping text-[15px] sm:text-base"></i>
              <span id="cartCountBadge"
                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-sale text-white text-[10px] font-bold flex items-center justify-center leading-none">0</span>
            </span>
            <span class="hidden md:inline text-[13px] font-semibold">Giỏ hàng</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Hàng dưới: Menu danh mục máy tính (viết gọn trên 1 hàng, không gãy chữ) -->
    <nav class="nav-bar-wrap hidden lg:block" aria-label="Danh mục chính">
      <div class="flatsome-container">
        <ul class="nav-menu-list">
          <li class="nav-item">
            <a href="#trang-chu" onclick="scrollToSection('trang-chu'); return false;" class="nav-link active">Trang chủ</a>
          </li>
          <li class="nav-item">
            <a href="#gioi-thieu" onclick="scrollToSection('gioi-thieu'); return false;" class="nav-link">Giới thiệu</a>
          </li>
          <li class="nav-item">
            <a href="#thue-xe-4-cho" onclick="scrollToSection('thue-xe-4-cho'); return false;" class="nav-link">
              Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown">
              <li><a href="#thue-xe-4-cho" onclick="scrollToSection('thue-xe-4-cho'); return false;">Thuê xe 4 chỗ tự lái</a></li>
              <li><a href="#thue-xe-5-cho" onclick="scrollToSection('thue-xe-5-cho'); return false;">Thuê xe 5 chỗ tự lái</a></li>
              <li><a href="#thue-xe-7-cho" onclick="scrollToSection('thue-xe-7-cho'); return false;">Thuê xe 7 chỗ tự lái</a></li>
              <li><a href="#thue-xe-dien" onclick="scrollToSection('thue-xe-dien'); return false;">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a></li>
              <li><a href="#ket-qua-loc" onclick="filterByTag('so-san-tu-dong', 'Thuê xe số sàn / Số tự động'); return false;">Thuê xe số sàn / Số tự động</a></li>
            </ul>
          </li>
          <li class="nav-item">
            <a href="#thue-xe-co-tai" onclick="scrollToSection('thue-xe-co-tai'); return false;" class="nav-link">
              Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown">
              <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-4'); return false;">Thuê xe 4 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-7'); return false;">Thuê xe 7 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-16'); return false;">Thuê xe 16 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-29'); return false;">Thuê xe 29 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-limo'); return false;">Thuê xe Limousine cao cấp</a></li>
            </ul>
          </li>
          <li class="nav-item">
            <a href="#dich-vu-tuyen-diem" onclick="scrollToSection('dich-vu-tuyen-diem'); return false;" class="nav-link">
              Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown">
              <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-san-bay'); return false;">Đưa đón sân bay Đà Nẵng</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-hoi-an'); return false;">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-ba-na'); return false;">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-hue'); return false;">Thuê xe đi Huế – Lăng Cô</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-cuoi-hoi'); return false;">Thuê xe cưới hỏi / Sự kiện</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-thang'); return false;">Thuê xe theo tháng</a></li>
            </ul>
          </li>
          <li class="nav-item">
            <a href="#bang-gia" onclick="scrollToSection('bang-gia'); return false;" class="nav-link">Bảng giá</a>
          </li>
          <li class="nav-item">
            <a href="#tin-tuc" onclick="scrollToSection('tin-tuc'); return false;" class="nav-link">Tin tức</a>
          </li>
          <li class="nav-item">
            <a href="#lien-he" onclick="scrollToSection('lien-he'); return false;" class="nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- Menu Mobile Slide Drawer -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200">
    <aside id="mobileMenuPanel" class="w-[84%] max-w-[320px] h-full bg-white shadow-2xl overflow-y-auto transform -translate-x-full transition-transform duration-250 flex flex-col">
      <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 rounded bg-white p-0.5 flex items-center justify-center overflow-hidden">
            <img data-drive-id="1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ"
              src="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w200"
              alt="Phú Nhân Travel" class="w-full h-full object-contain">
          </div>
          <span class="font-bold text-sm uppercase">Danh mục</span>
        </div>
        <button type="button" id="mobileMenuCloseBtn" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center" aria-label="Đóng menu">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <ul class="divide-y divide-slate-100 text-[13.5px] font-medium text-slate-800 m-0 p-0 list-none flex-1">
        <li><a href="#trang-chu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-soft">Trang chủ</a></li>
        <li><a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-soft">Giới thiệu</a></li>
        <!-- Submenu Thuê xe tự lái -->
        <li>
          <button type="button" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-soft font-semibold text-brand-primary" onclick="toggleMobileSub('subTuLai', this)">
            <span>Thuê xe tự lái</span>
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <ul id="subTuLai" class="hidden bg-slate-50 list-none m-0 p-0 divide-y divide-slate-100 text-[13px]">
            <li><a href="#thue-xe-4-cho" class="mobile-nav-link block pl-7 pr-4 py-2.5">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#thue-xe-5-cho" class="mobile-nav-link block pl-7 pr-4 py-2.5">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#thue-xe-7-cho" class="mobile-nav-link block pl-7 pr-4 py-2.5">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#thue-xe-dien" class="mobile-nav-link block pl-7 pr-4 py-2.5">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a></li>
            <li><a href="#ket-qua-loc" onclick="filterByTag('so-san-tu-dong', 'Thuê xe số sàn / Số tự động'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </li>
        <!-- Submenu Thuê xe có tài xế -->
        <li>
          <button type="button" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-soft font-semibold text-brand-primary" onclick="toggleMobileSub('subCoTai', this)">
            <span>Thuê xe có tài xế</span>
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <ul id="subCoTai" class="hidden bg-slate-50 list-none m-0 p-0 divide-y divide-slate-100 text-[13px]">
            <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-4'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe 4 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-7'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe 7 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-16'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe 16 chỗ</a></li>
            <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-tai-29'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe 29 chỗ</a></li>
            <li><a href="#thue-xe-co-tai" onclick="openProductById('dv-limo'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe Limousine cao cấp</a></li>
          </ul>
        </li>
        <!-- Submenu Dịch vụ & Tuyến điểm -->
        <li>
          <button type="button" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-soft font-semibold text-brand-primary" onclick="toggleMobileSub('subTuyenDiem', this)">
            <span>Dịch vụ &amp; Tuyến điểm</span>
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <ul id="subTuyenDiem" class="hidden bg-slate-50 list-none m-0 p-0 divide-y divide-slate-100 text-[13px]">
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-san-bay'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-hoi-an'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-ba-na'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-hue'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe đi Huế – Lăng Cô</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-cuoi-hoi'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe cưới hỏi / Sự kiện</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-thang'); closeMobileMenu(); return false;" class="block pl-7 pr-4 py-2.5">Thuê xe theo tháng</a></li>
          </ul>
        </li>
        <li><a href="#bang-gia" class="mobile-nav-link block px-4 py-3 hover:bg-brand-soft">Bảng giá</a></li>
        <li><a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 hover:bg-brand-soft">Tin tức</a></li>
        <li><a href="#lien-he" class="mobile-nav-link block px-4 py-3 hover:bg-brand-soft">Liên hệ</a></li>
      </ul>

      <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
        <p class="font-bold text-brand-primary">PHÚ NHÂN TRAVEL</p>
        <p><i class="fa-solid fa-location-dot mr-1.5 text-brand-accent"></i> Hội An, Đà Nẵng</p>
        <p><i class="fa-solid fa-phone mr-1.5 text-brand-accent"></i> Hotline: <a href="tel:0971778044" class="font-bold text-slate-800">0971.778.044</a></p>
      </div>
    </aside>
  </div>

  <!-- =================================================================
       [ux_banner_grid / ux_slider] MAIN CONTENT
       ================================================================= -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- 2 BANNER TỰ TRƯỢT 3 GIÂY (Desktop 1920x1000 | Mobile 300x250) -->
    <section class="hero-slider-wrapper" aria-label="Banner nổi bật Phú Nhân Travel">
      <div class="hero-slider-aspect" id="heroSlider">

        <!-- Banner 1 -->
        <div class="hero-slide active">
          <img
            data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
            src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
            alt="Cho thuê xe tự lái đời mới tại Hội An Đà Nẵng - Phú Nhân Travel"
            class="hero-slide-bg">
          <div class="hero-slide-overlay"
            style="background: linear-gradient(100deg, rgba(6,44,82,0.94) 0%, rgba(11,79,140,0.82) 52%, rgba(6,44,82,0.52) 100%);"></div>

          <div class="hero-safe-content">
            <div class="grid grid-cols-1 md:grid-cols-12 items-center w-full gap-6">
              <div class="md:col-span-7 text-left">
                <span class="hero-kicker">Phú Nhân Travel • Hội An – Đà Nẵng</span>
                <h1 class="hero-title">Thuê Xe Tự Lái &amp; Có Tài Đời Mới Giá Tốt</h1>
                <p class="hero-subtitle">Đa dạng xe 4 – 5 – 7 chỗ, xe điện VinFast &amp; Limousine. Giao xe tận nơi miễn phí, thủ tục nhanh gọn 5 phút.</p>
                <a href="#thue-xe-4-cho" onclick="scrollToSection('thue-xe-4-cho'); return false;" class="hero-cta-btn">
                  <span>Xem các dòng xe</span>
                  <i class="fa-solid fa-arrow-right text-[11px]"></i>
                </a>
              </div>
              <div class="hidden md:flex md:col-span-5 justify-end">
                <div class="w-full max-w-[520px] aspect-[16/10] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                  <img
                    data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
                    src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1000"
                    alt="Xe Kia Carnival 2022 Phú Nhân Travel"
                    class="w-full h-full object-cover">
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Banner 2 -->
        <div class="hero-slide">
          <img
            data-drive-id="1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
            src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w1600"
            alt="Đưa đón sân bay Đà Nẵng đi Hội An Bà Nà Huế - Phú Nhân Travel"
            class="hero-slide-bg">
          <div class="hero-slide-overlay"
            style="background: linear-gradient(100deg, rgba(6,44,82,0.94) 0%, rgba(11,79,140,0.80) 54%, rgba(11,79,140,0.48) 100%);"></div>

          <div class="hero-safe-content">
            <div class="grid grid-cols-1 md:grid-cols-12 items-center w-full gap-6">
              <div class="md:col-span-7 text-left">
                <span class="hero-kicker">Ưu đãi đặt sớm đến 29%</span>
                <h2 class="hero-title">Đưa Đón Sân Bay &amp; Tour Tuyến Miền Trung</h2>
                <p class="hero-subtitle">Trọn gói sân bay Đà Nẵng – Hội An – Cù Lao Chàm – Bà Nà Hills – Huế – Lăng Cô. Đúng giờ, lịch sự, phục vụ 24/7.</p>
                <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="hero-cta-btn">
                  <span>Nhận báo giá ngay</span>
                  <i class="fa-solid fa-paper-plane text-[11px]"></i>
                </a>
              </div>
              <div class="hidden md:flex md:col-span-5 justify-end">
                <div class="w-full max-w-[520px] aspect-[16/10] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                  <img
                    data-drive-id="1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
                    src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1000"
                    alt="Xe Limousine cao cấp Phú Nhân Travel"
                    class="w-full h-full object-cover">
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút chuyển slide -->
        <button type="button" class="slider-arrow left-2 sm:left-4" onclick="prevBanner()" aria-label="Banner trước">
          <i class="fa-solid fa-chevron-left"></i>
        </button>
        <button type="button" class="slider-arrow right-2 sm:right-4" onclick="nextBanner()" aria-label="Banner sau">
          <i class="fa-solid fa-chevron-right"></i>
        </button>

        <!-- Chấm chỉ mục banner -->
        <div class="absolute bottom-2.5 sm:bottom-5 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
          <button type="button" class="banner-dot w-6 h-2 rounded-full bg-brand-accent transition-all" onclick="goToBanner(0)" aria-label="Slide 1"></button>
          <button type="button" class="banner-dot w-2 h-2 rounded-full bg-white/60 transition-all" onclick="goToBanner(1)" aria-label="Slide 2"></button>
        </div>
      </div>
    </section>

    <!-- =================================================================
         [section] KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM / LỌC (ẩn khi mặc định)
         ================================================================= -->
    <section id="ket-qua-loc" class="hidden py-6 flatsome-container">
      <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-200">
          <h2 id="filterResultTitle" class="text-[15px] sm:text-[17px] font-bold text-brand-primary uppercase m-0">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearchFilter()" class="text-xs font-semibold text-brand-sale hover:underline inline-flex items-center gap-1">
            <i class="fa-solid fa-rotate-left"></i> Xem tất cả trang chủ
          </button>
        </div>
        <div id="filterResultGrid" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] GIỚI THIỆU PHÚ NHÂN TRAVEL
         ================================================================= -->
    <section id="gioi-thieu" class="py-7 sm:py-10 bg-white border-b border-slate-200">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
              <img
                data-drive-id="1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo"
                src="https://drive.google.com/thumbnail?id=1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo&sz=w1000"
                alt="Giới thiệu dịch vụ thuê xe Phú Nhân Travel tại Hội An Đà Nẵng"
                class="w-full h-full object-cover">
            </div>
          </div>
          <div class="lg:col-span-7 space-y-3.5">
            <h2 class="text-[18px] sm:text-[22px] font-extrabold text-brand-primary uppercase m-0">
              Về Phú Nhân Travel – phunhantravel.com
            </h2>
            <p class="text-[13.5px] sm:text-[14.5px] leading-relaxed text-slate-700 m-0">
              <strong>Phú Nhân Travel</strong> là đơn vị chuyên cung cấp dịch vụ cho thuê xe ô tô tự lái, xe điện VinFast, xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine VIP và dịch vụ đưa đón tuyến điểm uy tín hàng đầu tại <strong>Hội An, Đà Nẵng</strong>. Chúng tôi cam kết toàn bộ dàn xe đời mới, bảo dưỡng định kỳ sạch sẽ, giá minh bạch không phát sinh chi phí ẩn.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 sm:gap-3 pt-1">
              <div class="bg-brand-soft rounded-xl p-3 text-center border border-slate-200">
                <i class="fa-solid fa-car-side text-brand-primary text-lg mb-1"></i>
                <p class="text-[12px] font-bold text-slate-800 m-0">Xe đời mới</p>
                <p class="text-[11px] text-slate-500 m-0">Vệ sinh sạch sẽ</p>
              </div>
              <div class="bg-brand-soft rounded-xl p-3 text-center border border-slate-200">
                <i class="fa-solid fa-hand-holding-dollar text-brand-primary text-lg mb-1"></i>
                <p class="text-[12px] font-bold text-slate-800 m-0">Giá cạnh tranh</p>
                <p class="text-[11px] text-slate-500 m-0">Rõ ràng, trọn gói</p>
              </div>
              <div class="bg-brand-soft rounded-xl p-3 text-center border border-slate-200">
                <i class="fa-solid fa-file-signature text-brand-primary text-lg mb-1"></i>
                <p class="text-[12px] font-bold text-slate-800 m-0">Thủ tục gọn</p>
                <p class="text-[11px] text-slate-500 m-0">Giao nhận tận nơi</p>
              </div>
              <div class="bg-brand-soft rounded-xl p-3 text-center border border-slate-200">
                <i class="fa-solid fa-headset text-brand-primary text-lg mb-1"></i>
                <p class="text-[12px] font-bold text-slate-800 m-0">Hỗ trợ 24/7</p>
                <p class="text-[11px] text-slate-500 m-0">Tư vấn tận tâm</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC 1: THUÊ XE 4 CHỖ TỰ LÁI
         ================================================================= -->
    <section id="thue-xe-4-cho" class="py-7 sm:py-9">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe 4 chỗ tự lái</h2>
          <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap pb-2">Đặt nhanh →</a>
        </div>
        <div id="grid-4-cho" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC 2: THUÊ XE 5 CHỖ TỰ LÁI
         ================================================================= -->
    <section id="thue-xe-5-cho" class="py-7 sm:py-9 bg-white border-y border-slate-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe 5 chỗ tự lái</h2>
          <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap pb-2">Đặt nhanh →</a>
        </div>
        <div id="grid-5-cho" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC 3: THUÊ XE 7 CHỖ TỰ LÁI
         ================================================================= -->
    <section id="thue-xe-7-cho" class="py-7 sm:py-9">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe 7 chỗ tự lái</h2>
          <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap pb-2">Đặt nhanh →</a>
        </div>
        <div id="grid-7-cho" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC 4: THUÊ XE ĐIỆN (VinFast VF5, VF6, VF7, VF8...)
         ================================================================= -->
    <section id="thue-xe-dien" class="py-7 sm:py-9 bg-white border-y border-slate-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe điện VinFast</h2>
          <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap pb-2">Đặt nhanh →</a>
        </div>
        <div id="grid-xe-dien" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC 5: THUÊ XE CÓ TÀI XẾ
         ================================================================= -->
    <section id="thue-xe-co-tai" class="py-7 sm:py-9">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe có tài xế</h2>
          <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap pb-2">Đặt nhanh →</a>
        </div>
        <div id="grid-co-tai" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC 6: DỊCH VỤ & TUYẾN ĐIỂM
         ================================================================= -->
    <section id="dich-vu-tuyen-diem" class="py-7 sm:py-9 bg-white border-y border-slate-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Dịch vụ &amp; Tuyến điểm</h2>
          <a href="#bao-gia" onclick="scrollToSection('bao-gia'); return false;" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap pb-2">Báo giá tuyến →</a>
        </div>
        <div id="grid-tuyen-diem" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] BẢNG GIÁ TỔNG HỢP THAM KHẢO
         ================================================================= -->
    <section id="bang-gia" class="py-7 sm:py-10">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Bảng giá tham khảo tại Hội An – Đà Nẵng</h2>
          <span class="text-[11px] sm:text-xs text-slate-500 pb-2 whitespace-nowrap">Cập nhật 2026</span>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse min-w-[600px]">
              <thead>
                <tr class="bg-brand-primary text-white text-[12.5px] sm:text-[13px] uppercase">
                  <th class="px-4 py-3 font-semibold">Dòng xe / Tuyến dịch vụ</th>
                  <th class="px-4 py-3 font-semibold">Hình thức</th>
                  <th class="px-4 py-3 font-semibold text-right">Giá niêm yết</th>
                  <th class="px-4 py-3 font-semibold text-right">Giá ưu đãi</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-[13px]">
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</td>
                  <td class="px-4 py-2.5 text-slate-600">Theo ngày</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">750.000₫ – 950.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">600.000₫ – 800.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Xe 5 chỗ gầm cao tự lái (Sonet, CX-3, CX-5, Peugeot 3008)</td>
                  <td class="px-4 py-2.5 text-slate-600">Theo ngày</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">950.000₫ – 1.350.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">800.000₫ – 1.100.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Xe 7 chỗ tự lái (Xpander, Sorento, Sedona, Carnival)</td>
                  <td class="px-4 py-2.5 text-slate-600">Theo ngày</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">1.050.000₫ – 2.200.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">850.000₫ – 1.850.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Xe điện VinFast tự lái (VF5, VF6, VF7)</td>
                  <td class="px-4 py-2.5 text-slate-600">Theo ngày</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">750.000₫ – 1.350.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">600.000₫ – 1.100.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Xe có tài xế (4 / 7 / 16 / 29 chỗ / Limousine)</td>
                  <td class="px-4 py-2.5 text-slate-600">Trong ngày</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">1.200.000₫ – 2.900.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">950.000₫ – 2.450.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Đưa đón sân bay Đà Nẵng ⇄ Trung tâm / Hội An</td>
                  <td class="px-4 py-2.5 text-slate-600">1 chiều</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">350.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">Từ 250.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Tuyến Hội An – Cù Lao Chàm / Bà Nà Hills – Núi Thần Tài</td>
                  <td class="px-4 py-2.5 text-slate-600">1 chiều</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">400.000₫ – 450.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">300.000₫ – 350.000₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="px-4 py-2.5 font-medium">Tuyến Huế – Lăng Cô / Thuê xe cưới hỏi, sự kiện</td>
                  <td class="px-4 py-2.5 text-slate-600">Chuyến / Gói</td>
                  <td class="px-4 py-2.5 text-right text-slate-400 line-through">1.200.000₫ – 1.300.000₫</td>
                  <td class="px-4 py-2.5 text-right font-bold text-brand-sale">950.000₫ – 1.050.000₫</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-2.5 bg-slate-50 text-[12px] text-slate-600 border-t border-slate-200">
            * Giá mang tính tham khảo cho ngày thường. Dịp cuối tuần, lễ Tết hoặc lịch trình dài ngày vui lòng gọi/Zalo <strong>0971.778.044</strong> để nhận báo giá ưu đãi chính xác nhất.
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================
         [section] FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ================================================================= -->
    <section id="bao-gia" class="py-8 sm:py-10 bg-brand-primary">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5 text-white space-y-3">
            <h2 class="text-[20px] sm:text-[26px] font-extrabold uppercase m-0 leading-snug">
              Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
            </h2>
            <p class="text-[13.5px] sm:text-[14.5px] text-blue-100 leading-relaxed m-0">
              Để lại thông tin lịch trình của bạn, đội ngũ tư vấn <strong>Phú Nhân Travel</strong> sẽ liên hệ xác nhận xe và gửi báo giá tốt nhất trong vòng 5 phút.
            </p>
            <div class="space-y-2 pt-2 text-[13.5px]">
              <p class="flex items-center gap-2.5 m-0">
                <span class="w-8 h-8 rounded-full bg-brand-accent text-brand-dark flex items-center justify-center flex-shrink-0"><i class="fa-solid fa-phone"></i></span>
                <span>Hotline / Zalo: <a href="tel:0971778044" class="font-bold text-white underline">0971.778.044</a></span>
              </p>
              <p class="flex items-center gap-2.5 m-0">
                <span class="w-8 h-8 rounded-full bg-brand-accent text-brand-dark flex items-center justify-center flex-shrink-0"><i class="fa-solid fa-location-dot"></i></span>
                <span>Địa chỉ: <strong>Hội An, Đà Nẵng</strong></span>
              </p>
              <p class="flex items-center gap-2.5 m-0">
                <span class="w-8 h-8 rounded-full bg-brand-accent text-brand-dark flex items-center justify-center flex-shrink-0"><i class="fa-solid fa-globe"></i></span>
                <span>Website: <strong>phunhantravel.com</strong></span>
              </p>
            </div>
          </div>

          <div class="lg:col-span-7">
            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="bg-white rounded-xl p-5 sm:p-6 shadow-xl space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qName" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full h-10 px-3 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="qPhone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0971 778 044"
                    class="w-full h-10 px-3 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qService" class="block text-[12px] font-semibold text-slate-700 mb-1">Loại dịch vụ</label>
                  <select id="qService" class="w-full h-10 px-3 text-[13px] rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                    <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7...)</option>
                    <option value="Thuê xe số sàn / Số tự động">Thuê xe số sàn / Số tự động</option>
                    <option value="Thuê xe có tài xế">Thuê xe có tài xế (4-29 chỗ / Limousine)</option>
                    <option value="Đưa đón sân bay Đà Nẵng">Đưa đón sân bay Đà Nẵng</option>
                    <option value="Thuê xe theo tuyến điểm">Tuyến Hội An / Bà Nà / Huế / Lăng Cô</option>
                    <option value="Thuê xe cưới hỏi / Sự kiện">Thuê xe cưới hỏi / Sự kiện</option>
                    <option value="Thuê xe theo tháng">Thuê xe theo tháng</option>
                  </select>
                </div>
                <div>
                  <label for="qDate" class="block text-[12px] font-semibold text-slate-700 mb-1">Ngày nhận xe dự kiến</label>
                  <input id="qDate" type="date"
                    class="w-full h-10 px-3 text-[13px] rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-primary">
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-[12px] font-semibold text-slate-700 mb-1">Dòng xe / Lộ trình &amp; ghi chú</label>
                <textarea id="qNote" rows="3" placeholder="VD: Cần thuê xe Vios 2021 AT 2 ngày, nhận xe tại Hội An hoặc sân bay Đà Nẵng..."
                  class="w-full p-3 text-[13px] rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary resize-none"></textarea>
              </div>

              <div class="flex flex-wrap items-center gap-3 pt-1">
                <button type="submit"
                  class="flex-1 sm:flex-none px-6 h-10 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-brand-dark font-bold text-[13px] uppercase tracking-wide transition shadow-sm">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá
                </button>
                <a href="https://zalo.me/0971778044" target="_blank" rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-5 h-10 rounded-lg border border-brand-primary text-brand-primary hover:bg-brand-soft font-semibold text-[13px] transition">
                  Nhắn Zalo nhanh
                </a>
              </div>
              <div id="quoteSuccessBox" class="hidden rounded-lg bg-emerald-50 border border-emerald-200 p-3 text-[13px] text-emerald-800"></div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================
         [section] DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
         ================================================================= -->
    <section id="tin-tuc" class="py-7 sm:py-10 bg-white border-b border-slate-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Tin tức &amp; Cẩm nang du lịch</h2>
          <span class="text-xs font-semibold text-brand-primary pb-2 whitespace-nowrap">Kinh nghiệm hay</span>
        </div>
        <div id="grid-news" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- =================================================================
         [section] FANPAGE FACEBOOK & BẢN ĐỒ GOOGLE MAP
         ================================================================= -->
    <section id="lien-he" class="py-7 sm:py-10">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Fanpage &amp; Bản đồ chỉ đường</h2>
          <span class="text-xs text-slate-500 pb-2 whitespace-nowrap">Hội An, Đà Nẵng</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
          <!-- Cột trái: Fanpage Facebook Phú Nhân Travel -->
          <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 font-bold text-[14px]">
                <i class="fa-brands fa-facebook text-lg"></i>
                <span>Fanpage Phú Nhân Travel</span>
              </div>
              <a href="https://www.facebook.com/profile.php?id=61593811702112" target="_blank" rel="noopener noreferrer"
                class="text-[12px] font-semibold bg-white text-[#1877F2] px-3 py-1 rounded-full hover:bg-blue-50 transition whitespace-nowrap">
                Mở Facebook
              </a>
            </div>
            <!-- Khung preview Fanpage chuyên nghiệp + nhúng Facebook Page Plugin -->
            <div class="p-4 flex-1 flex flex-col justify-between gap-4">
              <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200">
                <div class="w-14 h-14 rounded-full overflow-hidden border-2 border-[#1877F2] bg-white p-1 flex-shrink-0">
                  <img data-drive-id="1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ"
                    src="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w200"
                    alt="Phú Nhân Travel Fanpage" class="w-full h-full object-contain">
                </div>
                <div class="min-w-0 flex-1">
                  <h3 class="text-[15px] font-bold text-slate-900 m-0 truncate">Phú Nhân Travel</h3>
                  <p class="text-[12.5px] text-slate-600 m-0">Thuê xe tự lái &amp; có tài • Hội An, Đà Nẵng</p>
                  <p class="text-[12px] text-brand-primary font-semibold m-0 mt-0.5">Hotline: 0971.778.044</p>
                </div>
              </div>

              <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-50 min-h-[260px]">
                <iframe
                  title="Fanpage Phú Nhân Travel"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61593811702112&tabs=timeline&width=500&height=300&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  class="w-full h-[290px] border-0"
                  scrolling="no"
                  loading="lazy"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                </iframe>
              </div>

              <a href="https://www.facebook.com/profile.php?id=61593811702112" target="_blank" rel="noopener noreferrer"
                class="w-full h-10 rounded-lg bg-[#1877F2] hover:bg-[#1465cc] text-white font-semibold text-[13px] flex items-center justify-center gap-2 transition">
                <i class="fa-brands fa-facebook"></i> Theo dõi &amp; Nhắn tin qua Fanpage
              </a>
            </div>
          </div>

          <!-- Cột phải: Google Map Hội An, Đà Nẵng -->
          <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-brand-primary text-white flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 font-bold text-[14px]">
                <i class="fa-solid fa-map-location-dot text-lg text-brand-accent"></i>
                <span>Bản đồ Phú Nhân Travel</span>
              </div>
              <a href="https://www.google.com/maps/search/?api=1&query=H%E1%BB%99i+An,+%C4%90%C3%A0+N%E1%BA%B5ng,+Vi%E1%BB%87t+Nam" target="_blank" rel="noopener noreferrer"
                class="text-[12px] font-semibold bg-brand-accent text-brand-dark px-3 py-1 rounded-full hover:bg-amber-400 transition whitespace-nowrap">
                Chỉ đường
              </a>
            </div>
            <div class="w-full flex-1 min-h-[340px] bg-slate-100">
              <iframe
                title="Bản đồ Phú Nhân Travel Hội An Đà Nẵng"
                src="https://maps.google.com/maps?q=H%E1%BB%99i%20An,%20%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full min-h-[360px] border-0"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
            <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 text-[13px] text-slate-700 flex flex-wrap items-center justify-between gap-2">
              <span><i class="fa-solid fa-location-dot text-brand-sale mr-1.5"></i> <strong>Địa chỉ:</strong> Hội An, Đà Nẵng</span>
              <span><i class="fa-solid fa-phone text-brand-primary mr-1.5"></i> <strong>0971.778.044</strong></span>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =================================================================
       [footer] CHÂN TRANG CHUẨN FLATSOME
       ================================================================= -->
  <footer class="bg-brand-dark text-slate-200 pt-9 pb-5 mt-4 w-full">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-7 border-b border-white/15">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <div class="w-11 h-11 rounded-lg bg-white p-1 flex items-center justify-center overflow-hidden flex-shrink-0">
              <img data-drive-id="1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ"
                src="https://drive.google.com/thumbnail?id=1Rd8ZZmZihGMetEOuJTsu-mkgZIm-WXeJ&sz=w200"
                alt="Phú Nhân Travel" class="w-full h-full object-contain">
            </div>
            <div>
              <h3 class="text-[15px] font-extrabold text-white uppercase m-0">Phú Nhân Travel</h3>
              <p class="text-[12px] text-brand-accent m-0">phunhantravel.com</p>
            </div>
          </div>
          <p class="text-[13px] text-slate-300 leading-relaxed m-0">
            Dịch vụ cho thuê xe tự lái, xe điện VinFast, xe có tài xế 4 – 29 chỗ, xe Limousine và đưa đón sân bay Đà Nẵng – Hội An uy tín, chuyên nghiệp.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-[13.5px] font-bold uppercase text-white mb-3 pb-1 border-b border-brand-accent inline-block">Danh mục dịch vụ</h4>
          <ul class="space-y-2 text-[13px] list-none m-0 p-0">
            <li><a href="#thue-xe-4-cho" onclick="scrollToSection('thue-xe-4-cho'); return false;" class="hover:text-brand-accent transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#thue-xe-5-cho" onclick="scrollToSection('thue-xe-5-cho'); return false;" class="hover:text-brand-accent transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#thue-xe-7-cho" onclick="scrollToSection('thue-xe-7-cho'); return false;" class="hover:text-brand-accent transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#thue-xe-dien" onclick="scrollToSection('thue-xe-dien'); return false;" class="hover:text-brand-accent transition">Thuê xe điện VinFast</a></li>
            <li><a href="#thue-xe-co-tai" onclick="scrollToSection('thue-xe-co-tai'); return false;" class="hover:text-brand-accent transition">Thuê xe có tài xế (4 – 29 chỗ)</a></li>
          </ul>
        </div>

        <!-- Cột 3: Tuyến điểm nổi bật -->
        <div>
          <h4 class="text-[13.5px] font-bold uppercase text-white mb-3 pb-1 border-b border-brand-accent inline-block">Tuyến điểm phổ biến</h4>
          <ul class="space-y-2 text-[13px] list-none m-0 p-0">
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-san-bay'); return false;" class="hover:text-brand-accent transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-hoi-an'); return false;" class="hover:text-brand-accent transition">Hội An – Cù Lao Chàm</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-ba-na'); return false;" class="hover:text-brand-accent transition">Bà Nà Hills – Núi Thần Tài</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-hue'); return false;" class="hover:text-brand-accent transition">Huế – Lăng Cô</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="openProductById('td-thang'); return false;" class="hover:text-brand-accent transition">Thuê xe theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h4 class="text-[13.5px] font-bold uppercase text-white mb-3 pb-1 border-b border-brand-accent inline-block">Thông tin liên hệ</h4>
          <ul class="space-y-2.5 text-[13px] list-none m-0 p-0 text-slate-300">
            <li class="flex items-start gap-2"><i class="fa-solid fa-location-dot text-brand-accent mt-1"></i><span>Địa chỉ: Hội An, Đà Nẵng</span></li>
            <li class="flex items-start gap-2"><i class="fa-solid fa-phone text-brand-accent mt-1"></i><span>Hotline / Zalo: <a href="tel:0971778044" class="font-bold text-white hover:text-brand-accent">0971.778.044</a></span></li>
            <li class="flex items-start gap-2"><i class="fa-solid fa-globe text-brand-accent mt-1"></i><span>Website: phunhantravel.com</span></li>
            <li class="flex items-start gap-2"><i class="fa-brands fa-facebook text-brand-accent mt-1"></i><a href="https://www.facebook.com/profile.php?id=61593811702112" target="_blank" rel="noopener noreferrer" class="hover:text-brand-accent">Fanpage Phú Nhân Travel</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-4 text-center text-[12px] text-slate-400">
        © 2026 <strong class="text-slate-200">Phú Nhân Travel (phunhantravel.com)</strong>. Thiết kế chuẩn giao diện Flatsome UX Builder.
      </div>
    </div>
  </footer>

  <!-- =================================================================
       CÁC NÚT LIÊN HỆ NỔI: ZALO, FACEBOOK, HOTLINE
       ================================================================= -->
  <div class="floating-contact-bar" aria-label="Liên hệ nhanh">
    <!-- Zalo -->
    <a href="https://zalo.me/0971778044" target="_blank" rel="noopener noreferrer" class="fc-btn bg-[#0068FF]" aria-label="Chat Zalo 0971.778.044">
      <span class="fc-label">Chat Zalo: 0971.778.044</span>
      <span class="text-[12px] font-extrabold tracking-tight leading-none">Zalo</span>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/profile.php?id=61593811702112" target="_blank" rel="noopener noreferrer" class="fc-btn bg-[#1877F2]" aria-label="Fanpage Facebook Phú Nhân Travel">
      <span class="fc-label">Fanpage Phú Nhân Travel</span>
      <i class="fa-brands fa-facebook-f text-lg"></i>
    </a>

    <!-- Hotline -->
    <a href="tel:0971778044" class="fc-btn fc-pulse bg-[#e11d48]" aria-label="Gọi Hotline 0971.778.044">
      <span class="fc-label">Gọi ngay: 0971.778.044</span>
      <i class="fa-solid fa-phone text-lg fc-phone-icon"></i>
    </a>
  </div>

  <!-- =================================================================
       DRAWER GIỎ HÀNG (CART)
       ================================================================= -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden">
    <aside id="cartPanel" class="absolute right-0 top-0 h-full w-full max-w-[380px] bg-white shadow-2xl flex flex-col transform translate-x-full transition-transform duration-250">
      <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
        <h3 class="text-[15px] font-bold uppercase m-0"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ hàng đặt xe</h3>
        <button type="button" id="closeCartBtn" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center hover:bg-white/25" aria-label="Đóng giỏ hàng">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
      <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-[14px]">
          <span class="font-semibold text-slate-700">Tạm tính:</span>
          <span id="cartTotalPrice" class="text-[16px] font-extrabold text-brand-sale">0₫</span>
        </div>
        <button type="button" onclick="checkoutCart()" class="w-full h-10 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-brand-dark font-bold text-[13px] uppercase transition">
          Xác nhận yêu cầu đặt xe
        </button>
        <a href="tel:0971778044" class="w-full h-9 rounded-lg border border-brand-primary text-brand-primary hover:bg-brand-soft font-semibold text-[12.5px] flex items-center justify-center gap-1.5 transition">
          <i class="fa-solid fa-phone"></i> Gọi tư vấn: 0971.778.044
        </a>
      </div>
    </aside>
  </div>

  <!-- =================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM / ĐẶT XE
       ================================================================= -->
  <div id="productModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeProductModal()" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center" aria-label="Đóng chi tiết">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="productModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =================================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
       ================================================================= -->
  <div id="articleModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeArticleModal()" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center" aria-label="Đóng bài viết">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="articleModalContent" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- Toast thông báo (thay thế hoàn toàn alert()) -->
  <div id="toastBox" class="fixed top-4 left-1/2 -translate-x-1/2 z-[60] hidden max-w-[92vw] px-4 py-2.5 rounded-xl bg-slate-900 text-white text-[13px] font-medium shadow-xl items-center gap-2"></div>

  <!-- =================================================================
       JAVASCRIPT: DỮ LIỆU THẬT, SLIDER 3 GIÂY, GIỎ HÀNG & TÌM KIẾM
       ================================================================= -->
  <script>
    // Cấu hình đường dẫn ảnh Google Drive kèm cơ chế dự phòng đa tầng
    function getDriveImgUrl(id, size = 800) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
    }

    function attachDriveFallback(imgEl) {
      if (!imgEl || imgEl.dataset.fallbackBound) return;
      imgEl.dataset.fallbackBound = '1';
      imgEl.addEventListener('error', function () {
        const id = this.dataset.driveId;
        const step = parseInt(this.dataset.retryStep || '0', 10);
        if (id && step === 0) {
          this.dataset.retryStep = '1';
          this.src = `https://lh3.googleusercontent.com/d/${id}`;
        } else if (id && step === 1) {
          this.dataset.retryStep = '2';
          this.src = `https://drive.google.com/uc?export=view&id=${id}`;
        } else {
          const altText = encodeURIComponent((this.alt || 'Phu Nhan Travel').slice(0, 26));
          this.src = `https://placehold.co/600x450/0b4f8c/ffffff?text=${altText}`;
        }
      });
    }

    // Định dạng tiền tệ VNĐ
    function formatVND(num) {
      return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    // Tính % giảm giá giống Flatsome
    function calcDiscount(regular, sale) {
      if (!regular || regular <= sale) return 0;
      return Math.round(((regular - sale) / regular) * 100);
    }

    // =================================================================
    // DỮ LIỆU TOÀN BỘ 26 XE & DỊCH VỤ (ĐÚNG TÊN & LINK ẢNH GOOGLE DRIVE)
    // =================================================================
    const PRODUCTS = [
      // --- Thuê xe 4 chỗ tự lái ---
      {
        id: 'xe-vios-2021',
        name: 'XE VIOS 2021 AT',
        category: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        regularPrice: 750000,
        salePrice: 600000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Số tự động (AT) • 4–5 chỗ • Tiết kiệm xăng • Điều hòa lạnh sâu • Hỗ trợ giao xe tận nơi Hội An – Đà Nẵng.'
      },
      {
        id: 'xe-cerato-2020',
        name: 'XE KIA CERATO 2020 AT',
        category: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        regularPrice: 950000,
        salePrice: 800000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Số tự động (AT) • Sedan thể thao rộng rãi • Màn hình giải trí, camera lùi • Nội thất sạch đẹp như mới.'
      },
      {
        id: 'xe-mazda3-2019',
        name: 'XE MAZDA 3 2019',
        category: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        regularPrice: 950000,
        salePrice: 790000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Số tự động • Kiểu dáng trẻ trung sang trọng • Cửa sổ trời, cảm biến an toàn • Phù hợp công tác & du lịch.'
      },
      {
        id: 'xe-elantra-2020',
        name: 'XE ELANTRA 2020 AT',
        category: '4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        regularPrice: 950000,
        salePrice: 800000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Số tự động (AT) • Vận hành êm ái • Cốp rộng chứa vali thoải mái • Kiểm tra bảo dưỡng định kỳ đầy đủ.'
      },

      // --- Thuê xe 5 chỗ tự lái ---
      {
        id: 'xe-peugeot-3008',
        name: 'XE PEUGEOT 3008 2020',
        category: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        regularPrice: 1350000,
        salePrice: 1100000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'SUV 5 chỗ châu Âu • Số tự động • Nội thất i-Cockpit cao cấp • Cách âm vượt trội cho hành trình dài.'
      },
      {
        id: 'xe-cx5-2021',
        name: 'XE CX5 2021',
        category: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        regularPrice: 1200000,
        salePrice: 1000000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Crossover 5 chỗ gầm cao • Số tự động • Khoang hành khách rộng thoáng • Lý tưởng đi đèo Hải Vân, Bà Nà.'
      },
      {
        id: 'xe-cx3-2023',
        name: 'XE MAZDA CX-3 2023',
        category: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        regularPrice: 1050000,
        salePrice: 890000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Xe đời mới 2023 • Số tự động • Gọn gàng linh hoạt phố cổ Hội An • Tiết kiệm nhiên liệu tối ưu.'
      },
      {
        id: 'xe-sonet-2023',
        name: 'XE KIA SONET 2023',
        category: '5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        regularPrice: 950000,
        salePrice: 800000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Gầm cao cỡ nhỏ đời 2023 • Số tự động • Trang bị Apple CarPlay / Android Auto • Dễ lái cho gia đình nhỏ.'
      },

      // --- Thuê xe 7 chỗ tự lái ---
      {
        id: 'xe-sedona-2019',
        name: 'XE SEDONA 2019',
        category: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        regularPrice: 1500000,
        salePrice: 1200000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'MPV 7 chỗ hạng sang • Cửa lùa điện tiện lợi • 3 hàng ghế rộng rãi • Phù hợp gia đình đông & hành lý lớn.'
      },
      {
        id: 'xe-xpander-2022',
        name: 'XE XPANDER 2022 AT',
        category: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        regularPrice: 1050000,
        salePrice: 850000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'Số tự động (AT) • MPV quốc dân siêu tiết kiệm xăng • Vận hành ổn định trên mọi cung đường miền Trung.'
      },
      {
        id: 'xe-carnival-2022',
        name: 'XE CARNIVAL 2022',
        category: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        regularPrice: 2200000,
        salePrice: 1850000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'SUV đô thị 7 chỗ VIP đời mới • Ghế da thương gia, cửa lùa tự động • Trải nghiệm êm ái đẳng cấp.'
      },
      {
        id: 'xe-sorento-2021',
        name: 'XE KIA SORENTO 2021',
        category: '7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        regularPrice: 1450000,
        salePrice: 1200000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai'],
        specs: 'SUV 7 chỗ mạnh mẽ • Số tự động • Camera 360, hỗ trợ lái an toàn • Phù hợp du lịch gia đình dài ngày.'
      },

      // --- Thuê xe điện VinFast ---
      {
        id: 'vinfast-vf5',
        name: 'Vinfast VF5',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        regularPrice: 750000,
        salePrice: 600000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai', 'xe-dien'],
        specs: 'Xe điện 5 chỗ năng động • Số tự động • Tiết kiệm tối đa chi phí nhiên liệu • Bàn giao pin đầy sẵn sàng lăn bánh.'
      },
      {
        id: 'vinfast-vf6',
        name: 'Vinfast VF6',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        regularPrice: 1050000,
        salePrice: 890000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai', 'xe-dien'],
        specs: 'SUV điện hạng B thời thượng • Màn hình lớn hiện đại • Vận hành mượt mà không tiếng ồn động cơ.'
      },
      {
        id: 'vinfast-vf7',
        name: 'Vinfast VF7',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        regularPrice: 1350000,
        salePrice: 1100000,
        unit: '/ngày',
        tags: ['so-san-tu-dong', 'tu-lai', 'xe-dien'],
        specs: 'Crossover điện hạng C cao cấp • Thiết kế tương lai ấn tượng • Quãng đường di chuyển dài, thoải mái vi vu.'
      },

      // --- Thuê xe có tài xế ---
      {
        id: 'dv-tai-4',
        name: 'Thuê xe 4 chỗ có tài',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        regularPrice: 1200000,
        salePrice: 950000,
        unit: '/ngày',
        tags: ['co-tai'],
        specs: 'Xe sedan đời mới kèm tài xế bản địa vui vẻ, rành đường Hội An – Đà Nẵng – Huế • Đúng giờ, lịch sự.'
      },
      {
        id: 'dv-tai-7',
        name: 'Thuê xe 7 chỗ có tài',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        regularPrice: 1350000,
        salePrice: 1100000,
        unit: '/ngày',
        tags: ['co-tai'],
        specs: 'Phục vụ gia đình/nhóm 4–6 khách • Xe rộng rãi sạch thơm • Đưa đón tận nơi khách sạn, resort, sân bay.'
      },
      {
        id: 'dv-tai-16',
        name: 'Thuê xe 16 chỗ',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        regularPrice: 1800000,
        salePrice: 1500000,
        unit: '/ngày',
        tags: ['co-tai'],
        specs: 'Ford Transit / Hyundai Solati đời mới • Điều hòa mát sâu • Phù hợp đoàn công ty, gia đình đông người.'
      },
      {
        id: 'dv-tai-29',
        name: 'Thuê xe 29 chỗ',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        regularPrice: 2800000,
        salePrice: 2300000,
        unit: '/ngày',
        tags: ['co-tai'],
        specs: 'Xe du lịch 29 chỗ đời mới • Khoang hành lý lớn • Tài xế chuyên tuyến miền Trung an toàn tuyệt đối.'
      },
      {
        id: 'dv-limo',
        name: 'Thuê xe Limousine cao cấp',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        regularPrice: 2900000,
        salePrice: 2450000,
        unit: '/ngày',
        tags: ['co-tai'],
        specs: 'Dcar Limousine VIP ghế massage bọc da, wifi tốc độ cao, cổng sạc USB riêng • Đẳng cấp tiếp đón đối tác.'
      },

      // --- Dịch vụ & Tuyến điểm ---
      {
        id: 'td-san-bay',
        name: 'Đưa đón sân bay Đà Nẵng',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        regularPrice: 350000,
        salePrice: 250000,
        unit: '/chiều',
        tags: ['tuyen-diem'],
        specs: 'Theo dõi sát giờ hạ cánh thực tế • Đón sảnh sân bay đi trung tâm Đà Nẵng hoặc phố cổ Hội An • Giá trọn gói.'
      },
      {
        id: 'td-hoi-an',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        regularPrice: 450000,
        salePrice: 350000,
        unit: '/chiều',
        tags: ['tuyen-diem'],
        specs: 'Đưa đón thẳng bến cảng Cửa Đại đi Cù Lao Chàm & tham quan Phố cổ Hội An • Tư vấn hỗ trợ vé cano.'
      },
      {
        id: 'td-ba-na',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        regularPrice: 400000,
        salePrice: 300000,
        unit: '/chiều',
        tags: ['tuyen-diem'],
        specs: 'Xe riêng không ghép khách • Hỗ trợ chờ 2 chiều khứ hồi cả ngày thoải mái check-in Cầu Vàng & suối khoáng.'
      },
      {
        id: 'td-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        regularPrice: 1300000,
        salePrice: 1050000,
        unit: '/chiều',
        tags: ['tuyen-diem'],
        specs: 'Hành trình qua đèo Hải Vân – vịnh Lăng Cô – đầm Lập An – Đại Nội Huế • Có dừng chụp ảnh miễn phí.'
      },
      {
        id: 'td-cuoi-hoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        regularPrice: 1200000,
        salePrice: 950000,
        unit: '/gói',
        tags: ['tuyen-diem'],
        specs: 'Xe hoa sang trọng kèm đoàn xe 7–16–29 chỗ rước dâu đồng bộ • Hỗ trợ trang trí hoa tươi theo yêu cầu.'
      },
      {
        id: 'td-thang',
        name: 'Thuê xe theo tháng',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        regularPrice: 15500000,
        salePrice: 13500000,
        unit: '/tháng',
        tags: ['tuyen-diem'],
        specs: 'Hợp đồng dài hạn linh hoạt cho chuyên gia, doanh nghiệp, gia đình • Bao bảo dưỡng định kỳ & hỗ trợ đổi xe.'
      }
    ];

    // Dữ liệu bài viết / Tin tức trang chủ
    const ARTICLES = [
      {
        id: 'news-1',
        title: 'Kinh nghiệm thuê xe tự lái tại Hội An – Đà Nẵng không mất phụ phí',
        date: '15/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Bỏ túi những lưu ý quan trọng về giấy tờ cần chuẩn bị, kiểm tra ngoại thất, mức xăng và giới hạn km khi thuê xe tự lái...',
        content: 'Khi thuê xe tự lái tại Hội An và Đà Nẵng, bạn nên chuẩn bị sẵn CCCD gắn chip, bằng lái xe B1/B2 còn hạn và đặt xe sớm trước 1–2 ngày để giữ mẫu xe ưng ý. Trước khi nhận xe, hãy quay video 1 vòng kiểm tra ngoại thất, lốp, đèn và mức nhiên liệu thực tế. Tại Phú Nhân Travel (phunhantravel.com), hợp đồng luôn minh bạch rõ ràng mọi điều khoản, giao xe tận nơi miễn phí nội thành Hội An và hỗ trợ khách 24/7 qua Hotline/Zalo 0971.778.044.'
      },
      {
        id: 'news-2',
        title: 'Nên thuê xe điện VinFast VF5, VF6 hay VF7 khi du lịch miền Trung?',
        date: '10/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'So sánh nhanh chi phí sạc, không gian nội thất và quãng đường di chuyển giữa VF5, VF6 và VF7 cho chuyến đi Đà Nẵng – Hội An...',
        content: 'Hệ thống trạm sạc VinFast phủ rộng khắp Đà Nẵng và Hội An khiến xe điện trở thành lựa chọn siêu tiết kiệm. VF5 phù hợp cặp đôi hoặc nhóm nhỏ chạy phố; VF6 cân bằng hoàn hảo giữa không gian và công nghệ cho gia đình 4 người; còn VF7 mang đến khoang nội thất rộng thoáng cùng cảm giác lái mạnh mẽ cho cả hành trình đi Huế – Lăng Cô.'
      },
      {
        id: 'news-3',
        title: 'Lịch trình tham quan Hội An – Cù Lao Chàm – Bà Nà Hills trong 2 ngày',
        date: '04/12/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Gợi ý cung đường thuận tiện nhất bằng xe riêng có tài xế giúp bạn tham quan trọn vẹn các điểm hot mà không mệt mỏi...',
        content: 'Ngày 1: Đón sân bay Đà Nẵng về cảng Cửa Đại đi Cù Lao Chàm, chiều dạo phố cổ Hội An lung linh đèn lồng và thưởng thức cao lầu, cơm gà. Ngày 2: Khởi hành sớm đi Bà Nà Hills check-in Cầu Vàng, Làng Pháp, chiều về tắm biển Mỹ Khê và tiễn sân bay. Thuê xe riêng trọn gói tại Phú Nhân Travel giúp cả gia đình chủ động thời gian tối đa.'
      },
      {
        id: 'news-4',
        title: 'Bảng so sánh thuê xe có tài xế và tự lái: Giải pháp nào tiết kiệm hơn?',
        date: '28/11/2026',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        excerpt: 'Tùy theo số lượng thành viên, lịch trình di chuyển và nhu cầu nghỉ ngơi để lựa chọn phương án thuê xe tối ưu nhất...',
        content: 'Nếu bạn đi nhóm nhỏ thích tự do dừng đỗ linh hoạt, thuê xe tự lái sẽ cực kỳ kinh tế. Ngược lại, nếu đi cùng người lớn tuổi, trẻ nhỏ, đoàn 7–29 người hoặc muốn khám phá đường đèo Hải Vân – Huế mà không phải lo đường xá và bãi đậu, thuê xe có tài xế hoặc Limousine trọn gói sẽ an toàn, thảnh thơi hơn hẳn.'
      }
    ];

    // Tạo thẻ sản phẩm chuẩn Flatsome (badge % góc trái trên, chữ nhỏ không tràn, 2 cột mobile)
    function createProductCardHTML(item) {
      const discount = calcDiscount(item.regularPrice, item.salePrice);
      const imgUrl = getDriveImgUrl(item.driveId, 700);
      return `
        <article class="product-card" data-product-id="${item.id}">
          <div class="product-img-wrap cursor-pointer" onclick="openProductById('${item.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              data-drive-id="${item.driveId}"
              src="${imgUrl}"
              alt="${item.name}"
              loading="lazy">
          </div>
          <div class="product-body">
            <h3 class="product-title cursor-pointer" onclick="openProductById('${item.id}')">${item.name}</h3>
            <div class="mt-auto pt-1 flex flex-wrap items-baseline gap-x-1 gap-y-0.5 leading-snug">
              <span class="price-regular">${formatVND(item.regularPrice)}</span>
              <span class="price-sale">${formatVND(item.salePrice)}</span>
              <span class="price-unit">${item.unit}</span>
            </div>
            <div class="mt-2.5 flex items-center gap-1.5">
              <button
                type="button"
                onclick="addToCart('${item.id}')"
                class="flex-1 h-8 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11.5px] sm:text-[12px] font-semibold transition px-2 whitespace-nowrap overflow-hidden">
                Đặt xe
              </button>
              <button
                type="button"
                onclick="openProductById('${item.id}')"
                aria-label="Xem chi tiết ${item.name}"
                class="w-8 h-8 rounded-lg border border-slate-200 hover:bg-brand-soft text-brand-primary flex items-center justify-center flex-shrink-0 transition">
                <i class="fa-regular fa-eye text-xs"></i>
              </button>
            </div>
          </div>
        </article>
      `;
    }

    // Render toàn bộ danh mục sản phẩm và tin tức
    function renderAllSections() {
      const mapping = {
        '4-cho': 'grid-4-cho',
        '5-cho': 'grid-5-cho',
        '7-cho': 'grid-7-cho',
        'xe-dien': 'grid-xe-dien',
        'co-tai': 'grid-co-tai',
        'tuyen-diem': 'grid-tuyen-diem'
      };

      Object.keys(mapping).forEach((cat) => {
        const container = document.getElementById(mapping[cat]);
        if (!container) return;
        const list = PRODUCTS.filter((p) => p.category === cat);
        container.innerHTML = list.map(createProductCardHTML).join('');
      });

      const newsGrid = document.getElementById('grid-news');
      if (newsGrid) {
        newsGrid.innerHTML = ARTICLES.map((art) => `
          <article class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col cursor-pointer" onclick="openArticle('${art.id}')">
            <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
              <img data-drive-id="${art.driveId}" src="${getDriveImgUrl(art.driveId, 700)}" alt="${art.title}" class="w-full h-full object-cover hover:scale-105 transition duration-300" loading="lazy">
            </div>
            <div class="p-3.5 flex flex-col flex-1">
              <span class="text-[11px] text-slate-400 font-medium mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</span>
              <h3 class="text-[13.5px] font-bold text-slate-800 leading-snug mb-1.5 hover:text-brand-primary transition m-0">${art.title}</h3>
              <p class="text-[12.5px] text-slate-600 leading-relaxed m-0 flex-1">${art.excerpt}</p>
              <span class="text-[12px] font-semibold text-brand-primary mt-2.5 inline-flex items-center gap-1">Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i></span>
            </div>
          </article>
        `).join('');
      }

      // Gắn cơ chế fallback ảnh Drive cho toàn bộ hình trên trang
      document.querySelectorAll('img[data-drive-id]').forEach(attachDriveFallback);
    }

    // =================================================================
    // BANNER SLIDER TỰ TRƯỢT 3 GIÂY
    // =================================================================
    let currentBannerIndex = 0;
    let bannerTimer = null;

    function updateBannerDisplay() {
      const slides = document.querySelectorAll('#heroSlider .hero-slide');
      const dots = document.querySelectorAll('.banner-dot');
      slides.forEach((s, idx) => {
        s.classList.toggle('active', idx === currentBannerIndex);
      });
      dots.forEach((d, idx) => {
        if (idx === currentBannerIndex) {
          d.classList.add('w-6', 'bg-brand-accent');
          d.classList.remove('w-2', 'bg-white/60');
        } else {
          d.classList.remove('w-6', 'bg-brand-accent');
          d.classList.add('w-2', 'bg-white/60');
        }
      });
    }

    function nextBanner() {
      const slides = document.querySelectorAll('#heroSlider .hero-slide');
      currentBannerIndex = (currentBannerIndex + 1) % slides.length;
      updateBannerDisplay();
      restartBannerTimer();
    }

    function prevBanner() {
      const slides = document.querySelectorAll('#heroSlider .hero-slide');
      currentBannerIndex = (currentBannerIndex - 1 + slides.length) % slides.length;
      updateBannerDisplay();
      restartBannerTimer();
    }

    function goToBanner(idx) {
      currentBannerIndex = idx;
      updateBannerDisplay();
      restartBannerTimer();
    }

    function restartBannerTimer() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        const slides = document.querySelectorAll('#heroSlider .hero-slide');
        currentBannerIndex = (currentBannerIndex + 1) % slides.length;
        updateBannerDisplay();
      }, 3000); // Tự trượt đúng 3 giây
    }

    // Hỗ trợ vuốt ngang banner trên điện thoại
    function initBannerSwipe() {
      const sliderEl = document.getElementById('heroSlider');
      if (!sliderEl) return;
      let startX = 0;
      sliderEl.addEventListener('touchstart', (e) => {
        startX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - startX;
        if (Math.abs(diff) > 45) {
          if (diff < 0) nextBanner();
          else prevBanner();
        }
      }, { passive: true });
    }

    // =================================================================
    // TÌM KIẾM & LỌC DANH MỤC
    // =================================================================
    function handleSearchSubmit(e) {
      e.preventDefault();
      const raw = (document.getElementById('headerSearchInput').value || '').trim();
      if (!raw) {
        clearSearchFilter();
        return;
      }
      const q = raw.toLowerCase();
      const matched = PRODUCTS.filter((p) =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.specs.toLowerCase().includes(q)
      );
      showFilterResults(`Kết quả tìm kiếm cho "${raw}" (${matched.length})`, matched);
    }

    function filterByTag(tag, title) {
      const matched = PRODUCTS.filter((p) => p.tags && p.tags.includes(tag));
      showFilterResults(`${title} (${matched.length} dòng xe)`, matched);
    }

    function showFilterResults(title, list) {
      const section = document.getElementById('ket-qua-loc');
      const titleEl = document.getElementById('filterResultTitle');
      const gridEl = document.getElementById('filterResultGrid');
      titleEl.textContent = title;
      if (list.length === 0) {
        gridEl.innerHTML = `<p class="col-span-full text-center text-slate-500 py-8 text-[13.5px]">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0971.778.044</strong> để được tư vấn nhanh.</p>`;
      } else {
        gridEl.innerHTML = list.map(createProductCardHTML).join('');
        gridEl.querySelectorAll('img[data-drive-id]').forEach(attachDriveFallback);
      }
      section.classList.remove('hidden');
      scrollToSection('ket-qua-loc');
    }

    function clearSearchFilter() {
      document.getElementById('headerSearchInput').value = '';
      document.getElementById('ket-qua-loc').classList.add('hidden');
    }

    // =================================================================
    // GIỎ HÀNG (CART)
    // =================================================================
    let cart = [];

    function saveCart() {
      try {
        localStorage.setItem('phunhan_cart', JSON.stringify(cart));
      } catch (err) { /* ignore storage errors */ }
    }

    function loadCart() {
      try {
        const raw = localStorage.getItem('phunhan_cart');
        if (raw) cart = JSON.parse(raw);
      } catch (err) {
        cart = [];
      }
    }

    function addToCart(productId) {
      const item = PRODUCTS.find((p) => p.id === productId);
      if (!item) return;
      const existing = cart.find((c) => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ id: item.id, qty: 1 });
      }
      saveCart();
      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ hàng`);
    }

    function updateCartQty(productId, delta) {
      const existing = cart.find((c) => c.id === productId);
      if (!existing) return;
      existing.qty += delta;
      if (existing.qty <= 0) {
        cart = cart.filter((c) => c.id !== productId);
      }
      saveCart();
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const container = document.getElementById('cartItemsContainer');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalCount = cart.reduce((sum, c) => sum + c.qty, 0);
      badge.textContent = totalCount;

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-slate-500 text-[13px]">
            <i class="fa-solid fa-car text-3xl text-slate-300 mb-2"></i>
            <p class="m-0">Giỏ hàng đặt xe của bạn đang trống.</p>
          </div>`;
        totalEl.textContent = '0₫';
        return;
      }

      let grandTotal = 0;
      container.innerHTML = cart.map((c) => {
        const prod = PRODUCTS.find((p) => p.id === c.id);
        if (!prod) return '';
        const lineTotal = prod.salePrice * c.qty;
        grandTotal += lineTotal;
        return `
          <div class="flex gap-3 p-2.5 rounded-xl border border-slate-200 bg-white items-center">
            <img data-drive-id="${prod.driveId}" src="${getDriveImgUrl(prod.driveId, 240)}" alt="${prod.name}"
              class="w-16 h-14 object-cover rounded-lg flex-shrink-0 bg-slate-100">
            <div class="flex-1 min-w-0">
              <p class="text-[12.5px] font-bold text-slate-800 m-0 leading-snug break-words">${prod.name}</p>
              <p class="text-[12px] font-semibold text-brand-sale m-0 mt-0.5">${formatVND(prod.salePrice)} <span class="text-slate-400 font-normal">${prod.unit}</span></p>
              <div class="flex items-center gap-2 mt-1.5">
                <button type="button" onclick="updateCartQty('${prod.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs flex items-center justify-center hover:bg-slate-100">−</button>
                <span class="text-xs font-bold w-5 text-center">${c.qty}</span>
                <button type="button" onclick="updateCartQty('${prod.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs flex items-center justify-center hover:bg-slate-100">+</button>
              </div>
            </div>
            <button type="button" onclick="updateCartQty('${prod.id}', -999)" class="text-slate-400 hover:text-brand-sale p-1" aria-label="Xóa">
              <i class="fa-regular fa-trash-can text-sm"></i>
            </button>
          </div>`;
      }).join('');

      container.querySelectorAll('img[data-drive-id]').forEach(attachDriveFallback);
      totalEl.textContent = formatVND(grandTotal);
    }

    function openCart() {
      const overlay = document.getElementById('cartOverlay');
      const panel = document.getElementById('cartPanel');
      overlay.classList.remove('hidden');
      requestAnimationFrame(() => panel.classList.remove('translate-x-full'));
    }

    function closeCart() {
      const overlay = document.getElementById('cartOverlay');
      const panel = document.getElementById('cartPanel');
      panel.classList.add('translate-x-full');
      setTimeout(() => overlay.classList.add('hidden'), 220);
    }

    function checkoutCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 dòng xe hoặc dịch vụ!');
        return;
      }
      const names = cart.map((c) => {
        const p = PRODUCTS.find((x) => x.id === c.id);
        return p ? `${p.name} (x${c.qty})` : '';
      }).filter(Boolean).join(', ');

      closeCart();
      const noteEl = document.getElementById('qNote');
      if (noteEl) noteEl.value = `Tôi muốn đặt: ${names}.`;
      scrollToSection('bao-gia');
      showToast('Đã chuyển danh sách xe vào form báo giá!');
    }

    // =================================================================
    // MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT
    // =================================================================
    function openProductById(id) {
      const item = PRODUCTS.find((p) => p.id === id);
      if (!item) return;
      const discount = calcDiscount(item.regularPrice, item.salePrice);
      const modal = document.getElementById('productModal');
      const content = document.getElementById('productModalContent');

      content.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden bg-slate-100 aspect-[4/3]">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img data-drive-id="${item.driveId}" src="${getDriveImgUrl(item.driveId, 900)}" alt="${item.name}" class="w-full h-full object-cover">
          </div>
          <div class="space-y-3 pr-5">
            <span class="text-[11px] uppercase font-bold text-brand-primary">${item.categoryLabel}</span>
            <h3 class="text-[18px] font-extrabold text-slate-900 m-0 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-[13px] text-slate-400 line-through">${formatVND(item.regularPrice)}</span>
              <span class="text-[20px] font-extrabold text-brand-sale">${formatVND(item.salePrice)}</span>
              <span class="text-[12px] text-slate-500">${item.unit}</span>
            </div>
            <p class="text-[13px] text-slate-600 leading-relaxed m-0">${item.specs}</p>
            <div class="text-[12.5px] bg-brand-soft border border-slate-200 rounded-lg p-3 text-slate-700 space-y-1">
              <p class="m-0"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i> Giao nhận xe tận nơi tại Hội An &amp; Đà Nẵng</p>
              <p class="m-0"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i> Hợp đồng rõ ràng, hỗ trợ 24/7</p>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); closeProductModal(); openCart();"
                class="flex-1 h-10 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-[13px] transition">
                Thêm vào giỏ đặt xe
              </button>
              <a href="https://zalo.me/0971778044" target="_blank" rel="noopener noreferrer"
                class="h-10 px-4 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white font-bold text-[13px] inline-flex items-center justify-center transition">
                Zalo tư vấn
              </a>
            </div>
          </div>
        </div>
      `;
      content.querySelectorAll('img[data-drive-id]').forEach(attachDriveFallback);
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('productModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticle(id) {
      const art = ARTICLES.find((a) => a.id === id);
      if (!art) return;
      const modal = document.getElementById('articleModal');
      const content = document.getElementById('articleModalContent');
      content.innerHTML = `
        <div class="space-y-3 pr-4">
          <span class="text-[12px] text-slate-400 font-medium"><i class="fa-regular fa-calendar mr-1"></i>${art.date} • Phú Nhân Travel</span>
          <h3 class="text-[18px] sm:text-[21px] font-extrabold text-brand-primary m-0 leading-snug">${art.title}</h3>
          <div class="rounded-xl overflow-hidden aspect-[16/9] bg-slate-100">
            <img data-drive-id="${art.driveId}" src="${getDriveImgUrl(art.driveId, 900)}" alt="${art.title}" class="w-full h-full object-cover">
          </div>
          <p class="text-[14px] text-slate-700 leading-relaxed m-0">${art.content}</p>
          <div class="pt-2 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-[13px]">
            <span class="text-slate-600">Cần tư vấn đặt xe? Gọi/Zalo <strong>0971.778.044</strong></span>
            <button type="button" onclick="closeArticleModal(); scrollToSection('bao-gia');" class="px-4 py-1.5 rounded-lg bg-brand-accent text-brand-dark font-bold text-xs">Nhận báo giá</button>
          </div>
        </div>
      `;
      content.querySelectorAll('img[data-drive-id]').forEach(attachDriveFallback);
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('articleModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =================================================================
    // FORM BÁO GIÁ & TIỆN ÍCH
    // =================================================================
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      const service = document.getElementById('qService').value;
      const date = document.getElementById('qDate').value;
      const box = document.getElementById('quoteSuccessBox');

      box.innerHTML = `Cảm ơn <strong>${name}</strong>! Yêu cầu <strong>${service}</strong>${date ? ` (ngày ${date})` : ''} với SĐT <strong>${phone}</strong> đã được ghi nhận. Phú Nhân Travel sẽ liên hệ sớm nhất hoặc bạn có thể gọi trực tiếp <strong>0971.778.044</strong>.`;
      box.classList.remove('hidden');
      showToast('Đã gửi yêu cầu báo giá thành công!');
      e.target.reset();
    }

    function scrollToSection(id) {
      const el = document.getElementById(id);
      if (!el) return;
      const headerHeight = document.getElementById('siteHeader')?.offsetHeight || 90;
      const y = el.getBoundingClientRect().top + window.pageYOffset - headerHeight - 8;
      window.scrollTo({ top: Math.max(0, y), behavior: 'smooth' });
    }

    function showToast(msg) {
      const toast = document.getElementById('toastBox');
      toast.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-400"></i><span>${msg}</span>`;
      toast.classList.remove('hidden');
      toast.classList.add('flex');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
        toast.classList.remove('flex');
      }, 2800);
    }

    // Mobile Menu Drawer
    function openMobileMenu() {
      const overlay = document.getElementById('mobileMenuOverlay');
      const panel = document.getElementById('mobileMenuPanel');
      overlay.classList.remove('hidden');
      requestAnimationFrame(() => {
        overlay.classList.remove('opacity-0');
        panel.classList.remove('-translate-x-full');
      });
    }

    function closeMobileMenu() {
      const overlay = document.getElementById('mobileMenuOverlay');
      const panel = document.getElementById('mobileMenuPanel');
      overlay.classList.add('opacity-0');
      panel.classList.add('-translate-x-full');
      setTimeout(() => overlay.classList.add('hidden'), 220);
    }

    function toggleMobileSub(subId, btn) {
      const sub = document.getElementById(subId);
      const icon = btn.querySelector('i');
      if (!sub) return;
      sub.classList.toggle('hidden');
      if (icon) icon.classList.toggle('rotate-180');
    }

    // Khởi tạo toàn trang sau khi tải xong
    window.addEventListener('DOMContentLoaded', () => {
      renderAllSections();
      loadCart();
      updateCartUI();
      restartBannerTimer();
      initBannerSwipe();

      // Sự kiện Header / Drawer
      document.getElementById('mobileMenuOpenBtn').addEventListener('click', openMobileMenu);
      document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileMenuOverlay').addEventListener('click', (e) => {
        if (e.target.id === 'mobileMenuOverlay') closeMobileMenu();
      });

      document.querySelectorAll('.mobile-nav-link').forEach((link) => {
        link.addEventListener('click', (e) => {
          const href = link.getAttribute('href');
          if (href && href.startsWith('#')) {
            e.preventDefault();
            closeMobileMenu();
            scrollToSection(href.slice(1));
          }
        });
      });

      document.getElementById('openCartBtn').addEventListener('click', openCart);
      document.getElementById('closeCartBtn').addEventListener('click', closeCart);
      document.getElementById('cartOverlay').addEventListener('click', (e) => {
        if (e.target.id === 'cartOverlay') closeCart();
      });

      document.getElementById('productModal').addEventListener('click', (e) => {
        if (e.target.id === 'productModal') closeProductModal();
      });
      document.getElementById('articleModal').addEventListener('click', (e) => {
        if (e.target.id === 'articleModal') closeArticleModal();
      });

      // Fallback cho logo & banner đã sẵn trong DOM
      document.querySelectorAll('img[data-drive-id]').forEach(attachDriveFallback);
    });
  </script>
</body>
</html>
