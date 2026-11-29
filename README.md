<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CKH.COM | Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH - Cơ Khí Dân Dụng Đà Nẵng</title>
  <meta name="description" content="Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH - Chuyên gia công cơ khí dân dụng, cửa cổng sắt nghệ thuật, mái che, nhà thép tiền chế, cầu thang, lan can, hàng rào tại Đà Nẵng. Hotline: 0905.190.039." />

  <!-- Ảnh thumbnail logo hiển thị khi chia sẻ link trang web qua Zalo, Facebook -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="ckh.com" />
  <meta property="og:url" content="https://ckh.com/" />
  <meta property="og:title" content="Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH - Cơ Khí Đà Nẵng" />
  <meta property="og:description" content="Thiết kế, gia công và thi công Cửa cổng sắt nghệ thuật, Mái che, Nhà khung thép tiền chế, Cầu thang, Lan can, Hàng rào & Cơ khí theo yêu cầu tại Đà Nẵng. ĐT: 0905.190.039" />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz&sz=w1000" />
  <link rel="icon" href="https://drive.google.com/thumbnail?id=1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz&sz=w256" type="image/png" />

  <!-- Font chữ Inter chuẩn hiện đại & Tailwind CSS -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* ==========================================================================
       BẢNG MÀU THƯƠNG HIỆU CKH (Đồng bộ màu logo - Dễ dàng chỉnh trên Flatsome)
       ========================================================================== */
    :root {
      --ckh-primary: #0f3a66;       /* Xanh thép công nghiệp chủ đạo */
      --ckh-primary-dark: #092644;  /* Xanh đậm dùng cho thanh menu / hover */
      --ckh-primary-soft: #eef4fa;  /* Nền xanh nhạt nhẹ nhàng */
      --ckh-accent: #d94e1f;        /* Cam đỏ nổi bật cho giá & giảm giá % */
      --ckh-accent-hover: #b83d14;
      --ckh-text: #1e293b;
      --ckh-muted: #64748b;
      --ckh-border: #e2e8f0;
      --ckh-bg: #f8fafc;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      max-width: 100%;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--ckh-text);
      background-color: #ffffff;
      overflow-x: hidden;
      max-width: 100%;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện: Mobile gọn gàng, Máy tính chuẩn 95% chiều rộng màn hình */
    .ckh-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 640px) {
      .ckh-container {
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    @media (min-width: 1024px) {
      .ckh-container {
        width: 95%;
        max-width: 95%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Tối ưu thanh danh mục máy tính: không bao giờ xuống dòng trong 1 tên danh mục */
    .desktop-nav-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 2px 4px;
      margin: 0;
      padding: 4px 0;
      list-style: none;
    }

    .desktop-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      white-space: nowrap;
      font-size: clamp(11px, 0.86vw, 12.5px);
      font-weight: 600;
      color: #ffffff;
      padding: 7px 7px;
      border-radius: 6px;
      transition: background-color 0.2s ease, color 0.2s ease;
      text-decoration: none;
      line-height: 1.2;
    }

    @media (min-width: 1360px) {
      .desktop-nav-link {
        padding: 8px 9px;
      }
    }

    .desktop-nav-link:hover,
    .desktop-nav-link.active {
      background-color: rgba(255, 255, 255, 0.16);
      color: #ffffff;
    }

    /* Menu thả xuống (Dropdown) gọn đẹp kiểu Flatsome */
    .desktop-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 265px;
      background: #ffffff;
      border: 1px solid var(--ckh-border);
      border-top: 3px solid var(--ckh-accent);
      border-radius: 0 0 10px 10px;
      box-shadow: 0 14px 30px rgba(15, 58, 102, 0.14);
      padding: 6px 0;
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      z-index: 60;
    }

    .desktop-nav-item:hover .desktop-dropdown,
    .desktop-nav-item:focus-within .desktop-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Đảm bảo dropdown các mục bên phải không tràn viền phải màn hình */
    .desktop-nav-item.dropdown-align-right .desktop-dropdown {
      left: auto;
      right: 0;
    }

    .desktop-dropdown a {
      display: block;
      padding: 9px 14px;
      font-size: 13px;
      font-weight: 500;
      color: var(--ckh-text);
      text-decoration: none;
      line-height: 1.4;
      transition: background-color 0.15s ease, color 0.15s ease, padding-left 0.15s ease;
    }

    .desktop-dropdown a:hover {
      background-color: var(--ckh-primary-soft);
      color: var(--ckh-primary);
      padding-left: 18px;
    }

    /* Banner tự trượt: 2 slide có chiều cao tuyệt đối bằng nhau, chữ luôn nằm gọn trong khung */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background-color: var(--ckh-primary-dark);
    }

    .hero-slides-grid {
      display: grid;
      grid-template-columns: 1fr;
    }

    .hero-slide {
      grid-area: 1 / 1;
      position: relative;
      width: 100%;
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
      transition: opacity 0.65s ease;
      display: flex;
      align-items: center;
      overflow: hidden;
    }

    .hero-slide.is-active {
      opacity: 1;
      visibility: visible;
      pointer-events: auto;
      z-index: 2;
    }

    /* Khoảng cách an toàn từ viền banner vào nội dung chữ & ảnh */
    .hero-slide-inner {
      position: relative;
      z-index: 3;
      width: 100%;
      padding: 28px 42px 44px 42px;
    }

    @media (min-width: 640px) {
      .hero-slide-inner {
        padding: 36px 64px 48px 64px;
      }
    }

    @media (min-width: 1024px) {
      .hero-slide-inner {
        padding: 46px 76px 52px 76px;
      }
    }

    /* Tiêu đề từng khối danh mục Flatsome */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border-bottom: 2px solid var(--ckh-border);
      padding-bottom: 10px;
      margin-bottom: 18px;
      position: relative;
    }

    .flatsome-section-title::after {
      content: "";
      position: absolute;
      bottom: -2px;
      left: 0;
      width: 72px;
      height: 2px;
      background-color: var(--ckh-accent);
    }

    /* Thẻ sản phẩm Flatsome đơn giản, tinh gọn, tên sản phẩm không bị cắt mất chữ */
    .product-card {
      background: #ffffff;
      border: 1px solid var(--ckh-border);
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
    }

    .product-card:hover {
      box-shadow: 0 10px 24px rgba(15, 58, 102, 0.1);
      border-color: #cbd5e1;
      transform: translateY(-2px);
    }

    .product-img-box {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #f1f5f9;
      overflow: hidden;
    }

    .product-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.4s ease;
      display: block;
    }

    .product-card:hover .product-img-box img {
      transform: scale(1.04);
    }

    /* Nhãn giảm giá % góc trên bên trái đúng chuẩn Flatsome */
    .sale-badge-tl {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: var(--ckh-accent);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      padding: 3px 7px;
      border-radius: 6px;
      line-height: 1.2;
      box-shadow: 0 2px 6px rgba(217, 78, 31, 0.3);
    }

    /* Ẩn thanh cuộn nhưng vẫn cho phép vuốt ngang mượt ở danh mục nhanh trên điện thoại */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(217, 78, 31, 0.5); }
      70% { box-shadow: 0 0 0 11px rgba(217, 78, 31, 0); }
      100% { box-shadow: 0 0 0 0 rgba(217, 78, 31, 0); }
    }

    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       HEADER 2 HÀNG CHUẨN FLATSOME
       - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (không có nút Gọi ngay)
       - Hàng dưới: Danh mục trang web 1 hàng gọn đẹp trên máy tính
       ======================================================================== -->
  <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- Hàng trên: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="ckh-container py-2.5 sm:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 sm:gap-3 min-w-0">
          <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 flex-shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2.5 min-w-0 group" title="Trang chủ CKH.COM">
            <img
              id="ckhLogoImg"
              src="https://drive.google.com/thumbnail?id=1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz&sz=w400"
              data-drive-id="1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz"
              alt="Logo Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH"
              class="h-9 sm:h-10 w-auto max-w-[120px] sm:max-w-[140px] object-contain rounded-md flex-shrink-0"
              onerror="handleDriveImageError(this, 'LOGO CKH')"
            />
            <div class="hidden sm:block leading-tight min-w-0">
              <div class="text-xs md:text-sm font-extrabold tracking-tight" style="color: var(--ckh-primary);">CÔNG TY CỔ PHẦN CKH</div>
              <div class="text-[11px] text-slate-500 font-medium">Cơ Khí Dân Dụng &amp; Kết Cấu Thép Đà Nẵng</div>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở hàng trên -->
        <div class="flex-1 max-w-md mx-1 sm:mx-3 relative">
          <form id="headerSearchForm" class="flex items-center w-full bg-slate-100 border border-slate-200 rounded-lg overflow-hidden focus-within:border-[#0f3a66] focus-within:bg-white transition">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm cửa cổng, mái che, cầu thang..."
              class="w-full bg-transparent px-3 py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none min-w-0"
              autocomplete="off"
            />
            <button type="submit" aria-label="Tìm kiếm sản phẩm" class="px-3 py-2 text-white flex-shrink-0 transition hover:opacity-90" style="background-color: var(--ckh-primary);">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </button>
          </form>

          <!-- Gợi ý kết quả tìm kiếm nhanh -->
          <div id="searchResultsDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Nút Giỏ hàng ở hàng trên -->
        <div class="flex items-center flex-shrink-0">
          <button id="openCartBtn" type="button" class="relative inline-flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-800 transition" aria-label="Mở giỏ hàng">
            <svg class="w-5 h-5" style="color: var(--ckh-primary);" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
            <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white rounded-full" style="background-color: var(--ckh-accent);">0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Hàng dưới: Thanh danh mục trên máy tính (chữ nhỏ gọn, viết liền 1 dòng, không ngắt chữ) -->
    <nav class="hidden lg:block w-full" style="background-color: var(--ckh-primary);" aria-label="Danh mục chính">
      <div class="ckh-container">
        <ul class="desktop-nav-list">
          <li class="desktop-nav-item">
            <a href="#trang-chu" class="desktop-nav-link active">Trang chủ</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#gioi-thieu" class="desktop-nav-link">Giới thiệu</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#cat-cua-cong" class="desktop-nav-link">
              <span>Cửa &amp; Cổng Cơ Khí</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-cua-cong" onclick="highlightCategory('cua-cong')">Cửa cổng sắt nghệ thuật</a>
              <a href="#cat-cua-cong" onclick="highlightCategory('cua-cong')">Cửa đi sắt hộp, cửa kính khung thép</a>
              <a href="#cat-cua-cong" onclick="highlightCategory('cua-cong')">Cửa cuốn, cửa kéo</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#cat-mai-che" class="desktop-nav-link">
              <span>Mái Che &amp; Khung Nhà Xưởng</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-mai-che" onclick="highlightCategory('mai-che')">Mái hiên, mái vòm, mái bạt kéo</a>
              <a href="#cat-mai-che" onclick="highlightCategory('mai-che')">Mái tôn chống nóng, mái kính lấy sáng khung sắt/thép</a>
              <a href="#cat-mai-che" onclick="highlightCategory('mai-che')">Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#cat-cau-thang" class="desktop-nav-link">
              <span>Cầu Thang &amp; Lan Can</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-cau-thang" onclick="highlightCategory('cau-thang')">Cầu thang sắt thoát hiểm, cầu thang xương cá</a>
              <a href="#cat-cau-thang" onclick="highlightCategory('cau-thang')">Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#cat-hang-rao" class="desktop-nav-link">
              <span>Hàng Rào &amp; Khung Bảo Vệ</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-hang-rao" onclick="highlightCategory('hang-rao')">Hàng rào sắt chống trộm, hàng rào nghệ thuật</a>
              <a href="#cat-hang-rao" onclick="highlightCategory('hang-rao')">Khung bảo vệ cửa sổ, chuồng cọp ban công</a>
            </div>
          </li>
          <li class="desktop-nav-item dropdown-align-right">
            <a href="#cat-theo-yeu-cau" class="desktop-nav-link">
              <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-theo-yeu-cau" onclick="highlightCategory('theo-yeu-cau')">Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp</a>
              <a href="#cat-theo-yeu-cau" onclick="highlightCategory('theo-yeu-cau')">Các hạng mục cơ khí đặc thù khác theo bản vẽ kiến trúc sư/khách hàng</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#cong-trinh" class="desktop-nav-link">Công trình</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#bao-gia" class="desktop-nav-link">Báo giá</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn nhanh gọn gàng trên điện thoại (hiển thị đẹp dưới Header) -->
    <div class="lg:hidden border-t border-slate-100 bg-slate-50">
      <div class="ckh-container py-2 flex items-center gap-1.5 overflow-x-auto no-scrollbar">
        <a href="#cat-cua-cong" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Cửa &amp; Cổng</a>
        <a href="#cat-mai-che" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Mái Che &amp; Nhà Xưởng</a>
        <a href="#cat-cau-thang" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Cầu Thang &amp; Lan Can</a>
        <a href="#cat-hang-rao" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Hàng Rào &amp; Bảo Vệ</a>
        <a href="#cat-theo-yeu-cau" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Gia Công Theo Yêu Cầu</a>
        <a href="#cong-trinh" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Công trình</a>
        <a href="#bao-gia" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Báo giá</a>
        <a href="#tin-tuc" class="flex-shrink-0 text-[11px] font-semibold px-2.5 py-1.5 rounded-md bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66]">Tin tức</a>
      </div>
    </div>
  </header>

  <!-- ========================================================================
       MENU DI ĐỘNG (DRAWER CHUẨN FLATSOME)
       ======================================================================== -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-200" style="background-color: var(--ckh-primary);">
      <div class="flex items-center gap-2 text-white">
        <span class="font-bold text-sm">DANH MỤC CKH.COM</span>
      </div>
      <button id="closeMobileMenuBtn" type="button" aria-label="Đóng danh mục" class="p-1.5 rounded-lg text-white hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2 px-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">Giới thiệu</a>

      <!-- Accordion 1 -->
      <div class="border-b border-slate-100 pb-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-1')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100 text-left">
          <span>Cửa &amp; Cổng Cơ Khí</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-1" class="hidden pl-5 pr-2 pb-2 space-y-1 text-xs text-slate-600">
          <a href="#cat-cua-cong" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Cửa cổng sắt nghệ thuật</a>
          <a href="#cat-cua-cong" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Cửa đi sắt hộp, cửa kính khung thép</a>
          <a href="#cat-cua-cong" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Cửa cuốn, cửa kéo</a>
        </div>
      </div>

      <!-- Accordion 2 -->
      <div class="border-b border-slate-100 pb-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-2')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100 text-left">
          <span>Mái Che &amp; Khung Nhà Xưởng</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-2" class="hidden pl-5 pr-2 pb-2 space-y-1 text-xs text-slate-600">
          <a href="#cat-mai-che" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Mái hiên, mái vòm, mái bạt kéo</a>
          <a href="#cat-mai-che" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Mái tôn chống nóng, mái kính lấy sáng khung sắt/thép</a>
          <a href="#cat-mai-che" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ</a>
        </div>
      </div>

      <!-- Accordion 3 -->
      <div class="border-b border-slate-100 pb-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-3')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100 text-left">
          <span>Cầu Thang &amp; Lan Can</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-3" class="hidden pl-5 pr-2 pb-2 space-y-1 text-xs text-slate-600">
          <a href="#cat-cau-thang" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Cầu thang sắt thoát hiểm, cầu thang xương cá</a>
          <a href="#cat-cau-thang" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox</a>
        </div>
      </div>

      <!-- Accordion 4 -->
      <div class="border-b border-slate-100 pb-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-4')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100 text-left">
          <span>Hàng Rào &amp; Khung Bảo Vệ</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-4" class="hidden pl-5 pr-2 pb-2 space-y-1 text-xs text-slate-600">
          <a href="#cat-hang-rao" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Hàng rào sắt chống trộm, hàng rào nghệ thuật</a>
          <a href="#cat-hang-rao" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Khung bảo vệ cửa sổ, chuồng cọp ban công</a>
        </div>
      </div>

      <!-- Accordion 5 -->
      <div class="border-b border-slate-100 pb-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-5')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100 text-left">
          <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-5" class="hidden pl-5 pr-2 pb-2 space-y-1 text-xs text-slate-600">
          <a href="#cat-theo-yeu-cau" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp</a>
          <a href="#cat-theo-yeu-cau" onclick="closeMobileMenu()" class="block py-1.5 hover:text-[#0f3a66]">• Các hạng mục cơ khí đặc thù khác theo bản vẽ</a>
        </div>
      </div>

      <a href="#cong-trinh" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">Công trình</a>
      <a href="#bao-gia" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">Báo giá</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">Liên hệ</a>
    </div>

    <div class="p-3.5 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
      <div class="font-bold text-slate-800">Hotline / Zalo: 0905.190.039</div>
      <div>53 Trung Lương 15, P. Hòa Xuân, TP. Đà Nẵng</div>
    </div>
  </aside>

  <!-- ========================================================================
       NỘI DUNG CHÍNH TRANG CHỦ (CẤU TRÚC SECTION ĐƠN GIẢN CHUẨN UX BUILDER)
       ======================================================================== -->
  <main id="trang-chu" class="w-full">

    <!-- 1. BANNER SLIDER 2 ẢNH TỰ TRƯỢT CHUYÊN NGHIỆP (KÍCH THƯỚC BẰNG NHAU, CHỮ NẰM TRỌN TRONG KHUNG) -->
    <section class="ckh-container pt-3 sm:pt-4 pb-6">
      <div id="heroSlider" class="hero-slider-wrapper shadow-md" aria-label="Banner giới thiệu CKH">
        <div class="hero-slides-grid">
          <!-- Banner 1 -->
          <div class="hero-slide is-active" data-slide="0">
            <img
              src="https://drive.google.com/thumbnail?id=1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz&sz=w1400"
              data-drive-id="1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz"
              alt="Gia công cửa cổng sắt nghệ thuật CKH Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'CKH CƠ KHÍ ĐÀ NẴNG')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#092644]/95 via-[#0f3a66]/85 to-[#092644]/55"></div>

            <div class="hero-slide-inner">
              <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 lg:gap-8 items-center">
                <div class="lg:col-span-7 text-white space-y-2.5 sm:space-y-3.5">
                  <div class="text-[11px] sm:text-xs font-semibold uppercase tracking-wider text-amber-300">
                    Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH
                  </div>
                  <h1 class="text-lg sm:text-2xl lg:text-4xl font-extrabold leading-snug text-white break-words">
                    Thiết Kế &amp; Thi Công Cơ Khí Dân Dụng Trọn Gói Tại Đà Nẵng
                  </h1>
                  <p class="text-xs sm:text-sm lg:text-base text-slate-200 leading-relaxed max-w-xl">
                    Chuyên cửa cổng sắt nghệ thuật, cửa đi sắt hộp, cầu thang, lan can và hàng rào bảo vệ. Gia công trực tiếp tại xưởng — đúng độ dày vật liệu, thẩm mỹ sắc nét, bảo hành dài hạn.
                  </p>
                  <div class="pt-1 flex flex-wrap items-center gap-2.5">
                    <a href="#form-bao-gia" class="inline-flex items-center justify-center px-4 sm:px-5 py-2 sm:py-2.5 rounded-lg text-xs sm:text-sm font-bold text-white shadow transition hover:opacity-95" style="background-color: var(--ckh-accent);">
                      Nhận Báo Giá Miễn Phí
                    </a>
                    <a href="#cat-cua-cong" class="inline-flex items-center justify-center px-4 sm:px-5 py-2 sm:py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-white border border-white/50 hover:bg-white/15 transition">
                      Xem Sản Phẩm
                    </a>
                  </div>
                </div>
                <div class="hidden lg:block lg:col-span-5">
                  <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[16/10] bg-slate-900/40">
                    <img
                      src="https://drive.google.com/thumbnail?id=1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz&sz=w900"
                      data-drive-id="1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz"
                      alt="Mẫu cửa cổng sắt nghệ thuật CKH"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'CỬA CỔNG SẮT CKH')"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Banner 2 -->
          <div class="hero-slide" data-slide="1">
            <img
              src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w1400"
              data-drive-id="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX"
              alt="Thi công nhà thép tiền chế và mái che tại Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'NHÀ THÉP TIỀN CHẾ CKH')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#092644]/95 via-[#0f3a66]/85 to-[#092644]/55"></div>

            <div class="hero-slide-inner">
              <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 lg:gap-8 items-center">
                <div class="lg:col-span-7 text-white space-y-2.5 sm:space-y-3.5">
                  <div class="text-[11px] sm:text-xs font-semibold uppercase tracking-wider text-amber-300">
                    Giải Pháp Kết Cấu Thép &amp; Mái Che Hiện Đại — CKH.COM
                  </div>
                  <h2 class="text-lg sm:text-2xl lg:text-4xl font-extrabold leading-snug text-white break-words">
                    Thi Công Nhà Thép Tiền Chế, Mái Tôn Chống Nóng &amp; Mái Kính
                  </h2>
                  <p class="text-xs sm:text-sm lg:text-base text-slate-200 leading-relaxed max-w-xl">
                    Đội ngũ kỹ sư và thợ cơ khí lành nghề trực tiếp khảo sát tại Đà Nẵng. Tối ưu chi phí đầu tư cho nhà hàng, quán cafe, nhà phố và gia công nội thất sắt theo bản vẽ.
                  </p>
                  <div class="pt-1 flex flex-wrap items-center gap-2.5">
                    <a href="#cong-trinh" class="inline-flex items-center justify-center px-4 sm:px-5 py-2 sm:py-2.5 rounded-lg text-xs sm:text-sm font-bold text-white shadow transition hover:opacity-95" style="background-color: var(--ckh-accent);">
                      Xem Công Trình Đà Nẵng
                    </a>
                    <a href="#bao-gia" class="inline-flex items-center justify-center px-4 sm:px-5 py-2 sm:py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-white border border-white/50 hover:bg-white/15 transition">
                      Bảng Báo Giá 2026
                    </a>
                  </div>
                </div>
                <div class="hidden lg:block lg:col-span-5">
                  <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-[16/10] bg-slate-900/40">
                    <img
                      src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w900"
                      data-drive-id="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX"
                      alt="Nhà thép tiền chế quán cafe nhà hàng Đà Nẵng"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'NHÀ THÉP TIỀN CHẾ')"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút chuyển slide trái / phải (gọn sát viền nhưng không che chữ) -->
        <button id="prevSlideBtn" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
        </button>
        <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </button>

        <!-- Chấm điều hướng banner -->
        <div class="absolute bottom-3 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
          <button type="button" class="slider-dot w-6 h-2 rounded-full bg-white transition-all" data-dot="0" aria-label="Chọn banner 1"></button>
          <button type="button" class="slider-dot w-2.5 h-2 rounded-full bg-white/50 transition-all" data-dot="1" aria-label="Chọn banner 2"></button>
        </div>
      </div>
    </section>

    <!-- 2. GIỚI THIỆU NGẮN GỌN CHUẨN PHONG CÁCH CƠ KHÍ LÊ NGỌC / FLATSOME -->
    <section id="gioi-thieu" class="py-8 bg-slate-50 border-y border-slate-200/80">
      <div class="ckh-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-6 space-y-3">
            <h2 class="text-lg sm:text-2xl font-extrabold uppercase tracking-tight" style="color: var(--ckh-primary);">
              Về Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH
            </h2>
            <p class="text-sm text-slate-600 leading-relaxed">
              <strong>CKH (ckh.com)</strong> là đơn vị uy tín hàng đầu tại Đà Nẵng chuyên thiết kế, gia công và lắp đặt các hạng mục cơ khí dân dụng, sắt mỹ thuật, cửa cổng sắt hộp, mái tôn chống nóng, nhà khung thép tiền chế, cầu thang, lan can và sản phẩm cơ khí theo bản vẽ kiến trúc.
            </p>
            <p class="text-sm text-slate-600 leading-relaxed">
              Với xưởng sản xuất trực tiếp cùng đội ngũ thợ cơ khí tay nghề cao, chúng tôi cam kết vật tư đúng chủng loại, đường hàn sắc nét, sơn chống gỉ bền màu với khí hậu ven biển miền Trung và tiến độ thi công nhanh chóng.
            </p>
          </div>
          <div class="lg:col-span-6 grid grid-cols-2 gap-3 sm:gap-4">
            <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
              <div class="text-base sm:text-lg font-extrabold mb-1" style="color: var(--ckh-primary);">Xưởng Sản Xuất Trực Tiếp</div>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">Giá gốc tại xưởng không qua trung gian, tối ưu ngân sách cho mọi công trình.</p>
            </div>
            <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
              <div class="text-base sm:text-lg font-extrabold mb-1" style="color: var(--ckh-primary);">Vật Tư Chuẩn Độ Dày</div>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">Sử dụng sắt thép mạ kẽm, inox, kính cường lực chính hãng theo đúng hợp đồng.</p>
            </div>
            <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
              <div class="text-base sm:text-lg font-extrabold mb-1" style="color: var(--ckh-primary);">Khảo Sát Tận Nơi</div>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">Đo đạc thực tế, tư vấn phương án kỹ thuật và lên báo giá chi tiết miễn phí tại Đà Nẵng.</p>
            </div>
            <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
              <div class="text-base sm:text-lg font-extrabold mb-1" style="color: var(--ckh-primary);">Bảo Hành Dài Hạn</div>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">Chế độ bảo hành kết cấu và bảo trì sơn phủ chu đáo sau bàn giao công trình.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. CÁC KHỐI DANH MỤC SẢN PHẨM (2 CỘT TRÊN ĐIỆN THOẠI, 4 CỘT TRÊN MÁY TÍNH) -->
    <div id="productCatalogRoot" class="py-6 space-y-10">
      <!-- Nội dung các danh mục sản phẩm được render tự động từ dữ liệu chuẩn bên dưới -->
    </div>

    <!-- 4. BẢNG BÁO GIÁ THAM KHẢO TẠI ĐÀ NẴNG -->
    <section id="bao-gia" class="py-10 bg-slate-50 border-y border-slate-200">
      <div class="ckh-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--ckh-primary);">
            Bảng Báo Giá Gia Công Cơ Khí Tham Khảo Tại Đà Nẵng
          </h2>
          <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold hover:underline flex-shrink-0" style="color: var(--ckh-accent);">
            Nhận báo giá chi tiết &rarr;
          </a>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="text-white" style="background-color: var(--ckh-primary);">
                  <th class="py-3 px-3 sm:px-4 font-semibold">STT</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Hạng Mục Thi Công Cơ Khí</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Quy Cách Vật Tư Tiêu Chuẩn</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn Giá Ưu Đãi</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-slate-700">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">01</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Cửa cổng sắt nghệ thuật / CNC</td>
                  <td class="py-3 px-3 sm:px-4">Khung sắt hộp 40x80 dày 1.4–1.8mm, hoa văn uốn/cắt CNC, sơn tĩnh điện</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 1.450.000₫/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">02</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Cửa đi sắt hộp, cửa kính khung thép</td>
                  <td class="py-3 px-3 sm:px-4">Sắt hộp mạ kẽm 30x60 / 40x80 dày 1.4mm, kính cường lực 8–10mm</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 1.050.000₫/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">03</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Cửa cuốn khe thoáng / Cửa kéo Đài Loan</td>
                  <td class="py-3 px-3 sm:px-4">Nan nhôm hợp kim 6063 hoặc lá tôn mạ màu dày 0.6–0.8mm</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 680.000₫/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">04</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Mái tôn chống nóng / Mái hiên / Mái kính</td>
                  <td class="py-3 px-3 sm:px-4">Xà gồ thép hộp mạ kẽm, tôn cách nhiệt PU 3 lớp hoặc kính cường lực 10mm</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 390.000₫/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">05</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Thi công nhà khung thép tiền chế</td>
                  <td class="py-3 px-3 sm:px-4">Khung thép hình I/H, kèo thép hộp chịu lực, sơn 2 lớp chống gỉ</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 1.350.000₫/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">06</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Cầu thang xương cá, thoát hiểm &amp; Lan can</td>
                  <td class="py-3 px-3 sm:px-4">Thép bản mã 8–10mm, tay vịn inox/gỗ hoặc sắt mỹ thuật uốn cao cấp</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 850.000₫/md</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-medium">07</td>
                  <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Hàng rào sắt &amp; Khung bảo vệ cửa sổ</td>
                  <td class="py-3 px-3 sm:px-4">Sắt hộp vuông 16x16 / 20x20 dày 1.2–1.4mm, sơn chống gỉ hoàn thiện</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold whitespace-nowrap" style="color: var(--ckh-accent);">Từ 420.000₫/m²</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-500">
            * Lưu ý: Đơn giá thực tế phụ thuộc vào khối lượng m², bản vẽ chi tiết và loại vật liệu khách hàng lựa chọn. Gọi trực tiếp <strong>0905.190.039</strong> để được kỹ thuật CKH khảo sát miễn phí tận nơi tại Đà Nẵng.
          </div>
        </div>
      </div>
    </section>

    <!-- 5. CÁC DỰ ÁN CÔNG TRÌNH TIÊU BIỂU TẠI ĐÀ NẴNG -->
    <section id="cong-trinh" class="py-10">
      <div class="ckh-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--ckh-primary);">
            Công Trình Dự Án Tiêu Biểu Tại Đà Nẵng
          </h2>
          <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold hover:underline flex-shrink-0" style="color: var(--ckh-accent);">
            Tư vấn dự án &rarr;
          </a>
        </div>

        <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
          <!-- Render tự động 4 dự án thực tế tại Đà Nẵng -->
        </div>
      </div>
    </section>

    <!-- 6. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
    <section id="tin-tuc" class="py-10 bg-slate-50 border-y border-slate-200">
      <div class="ckh-container">
        <div class="flatsome-section-title flex-wrap">
          <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--ckh-primary);">
            Tin Tức &amp; Kiến Thức Cơ Khí
          </h2>
          <!-- Danh mục lọc các bài viết ngay trên trang chủ -->
          <div id="articleCategoryTabs" class="flex flex-wrap items-center gap-1.5">
            <button type="button" data-article-cat="all" class="article-cat-btn px-3 py-1 rounded-md text-xs font-semibold text-white transition" style="background-color: var(--ckh-primary);">Tất cả</button>
            <button type="button" data-article-cat="tu-van" class="article-cat-btn px-3 py-1 rounded-md text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66] transition">Tư vấn kỹ thuật</button>
            <button type="button" data-article-cat="thi-cong" class="article-cat-btn px-3 py-1 rounded-md text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66] transition">Kinh nghiệm thi công</button>
            <button type="button" data-article-cat="bao-gia" class="article-cat-btn px-3 py-1 rounded-md text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-[#0f3a66] transition">Báo giá mới nhất</button>
          </div>
        </div>

        <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
          <!-- Render tự động các bài viết với ảnh Google Drive thực tế -->
        </div>
      </div>
    </section>

    <!-- 7. FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ -->
    <section id="form-bao-gia" class="py-10">
      <div class="ckh-container">
        <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-white grid grid-cols-1 lg:grid-cols-12">
          <!-- Cột thông tin cam kết -->
          <div class="lg:col-span-5 p-6 sm:p-8 text-white flex flex-col justify-between space-y-6" style="background: linear-gradient(135deg, var(--ckh-primary) 0%, var(--ckh-primary-dark) 100%);">
            <div class="space-y-3">
              <div class="text-xs font-semibold uppercase tracking-wider text-amber-300">Hỗ trợ nhanh trong 15 phút</div>
              <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">
                Gửi Yêu Cầu Tư Vấn &amp; Báo Giá Miễn Phí
              </h2>
              <p class="text-sm text-slate-200 leading-relaxed">
                Quý khách cần báo giá làm cửa cổng sắt, mái che, nhà thép tiền chế, cầu thang hay gia công cơ khí theo bản vẽ tại Đà Nẵng? Hãy điền thông tin bên cạnh, kỹ thuật viên CKH sẽ gọi lại tư vấn chi tiết.
              </p>
            </div>

            <div class="space-y-3 text-sm border-t border-white/15 pt-5">
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-amber-300">Địa chỉ:</span>
                <span>53 Trung Lương 15, Phường Hòa Xuân, TP Đà Nẵng</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-amber-300">Hotline:</span>
                <a href="tel:0905190039" class="font-bold hover:underline">0905.190.039</a>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-amber-300">Website:</span>
                <span>ckh.com</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-amber-300">Giờ làm việc:</span>
                <span>07:30 – 18:00 (Thứ 2 – Chủ Nhật)</span>
              </div>
            </div>
          </div>

          <!-- Cột Form nhập liệu -->
          <div class="lg:col-span-7 p-6 sm:p-8">
            <form id="quoteRequestForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qName" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">Họ và tên <span class="text-red-600">*</span></label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của anh/chị" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-[#0f3a66]" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">Số điện thoại / Zalo <span class="text-red-600">*</span></label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0905 xxx xxx" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-[#0f3a66]" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qCategory" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">Hạng mục quan tâm</label>
                  <select id="qCategory" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm bg-white focus:outline-none focus:border-[#0f3a66]">
                    <option value="Cửa & Cổng Cơ Khí">Cửa &amp; Cổng Cơ Khí</option>
                    <option value="Mái Che & Khung Nhà Xưởng">Mái Che &amp; Khung Nhà Xưởng</option>
                    <option value="Cầu Thang & Lan Can">Cầu Thang &amp; Lan Can</option>
                    <option value="Hàng Rào & Khung Bảo Vệ">Hàng Rào &amp; Khung Bảo Vệ</option>
                    <option value="Cơ Khí Dân Dụng Theo Yêu Cầu">Cơ Khí Dân Dụng Theo Yêu Cầu</option>
                    <option value="Nhà Thép Tiền Chế Đà Nẵng">Thi Công Nhà Thép Tiền Chế</option>
                  </select>
                </div>
                <div>
                  <label for="qLocation" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">Khu vực thi công</label>
                  <input id="qLocation" type="text" placeholder="VD: Hòa Xuân, Hải Châu, Sơn Trà..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-[#0f3a66]" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">Mô tả kích thước / Yêu cầu chi tiết</label>
                <textarea id="qNote" rows="3" placeholder="Nhập diện tích dự kiến (m²), mẫu mong muốn hoặc thời gian cần khảo sát..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-[#0f3a66]"></textarea>
              </div>

              <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
                <button type="submit" class="w-full sm:w-auto px-6 py-3 rounded-lg text-sm font-bold text-white shadow transition hover:opacity-95" style="background-color: var(--ckh-accent);">
                  Gửi Yêu Cầu Báo Giá Ngay
                </button>
                <span class="text-xs text-slate-500">Hoặc gọi trực tiếp: <strong class="text-slate-800">0905.190.039</strong></span>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- 8. BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK HIỂN THỊ TRỰC TIẾP TRÊN TRANG CHỦ -->
    <section id="lien-he" class="py-10 bg-slate-50 border-t border-slate-200">
      <div class="ckh-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--ckh-primary);">
            Bản Đồ Chỉ Đường &amp; Fanpage CKH Đà Nẵng
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Bản đồ Google Maps tại 53 Trung Lương 15, P. Hòa Xuân, TP Đà Nẵng -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2 bg-white">
              <div class="text-xs sm:text-sm font-bold text-slate-800">
                53 Trung Lương 15, Phường Hòa Xuân, TP Đà Nẵng
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=53+Trung+Luong+15+Hoa+Xuan+Cam+Le+Da+Nang"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold hover:underline flex-shrink-0"
                style="color: var(--ckh-primary);"
              >
                Mở Google Maps &rarr;
              </a>
            </div>
            <div class="flex-1 min-h-[280px] sm:min-h-[340px] w-full bg-slate-100">
              <iframe
                title="Bản đồ Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH - 53 Trung Lương 15, Hòa Xuân, Đà Nẵng"
                src="https://maps.google.com/maps?q=53%20Trung%20L%C6%B0%C6%A1ng%2015,%20H%C3%B2a%20Xu%C3%A2n,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full min-h-[280px] sm:min-h-[340px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Khung Fanpage Facebook trực tiếp trên trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col justify-between">
            <div>
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-36 sm:h-40 bg-slate-800 overflow-hidden">
                <img
                  src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w800"
                  data-drive-id="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX"
                  alt="Fanpage Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH"
                  class="w-full h-full object-cover opacity-80"
                  onerror="handleDriveImageError(this, 'FANPAGE CKH')"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900/90 via-slate-900/40 to-transparent"></div>
                <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                  <div class="w-12 h-12 rounded-lg bg-white p-1 shadow flex-shrink-0 flex items-center justify-center">
                    <img
                      src="https://drive.google.com/thumbnail?id=1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz&sz=w256"
                      data-drive-id="1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz"
                      alt="Avatar Fanpage CKH"
                      class="w-full h-full object-contain"
                      onerror="handleDriveImageError(this, 'CKH')"
                    />
                  </div>
                  <div class="min-w-0 text-white">
                    <div class="font-bold text-sm leading-tight truncate">Cơ Khí CKH Đà Nẵng</div>
                    <div class="text-[11px] text-slate-200">Công Ty CP SX TM &amp; DV CKH • 0905.190.039</div>
                  </div>
                </div>
              </div>

              <!-- Nội dung cập nhật mới trên Fanpage -->
              <div class="p-4 space-y-3">
                <div class="flex items-center justify-between gap-2 pb-3 border-b border-slate-100">
                  <div class="flex items-center gap-2 text-xs text-slate-600">
                    <svg class="w-4 h-4 text-[#1877F2]" fill="currentColor" viewBox="0 0 24 24"><path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/></svg>
                    <span class="font-semibold text-slate-800">Fanpage Chính Thức</span>
                  </div>
                  <a
                    href="https://www.facebook.com/"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md text-xs font-semibold text-white bg-[#1877F2] hover:bg-[#1464cc] transition"
                  >
                    Theo dõi trang
                  </a>
                </div>

                <div class="space-y-2 text-xs text-slate-600 leading-relaxed">
                  <p class="font-semibold text-slate-800">Hoạt động thi công mới nhất tại Đà Nẵng:</p>
                  <p>
                    Hoàn thiện bàn giao hạng mục nhà thép tiền chế quán cafe, mái hiên nhà phố và cửa cổng sắt mỹ thuật khu vực Hòa Xuân — Cẩm Lệ. Cảm ơn Quý khách hàng luôn tin tưởng đồng hành cùng CKH!
                  </p>
                </div>

                <div class="grid grid-cols-3 gap-2 pt-1">
                  <img src="https://drive.google.com/thumbnail?id=155nmh-RIM23KN49B03gHr4rgz9HUROuZ&sz=w300" data-drive-id="155nmh-RIM23KN49B03gHr4rgz9HUROuZ" alt="Hoạt động thi công 1" class="w-full aspect-square object-cover rounded-lg border border-slate-200" onerror="handleDriveImageError(this, 'CKH')" />
                  <img src="https://drive.google.com/thumbnail?id=1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0&sz=w300" data-drive-id="1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0" alt="Hoạt động thi công 2" class="w-full aspect-square object-cover rounded-lg border border-slate-200" onerror="handleDriveImageError(this, 'CKH')" />
                  <img src="https://drive.google.com/thumbnail?id=1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW&sz=w300" data-drive-id="1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW" alt="Hoạt động thi công 3" class="w-full aspect-square object-cover rounded-lg border border-slate-200" onerror="handleDriveImageError(this, 'CKH')" />
                </div>
              </div>
            </div>

            <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 flex items-center justify-between gap-2">
              <span class="text-xs text-slate-500">Nhắn tin trực tiếp để xem thêm mẫu thực tế</span>
              <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-[#1877F2] hover:underline">Nhắn tin &rarr;</a>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       FOOTER CHUẨN FLATSOME
       ======================================================================== -->
  <footer class="text-slate-200 pt-10 pb-20 lg:pb-8" style="background-color: var(--ckh-primary-dark);">
    <div class="ckh-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/15">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="inline-flex items-center gap-2.5 bg-white/95 px-3 py-1.5 rounded-lg">
            <img
              src="https://drive.google.com/thumbnail?id=1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz&sz=w300"
              data-drive-id="1-QCyLdSCXIhXA3wjJfSQEbTmWCkQ-Azz"
              alt="Logo CKH Footer"
              class="h-8 w-auto object-contain"
              onerror="handleDriveImageError(this, 'CKH')"
            />
            <span class="font-extrabold text-sm" style="color: var(--ckh-primary);">CKH.COM</span>
          </div>
          <h3 class="text-sm font-bold text-white uppercase">Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH</h3>
          <p class="text-xs text-slate-300 leading-relaxed">
            MST: 0402257679<br />
            Địa chỉ: 53 Trung Lương 15, Phường Hòa Xuân, TP Đà Nẵng<br />
            Hotline / Zalo: <a href="tel:0905190039" class="text-white font-semibold hover:underline">0905.190.039</a><br />
            Website: ckh.com
          </p>
        </div>

        <!-- Cột 2: Danh mục sản phẩm -->
        <div class="space-y-3">
          <h4 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2">Danh Mục Sản Phẩm</h4>
          <ul class="space-y-2 text-xs text-slate-300">
            <li><a href="#cat-cua-cong" class="hover:text-white transition">Cửa &amp; Cổng Cơ Khí</a></li>
            <li><a href="#cat-mai-che" class="hover:text-white transition">Mái Che &amp; Khung Nhà Xưởng</a></li>
            <li><a href="#cat-cau-thang" class="hover:text-white transition">Cầu Thang &amp; Lan Can</a></li>
            <li><a href="#cat-hang-rao" class="hover:text-white transition">Hàng Rào &amp; Khung Bảo Vệ</a></li>
            <li><a href="#cat-theo-yeu-cau" class="hover:text-white transition">Cơ Khí Dân Dụng Theo Yêu Cầu</a></li>
          </ul>
        </div>

        <!-- Cột 3: Liên kết nhanh -->
        <div class="space-y-3">
          <h4 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2">Liên Kết Nhanh</h4>
          <ul class="space-y-2 text-xs text-slate-300">
            <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu công ty</a></li>
            <li><a href="#cong-trinh" class="hover:text-white transition">Công trình Đà Nẵng</a></li>
            <li><a href="#bao-gia" class="hover:text-white transition">Bảng báo giá thi công</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Tư vấn kỹ thuật</a></li>
          </ul>
        </div>

        <!-- Cột 4: Cam kết dịch vụ -->
        <div class="space-y-3">
          <h4 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2">Hỗ Trợ Khách Hàng</h4>
          <ul class="space-y-2 text-xs text-slate-300 leading-relaxed">
            <li>• Khảo sát &amp; đo đạc miễn phí nội thành Đà Nẵng</li>
            <li>• Báo giá minh bạch, không phát sinh chi phí</li>
            <li>• Thi công đúng tiến độ, an toàn lao động</li>
            <li>• Bảo hành kết cấu &amp; hỗ trợ bảo trì tận nơi</li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <div>&copy; 2026 Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH (ckh.com). Bảo lưu mọi quyền.</div>
        <div>Địa chỉ: 53 Trung Lương 15, P. Hòa Xuân, TP Đà Nẵng</div>
      </div>
    </div>
  </footer>

  <!-- ========================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       - Máy tính: Cụm nút tròn nổi góc dưới phải
       - Điện thoại: Thanh liên hệ nổi đáy màn hình gọn đẹp, không tràn viền
       ======================================================================== -->
  <!-- Giao diện Máy tính (lg trở lên) -->
  <div class="hidden lg:flex fixed right-5 bottom-6 z-40 flex-col gap-3 items-end">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905190039"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0056d6] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition transform hover:-translate-y-0.5"
      aria-label="Chat Zalo 0905.190.039"
    >
      <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center flex-shrink-0">Zalo</span>
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464cc] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition transform hover:-translate-y-0.5"
      aria-label="Fanpage Facebook CKH"
    >
      <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center flex-shrink-0">
        <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/></svg>
      </span>
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0905190039"
      class="hotline-pulse flex items-center gap-2 text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition transform hover:-translate-y-0.5"
      style="background-color: var(--ckh-accent);"
      aria-label="Gọi Hotline 0905.190.039"
    >
      <span class="w-7 h-7 rounded-full bg-white flex items-center justify-center flex-shrink-0" style="color: var(--ckh-accent);">
        <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24 11.36 11.36 0 003.56.57 1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1 11.36 11.36 0 00.57 3.56 1 1 0 01-.25 1.01l-2.2 2.22z"/></svg>
      </span>
      <span class="text-xs font-extrabold whitespace-nowrap">0905.190.039</span>
    </a>
  </div>

  <!-- Giao diện Điện thoại & Máy tính bảng (dưới lg): Thanh 3 nút nổi cân đối, không tràn viền -->
  <div class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-2">
    <div class="grid grid-cols-3 gap-2 max-w-lg mx-auto">
      <a href="https://zalo.me/0905190039" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold shadow-sm">
        <span class="px-1 py-0.5 rounded bg-white text-[#0068FF] text-[10px] font-extrabold leading-none">Zalo</span>
        <span>Chat Zalo</span>
      </a>
      <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#1877F2] text-white text-xs font-bold shadow-sm">
        <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24"><path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/></svg>
        <span>Facebook</span>
      </a>
      <a href="tel:0905190039" class="flex items-center justify-center gap-1.5 py-2 rounded-lg text-white text-xs font-bold shadow-sm" style="background-color: var(--ckh-accent);">
        <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24 11.36 11.36 0 003.56.57 1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1 11.36 11.36 0 00.57 3.56 1 1 0 01-.25 1.01l-2.2 2.22z"/></svg>
        <span>0905.190.039</span>
      </a>
    </div>
  </div>

  <!-- ========================================================================
       NGĂN GIỎ HÀNG / BÁO GIÁ NHANH (CART DRAWER)
       ======================================================================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 text-white" style="background-color: var(--ckh-primary);">
      <h3 class="font-bold text-sm uppercase">Giỏ Hàng / Dự Toán Báo Giá</h3>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded-lg hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render danh sách sản phẩm trong giỏ -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-700">Tạm tính ước lượng:</span>
        <span id="cartTotalText" class="text-base font-extrabold" style="color: var(--ckh-accent);">0₫</span>
      </div>
      <button id="checkoutQuoteBtn" type="button" class="w-full py-2.5 rounded-lg text-sm font-bold text-white shadow transition hover:opacity-95" style="background-color: var(--ckh-primary);">
        Gửi Danh Sách Này Để Nhận Báo Giá
      </button>
    </div>
  </aside>

  <!-- ========================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
       ======================================================================== -->
  <div id="detailModal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200 relative">
      <button id="closeDetailModalBtn" type="button" aria-label="Đóng cửa sổ" class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-slate-900/70 text-white hover:bg-slate-900 flex items-center justify-center">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ========================================================================
       HỘP THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
       ======================================================================== -->
  <div id="toastBox" class="fixed top-20 right-4 z-[60] hidden max-w-xs sm:max-w-sm bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl border border-slate-700"></div>

  <!-- ========================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM THỰC TẾ, SLIDER, GIỎ HÀNG, TÌM KIẾM & XỬ LÝ ẢNH
       ======================================================================== -->
  <script>
    /**
     * Tạo URL ảnh chuẩn từ Google Drive File ID (nhanh, ổn định, không bị chặn)
     */
    function driveImgUrl(id, size = 'w800') {
      return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
    }

    /**
     * Xử lý dự phòng nhiều lớp khi tải ảnh Google Drive (thumbnail -> lh3 -> placeholder)
     */
    function handleDriveImageError(img, fallbackLabel) {
      const step = parseInt(img.dataset.fallbackStep || '0', 10);
      const driveId = img.dataset.driveId;
      if (step === 0 && driveId) {
        img.dataset.fallbackStep = '1';
        img.src = `https://lh3.googleusercontent.com/d/${driveId}=w1000`;
      } else if (step <= 1) {
        img.dataset.fallbackStep = '2';
        img.src = `https://placehold.co/600x450/0f3a66/ffffff?text=${encodeURIComponent(fallbackLabel || 'CKH CO KHI')}`;
      }
    }

    /**
     * Định dạng tiền VNĐ
     */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + '₫';
    }

    /**
     * Hiển thị thông báo dạng Toast góc trên phải
     */
    let toastTimer = null;
    function showToast(message) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    /* ========================================================================
       DỮ LIỆU DANH MỤC & SẢN PHẨM THỰC TẾ THEO CÁC LINK ẢNH GOOGLE DRIVE
       ======================================================================== */
    const PRODUCT_CATEGORIES = [
      {
        id: 'cua-cong',
        anchor: 'cat-cua-cong',
        title: 'Cửa & Cổng Cơ Khí',
        subtitle: 'Cửa cổng sắt nghệ thuật, cửa đi sắt hộp kính thép, cửa cuốn & cửa kéo',
        products: [
          {
            id: 'cc-01',
            name: 'Cửa Cổng Sắt Nghệ Thuật 2 Cánh Hoa Văn Uốn Cao Cấp',
            category: 'Cửa & Cổng Cơ Khí',
            driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
            oldPrice: 2150000,
            price: 1820000,
            discount: 15,
            unit: 'm²',
            specs: 'Khung bao sắt hộp 40x80mm dày 1.8mm, hoa văn sắt đặc uốn mỹ thuật thủ công, sơn 2 thành phần chống gỉ biển Đà Nẵng.'
          },
          {
            id: 'cc-02',
            name: 'Cửa Đi Sắt Hộp Khung Thép Kính Cường Lực Hiện Đại',
            category: 'Cửa & Cổng Cơ Khí',
            driveId: '1FM2ypKfD6I6fZ99ookG75-Xis7kCjXKQ',
            oldPrice: 1350000,
            price: 1180000,
            discount: 13,
            unit: 'm²',
            specs: 'Sắt hộp mạ kẽm Hòa Phát 40x80mm dày 1.4mm, kính cường lực 8mm–10mm, khóa đa điểm chắc chắn.'
          },
          {
            id: 'cc-03',
            name: 'Cửa Cuốn Khe Thoáng Tự Động & Cửa Kéo Đài Loan',
            category: 'Cửa & Cổng Cơ Khí',
            driveId: '1ndS5wUl2SjuiKtV_WIeMGa23k0pD7EkU',
            oldPrice: 1480000,
            price: 1290000,
            discount: 13,
            unit: 'm²',
            specs: 'Nan hợp kim sơn tĩnh điện bền màu, vận hành êm ái, hỗ trợ lắp motor điều khiển từ xa và bộ lưu điện.'
          },
          {
            id: 'cc-04',
            name: 'Cửa Cổng Sắt Mỹ Thuật 4 Cánh Biệt Thự & Nhà Phố',
            category: 'Cửa & Cổng Cơ Khí',
            driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
            oldPrice: 2400000,
            price: 1980000,
            discount: 18,
            unit: 'm²',
            specs: 'Thiết kế theo phong thủy kích thước Lỗ Ban, phủ sơn tĩnh điện nhũ đồng hoặc đen mờ sang trọng.'
          }
        ]
      },
      {
        id: 'mai-che',
        anchor: 'cat-mai-che',
        title: 'Mái Che & Khung Nhà Xưởng',
        subtitle: 'Mái hiên, mái vòm, mái tôn chống nóng, mái kính lấy sáng & nhà khung thép tiền chế',
        products: [
          {
            id: 'mc-01',
            name: 'Mái Hiên, Mái Vòm Khung Thép & Mái Bạt Kéo Di Động',
            category: 'Mái Che & Khung Nhà Xưởng',
            driveId: '13FJRoOSBTj8mIikDrNu6Kw64VEfQUqyN',
            oldPrice: 520000,
            price: 440000,
            discount: 15,
            unit: 'm²',
            specs: 'Khung kèo sắt hộp mạ kẽm chịu gió bão miền Trung, bạt Hàn Quốc 3 lớp chống tia UV hoặc tấm lấy sáng Polycarbonate.'
          },
          {
            id: 'mc-02',
            name: 'Mái Tôn Chống Nóng PU 3 Lớp & Mái Kính Lấy Sáng',
            category: 'Mái Che & Khung Nhà Xưởng',
            driveId: '1228KqighTJNGmQ6WS0IxBnCIiKiFbgmP',
            oldPrice: 480000,
            price: 410000,
            discount: 15,
            unit: 'm²',
            specs: 'Tôn Hoa Sen / Đông Á cách nhiệt chống ồn 3 lớp, hệ khung xà gồ thép hộp sơn chống gỉ kỹ lưỡng.'
          },
          {
            id: 'mc-03',
            name: 'Thi Công Nhà Khung Thép Dân Dụng, Nhà Tiền Chế Nhỏ',
            category: 'Mái Che & Khung Nhà Xưởng',
            driveId: '1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup',
            oldPrice: 1650000,
            price: 1420000,
            discount: 14,
            unit: 'm²',
            specs: 'Kết cấu thép hình I/H kết hợp xà gồ mạ kẽm, rút ngắn 50% thời gian xây dựng cho nhà ở, kho xưởng, showroom.'
          },
          {
            id: 'mc-04',
            name: 'Mái Hiên Nhà Phố & Đóng Tôn Chống Thấm Mặt Hông',
            category: 'Mái Che & Khung Nhà Xưởng',
            driveId: '155nmh-RIM23KN49B03gHr4rgz9HUROuZ',
            oldPrice: 430000,
            price: 365000,
            discount: 15,
            unit: 'm²',
            specs: 'Thi công mái đón sân thượng, mái che sân trước và ốp tôn chống thấm tường ngoài nhà phố tại Đà Nẵng.'
          }
        ]
      },
      {
        id: 'cau-thang',
        anchor: 'cat-cau-thang',
        title: 'Cầu Thang & Lan Can',
        subtitle: 'Cầu thang sắt thoát hiểm, cầu thang xương cá, lan can ban công sắt mỹ thuật & kính',
        products: [
          {
            id: 'ct-01',
            name: 'Cầu Thang Sắt Xương Cá & Cầu Thang Thoát Hiểm Ngoài Trời',
            category: 'Cầu Thang & Lan Can',
            driveId: '190KtU7NUvP6B141WtCbWIht1Rhx96c-i',
            oldPrice: 1550000,
            price: 1320000,
            discount: 15,
            unit: 'md',
            specs: 'Thép tấm bản mã cắt CNC dày 8–10mm hoặc thép hộp chịu lực, mặt bậc gỗ/thép nhám chống trượt an toàn.'
          },
          {
            id: 'ct-02',
            name: 'Lan Can Ban Công Sắt Mỹ Thuật & Lan Can Kính Tay Vịn Thép',
            category: 'Cầu Thang & Lan Can',
            driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
            oldPrice: 1250000,
            price: 1080000,
            discount: 14,
            unit: 'md',
            specs: 'Thiết kế tối giản hoặc uốn hoa văn cổ điển, kết hợp tay vịn thép sơn tĩnh điện hoặc Inox 304 không gỉ.'
          },
          {
            id: 'ct-03',
            name: 'Cầu Thang Sắt Hộp Dân Dụng Kết Hợp Bậc Gỗ Đẹp',
            category: 'Cầu Thang & Lan Can',
            driveId: '1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW',
            oldPrice: 1380000,
            price: 1190000,
            discount: 14,
            unit: 'md',
            specs: 'Kiểu dáng gọn thoáng giúp mở rộng không gian nhà phố, gia công mối hàn mài nhẵn thẩm mỹ cao.'
          },
          {
            id: 'ct-04',
            name: 'Lan Can Ban Công Kính Cường Lực Tay Vịn Inox 304',
            category: 'Cầu Thang & Lan Can',
            driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
            oldPrice: 1450000,
            price: 1260000,
            discount: 13,
            unit: 'md',
            specs: 'Kính cường lực 10–12mm an toàn chịu lực tốt, trụ inox 304 chống ăn mòn muối biển tại Đà Nẵng.'
          }
        ]
      },
      {
        id: 'hang-rao',
        anchor: 'cat-hang-rao',
        title: 'Hàng Rào & Khung Bảo Vệ',
        subtitle: 'Hàng rào sắt chống trộm, hàng rào nghệ thuật, khung bảo vệ cửa sổ & chuồng cọp ban công',
        products: [
          {
            id: 'hr-01',
            name: 'Hàng Rào Sắt Chống Trộm Mũi Giáo & Hàng Rào Nghệ Thuật',
            category: 'Hàng Rào & Khung Bảo Vệ',
            driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
            oldPrice: 890000,
            price: 760000,
            discount: 15,
            unit: 'm²',
            specs: 'Sắt hộp mạ kẽm 20x20 / 30x60mm dày 1.4mm, chông chống trộm đúc sắc nét, sơn 2 lớp bền thời tiết.'
          },
          {
            id: 'hr-02',
            name: 'Khung Bảo Vệ Cửa Sổ & Chuồng Cọp Ban Công Chống Trộm',
            category: 'Hàng Rào & Khung Bảo Vệ',
            driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
            oldPrice: 540000,
            price: 450000,
            discount: 17,
            unit: 'm²',
            specs: 'Sử dụng sắt hộp vuông 14x14 / 16x16mm dày 1.2mm, tích hợp cửa thoát hiểm PCCC an toàn cho gia đình.'
          },
          {
            id: 'hr-03',
            name: 'Hàng Rào Sắt Hộp Hiện Đại Sơn Tĩnh Điện Nhà Phố',
            category: 'Hàng Rào & Khung Bảo Vệ',
            driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
            oldPrice: 950000,
            price: 820000,
            discount: 14,
            unit: 'm²',
            specs: 'Thiết kế thanh ngang hoặc thanh đứng tinh tế, đồng bộ màu sắc với cửa cổng chính và mặt tiền công trình.'
          },
          {
            id: 'hr-04',
            name: 'Khung Sắt Bảo Vệ Giếng Trời & Sân Phơi Lấy Sáng',
            category: 'Hàng Rào & Khung Bảo Vệ',
            driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
            oldPrice: 620000,
            price: 525000,
            discount: 15,
            unit: 'm²',
            specs: 'Kết hợp khung bảo vệ chống trộm và mái kính/poly lấy sáng, ngăn mưa tạt và tối ưu thông gió tự nhiên.'
          }
        ]
      },
      {
        id: 'theo-yeu-cau',
        anchor: 'cat-theo-yeu-cau',
        title: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
        subtitle: 'Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp & gia công theo bản vẽ',
        products: [
          {
            id: 'yc-01',
            name: 'Gia Công Kệ Sắt Trang Trí, Kệ Kho & Bàn Ghế Khung Sắt Mặt Gỗ',
            category: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
            driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
            oldPrice: 1850000,
            price: 1550000,
            discount: 16,
            unit: 'bộ',
            specs: 'Khung thép hộp sơn tĩnh điện kết hợp gỗ cao su / gỗ thông ghép xử lý chống ẩm, phù hợp quán cafe, văn phòng.'
          },
          {
            id: 'yc-02',
            name: 'Gia Công Cơ Khí Đặc Thù Theo Bản Vẽ Kiến Trúc Sư & Khách Hàng',
            category: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
            driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
            oldPrice: 1200000,
            price: 990000,
            discount: 18,
            unit: 'hạng mục',
            specs: 'Nhận cắt CNC, chấn gấp, hàn lắp kết cấu thép mỹ thuật, khung vách ngăn và chi tiết cơ khí chính xác cao.'
          },
          {
            id: 'yc-03',
            name: 'Nội Thất Phong Cách Công Nghiệp Cho Quán Cafe & Nhà Hàng',
            category: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
            driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
            oldPrice: 2200000,
            price: 1890000,
            discount: 14,
            unit: 'bộ',
            specs: 'Sản xuất đồng bộ quầy bar khung sắt, kệ treo ly, bàn ghế Industrial bền bỉ với chi phí tối ưu tận xưởng.'
          },
          {
            id: 'yc-04',
            name: 'Gia Công Khung Thép Bảng Hiệu, Giàn Hoa Pergola Sân Vườn',
            category: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
            driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
            oldPrice: 1100000,
            price: 940000,
            discount: 15,
            unit: 'm²',
            specs: 'Thiết kế chịu gió tốt, xử lý chống gỉ kỹ từng mối hàn, thi công nhanh gọn sạch sẽ tại khu vực Đà Nẵng.'
          }
        ]
      }
    ];

    /* Dữ liệu 4 dự án thực tế tại Đà Nẵng */
    const DANANG_PROJECTS = [
      {
        id: 'da-01',
        title: 'Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe Tại Đà Nẵng',
        location: 'Hòa Xuân, Cẩm Lệ, Đà Nẵng',
        driveId: '1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX',
        summary: 'Thiết kế và dựng khung nhà thép tiền chế 2 tầng không gian mở cho mô hình nhà hàng - cafe sân vườn, hoàn thiện trong 18 ngày.',
        details: 'Hạng mục gồm cột kèo thép hình I200, sàn deck chịu lực, hệ khung kính cường lực lấy sáng toàn mặt tiền và cầu thang sắt xương cá. Giải pháp giúp chủ đầu tư tiết kiệm 30% chi phí xây dựng và sớm đưa vào vận hành.'
      },
      {
        id: 'da-02',
        title: 'Thi Công Mái Hiên Nhà Phố Đà Nẵng',
        location: 'Hải Châu, TP. Đà Nẵng',
        driveId: '155nmh-RIM23KN49B03gHr4rgz9HUROuZ',
        summary: 'Lắp đặt hệ mái hiên khung thép mạ kẽm thẩm mỹ che nắng mưa cho mặt tiền và sân thượng nhà phố hiện đại.',
        details: 'Khung thép hộp 50x100mm sơn tĩnh điện đồng màu mặt tiền, độ dốc thoát nước chuẩn kỹ thuật, chống gió giật mùa mưa bão miền Trung.'
      },
      {
        id: 'da-03',
        title: 'Thi Công Đóng Tôn Chống Thấm Đà Nẵng',
        location: 'Ngũ Hành Sơn, TP. Đà Nẵng',
        driveId: '1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0',
        summary: 'Xử lý chống thấm triệt để tường mặt hông nhà ống bằng hệ khung xương thép và tôn mạ màu chống rỉ cao cấp.',
        details: 'Thi công an toàn trên cao, bắn keo silicon chuyên dụng chống dột mí nối, bảo vệ tường nhà khỏi thấm mốc lâu dài qua nhiều mùa mưa bão Đà Nẵng.'
      },
      {
        id: 'da-04',
        title: 'Thi Công Cầu Thang Sắt Đà Nẵng',
        location: 'Liên Chiểu, TP. Đà Nẵng',
        driveId: '1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW',
        summary: 'Gia công và lắp đặt cầu thang sắt hộp kết hợp lan can an toàn, bước đi êm ái, chắc chắn cho công trình nhà ở kết hợp kinh doanh.',
        details: 'Toàn bộ kết cấu được đo đạc chuẩn xác bằng máy laser, mối hàn xử lý nhẵn mịn và phủ 2 lớp sơn chống gỉ kết hợp sơn màu hoàn thiện.'
      }
    ];

    /* Dữ liệu bài viết / tin tức trang chủ sử dụng 3 ảnh Google Drive bài viết */
    const HOME_ARTICLES = [
      {
        id: 'bv-01',
        category: 'tu-van',
        categoryName: 'Tư vấn kỹ thuật',
        date: '25/11/2026',
        title: 'Kinh Nghiệm Chọn Sắt Hộp & Sơn Chống Gỉ Bền Đẹp Cho Công Trình Ven Biển Đà Nẵng',
        driveId: '1dSK_gwctnKDv6xjClWk8Re87MgrYqDO6',
        excerpt: 'Khí hậu hơi muối tại Đà Nẵng dễ làm oxy hóa cửa cổng và mái che nếu chọn sai vật tư. Cùng CKH tìm hiểu độ dày sắt mạ kẽm và quy trình sơn 2 thành phần chuẩn.',
        content: 'Đối với các công trình nhà phố, biệt thự hay quán cafe tại Đà Nẵng, hơi ẩm và muối biển có thể khiến sắt thường nhanh bị bong tróc sơn sau 1–2 năm. CKH khuyến nghị sử dụng sắt hộp mạ kẽm có độ dày tối thiểu 1.4mm cho cửa cổng, vệ sinh sạch xỉ hàn, lót sơn chống gỉ Epoxy 2 thành phần hoặc sơn tĩnh điện để tăng tuổi thọ công trình lên trên 15 năm.'
      },
      {
        id: 'bv-02',
        category: 'thi-cong',
        categoryName: 'Kinh nghiệm thi công',
        date: '19/11/2026',
        title: 'Giải Pháp Nhà Thép Tiền Chế Cho Quán Cafe, Nhà Hàng: Tối Ưu Vốn & Thu Hồi Nhanh',
        driveId: '1wqZSPWXHRC1RcdGT1rPBIik92xuXa-lt',
        excerpt: 'Tại sao ngày càng nhiều chủ đầu tư tại Đà Nẵng lựa chọn khung nhà thép tiền chế thay vì bê tông truyền thống? Phân tích chi tiết ưu nhược điểm và tiến độ.',
        content: 'Nhà thép tiền chế cho phép vượt nhịp không gian rộng, dễ dàng tạo phong cách kiến trúc công nghiệp (Industrial) ấn tượng cho nhà hàng, quán cafe. Toàn bộ cấu kiện được CKH gia công sẵn tại xưởng nên thời gian lắp dựng tại công trường chỉ từ 10–20 ngày, đồng thời có thể tháo lắp mở rộng linh hoạt khi cần thiết.'
      },
      {
        id: 'bv-03',
        category: 'bao-gia',
        categoryName: 'Báo giá mới nhất',
        date: '12/11/2026',
        title: 'Cập Nhật Báo Giá Cửa Cổng Sắt, Mái Tôn Chống Nóng & Cầu Thang Sắt Tại Đà Nẵng 2026',
        driveId: '1BPml5vs1xMMSX2uvaie3AvTNYCOUg57r',
        excerpt: 'Tổng hợp đơn giá thi công trọn gói các hạng mục cơ khí dân dụng mới nhất tại xưởng CKH, giúp gia chủ chủ động lập dự toán chính xác trước khi xây sửa nhà.',
        content: 'Đơn giá gia công cơ khí năm 2026 tại Đà Nẵng dao động ổn định theo chủng loại thép mạ kẽm và phương pháp sơn hoàn thiện. Khi thi công trọn gói nhiều hạng mục như cửa cổng + mái che + lan can + khung bảo vệ tại CKH, khách hàng luôn nhận được chính sách chiết khấu ưu đãi từ 10% đến 18% cùng chế độ bảo hành tận nơi.'
      }
    ];

    /* Trạng thái giỏ hàng */
    let cartItems = [];

    /* Lấy danh sách phẳng toàn bộ sản phẩm để tìm kiếm và xem chi tiết */
    function getAllProducts() {
      return PRODUCT_CATEGORIES.flatMap(cat => cat.products);
    }

    /* ========================================================================
       RENDER CÁC DANH MỤC SẢN PHẨM TRANG CHỦ
       ======================================================================== */
    function renderProductCatalog() {
      const root = document.getElementById('productCatalogRoot');
      if (!root) return;

      root.innerHTML = PRODUCT_CATEGORIES.map(cat => `
        <section id="${cat.anchor}" class="ckh-container scroll-mt-32">
          <div class="flatsome-section-title">
            <div class="min-w-0">
              <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight leading-snug" style="color: var(--ckh-primary);">
                ${cat.title}
              </h2>
              <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">${cat.subtitle}</p>
            </div>
            <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold hover:underline flex-shrink-0 whitespace-nowrap" style="color: var(--ckh-accent);">
              Báo giá &rarr;
            </a>
          </div>

          <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
            ${cat.products.map(p => `
              <article class="product-card">
                <div class="product-img-box cursor-pointer" onclick="openProductModal('${p.id}')">
                  <span class="sale-badge-tl">-${p.discount}%</span>
                  <img
                    src="${driveImgUrl(p.driveId, 'w700')}"
                    data-drive-id="${p.driveId}"
                    alt="${p.name}"
                    loading="lazy"
                    onerror="handleDriveImageError(this, '${p.name.slice(0, 20)}')"
                  />
                </div>

                <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between gap-2.5">
                  <div>
                    <!-- Tên sản phẩm hiển thị đầy đủ, tự xuống dòng gọn đẹp, không cắt chữ, không tràn viền -->
                    <h3
                      onclick="openProductModal('${p.id}')"
                      class="text-[12.5px] sm:text-sm font-bold text-slate-800 leading-snug break-words whitespace-normal cursor-pointer hover:text-[#0f3a66] transition"
                    >
                      ${p.name}
                    </h3>
                  </div>

                  <div class="space-y-2 pt-1 border-t border-slate-100">
                    <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                      <span class="text-[13px] sm:text-base font-extrabold leading-tight" style="color: var(--ckh-accent);">
                        ${formatVND(p.price)}<span class="text-[10px] sm:text-xs font-medium text-slate-500">/${p.unit}</span>
                      </span>
                      <span class="text-[11px] sm:text-xs text-slate-400 line-through">
                        ${formatVND(p.oldPrice)}
                      </span>
                    </div>

                    <div class="grid grid-cols-2 gap-1.5">
                      <button
                        type="button"
                        onclick="addToCart('${p.id}')"
                        class="w-full py-1.5 px-2 rounded-md text-[11px] sm:text-xs font-bold text-white transition hover:opacity-90"
                        style="background-color: var(--ckh-primary);"
                      >
                        Thêm giỏ
                      </button>
                      <button
                        type="button"
                        onclick="openProductModal('${p.id}')"
                        class="w-full py-1.5 px-2 rounded-md text-[11px] sm:text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition"
                      >
                        Chi tiết
                      </button>
                    </div>
                  </div>
                </div>
              </article>
            `).join('')}
          </div>
        </section>
      `).join('');
    }

    /* ========================================================================
       RENDER 4 DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG
       ======================================================================== */
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      if (!grid) return;

      grid.innerHTML = DANANG_PROJECTS.map(proj => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col h-full cursor-pointer" onclick="openProjectModal('${proj.id}')">
          <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(proj.driveId, 'w700')}"
              data-drive-id="${proj.driveId}"
              alt="${proj.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              onerror="handleDriveImageError(this, 'DU AN DA NANG')"
            />
          </div>
          <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between gap-2">
            <div>
              <div class="text-[11px] font-semibold mb-1" style="color: var(--ckh-accent);">${proj.location}</div>
              <h3 class="text-[13px] sm:text-sm font-bold text-slate-800 leading-snug break-words">
                ${proj.title}
              </h3>
              <p class="hidden sm:block text-xs text-slate-600 mt-1.5 leading-relaxed">${proj.summary}</p>
            </div>
            <div class="text-xs font-semibold pt-1" style="color: var(--ckh-primary);">Xem chi tiết dự án &rarr;</div>
          </div>
        </article>
      `).join('');
    }

    /* ========================================================================
       RENDER BÀI VIẾT / TIN TỨC TRANG CHỦ (CÓ BỘ LỌC DANH MỤC BÀI VIẾT)
       ======================================================================== */
    function renderArticles(filterCat = 'all') {
      const grid = document.getElementById('articlesGrid');
      if (!grid) return;

      const filtered = filterCat === 'all'
        ? HOME_ARTICLES
        : HOME_ARTICLES.filter(a => a.category === filterCat);

      grid.innerHTML = filtered.map(art => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col h-full cursor-pointer" onclick="openArticleModal('${art.id}')">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(art.driveId, 'w800')}"
              data-drive-id="${art.driveId}"
              alt="${art.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              onerror="handleDriveImageError(this, 'TIN TUC CKH')"
            />
          </div>
          <div class="p-4 flex flex-col flex-1 justify-between gap-3">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[11px] text-slate-500">
                <span class="font-semibold" style="color: var(--ckh-primary);">${art.categoryName}</span>
                <span>${art.date}</span>
              </div>
              <h3 class="text-sm sm:text-base font-bold text-slate-800 leading-snug break-words">
                ${art.title}
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                ${art.excerpt}
              </p>
            </div>
            <div class="text-xs font-bold pt-1" style="color: var(--ckh-accent);">Đọc bài viết &rarr;</div>
          </div>
        </article>
      `).join('');
    }

    /* ========================================================================
       HÀM MỞ MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
       ======================================================================== */
    function openDetailModal(html) {
      const modal = document.getElementById('detailModal');
      const content = document.getElementById('detailModalContent');
      content.innerHTML = html;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    function openProductModal(productId) {
      const p = getAllProducts().find(item => item.id === productId);
      if (!p) return;
      openDetailModal(`
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3]">
            <span class="sale-badge-tl">-${p.discount}%</span>
            <img src="${driveImgUrl(p.driveId, 'w900')}" data-drive-id="${p.driveId}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, 'CKH')" />
          </div>
          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase" style="color: var(--ckh-primary);">${p.category}</div>
            <h3 class="text-lg font-extrabold text-slate-900 leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5">
              <span class="text-xl font-extrabold" style="color: var(--ckh-accent);">${formatVND(p.price)}/${p.unit}</span>
              <span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
            </div>
            <p class="text-sm text-slate-600 leading-relaxed">${p.specs}</p>
            <div class="text-xs text-slate-500 bg-slate-50 p-3 rounded-lg border border-slate-200 space-y-1">
              <div>• Khảo sát, đo đạc thực tế miễn phí tại Đà Nẵng</div>
              <div>• Sản xuất trực tiếp tại xưởng Công Ty Cổ Phần CKH</div>
              <div>• Hotline tư vấn nhanh: <strong class="text-slate-800">0905.190.039</strong></div>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 px-4 rounded-lg text-sm font-bold text-white transition hover:opacity-95" style="background-color: var(--ckh-primary);">
                Thêm Vào Giỏ Hàng
              </button>
              <a href="#form-bao-gia" onclick="prefillQuote('${p.name}'); closeDetailModal();" class="flex-1 text-center py-2.5 px-4 rounded-lg text-sm font-bold text-white transition hover:opacity-95" style="background-color: var(--ckh-accent);">
                Yêu Cầu Báo Giá
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectModal(projectId) {
      const proj = DANANG_PROJECTS.find(item => item.id === projectId);
      if (!proj) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
            <img src="${driveImgUrl(proj.driveId, 'w1000')}" data-drive-id="${proj.driveId}" alt="${proj.title}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, 'DU AN CKH')" />
          </div>
          <div class="space-y-2">
            <div class="text-xs font-bold uppercase" style="color: var(--ckh-accent);">Dự án thực tế • ${proj.location}</div>
            <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">${proj.title}</h3>
            <p class="text-sm text-slate-700 leading-relaxed">${proj.summary}</p>
            <p class="text-sm text-slate-600 leading-relaxed">${proj.details}</p>
          </div>
          <div class="pt-2 flex flex-wrap gap-2">
            <a href="#form-bao-gia" onclick="prefillQuote('${proj.title}'); closeDetailModal();" class="px-5 py-2.5 rounded-lg text-sm font-bold text-white" style="background-color: var(--ckh-primary);">
              Đặt Thi Công Hạng Mục Tương Tự
            </a>
            <a href="tel:0905190039" class="px-5 py-2.5 rounded-lg text-sm font-bold text-white" style="background-color: var(--ckh-accent);">
              Gọi 0905.190.039
            </a>
          </div>
        </div>
      `);
    }

    function openArticleModal(articleId) {
      const art = HOME_ARTICLES.find(item => item.id === articleId);
      if (!art) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
            <img src="${driveImgUrl(art.driveId, 'w1000')}" data-drive-id="${art.driveId}" alt="${art.title}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, 'TIN TUC CKH')" />
          </div>
          <div class="flex items-center gap-3 text-xs text-slate-500">
            <span class="font-bold" style="color: var(--ckh-primary);">${art.categoryName}</span>
            <span>•</span>
            <span>Đăng ngày ${art.date}</span>
          </div>
          <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 leading-snug">${art.title}</h3>
          <p class="text-sm font-medium text-slate-700 leading-relaxed">${art.excerpt}</p>
          <p class="text-sm text-slate-600 leading-relaxed">${art.content}</p>
          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-600">
            Cần tư vấn kỹ thuật trực tiếp cho công trình của bạn tại Đà Nẵng? Liên hệ <strong>Công Ty Cổ Phần Sản Xuất Thương Mại Và Dịch Vụ CKH</strong> qua số <strong>0905.190.039</strong> hoặc gửi yêu cầu tại form báo giá trang chủ.
          </div>
        </div>
      `);
    }

    function prefillQuote(subject) {
      const noteEl = document.getElementById('qNote');
      if (noteEl) {
        noteEl.value = `Tôi cần tư vấn & báo giá chi tiết cho hạng mục: ${subject}`;
      }
    }

    /* ========================================================================
       QUẢN LÝ GIỎ HÀNG / DỰ TOÁN
       ======================================================================== */
    function addToCart(productId) {
      const product = getAllProducts().find(p => p.id === productId);
      if (!product) return;

      const existing = cartItems.find(i => i.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cartItems.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${product.name}" vào giỏ hàng.`);
    }

    function changeCartQty(productId, delta) {
      const item = cartItems.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cartItems = cartItems.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalText');

      const totalCount = cartItems.reduce((sum, i) => sum + i.qty, 0);
      const totalMoney = cartItems.reduce((sum, i) => sum + i.price * i.qty, 0);

      if (badge) badge.textContent = totalCount;
      if (totalEl) totalEl.textContent = formatVND(totalMoney);

      if (!list) return;
      if (cartItems.length === 0) {
        list.innerHTML = `
          <div class="text-center py-12 text-slate-500 space-y-2">
            <div class="text-sm font-semibold text-slate-700">Giỏ hàng đang trống</div>
            <p class="text-xs">Hãy chọn sản phẩm cơ khí để ước tính chi phí và gửi yêu cầu báo giá nhanh.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cartItems.map(item => `
        <div class="flex gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
          <img src="${driveImgUrl(item.driveId, 'w240')}" data-drive-id="${item.driveId}" alt="${item.name}" class="w-16 h-16 rounded-lg object-cover flex-shrink-0 bg-slate-100" onerror="handleDriveImageError(this, 'CKH')" />
          <div class="flex-1 min-w-0 space-y-1">
            <div class="text-xs font-bold text-slate-800 leading-snug break-words">${item.name}</div>
            <div class="text-xs font-extrabold" style="color: var(--ckh-accent);">${formatVND(item.price)}/${item.unit}</div>
            <div class="flex items-center gap-2 pt-0.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-bold min-w-[20px] text-center">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
              <span class="text-[11px] text-slate-400">(${item.unit})</span>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
      document.body.style.overflow = 'hidden';
    }

    function closeCartDrawer() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
      document.body.style.overflow = '';
    }

    /* ========================================================================
       MENU DI ĐỘNG
       ======================================================================== */
    function openMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
      document.body.style.overflow = 'hidden';
    }

    function closeMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
      document.body.style.overflow = '';
    }

    function toggleSubmenu(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    function highlightCategory(catId) {
      const section = document.getElementById(`cat-${catId}`);
      if (section) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    /* ========================================================================
       BANNER SLIDER TỰ TRƯỢT 2 ẢNH (HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI)
       ======================================================================== */
    let currentSlideIndex = 0;
    let sliderAutoInterval = null;

    function goToSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.slider-dot');
      if (!slides.length) return;

      currentSlideIndex = (index + slides.length) % slides.length;

      slides.forEach((slide, i) => {
        slide.classList.toggle('is-active', i === currentSlideIndex);
      });

      dots.forEach((dot, i) => {
        if (i === currentSlideIndex) {
          dot.classList.add('w-6', 'bg-white');
          dot.classList.remove('w-2.5', 'bg-white/50');
        } else {
          dot.classList.remove('w-6', 'bg-white');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startAutoSlider() {
      clearInterval(sliderAutoInterval);
      sliderAutoInterval = setInterval(() => {
        goToSlide(currentSlideIndex + 1);
      }, 5000);
    }

    /* ========================================================================
       TÌM KIẾM NHANH SẢN PHẨM & DỰ ÁN
       ======================================================================== */
    function initSearch() {
      const input = document.getElementById('headerSearchInput');
      const form = document.getElementById('headerSearchForm');
      const dropdown = document.getElementById('searchResultsDropdown');

      function performSearch(query) {
        const q = query.trim().toLowerCase();
        if (!q) {
          dropdown.classList.add('hidden');
          dropdown.innerHTML = '';
          return;
        }

        const matchedProducts = getAllProducts().filter(p =>
          p.name.toLowerCase().includes(q) || p.category.toLowerCase().includes(q)
        );

        if (matchedProducts.length === 0) {
          dropdown.innerHTML = `<div class="p-3 text-xs text-slate-500">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
        } else {
          dropdown.innerHTML = matchedProducts.slice(0, 6).map(p => `
            <button type="button" onclick="openProductModal('${p.id}'); document.getElementById('searchResultsDropdown').classList.add('hidden');" class="w-full text-left flex items-center gap-3 p-2.5 hover:bg-slate-50 border-b border-slate-100 last:border-b-0 transition">
              <img src="${driveImgUrl(p.driveId, 'w160')}" data-drive-id="${p.driveId}" alt="${p.name}" class="w-11 h-11 rounded-md object-cover flex-shrink-0 bg-slate-100" onerror="handleDriveImageError(this, 'CKH')" />
              <div class="min-w-0 flex-1">
                <div class="text-xs font-bold text-slate-800 leading-snug break-words">${p.name}</div>
                <div class="text-[11px] font-bold mt-0.5" style="color: var(--ckh-accent);">${formatVND(p.price)}/${p.unit}</div>
              </div>
            </button>
          `).join('');
        }
        dropdown.classList.remove('hidden');
      }

      input.addEventListener('input', e => performSearch(e.target.value));
      form.addEventListener('submit', e => {
        e.preventDefault();
        performSearch(input.value);
      });

      document.addEventListener('click', e => {
        if (!form.contains(e.target) && !dropdown.contains(e.target)) {
          dropdown.classList.add('hidden');
        }
      });
    }

    /* ========================================================================
       KHỞI TẠO TOÀN BỘ SỰ KIỆN KHI TẢI TRANG
       ======================================================================== */
    document.addEventListener('DOMContentLoaded', () => {
      renderProductCatalog();
      renderProjects();
      renderArticles('all');
      updateCartUI();
      initSearch();

      // Sự kiện banner slider
      document.getElementById('prevSlideBtn').addEventListener('click', () => {
        goToSlide(currentSlideIndex - 1);
        startAutoSlider();
      });
      document.getElementById('nextSlideBtn').addEventListener('click', () => {
        goToSlide(currentSlideIndex + 1);
        startAutoSlider();
      });
      document.querySelectorAll('.slider-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          goToSlide(parseInt(dot.dataset.dot, 10));
          startAutoSlider();
        });
      });

      // Hỗ trợ vuốt ngang trên điện thoại cho banner
      const sliderEl = document.getElementById('heroSlider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          goToSlide(diff < 0 ? currentSlideIndex + 1 : currentSlideIndex - 1);
          startAutoSlider();
        }
      }, { passive: true });

      startAutoSlider();

      // Sự kiện menu di động & giỏ hàng
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileMenu);

      document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
      document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
      document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);

      document.getElementById('checkoutQuoteBtn').addEventListener('click', () => {
        if (cartItems.length === 0) {
          showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
          return;
        }
        const summaryText = cartItems.map(i => `${i.name} (SL: ${i.qty} ${i.unit})`).join('; ');
        prefillQuote(summaryText);
        closeCartDrawer();
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        showToast('Đã chuyển danh sách sản phẩm xuống Form Báo Giá!');
      });

      // Lọc danh mục bài viết trên trang chủ
      document.querySelectorAll('.article-cat-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('.article-cat-btn').forEach(b => {
            b.style.backgroundColor = '#ffffff';
            b.style.color = '#334155';
            b.classList.add('border', 'border-slate-200');
          });
          btn.style.backgroundColor = 'var(--ckh-primary)';
          btn.style.color = '#ffffff';
          btn.classList.remove('border', 'border-slate-200');
          renderArticles(btn.dataset.articleCat);
        });
      });

      // Đóng modal chi tiết
      document.getElementById('closeDetailModalBtn').addEventListener('click', closeDetailModal);
      document.getElementById('detailModal').addEventListener('click', e => {
        if (e.target.id === 'detailModal') closeDetailModal();
      });

      // Xử lý gửi form báo giá
      document.getElementById('quoteRequestForm').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
          return;
        }
        showToast(`Cảm ơn ${name}! CKH đã nhận yêu cầu và sẽ gọi lại số ${phone} trong 15 phút.`);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
