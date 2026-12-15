<html lang="vi">
<head>
    <!-- Cấu hình ký tự & Responsive Mobile -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Xe Đà Nẵng Hội An Huế - Cho Thuê Xe Tự Lái &amp; Có Tài Xế | xedananghoian.com</title>
    <meta name="description" content="Dịch vụ xe đưa đón Đà Nẵng - Hội An - Huế, cho thuê xe 4 chỗ, 5 chỗ, 7 chỗ tự lái, xe điện VinFast VF5, VF6, VF7 và xe có tài xế 4-29 chỗ, Limousine. Hotline: 0775.407.300.">

    <!-- Ảnh Thumbnail (Open Graph & Twitter Card) dùng Logo trang web khi chia sẻ link -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://xedananghoian.com/">
    <meta property="og:title" content="xedananghoian.com - Dịch Vụ Xe Đưa Đón Đà Nẵng - Hội An - Huế">
    <meta property="og:description" content="Cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ & Limousine. Địa chỉ: 05 Lê Thiệt, Hòa Khánh, Đà Nẵng. Hotline: 0775.407.300.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am=w1200">

    <!-- Font Inter chuẩn hiện đại & sắc nét tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình CSS chuẩn Flatsome & chống tràn viền tuyệt đối -->
    <style>
        /* =========================================================
           BIẾN MÀU CHỦ ĐẠO (Dễ dàng đồng bộ theo màu Logo trong Flatsome)
           ========================================================= */
        :root {
            --brand-primary: #0b4a82;      /* Xanh dương đậm chủ đạo đồng bộ nhận diện thương hiệu vận tải */
            --brand-primary-dark: #07335c; /* Xanh đậm hover */
            --brand-accent: #f28c18;       /* Cam vàng điểm nhấn */
            --brand-sale: #d32f2f;         /* Đỏ chuẩn badge % giảm giá Flatsome */
            --text-main: #222222;
            --text-muted: #666666;
            --border-light: #e6e8ec;
            --bg-soft: #f6f8fb;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
            max-width: 100%;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        body {
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            max-width: 100%;
            background-color: #ffffff;
            color: var(--text-main);
            -webkit-font-smoothing: antialiased;
        }

        /* =========================================================
           KHUNG CHIỀU NGANG 98% MÀN HÌNH MÁY TÍNH - CĂN GIỮA CHUẨN
           ========================================================= */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 768px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* =========================================================
           MENU DANH MỤC FLATSOME (1 HÀNG GỌN ĐẸP, KHÔNG XUỐNG DÒNG CHỮ)
           ========================================================= */
        .nav-bar-desktop {
            background-color: var(--brand-primary);
        }

        .nav-menu-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px;
            margin: 0;
            padding: 0;
            list-style: none;
        }

        .nav-item {
            position: relative;
        }

        .nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap; /* Không bao giờ bị xuống dòng tên danh mục */
            font-size: 12.5px;
            font-weight: 600;
            color: #ffffff;
            padding: 10px 11px;
            text-decoration: none;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 4px;
        }

        @media (min-width: 1280px) {
            .nav-link {
                font-size: 13px;
                padding: 11px 15px;
            }
        }

        .nav-link:hover,
        .nav-item:hover > .nav-link {
            background-color: rgba(255, 255, 255, 0.14);
            color: #ffd57e;
        }

        /* Dropdown menu con chuẩn Flatsome */
        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 2px solid var(--brand-accent);
            border-radius: 0 0 8px 8px;
            box-shadow: 0 10px 25px rgba(11, 74, 130, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .nav-item:hover .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .nav-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 12.5px;
            font-weight: 500;
            color: #333333;
            text-decoration: none;
            white-space: nowrap;
            transition: background-color 0.15s ease, color 0.15s ease;
        }

        .nav-dropdown a:hover {
            background-color: #f0f6fc;
            color: var(--brand-primary);
        }

        /* =========================================================
           BANNER TỰ TRƯỢT 2 ẢNH (MÁY TÍNH 1920x1000 | ĐIỆN THOẠI 300x250)
           ========================================================= */
        .banner-wrapper {
            position: relative;
            width: 300px;
            height: 250px;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            overflow: hidden;
            border-radius: 10px;
            box-shadow: 0 6px 20px rgba(11, 74, 130, 0.12);
            background-color: var(--brand-primary-dark);
        }

        @media (min-width: 768px) {
            .banner-wrapper {
                width: 100%;
                height: auto;
                max-width: 1920px;
                aspect-ratio: 1920 / 1000; /* Chuẩn đúng tỷ lệ 1920 x 1000 px trên máy tính */
                border-radius: 12px;
            }
        }

        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .banner-slide {
            position: relative;
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Vùng an toàn giúp chữ luôn cách xa viền banner ở cả 300x250 và 1920x1000 */
        .banner-safe-area {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            padding: 20px 24px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        @media (min-width: 768px) {
            .banner-safe-area {
                padding: 48px 90px;
                align-items: flex-start;
                text-align: left;
                justify-content: center;
            }
        }

        @media (min-width: 1280px) {
            .banner-safe-area {
                padding: 64px 120px;
            }
        }

        /* =========================================================
           TIÊU ĐỀ DANH MỤC CHUẨN FLATSOME (NHỎ GỌN, DỄ LÀM UX BUILDER)
           ========================================================= */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #eceef2;
            padding-bottom: 8px;
            margin-bottom: 16px;
            gap: 10px;
        }

        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-primary);
            letter-spacing: 0.02em;
            line-height: 1.3;
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 16px;
            }
        }

        .flatsome-section-title h2::after {
            content: "";
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 56px;
            height: 2px;
            background-color: var(--brand-accent);
        }

        /* =========================================================
           THẺ SẢN PHẨM CHUẨN FLATSOME (CHỮ NHỎ, KHÔNG TRÀN, % GIẢM GÓC TRÁI TRÊN)
           ========================================================= */
        .fl-product-card {
            display: flex;
            flex-direction: column;
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-radius: 8px;
            overflow: hidden;
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
        }

        .fl-product-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(11, 74, 130, 0.1);
            border-color: #cbd8e6;
        }

        .fl-product-thumb {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #f3f5f8;
            overflow: hidden;
        }

        .fl-product-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.35s ease;
        }

        .fl-product-card:hover .fl-product-thumb img {
            transform: scale(1.04);
        }

        /* Badge % giảm giá chuẩn Flatsome nằm góc trái bên trên */
        .fl-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            min-width: 38px;
            height: 22px;
            padding: 0 6px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background-color: var(--brand-sale);
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            border-radius: 4px;
            box-shadow: 0 2px 6px rgba(211, 47, 47, 0.35);
            line-height: 1;
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đủ chữ, không bị cắt hay tràn */
        .fl-product-title {
            font-size: 12.5px;
            font-weight: 600;
            color: #222222;
            line-height: 1.38;
            margin: 3px 0 6px 0;
            word-break: break-word;
            overflow-wrap: anywhere;
        }

        @media (min-width: 768px) {
            .fl-product-title {
                font-size: 13.5px;
            }
        }

        .fl-price-old {
            font-size: 11px;
            color: #94a3b8;
            text-decoration: line-through;
            line-height: 1.2;
        }

        .fl-price-new {
            font-size: 13px;
            font-weight: 700;
            color: var(--brand-sale);
            line-height: 1.25;
        }

        @media (min-width: 768px) {
            .fl-price-new {
                font-size: 14px;
            }
        }

        /* Tab lọc con trong nhóm Thuê xe tự lái */
        .subtab-btn {
            font-size: 11.5px;
            font-weight: 600;
            padding: 6px 11px;
            border-radius: 6px;
            border: 1px solid #d7dee8;
            background-color: #ffffff;
            color: #334155;
            white-space: nowrap;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .subtab-btn:hover {
            border-color: var(--brand-primary);
            color: var(--brand-primary);
        }

        .subtab-btn.active {
            background-color: var(--brand-primary);
            border-color: var(--brand-primary);
            color: #ffffff;
        }

        /* =========================================================
           CỤM NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE)
           ========================================================= */
        .floating-contact {
            position: fixed;
            right: 12px;
            bottom: 16px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: flex-end;
        }

        @media (min-width: 768px) {
            .floating-contact {
                right: 20px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .float-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            height: 44px;
            padding: 0 12px;
            border-radius: 9999px;
            color: #ffffff;
            font-size: 12.5px;
            font-weight: 700;
            text-decoration: none;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .float-btn:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 10px 22px rgba(0, 0, 0, 0.26);
        }

        .float-btn-label {
            display: none;
        }

        @media (min-width: 768px) {
            .float-btn-label {
                display: inline;
            }
            .float-btn {
                padding: 0 16px 0 12px;
            }
        }

        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(211, 47, 47, 0); }
            100% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0); }
        }

        .pulse-hotline {
            animation: pulseRing 2s infinite;
        }

        /* Ẩn thanh cuộn ngang cho thanh filter trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body>

    <!-- =========================================================
         HEADER FLATSOME 2 HÀNG
         Hàng trên: Logo gọn nhỏ + Ô tìm kiếm + Giỏ hàng (Không để nút Gọi ngay)
         Hàng dưới: Menu danh mục 1 hàng gọn đẹp trên máy tính
         ========================================================= -->
    <header id="top" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200">
        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="site-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4">

                <!-- Nút Mở Menu Mobile (chỉ hiện trên màn hình nhỏ) -->
                <button id="mobileMenuOpenBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 flex-shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo thu gọn nhỏ lại + Tên miền -->
                <a href="#top" class="flex items-center gap-2 flex-shrink-0 group">
                    <img id="brandLogoImg"
                        src="https://lh3.googleusercontent.com/d/1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am=w400"
                        data-drive-id="1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am"
                        alt="Logo xedananghoian.com"
                        class="h-8 sm:h-9 md:h-10 w-auto max-w-[110px] object-contain rounded"
                        onerror="handleDriveImgError(this, 'LOGO')">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[13px] md:text-[14px] font-extrabold tracking-tight text-[#0b4a82] group-hover:text-[#f28c18] transition">xedananghoian.com</span>
                        <span class="text-[10px] text-slate-500 font-medium">Xe Đà Nẵng - Hội An - Huế</span>
                    </div>
                </a>

                <!-- Ô Tìm kiếm sản phẩm -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 md:mx-4">
                    <div class="relative flex items-center w-full">
                        <input id="searchInput" type="text"
                            placeholder="Tìm xe Vios, CX5, VinFast, sân bay..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-[12.5px] md:text-[13px] bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:bg-white focus:border-[#0b4a82] focus:ring-1 focus:ring-[#0b4a82] transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 flex items-center justify-center rounded-md bg-[#0b4a82] text-white hover:bg-[#07335c] transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng / Danh sách đặt xe chuẩn Flatsome -->
                <button id="cartOpenBtn" type="button"
                    class="inline-flex items-center gap-1.5 h-9 md:h-10 px-2.5 md:px-3.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0b4a82] hover:text-white hover:border-[#0b4a82] text-slate-800 transition flex-shrink-0">
                    <span class="relative inline-flex items-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                        </svg>
                        <span id="cartCountBadge"
                            class="absolute -top-2 -right-2 min-w-[18px] h-[18px] px-1 rounded-full bg-[#d32f2f] text-white text-[10px] font-bold flex items-center justify-center">0</span>
                    </span>
                    <span class="hidden md:inline text-[12.5px] font-semibold">Giỏ hàng</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh Mục Máy Tính (1 hàng gọn đẹp, chữ không xuống dòng) -->
        <nav class="hidden lg:block nav-bar-desktop" aria-label="Danh mục chính">
            <div class="site-container">
                <ul class="nav-menu-list">
                    <li class="nav-item">
                        <a href="#top" class="nav-link">Trang chủ</a>
                    </li>
                    <li class="nav-item">
                        <a href="#gioi-thieu" class="nav-link">Giới thiệu</a>
                    </li>
                    <!-- Danh mục cha: Thuê xe tự lái -->
                    <li class="nav-item">
                        <a href="#thue-xe-tu-lai" class="nav-link" onclick="selectSelfDriveTab('all')">
                            <span>Thuê xe tự lái</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')">Thuê xe 4 chỗ tự lái</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho')">Thuê xe 5 chỗ tự lái</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho')">Thuê xe 7 chỗ tự lái</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('hop-so')">Thuê xe số sàn / Số tự động</a>
                        </div>
                    </li>
                    <!-- Danh mục cha: Thuê xe có tài xế -->
                    <li class="nav-item">
                        <a href="#thue-xe-co-tai-xe" class="nav-link">
                            <span>Thuê xe có tài xế</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-4')">Thuê xe 4 chỗ có tài</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-7')">Thuê xe 7 chỗ có tài</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-16')">Thuê xe 16 chỗ</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-29')">Thuê xe 29 chỗ</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-limo')">Thuê xe Limousine cao cấp</a>
                        </div>
                    </li>
                    <!-- Danh mục cha: Dịch vụ & Tuyến điểm -->
                    <li class="nav-item">
                        <a href="#dich-vu-tuyen-diem" class="nav-link">
                            <span>Dịch vụ &amp; Tuyến điểm</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-sanbay')">Đưa đón sân bay Đà Nẵng</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-hoian')">Thuê xe đi Hội An – Cù Lao Chàm</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-bana')">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-hue')">Thuê xe đi Huế – Lăng Cô</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-cuoi')">Thuê xe cưới hỏi / Sự kiện</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-thang')">Thuê xe theo tháng</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#bang-gia" class="nav-link">Bảng giá</a>
                    </li>
                    <li class="nav-item">
                        <a href="#tin-tuc" class="nav-link">Tin tức</a>
                    </li>
                    <li class="nav-item">
                        <a href="#lien-he" class="nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh Danh Mục Nhanh Gọn Cho Điện Thoại (Vuốt ngang mượt, không xuống dòng) -->
        <div class="lg:hidden bg-[#0b4a82] text-white">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
                <a href="#top" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded bg-white/10">Trang chủ</a>
                <a href="#gioi-thieu" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Giới thiệu</a>
                <a href="#thue-xe-tu-lai" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Thuê xe tự lái</a>
                <a href="#thue-xe-co-tai-xe" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Thuê xe có tài xế</a>
                <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Dịch vụ &amp; Tuyến điểm</a>
                <a href="#bang-gia" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded hover:bg-white/15">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         MENU TRƯỢT MOBILE (ĐẦY ĐỦ DANH MỤC CON DẠNG ACCORDION)
         ========================================================= -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
    <aside id="mobileMenuDrawer"
        class="fixed top-0 left-0 bottom-0 w-[285px] max-w-[85vw] bg-white z-[95] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-[#0b4a82] text-white">
            <span class="text-[13.5px] font-bold">DANH MỤC DỊCH VỤ</span>
            <button id="mobileMenuCloseBtn" type="button" aria-label="Đóng menu"
                class="w-8 h-8 flex items-center justify-center rounded-md hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-[13px] font-medium text-slate-800">
            <a href="#top" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Trang chủ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Giới thiệu</a>

            <!-- Accordion: Thuê xe tự lái -->
            <div>
                <div class="flex items-center justify-between px-4 py-3">
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('all'); closeMobileMenu();" class="font-semibold text-[#0b4a82]">Thuê xe tự lái</a>
                    <button type="button" onclick="toggleMobileSub('sub-tulai', this)" class="w-7 h-7 flex items-center justify-center rounded bg-slate-100 text-slate-600">+</button>
                </div>
                <div id="sub-tulai" class="hidden bg-slate-50 pl-6 pr-4 pb-2 space-y-1.5 text-[12.5px] text-slate-600">
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho'); closeMobileMenu();" class="block py-1">• Thuê xe 4 chỗ tự lái</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho'); closeMobileMenu();" class="block py-1">• Thuê xe 5 chỗ tự lái</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho'); closeMobileMenu();" class="block py-1">• Thuê xe 7 chỗ tự lái</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien'); closeMobileMenu();" class="block py-1">• Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('hop-so'); closeMobileMenu();" class="block py-1">• Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion: Thuê xe có tài xế -->
            <div>
                <div class="flex items-center justify-between px-4 py-3">
                    <a href="#thue-xe-co-tai-xe" onclick="closeMobileMenu()" class="font-semibold text-[#0b4a82]">Thuê xe có tài xế</a>
                    <button type="button" onclick="toggleMobileSub('sub-cotaixe', this)" class="w-7 h-7 flex items-center justify-center rounded bg-slate-100 text-slate-600">+</button>
                </div>
                <div id="sub-cotaixe" class="hidden bg-slate-50 pl-6 pr-4 pb-2 space-y-1.5 text-[12.5px] text-slate-600">
                    <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-4'); closeMobileMenu();" class="block py-1">• Thuê xe 4 chỗ có tài</a>
                    <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-7'); closeMobileMenu();" class="block py-1">• Thuê xe 7 chỗ có tài</a>
                    <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-16'); closeMobileMenu();" class="block py-1">• Thuê xe 16 chỗ</a>
                    <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-29'); closeMobileMenu();" class="block py-1">• Thuê xe 29 chỗ</a>
                    <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-limo'); closeMobileMenu();" class="block py-1">• Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion: Dịch vụ & Tuyến điểm -->
            <div>
                <div class="flex items-center justify-between px-4 py-3">
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="font-semibold text-[#0b4a82]">Dịch vụ &amp; Tuyến điểm</a>
                    <button type="button" onclick="toggleMobileSub('sub-dichvu', this)" class="w-7 h-7 flex items-center justify-center rounded bg-slate-100 text-slate-600">+</button>
                </div>
                <div id="sub-dichvu" class="hidden bg-slate-50 pl-6 pr-4 pb-2 space-y-1.5 text-[12.5px] text-slate-600">
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-sanbay'); closeMobileMenu();" class="block py-1">• Đưa đón sân bay Đà Nẵng</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-hoian'); closeMobileMenu();" class="block py-1">• Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-bana'); closeMobileMenu();" class="block py-1">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-hue'); closeMobileMenu();" class="block py-1">• Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-cuoi'); closeMobileMenu();" class="block py-1">• Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('srv-thang'); closeMobileMenu();" class="block py-1">• Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Bảng giá</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-slate-50">Liên hệ</a>
        </div>
        <div class="p-3 bg-slate-50 border-t border-slate-200 text-[12px] text-slate-600">
            <div class="font-bold text-[#0b4a82]">Hotline / Zalo: 0775.407.300</div>
            <div class="mt-0.5">05 Lê Thiệt, Hòa Khánh, Đà Nẵng</div>
        </div>
    </aside>

    <!-- =========================================================
         MAIN CONTENT (BỐ CỤC ĐƠN GIẢN CHUẨN UX BUILDER FLATSOME)
         ========================================================= -->
    <main class="pb-10">

        <!-- =====================================================
             SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
             Kích thước: 1920x1000 px (Máy tính) | 300x250 px (Điện thoại)
             Hình ảnh & chữ nằm trọn bên trong, cách xa viền, không mất chữ
             ===================================================== -->
        <section class="site-container pt-3 md:pt-4">
            <div id="heroBanner" class="banner-wrapper select-none">
                <div id="bannerTrack" class="banner-track">

                    <!-- BANNER 1: Dịch vụ xe đưa đón Đà Nẵng - Hội An - Huế -->
                    <div class="banner-slide" style="background: linear-gradient(125deg, #062a4d 0%, #0b4a82 55%, #166bb3 100%);">
                        <!-- Đồ họa nền SVG chuyên nghiệp nằm trọn bên trong banner -->
                        <svg class="absolute inset-0 w-full h-full pointer-events-none opacity-25" preserveAspectRatio="xMidYMid slice" viewBox="0 0 1920 1000" fill="none">
                            <circle cx="1520" cy="240" r="320" fill="#f28c18" fill-opacity="0.35"/>
                            <circle cx="1650" cy="780" r="420" fill="#ffffff" fill-opacity="0.12"/>
                            <!-- Đường cầu Rồng / Sông Hàn cách điệu -->
                            <path d="M0 780 Q 480 650 960 760 T 1920 710 L 1920 1000 L 0 1000 Z" fill="#041c33" fill-opacity="0.65"/>
                            <path d="M0 840 Q 520 740 1060 830 T 1920 790 L 1920 1000 L 0 1000 Z" fill="#f28c18" fill-opacity="0.22"/>
                            <!-- Hình bóng xe du lịch hiện đại bên phải (hiển thị đẹp trên desktop) -->
                            <g transform="translate(1080, 440)" opacity="0.85">
                                <path d="M60 190 L130 95 Q160 65 215 65 L495 65 Q555 65 595 105 L685 185 Q730 195 735 235 L735 270 Q735 290 710 290 L650 290 A62 62 0 0 1 526 290 L244 290 A62 62 0 0 1 120 290 L55 290 Q30 290 30 265 L30 220 Q30 195 60 190 Z" fill="#ffffff" fill-opacity="0.22" stroke="#ffffff" stroke-width="5"/>
                                <path d="M165 170 L215 105 L475 105 L540 170 Z" fill="#0b4a82" fill-opacity="0.55" stroke="#ffffff" stroke-width="3"/>
                                <circle cx="182" cy="290" r="46" fill="#062a4d" stroke="#f28c18" stroke-width="8"/>
                                <circle cx="588" cy="290" r="46" fill="#062a4d" stroke="#f28c18" stroke-width="8"/>
                            </g>
                        </svg>

                        <!-- Khung nội dung an toàn cách xa viền -->
                        <div class="banner-safe-area">
                            <div class="max-w-full md:max-w-[62%]">
                                <p class="text-[10px] md:text-[14px] lg:text-[16px] font-bold uppercase tracking-wider text-[#ffd57e] mb-1 md:mb-3">
                                    xedananghoian.com • Uy tín tận tâm
                                </p>
                                <h1 class="text-[15px] leading-[1.3] md:text-[32px] lg:text-[46px] xl:text-[52px] font-extrabold text-white tracking-tight mb-1.5 md:mb-4">
                                    XE ĐƯA ĐÓN ĐÀ NẴNG<br>HỘI AN – BÀ NÀ – HUẾ
                                </h1>
                                <p class="text-[11px] leading-[1.4] md:text-[16px] lg:text-[19px] text-blue-100 mb-3 md:mb-7">
                                    Xe đời mới 4 – 7 – 16 – 29 chỗ &amp; Limousine.<br class="hidden md:inline">
                                    Đón tiễn sân bay đúng giờ, giá trọn gói minh bạch.
                                </p>
                                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-3">
                                    <a href="#form-bao-gia"
                                        class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-[#f28c18] hover:bg-[#d97706] text-white text-[11px] md:text-[15px] font-bold shadow transition">
                                        Đặt xe ngay
                                    </a>
                                    <a href="tel:0775407300"
                                        class="inline-flex items-center justify-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] md:text-[15px] font-semibold transition">
                                        0775.407.300
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2: Cho thuê xe tự lái & Xe điện VinFast Đà Nẵng -->
                    <div class="banner-slide" style="background: linear-gradient(125deg, #09355c 0%, #0d5c75 55%, #127894 100%);">
                        <!-- Đồ họa nền SVG đồng bộ kích thước -->
                        <svg class="absolute inset-0 w-full h-full pointer-events-none opacity-25" preserveAspectRatio="xMidYMid slice" viewBox="0 0 1920 1000" fill="none">
                            <circle cx="1500" cy="300" r="340" fill="#38bdf8" fill-opacity="0.32"/>
                            <circle cx="300" cy="860" r="280" fill="#f28c18" fill-opacity="0.22"/>
                            <path d="M0 800 Q 540 690 1080 785 T 1920 730 L 1920 1000 L 0 1000 Z" fill="#052136" fill-opacity="0.6"/>
                            <!-- Hình bóng SUV hiện đại bên phải -->
                            <g transform="translate(1090, 420)" opacity="0.88">
                                <path d="M55 185 L125 80 Q150 55 205 55 L525 55 Q585 55 620 95 L700 180 Q745 190 750 230 L750 275 Q750 295 725 295 L665 295 A64 64 0 0 1 537 295 L248 295 A64 64 0 0 1 120 295 L55 295 Q30 295 30 270 L30 220 Q30 190 55 185 Z" fill="#ffffff" fill-opacity="0.2" stroke="#ffffff" stroke-width="5"/>
                                <path d="M160 165 L208 92 L505 92 L565 165 Z" fill="#09355c" fill-opacity="0.5" stroke="#ffffff" stroke-width="3"/>
                                <circle cx="184" cy="295" r="48" fill="#052136" stroke="#38bdf8" stroke-width="8"/>
                                <circle cx="601" cy="295" r="48" fill="#052136" stroke="#38bdf8" stroke-width="8"/>
                            </g>
                        </svg>

                        <!-- Khung nội dung an toàn cách xa viền -->
                        <div class="banner-safe-area">
                            <div class="max-w-full md:max-w-[62%]">
                                <p class="text-[10px] md:text-[14px] lg:text-[16px] font-bold uppercase tracking-wider text-[#ffd57e] mb-1 md:mb-3">
                                    Giao xe tận nơi tại Đà Nẵng
                                </p>
                                <h2 class="text-[15px] leading-[1.3] md:text-[32px] lg:text-[46px] xl:text-[52px] font-extrabold text-white tracking-tight mb-1.5 md:mb-4">
                                    THUÊ XE TỰ LÁI 4–5–7 CHỖ<br>&amp; XE ĐIỆN VINFAST
                                </h2>
                                <p class="text-[11px] leading-[1.4] md:text-[16px] lg:text-[19px] text-cyan-100 mb-3 md:mb-7">
                                    Vios, Cerato, CX5, Sedona, Carnival, VinFast VF5–VF7.<br class="hidden md:inline">
                                    Thủ tục nhanh gọn, ưu đãi giảm đến 20%.
                                </p>
                                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-3">
                                    <a href="#thue-xe-tu-lai"
                                        class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-[#f28c18] hover:bg-[#d97706] text-white text-[11px] md:text-[15px] font-bold shadow transition">
                                        Xem danh sách xe
                                    </a>
                                    <a href="#bang-gia"
                                        class="inline-flex items-center justify-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] md:text-[15px] font-semibold transition">
                                        Xem bảng giá
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng banner trái/phải -->
                <button id="bannerPrevBtn" type="button" aria-label="Banner trước"
                    class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button id="bannerNextBtn" type="button" aria-label="Banner tiếp theo"
                    class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- 2 chấm chuyển slide -->
                <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToBanner(0)" class="banner-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-[#f28c18] transition-all" aria-label="Banner 1"></button>
                    <button type="button" onclick="goToBanner(1)" class="banner-dot w-2.5 h-1.5 md:w-3 md:h-2 rounded-full bg-white/60 transition-all" aria-label="Banner 2"></button>
                </div>
            </div>
        </section>

        <!-- Thanh hiển thị kết quả tìm kiếm (chỉ hiện khi người dùng gõ tìm kiếm) -->
        <section id="searchResultSection" class="site-container mt-5 hidden">
            <div class="bg-[#f0f6fc] border border-[#cce0f5] rounded-xl p-3.5 md:p-5">
                <div class="flex items-center justify-between gap-2 mb-3">
                    <h2 id="searchResultHeading" class="text-[14px] md:text-[15px] font-bold text-[#0b4a82]">Kết quả tìm kiếm</h2>
                    <button type="button" onclick="clearSearch()" class="text-[12px] font-semibold text-[#d32f2f] hover:underline">Xóa tìm kiếm</button>
                </div>
                <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 2: GIỚI THIỆU NGẮN (CẤU TRÚC ĐƠN GIẢN UX BUILDER)
             ===================================================== -->
        <section id="gioi-thieu" class="site-container mt-7 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Giới thiệu xedananghoian.com</h2>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-6 items-center bg-[#f6f8fb] border border-slate-200 rounded-xl p-4 md:p-6">
                <div class="lg:col-span-8 space-y-2.5">
                    <h3 class="text-[15px] md:text-[18px] font-bold text-[#0b4a82]">
                        Dịch vụ xe đưa đón Đà Nẵng – Hội An – Huế &amp; Cho thuê xe tự lái uy tín
                    </h3>
                    <p class="text-[13px] md:text-[14px] text-slate-600 leading-relaxed">
                        <strong>xedananghoian.com</strong> chuyên cung cấp dịch vụ cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast đời mới và dịch vụ xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp. Chúng tôi phục vụ đưa đón sân bay Đà Nẵng, tham quan Hội An, Cù Lao Chàm, Bà Nà Hills, Núi Thần Tài, Huế – Lăng Cô với giá công khai, không phát sinh chi phí ẩn.
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                        <div class="bg-white rounded-lg p-2.5 border border-slate-200 text-center">
                            <div class="text-[15px] md:text-[17px] font-extrabold text-[#0b4a82]">100%</div>
                            <div class="text-[11px] text-slate-500">Xe đời mới sạch đẹp</div>
                        </div>
                        <div class="bg-white rounded-lg p-2.5 border border-slate-200 text-center">
                            <div class="text-[15px] md:text-[17px] font-extrabold text-[#0b4a82]">24/7</div>
                            <div class="text-[11px] text-slate-500">Hỗ trợ &amp; giao xe tận nơi</div>
                        </div>
                        <div class="bg-white rounded-lg p-2.5 border border-slate-200 text-center">
                            <div class="text-[15px] md:text-[17px] font-extrabold text-[#0b4a82]">0đ</div>
                            <div class="text-[11px] text-slate-500">Phí ẩn ngoài báo giá</div>
                        </div>
                        <div class="bg-white rounded-lg p-2.5 border border-slate-200 text-center">
                            <div class="text-[15px] md:text-[17px] font-extrabold text-[#0b4a82]">5 phút</div>
                            <div class="text-[11px] text-slate-500">Thủ tục nhận xe nhanh</div>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-4 bg-white rounded-xl p-4 border border-slate-200 space-y-2 text-[13px]">
                    <div class="font-bold text-[#0b4a82] text-[14px] border-b border-slate-100 pb-2">Thông tin điều hành</div>
                    <p class="text-slate-700"><span class="font-semibold">Website:</span> xedananghoian.com</p>
                    <p class="text-slate-700"><span class="font-semibold">Địa chỉ:</span> 05 Lê Thiệt, Hòa Khánh, Đà Nẵng</p>
                    <p class="text-slate-700"><span class="font-semibold">Hotline / Zalo:</span> <a href="tel:0775407300" class="font-bold text-[#d32f2f]">0775.407.300</a></p>
                    <a href="#form-bao-gia" class="mt-2 inline-flex w-full items-center justify-center py-2.5 rounded-lg bg-[#0b4a82] hover:bg-[#07335c] text-white text-[12.5px] font-semibold transition">
                        Nhận tư vấn &amp; báo giá nhanh
                    </a>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 3: THUÊ XE TỰ LÁI (15 MẪU XE ĐẦY ĐỦ ẢNH DRIVE)
             Bao gồm: 4 chỗ, 5 chỗ, 7 chỗ, Xe điện VinFast, Số sàn / Số tự động
             ===================================================== -->
        <section id="thue-xe-tu-lai" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe tự lái</h2>
                <span class="text-[11.5px] text-slate-500 hidden sm:inline">Giao xe tận nơi sân bay &amp; khách sạn Đà Nẵng</span>
            </div>

            <!-- Thanh chọn nhóm con Thuê xe tự lái -->
            <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3 mb-2">
                <button type="button" data-tab="all" onclick="selectSelfDriveTab('all')" class="subtab-btn active">Tất cả tự lái</button>
                <button type="button" data-tab="4-cho" onclick="selectSelfDriveTab('4-cho')" class="subtab-btn">Thuê xe 4 chỗ tự lái</button>
                <button type="button" data-tab="5-cho" onclick="selectSelfDriveTab('5-cho')" class="subtab-btn">Thuê xe 5 chỗ tự lái</button>
                <button type="button" data-tab="7-cho" onclick="selectSelfDriveTab('7-cho')" class="subtab-btn">Thuê xe 7 chỗ tự lái</button>
                <button type="button" data-tab="xe-dien" onclick="selectSelfDriveTab('xe-dien')" class="subtab-btn">Thuê xe điện (VinFast)</button>
                <button type="button" data-tab="hop-so" onclick="selectSelfDriveTab('hop-so')" class="subtab-btn">Số sàn / Số tự động</button>
            </div>

            <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
            <div id="selfDriveGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- =====================================================
             SECTION 4: THUÊ XE CÓ TÀI XẾ (4 CHỖ, 7 CHỖ, 16 CHỖ, 29 CHỖ, LIMOUSINE)
             ===================================================== -->
        <section id="thue-xe-co-tai-xe" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe có tài xế</h2>
                <span class="text-[11.5px] text-slate-500 hidden sm:inline">Tài xế bản địa rành đường, phục vụ chuyên nghiệp</span>
            </div>
            <div id="withDriverGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- =====================================================
             SECTION 5: DỊCH VỤ & TUYẾN ĐIỂM (6 TUYẾN ĐIỂM & DỊCH VỤ)
             ===================================================== -->
        <section id="dich-vu-tuyen-diem" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Dịch vụ &amp; Tuyến điểm</h2>
                <span class="text-[11.5px] text-slate-500 hidden sm:inline">Đưa đón sân bay • Hội An • Bà Nà • Huế • Cưới hỏi</span>
            </div>
            <div id="routesServicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-3.5"></div>
        </section>

        <!-- =====================================================
             SECTION 6: BẢNG GIÁ THAM KHẢO (ĐƠN GIẢN, CHUẨN UX BUILDER)
             ===================================================== -->
        <section id="bang-gia" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Bảng giá dịch vụ xe Đà Nẵng – Hội An – Huế</h2>
            </div>
            <div class="overflow-x-auto bg-white border border-slate-200 rounded-xl shadow-sm">
                <table class="w-full text-left border-collapse min-w-[540px]">
                    <thead>
                        <tr class="bg-[#0b4a82] text-white text-[12px] md:text-[13px]">
                            <th class="py-3 px-3.5 font-semibold">Tuyến đường / Dịch vụ</th>
                            <th class="py-3 px-3 font-semibold text-center">Xe 4 chỗ</th>
                            <th class="py-3 px-3 font-semibold text-center">Xe 7 chỗ</th>
                            <th class="py-3 px-3 font-semibold text-center">Xe 16 chỗ</th>
                            <th class="py-3 px-3 font-semibold text-center">Thao tác</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-100 text-[12.5px] md:text-[13.5px] text-slate-700">
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium">Đưa đón Sân bay Đà Nẵng – Trung tâm</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">150.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">200.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">350.000đ</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Đưa đón sân bay Đà Nẵng')" class="text-[#0b4a82] font-semibold hover:underline">Đặt ngay</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium">Đà Nẵng ⇄ Hội An / Cù Lao Chàm (1 chiều)</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">280.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">340.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">500.000đ</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe đi Hội An – Cù Lao Chàm')" class="text-[#0b4a82] font-semibold hover:underline">Đặt ngay</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium">Đà Nẵng ⇄ Bà Nà Hills / Núi Thần Tài (1 chiều)</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">350.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">420.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">650.000đ</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe đi Bà Nà Hills – Núi Thần Tài')" class="text-[#0b4a82] font-semibold hover:underline">Đặt ngay</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium">Đà Nẵng ⇄ Huế / Lăng Cô (1 chiều)</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">1.100.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">1.250.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">1.900.000đ</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe đi Huế – Lăng Cô')" class="text-[#0b4a82] font-semibold hover:underline">Đặt ngay</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium">Thuê xe tự lái theo ngày (Số sàn / Tự động / VinFast)</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">Từ 600.000đ</td>
                            <td class="py-2.5 px-3 text-center font-bold text-[#d32f2f]">Từ 950.000đ</td>
                            <td class="py-2.5 px-3 text-center text-slate-500">Xe có tài</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Thuê xe tự lái theo ngày')" class="text-[#0b4a82] font-semibold hover:underline">Đặt ngay</a></td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <p class="text-[11.5px] text-slate-500 mt-2">
                * Giá đã bao gồm xăng xe, tài xế, phí cầu đường cơ bản (đối với gói có tài xế). Liên hệ Zalo/Hotline <strong>0775.407.300</strong> để nhận ưu đãi đi 2 chiều hoặc thuê dài ngày.
            </p>
        </section>

        <!-- =====================================================
             SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
             ===================================================== -->
        <section id="form-bao-gia" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Gửi yêu cầu đặt xe &amp; Báo giá nhanh</h2>
            </div>
            <div class="bg-[#f6f8fb] border border-slate-200 rounded-xl p-4 md:p-6">
                <form id="quoteForm" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3.5 md:gap-4">
                    <div>
                        <label for="qName" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                        <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                            class="w-full h-10 px-3 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4a82]">
                    </div>
                    <div>
                        <label for="qPhone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                        <input id="qPhone" type="tel" required placeholder="VD: 0775.407.300"
                            class="w-full h-10 px-3 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4a82]">
                    </div>
                    <div>
                        <label for="qService" class="block text-[12px] font-semibold text-slate-700 mb-1">Dịch vụ / Dòng xe quan tâm *</label>
                        <input id="qService" type="text" required placeholder="VD: Xe Vios tự lái / Đưa đón Hội An"
                            class="w-full h-10 px-3 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4a82]">
                    </div>
                    <div>
                        <label for="qDate" class="block text-[12px] font-semibold text-slate-700 mb-1">Ngày nhận xe / Khởi hành</label>
                        <input id="qDate" type="date"
                            class="w-full h-10 px-3 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4a82]">
                    </div>
                    <div>
                        <label for="qPickup" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đón &amp; Điểm đến</label>
                        <input id="qPickup" type="text" placeholder="VD: Sân bay Đà Nẵng -> Hội An"
                            class="w-full h-10 px-3 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4a82]">
                    </div>
                    <div>
                        <label for="qNote" class="block text-[12px] font-semibold text-slate-700 mb-1">Ghi chú thêm (Số khách, giờ đón...)</label>
                        <input id="qNote" type="text" placeholder="VD: 4 người lớn, 2 vali lớn"
                            class="w-full h-10 px-3 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4a82]">
                    </div>
                    <div class="md:col-span-2 lg:col-span-3 flex flex-col sm:flex-row items-center justify-between gap-3 pt-1">
                        <p class="text-[12px] text-slate-500">Nhân viên điều hành sẽ liên hệ báo giá chi tiết trong vòng 5 phút.</p>
                        <button type="submit"
                            class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-[#0b4a82] hover:bg-[#07335c] text-white text-[13px] font-bold shadow transition">
                            Gửi yêu cầu báo giá
                        </button>
                    </div>
                </form>
            </div>
        </section>

        <!-- =====================================================
             SECTION 8: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
             ===================================================== -->
        <section id="tin-tuc" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Tin tức &amp; Kinh nghiệm thuê xe</h2>
            </div>
            <div id="blogGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>
        </section>

        <!-- =====================================================
             SECTION 9: FANPAGE FACEBOOK & BẢN ĐỒ GOOGLE MAP RA NGOÀI TRANG CHỦ
             ===================================================== -->
        <section id="lien-he" class="site-container mt-8 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Fanpage Facebook &amp; Bản đồ chỉ đường</h2>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-5">

                <!-- CỘT TRÁI: Fanpage Facebook chính thức -->
                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-4 flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="text-[14px] font-bold text-[#0b4a82] flex items-center gap-2">
                                <svg class="w-5 h-5 text-[#1877f2]" fill="currentColor" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                                Fanpage Dịch Vụ Xe Đà Nẵng – Hội An – Huế
                            </h3>
                            <a href="https://www.facebook.com/profile.php?id=100087385188112" target="_blank" rel="noopener noreferrer"
                                class="text-[12px] font-semibold text-[#1877f2] hover:underline whitespace-nowrap">Mở Facebook →</a>
                        </div>

                        <!-- Nhúng Facebook Page Plugin chuẩn + Thẻ dự phòng thẩm mỹ -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50">
                            <iframe
                                title="Fanpage Xe Đà Nẵng Hội An Huế"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100087385188112&tabs=timeline&width=500&height=280&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[270px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>
                    </div>

                    <!-- Thẻ truy cập nhanh Fanpage luôn hiển thị rõ ràng -->
                    <div class="mt-3 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2.5 min-w-0">
                            <img src="https://lh3.googleusercontent.com/d/1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am=w200"
                                data-drive-id="1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am"
                                alt="Avatar Fanpage"
                                class="w-10 h-10 rounded-full object-contain border border-slate-200 bg-white flex-shrink-0"
                                onerror="handleDriveImgError(this, 'FB')">
                            <div class="min-w-0">
                                <div class="text-[12.5px] font-bold text-slate-800 truncate">Xe Đà Nẵng - Hội An - Huế</div>
                                <div class="text-[11px] text-slate-500 truncate">Cập nhật lịch xe &amp; ưu đãi mỗi ngày</div>
                            </div>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=100087385188112" target="_blank" rel="noopener noreferrer"
                            class="px-3 py-1.5 rounded-lg bg-[#1877f2] hover:bg-[#145dbf] text-white text-[12px] font-semibold flex-shrink-0 transition">
                            Nhắn tin
                        </a>
                    </div>
                </div>

                <!-- CỘT PHẢI: Google Map 05 Lê Thiệt, Hòa Khánh, Đà Nẵng -->
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-4 flex flex-col justify-between shadow-sm">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                        <h3 class="text-[14px] font-bold text-[#0b4a82] flex items-center gap-1.5">
                            <svg class="w-5 h-5 text-[#d32f2f]" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
                            Bản đồ Google Map: 05 Lê Thiệt, Hòa Khánh, Đà Nẵng
                        </h3>
                        <a href="https://www.google.com/maps/search/?api=1&query=05+L%C3%AA+Thi%E1%BB%87t,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng"
                            target="_blank" rel="noopener noreferrer"
                            class="text-[12px] font-semibold text-[#0b4a82] hover:underline">Mở chỉ đường →</a>
                    </div>
                    <div class="w-full rounded-lg overflow-hidden border border-slate-200 flex-1 min-h-[270px]">
                        <iframe
                            title="Google Map 05 Lê Thiệt, Hòa Khánh, Đà Nẵng"
                            src="https://maps.google.com/maps?q=05%20L%C3%AA%20Thi%E1%BB%87t,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-[270px] md:h-[320px] border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME 3 CỘT ĐƠN GIẢN
         ========================================================= -->
    <footer class="bg-[#07335c] text-slate-200 pt-8 pb-6 border-t-4 border-[#f28c18]">
        <div class="site-container">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 pb-6 border-b border-white/15 text-[13px]">
                <!-- Cột 1: Thông tin liên hệ -->
                <div class="space-y-2.5">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am=w300"
                            data-drive-id="1ks6SvmanQy2Flr21iDUNCbZtViGXd9Am"
                            alt="Logo Footer"
                            class="h-9 w-auto bg-white rounded p-0.5 object-contain"
                            onerror="handleDriveImgError(this, 'LOGO')">
                        <span class="font-extrabold text-[15px] text-white">xedananghoian.com</span>
                    </div>
                    <p class="text-slate-300 leading-relaxed">
                        Chuyên dịch vụ xe đưa đón Đà Nẵng – Hội An – Huế, cho thuê xe tự lái 4–5–7 chỗ, xe điện VinFast và xe du lịch có tài xế 4–29 chỗ, Limousine.
                    </p>
                    <p><strong class="text-white">Địa chỉ:</strong> 05 Lê Thiệt, Hòa Khánh, Đà Nẵng</p>
                    <p><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0775407300" class="text-[#ffd57e] font-bold">0775.407.300</a></p>
                </div>

                <!-- Cột 2: Danh mục dịch vụ -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3 tracking-wide">Danh mục chính</h4>
                    <ul class="space-y-1.5 text-slate-300">
                        <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')" class="hover:text-[#ffd57e]">Thuê xe 4 chỗ – 5 chỗ – 7 chỗ tự lái</a></li>
                        <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')" class="hover:text-[#ffd57e]">Thuê xe điện VinFast VF5, VF6, VF7</a></li>
                        <li><a href="#thue-xe-co-tai-xe" class="hover:text-[#ffd57e]">Thuê xe có tài xế 4 – 7 – 16 – 29 chỗ</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-[#ffd57e]">Đưa đón sân bay Đà Nẵng – Hội An – Bà Nà – Huế</a></li>
                        <li><a href="#bang-gia" class="hover:text-[#ffd57e]">Bảng giá &amp; Form đặt xe nhanh</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Cam kết & Fanpage -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3 tracking-wide">Cam kết dịch vụ</h4>
                    <ul class="space-y-1.5 text-slate-300">
                        <li>• Xe đời mới bảo dưỡng định kỳ, điều hòa mát sâu</li>
                        <li>• Giao nhận xe tận nơi sân bay, ga tàu, khách sạn</li>
                        <li>• Giá công khai, hợp đồng rõ ràng, hỗ trợ 24/7</li>
                        <li class="pt-1">
                            <a href="https://www.facebook.com/profile.php?id=100087385188112" target="_blank" rel="noopener noreferrer"
                                class="inline-flex items-center gap-1.5 text-[#ffd57e] font-semibold hover:underline">
                                Theo dõi Fanpage Facebook →
                            </a>
                        </li>
                    </ul>
                </div>
            </div>
            <div class="pt-4 text-center text-[12px] text-slate-400">
                © 2026 xedananghoian.com – Dịch vụ xe đưa đón Đà Nẵng - Hội An - Huế. Hotline: 0775.407.300.
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích hoàn hảo cả máy tính và điện thoại
         ========================================================= -->
    <div class="floating-contact" aria-label="Liên hệ nhanh">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0775407300" target="_blank" rel="noopener noreferrer"
            class="float-btn bg-[#0068ff]" title="Chat Zalo 0775.407.300">
            <span class="w-6 h-6 rounded-full bg-white text-[#0068ff] font-extrabold text-[10px] flex items-center justify-center leading-none">Zalo</span>
            <span class="float-btn-label">Chat Zalo</span>
        </a>
        <!-- Nút Facebook Fanpage -->
        <a href="https://www.facebook.com/profile.php?id=100087385188112" target="_blank" rel="noopener noreferrer"
            class="float-btn bg-[#1877f2]" title="Fanpage Facebook">
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            <span class="float-btn-label">Facebook</span>
        </a>
        <!-- Nút Hotline -->
        <a href="tel:0775407300"
            class="float-btn bg-[#d32f2f] pulse-hotline" title="Gọi Hotline 0775.407.300">
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            <span class="float-btn-label">0775.407.300</span>
        </a>
    </div>

    <!-- =========================================================
         GIỎ HÀNG / DANH SÁCH ĐẶT XE (SLIDE-OVER DRAWER)
         ========================================================= -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
    <aside id="cartDrawer"
        class="fixed top-0 right-0 bottom-0 w-[330px] max-w-[92vw] bg-white z-[95] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-[#0b4a82] text-white">
            <h3 class="text-[14px] font-bold">GIỎ HÀNG ĐẶT XE</h3>
            <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng"
                class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-3.5 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-2.5">
            <div class="flex items-center justify-between text-[13.5px]">
                <span class="font-medium text-slate-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="font-extrabold text-[15px] text-[#d32f2f]">0đ</span>
            </div>
            <button type="button" onclick="checkoutFromCart()"
                class="w-full py-2.5 rounded-lg bg-[#0b4a82] hover:bg-[#07335c] text-white text-[13px] font-bold transition">
                Gửi yêu cầu đặt xe ngay
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM NHANH CHI TIẾT XE / BÀI VIẾT / THÔNG BÁO
         ========================================================= -->
    <div id="detailModal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-black/60 p-3">
        <div class="bg-white rounded-xl max-w-lg w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng cửa sổ"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="detailModalBody" class="p-4 md:p-5"></div>
        </div>
    </div>

    <!-- Toast Thông báo nhỏ gọn (Không dùng alert) -->
    <div id="toastBox"
        class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[110] px-4 py-2.5 rounded-lg bg-[#07335c] text-white text-[12.5px] font-semibold shadow-xl opacity-0 pointer-events-none transition-opacity duration-300 text-center max-w-[90vw]">
    </div>

    <!-- =========================================================
         JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ WEBSITE (TỰ CHẠY, ĐẦY ĐỦ)
         ========================================================= -->
    <script>
        /* =========================================================
           1. HỖ TRỢ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH + FALLBACK AN TOÀN
           ========================================================= */
        function getDriveImageUrl(fileId) {
            return `https://lh3.googleusercontent.com/d/${fileId}=w800`;
        }

        function handleDriveImgError(imgEl, fallbackLabel) {
            const driveId = imgEl.getAttribute('data-drive-id');
            const step = parseInt(imgEl.getAttribute('data-fallback-step') || '0', 10);

            if (step === 0 && driveId) {
                imgEl.setAttribute('data-fallback-step', '1');
                imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w800`;
            } else if (step === 1) {
                imgEl.setAttribute('data-fallback-step', '2');
                const safeText = encodeURIComponent(fallbackLabel || 'xedananghoian.com');
                imgEl.src = `https://placehold.co/600x450/0b4a82/ffffff?text=${safeText}`;
            }
        }

        /* =========================================================
           2. DỮ LIỆU ĐẦY ĐỦ 26 SẢN PHẨM & DỊCH VỤ ĐÚNG THEO YÊU CẦU
           ========================================================= */
        const PRODUCTS = [
            // --- THUÊ XE 4 CHỖ TỰ LÁI ---
            {
                id: 'sd-vios',
                group: 'self-drive',
                subGroup: '4-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE VIOS 2021 AT',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                oldPrice: 700000,
                price: 600000,
                unit: '/ngày',
                desc: 'Toyota Vios 2021 số tự động tiết kiệm nhiên liệu, nội thất sạch sẽ, phù hợp đi phố Đà Nẵng – Hội An.'
            },
            {
                id: 'sd-cerato',
                group: 'self-drive',
                subGroup: '4-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE KIA CERATO 2020 AT',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                oldPrice: 900000,
                price: 750000,
                unit: '/ngày',
                desc: 'Kia Cerato 2020 số tự động form dáng thể thao, khoang ngồi rộng rãi, vận hành êm ái trên mọi cung đường.'
            },
            {
                id: 'sd-mazda3',
                group: 'self-drive',
                subGroup: '4-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE MAZDA 3 2019',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                oldPrice: 850000,
                price: 700000,
                unit: '/ngày',
                desc: 'Mazda 3 2019 thiết kế sang trọng, cảm giác lái mượt mà, đầy đủ màn hình giải trí và camera lùi.'
            },
            {
                id: 'sd-elantra',
                group: 'self-drive',
                subGroup: '4-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE ELANTRA 2020 AT',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                oldPrice: 900000,
                price: 750000,
                unit: '/ngày',
                desc: 'Hyundai Elantra 2020 AT cách âm tốt, điều hòa mát sâu, lựa chọn lý tưởng cho gia đình nhỏ và công tác.'
            },

            // --- THUÊ XE 5 CHỖ TỰ LÁI ---
            {
                id: 'sd-peugeot3008',
                group: 'self-drive',
                subGroup: '5-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE PEUGEOT 3008 2020',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                oldPrice: 1300000,
                price: 1100000,
                unit: '/ngày',
                desc: 'Peugeot 3008 2020 gầm cao châu Âu đẳng cấp, nội thất i-Cockpit hiện đại, cốp rộng cho hành lý dài ngày.'
            },
            {
                id: 'sd-cx5',
                group: 'self-drive',
                subGroup: '5-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE CX5 2021',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                oldPrice: 1200000,
                price: 1000000,
                unit: '/ngày',
                desc: 'Mazda CX-5 2021 SUV 5 chỗ gầm cao đầm chắc, leo đèo Hải Vân đi Huế – Lăng Cô cực kỳ an toàn.'
            },
            {
                id: 'sd-cx3',
                group: 'self-drive',
                subGroup: '5-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE MAZDA CX-3 2023',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                oldPrice: 1050000,
                price: 900000,
                unit: '/ngày',
                desc: 'Mazda CX-3 2023 đời mới nhỏ gọn, gầm cao linh hoạt trong đô thị Đà Nẵng và đường ven biển.'
            },
            {
                id: 'sd-sonet',
                group: 'self-drive',
                subGroup: '5-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE KIA SONET 2023',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                oldPrice: 950000,
                price: 800000,
                unit: '/ngày',
                desc: 'Kia Sonet 2023 trẻ trung, tiết kiệm xăng, gầm cao dễ lái, đầy đủ kết nối Apple CarPlay / Android Auto.'
            },

            // --- THUÊ XE 7 CHỖ TỰ LÁI ---
            {
                id: 'sd-sedona',
                group: 'self-drive',
                subGroup: '7-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE SEDONA 2019',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                oldPrice: 1400000,
                price: 1200000,
                unit: '/ngày',
                desc: 'Kia Sedona 2019 cửa lùa điện tiện lợi, 7 chỗ ngồi siêu rộng rãi cùng khoang hành lý lớn cho cả gia đình.'
            },
            {
                id: 'sd-xpander',
                group: 'self-drive',
                subGroup: '7-cho',
                gear: 'Số tự động (AT) / Có bản MT',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE XPANDER 2022 AT',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                oldPrice: 1100000,
                price: 950000,
                unit: '/ngày',
                desc: 'Mitsubishi Xpander 2022 AT 7 chỗ tiết kiệm nhiên liệu hàng đầu, cực kỳ phổ biến cho nhóm bạn du lịch.'
            },
            {
                id: 'sd-carnival',
                group: 'self-drive',
                subGroup: '7-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE CARNIVAL 2022',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                oldPrice: 2300000,
                price: 1950000,
                unit: '/ngày',
                desc: 'Kia Carnival 2022 dòng MPV hạng thương gia cao cấp, không gian sang trọng, êm ái vượt trội.'
            },
            {
                id: 'sd-sorento',
                group: 'self-drive',
                subGroup: '7-cho',
                gear: 'Số tự động (AT)',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE KIA SORENTO 2021',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                oldPrice: 1500000,
                price: 1250000,
                unit: '/ngày',
                desc: 'Kia Sorento 2021 SUV 7 chỗ mạnh mẽ, nội thất da cao cấp, phù hợp hành trình Đà Nẵng – Huế – Hội An.'
            },

            // --- THUÊ XE ĐIỆN VINFAST ---
            {
                id: 'sd-vf5',
                group: 'self-drive',
                subGroup: 'xe-dien',
                gear: 'Xe điện tự động',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF5',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                oldPrice: 900000,
                price: 750000,
                unit: '/ngày',
                desc: 'VinFast VF5 xe điện 5 chỗ nhỏ gọn, vận hành êm ái không tiếng ồn, chi phí sạc siêu tiết kiệm.'
            },
            {
                id: 'sd-vf6',
                group: 'self-drive',
                subGroup: 'xe-dien',
                gear: 'Xe điện tự động',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF6',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                oldPrice: 1150000,
                price: 950000,
                unit: '/ngày',
                desc: 'VinFast VF6 SUV điện phân khúc B thiết kế tinh tế, màn hình lớn hiện đại, hỗ trợ lái thông minh.'
            },
            {
                id: 'sd-vf7',
                group: 'self-drive',
                subGroup: 'xe-dien',
                gear: 'Xe điện tự động',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF7',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                oldPrice: 1450000,
                price: 1200000,
                unit: '/ngày',
                desc: 'VinFast VF7 thiết kế ấn tượng, tăng tốc mượt mà, trải nghiệm công nghệ xe điện cao cấp tại Đà Nẵng.'
            },

            // --- THUÊ XE CÓ TÀI XẾ ---
            {
                id: 'drv-4',
                group: 'with-driver',
                subGroup: 'co-tai',
                gear: 'Bao gồm tài xế',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 4 chỗ có tài',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                oldPrice: 300000,
                price: 250000,
                unit: '/chuyến',
                desc: 'Xe 4 chỗ đời mới (Vios, Accent, Cerato...) kèm tài xế lịch sự, phục vụ đưa đón 1–3 khách tận nơi.'
            },
            {
                id: 'drv-7',
                group: 'with-driver',
                subGroup: 'co-tai',
                gear: 'Bao gồm tài xế',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 7 chỗ có tài',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                oldPrice: 400000,
                price: 320000,
                unit: '/chuyến',
                desc: 'Xe 7 chỗ rộng rãi (Xpander, Veloz, Fortuner, Sedona...) có tài xế riêng cho nhóm 4–6 khách cùng hành lý.'
            },
            {
                id: 'drv-16',
                group: 'with-driver',
                subGroup: 'co-tai',
                gear: 'Bao gồm tài xế',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 16 chỗ',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                oldPrice: 600000,
                price: 500000,
                unit: '/chuyến',
                desc: 'Xe Ford Transit / Hyundai Solati 16 chỗ đời mới, khoang rộng điều hòa mát sâu cho đoàn gia đình, công ty.'
            },
            {
                id: 'drv-29',
                group: 'with-driver',
                subGroup: 'co-tai',
                gear: 'Bao gồm tài xế',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 29 chỗ',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                oldPrice: 1200000,
                price: 950000,
                unit: '/chuyến',
                desc: 'Xe Thaco / Hyundai 29 chỗ bầu hơi êm ái, chuyên phục vụ đoàn tour du lịch, hội nghị, team building.'
            },
            {
                id: 'drv-limo',
                group: 'with-driver',
                subGroup: 'co-tai',
                gear: 'Tài xế VIP',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe Limousine cao cấp',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                oldPrice: 1500000,
                price: 1200000,
                unit: '/chuyến',
                desc: 'Dòng Limousine ghế massage hạng thương gia, Wi-Fi tốc độ cao, nước suối miễn phí đón khách VIP.'
            },

            // --- DỊCH VỤ & TUYẾN ĐIỂM ---
            {
                id: 'srv-sanbay',
                group: 'services',
                subGroup: 'tuyen-diem',
                gear: 'Trọn gói 24/7',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Đưa đón sân bay Đà Nẵng',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                oldPrice: 200000,
                price: 150000,
                unit: '/chiều',
                desc: 'Đón tiễn đúng giờ theo mã chuyến bay, miễn phí thời gian chờ nếu chuyến bay delay.'
            },
            {
                id: 'srv-hoian',
                group: 'services',
                subGroup: 'tuyen-diem',
                gear: '1 chiều / 2 chiều',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                oldPrice: 350000,
                price: 280000,
                unit: '/chiều',
                desc: 'Xe riêng đưa đón tận khách sạn Phố cổ Hội An, cảng Cửa Đại đi Cù Lao Chàm và Rừng Dừa Bảy Mẫu.'
            },
            {
                id: 'srv-bana',
                group: 'services',
                subGroup: 'tuyen-diem',
                gear: '1 chiều / Khứ hồi',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                oldPrice: 420000,
                price: 350000,
                unit: '/chiều',
                desc: 'Phục vụ đưa đón tận cổng cáp treo Bà Nà Hills và công viên suối khoáng nóng Núi Thần Tài.'
            },
            {
                id: 'srv-hue',
                group: 'services',
                subGroup: 'tuyen-diem',
                gear: '1 chiều / Tour ngày',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Huế – Lăng Cô',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                oldPrice: 1350000,
                price: 1100000,
                unit: '/chiều',
                desc: 'Hành trình qua Đèo Hải Vân – Vịnh Lăng Cô – Đầm Lập An – Đại Nội Huế, dừng chụp ảnh thoải mái.'
            },
            {
                id: 'srv-cuoi',
                group: 'services',
                subGroup: 'tuyen-diem',
                gear: 'Xe hoa & Đưa dâu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                oldPrice: 1500000,
                price: 1200000,
                unit: '/gói',
                desc: 'Cung cấp xe hoa sang trọng, xe rước dâu 7–16–29 chỗ đồng bộ, đúng giờ tốt cho ngày trọng đại.'
            },
            {
                id: 'srv-thang',
                group: 'services',
                subGroup: 'tuyen-diem',
                gear: 'Hợp đồng dài hạn',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe theo tháng',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                oldPrice: 18000000,
                price: 15000000,
                unit: '/tháng',
                desc: 'Cho thuê xe tự lái hoặc có tài xế theo tháng cho doanh nghiệp, chuyên gia, dự án tại Đà Nẵng – Quảng Nam.'
            }
        ];

        /* =========================================================
           3. DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
           ========================================================= */
        const BLOG_POSTS = [
            {
                id: 'post-1',
                date: '12/12/2026',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                title: 'Kinh nghiệm đặt xe Đà Nẵng đi Hội An giá tốt, không lo phát sinh',
                excerpt: 'Gợi ý khung giờ di chuyển thuận tiện, so sánh xe 4–7 chỗ và mẹo đặt xe khứ hồi tiết kiệm đến 20%.',
                content: 'Tuyến Đà Nẵng – Hội An chỉ cách nhau khoảng 30km (40–45 phút di chuyển). Để chủ động thời gian tham quan Phố cổ, Rừng Dừa Bảy Mẫu hay Cù Lao Chàm, khách hàng nên đặt xe riêng trọn gói trước 2–4 tiếng. Tại xedananghoian.com, giá xe 4 chỗ chỉ từ 280.000đ/chiều và giảm thêm khi đặt khứ hồi trong ngày.'
            },
            {
                id: 'post-2',
                date: '08/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                title: 'Thủ tục thuê xe tự lái Đà Nẵng nhanh gọn chỉ trong 5 phút',
                excerpt: 'Cần chuẩn bị giấy tờ gì khi thuê xe tự lái? Hướng dẫn kiểm tra xe trước khi nhận cho người mới.',
                content: 'Khi thuê xe tự lái tại 05 Lê Thiệt, Hòa Khánh, Đà Nẵng hoặc giao xe tận sân bay, quý khách chỉ cần chuẩn bị CCCD gắn chip (hoặc Hộ chiếu) và Giấy phép lái xe hạng B1/B2 còn hiệu lực. Trước khi bàn giao, nhân viên luôn cùng khách kiểm tra ngoại thất, mức nhiên liệu và ký biên bản minh bạch.'
            },
            {
                id: 'post-3',
                date: '03/12/2026',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 du lịch Đà Nẵng',
                excerpt: 'Xe điện vận hành êm ái, hệ thống trạm sạc phủ khắp Đà Nẵng – Hội An – Huế giúp chuyến đi cực kỳ tiết kiệm.',
                content: 'Các dòng xe điện VinFast VF5, VF6, VF7 đang là lựa chọn hàng đầu của du khách tại Đà Nẵng nhờ khoang lái yên tĩnh, không mùi xăng và chi phí năng lượng cực thấp. Mạng lưới trạm sạc VinFast có mặt khắp trung tâm thành phố, Hội An và Lăng Cô.'
            },
            {
                id: 'post-4',
                date: '28/11/2026',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                title: 'Lịch trình thuê xe Đà Nẵng – Đèo Hải Vân – Lăng Cô – Huế 1 ngày',
                excerpt: 'Gợi ý cung đường ven biển đẹp nhất miền Trung kết hợp tham quan Đại Nội, Chùa Thiên Mụ và Lăng Khải Định.',
                content: 'Khởi hành lúc 7h30 từ Đà Nẵng, dừng chân chụp ảnh đỉnh Đèo Hải Vân, thưởng thức hải sản tại Đầm Lập An – Vịnh Lăng Cô, sau đó tham quan Đại Nội Huế, Chùa Thiên Mụ và Lăng Khải Định trước khi quay về Đà Nẵng lúc 17h30. Đặt xe có tài xế tại xedananghoian.com giúp bạn tận hưởng trọn vẹn mà không lo mệt mỏi.'
            }
        ];

        /* =========================================================
           4. RENDER THẺ SẢN PHẨM CHUẨN FLATSOME
           ========================================================= */
        let currentSelfDriveTab = 'all';
        let cart = [];

        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
        }

        function calcDiscountPercent(oldPrice, price) {
            if (!oldPrice || oldPrice <= price) return 0;
            return Math.round(((oldPrice - price) / oldPrice) * 100);
        }

        function createProductCardHTML(item) {
            const discount = calcDiscountPercent(item.oldPrice, item.price);
            const imgSrc = getDriveImageUrl(item.driveId);

            return `
                <article id="card-${item.id}" class="fl-product-card">
                    <div class="fl-product-thumb cursor-pointer" onclick="openProductDetail('${item.id}')">
                        ${discount > 0 ? `<span class="fl-sale-badge">-${discount}%</span>` : ''}
                        <img src="${imgSrc}"
                             data-drive-id="${item.driveId}"
                             alt="${item.name}"
                             loading="lazy"
                             onerror="handleDriveImgError(this, '${item.name.replace(/'/g, '')}')">
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[10px] sm:text-[10.5px] uppercase tracking-wide text-slate-400 font-medium leading-tight">
                                ${item.categoryLabel}
                            </div>
                            <h3 class="fl-product-title cursor-pointer hover:text-[#0b4a82] transition" onclick="openProductDetail('${item.id}')">
                                ${item.name}
                            </h3>
                        </div>
                        <div class="pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                <span class="fl-price-old">${formatVND(item.oldPrice)}</span>
                                <span class="fl-price-new">${formatVND(item.price)}<span class="text-[10.5px] font-normal text-slate-500">${item.unit}</span></span>
                            </div>
                            <div class="grid grid-cols-2 gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')"
                                    class="py-1.5 px-1.5 rounded bg-[#f0f6fc] hover:bg-[#0b4a82] text-[#0b4a82] hover:text-white border border-[#cce0f5] text-[11px] font-semibold transition text-center">
                                    + Giỏ hàng
                                </button>
                                <button type="button" onclick="quickOrder('${item.id}')"
                                    class="py-1.5 px-1.5 rounded bg-[#0b4a82] hover:bg-[#07335c] text-white text-[11px] font-semibold transition text-center">
                                    Đặt ngay
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderSelfDrive(tab = 'all') {
            currentSelfDriveTab = tab;
            const grid = document.getElementById('selfDriveGrid');
            const items = PRODUCTS.filter(p => {
                if (p.group !== 'self-drive') return false;
                if (tab === 'all' || tab === 'hop-so') return true;
                return p.subGroup === tab;
            });

            grid.innerHTML = items.map(createProductCardHTML).join('');

            // Cập nhật trạng thái nút tab
            document.querySelectorAll('.subtab-btn').forEach(btn => {
                btn.classList.toggle('active', btn.getAttribute('data-tab') === tab);
            });
        }

        function selectSelfDriveTab(tab) {
            renderSelfDrive(tab);
        }

        function renderOtherSections() {
            const withDriverItems = PRODUCTS.filter(p => p.group === 'with-driver');
            document.getElementById('withDriverGrid').innerHTML = withDriverItems.map(createProductCardHTML).join('');

            const serviceItems = PRODUCTS.filter(p => p.group === 'services');
            document.getElementById('routesServicesGrid').innerHTML = serviceItems.map(createProductCardHTML).join('');
        }

        function renderBlogs() {
            const blogGrid = document.getElementById('blogGrid');
            blogGrid.innerHTML = BLOG_POSTS.map(post => `
                <article class="bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer"
                    onclick="openBlogDetail('${post.id}')">
                    <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img src="${getDriveImageUrl(post.driveId)}"
                             data-drive-id="${post.driveId}"
                             alt="${post.title}"
                             loading="lazy"
                             class="w-full h-full object-cover hover:scale-105 transition duration-300"
                             onerror="handleDriveImgError(this, 'Tin tuc')">
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[11px] text-slate-400 mb-1">${post.date}</div>
                            <h3 class="text-[13.5px] font-bold text-slate-800 leading-snug hover:text-[#0b4a82] mb-1.5">${post.title}</h3>
                            <p class="text-[12px] text-slate-600 leading-relaxed">${post.excerpt}</p>
                        </div>
                        <span class="mt-2.5 inline-block text-[12px] font-semibold text-[#0b4a82]">Đọc tiếp →</span>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           5. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY + VUỐT CẢM ỨNG MOBILE
           ========================================================= */
        let bannerIndex = 0;
        const totalBanners = 2;
        let bannerTimer = null;

        function updateBannerUI() {
            const track = document.getElementById('bannerTrack');
            track.style.transform = `translateX(-${bannerIndex * 100}%)`;

            const dots = document.querySelectorAll('.banner-dot');
            dots.forEach((dot, idx) => {
                if (idx === bannerIndex) {
                    dot.className = 'banner-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-[#f28c18] transition-all';
                } else {
                    dot.className = 'banner-dot w-2.5 h-1.5 md:w-3 md:h-2 rounded-full bg-white/60 transition-all';
                }
            });
        }

        function goToBanner(idx) {
            bannerIndex = (idx + totalBanners) % totalBanners;
            updateBannerUI();
            resetBannerInterval();
        }

        function resetBannerInterval() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(() => {
                bannerIndex = (bannerIndex + 1) % totalBanners;
                updateBannerUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        /* =========================================================
           6. TÌM KIẾM TRỰC TIẾP TRÊN HEADER
           ========================================================= */
        function performSearch(queryText) {
            const keyword = queryText.trim().toLowerCase();
            const resultSection = document.getElementById('searchResultSection');
            const resultGrid = document.getElementById('searchResultGrid');
            const heading = document.getElementById('searchResultHeading');

            if (!keyword) {
                resultSection.classList.add('hidden');
                return;
            }

            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(keyword) ||
                p.categoryLabel.toLowerCase().includes(keyword) ||
                p.desc.toLowerCase().includes(keyword)
            );

            resultSection.classList.remove('hidden');
            heading.textContent = `Kết quả tìm kiếm cho "${queryText.trim()}" (${matched.length} dịch vụ)`;

            if (matched.length === 0) {
                resultGrid.innerHTML = `<div class="col-span-full text-[13px] text-slate-600 py-3">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0775.407.300</strong> để được hỗ trợ tìm xe nhanh!</div>`;
            } else {
                resultGrid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            resultSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearch() {
            document.getElementById('searchInput').value = '';
            document.getElementById('searchResultSection').classList.add('hidden');
        }

        /* =========================================================
           7. GIỎ HÀNG, CHI TIẾT SẢN PHẨM & FORM BÁO GIÁ
           ========================================================= */
        function addToCart(productId) {
            const item = PRODUCTS.find(p => p.id === productId);
            if (!item) return;

            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${item.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400 text-[13px]">
                        Chưa có xe hoặc dịch vụ nào trong giỏ hàng.
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImageUrl(item.driveId)}" data-drive-id="${item.driveId}" alt="${item.name}"
                        class="w-16 h-12 rounded object-cover flex-shrink-0 bg-slate-100"
                        onerror="handleDriveImgError(this, 'Xe')">
                    <div class="flex-1 min-w-0">
                        <div class="text-[12px] font-bold text-slate-800 leading-snug">${item.name}</div>
                        <div class="text-[12px] font-bold text-[#d32f2f] mt-0.5">${formatVND(item.price)}<span class="font-normal text-slate-400">${item.unit}</span></div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-slate-700 font-bold text-xs">−</button>
                            <span class="text-[12px] font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-slate-700 font-bold text-xs">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 dòng xe trước khi đặt!');
                return;
            }
            const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
            closeCart();
            prefillQuote(summary);
            showToast('Đã điền danh sách xe vào form đặt xe bên dưới!');
        }

        function quickOrder(productId) {
            const item = PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            prefillQuote(item.name);
        }

        function prefillQuote(serviceName) {
            const serviceInput = document.getElementById('qService');
            serviceInput.value = serviceName;
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth', block: 'start' });
            setTimeout(() => serviceInput.focus(), 450);
        }

        function highlightProduct(productId) {
            setTimeout(() => {
                const el = document.getElementById(`card-${productId}`);
                if (el) {
                    el.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    el.style.outline = '2px solid #f28c18';
                    setTimeout(() => { el.style.outline = 'none'; }, 1800);
                }
            }, 150);
        }

        function openProductDetail(productId) {
            const item = PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const discount = calcDiscountPercent(item.oldPrice, item.price);
            const body = document.getElementById('detailModalBody');

            body.innerHTML = `
                <div class="relative rounded-lg overflow-hidden aspect-[4/3] bg-slate-100 mb-3.5">
                    ${discount > 0 ? `<span class="fl-sale-badge">-${discount}%</span>` : ''}
                    <img src="${getDriveImageUrl(item.driveId)}" data-drive-id="${item.driveId}" alt="${item.name}"
                        class="w-full h-full object-cover" onerror="handleDriveImgError(this, '${item.name.replace(/'/g, '')}')">
                </div>
                <div class="text-[11px] uppercase font-semibold text-[#0b4a82]">${item.categoryLabel} • ${item.gear}</div>
                <h3 class="text-[17px] font-extrabold text-slate-900 mt-0.5 mb-2">${item.name}</h3>
                <div class="flex items-baseline gap-2.5 mb-3">
                    <span class="text-[13px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                    <span class="text-[18px] font-extrabold text-[#d32f2f]">${formatVND(item.price)}<span class="text-[12px] font-normal text-slate-500">${item.unit}</span></span>
                </div>
                <p class="text-[13px] text-slate-600 leading-relaxed mb-4">${item.desc}</p>
                <div class="grid grid-cols-2 gap-2.5">
                    <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                        class="py-2.5 rounded-lg bg-[#f0f6fc] text-[#0b4a82] border border-[#cce0f5] font-bold text-[13px] hover:bg-[#e1effc]">
                        + Thêm vào giỏ
                    </button>
                    <button type="button" onclick="quickOrder('${item.id}'); closeDetailModal();"
                        class="py-2.5 rounded-lg bg-[#0b4a82] text-white font-bold text-[13px] hover:bg-[#07335c]">
                        Đặt xe ngay
                    </button>
                </div>
            `;
            openDetailModal();
        }

        function openBlogDetail(postId) {
            const post = BLOG_POSTS.find(p => p.id === postId);
            if (!post) return;
            const body = document.getElementById('detailModalBody');

            body.innerHTML = `
                <div class="rounded-lg overflow-hidden aspect-[16/9] bg-slate-100 mb-3.5">
                    <img src="${getDriveImageUrl(post.driveId)}" data-drive-id="${post.driveId}" alt="${post.title}"
                        class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Tin tuc')">
                </div>
                <div class="text-[11.5px] text-slate-400 mb-1">Ngày đăng: ${post.date} • xedananghoian.com</div>
                <h3 class="text-[16px] md:text-[18px] font-extrabold text-[#0b4a82] leading-snug mb-3">${post.title}</h3>
                <p class="text-[13.5px] text-slate-700 leading-relaxed mb-4">${post.content}</p>
                <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-[12.5px] text-slate-700">
                    Cần tư vấn chi tiết lịch trình hoặc đặt xe ngay? Liên hệ Hotline/Zalo: <a href="tel:0775407300" class="font-bold text-[#d32f2f]">0775.407.300</a>.
                </div>
            `;
            openDetailModal();
        }

        function openDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* =========================================================
           8. ĐIỀU KHIỂN MENU MOBILE, GIỎ HÀNG & TOAST
           ========================================================= */
        function openMobileMenu() {
            document.getElementById('mobileMenuOverlay').classList.remove('hidden');
            document.getElementById('mobileMenuDrawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobileMenuOverlay').classList.add('hidden');
            document.getElementById('mobileMenuDrawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(id, btn) {
            const el = document.getElementById(id);
            const isHidden = el.classList.contains('hidden');
            el.classList.toggle('hidden');
            btn.textContent = isHidden ? '−' : '+';
        }

        function openCart() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            box.textContent = msg;
            box.classList.remove('opacity-0');
            box.classList.add('opacity-100');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.remove('opacity-100');
                box.classList.add('opacity-0');
            }, 2800);
        }

        /* =========================================================
           9. KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
           ========================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            renderSelfDrive('all');
            renderOtherSections();
            renderBlogs();
            updateCartUI();
            updateBannerUI();
            resetBannerInterval();

            // Nút chuyển banner
            document.getElementById('bannerPrevBtn').addEventListener('click', () => goToBanner(bannerIndex - 1));
            document.getElementById('bannerNextBtn').addEventListener('click', () => goToBanner(bannerIndex + 1));

            // Hỗ trợ vuốt cảm ứng trên banner (Mobile)
            const heroBanner = document.getElementById('heroBanner');
            let touchStartX = 0;
            heroBanner.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            heroBanner.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToBanner(diff < 0 ? bannerIndex + 1 : bannerIndex - 1);
                }
            }, { passive: true });

            // Mobile Menu & Cart Drawer
            document.getElementById('mobileMenuOpenBtn').addEventListener('click', openMobileMenu);
            document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
            document.getElementById('mobileMenuOverlay').addEventListener('click', closeMobileMenu);

            document.getElementById('cartOpenBtn').addEventListener('click', openCart);
            document.getElementById('cartCloseBtn').addEventListener('click', closeCart);
            document.getElementById('cartOverlay').addEventListener('click', closeCart);

            // Đóng modal khi click nền tối
            document.getElementById('detailModal').addEventListener('click', (e) => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            // Tìm kiếm
            document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
                e.preventDefault();
                performSearch(document.getElementById('searchInput').value);
            });

            // Xử lý gửi Form Báo giá
            document.getElementById('quoteForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const service = document.getElementById('qService').value.trim();
                const date = document.getElementById('qDate').value;
                const pickup = document.getElementById('qPickup').value.trim();

                const body = document.getElementById('detailModalBody');
                body.innerHTML = `
                    <div class="text-center py-2">
                        <div class="w-12 h-12 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto mb-3">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                        </div>
                        <h3 class="text-[16px] font-extrabold text-[#0b4a82] mb-1.5">Gửi yêu cầu báo giá thành công!</h3>
                        <p class="text-[13px] text-slate-600 mb-3">
                            Cảm ơn <strong>${name}</strong>. Chúng tôi đã ghi nhận yêu cầu <strong>${service}</strong>${date ? ` (ngày ${date})` : ''}${pickup ? ` – ${pickup}` : ''} qua số <strong>${phone}</strong>.
                        </p>
                        <div class="flex flex-col sm:flex-row gap-2 justify-center">
                            <a href="https://zalo.me/0775407300" target="_blank" rel="noopener noreferrer"
                                class="px-4 py-2 rounded-lg bg-[#0068ff] text-white text-[12.5px] font-bold">Chat Zalo xác nhận ngay</a>
                            <button type="button" onclick="closeDetailModal()"
                                class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-[12.5px] font-semibold">Đóng lại</button>
                        </div>
                    </div>
                `;
                openDetailModal();
                e.target.reset();
            });
        });
    </script>
</body>
</html>
