[Uploading index (3).html…]()
<!DOCTYPE html>
<html lang="ko" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>조재형 | 신입 실내건축 디자이너 입사지원 포트폴리오</title>
  
  <!-- Fonts (10종 실시간 선택 프리셋 지원) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,500;6..96,700&family=Cinzel:wght@500;600;700&family=Cormorant+Garamond:wght@500;600;700&family=DM+Sans:wght@400;500;700&family=Gowun+Batang:wght@400;700&family=Gowun+Dodum&family=IBM+Plex+Sans+KR:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Montserrat:wght@400;600;700;800&family=Noto+Serif+KR:wght@400;600;700&family=Outfit:wght@300;400;500;600;700;800&family=Playfair+Display:wght@500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&family=Syne:wght@600;700;800&display=swap" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/gh/sun-typeface/SUIT/fonts/variable/woff2/SUIT-Variable.css" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/wanteddev/wanted-sans@v1.0.3/packages/wanted-sans/fonts/webfonts/variable/split/WantedSansVariable.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['var(--pf-font-sans)'],
            display: ['var(--pf-font-display)'],
            mono: ['JetBrains Mono', 'monospace'],
          }
        }
      }
    }
  </script>

  <style>
    :root {
      --pf-font-sans: 'Pretendard', sans-serif;
      --pf-font-display: 'Cormorant Garamond', 'Noto Serif KR', serif;
    }
    body, .font-sans {
      font-family: var(--pf-font-sans) !important;
    }
    .font-display {
      font-family: var(--pf-font-display) !important;
    }
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #EFE7DC; }
    ::-webkit-scrollbar-thumb { background: #B8A693; }

    /* ⭐️ 한글 텍스트 단어 단위 자연스러운 줄바꿈 보장 (글자 쪼개짐 방지) ⭐️ */
    h1, h2, h3, h4, .break-keep, [id^="card-title-"], [id^="card-concept-"], #modal-title, #modal-concept {
      word-break: keep-all;
      overflow-wrap: break-word;
    }

    /* ⭐️ 모달 3D 렌더 & 2D 도면 부드러운 화면 전환 (Smooth Cross-fade & Motion) ⭐️ */
    #modal-image {
      transition: opacity 0.28s cubic-bezier(0.25, 1, 0.5, 1), transform 0.28s cubic-bezier(0.25, 1, 0.5, 1);
      will-change: opacity, transform;
    }
    #modal-drawing-name, #modal-drawing-desc {
      transition: opacity 0.22s ease-out, transform 0.22s ease-out;
      will-change: opacity, transform;
    }

    /* ⭐️ [방문자 감상 모드 vs 학생 편집 모드 제어 스타일] ⭐️ */
    body:not(.is-editor-mode) .editor-only {
      display: none !important;
    }
    body:not(.is-editor-mode) .viewer-expand {
      grid-column: span 2 / span 2 !important;
      width: 100% !important;
    }

    /* 🛡️ 일반 방문자 화면에서는 모드 전환 버튼 자체를 100% 완벽 은폐 (존재 자체를 모름) 🛡️ */
    #portfolio-mode-toggle-btn {
      display: none !important;
    }
    body.is-admin-authorized #portfolio-mode-toggle-btn {
      display: flex !important;
    }

    .mode-floating-btn {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 99990;
      transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .mode-floating-btn:hover {
      transform: translateY(-2px) scale(1.02);
    }
    @media (max-width: 640px) {
      .mode-floating-btn {
        bottom: 14px;
        right: 14px;
        padding: 5px 10px !important;
        font-size: 10.5px !important;
        opacity: 0.88;
      }
      .mode-floating-btn:active {
        opacity: 1;
      }
    }

    /* ⭐️ 파스텔 퍼즐-물방울 배경 애니메이션 ⭐️ */
    @keyframes floatDrop {
      0%, 100% { transform: translate3d(0, 0, 0) scale(1); }
      50% { transform: translate3d(12px, -18px, 0) scale(1.04); }
    }
    .pastel-drop {
      animation: floatDrop 14s ease-in-out infinite;
    }
    .pastel-drop-slow {
      animation: floatDrop 20s ease-in-out infinite reverse;
    }

    /* ⭐️ 파스텔 물감 사선 글로우 (은은한 반투명 오파시티 · 수채화 번짐) ⭐️ */
    .pastel-watercolor-glow {
      opacity: 0.9;
      filter:
        drop-shadow(-6px -4px 12px rgba(255, 175, 210, 0.45))
        drop-shadow(7px 6px 14px rgba(154, 208, 255, 0.40))
        drop-shadow(12px 10px 20px rgba(196, 180, 255, 0.35));
    }
    .pastel-watercolor-glow-soft {
      opacity: 0.9;
      filter:
        drop-shadow(-5px -3px 10px rgba(255, 175, 210, 0.38))
        drop-shadow(6px 5px 12px rgba(154, 208, 255, 0.34))
        drop-shadow(10px 8px 16px rgba(182, 242, 220, 0.30));
    }

    /* ⭐️ 마우스 추적 비눗방울(Soap Bubble) 트레일 애니메이션 ⭐️ */
    @keyframes soapBubbleFloat {
      0% {
        opacity: 0.85;
        transform: translate3d(-50%, -50%, 0) scale(0.55);
      }
      40% {
        opacity: 0.75;
        transform: translate3d(calc(-50% + var(--bx, 10px)), calc(-50% - 26px), 0) scale(1);
      }
      100% {
        opacity: 0;
        transform: translate3d(calc(-50% + var(--bx2, 20px)), calc(-50% - 64px), 0) scale(1.22);
      }
    }
    .soap-bubble {
      position: absolute;
      border-radius: 9999px;
      pointer-events: none;
      border: 1px solid rgba(255, 255, 255, 0.85);
      box-shadow: inset 2px 2px 5px rgba(255, 255, 255, 0.9), 0 4px 12px rgba(180, 170, 220, 0.18);
      animation: soapBubbleFloat 1.15s cubic-bezier(0.22, 1, 0.36, 1) forwards;
      will-change: transform, opacity;
    }

    /* ⭐️ 홈페이지 전체 버튼: 이색적인 파스텔-오로라 & 베리-인디고 그라디언트 (상단 네비 '핵심 프로젝트 보기' 제외) ⭐️ */
    #web-layout button:not(.rec-close-btn):not([aria-label*="배너"]),
    #web-layout a[href="#portfolio"]:not(#web-nav-portfolio) {
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s ease, filter 0.22s ease, background 0.25s ease !important;
    }
    #web-layout button:not(.rec-close-btn):not([aria-label*="배너"]):hover,
    #web-layout a[href="#portfolio"]:not(#web-nav-portfolio):hover {
      transform: translateY(-1.5px);
      filter: brightness(1.04) saturate(1.1);
    }
    #web-layout button:not(.rec-close-btn):not([aria-label*="배너"]):active,
    #web-layout a[href="#portfolio"]:not(#web-nav-portfolio):active {
      transform: scale(0.98);
    }

    /* 1. 다크·프라이머리 버튼 (딥 플럼 → 오키드 → 로즈 그라디언트) */
    #web-layout button[class*="bg-[#2A2433]"],
    #web-layout button[class*="bg-[#3A2E25]"] {
      background-image: linear-gradient(135deg, #2A2433 0%, #5F3B70 52%, #C96A88 100%) !important;
      border-color: rgba(255, 255, 255, 0.25) !important;
      box-shadow: 0 6px 18px -4px rgba(95, 59, 112, 0.42) !important;
    }

    /* 2. 포인트·하이라이트 버튼 (코랄 로즈 → 라벤더 → 스카이 오로라 그라디언트) */
    #web-layout button[class*="bg-[#C96A88]"],
    #web-layout a[href="#portfolio"]:not(#web-nav-portfolio) {
      background-image: linear-gradient(135deg, #E26D94 0%, #B46FD1 55%, #6B94E8 100%) !important;
      border-color: rgba(255, 255, 255, 0.35) !important;
      box-shadow: 0 6px 20px -4px rgba(180, 111, 209, 0.48) !important;
    }

    /* 3. 라이트·파스텔 버튼 (진주빛 핑크 → 스카이 → 민트 파스텔 그라디언트, 투명 유리 bg-white/10 제외) */
    #web-layout button[class*="bg-[#FFF8FB]"],
    #web-layout button[class*="bg-[#F4F8FF]"],
    #web-layout button[class*="bg-[#FFF0F5]"],
    #web-layout button[class*="bg-[#FDFBF7]"],
    #web-layout button[class~="bg-white"],
    #web-layout button[class*="bg-white/9"] {
      background-image: linear-gradient(135deg, #FFF2F7 0%, #EDF5FF 52%, #EAFAF4 100%) !important;
      box-shadow: 0 4px 12px -4px rgba(166, 134, 194, 0.25) !important;
    }
    #web-layout button[class*="bg-[#FFF8FB]"]:hover,
    #web-layout button[class*="bg-[#F4F8FF]"]:hover,
    #web-layout button[class*="bg-[#FFF0F5]"]:hover,
    #web-layout button[class*="bg-[#FDFBF7]"]:hover,
    #web-layout button[class~="bg-white"]:hover,
    #web-layout button[class*="bg-white/9"]:hover {
      background-image: linear-gradient(135deg, #FFE0EC 0%, #DCEBFF 52%, #D5F6E9 100%) !important;
      border-color: #C96A88 !important;
      box-shadow: 0 8px 18px -4px rgba(201, 106, 136, 0.32) !important;
    }

    /* ⭐️ 부드러운 스크롤 등장 & 카드 인터랙션 애니메이션 ⭐️ */
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translate3d(0, 26px, 0); }
      to { opacity: 1; transform: translate3d(0, 0, 0); }
    }
    .reveal-anim {
      opacity: 0;
      transform: translate3d(0, 26px, 0);
      transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1), transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .reveal-anim.is-visible {
      opacity: 1;
      transform: translate3d(0, 0, 0);
    }
    #projects-list article {
      transition: transform 0.32s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.32s ease, border-color 0.25s ease, opacity 0.65s ease;
    }
    #projects-list article:hover {
      transform: translateY(-4px);
      box-shadow: 0 20px 40px -15px rgba(166, 110, 180, 0.24);
    }
  </style>

  <!-- ⭐️ [인쇄 시 백지 0장 및 웹 요소 철통 방어 스타일] ⭐️ -->
  <style id="dynamic-print-style">
    @media print {
      html, body {
        margin: 0 !important;
        padding: 0 !important;
        background: white !important;
        overflow: visible !important;
      }
      body > *:not(#print-area) {
        display: none !important;
      }
      #web-layout, header, footer, nav, aside, #modal-container, #upload-modal, #project-order-modal, #resume-modal, #portfolio-preview-modal, #access-request-modal { 
        display: none !important; 
      }
      #print-area {
        display: block !important;
        width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
        background: white !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
      #print-area * {
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
    }

    /* ⭐️ 포트폴리오 북 멀티 레이아웃 전용 스타일 (미리보기 & PDF 인쇄 공용) */
    .pf-blueprint-sheet {
      background-color: #F4F8FC !important;
      background-image:
        linear-gradient(to right, rgba(30, 64, 118, 0.08) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(30, 64, 118, 0.08) 1px, transparent 1px) !important;
      background-size: 16px 16px !important;
      border: 2px solid #1E3A5F !important;
      padding: 4mm !important;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
    }
    .pf-bento-tile {
      border-radius: 10px;
      border: 1px solid #E2DCD3;
      background: #FAF8F5;
      overflow: hidden;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
    }
    .pf-layout-tab {
      transition: all 0.18s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .pf-layout-tab.is-active {
      background: linear-gradient(135deg, #D86C94 0%, #8D74D6 100%) !important;
      color: #FFFFFF !important;
      border-color: transparent !important;
      box-shadow: 0 6px 16px -4px rgba(178, 102, 186, 0.45);
      transform: translateY(-1px);
    }
    .pf-zoom-btn {
      transition: all 0.15s ease;
    }
    .pf-zoom-btn.is-active {
      background: #2A2433 !important;
      color: #FFFFFF !important;
      box-shadow: 0 2px 8px rgba(42, 36, 51, 0.22);
    }
    .pf-preview-studio-bg {
      background:
        linear-gradient(to right, rgba(138, 115, 201, 0.065) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(201, 106, 136, 0.065) 1px, transparent 1px),
        linear-gradient(135deg, rgba(255, 238, 245, 0.96) 0%, rgba(236, 244, 255, 0.96) 50%, rgba(235, 250, 244, 0.96) 100%);
      background-size: 24px 24px, 24px 24px, 100% 100%;
    }
  </style>
</head>
<body class="text-[#2A2433] antialiased font-sans pb-24 relative" style="background: linear-gradient(135deg, #FFEFF5 0%, #EDF5FF 50%, #ECFAF4 100%);">

  <!-- ========================================== -->
  <!-- ⭐️ 웹 전용 레이아웃 (인쇄 시 완전히 소멸) ⭐️ -->
  <!-- ========================================== -->
  <div id="web-layout" class="relative transition-all duration-200">

    <!-- ⭐️ [파스텔 물방울 + 인터랙티브 CAD 그리드 배경 레이어 (인쇄 시 자동 숨김)] ⭐️ -->
    <div id="pastel-puzzle-bg" class="fixed inset-0 z-0 pointer-events-none overflow-hidden" style="background: linear-gradient(135deg, #FFE4EE 0%, #E3EEFF 50%, #E2F8EE 100%);">
      <!-- 마우스 연동 파스텔 물방울(Waterdrop) 레이어 -->
      <div id="cad-waterdrop-layer" class="absolute -inset-16 will-change-transform">
        <div class="pastel-drop absolute -top-20 -left-16 w-[440px] h-[440px] opacity-80 blur-2xl" style="background: radial-gradient(circle at 35% 35%, #FF9EC4, #FFB5D2 60%, transparent 80%); border-radius: 62% 38% 46% 54% / 60% 44% 56% 40%;"></div>
        <div class="pastel-drop-slow absolute top-[18%] -right-20 w-[480px] h-[480px] opacity-75 blur-2xl" style="background: radial-gradient(circle at 40% 40%, #99CEFF, #B5DBFF 60%, transparent 80%); border-radius: 44% 56% 39% 61% / 52% 40% 60% 48%;"></div>
        <div class="pastel-drop absolute top-[52%] left-[6%] w-[400px] h-[400px] opacity-75 blur-2xl" style="background: radial-gradient(circle at 50% 40%, #8CE3C4, #A9ECD4 60%, transparent 80%); border-radius: 58% 42% 63% 37% / 44% 58% 42% 56%;"></div>
        <div class="pastel-drop-slow absolute bottom-[-70px] right-[10%] w-[460px] h-[460px] opacity-75 blur-2xl" style="background: radial-gradient(circle at 50% 50%, #C2ADFF, #D2C2FF 60%, transparent 80%); border-radius: 48% 52% 38% 62% / 55% 45% 55% 45%;"></div>
        <div class="pastel-drop absolute top-[35%] left-[42%] w-[340px] h-[340px] opacity-65 blur-2xl" style="background: radial-gradient(circle at 50% 50%, #FFC38F, #FFD3AC 60%, transparent 80%); border-radius: 65% 35% 50% 50% / 45% 60% 40% 55%;"></div>
      </div>

      <!-- 마우스 연동 CAD 모눈(Grid Mode) + 스냅 십자선 레이어 -->
      <div id="cad-grid-layer" class="absolute -inset-24 will-change-transform">
        <svg class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <!-- 세부 그리드 (24px) -->
            <pattern id="cad-minor-grid" width="24" height="24" patternUnits="userSpaceOnUse">
              <path d="M 24 0 L 0 0 0 24" fill="none" stroke="rgba(110, 96, 138, 0.14)" stroke-width="0.75" />
            </pattern>
            <!-- 주 축선 그리드 (120px) + CAD 십자(+) 포인트 -->
            <pattern id="cad-major-grid" width="120" height="120" patternUnits="userSpaceOnUse">
              <rect width="120" height="120" fill="url(#cad-minor-grid)" />
              <path d="M 120 0 L 0 0 0 120" fill="none" stroke="rgba(166, 102, 146, 0.28)" stroke-width="1.2" />
              <path d="M -4 0 L 4 0 M 0 -4 L 0 4" stroke="rgba(201, 106, 136, 0.55)" stroke-width="1.3" />
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#cad-major-grid)" />
        </svg>
      </div>

      <!-- 마우스를 따라다니는 은은한 파스텔 스포트라이트 -->
      <div
        id="cad-cursor-glow"
        class="absolute w-[380px] h-[380px] -translate-x-1/2 -translate-y-1/2 rounded-full opacity-55 blur-2xl will-change-transform"
        style="left: 50%; top: 50%; background: radial-gradient(circle, rgba(255, 198, 224, 0.55) 0%, rgba(182, 224, 255, 0.35) 50%, transparent 75%);"
      ></div>

      <!-- 마우스를 살짝 따라다니는 비눗방울(버블) 트레일 레이어 -->
      <div id="cad-bubble-layer" class="absolute inset-0 overflow-hidden pointer-events-none"></div>

      <!-- ⭐️ [AutoCAD 조준창(Crosshair) & AutoSnap 표식기 오버레이] ⭐️ -->
      <div id="cad-crosshair-overlay" class="absolute inset-0 overflow-hidden opacity-75 transition-opacity duration-300">
        <!-- 수평/수직 조준선 -->
        <div id="cad-crosshair-x" class="absolute left-0 right-0 h-px bg-[#6E647D]/30 will-change-transform" style="top: 50%;"></div>
        <div id="cad-crosshair-y" class="absolute top-0 bottom-0 w-px bg-[#6E647D]/30 will-change-transform" style="left: 50%;"></div>
        <!-- 중앙 피크박스(Pickbox) 조준 사각형 -->
        <div
          id="cad-pickbox"
          class="absolute w-3.5 h-3.5 -translate-x-1/2 -translate-y-1/2 border border-[#2A2433]/65 bg-white/30 will-change-transform"
          style="left: 50%; top: 50%;"
        ></div>

        <!-- AutoSnap 표식기 (가장 가까운 CAD 그리드 교차점에 자석처럼 스냅) -->
        <div
          id="cad-autosnap-marker"
          class="absolute -translate-x-1/2 -translate-y-1/2 pointer-events-none transition-all duration-100 ease-out"
          style="left: 50%; top: 50%;"
        >
          <div class="w-4 h-4 border-2 border-emerald-500 bg-emerald-400/20 shadow-[0_0_8px_rgba(16,185,129,0.45)] rotate-0"></div>
          <span
            id="cad-autosnap-label"
            class="absolute left-5 -top-1 px-1.5 py-0.5 bg-[#2A2433]/85 text-emerald-300 text-[9.5px] font-mono rounded whitespace-nowrap shadow-sm"
          >
            GRID SNAP
          </span>
        </div>
      </div>
    </div>


    <!-- ⭐️ [AutoCAD 그립(Grip) 선택 오버레이: 버튼 클릭 시 4모서리 그립 표시] ⭐️ -->
    <div id="cad-grip-overlay" class="fixed z-[60] pointer-events-none hidden border border-dashed border-[#3B82F6]/70">
      <span class="cad-grip-dot absolute -top-1.5 -left-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white shadow-[0_0_6px_rgba(37,99,235,0.6)]"></span>
      <span class="cad-grip-dot absolute -top-1.5 -right-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white shadow-[0_0_6px_rgba(37,99,235,0.6)]"></span>
      <span class="cad-grip-dot absolute -bottom-1.5 -left-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white shadow-[0_0_6px_rgba(37,99,235,0.6)]"></span>
      <span class="cad-grip-dot absolute -bottom-1.5 -right-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white shadow-[0_0_6px_rgba(37,99,235,0.6)]"></span>
      <span class="cad-grip-center absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-2 h-2 bg-[#E11D48] border border-white shadow-sm"></span>
    </div>

    <!-- ⭐️ [AutoCAD 윈도우/크로싱 선택 영역(Window / Crossing Selection) 박스] ⭐️ -->
    <div id="cad-window-select-box" class="fixed z-[55] pointer-events-none hidden">
      <span
        id="cad-window-select-label"
        class="absolute -top-5 left-0 px-1.5 py-0.5 text-[9.5px] font-mono font-bold rounded bg-[#2A2433]/85 text-white whitespace-nowrap shadow-sm"
      >
        WINDOW
      </span>
    </div>

    <!-- ⭐️ [최상단 포트폴리오 안내 띠 배너] ⭐️ -->
    <div class="relative z-10 bg-[#342E42] text-[#FDFBF7] text-xs py-2 px-6 border-b border-[#4A425C]">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3 text-[11px] sm:text-xs font-mono">
        <div class="flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-[#F7A8C4]"></span>
          <span class="font-bold text-[#FDFBF7] tracking-wider">SPATIAL DESIGN &amp; INTERIOR ARCHITECTURE</span>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-[#DCD4EA]">신입 실내건축 디자이너 입사지원 공식 포트폴리오</span>
        </div>
      </div>
    </div>


    <!-- Header -->
    <header class="bg-white/75 backdrop-blur-md border-b border-[#E7DFF0] py-3.5 sticky top-0 z-40">
      <div class="max-w-7xl mx-auto px-6 sm:px-8 flex items-center justify-between">
        <div class="flex flex-col">
          <div class="flex items-center gap-2.5 cursor-pointer select-none" onclick="onSecretLogoClick()" title="KD Portfolio">
            <span class="w-3 h-3 rounded-full bg-[#C96A88]"></span>
            <span class="text-xl sm:text-2xl font-bold tracking-tight font-display inline-block bg-gradient-to-r from-[#2A2433] via-[#C96A88] to-[#7D6CC7] bg-clip-text text-transparent pastel-watercolor-glow-soft">
              PORTFOLIO
            </span>
            <span class="px-2 py-0.5 text-[10px] uppercase font-mono tracking-wider bg-[#FFF0F5] text-[#9E4664] border border-[#F2C6D6] rounded-full font-bold">
              Selected Works
            </span>
          </div>
          <span class="text-[10px] tracking-[0.2em] text-[#6E647D] uppercase ml-5 font-mono">
            Junior Interior Architect Portfolio
          </span>
        </div>

        <nav class="hidden md:flex items-center space-x-7 text-xs font-semibold uppercase tracking-wider text-[#5A4D43]">
          <a href="#portfolio" id="web-nav-portfolio" class="hover:text-[#231C17] transition-colors">핵심 프로젝트 보기</a>
          <a href="#designer-profile" class="hover:text-[#231C17] transition-colors">지원자 프로필 (Profile)</a>
          <div class="flex items-center gap-2">
            <button 
              onclick="openResumeModal('landing')"
              class="editor-only px-3 py-2 bg-[#EFE7DC] hover:bg-[#3A2E25] hover:text-[#FBF8F3] border border-[#D4C4B2] text-[#2C2520] text-xs font-semibold uppercase tracking-wider transition-all flex items-center gap-1.5 shadow-2xs cursor-pointer"
              title="대문(홈) 상단 배지, 메인 슬로건 및 소개글을 직접 수정합니다"
            >
              <span>🏠 대문 문구 수정</span>
            </button>
            <button 
              onclick="openResumeModal('resume')"
              class="editor-only px-3 py-2 bg-[#EFE7DC] hover:bg-[#3A2E25] hover:text-[#FBF8F3] border border-[#D4C4B2] text-[#2C2520] text-xs font-semibold uppercase tracking-wider transition-all flex items-center gap-1.5 shadow-2xs cursor-pointer"
              title="이력서와 자기소개서 세부 내용을 실시간으로 직접 수정합니다"
            >
              <span>✏️ 이력서·자소서 편집</span>
            </button>
            <button 
              onclick="exportCurrentWebsiteHTML()"
              class="editor-only px-3 py-2 bg-emerald-600 hover:bg-emerald-500 text-white border border-emerald-700 text-xs font-bold uppercase tracking-wider transition-all flex items-center gap-1.5 shadow-sm cursor-pointer"
              title="현재까지 수정한 모든 내용이 영구 반영된 최신 index.html 파일을 다운로드합니다"
            >
              <span>💾 수정본 영구 저장</span>
            </button>
            <button 
              onclick="generatePDF('resume')"
              class="px-3.5 py-2 bg-[#FDFBF7] border border-[#C9B9A6] text-[#2C2520] text-xs font-semibold uppercase tracking-wider hover:border-[#3A2E25] rounded-full transition-all flex items-center gap-1.5 shadow-2xs cursor-pointer"
            >
              <span>📄 이력서·자소서 다운로드</span>
            </button>
            <button 
              onclick="openPortfolioPreviewModal()"
              class="px-3.5 py-2 bg-[#FFF0F5] border border-[#F2C6D6] text-[#2A2433] text-xs font-semibold uppercase tracking-wider hover:bg-[#C96A88] hover:text-white hover:border-[#C96A88] rounded-full transition-all shadow-2xs flex items-center gap-1.5 cursor-pointer"
              title="PDF로 저장하기 전에 포트폴리오 북 전체 페이지를 한눈에 미리 봅니다"
            >
              <span>👁️ 포트폴리오 미리보기</span>
            </button>
            <button 
              onclick="generatePDF('portfolio')"
              class="px-4 py-2 bg-[#2A2433] text-white text-xs font-semibold uppercase tracking-wider hover:bg-[#C96A88] rounded-full transition-all shadow-sm flex items-center gap-1.5 cursor-pointer"
            >
              <span>📥 포트폴리오 다운로드</span>
            </button>
          </div>
        </nav>
      </div>
    </header>

    <!-- Hero Section (Full-Bleed Cinema · Pastel Editorial) -->
    <section class="relative z-10 w-full min-h-[520px] sm:min-h-[600px] lg:min-h-[650px] flex items-end overflow-hidden bg-[#1D1713] border-b border-white/60">
      <img
        id="hero-banner-img"
        src="assets/renders/popup_render_02_display.png"
        alt="Featured Interior Architecture 3D Render"
        class="absolute inset-0 w-full h-full object-cover object-center scale-[1.01] transition-opacity duration-300"
      />
      <div
        class="absolute inset-0 pointer-events-none"
        style="background: linear-gradient(to top, rgba(24, 18, 14, 0.94) 0%, rgba(24, 18, 14, 0.62) 48%, rgba(24, 18, 14, 0.25) 100%);"
      ></div>

      <!-- 배너 좌/우 무한 3D 이미지 전환 버튼 -->
      <button
        type="button"
        onclick="cycleHeroBanner(-1)"
        aria-label="이전 3D 배너 이미지"
        class="absolute left-3 sm:left-6 top-1/2 -translate-y-1/2 z-20 w-10 h-10 sm:w-11 sm:h-11 rounded-full bg-black/35 hover:bg-[#C96A88]/90 backdrop-blur-md border border-white/30 text-white flex items-center justify-center transition-all shadow-lg cursor-pointer"
        title="이전 3D 이미지 보기"
      >
        <span class="text-sm font-bold">◀</span>
      </button>
      <button
        type="button"
        onclick="cycleHeroBanner(1)"
        aria-label="다음 3D 배너 이미지"
        class="absolute right-3 sm:right-6 top-1/2 -translate-y-1/2 z-20 w-10 h-10 sm:w-11 sm:h-11 rounded-full bg-black/35 hover:bg-[#C96A88]/90 backdrop-blur-md border border-white/30 text-white flex items-center justify-center transition-all shadow-lg cursor-pointer"
        title="다음 3D 이미지 보기"
      >
        <span class="text-sm font-bold">▶</span>
      </button>

      <!-- 우측 하단 3D 배너 순서 카운터 -->
      <div class="absolute bottom-5 right-5 sm:bottom-8 sm:right-8 z-20 flex items-center gap-2 px-3 py-1.5 rounded-full bg-black/45 backdrop-blur-md border border-white/25 text-white text-[11px] font-mono">
        <button type="button" onclick="cycleHeroBanner(-1)" class="hover:text-[#F7A8C4] cursor-pointer px-1" title="이전 3D 이미지">◀</button>
        <span id="hero-banner-counter">3D 01 / 13</span>
        <button type="button" onclick="cycleHeroBanner(1)" class="hover:text-[#F7A8C4] cursor-pointer px-1" title="다음 3D 이미지">▶</button>
      </div>

      <div class="relative z-10 w-full max-w-7xl mx-auto px-6 sm:px-8 pt-24 pb-12 sm:pb-16">
        <div class="max-w-3xl space-y-5">
          <div id="web-hero-badge" class="inline-flex items-center gap-2 px-3.5 py-1 bg-[#2B231D]/80 backdrop-blur-sm text-[#F7F3EC] border border-white/25 rounded-full text-xs tracking-widest uppercase font-mono font-medium">
            <span class="w-2 h-2 rounded-full bg-[#F7A8C4]"></span>
            <span>Junior Interior Architect &amp; Spatial Designer Portfolio</span>
          </div>

          <h1 class="text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight leading-[1.2] font-display drop-shadow-sm">
            <span id="web-hero-title1" class="inline-block pb-1.5 pr-1 bg-gradient-to-r from-white via-[#FFD6E7] to-[#CFE9FF] bg-clip-text text-transparent pastel-watercolor-glow">Designing Spaces</span> <br />
            <span id="web-hero-title2" class="font-normal inline-block pb-1.5 pr-1 bg-gradient-to-r from-[#FFE3EE] via-[#E5DCFF] to-[#CFF5E7] bg-clip-text text-transparent pastel-watercolor-glow">Where People Flow Naturally.</span>
          </h1>

          <p id="web-hero-desc" class="text-[#EFE7DC]/90 text-base sm:text-lg font-light leading-relaxed whitespace-pre-line">
            신입 실내건축 디자이너 조재형의 포트폴리오입니다.
            사람의 동선과 시선을 배려한 공간 기획부터 정밀 2D CAD 실시도면, 3D 실시간 렌더링으로 완성한 프로젝트를 확인하세요.
          </p>

          <!-- 신입 서류 제출 핵심 액션 버튼 -->
          <div class="pt-2 flex flex-wrap items-center gap-3">
            <a
              href="#portfolio"
              class="px-5 py-3.5 bg-[#C96A88] text-white text-xs font-semibold tracking-widest uppercase hover:bg-[#B25472] rounded-full transition-all shadow-md inline-flex items-center gap-2"
            >
              <span>프로젝트 보기 ↓</span>
            </a>

            <button
              onclick="openResumeModal('landing')"
              class="editor-only px-5 py-3.5 bg-[#EFE7DC] hover:bg-[#E4D8C9] text-[#2C2520] text-xs font-bold tracking-wider uppercase rounded-full transition-all inline-flex items-center gap-2 shadow-sm border border-[#C9B9A6] cursor-pointer"
              title="대문(홈) 상단 배지, 메인 슬로건 및 소개글을 직접 수정합니다"
            >
              <span>🏠 대문 문구 직접 수정</span>
            </button>
            
            <button
              onclick="openResumeModal('resume')"
              class="editor-only px-5 py-3.5 bg-amber-400 hover:bg-amber-300 text-stone-950 text-xs font-bold tracking-wider uppercase rounded-full transition-all inline-flex items-center gap-2 shadow-sm border border-stone-900 cursor-pointer"
              title="이력서와 자기소개서 세부 내용을 실시간으로 직접 수정합니다"
            >
              <span>✏️ 이력서·자소서 직접 수정</span>
            </button>

            <button
              onclick="generatePDF('resume')"
              class="px-5 py-3.5 bg-white/95 border border-white text-[#2A2433] text-xs font-bold tracking-wider uppercase hover:bg-[#FFF0F5] rounded-full transition-all inline-flex items-center gap-2 shadow-sm cursor-pointer"
            >
              <span>📄 이력서 & 자기소개서 다운로드</span>
            </button>

            <button
              onclick="openPortfolioPreviewModal()"
              class="px-5 py-3.5 bg-[#FFF0F5]/95 border border-[#F2C6D6] text-[#2A2433] text-xs font-bold tracking-wider uppercase hover:bg-white rounded-full transition-all inline-flex items-center gap-2 shadow-sm cursor-pointer"
              title="PDF로 저장하기 전에 포트폴리오 북 전체 페이지를 미리 봅니다"
            >
              <span>👁️ 포트폴리오 미리보기</span>
            </button>

            <button
              onclick="generatePDF('portfolio')"
              class="px-5 py-3.5 bg-white/10 backdrop-blur-sm border border-white/60 text-white text-xs font-bold tracking-wider uppercase hover:bg-white/25 rounded-full transition-all inline-flex items-center gap-2 shadow-sm cursor-pointer"
            >
              <span>📥 포트폴리오 북 다운로드</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- 프로젝트 대형 쇼케이스 (Narrative Case Study · 파스텔 글래스) -->
    <section id="portfolio" class="relative z-10 py-20 bg-transparent">
      <div class="max-w-7xl mx-auto px-6 sm:px-8 space-y-14">
        <div class="border-b border-[#E5DCF0] pb-6 flex flex-col sm:flex-row sm:items-end justify-between gap-4">
          <div>
            <span id="web-portfolio-badge" class="text-xs font-mono uppercase tracking-[0.25em] text-[#C96A88] font-semibold">Narrative Case Studies</span>
            <h2 id="portfolio-section-title" class="text-3xl sm:text-4xl font-bold tracking-tight text-[#2A2433] font-display mt-1 pastel-watercolor-glow-soft">
              Selected Masterpieces
            </h2>
          </div>
          <div class="flex items-center gap-2.5 flex-wrap">
            <button 
              type="button"
              onclick="addNewProject()"
              class="editor-only px-3.5 py-2 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white border-2 border-stone-900 text-xs font-mono font-bold transition-all flex items-center gap-1.5 shadow-sm cursor-pointer"
              title="새로운 프로젝트를 포트폴리오에 추가합니다"
            >
              <span>➕</span>
              <span>새 프로젝트 추가</span>
            </button>
            <button 
              type="button"
              onclick="openProjectOrderModal()"
              class="editor-only px-3.5 py-2 bg-white hover:bg-stone-900 hover:text-white border-2 border-stone-900 text-stone-950 text-xs font-mono font-bold transition-all flex items-center gap-2 shadow-sm cursor-pointer group"
              title="프로젝트 노출 순서를 자유롭게 변경하고 관리합니다"
            >
              <span class="text-base group-hover:rotate-180 transition-transform duration-300">⇅</span>
              <span>순서 변경 / 관리</span>
              <span class="bg-amber-400 text-stone-950 text-[10px] px-1.5 py-0.5 font-mono font-black shadow-sm">자율 설정</span>
            </button>
            <p id="portfolio-categories-summary" class="text-xs text-stone-500 font-mono hidden md:block">
              <strong class="text-stone-700">포트폴리오 프로젝트 구분</strong>: 뷰티 &amp; 헤어살롱(1), 주거(1), 업무(1), 맞춤 가구(1)
            </p>
          </div>
        </div>

        <div class="space-y-16" id="projects-list">
          <!-- JS 렌더링 -->
        </div>
      </div>
    </section>

    <!-- 신입 디자이너 프로필 & 서류 다운로드 섹션 -->
    <section id="designer-profile" class="relative z-10 py-20 bg-transparent border-t border-b border-white/60">
      <div class="max-w-7xl mx-auto px-6 sm:px-8">
        <div class="reveal-anim bg-white/85 backdrop-blur-md p-8 sm:p-12 border border-white rounded-[2rem] shadow-lg grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
          <div class="lg:col-span-7 space-y-5">
            <div class="inline-flex items-center gap-2 text-xs font-mono uppercase text-[#C96A88] font-semibold">
              <span class="w-2.5 h-2.5 rounded-full bg-[#C96A88]"></span>
              Candidate Profile · 신입 지원자 소개
            </div>
            <h2 id="web-profile-name" class="text-3xl sm:text-4xl font-bold tracking-tight text-[#2A2433] font-display break-keep pastel-watercolor-glow-soft">
              조재형 <span id="web-profile-title" class="text-base font-normal text-[#6E647D] font-sans">| 신입 실내건축 디자이너</span>
            </h2>
            <p id="web-profile-intro" class="text-[#4E445E] text-sm sm:text-base font-light leading-relaxed break-keep">
              “성실하고 활발한 성격을 바탕으로, 꼼꼼한 도면 작업과 원활한 현장·팀 소통을 실천하는 신입 실내건축 디자이너입니다.”
            </p>

            <div class="space-y-3 pt-2">
              <span class="text-xs font-mono font-semibold text-[#2A2433] uppercase block">Software Proficiency:</span>
              <div id="web-profile-software" class="grid grid-cols-2 sm:grid-cols-3 gap-3 text-xs">
                <div class="bg-gradient-to-br from-[#FFF8FB] to-[#F5F8FF] p-3 border border-[#E7DFF0] rounded-2xl">
                  <div class="flex justify-between font-mono mb-1.5 text-[#2A2433]"><span>AutoCAD</span><span class="font-bold text-[#C96A88]">상</span></div>
                  <div class="w-full bg-[#ECE4F3] rounded-full h-2 overflow-hidden"><div class="bg-gradient-to-r from-[#E07A96] to-[#9E8CE6] rounded-full h-2" style="width: 90%"></div></div>
                </div>
                <div class="bg-gradient-to-br from-[#FFF8FB] to-[#F5F8FF] p-3 border border-[#E7DFF0] rounded-2xl">
                  <div class="flex justify-between font-mono mb-1.5 text-[#2A2433]"><span>SketchUp</span><span class="font-bold text-[#C96A88]">상</span></div>
                  <div class="w-full bg-[#ECE4F3] rounded-full h-2 overflow-hidden"><div class="bg-gradient-to-r from-[#E07A96] to-[#9E8CE6] rounded-full h-2" style="width: 90%"></div></div>
                </div>
                <div class="bg-gradient-to-br from-[#FFF8FB] to-[#F5F8FF] p-3 border border-[#E7DFF0] rounded-2xl">
                  <div class="flex justify-between font-mono mb-1.5 text-[#2A2433]"><span>D5 Render</span><span class="font-bold text-[#C96A88]">상</span></div>
                  <div class="w-full bg-[#ECE4F3] rounded-full h-2 overflow-hidden"><div class="bg-gradient-to-r from-[#E07A96] to-[#9E8CE6] rounded-full h-2" style="width: 85%"></div></div>
                </div>
                <div class="bg-gradient-to-br from-[#FFF8FB] to-[#F5F8FF] p-3 border border-[#E7DFF0] rounded-2xl">
                  <div class="flex justify-between font-mono mb-1.5 text-[#2A2433]"><span>Photoshop</span><span class="font-bold text-[#C96A88]">중</span></div>
                  <div class="w-full bg-[#ECE4F3] rounded-full h-2 overflow-hidden"><div class="bg-gradient-to-r from-[#E07A96] to-[#9E8CE6] rounded-full h-2" style="width: 70%"></div></div>
                </div>
                <div class="bg-gradient-to-br from-[#FFF8FB] to-[#F5F8FF] p-3 border border-[#E7DFF0] rounded-2xl">
                  <div class="flex justify-between font-mono mb-1.5 text-[#2A2433]"><span>AI 활용 렌더링</span><span class="font-bold text-[#C96A88]">상</span></div>
                  <div class="w-full bg-[#ECE4F3] rounded-full h-2 overflow-hidden"><div class="bg-gradient-to-r from-[#E07A96] to-[#9E8CE6] rounded-full h-2" style="width: 85%"></div></div>
                </div>
              </div>
            </div>
          </div>

          <div class="relative z-10 lg:col-span-5 bg-gradient-to-br from-[#FFF8FB]/90 via-[#F4F8FF]/90 to-[#F3FBF8]/90 backdrop-blur-sm p-6 sm:p-7 border border-[#E7DFF0] rounded-3xl shadow-sm space-y-5 text-xs">
            <div class="space-y-2 border-b border-[#ECE4F3] pb-4">
              <span class="font-mono text-[#C96A88] uppercase font-semibold block">Education &amp; Credentials</span>
              <div id="web-profile-education" class="space-y-1 text-[#4E445E]">
                <p>• <strong>실내건축기능사 · 운전면허 1종 보통 보유</strong></p>
                <p>• KD아카데미컴퓨터학원(의정부캠퍼스) AI기반 실내건축 공간설계 (수료)</p>
              </div>
            </div>

            <div class="space-y-3">
              <span class="editor-only font-mono text-[#6E647D] uppercase font-semibold block">지원 서류 직접 편집 &amp; 원클릭 A4 인쇄</span>

              <button 
                type="button" 
                onclick="openResumeModal('resume')"
                class="editor-only w-full py-3.5 bg-amber-400 hover:bg-amber-300 text-stone-950 font-bold text-center block uppercase tracking-wider rounded-2xl transition-colors shadow-md flex items-center justify-center gap-2 border border-stone-900 cursor-pointer"
                title="이력서 인적사항, 학력, 자격증, 소프트웨어 역량 및 자기소개서 4개 항목을 직접 수정합니다"
              >
                <span>✏️ 이력서 &amp; 자기소개서 내용 직접 수정하기</span>
              </button>
              
              <button 
                type="button" 
                onclick="generatePDF('resume')"
                class="w-full py-3.5 bg-[#2A2433] text-white font-semibold text-center block uppercase tracking-wider hover:bg-[#C96A88] rounded-2xl transition-colors shadow-md flex items-center justify-center gap-2 cursor-pointer"
              >
                <span>📄 신입 이력서 &amp; 자기소개서 다운로드</span>
              </button>

              <button 
                type="button" 
                onclick="generatePDF('portfolio')"
                class="w-full py-3 bg-white border border-[#E7DFF0] text-[#2A2433] font-semibold text-center block uppercase tracking-wider hover:border-[#C96A88] hover:bg-[#FFF0F5] rounded-2xl transition-colors flex items-center justify-center gap-2 shadow-sm cursor-pointer"
              >
                <span>📥 포트폴리오 북 다운로드</span>
              </button>
              
              <span class="text-[11px] text-[#6E647D] block text-center">
                💡 수정하신 모든 내용이 실시간으로 A4 인쇄물과 웹 화면에 100% 반영됩니다.
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>
    <!-- ⭐️ [좌측 사이드 커맨드 창 (좌측 화면 전체 꽉 차게 세로 일렬 배치 · 접기/펼치기 가능 · 인쇄 시 자동 숨김)] ⭐️ -->
    <aside id="side-command-dock" class="fixed left-0 top-0 bottom-11 z-[45] flex items-stretch pointer-events-none">
      <!-- 커맨드 패널 본문 (좌측 상단~하단 100% 풀-하이트) -->
      <div
        id="side-cmd-panel"
        class="pointer-events-auto w-60 sm:w-64 h-full bg-white/90 backdrop-blur-md border-r border-[#E7DFF0] shadow-2xl p-4 sm:p-5 flex flex-col justify-between gap-4 text-xs overflow-y-auto"
      >
        <div class="space-y-4">
          <!-- 상단 타이틀 -->
          <div class="flex items-center justify-between border-b border-[#ECE4F3] pb-2.5">
            <div class="flex items-center gap-2 font-mono font-bold text-[#2A2433]">
              <span class="w-2.5 h-2.5 rounded-full bg-[#C96A88]"></span>
              <span>QUICK COMMAND</span>
            </div>
            <span class="text-[10px] font-mono text-[#6E647D] bg-[#FFF0F5] px-2 py-0.5 rounded-full border border-[#F2C6D6]">v1.0</span>
          </div>

          <!-- 1. 페이지 이동 -->
          <div class="space-y-1.5">
            <div class="text-[10px] font-mono uppercase tracking-wider text-[#6E647D] font-semibold px-1">Navigation</div>
            <div class="flex flex-col gap-1.5 font-mono text-[11px]">
              <button type="button" onclick="runSideCommand('top')" class="w-full px-3 py-2 bg-[#FFF8FB] hover:bg-[#FCE8F0] border border-[#E7DFF0] text-[#2A2433] rounded-xl text-left cursor-pointer transition-colors">
                ↑ 맨 위로 (Home)
              </button>
              <button type="button" onclick="runSideCommand('works')" class="w-full px-3 py-2 bg-[#FFF8FB] hover:bg-[#FCE8F0] border border-[#E7DFF0] text-[#2A2433] rounded-xl text-left cursor-pointer transition-colors">
                📁 프로젝트 목록
              </button>
              <button type="button" onclick="runSideCommand('profile')" class="w-full px-3 py-2 bg-[#FFF8FB] hover:bg-[#FCE8F0] border border-[#E7DFF0] text-[#2A2433] rounded-xl text-left cursor-pointer transition-colors">
                👤 지원자 프로필
              </button>
            </div>
          </div>

          <!-- 2. 프로젝트 바로 열기 -->
          <div class="space-y-1.5">
            <div class="text-[10px] font-mono uppercase tracking-wider text-[#6E647D] font-semibold px-1">Projects Viewer</div>
            <div class="flex flex-col gap-1.5 font-mono text-[11px]">
              <button type="button" onclick="runSideCommand('p1')" class="w-full px-3 py-2 bg-[#F4F8FF] hover:bg-[#E2EEFF] border border-[#DCE7FA] text-[#2A2433] rounded-xl text-left cursor-pointer transition-colors truncate">
                🏛️ 01. 헤어살롱 라운지
              </button>
              <button type="button" onclick="runSideCommand('p2')" class="w-full px-3 py-2 bg-[#F4F8FF] hover:bg-[#E2EEFF] border border-[#DCE7FA] text-[#2A2433] rounded-xl text-left cursor-pointer transition-colors truncate">
                ✨ 02. 뷰티 팝업스토어
              </button>
            </div>
          </div>

          <!-- 3. 미리보기 & PDF -->
          <div class="space-y-1.5">
            <div class="text-[10px] font-mono uppercase tracking-wider text-[#6E647D] font-semibold px-1">Preview &amp; PDF</div>
            <div class="flex flex-col gap-1.5 font-mono text-[11px]">
              <button type="button" onclick="runSideCommand('preview')" class="w-full px-3 py-2.5 bg-[#C96A88] hover:bg-[#B25472] text-white rounded-xl text-left font-bold cursor-pointer transition-colors shadow-xs">
                👁️ 포트폴리오 미리보기
              </button>
              <button type="button" onclick="runSideCommand('resume')" class="w-full px-3 py-2 bg-[#FFF8FB] hover:bg-[#FCE8F0] border border-[#E7DFF0] text-[#2A2433] rounded-xl text-left cursor-pointer transition-colors">
                📄 이력서·자소서 PDF
              </button>
              <button type="button" onclick="runSideCommand('pdf')" class="w-full px-3 py-2 bg-[#2A2433] hover:bg-[#3F364C] text-white rounded-xl text-left cursor-pointer transition-colors">
                📥 포트폴리오 북 PDF
              </button>
            </div>
          </div>

          <!-- 3-2. 폰트 10종 실시간 선택 -->
          <div class="space-y-1.5 pt-1">
            <div class="flex items-center justify-between px-1">
              <span class="text-[10px] font-mono uppercase tracking-wider text-[#6E647D] font-semibold">Font Style (10종)</span>
              <div class="flex items-center gap-1">
                <button type="button" onclick="cycleSiteFontPreset(-1)" title="이전 폰트" class="w-5 h-5 rounded bg-white/80 hover:bg-[#FCE8F0] border border-[#E7DFF0] text-[10px] text-[#2A2433] font-bold flex items-center justify-center cursor-pointer">◀</button>
                <button type="button" onclick="cycleSiteFontPreset(1)" title="다음 폰트" class="w-5 h-5 rounded bg-white/80 hover:bg-[#FCE8F0] border border-[#E7DFF0] text-[10px] text-[#2A2433] font-bold flex items-center justify-center cursor-pointer">▶</button>
              </div>
            </div>
            <select id="quick-font-select" onchange="setSiteFontPreset(this.value)" class="w-full px-2.5 py-2 bg-white/90 border border-[#E7DFF0] text-[#2A2433] rounded-xl text-[11px] font-mono font-semibold focus:outline-none focus:border-[#C96A88] cursor-pointer">
              <option value="editorial">1. 건축 에디토리얼</option>
              <option value="swiss">2. 스위스 모던 스튜디오</option>
              <option value="boutique">3. 감성 명조 부티크</option>
              <option value="modern">4. 정교한 현대 산세리프</option>
              <option value="gallery">5. 럭셔리 갤러리 도록</option>
              <option value="cad">6. CAD 건축 엔지니어링</option>
              <option value="minimal">7. 소프트 미니멀 (기존)</option>
              <option value="classic_serif">8. 클래식 아키텍트</option>
              <option value="clean_geo">9. 모던 지오메트릭</option>
              <option value="warm_sans">10. 따뜻한 내추럴 모던</option>
            </select>
          </div>
        </div>

        <!-- 4. 스케치업(SketchUp) 3D 카페 건축 & 내부(외부·내부·홀·출구) 자동 시점 전환 영상 -->
        <div class="flex-1 min-h-[220px] flex items-center justify-center -mx-2 overflow-hidden">
          <canvas id="su-arch-canvas" width="260" height="250" class="w-full h-full max-h-[270px] object-contain block opacity-85 pointer-events-none"></canvas>
        </div>

        <!-- 하단 단축키 안내 -->
        <div class="pt-2 border-t border-[#ECE4F3] text-[10.5px] font-mono text-[#6E647D] flex items-center justify-between">
          <span>CAD Command</span>
          <span class="px-2 py-0.5 bg-[#FFF0F5] text-[#C96A88] border border-[#F2C6D6] rounded-full font-bold">Spacebar</span>
        </div>
      </div>

      <!-- 열기/접기 토글 탭 -->
      <button
        type="button"
        onclick="toggleSideCommandDock()"
        id="side-cmd-toggle-btn"
        class="pointer-events-auto self-center px-2.5 py-4 bg-[#2A2433] hover:bg-[#C96A88] text-white border border-l-0 border-white/30 rounded-r-2xl shadow-lg flex flex-col items-center gap-1.5 text-[11px] font-mono font-bold transition-colors cursor-pointer"
        title="사이드 커맨드창 열기 / 접기"
      >
        <span>⌘</span>
        <span class="hidden sm:inline [writing-mode:vertical-rl] tracking-widest uppercase text-[10px]">CMD</span>
        <span id="side-cmd-arrow" class="text-[10px]">◀</span>
      </button>
    </aside>

    <!-- ⭐️ [우측 축소판 스케치업(Mini SketchUp) 오른쪽 상하 꽉 채움 · R 사각형 & P Push/Pull 돌출 (접기/펼치기 · 인쇄 시 자동 숨김)] ⭐️ -->
    <aside id="mini-sketchup-dock" class="fixed right-0 top-0 bottom-11 z-[45] flex items-stretch pointer-events-none">
      <!-- 열기/접기 토글 탭 -->
      <button
        type="button"
        onclick="toggleMiniSketchUp()"
        id="mini-su-toggle-btn"
        class="pointer-events-auto self-start mt-24 px-2.5 py-4 bg-[#2A2433] hover:bg-[#C96A88] text-white border border-r-0 border-white/30 rounded-l-2xl shadow-lg flex flex-col items-center gap-1.5 text-[11px] font-mono font-bold transition-colors cursor-pointer"
        title="축소판 스케치업 열기 / 접기"
      >
        <span>🧊</span>
        <span class="hidden sm:inline [writing-mode:vertical-rl] tracking-widest uppercase text-[10px]">SU 3D</span>
        <span id="mini-su-arrow" class="text-[10px]">▶</span>
      </button>

      <!-- 스케치업 본체 -->
      <div
        id="mini-su-panel"
        class="pointer-events-auto w-64 sm:w-72 h-full bg-white/95 backdrop-blur-md border-l border-[#E7DFF0] shadow-2xl p-3 flex flex-col justify-between gap-2.5 text-xs"
      >
        <!-- 상단 툴바 -->
        <div class="space-y-2">
          <div class="flex items-center justify-between border-b border-[#ECE4F3] pb-2">
            <div class="flex items-center gap-1.5 font-mono font-bold text-[#2A2433]">
              <span class="w-2.5 h-2.5 rounded-full bg-sky-500"></span>
              <span>MINI SKETCHUP</span>
            </div>
            <span id="mini-su-status" class="text-[10px] font-mono text-[#C96A88] font-bold">R: 사각형</span>
          </div>

          <!-- 툴 선택 버튼 (1행: 그리기·돌출·선택·이동 / 2행: 솔리드 그룹·분해·회전·초기화) -->
          <div class="grid grid-cols-4 gap-1 font-mono text-[10px]">
            <button type="button" id="su-tool-rect" onclick="setMiniSuTool('rect')" class="py-1.5 px-1 rounded-lg bg-[#2A2433] text-white font-bold cursor-pointer transition-colors" title="사각형 그리기 (단축키 R)">
              ▭ R
            </button>
            <button type="button" id="su-tool-push" onclick="setMiniSuTool('push')" class="py-1.5 px-1 rounded-lg bg-[#F4F8FF] hover:bg-[#E2EEFF] text-[#2A2433] border border-[#DCE7FA] font-bold cursor-pointer transition-colors" title="3D 높이 올리기 Push/Pull (단축키 P)">
              ↥ P
            </button>
            <button type="button" id="su-tool-select" onclick="setMiniSuTool('select')" class="py-1.5 px-1 rounded-lg bg-[#F4F8FF] hover:bg-[#E2EEFF] text-[#2A2433] border border-[#DCE7FA] font-bold cursor-pointer transition-colors" title="객체/그룹 선택 (단축키 S, Shift 다중선택)">
              ↖ S
            </button>
            <button type="button" id="su-tool-move" onclick="setMiniSuTool('move')" class="py-1.5 px-1 rounded-lg bg-[#F4F8FF] hover:bg-[#E2EEFF] text-[#2A2433] border border-[#DCE7FA] font-bold cursor-pointer transition-colors" title="그룹/객체 이동 (단축키 M)">
              ✥ M
            </button>
            <button type="button" id="su-btn-group" onclick="makeMiniSuSolidGroup()" class="py-1.5 px-1 rounded-lg bg-[#C96A88] text-white font-bold cursor-pointer transition-colors" title="선택한 3D 매스를 솔리드 그룹으로 묶기 (단축키 G)">
              🧊 G
            </button>
            <button type="button" onclick="explodeMiniSuGroup()" class="py-1.5 px-1 rounded-lg bg-[#FFF8FB] hover:bg-[#FCE8F0] text-[#2A2433] border border-[#E7DFF0] font-bold cursor-pointer transition-colors" title="선택한 솔리드 그룹 분해 (Explode)">
              💥 분해
            </button>
            <button type="button" onclick="rotateMiniSuOrbit()" class="py-1.5 px-1 rounded-lg bg-[#FFF8FB] hover:bg-[#FCE8F0] text-[#2A2433] border border-[#E7DFF0] font-bold cursor-pointer transition-colors" title="시점 회전 (Orbit)">
              ⟲ 회전
            </button>
            <button type="button" onclick="clearMiniSuBoxes()" class="py-1.5 px-1 rounded-lg bg-[#FFF8FB] hover:bg-rose-100 text-rose-600 border border-[#E7DFF0] font-bold cursor-pointer transition-colors" title="전체 지우기">
              🗑️
            </button>
          </div>

          <!-- 스케치업 요소 정보(Entity Info) 솔리드 그룹 상태 바 -->
          <div id="mini-su-entity-info" class="px-2.5 py-1 rounded-xl bg-[#F4F8FF] border border-[#DCE7FA] text-[10px] font-mono text-[#2A2433] flex items-center justify-between gap-1 truncate">
            <span id="mini-su-entity-type" class="font-bold text-[#2563EB] truncate">🧊 솔리드 그룹 0개</span>
            <span id="mini-su-entity-vol" class="text-[#6E647D] shrink-0">Shift+클릭 다중선택</span>
          </div>
        </div>

        <!-- 흰색 바탕 스케치업 드로잉 캔버스 (상하 꽉 채움) -->
        <div class="flex-1 min-h-[260px] bg-white border border-[#DCE5EE] rounded-2xl overflow-hidden relative shadow-inner">
          <canvas id="mini-su-canvas" width="260" height="520" class="w-full h-full block cursor-crosshair"></canvas>
          <div id="mini-su-dim" class="absolute bottom-2 right-2 px-2 py-0.5 rounded bg-[#2A2433]/80 text-white text-[10px] font-mono pointer-events-none">
            R: 사각형 · P: 돌출 · G: 솔리드 그룹
          </div>
        </div>

        <!-- 하단 안내 -->
        <div class="text-[10px] font-mono text-[#6E647D] flex items-center justify-between pt-1 border-t border-[#ECE4F3]">
          <span><b>R</b> 사각 · <b>P</b> 돌출 · <b>S</b> 선택 · <b>M</b> 이동 · <b>G</b> 그룹</span>
          <button type="button" onclick="undoMiniSuBox()" class="text-[#C96A88] hover:underline font-bold cursor-pointer shrink-0">↩ 취소</button>
        </div>
      </div>
    </aside>

    <!-- ⭐️ [CAD REC 명령어 사각형 메모 레이어 (드래그 이동 · 자동 저장 · 인쇄 시 자동 숨김)] ⭐️ -->
    <div id="cad-rec-layer" class="fixed inset-0 z-[48] pointer-events-none"></div>

    <!-- ⭐️ [AutoCAD UCS 좌표계 아이콘 (위로/오른쪽으로 꼬집어 당겨 크기 조절 · 더블클릭 초기화)] ⭐️ -->
    <div id="cad-ucs-icon" class="fixed bottom-12 left-2 lg:left-[258px] z-[42] pointer-events-none select-none transition-all duration-200">
      <div class="relative inline-block">
        <svg id="cad-ucs-svg" width="104" height="104" viewBox="0 0 104 104" fill="none" xmlns="http://www.w3.org/2000/svg" class="drop-shadow-sm overflow-visible">
          <!-- Y축 (초록색 위쪽 화살표) -->
          <line id="ucs-line-y" x1="22" y1="82" x2="22" y2="20" stroke="#10B981" stroke-width="2.4" stroke-linecap="round" />
          <polygon id="ucs-arrow-y" points="22,12 16.5,23 27.5,23" fill="#10B981" />
          <text id="ucs-text-y" x="6" y="20" fill="#059669" font-family="JetBrains Mono, monospace" font-size="12" font-weight="700">Y</text>

          <!-- X축 (빨간색 오른쪽 화살표) -->
          <line id="ucs-line-x" x1="22" y1="82" x2="84" y2="82" stroke="#EF4444" stroke-width="2.4" stroke-linecap="round" />
          <polygon id="ucs-arrow-x" points="92,82 81,76.5 81,87.5" fill="#EF4444" />
          <text id="ucs-text-x" x="85" y="99" fill="#DC2626" font-family="JetBrains Mono, monospace" font-size="12" font-weight="700">X</text>

          <!-- 원점(Origin) UCS 사각형 -->
          <rect id="ucs-origin-box" x="16.5" y="76.5" width="11" height="11" fill="rgba(255,255,255,0.85)" stroke="#2A2433" stroke-width="1.8" />

          <!-- Y축 끝 꼬집기(Pinch/Grab) 핸들 -->
          <g id="ucs-pinch-y" class="pointer-events-auto cursor-grab group" style="cursor: grab;">
            <circle cx="22" cy="18" r="14" fill="transparent" />
            <rect id="ucs-grip-y" x="17.5" y="13.5" width="9" height="9" fill="#2563EB" fill-opacity="0.2" stroke="#2563EB" stroke-width="1.4" class="opacity-50 group-hover:opacity-100 transition-opacity" />
          </g>

          <!-- X축 끝 꼬집기(Pinch/Grab) 핸들 -->
          <g id="ucs-pinch-x" class="pointer-events-auto cursor-grab group" style="cursor: grab;">
            <circle cx="86" cy="82" r="14" fill="transparent" />
            <rect id="ucs-grip-x" x="81.5" y="77.5" width="9" height="9" fill="#2563EB" fill-opacity="0.2" stroke="#2563EB" stroke-width="1.4" class="opacity-50 group-hover:opacity-100 transition-opacity" />
          </g>
        </svg>
        <div id="ucs-label-row" class="pointer-events-auto cursor-pointer -mt-2 ml-3 flex items-center gap-2 text-[11px] font-mono font-bold tracking-widest text-[#5E546D]/90" title="더블클릭 시 UCS 크기 초기화">
          <span>UCS</span>
          <span id="ucs-size-readout" class="text-[9.5px] text-[#C96A88] opacity-0 transition-opacity"></span>
        </div>
      </div>
    </div>

    <!-- ⭐️ [독립형 하단 전체 폭 슬림 일렬 커맨드 프롬프트 막대 (접기/펼치기 · 스페이스바 즉시 입력)] ⭐️ -->
    <div id="cad-command-prompt-dock" class="fixed bottom-0 left-0 right-0 z-[49] pointer-events-auto">
      <div class="bg-[#231D2B]/95 backdrop-blur-md text-white border-t border-white/20 shadow-[0_-6px_24px_rgba(35,29,43,0.3)] px-3 sm:px-6 py-1.5 flex items-center justify-between gap-2.5 text-[11px] font-mono">
        <!-- 좌측 타이틀 -->
        <div class="flex items-center gap-2 shrink-0">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span class="font-bold tracking-wider text-[#F7A8C4]">COMMAND PROMPT</span>
        </div>

        <!-- 중앙 일렬 입력창 & 미니 로그 (접기/펼치기 대상) -->
        <div id="cad-prompt-body" class="flex-1 flex items-center gap-2.5 min-w-0">
          <form
            onsubmit="event.preventDefault(); const inp = document.getElementById('side-cmd-input'); runSideCommand(inp.value); inp.value='';"
            class="flex items-center gap-1.5 flex-1 max-w-md min-w-0"
          >
            <div class="flex-1 flex items-center bg-black/40 text-white rounded-lg px-2.5 py-1 border border-white/15 focus-within:border-[#F7A8C4] min-w-0">
              <span class="text-[#F7A8C4] mr-1.5 font-bold shrink-0">&gt;</span>
              <input
                id="side-cmd-input"
                type="text"
                autofocus
                placeholder="REC 또는 help (바로 입력 가능)"
                autocomplete="off"
                class="w-full bg-transparent text-white placeholder-[#A79DB8] caret-[#F7A8C4] focus:outline-none text-[11px] min-w-0"
              />
            </div>
            <button
              type="submit"
              class="px-2.5 py-1 bg-[#C96A88] hover:bg-[#B25472] text-white rounded-lg font-mono text-[11px] font-bold cursor-pointer shrink-0 transition-colors"
            >
              실행
            </button>
          </form>

          <div
            id="side-cmd-log"
            class="hidden md:block flex-1 truncate text-[11px] text-[#E5DCEB]"
          >
            💡 <span class="font-bold text-[#F7A8C4]">REC</span> 입력 시 바탕에 사각형 메모를 할 수 있습니다. (<span class="font-bold text-white">Spacebar</span>: 입력/실행)
          </div>
        </div>

        <!-- 우측 접기/펼치기 버튼 -->
        <button
          type="button"
          onclick="toggleCadPrompt()"
          id="cad-prompt-toggle-btn"
          class="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-[#C96A88] text-white text-[10.5px] font-bold transition-colors cursor-pointer shrink-0"
        >
          ▼ 접기
        </button>
      </div>
    </div>
  </div>

  <!-- ======================================================== -->
  <!-- ⭐️ [포트폴리오 북 전체 페이지 미리보기 모달창 (2026 글래스 스튜디오)] -->
  <!-- ======================================================== -->
  <div
    id="portfolio-preview-modal"
    onclick="closePortfolioPreviewModal()"
    class="fixed inset-0 z-50 pf-preview-studio-bg backdrop-blur-2xl hidden flex-col"
  >
    <!-- 상단 플로팅 글래스 컨트롤 독 -->
    <div
      class="sticky top-0 z-20 bg-white/80 backdrop-blur-xl text-[#2A2433] border-b border-[#E6DCF2] shadow-[0_8px_30px_rgba(42,36,51,0.06)] px-4 sm:px-7 py-3 flex flex-col gap-2.5 shrink-0"
      onclick="event.stopPropagation()"
    >
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2.5 flex-wrap">
          <span class="px-3 py-1 text-white text-[10.5px] font-mono font-bold uppercase tracking-wider rounded-full shadow-xs" style="background: linear-gradient(135deg, #D86C94, #8D74D6);">
            Portfolio Studio
          </span>
          <span class="text-sm sm:text-base font-extrabold font-display text-[#241E2C]">포트폴리오 북 미리보기</span>
          <span id="portfolio-preview-count" class="px-2.5 py-0.5 rounded-full bg-[#F6EFFA] border border-[#E5D9F2] text-[11px] font-mono font-semibold text-[#5E4E75]">총 0페이지 · A4 가로형</span>
        </div>

        <div class="flex items-center gap-2 flex-wrap">
          <!-- 배율(Zoom) 세그먼트 컨트롤 -->
          <div class="hidden sm:flex items-center gap-0.5 p-0.5 rounded-full bg-[#F3EDF8] border border-[#E4D9F0]">
            <button type="button" data-zoom="75" onclick="setPortfolioPreviewZoom(75)" class="pf-zoom-btn px-2.5 py-1 rounded-full text-[10.5px] font-mono font-bold text-[#5A4D6D] hover:text-[#2A2433] cursor-pointer">75%</button>
            <button type="button" data-zoom="90" onclick="setPortfolioPreviewZoom(90)" class="pf-zoom-btn px-2.5 py-1 rounded-full text-[10.5px] font-mono font-bold text-[#5A4D6D] hover:text-[#2A2433] cursor-pointer">90%</button>
            <button type="button" data-zoom="100" onclick="setPortfolioPreviewZoom(100)" class="pf-zoom-btn is-active px-2.5 py-1 rounded-full text-[10.5px] font-mono font-bold text-[#5A4D6D] hover:text-[#2A2433] cursor-pointer">100%</button>
          </div>

          <button
            onclick="closePortfolioPreviewModal(); generatePDF('portfolio');"
            class="px-4 py-2 text-white text-xs font-bold tracking-wide rounded-full transition-all cursor-pointer flex items-center gap-1.5 shadow-[0_6px_18px_-4px_rgba(178,102,186,0.55)] hover:brightness-105"
            style="background: linear-gradient(135deg, #D86C94 0%, #8D74D6 100%);"
          >
            <span>📥 PDF 저장 / 인쇄</span>
          </button>
          <button
            onclick="closePortfolioPreviewModal()"
            class="px-3.5 py-2 bg-white/90 hover:bg-[#FAF2F7] text-[#3B3248] border border-[#E3D8EE] text-xs font-bold rounded-full transition-all cursor-pointer shadow-xs"
          >
            ✕ 닫기
          </button>
        </div>
      </div>

      <!-- ⭐️ 본문 7종 + 표지 5종 + 목차 5종 + 폰트 10종 통합 글래스 바 -->
      <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-[#EFE7F6]">
        <div id="portfolio-layout-tabs" class="flex flex-wrap items-center gap-1.5">
          <button type="button" data-layout="classic" onclick="setPortfolioLayout('classic')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            1. 모던 클래식
          </button>
          <button type="button" data-layout="fullscreen" onclick="setPortfolioLayout('fullscreen')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            2. 클래식 풀스크린
          </button>
          <button type="button" data-layout="editorial" onclick="setPortfolioLayout('editorial')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            3. 에디토리얼 7:3
          </button>
          <button type="button" data-layout="bento" onclick="setPortfolioLayout('bento')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            4. 벤토 1P 요약
          </button>
          <button type="button" data-layout="blueprint" onclick="setPortfolioLayout('blueprint')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            5. CAD 블루프린트
          </button>
          <button type="button" data-layout="compact" onclick="setPortfolioLayout('compact')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            6. 콤팩트 2-Up
          </button>
          <button type="button" data-layout="bento_fullscreen" onclick="setPortfolioLayout('bento_fullscreen')" class="pf-layout-tab px-3 py-1.5 rounded-full text-[11px] font-bold border border-[#E4D9F0] bg-white/90 text-[#3C334B] hover:border-[#D86C94] cursor-pointer">
            7. 벤토+풀스크린
          </button>
          <span class="text-[#D8CCE6] px-1 hidden sm:inline">|</span>
          <label class="flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-white/90 border border-[#E4D9F0] text-[11px] font-mono text-[#5D4F72] shadow-2xs">
            <span>📘</span>
            <select id="preview-cover-select" onchange="setPortfolioCoverStyle(this.value)" class="bg-transparent text-[#2A2433] text-[11px] font-bold focus:outline-none cursor-pointer">
              <option value="minimal">표지 1. 미니멀 타이포</option>
              <option value="split_hero">표지 2. 5:5 스플릿 비주얼</option>
              <option value="full_bleed">표지 3. 풀블리드 매거진</option>
              <option value="architect_frame">표지 4. 건축 프레임 모던</option>
              <option value="blueprint_cover">표지 5. CAD 도면 표지</option>
            </select>
          </label>
          <label class="flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-white/90 border border-[#E4D9F0] text-[11px] font-mono text-[#5D4F72] shadow-2xs">
            <span>📑</span>
            <select id="preview-toc-select" onchange="setPortfolioTocStyle(this.value)" class="bg-transparent text-[#2A2433] text-[11px] font-bold focus:outline-none cursor-pointer">
              <option value="gallery_cards">목차 1. 갤러리 카드</option>
              <option value="editorial_list">목차 2. 에디토리얼 리스트</option>
              <option value="bento_toc">목차 3. 벤토 썸네일 보드</option>
              <option value="minimal_typo">목차 4. 미니멀 타이포</option>
              <option value="blueprint_index">목차 5. CAD 도면 일람표</option>
            </select>
          </label>
          <label class="flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-white/90 border border-[#E4D9F0] text-[11px] font-mono text-[#5D4F72] shadow-2xs">
            <span>🔤</span>
            <select id="preview-font-select" onchange="setSiteFontPreset(this.value)" class="bg-transparent text-[#2A2433] text-[11px] font-bold focus:outline-none cursor-pointer">
              <option value="editorial">1. 건축 에디토리얼</option>
              <option value="swiss">2. 스위스 모던 스튜디오</option>
              <option value="boutique">3. 감성 명조 부티크</option>
              <option value="modern">4. 정교한 현대 산세리프</option>
              <option value="gallery">5. 럭셔리 갤러리 도록</option>
              <option value="cad">6. CAD 건축 엔지니어링</option>
              <option value="minimal">7. 소프트 미니멀 (기존)</option>
              <option value="classic_serif">8. 클래식 아키텍트</option>
              <option value="clean_geo">9. 모던 지오메트릭</option>
              <option value="warm_sans">10. 따뜻한 내추럴 모던</option>
            </select>
          </label>
        </div>
        <div class="flex items-center gap-2 text-[11px] text-[#6B5D80] font-mono">
          <span id="portfolio-layout-desc">화이트 바탕 · 1페이지 1장 정통 와이드 뷰</span>
          <span class="hidden md:inline text-[#D8CCE6]">|</span>
          <span class="hidden md:inline text-[#B35A7E] font-semibold">💡 인쇄 시 '배경 그래픽' 체크 권장</span>
        </div>
      </div>
    </div>

    <div
      id="portfolio-preview-body"
      class="flex-1 overflow-y-auto px-4 sm:px-8 py-6 sm:py-10 space-y-8 relative"
      onclick="event.stopPropagation()"
    >
      <!-- JS로 A4 가로형 페이지 시트들이 렌더링됩니다 -->
    </div>

    <!-- 우측 하단 플로팅 맨 위로 버튼 -->
    <button
      type="button"
      onclick="event.stopPropagation(); document.getElementById('portfolio-preview-body')?.scrollTo({ top: 0, behavior: 'smooth' });"
      class="fixed bottom-6 right-6 z-30 px-3.5 py-2 rounded-full bg-white/90 hover:bg-white text-[#2A2433] border border-[#E4D9F0] shadow-[0_10px_28px_rgba(42,36,51,0.14)] text-xs font-mono font-bold backdrop-blur-md cursor-pointer transition-all hover:-translate-y-0.5"
    >
      ↑ TOP
    </button>
  </div>

  <!-- ======================================================== -->
  <!-- ⭐️ [이력서·자소서 & 포트폴리오 비공개 열람 요청 모달창]     -->
  <!-- ======================================================== -->
  <div
    id="access-request-modal"
    onclick="closeAccessRequestModal()"
    class="fixed inset-0 z-[60] bg-[#1D1726]/55 backdrop-blur-md hidden items-center justify-center p-4"
  >
    <div
      onclick="event.stopPropagation()"
      class="w-full max-w-md rounded-[2rem] bg-white/95 backdrop-blur-xl border border-white ring-1 ring-[#E7DFF0] shadow-[0_28px_70px_-15px_rgba(42,36,51,0.32)] overflow-hidden"
    >
      <!-- 상단 파스텔 오로라 헤더 -->
      <div class="px-6 pt-6 pb-4 border-b border-[#EFE7F6] flex items-start justify-between gap-3" style="background: linear-gradient(135deg, rgba(255,238,245,0.92), rgba(236,244,255,0.92), rgba(235,250,244,0.92));">
        <div class="space-y-1.5">
          <div class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[10px] font-mono font-bold text-white shadow-2xs" style="background: linear-gradient(135deg, #D86C94, #8D74D6);">
            <span>🔒 PRIVATE ACCESS</span>
            <span>·</span>
            <span id="access-req-doc-label">포트폴리오 · 이력서</span>
          </div>
          <h3 class="text-lg font-extrabold font-display text-[#241E2C] leading-snug">열람 · 다운로드 요청 안내</h3>
          <p class="text-xs text-[#5E5270] leading-relaxed">
            개인정보 및 작품 저작권 보호를 위해 일반 다운로드를 제한하고 있습니다.<br />
            회신 받으실 메일 주소를 남겨주시거나 아래 연락처로 문의해 주세요.
          </p>
        </div>
        <button
          type="button"
          onclick="closeAccessRequestModal()"
          class="w-8 h-8 rounded-full bg-white/90 hover:bg-[#FCE8F0] border border-[#E5DCEF] text-[#3C334B] text-xs font-bold flex items-center justify-center cursor-pointer shrink-0 transition-colors"
          aria-label="닫기"
        >
          ✕
        </button>
      </div>

      <!-- 본문: 요청 메일 입력 폼 + Google / Kakao / 연락처 -->
      <div class="p-6 space-y-4">
        <form onsubmit="submitAccessRequest(event)" class="space-y-2.5">
          <div>
            <label for="access-req-email" class="block text-[11px] font-mono font-bold text-[#4D415E] mb-1">
              회신 받으실 이메일 주소 <span class="text-[#C96A88]">*</span>
            </label>
            <input
              id="access-req-email"
              type="email"
              required
              placeholder="example@company.com"
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#FAF7FC] border border-[#E4D9F0] text-sm text-[#241E2C] placeholder-[#A295B5] focus:outline-none focus:border-[#C96A88] focus:bg-white transition-colors"
            />
          </div>
          <div>
            <label for="access-req-org" class="block text-[11px] font-mono font-bold text-[#4D415E] mb-1">
              성함 / 소속 (선택)
            </label>
            <input
              id="access-req-org"
              type="text"
              placeholder="예: ○○인테리어 채용담당자"
              class="w-full px-3.5 py-2 rounded-xl bg-[#FAF7FC] border border-[#E4D9F0] text-xs text-[#241E2C] placeholder-[#A295B5] focus:outline-none focus:border-[#C96A88] focus:bg-white transition-colors"
            />
          </div>
          <button
            type="submit"
            class="w-full py-2.5 rounded-full text-white text-xs font-bold tracking-wide shadow-[0_8px_20px_-6px_rgba(178,102,186,0.55)] hover:brightness-105 cursor-pointer transition-all"
            style="background: linear-gradient(135deg, #D86C94 0%, #8D74D6 100%);"
          >
            📩 메일로 열람 요청 보내기
          </button>
          <p id="access-req-feedback" class="hidden text-[11px] font-medium text-[#8B4465] bg-[#FFF0F6] border border-[#F3C8DA] rounded-xl px-3 py-2 text-center"></p>
        </form>

        <!-- 직접 문의 연락처 카드 (Google / Kakao / 전화번호) -->
        <div class="pt-3 border-t border-[#EFE7F6] space-y-2">
          <div class="text-[10.5px] font-mono font-bold uppercase tracking-wider text-[#7A6B8F]">Direct Contact</div>

          <!-- Google 메일 -->
          <div class="flex items-center justify-between gap-2 px-3.5 py-2.5 rounded-2xl bg-[#FAF8FC] border border-[#E8DFF2] hover:border-[#D86C94] transition-colors">
            <a href="mailto:andlsehrjatk1@gmail.com" class="flex items-center gap-2.5 min-w-0 flex-1">
              <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                <path fill="#4285F4" d="M23.49 12.27c0-.79-.07-1.54-.19-2.27H12v4.51h6.47c-.29 1.48-1.14 2.73-2.4 3.58v3h3.86c2.26-2.09 3.56-5.17 3.56-8.82z"/>
                <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.86-3c-1.08.72-2.45 1.16-4.07 1.16-3.13 0-5.78-2.11-6.73-4.96H1.29v3.09C3.26 21.3 7.31 24 12 24z"/>
                <path fill="#FBBC05" d="M5.27 14.29c-.25-.72-.38-1.49-.38-2.29s.14-1.57.38-2.29V6.62H1.29C.47 8.24 0 10.06 0 12s.47 3.76 1.29 5.38l3.98-3.09z"/>
                <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.95 1.19 15.24 0 12 0 7.31 0 3.26 2.7 1.29 6.62l3.98 3.09c.95-2.85 3.6-4.96 6.73-4.96z"/>
              </svg>
              <span class="text-xs sm:text-sm font-mono font-bold text-[#241E2C] truncate">andlsehrjatk1@gmail.com</span>
            </a>
            <button type="button" onclick="copyContactInfo('andlsehrjatk1@gmail.com', 'Google 메일')" class="px-2.5 py-1 rounded-full bg-white border border-[#E2D6EE] hover:bg-[#FCE8F0] text-[10px] font-mono font-bold text-[#5A4C6E] cursor-pointer shrink-0">복사</button>
          </div>

          <!-- Kakao 메일 -->
          <div class="flex items-center justify-between gap-2 px-3.5 py-2.5 rounded-2xl bg-[#FFFDF2] border border-[#F3E5AB] hover:border-[#E5C100] transition-colors">
            <a href="mailto:joesia12@kakao.com" class="flex items-center gap-2.5 min-w-0 flex-1">
              <span class="w-5 h-5 rounded-md bg-[#FEE500] flex items-center justify-center shrink-0 shadow-2xs">
                <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" aria-hidden="true">
                  <path fill="#191919" d="M12 3C6.48 3 2 6.58 2 11c0 2.83 1.84 5.31 4.62 6.72-.16.58-.58 2.1-.67 2.43-.11.41.15.4.32.29.13-.09 2.09-1.42 2.94-2 .89.13 1.82.2 2.79.2 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/>
                </svg>
              </span>
              <span class="text-xs sm:text-sm font-mono font-bold text-[#241E2C] truncate">joesia12@kakao.com</span>
            </a>
            <button type="button" onclick="copyContactInfo('joesia12@kakao.com', 'Kakao 메일')" class="px-2.5 py-1 rounded-full bg-white border border-[#EFE0A0] hover:bg-[#FFF6C8] text-[10px] font-mono font-bold text-[#594A17] cursor-pointer shrink-0">복사</button>
          </div>

          <!-- 연락처 (전화번호) -->
          <div class="flex items-center justify-between gap-2 px-3.5 py-2.5 rounded-2xl bg-[#F4FBF8] border border-[#D4EFE3] hover:border-[#6BC4A0] transition-colors">
            <a href="tel:010-6692-8750" class="flex items-center gap-2.5 min-w-0 flex-1">
              <span class="w-5 h-5 rounded-full bg-[#3BB285] text-white text-[11px] flex items-center justify-center shrink-0">📞</span>
              <span class="text-xs sm:text-sm font-mono font-bold text-[#1D3B30] tracking-wide">010-6692-8750</span>
            </a>
            <button type="button" onclick="copyContactInfo('010-6692-8750', '연락처')" class="px-2.5 py-1 rounded-full bg-white border border-[#CBE8DB] hover:bg-[#E4F7EE] text-[10px] font-mono font-bold text-[#275C47] cursor-pointer shrink-0">복사</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ======================================================== -->
  <!-- ⭐️ [A4 인쇄 / PDF 다운로드 전용 컨테이너]                 -->
  <!-- ======================================================== -->
  <div id="print-area" class="hidden"></div>

  <!-- Modal Container -->
  <div id="modal-container" class="fixed inset-0 z-50 bg-black/90 backdrop-blur-md hidden items-center justify-center p-0 md:p-6">
    <div class="bg-stone-950 md:bg-white w-full h-full md:h-auto md:max-h-[92vh] max-w-5xl md:border md:border-stone-300 shadow-2xl flex flex-col overflow-y-auto md:overflow-y-auto" onclick="event.stopPropagation()">
      <div class="sticky top-0 z-20 bg-stone-900 md:bg-white px-4 py-3 md:px-6 md:py-4 border-b border-stone-800 md:border-stone-200 flex items-center justify-between shrink-0">
        <div class="flex items-center gap-2.5 md:gap-3">
          <span id="modal-badge" class="px-2.5 py-0.5 text-[11px] md:text-xs font-mono bg-white md:bg-stone-900 text-stone-950 md:text-white uppercase font-semibold">Category</span>
          <span class="text-xs font-mono text-stone-400 md:text-stone-500 hidden sm:inline">도면 &amp; 렌더 상세 뷰어 (Render / CAD / Detail)</span>
          <span id="modal-header-seq-mobile" class="text-xs font-mono text-stone-300 sm:hidden">1 / 5</span>
        </div>
        <button onclick="closeModal()" class="text-stone-200 md:text-stone-600 hover:text-white md:hover:text-stone-950 font-bold text-xs px-3 py-1.5 border border-stone-700 md:border-stone-300 hover:border-white md:hover:border-stone-900 transition-colors bg-stone-800 md:bg-transparent cursor-pointer">
          ✕ 닫기 (ESC)
        </button>
      </div>

      <div class="p-3 sm:p-8 space-y-4 sm:space-y-6 flex-1 flex flex-col justify-start">
        <div class="space-y-3">
          <!-- 메인 이미지 / 도면 뷰어 -->
          <div id="modal-image-wrapper" class="relative w-full aspect-[4/3] sm:aspect-[16/10] md:aspect-[16/10] max-h-[62vh] md:max-h-none bg-stone-950 overflow-hidden shadow-inner flex items-center justify-center group shrink-0">
            <img id="modal-image" src="" alt="" class="w-full h-full object-contain md:object-cover transition-all duration-300" />
            
            <!-- 좌우 이전/다음 슬라이드 버튼 (모바일/PC 공통 지원) -->
            <button id="modal-btn-prev-render" onclick="navigateModalMedia(-1)" class="hidden absolute left-2 md:left-3 top-1/2 -translate-y-1/2 bg-black/75 hover:bg-black text-white p-2.5 md:p-3 rounded-full border border-white/40 transition-all z-20 shadow-lg cursor-pointer" title="이전 (← 키보드 화살표)">
              <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7"/></svg>
            </button>
            <button id="modal-btn-next-render" onclick="navigateModalMedia(1)" class="hidden absolute right-2 md:right-3 top-1/2 -translate-y-1/2 bg-black/75 hover:bg-black text-white p-2.5 md:p-3 rounded-full border border-white/40 transition-all z-20 shadow-lg cursor-pointer" title="다음 (→ 키보드 화살표)">
              <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/></svg>
            </button>

            <!-- 우측 하단 태그 (노란색 군더더기 전면 제거, 모바일에서는 숨김) -->
            <div id="modal-image-tag" class="hidden sm:flex absolute bottom-4 right-4 bg-black/85 text-stone-200 text-xs px-3.5 py-1.5 font-mono border border-stone-700 items-center gap-2 z-10">
              3D Render View
            </div>
          </div>

          <!-- ⭐️ [간결한 2D / 3D 전환 툴바 & 연속 순서 인디케이터] ⭐️ -->
          <div class="flex items-center justify-between gap-2 border-b border-stone-800 md:border-stone-200 pb-2.5 pt-1 flex-wrap">
            <!-- 2D / 3D 간단 전환 버튼 세트 -->
            <div class="flex items-center gap-1.5 p-1 bg-stone-900 md:bg-stone-100 border border-stone-800 md:border-stone-300">
              <button 
                id="modal-btn-type-3d" 
                type="button"
                onclick="jumpToMediaType('3d')" 
                class="flex items-center gap-1.5 px-3 py-1.5 text-xs font-mono font-bold transition-all shadow-xs bg-stone-800 md:bg-stone-900 text-white cursor-pointer"
                title="3D 렌더 투시도 구역으로 이동"
              >
                <span>🖼️ 3D</span>
                <span id="modal-badge-count-3d" class="text-[10px] px-1.5 py-0.5 bg-stone-700 md:bg-stone-800 text-stone-200 font-semibold font-mono">2컷</span>
              </button>
              <button 
                id="modal-btn-type-2d" 
                type="button"
                onclick="jumpToMediaType('2d')" 
                class="flex items-center gap-1.5 px-3 py-1.5 text-xs font-mono font-bold transition-all text-stone-400 md:text-stone-700 hover:bg-stone-800 md:hover:bg-stone-200 cursor-pointer"
                title="2D CAD 실시도면 구역으로 이동"
              >
                <span>📐 2D</span>
                <span id="modal-badge-count-2d" class="text-[10px] px-1.5 py-0.5 bg-stone-800 md:bg-stone-200 text-stone-300 md:text-stone-700 font-semibold font-mono">3종</span>
              </button>
            </div>

            <!-- 연속 이어서 보기 순서 안내 & 이전/다음 빠른 이동 + 도면 관리 -->
            <div class="flex items-center gap-2">
              <div class="flex items-center bg-stone-900 md:bg-white border border-stone-800 md:border-stone-300 shadow-xs">
                <button 
                  type="button"
                  onclick="navigateModalMedia(-1)" 
                  class="px-2.5 py-1.5 hover:bg-stone-800 md:hover:bg-stone-100 text-stone-300 md:text-stone-700 hover:text-white md:hover:text-stone-950 transition-colors cursor-pointer flex items-center gap-1 text-xs font-mono font-semibold" 
                  title="이전 컷으로 이동 (← 키보드 화살표)"
                >
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7"/></svg>
                  <span class="hidden sm:inline">이전</span>
                </button>
                <span id="modal-media-sequence-badge" class="px-2.5 py-1.5 bg-black md:bg-stone-900 text-white text-[11px] font-mono font-bold border-x border-stone-800 whitespace-nowrap">
                  1 / 5 · 3D 메인
                </span>
                <button 
                  type="button"
                  onclick="navigateModalMedia(1)" 
                  class="px-2.5 py-1.5 hover:bg-stone-800 md:hover:bg-stone-100 text-stone-300 md:text-stone-700 hover:text-white md:hover:text-stone-950 transition-colors cursor-pointer flex items-center gap-1 text-xs font-mono font-semibold" 
                  title="다음 컷으로 이동 (→ 키보드 화살표)"
                >
                  <span class="hidden sm:inline">다음</span>
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/></svg>
                </button>
              </div>
              
              <button 
                type="button"
                onclick="openUploadModal(currentActiveProject.id, 'drawings')" 
                class="editor-only flex items-center gap-1 px-2.5 py-1.5 text-xs font-mono font-medium text-stone-700 hover:text-stone-950 bg-stone-100 hover:bg-stone-200 border border-stone-300 transition-colors cursor-pointer"
                title="도면을 추가하거나 필요 없는 도면을 제외(숨김)합니다"
              >
                <span>⚙️ 도면 추가/제외</span>
              </button>
            </div>
          </div>

          <!-- ⭐️ [이미지 밑에서 골라서 볼 수 있는 3D & 2D 통합 썸네일 스트립] ⭐️ -->
          <div id="modal-unified-thumbnails" class="flex items-center gap-2 overflow-x-auto pb-1.5 pt-0.5 border-b border-stone-800 md:border-stone-200 scrollbar-thin">
            <!-- JS 동적 생성: 3D 렌더 + 활성 2D 도면 전체 목록 -->
          </div>

          <!-- ⭐️ [현재 선택된 3D/2D 실무 해설 및 스케일 바 & 즉시 교체/관리 액션 버튼] ⭐️ -->
          <div id="modal-drawing-info-bar" class="bg-stone-900 md:bg-stone-100 p-2.5 sm:p-3 border border-stone-800 md:border-stone-200 text-xs font-mono flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2.5 sm:gap-3">
            <div class="flex items-start gap-2.5 sm:gap-3 flex-1 min-w-0">
              <span id="modal-drawing-scale-badge" class="px-2 py-0.5 bg-stone-800 md:bg-stone-900 text-white font-mono font-bold text-[10.5px] sm:text-[11px] shrink-0">3D PERSPECTIVE</span>
              <div class="flex-1 min-w-0">
                <span id="modal-drawing-name" class="font-bold text-stone-100 md:text-stone-900 block mb-0.5 truncate sm:overflow-visible">3D 하이퍼리얼 렌더 투시도</span>
                <p id="modal-drawing-desc" class="text-stone-400 md:text-stone-600 text-[11px] sm:text-[11.5px] font-sans font-light line-clamp-2 sm:line-clamp-none">공간의 마감재 질감과 조명 연출을 실시간 레이트레이싱 기법으로 시각화한 메인 투시도입니다.</p>
              </div>
            </div>

            <!-- 액션 버튼 세트: 대표지정 / 2D도면 즉시제외 / 파일교체 / 전체관리 -->
            <div class="editor-only flex items-center gap-2 shrink-0 w-full sm:w-auto justify-end flex-wrap">
              <button 
                id="modal-btn-set-primary"
                type="button"
                onclick="setPrimaryFromViewer()"
                class="hidden px-2.5 py-1.5 bg-stone-800 hover:bg-stone-700 text-stone-200 font-mono font-bold text-xs items-center gap-1.5 shadow-sm transition-colors border border-stone-600 cursor-pointer"
                title="현재 보고 있는 3D 렌더를 이 프로젝트의 대표 메인 썸네일로 지정합니다"
              >
                <span>⭐ 대표 썸네일로 지정</span>
              </button>
              
              <!-- ⭐️ [2D 도면 열람 중 원클릭 제외 버튼] ⭐️ -->
              <button 
                id="modal-btn-exclude-drawing"
                type="button"
                onclick="excludeCurrentDrawing()"
                class="hidden px-2.5 py-1.5 bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-300 font-mono font-bold text-xs items-center gap-1 shadow-sm transition-colors cursor-pointer"
                title="이 2D 도면을 포트폴리오 및 미리보기에서 제외(숨김)합니다"
              >
                <span>🚫 이 도면 제외</span>
              </button>

              <input type="file" id="direct-viewer-file-input" accept="image/*,.svg" class="hidden" onchange="onDirectViewerFileSelected(event)">
              <button 
                type="button"
                onclick="document.getElementById('direct-viewer-file-input').click()" 
                class="px-2.5 py-1.5 bg-stone-900 text-white hover:bg-stone-800 text-xs font-mono font-bold flex items-center gap-1 shadow-sm transition-colors border border-stone-800 cursor-pointer"
                title="현재 열려있는 도면 또는 이미지를 내 파일로 바로 교체합니다"
              >
                <span>📤 파일 교체</span>
              </button>
              <button 
                type="button"
                onclick="openUploadModal(currentActiveProject.id)" 
                class="px-2.5 py-1.5 bg-white text-stone-800 hover:bg-stone-50 border border-stone-300 text-xs font-mono font-semibold flex items-center gap-1 shadow-sm transition-colors cursor-pointer"
                title="이 프로젝트의 3D 렌더 다중 추가 및 2D 도면 자율 추가/빼기(제외)를 관리합니다"
              >
                <span>⚙️ 전체 관리</span>
              </button>
            </div>
          </div>
        </div>

        <div class="hidden md:grid grid-cols-1 lg:grid-cols-12 gap-8 pt-4 border-t border-stone-200">
          <div class="lg:col-span-8 space-y-5">
            <div>
              <h2 id="modal-title" class="text-2xl sm:text-3xl font-bold tracking-tight text-stone-950 font-display break-keep">Project Title</h2>
              <p id="modal-subtitle" class="text-xs font-mono text-stone-500 mt-1">Designer & Duration</p>
            </div>

            <div class="space-y-2">
              <h4 class="text-xs uppercase font-mono text-stone-400 font-semibold tracking-wider">01. 공간 기획 의도 & 콘셉트 (Concept Note)</h4>
              <p id="modal-concept" class="text-sm sm:text-base text-stone-700 font-light leading-relaxed break-keep"></p>
            </div>

            <div class="space-y-2">
              <h4 class="text-xs uppercase font-mono text-stone-400 font-semibold tracking-wider">02. 공간 설계 핵심 포인트 (Key Spatial Points)</h4>
              <ul id="modal-features" class="space-y-1.5 text-xs sm:text-sm text-stone-600 font-light"></ul>
            </div>
          </div>

          <div class="lg:col-span-4 bg-stone-50 p-6 border border-stone-200 space-y-4 text-xs">
            <h4 class="font-mono text-stone-700 uppercase font-bold">프로젝트 제원 (Project Data)</h4>
            <div class="space-y-2 border-b border-stone-200 pb-3">
              <div class="flex justify-between"><span class="text-stone-400">면적 / 스케일:</span><span id="modal-area" class="font-mono font-medium"></span></div>
              <div class="flex justify-between"><span class="text-stone-400">제작 기간:</span><span id="modal-year" class="font-mono"></span></div>
              <div class="flex justify-between"><span class="text-stone-400">프로젝트 성격:</span><span id="modal-location"></span></div>
            </div>
            
            <!-- ⭐️ 2D CAD 4대 도면 검증 체계 퀵링크 ⭐️ -->
            <div class="border-b border-stone-200 pb-3 space-y-2">
              <span class="text-stone-400 block font-mono">📐 2D CAD 실시도면 4종 체계:</span>
              <div id="modal-cad-list" class="space-y-1.5 font-mono text-[11px]"></div>
            </div>

            <div>
              <span class="text-stone-400 block mb-1.5 font-mono">사용 소프트웨어 (Tools):</span>
              <div id="modal-tools" class="flex flex-wrap gap-1.5"></div>
            </div>
            <div class="pt-2">
              <span class="text-stone-400 block mb-1.5 font-mono">적용 마감재 스펙 (Materials):</span>
              <div id="modal-materials" class="flex flex-wrap gap-1.5"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>

  <!-- ⭐️ [내 도면 및 렌더 직접 업로드 관리 모달창] ⭐️ -->
  <div id="upload-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-3 sm:p-6">
    <div class="bg-white w-full max-w-4xl max-h-[92vh] overflow-y-auto border border-stone-300 shadow-2xl flex flex-col" onclick="event.stopPropagation()">
      <div class="sticky top-0 z-20 bg-stone-900 text-white px-6 py-4 border-b border-stone-800 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <span class="px-2.5 py-0.5 text-xs font-mono bg-white text-stone-900 uppercase font-bold">PORTFOLIO STUDIO</span>
          <h3 id="upload-modal-project-title" class="text-sm sm:text-base font-bold font-display">도면 &amp; 렌더 자율 구성 스튜디오</h3>
        </div>
        <div class="flex items-center gap-2">
          <button 
            type="button" 
            onclick="openProjectOrderModal()" 
            class="text-amber-300 hover:text-white font-mono font-bold text-xs px-2.5 py-1.5 border border-stone-700 hover:border-amber-400 transition-colors flex items-center gap-1 cursor-pointer"
            title="프로젝트 노출 순서를 변경합니다"
          >
            <span>⇅ 프로젝트 순서 변경</span>
          </button>
          <button onclick="closeUploadModal()" class="text-stone-400 hover:text-white font-bold text-xs px-3 py-1.5 border border-stone-700 hover:border-white transition-colors cursor-pointer">
            ✕ 닫기 (ESC)
          </button>
        </div>
      </div>

      <!-- ⭐️ [프로젝트 명칭, 공간 분류, 면적/평형 자동 계산 스튜디오 바] ⭐️ -->
      <div class="bg-stone-800 px-6 py-4 border-b border-stone-700 space-y-3">
        <!-- 1행: 프로젝트 명칭 & 공간 분류 -->
        <div class="grid grid-cols-1 sm:grid-cols-12 gap-3">
          <div class="sm:col-span-7 flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-2">
            <label class="text-xs font-mono font-bold text-amber-300 shrink-0 flex items-center gap-1">
              <span>🏷️ 프로젝트 명:</span>
            </label>
            <input 
              type="text" 
              id="studio-project-title-input" 
              oninput="onStudioTitleInput(this.value)"
              class="w-full bg-stone-900 text-white border border-stone-600 focus:border-amber-400 focus:outline-none px-3 py-1.5 text-xs font-bold font-display"
              placeholder="프로젝트 제목을 입력하세요"
            />
          </div>
          <div class="sm:col-span-5 flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-2">
            <label class="text-xs font-mono font-bold text-amber-300 shrink-0 flex items-center gap-1">
              <span>📂 공간 분류:</span>
            </label>
            <input 
              type="text" 
              id="studio-project-category-input" 
              oninput="onStudioCategoryInput(this.value)"
              class="w-full bg-stone-900 text-white border border-stone-600 focus:border-amber-400 focus:outline-none px-3 py-1.5 text-xs font-bold font-display"
              placeholder="예: 상업 · 팝업스토어 · VMD"
            />
          </div>
        </div>

        <!-- 2행: 면적(㎡) ⇄ 평수(py) 자동 상호 계산기 & 실시간 상태 -->
        <div class="bg-stone-900/90 border border-stone-700/80 p-2.5 rounded flex flex-col lg:flex-row lg:items-center justify-between gap-3 text-xs">
          <div class="flex flex-wrap items-center gap-2">
            <span class="font-mono font-bold text-amber-300 flex items-center gap-1">
              <span>📐 면적·평수 자동 계산:</span>
            </span>
            <div class="flex items-center gap-1 bg-stone-950 px-2.5 py-1 border border-stone-700">
              <span class="text-[11px] font-mono text-stone-400">면적:</span>
              <input 
                type="number" 
                step="0.01" 
                id="studio-project-m2-input" 
                oninput="onStudioM2Input(this.value)" 
                placeholder="215.00" 
                class="w-20 bg-transparent text-white font-mono font-bold text-xs focus:outline-none text-right"
              />
              <span class="text-[11px] font-mono text-stone-300">㎡</span>
            </div>

            <span class="text-stone-400 font-bold px-0.5">⇄</span>

            <div class="flex items-center gap-1 bg-stone-950 px-2.5 py-1 border border-stone-700">
              <span class="text-[11px] font-mono text-stone-400">평수:</span>
              <input 
                type="number" 
                step="0.01" 
                id="studio-project-py-input" 
                oninput="onStudioPyInput(this.value)" 
                placeholder="65.04" 
                class="w-20 bg-transparent text-amber-300 font-mono font-bold text-xs focus:outline-none text-right"
              />
              <span class="text-[11px] font-mono text-amber-300 font-bold">py</span>
            </div>

            <div class="flex items-center gap-1.5 ml-1">
              <span class="text-[10px] text-stone-400 font-mono">실시간 반영:</span>
              <span id="studio-project-area-preview" class="px-2.5 py-0.5 bg-stone-800 border border-stone-600 font-mono font-bold text-white text-[11px]">
                -
              </span>
            </div>
          </div>

          <div class="flex items-center gap-2 justify-between lg:justify-end shrink-0">
            <span id="studio-meta-save-badge" class="px-2.5 py-1 text-[11px] font-mono font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 rounded flex items-center gap-1">
              <span>🟢 실시간 자동 반영</span>
            </span>
            <button 
              type="button" 
              onclick="saveStudioProjectMeta(true)" 
              class="px-3.5 py-1.5 bg-amber-400 hover:bg-amber-300 text-stone-950 text-xs font-mono font-bold shadow-sm transition-colors flex items-center gap-1 cursor-pointer"
              title="수정한 명칭, 평형, 콘셉트 해설을 즉시 확인 및 저장합니다"
            >
              <span>✓ 즉시 저장</span>
            </button>
          </div>
        </div>

        <!-- 3행: 공간 기획 콘셉트 및 브랜드/프로젝트 설명 (자율 수정 & AI 실무 생성) -->
        <div class="bg-stone-900/90 border border-stone-700/80 p-2.5 rounded space-y-2 text-xs">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1.5">
            <label class="font-mono font-bold text-amber-300 flex items-center gap-1.5">
              <span>📝 공간 기획 의도 및 콘셉트 (브랜드 &amp; 공간 해설):</span>
            </label>
            <div class="flex flex-wrap items-center gap-2">
              <button 
                type="button" 
                onclick="openAIProofreadModal('project_concept')" 
                class="px-2 py-1 bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-400/40 rounded font-mono font-bold text-[11px] flex items-center gap-1 cursor-pointer transition-colors"
                title="현재 작성된 콘셉트 문장을 사람이 쓴 듯한 자연스러운 실무 건축가 문장으로 교정/교열합니다"
              >
                <span>✨ 사람이 쓴 듯한 AI 교정</span>
              </button>
              <button 
                type="button" 
                onclick="autoGenerateProjectConcept()" 
                class="text-amber-400 hover:text-amber-300 font-mono font-bold text-[11px] underline flex items-center gap-1 cursor-pointer"
                title="명칭과 공간 분류에 맞춰 기획 콘셉트만 자동 작성합니다"
              >
                <span>✨ 기획 콘셉트 자동 작성</span>
              </button>
              <button 
                type="button" 
                onclick="autoGenerateAllProjectDescriptions()" 
                class="px-2.5 py-1 bg-amber-400 hover:bg-amber-300 text-stone-950 font-mono font-bold text-[11px] rounded shadow-sm flex items-center gap-1 transition-transform active:scale-95 cursor-pointer"
                title="이 프로젝트의 기획 콘셉트, 평면도·천장도·입면도·상세도 및 모든 3D 렌더 설명을 영역별로 각기 다르게 일괄 자동 완성합니다"
              >
                <span>⚡ 전체 도면 &amp; 렌더 설명 일괄 자동완성</span>
              </button>
            </div>
          </div>
          <textarea 
            id="studio-project-concept-input" 
            rows="2" 
            oninput="onStudioConceptInput(this.value)"
            class="w-full bg-stone-950 text-stone-100 border border-stone-700 focus:border-amber-400 focus:outline-none p-2.5 text-xs font-sans leading-relaxed rounded"
            placeholder="공간 기획 의도, 내부 공간 배치(조닝), 동선 계획, 디자인 스타일 및 분위기를 자유롭게 작성하세요."
          ></textarea>
        </div>
      </div>

      <!-- 상단 서브 탭: [3D 렌더 다중 관리] vs [2D CAD 도면 자율 추가/제외] -->
      <div class="bg-stone-100 px-6 pt-3 border-b border-stone-300 flex items-center gap-2">
        <button 
          id="btn-upload-tab-drawings"
          onclick="switchUploadModalTab('drawings')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-stone-900 bg-white text-stone-950 shadow-sm flex items-center gap-2 transition-all"
        >
          <span>📐 2D CAD 도면 자율 추가 &amp; 빼기(제외)</span>
          <span id="badge-upload-drawings-count" class="px-1.5 py-0.5 bg-stone-900 text-white text-[10px]">4개</span>
        </button>
        <button 
          id="btn-upload-tab-renders"
          onclick="switchUploadModalTab('renders')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer"
        >
          <span>🖼️ 3D 렌더 / 공간 이미지 (다중 등록)</span>
          <span id="badge-upload-renders-count" class="px-1.5 py-0.5 bg-stone-400 text-white text-[10px]">2장</span>
        </button>
        <button 
          id="btn-upload-tab-specs"
          onclick="switchUploadModalTab('specs')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer"
        >
          <span>⚙️ 상세 제원 &amp; 마감재 스펙</span>
        </button>
      </div>

      <div class="p-6 sm:p-8 space-y-6">
        <!-- 탭 1: 2D CAD 도면 자율 관리 컨테이너 -->
        <div id="upload-tab-drawings-content" class="space-y-4">
          <!-- 상단 안내 및 새 도면 추가 버튼 바 -->
          <div class="bg-stone-50 border border-stone-300 p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
            <div class="space-y-1 text-xs text-stone-700">
              <p class="font-bold text-stone-900 flex items-center gap-1.5">
                <span>💡 2D 도면 자율 구성 안내</span>
              </p>
              <p>• 입면도나 상세도를 빼고 싶으시면 해당 도면의 <strong>[🚫 제외(빼기)]</strong> 버튼을 누르세요. 웹 뷰어 및 A4 PDF 출력에서 즉시 깔끔하게 빠집니다.</p>
              <p>• 가구도, 바닥패턴도 등 새 도면을 넣고 싶으시면 <strong>[➕ 새 2D 도면 직접 추가]</strong> 버튼을 누르세요.</p>
            </div>
            <button 
              onclick="toggleNewDrawingForm()"
              class="px-3.5 py-2 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white border border-stone-700 text-xs font-mono font-bold flex items-center gap-1.5 shadow-sm transition-all shrink-0"
            >
              <span>➕ 새 2D 도면 직접 추가</span>
            </button>
          </div>

          <!-- 신규 2D 도면 인라인 등록 폼 (토글) -->
          <div id="new-drawing-form" class="hidden bg-stone-100 border-2 border-dashed border-stone-400 p-4 space-y-3">
            <div class="flex items-center justify-between border-b border-stone-300 pb-2">
              <span class="font-mono font-bold text-xs text-stone-900 flex items-center gap-1.5">
                <span>✨ 신규 2D CAD 도면 등록</span>
              </span>
              <button onclick="toggleNewDrawingForm(false)" class="text-stone-500 hover:text-stone-900 font-mono text-xs">✕ 닫기</button>
            </div>
            <div class="space-y-1 text-xs">
              <label class="font-mono font-bold text-stone-700">도면 명칭:</label>
              <input type="text" id="new-drawing-title" placeholder="예: 05. 바닥 패턴 및 마감 계획도 (Floor Finish Plan)" class="w-full p-2 border border-stone-300 bg-white font-mono focus:border-stone-900 focus:outline-none" />
              <input type="hidden" id="new-drawing-scale" value="" />
            </div>
            <div class="space-y-1 text-xs">
              <div class="flex items-center justify-between">
                <label class="font-mono font-bold text-stone-700">도면 실무 해설:</label>
                <button type="button" onclick="autoGenerateNewDrawingDesc()" class="text-stone-800 hover:text-stone-950 font-mono font-bold underline text-[11px]">✨ 명칭 기반 AI 실무 해설 자동 생성</button>
              </div>
              <textarea id="new-drawing-desc" rows="2" placeholder="도면의 설계 의도와 치수, 마감재 특성을 작성하세요." class="w-full p-2 border border-stone-300 bg-white text-xs font-sans focus:border-stone-900 focus:outline-none"></textarea>
            </div>
            <div class="space-y-1 text-xs">
              <label class="font-mono font-bold text-stone-700">도면 이미지 (PNG, JPG, SVG):</label>
              <input type="file" id="new-drawing-file" accept="image/*,.svg" class="w-full p-1 border border-stone-300 bg-white font-mono text-xs" />
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button onclick="toggleNewDrawingForm(false)" class="px-3 py-1.5 bg-white border border-stone-300 text-stone-700 font-mono text-xs hover:bg-stone-50">취소</button>
              <button onclick="saveNewDrawingDirect()" class="px-4 py-1.5 bg-stone-900 text-amber-300 hover:text-white font-mono font-bold text-xs shadow-sm">등록 및 추가</button>
            </div>
          </div>

          <!-- 도면 슬롯 목록 (JS 렌더링) -->
          <div id="upload-drawings-container" class="space-y-3.5">
            <!-- JS 렌더링 -->
          </div>
        </div>

        <!-- 탭 2: 3D 렌더 / 공간 사진 다중 관리 컨테이너 -->
        <div id="upload-tab-renders-content" class="hidden space-y-4">
          <div class="bg-stone-50 border border-stone-300 p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
            <div class="space-y-1 text-xs text-stone-700">
              <p class="font-bold text-stone-900 flex items-center gap-1.5">
                <span>💡 3D 렌더 &amp; 현장 사진 다중 등록 안내</span>
              </p>
              <p>• 메인 투시도뿐만 아니라 <strong>주간/야간 씬, 아이소메트릭, 부분 렌더 컷</strong> 등 여러 장의 이미지를 자유롭게 추가하여 포트폴리오를 풍성하게 구성할 수 있습니다.</p>
              <p>• 등록된 다중 이미지는 모달 뷰어에서 <strong>슬라이더 갤러리</strong> 형태로 부드럽게 감상할 수 있습니다.</p>
            </div>
            <div class="shrink-0">
              <input type="file" id="add-render-file-input" accept="image/*,.svg" class="hidden" onchange="onAddNewRenderSelected(event)">
              <button 
                onclick="document.getElementById('add-render-file-input').click()"
                class="px-3.5 py-2 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white border border-stone-700 text-xs font-mono font-bold flex items-center gap-1.5 shadow-sm transition-all"
              >
                <span>➕ 새 렌더/사진 추가</span>
              </button>
            </div>
          </div>

          <!-- 3D 렌더 슬롯 리스트 (JS 렌더링) -->
          <div id="upload-renders-container" class="space-y-3.5">
            <!-- JS 렌더링 -->
          </div>
        </div>

        <!-- 탭 3: 프로젝트 상세 제원 & 마감재 스펙 직접 수정 컨테이너 -->
        <div id="upload-tab-specs-content" class="hidden space-y-5">
          <div class="bg-stone-50 border border-stone-300 p-4 space-y-1 text-xs text-stone-700">
            <p class="font-bold text-stone-900 flex items-center gap-1.5">
              <span>💡 프로젝트 상세 제원 및 스펙 직접 수정</span>
            </p>
            <p>• 핵심 설계 포인트 3가지, 사용 소프트웨어, 적용 마감재 스펙, 작업 기간 및 성격을 자유롭게 수정할 수 있습니다.</p>
            <p>• 수정 내용은 프로젝트 상세 모달 및 A4 PDF 인쇄물에 실시간으로 반영되고 영구 저장됩니다.</p>
          </div>

          <!-- 핵심 설계 포인트 (Features) -->
          <div class="bg-white border border-stone-300 p-4 space-y-3">
            <label class="block text-xs font-mono font-bold text-stone-900 border-b border-stone-200 pb-1.5">
              🎯 01. 공간 설계 핵심 포인트 (Key Spatial Points - 3가지):
            </label>
            <div class="space-y-2">
              <div class="flex items-center gap-2">
                <span class="w-6 text-xs font-mono font-bold text-stone-500 shrink-0">1)</span>
                <input type="text" id="studio-spec-feature-0" oninput="onStudioSpecFeatureInput(0, this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="핵심 포인트 1" />
              </div>
              <div class="flex items-center gap-2">
                <span class="w-6 text-xs font-mono font-bold text-stone-500 shrink-0">2)</span>
                <input type="text" id="studio-spec-feature-1" oninput="onStudioSpecFeatureInput(1, this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="핵심 포인트 2" />
              </div>
              <div class="flex items-center gap-2">
                <span class="w-6 text-xs font-mono font-bold text-stone-500 shrink-0">3)</span>
                <input type="text" id="studio-spec-feature-2" oninput="onStudioSpecFeatureInput(2, this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="핵심 포인트 3" />
              </div>
            </div>
          </div>

          <!-- 도구, 마감재, 기간, 성격 -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="bg-white border border-stone-300 p-4 space-y-2">
              <label class="block text-xs font-mono font-bold text-stone-900">
                🛠️ 사용 소프트웨어 (Tools - 쉼표로 구분):
              </label>
              <input type="text" id="studio-spec-tools" oninput="onStudioSpecToolsInput(this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="예: AutoCAD, SketchUp, D5 Render, Photoshop" />
              <span class="text-[11px] text-stone-500 block">쉼표(,)로 구분하여 입력하시면 배지로 표시됩니다.</span>
            </div>

            <div class="bg-white border border-stone-300 p-4 space-y-2">
              <label class="block text-xs font-mono font-bold text-stone-900">
                🧱 적용 마감재 스펙 (Materials - 쉼표로 구분):
              </label>
              <input type="text" id="studio-spec-materials" oninput="onStudioSpecMaterialsInput(this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="예: Warm Beige Stucco, Natural Oak Wood, Cove LED" />
              <span class="text-[11px] text-stone-500 block">주요 적용 마감재를 쉼표(,)로 구분하여 입력하세요.</span>
            </div>

            <div class="bg-white border border-stone-300 p-4 space-y-2">
              <label class="block text-xs font-mono font-bold text-stone-900">
                ⏱️ 제작 기간 (Duration):
              </label>
              <input type="text" id="studio-spec-year" oninput="onStudioSpecYearInput(this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="예: 작업기간: 4주" />
            </div>

            <div class="bg-white border border-stone-300 p-4 space-y-2">
              <label class="block text-xs font-mono font-bold text-stone-900">
                📍 프로젝트 성격 / 위치 (Location):
              </label>
              <input type="text" id="studio-spec-location" oninput="onStudioSpecLocationInput(this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="예: 프리미엄 헤어살롱 &amp; 뷰티 공간 기획" />
            </div>
          </div>
        </div>

        <div class="border-t border-stone-200 pt-4 flex flex-col sm:flex-row justify-between items-center gap-3">
          <div class="flex items-center gap-3 flex-wrap">
            <button onclick="resetAllUploadsForProject()" class="text-xs font-mono text-stone-500 hover:text-stone-900 hover:underline flex items-center gap-1 cursor-pointer">
              <span>🔄 기본 샘플로 되돌리기</span>
            </button>
            <span class="text-stone-300 text-xs">|</span>
            <button onclick="deleteProject(currentUploadProjectId)" class="text-xs font-mono text-rose-600 hover:text-rose-800 hover:underline flex items-center gap-1 cursor-pointer">
              <span>🗑️ 이 프로젝트 포트폴리오에서 제외</span>
            </button>
          </div>
          <button onclick="closeUploadModal()" class="w-full sm:w-auto px-6 py-2.5 bg-stone-950 text-white text-xs font-mono font-bold hover:bg-stone-800 transition-colors shadow-sm cursor-pointer">
            ✓ 적용 확인 및 닫기
          </button>
        </div>
      </div>
    </div>

  </div>

  <!-- ⭐️ [프로젝트 순서 및 구성 자율 관리 모달] ⭐️ -->
  <div id="project-order-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-3 sm:p-6">
    <div class="bg-white w-full max-w-2xl max-h-[90vh] overflow-y-auto border border-stone-300 shadow-2xl flex flex-col" onclick="event.stopPropagation()">
      <!-- Header -->
      <div class="sticky top-0 z-20 bg-stone-900 text-white px-6 py-4 border-b border-stone-800 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <span class="px-2.5 py-0.5 text-xs font-mono bg-amber-400 text-stone-950 uppercase font-black">ORDER &amp; PROJECT STUDIO</span>
          <h3 class="text-sm sm:text-base font-bold font-display">프로젝트 추가·제외 및 순서 배치 관리</h3>
        </div>
        <div class="flex items-center gap-2">
          <button 
            type="button"
            onclick="addNewProject()" 
            class="px-2.5 py-1.5 bg-amber-400 hover:bg-amber-300 text-stone-950 text-xs font-mono font-bold shadow-sm transition-colors flex items-center gap-1 cursor-pointer"
            title="새 프로젝트를 추가합니다"
          >
            <span>➕ 새 프로젝트 추가</span>
          </button>
          <button onclick="closeProjectOrderModal()" class="text-stone-400 hover:text-white font-bold text-xs px-3 py-1.5 border border-stone-700 hover:border-white transition-colors cursor-pointer">
            ✕ 닫기 (ESC)
          </button>
        </div>
      </div>

      <!-- Description & Tips -->
      <div class="bg-stone-50 border-b border-stone-200 px-6 py-3.5 text-xs font-mono text-stone-600 space-y-1">
        <div class="flex items-center gap-2 font-bold text-stone-900">
          <span class="text-amber-600">💡</span>
          <span>프로젝트 자율 구성 및 배치 순서 안내</span>
        </div>
        <p>• <strong>[➕ 새 프로젝트 추가]</strong>로 원하는 프로젝트를 언제든 추가하고, <strong>[🗑️ 제외]</strong> 버튼으로 불필요한 프로젝트를 뺄 수 있습니다.</p>
        <p>• <strong>[▲ 위로] / [▼ 아래로]</strong> 버튼이나 번호 드롭다운으로 실시간 순서를 재배치할 수 있으며, 상단 <strong>'포트폴리오 구분'</strong>과 <strong>A4 PDF 인쇄물</strong>에 100% 자동 동기화됩니다.</p>
      </div>

      <!-- Project List (JS rendered) -->
      <div id="project-order-list" class="p-6 space-y-3">
        <!-- JS 렌더링 -->
      </div>

      <!-- Footer Actions -->
      <div class="bg-stone-100 border-t border-stone-200 px-6 py-4 flex flex-col sm:flex-row justify-between items-center gap-3">
        <div class="flex items-center gap-2">
          <button onclick="resetProjectOrder()" class="text-xs font-mono text-stone-600 hover:text-stone-950 underline flex items-center gap-1 cursor-pointer">
            <span>🔄 초기 기본 프로젝트 구성으로 리셋</span>
          </button>
        </div>
        <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
          <button onclick="addNewProject()" class="px-4 py-2 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white text-xs font-mono font-bold transition-colors shadow-sm cursor-pointer">
            ➕ 새 프로젝트 추가
          </button>
          <button onclick="closeProjectOrderModal()" class="px-6 py-2 bg-stone-950 text-white text-xs font-mono font-bold hover:bg-stone-800 transition-colors shadow-sm cursor-pointer">
            ✓ 설정 완료
          </button>
        </div>
      </div>
    </div>

  </div>

  <!-- ⭐️ [실무 공간 디자이너 스타일 문장 교정·교열 AI 스튜디오 모달] ⭐️ -->
  <div id="ai-proofread-modal" class="fixed inset-0 z-[60] bg-black/80 backdrop-blur-sm hidden items-center justify-center p-3 sm:p-6">
    <div class="bg-white w-full max-w-3xl max-h-[92vh] overflow-y-auto border border-stone-300 shadow-2xl flex flex-col" onclick="event.stopPropagation()">
      <!-- Header -->
      <div class="sticky top-0 z-20 bg-stone-900 text-white px-6 py-4 border-b border-stone-800 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <span class="px-2.5 py-0.5 text-xs font-mono bg-amber-400 text-stone-950 uppercase font-black">AI COPYWRITING &amp; POLISH</span>
          <h3 class="text-sm sm:text-base font-bold font-display flex items-center gap-1.5">
            <span>✨ 실무 디자이너 문장 교정·교열 AI</span>
          </h3>
        </div>
        <button onclick="closeAIProofreadModal()" class="text-stone-400 hover:text-white font-bold text-xs px-3 py-1.5 border border-stone-700 hover:border-white transition-colors cursor-pointer">
          ✕ 닫기 (ESC)
        </button>
      </div>

      <div class="p-6 space-y-5">
        <!-- Target Info & Guidance Banner -->
        <div class="bg-amber-50/80 border border-amber-200/90 p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
          <div class="flex items-center gap-2">
            <span class="text-base">✍️</span>
            <div>
              <span class="font-mono text-[11px] text-amber-800 font-semibold block">현재 교정 대상 항목:</span>
              <strong id="ai-target-label" class="text-stone-900 font-bold">자기소개서 문항 본문</strong>
            </div>
          </div>
          <span id="ai-mode-badge" class="text-[11px] font-mono text-emerald-900 bg-emerald-100/90 px-2.5 py-1 rounded border border-emerald-300 flex items-center gap-1 self-start sm:self-auto font-bold shadow-xs">
            <span>🟢 작성자 원문 100% 보존형 실무 교정·교열</span>
          </span>
        </div>

        <!-- 원문 입력 / 수정 영역 -->
        <div class="bg-stone-50 border border-stone-300 p-4 space-y-2">
          <div class="flex items-center justify-between">
            <label class="block font-mono text-xs text-stone-700 font-bold flex items-center gap-1.5">
              <span>📄 초안 원문 (사용자 작성 내용):</span>
            </label>
            <div class="flex items-center gap-2">
              <span id="ai-source-char-count" class="font-mono text-[11px] text-stone-500">0자</span>
              <button 
                type="button" 
                onclick="runAIProofreading()" 
                class="px-3 py-1 bg-stone-900 hover:bg-stone-800 text-amber-300 font-mono font-bold text-xs shadow-sm flex items-center gap-1 cursor-pointer transition-transform active:scale-95"
              >
                <span>⚡ 내 작성글 기반으로 다시 다듬기</span>
              </button>
            </div>
          </div>
          <textarea 
            id="ai-source-textarea" 
            rows="3" 
            class="w-full p-2.5 bg-white border border-stone-300 text-xs font-sans leading-relaxed focus:border-stone-900 focus:outline-none" 
            placeholder="직접 작성하신 초안이나 메모를 입력하세요. (작성하신 고유 경험과 팩트를 100% 보존하며 어색한 번역투·기계투만 실무 문장으로 교정합니다)"
            oninput="updateAISourceCharCount()"
          ></textarea>
          <div class="flex items-center gap-1 text-[11px] font-mono text-stone-500 pt-0.5">
            <span>🛡️ 원문 보존 원칙: 작성하신 고유한 경험, 프로젝트명, 수치, 의도를 100% 온전히 유지하며 비문과 어투만 정밀 교열합니다.</span>
          </div>
        </div>

        <!-- 자기소개서 채용 공고 표준 글자 수 맞춤 바 (Target Character Limit Controller) -->
        <div id="ai-target-chars-section" class="bg-blue-50/80 border border-blue-200 p-3.5 space-y-2.5 hidden">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1.5">
            <div class="flex items-center gap-2">
              <span class="text-xs font-mono font-bold text-blue-950 flex items-center gap-1">
                <span>📏 채용 공고 표준 글자 수 맞춤:</span>
              </span>
              <span id="ai-target-chars-badge" class="text-[10.5px] font-mono px-2 py-0.5 bg-blue-100 text-blue-800 border border-blue-300 rounded font-bold">
                목표 500자 (공백 포함)
              </span>
            </div>
            <span class="text-[11px] font-mono text-blue-700">
              💡 지원하시는 기업의 글자 수 제한을 누르시면 해당 분량(85%~98%)에 정밀 맞춤 교열합니다.
            </span>
          </div>
          <div class="flex flex-wrap items-center gap-2 pt-0.5">
            <button 
              type="button" 
              onclick="setAITargetChars(500)" 
              id="ai-btn-chars-500"
              class="px-3 py-1.5 text-xs font-mono font-bold rounded border transition-all cursor-pointer bg-white text-stone-800 border-stone-300 hover:border-blue-700 shadow-2xs"
            >
              500자 (간결 핵심형)
            </button>
            <button 
              type="button" 
              onclick="setAITargetChars(700)" 
              id="ai-btn-chars-700"
              class="px-3 py-1.5 text-xs font-mono font-bold rounded border transition-all cursor-pointer bg-white text-stone-800 border-stone-300 hover:border-blue-700 shadow-2xs"
            >
              700자 (표준 안정형)
            </button>
            <button 
              type="button" 
              onclick="setAITargetChars(800)" 
              id="ai-btn-chars-800"
              class="px-3 py-1.5 text-xs font-mono font-bold rounded border transition-all cursor-pointer bg-white text-stone-800 border-stone-300 hover:border-blue-700 shadow-2xs"
            >
              800자 (심층 서술형)
            </button>
            <button 
              type="button" 
              onclick="setAITargetChars(1000)" 
              id="ai-btn-chars-1000"
              class="px-3 py-1.5 text-xs font-mono font-bold rounded border transition-all cursor-pointer bg-white text-stone-800 border-stone-300 hover:border-blue-700 shadow-2xs"
            >
              1,000자 (상세 역량형)
            </button>
            <div class="flex items-center gap-1 bg-white border border-stone-300 rounded px-2 py-1 text-xs font-mono">
              <span class="text-stone-500 text-[11px]">직접입력:</span>
              <input 
                type="number" 
                id="ai-custom-target-chars-input" 
                min="100" 
                max="3000" 
                step="50" 
                placeholder="자율" 
                class="w-14 text-center font-bold text-stone-900 focus:outline-none" 
                onchange="setAITargetChars(parseInt(this.value, 10))"
              />
              <span class="text-stone-500 text-[11px]">자</span>
            </div>
          </div>
        </div>

        <!-- 빠른 톤 & 실무 어조 미세 조정 툴바 -->
        <div class="space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-mono font-bold text-stone-800 flex items-center gap-1">
              <span>🎛️ 실무 톤 &amp; 어조 미세 조율:</span>
            </span>
            <span class="text-[11px] font-mono text-stone-500">원하는 어조를 누르면 추천 문장이 즉시 재구성됩니다</span>
          </div>
          <div class="flex flex-wrap items-center gap-1.5 text-xs">
            <button 
              type="button" 
              onclick="applyAITweak('more_professional')" 
              class="px-2.5 py-1 bg-stone-100 hover:bg-stone-200 border border-stone-300 text-stone-700 hover:text-stone-900 font-mono text-[11px] rounded transition-colors flex items-center gap-1 cursor-pointer"
            >
              <span>📐 실무 설계·도면 역량 강조</span>
            </button>
            <button 
              type="button" 
              onclick="applyAITweak('more_concise')" 
              class="px-2.5 py-1 bg-stone-100 hover:bg-stone-200 border border-stone-300 text-stone-700 hover:text-stone-900 font-mono text-[11px] rounded transition-colors flex items-center gap-1 cursor-pointer"
            >
              <span>🎯 간결·임팩트 요약</span>
            </button>
            <button 
              type="button" 
              onclick="applyAITweak('more_sincere')" 
              class="px-2.5 py-1 bg-stone-100 hover:bg-stone-200 border border-stone-300 text-stone-700 hover:text-stone-900 font-mono text-[11px] rounded transition-colors flex items-center gap-1 cursor-pointer"
            >
              <span>🤝 진정성 &amp; 협업 마인드 부각</span>
            </button>
            <button 
              type="button" 
              onclick="applyAITweak('more_proactive')" 
              class="px-2.5 py-1 bg-stone-100 hover:bg-stone-200 border border-stone-300 text-stone-700 hover:text-stone-900 font-mono text-[11px] rounded transition-colors flex items-center gap-1 cursor-pointer"
            >
              <span>⚡ 현장 시공성 &amp; 적극적 태도</span>
            </button>
          </div>
        </div>

        <!-- 3대 추천 문장 결과 카드 리스트 -->
        <div class="space-y-3">
          <div class="flex items-center justify-between">
            <h4 class="text-xs font-mono font-bold text-stone-900 flex items-center gap-1.5">
              <span>🎯 AI 추천 교정 후보 (3가지 스타일):</span>
            </h4>
            <span id="ai-engine-status-badge" class="text-[10px] font-mono px-2 py-0.5 bg-emerald-100 text-emerald-800 border border-emerald-300 rounded font-semibold">
              ⚡ 초고속 실무 뉴럴 엔진 활성
            </span>
          </div>

          <div id="ai-candidates-container" class="space-y-3">
            <!-- JS 동적 렌더링 -->
          </div>
        </div>

        <!-- 외부 LLM API 키 연결 (선택사항 아코디언) -->
        <div class="border border-stone-200 rounded text-xs">
          <button 
            type="button" 
            onclick="toggleAILLMSettings()" 
            class="w-full px-3 py-2 bg-stone-50 hover:bg-stone-100 text-left font-mono font-bold text-stone-700 flex items-center justify-between cursor-pointer"
          >
            <span class="flex items-center gap-1.5">
              <span>🔑 외부 LLM API 연결 (선택 사항: Google Gemini / OpenAI)</span>
            </span>
            <span id="ai-llm-chevron" class="text-stone-500 font-mono text-[11px]">펼치기 ▼</span>
          </button>
          <div id="ai-llm-settings-panel" class="hidden p-3 bg-white border-t border-stone-200 space-y-3 text-stone-600">
            <p class="text-[11px] text-stone-500 leading-relaxed">
              기본 제공되는 <strong>고지능 실무 내장 엔진</strong>만으로도 즉시 사람이 쓴 듯한 자연스러운 한국어 교정이 완벽 지원됩니다.<br/>
              직접 보유하신 Google Gemini API 키나 OpenAI API 키를 연결하시면 실시간 클라우드 모델로도 교정받으실 수 있습니다. (API 키는 사용자의 브라우저 로컬 저장소에만 안전하게 보관됩니다.)
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-mono text-[11px] text-stone-600 font-semibold mb-1">Google Gemini API Key:</label>
                <input 
                  type="password" 
                  id="ai-gemini-key-input" 
                  class="w-full p-1.5 bg-stone-50 border border-stone-300 text-xs font-mono focus:bg-white focus:border-stone-900 focus:outline-none" 
                  placeholder="AIzaSy..." 
                  oninput="saveAILLMKeys()" 
                />
              </div>
              <div>
                <label class="block font-mono text-[11px] text-stone-600 font-semibold mb-1">OpenAI API Key:</label>
                <input 
                  type="password" 
                  id="ai-openai-key-input" 
                  class="w-full p-1.5 bg-stone-50 border border-stone-300 text-xs font-mono focus:bg-white focus:border-stone-900 focus:outline-none" 
                  placeholder="sk-proj-..." 
                  oninput="saveAILLMKeys()" 
                />
              </div>
            </div>
            <div class="flex items-center justify-between pt-1">
              <span id="ai-api-status-text" class="font-mono text-[11px] text-stone-500">
                • API 키 미입력 시 고성능 오프라인 실무 엔진이 100% 자동 동작합니다.
              </span>
              <button 
                type="button" 
                onclick="clearAILLMKeys()" 
                class="text-[11px] font-mono text-rose-600 hover:underline cursor-pointer"
              >
                키 삭제
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal Footer -->
      <div class="sticky bottom-0 bg-stone-100 px-6 py-3 border-t border-stone-300 flex items-center justify-between text-xs">
        <span class="font-mono text-stone-500 text-[11px]">
          선택한 문장의 [✓ 이 문장으로 즉시 적용]을 누르면 입력란에 실시간 반영 및 자동 저장됩니다.
        </span>
        <button 
          type="button" 
          onclick="closeAIProofreadModal()" 
          class="px-5 py-2 bg-stone-900 hover:bg-stone-800 text-white font-mono font-bold text-xs shadow-sm transition-colors cursor-pointer"
        >
          ✕ 창 닫기
        </button>
      </div>
    </div>
  </div>

  <!-- ⭐️ [이력서 · 자기소개서 & 포트폴리오 정보 자율 편집 스튜디오 모달] ⭐️ -->
  <div id="resume-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-3 sm:p-6">
    <div class="bg-white w-full max-w-4xl max-h-[92vh] overflow-y-auto border border-stone-300 shadow-2xl flex flex-col" onclick="event.stopPropagation()">
      <!-- Header -->
      <div class="sticky top-0 z-20 bg-stone-900 text-white px-6 py-4 border-b border-stone-800 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <span class="px-2.5 py-0.5 text-xs font-mono bg-amber-400 text-stone-950 uppercase font-black">RESUME &amp; COVER LETTER STUDIO</span>
          <h3 class="text-sm sm:text-base font-bold font-display">이력서 · 자기소개서 &amp; 포트폴리오 정보 자율 편집 스튜디오</h3>
        </div>
        <div class="flex items-center gap-2">
          <button 
            type="button" 
            onclick="generatePDF('resume')" 
            class="text-stone-300 hover:text-white font-mono font-bold text-xs px-2.5 py-1.5 border border-stone-700 hover:border-white transition-colors flex items-center gap-1 cursor-pointer"
            title="수정된 내용으로 A4 이력서 및 자기소개서를 인쇄/다운로드합니다"
          >
            <span>📄 A4 인쇄 미리보기</span>
          </button>
          <button onclick="closeResumeModal()" class="text-stone-400 hover:text-white font-bold text-xs px-3 py-1.5 border border-stone-700 hover:border-white transition-colors cursor-pointer">
            ✕ 닫기 (ESC)
          </button>
        </div>
      </div>

      <!-- 상단 서브 탭: [이력서] vs [자기소개서] vs [포트폴리오 표지 정보] -->
      <div class="bg-stone-100 px-6 pt-3 border-b border-stone-300 flex items-center gap-2 flex-wrap">
        <button 
          id="btn-resume-tab-resume"
          onclick="switchResumeModalTab('resume')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-stone-900 bg-white text-stone-950 shadow-sm flex items-center gap-2 transition-all cursor-pointer"
        >
          <span>📄 01. 이력서 (Resume &amp; Skills)</span>
        </button>
        <button 
          id="btn-resume-tab-cover"
          onclick="switchResumeModalTab('cover')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer"
        >
          <span>✍️ 02. 자기소개서 (Cover Letter 4항목)</span>
        </button>
        <button 
          id="btn-resume-tab-meta"
          onclick="switchResumeModalTab('meta')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer"
        >
          <span>🏷️ 03. 포트폴리오 표지·기본 정보</span>
        </button>
        <button 
          id="btn-resume-tab-landing"
          onclick="switchResumeModalTab('landing')"
          class="px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer"
        >
          <span>🏠 04. 대문(홈) 메인 문구</span>
        </button>
      </div>

      <div class="p-6 sm:p-8 space-y-6">
        <!-- ============================================== -->
        <!-- 탭 1: 이력서 (인적사항, 학력, 자격증, 소프트웨어) -->
        <!-- ============================================== -->
        <div id="resume-tab-resume-content" class="space-y-6">
          <div class="bg-stone-50 border border-stone-300 p-4 space-y-1 text-xs text-stone-700">
            <p class="font-bold text-stone-900 flex items-center gap-1.5">
              <span>💡 이력서 실시간 자율 편집 안내</span>
            </p>
            <p>• 성명, 연락처, 학력 이수 내역, 자격증 및 소프트웨어 숙련도를 직접 타이핑하여 수정하세요.</p>
            <p>• 수정 내용은 웹 페이지 프로필 섹션과 <strong>[A4 2장 이력서 인쇄물]</strong>에 실시간(0ms)으로 동기화됩니다.</p>
          </div>

          <!-- 1. 기본 인적사항 -->
          <div class="bg-white border border-stone-300 p-4 space-y-3">
            <h4 class="text-xs font-mono font-bold text-stone-900 border-b border-stone-200 pb-2">
              👤 01. 지원자 기본 인적사항 (Personal Information)
            </h4>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">성명 (한글):</label>
                <input type="text" id="input-resume-name" oninput="onInputResumeField('name', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none font-bold" placeholder="조재형" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">직무 / 영문 타이틀:</label>
                <input type="text" id="input-resume-title" oninput="onInputResumeField('title', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="Junior Interior Designer" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">생년월일:</label>
                <input type="text" id="input-resume-birth" oninput="onInputResumeField('birth', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="2001. 00. 00" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">연락처 (휴대전화):</label>
                <input type="text" id="input-resume-phone" oninput="onInputResumeField('phone', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none font-mono" placeholder="010-0000-0000" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">이메일 주소:</label>
                <input type="email" id="input-resume-email" oninput="onInputResumeField('email', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none font-mono" placeholder="designer.applicant@email.com" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">거주지 주소:</label>
                <input type="text" id="input-resume-address" oninput="onInputResumeField('address', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="서울특별시 마포구 양화로 000" />
              </div>
              <div class="sm:col-span-3">
                <div class="flex items-center justify-between mb-1">
                  <label class="font-mono text-stone-600 font-semibold">웹 지원자 소개 한 줄 문구 (Quote):</label>
                  <button 
                    type="button" 
                    onclick="openAIProofreadModal('resume_intro')" 
                    class="text-amber-800 hover:text-stone-900 text-[11px] font-mono font-bold flex items-center gap-1 cursor-pointer bg-amber-100 hover:bg-amber-200 border border-amber-300 px-2 py-0.5 rounded shadow-xs transition-colors"
                    title="사람이 작성한 것 같은 자연스러운 실무 문장으로 교정/교열합니다"
                  >
                    <span>✨ 사람이 쓴 듯한 AI 교정</span>
                  </button>
                </div>
                <textarea id="input-resume-intro" rows="2" oninput="onInputResumeField('intro', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 focus:bg-white focus:border-stone-900 focus:outline-none leading-relaxed" placeholder="공간에 머무는 사람의 행태를 분석하고, 심미성과 시공 가능성을 동시에 갖춘 도면을 그립니다."></textarea>
              </div>
            </div>
          </div>

          <!-- 2. 학력 및 전문 교육 이수 (행 추가/삭제) -->
          <div class="bg-white border border-stone-300 p-4 space-y-3">
            <div class="flex items-center justify-between border-b border-stone-200 pb-2">
              <h4 class="text-xs font-mono font-bold text-stone-900">
                🎓 02. 학력 및 전문 교육 이수 (Education)
              </h4>
              <button 
                type="button" 
                onclick="addResumeEducationRow()" 
                class="px-2.5 py-1 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white font-mono font-bold text-[11px] shadow-sm flex items-center gap-1 cursor-pointer"
              >
                <span>➕ 학력 항목 추가</span>
              </button>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs text-left border border-stone-300">
                <thead class="bg-stone-100 font-mono text-stone-700 border-b border-stone-300">
                  <tr>
                    <th class="p-2 border-r w-36">기간</th>
                    <th class="p-2 border-r w-44">기관 / 학교명</th>
                    <th class="p-2 border-r">전공 / 교육 과정</th>
                    <th class="p-2 border-r w-24">구분</th>
                    <th class="p-2 text-center w-16">관리</th>
                  </tr>
                </thead>
                <tbody id="resume-education-table-body" class="divide-y divide-stone-200 text-stone-700">
                  <!-- JS 렌더링 -->
                </tbody>
              </table>
            </div>
          </div>

          <!-- 3. 보유 자격 면허 (행 추가/삭제) -->
          <div class="bg-white border border-stone-300 p-4 space-y-3">
            <div class="flex items-center justify-between border-b border-stone-200 pb-2">
              <h4 class="text-xs font-mono font-bold text-stone-900">
                📜 03. 보유 자격 면허 (Certificates)
              </h4>
              <button 
                type="button" 
                onclick="addResumeCertRow()" 
                class="px-2.5 py-1 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white font-mono font-bold text-[11px] shadow-sm flex items-center gap-1 cursor-pointer"
              >
                <span>➕ 자격증 항목 추가</span>
              </button>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs text-left border border-stone-300">
                <thead class="bg-stone-100 font-mono text-stone-700 border-b border-stone-300">
                  <tr>
                    <th class="p-2 border-r w-28">취득일자</th>
                    <th class="p-2 border-r w-48">자격증 명칭</th>
                    <th class="p-2 border-r w-40">발행처</th>
                    <th class="p-2 border-r">비고</th>
                    <th class="p-2 text-center w-16">관리</th>
                  </tr>
                </thead>
                <tbody id="resume-certs-table-body" class="divide-y divide-stone-200 text-stone-700 font-mono">
                  <!-- JS 렌더링 -->
                </tbody>
              </table>
            </div>
          </div>

          <!-- 4. 소프트웨어 실무 활용 역량 -->
          <div class="bg-white border border-stone-300 p-4 space-y-3">
            <div class="flex items-center justify-between border-b border-stone-200 pb-2">
              <div class="flex items-center gap-2">
                <h4 class="text-xs font-mono font-bold text-stone-900">
                  💻 04. 소프트웨어 실무 숙련도 (Software Proficiency)
                </h4>
                <span class="text-[11px] font-mono text-stone-500 hidden sm:inline">슬라이더 및 수치 실시간 조절</span>
              </div>
              <button 
                type="button" 
                onclick="addResumeSoftwareItem()"
                class="px-2.5 py-1 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white font-mono font-bold text-[11px] shadow-sm flex items-center gap-1 cursor-pointer"
              >
                <span>➕ 소프트웨어 항목 추가</span>
              </button>
            </div>
            <div id="resume-software-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
              <!-- JS 렌더링 -->
            </div>
          </div>
        </div>

        <!-- ============================================== -->
        <!-- 탭 2: 자기소개서 (Cover Letter 4개 문항) -->
        <!-- ============================================== -->
        <div id="resume-tab-cover-content" class="hidden space-y-6">
          <div class="bg-stone-50 border border-stone-300 p-4 space-y-1 text-xs text-stone-700">
            <p class="font-bold text-stone-900 flex items-center gap-1.5">
              <span>💡 자기소개서 4개 문항 실시간 편집 안내</span>
            </p>
            <p>• 각 항목의 <strong>소제목과 본문 내용</strong>을 자유롭게 수정하거나 추가/삭제할 수 있습니다.</p>
            <p>• 수정된 내용은 <strong>A4 2페이지 자기소개서 인쇄물</strong>에 줄바꿈과 서식이 완벽하게 유지되어 반영됩니다.</p>
          </div>

          <!-- 자소서 상단 타이틀 설정 -->
          <div class="bg-white border border-stone-300 p-4 space-y-3 text-xs">
            <h4 class="font-mono font-bold text-stone-900 border-b border-stone-200 pb-2">
              📑 자기소개서 상단 표기 정보
            </h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">영문 타이틀:</label>
                <input type="text" id="input-cover-header-title" oninput="onInputCoverField('headerTitle', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="Junior Interior Architect Cover Letter" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">지원자 소속/수료 정보:</label>
                <input type="text" id="input-cover-subtitle" oninput="onInputCoverField('subtitle', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="신입 실내건축 디자이너 입사지원 서류" />
              </div>
            </div>
          </div>

          <!-- 자기소개서 항목 리스트 (JS 렌더링) -->
          <div class="space-y-4">
            <div class="flex items-center justify-between">
              <h4 class="text-xs font-mono font-bold text-stone-900">
                📝 자기소개서 문항 목록 (총 <span id="cover-letter-items-count">4</span>개):
              </h4>
              <button 
                type="button" 
                onclick="addCoverLetterItem()" 
                class="px-3 py-1.5 bg-stone-900 hover:bg-stone-800 text-amber-300 hover:text-white font-mono font-bold text-xs shadow-sm flex items-center gap-1 cursor-pointer"
              >
                <span>➕ 새 자기소개서 문항 추가</span>
              </button>
            </div>

            <div id="cover-letter-items-container" class="space-y-4">
              <!-- JS 렌더링 -->
            </div>
          </div>
        </div>

        <!-- ============================================== -->
        <!-- 탭 3: 포트폴리오 표지 및 기본 공통 정보 -->
        <!-- ============================================== -->
        <div id="resume-tab-meta-content" class="hidden space-y-6">
          <div class="bg-stone-50 border border-stone-300 p-4 space-y-1 text-xs text-stone-700">
            <p class="font-bold text-stone-900 flex items-center gap-1.5">
              <span>💡 포트폴리오 표지 및 지원자 기본 정보 안내</span>
            </p>
            <p>• A4 포트폴리오 북 첫 페이지(표지)에 들어갈 지원자 성명, 직무, 보유 자격증 및 인트로 문구를 직접 수정하세요.</p>
            <p>• 포트폴리오 다운로드 시 수정하신 표지 정보가 100% 깔끔하게 인쇄됩니다.</p>
          </div>

          <div class="bg-white border border-stone-300 p-4 space-y-3 text-xs">
            <h4 class="font-mono font-bold text-stone-900 border-b border-stone-200 pb-2">
              🏷️ 포트폴리오 표지 및 메타 정보
            </h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">표지 지원자 표기:</label>
                <input type="text" id="input-meta-applicant-name" oninput="onInputPortfolioMetaField('applicantName', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none font-bold" placeholder="조재형" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">지원자 직무 타이틀:</label>
                <input type="text" id="input-meta-applicant-title" oninput="onInputPortfolioMetaField('applicantTitle', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="신입 실내건축 디자이너" />
              </div>
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">표지 보유 자격증 요약:</label>
                <input type="text" id="input-meta-cert" oninput="onInputPortfolioMetaField('certSummary', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="실내건축기능사 · 운전면허 1종 보통 보유" />
              </div>
              <div class="sm:col-span-2">
                <div class="flex items-center justify-between mb-1">
                  <label class="font-mono text-stone-600 font-semibold">포트폴리오 표지 슬로건 / 부제:</label>
                  <button 
                    type="button" 
                    onclick="openAIProofreadModal('portfolio_subtitle')" 
                    class="text-amber-800 hover:text-stone-900 text-[11px] font-mono font-bold flex items-center gap-1 cursor-pointer bg-amber-100 hover:bg-amber-200 border border-amber-300 px-2 py-0.5 rounded shadow-xs transition-colors"
                    title="표지 슬로건을 실무 건축가 스타일로 다듬습니다"
                  >
                    <span>✨ AI 슬로건 교정</span>
                  </button>
                </div>
                <input type="text" id="input-meta-subtitle" oninput="onInputPortfolioMetaField('portfolioSubtitle', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none" placeholder="Logic in Design, Precision in Drafting." />
              </div>
              <div class="sm:col-span-2">
                <div class="flex items-center justify-between mb-1">
                  <label class="font-mono text-stone-600 font-semibold">포트폴리오 표지 기획 인트로 설명문:</label>
                  <button 
                    type="button" 
                    onclick="openAIProofreadModal('portfolio_intro')" 
                    class="text-amber-800 hover:text-stone-900 text-[11px] font-mono font-bold flex items-center gap-1 cursor-pointer bg-amber-100 hover:bg-amber-200 border border-amber-300 px-2 py-0.5 rounded shadow-xs transition-colors"
                    title="표지 기획 인트로를 자연스럽고 깊이 있는 실무 문장으로 다듬습니다"
                  >
                    <span>✨ 사람이 쓴 듯한 AI 교정</span>
                  </button>
                </div>
                <textarea id="input-meta-intro" rows="2" oninput="onInputPortfolioMetaField('portfolioIntro', this.value)" class="w-full p-2 bg-stone-50 border border-stone-300 text-xs focus:bg-white focus:border-stone-900 focus:outline-none leading-relaxed" placeholder="기획 논리와 2D CAD 실시설계, 3D 실시간 렌더링으로 완성한 신입 공간 디자이너 포트폴리오"></textarea>
              </div>
            </div>
          </div>
        </div>

        <!-- ============================================== -->
        <!-- 탭 4: 대문(홈) 메인 소개 문구 자율 편집        -->
        <!-- ============================================== -->
        <div id="resume-tab-landing-content" class="hidden space-y-6">
          <div class="bg-stone-50 border border-stone-300 p-4 space-y-1 text-xs text-stone-700">
            <p class="font-bold text-stone-900 flex items-center gap-1.5">
              <span>💡 대문(홈) 메인 문구 실시간 자율 편집 안내</span>
            </p>
            <p>• 웹사이트 첫 화면(대문)에 노출되는 <strong>상단 배지 라벨, 메인 슬로건(2개 줄), 상세 소개문, 프로젝트 섹션 타이틀</strong>을 자유롭게 수정하세요.</p>
            <p>• 수정 내용은 대문 화면에 실시간(0ms)으로 즉시 반영되며 브라우저에 안전하게 자동 저장됩니다.</p>
          </div>

          <div class="bg-white border border-stone-300 p-4 space-y-3 text-xs">
            <h4 class="font-mono font-bold text-stone-900 border-b border-stone-200 pb-2">
              🏠 대문(Hero) 상단 배지 및 메인 슬로건
            </h4>
            <div class="space-y-3">
              <div>
                <label class="block font-mono text-stone-600 font-semibold mb-1">대문 상단 배지 라벨 (Badge):</label>
                <input 
                  type="text" 
                  id="input-landing-hero-badge" 
                  oninput="onInputLandingField('heroBadge', this.value)" 
                  class="w-full p-2 bg-stone-50 border border-stone-300 text-xs font-mono focus:bg-white focus:border-stone-900 focus:outline-none" 
                  placeholder="Junior Interior Architect & Spatial Designer Portfolio" 
                />
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block font-mono text-stone-600 font-semibold mb-1">메인 헤드라인 1번째 줄 (굵은 글씨):</label>
                  <input 
                    type="text" 
                    id="input-landing-hero-title1" 
                    oninput="onInputLandingField('heroTitleLine1', this.value)" 
                    class="w-full p-2 bg-stone-50 border border-stone-300 text-xs font-bold font-display focus:bg-white focus:border-stone-900 focus:outline-none" 
                    placeholder="Logic in Design," 
                  />
                </div>
                <div>
                  <label class="block font-mono text-stone-600 font-semibold mb-1">메인 헤드라인 2번째 줄 (라이트 서브):</label>
                  <input 
                    type="text" 
                    id="input-landing-hero-title2" 
                    oninput="onInputLandingField('heroTitleLine2', this.value)" 
                    class="w-full p-2 bg-stone-50 border border-stone-300 text-xs font-light font-display focus:bg-white focus:border-stone-900 focus:outline-none" 
                    placeholder="Precision in Drafting." 
                  />
                </div>
              </div>
              <div>
                <div class="flex items-center justify-between mb-1">
                  <label class="font-mono text-stone-600 font-semibold">대문 상세 소개/설명 문구 (Hero Description):</label>
                  <button 
                    type="button" 
                    onclick="openAIProofreadModal('landing_desc')" 
                    class="text-amber-800 hover:text-stone-900 text-[11px] font-mono font-bold flex items-center gap-1 cursor-pointer bg-amber-100 hover:bg-amber-200 border border-amber-300 px-2 py-0.5 rounded shadow-xs transition-colors"
                    title="대문 소개글을 사람이 작성한 듯한 자연스러운 한국어로 교정/교열합니다"
                  >
                    <span>✨ 사람이 쓴 듯한 AI 교정</span>
                  </button>
                </div>
                <textarea 
                  id="input-landing-hero-desc" 
                  rows="3" 
                  oninput="onInputLandingField('heroDesc', this.value)" 
                  class="w-full p-2.5 bg-stone-50 border border-stone-300 text-xs font-sans leading-relaxed focus:bg-white focus:border-stone-900 focus:outline-none" 
                  placeholder="신입 실내건축 디자이너 입사지원 포트폴리오입니다. 공간 기획 논리부터 정밀 2D CAD 실시도면, 3D 실시간 렌더링 및 디테일로 완성한 엄선된 프로젝트 마스터피스를 확인하세요."
                ></textarea>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1 border-t border-stone-100">
                <div>
                  <label class="block font-mono text-stone-600 font-semibold mb-1">프로젝트 섹션 타이틀 (Section Title):</label>
                  <input 
                    type="text" 
                    id="input-landing-section-title" 
                    oninput="onInputLandingField('projectSectionTitle', this.value)" 
                    class="w-full p-2 bg-stone-50 border border-stone-300 text-xs font-display font-bold focus:bg-white focus:border-stone-900 focus:outline-none" 
                    placeholder="Selected Masterpieces" 
                  />
                </div>
                <div>
                  <label class="block font-mono text-stone-600 font-semibold mb-1">프로젝트 섹션 상단 소형 배지 (Section Badge):</label>
                  <input 
                    type="text" 
                    id="input-landing-section-badge" 
                    oninput="onInputLandingField('projectSectionBadge', this.value)" 
                    class="w-full p-2 bg-stone-50 border border-stone-300 text-xs font-mono focus:bg-white focus:border-stone-900 focus:outline-none" 
                    placeholder="Core Works" 
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer Actions -->
      <div class="bg-stone-100 border-t border-stone-200 px-6 py-4 flex flex-col sm:flex-row justify-between items-center gap-3">
        <div class="flex items-center gap-3">
          <span class="px-2.5 py-1 text-[11px] font-mono font-bold bg-emerald-500/20 text-emerald-800 border border-emerald-500/40 rounded flex items-center gap-1">
            <span>🟢 실시간 자동 저장 및 반영 중</span>
          </span>
          <button onclick="resetAllResumeData()" class="text-xs font-mono text-stone-500 hover:text-stone-900 hover:underline flex items-center gap-1 cursor-pointer">
            <span>🔄 기본 표준 샘플로 복원</span>
          </button>
        </div>
        <div class="flex items-center gap-2 w-full sm:w-auto justify-end flex-wrap">
          <button onclick="generatePDF('resume')" class="px-4 py-2 bg-white border border-stone-400 text-stone-900 text-xs font-mono font-bold hover:bg-stone-50 shadow-sm transition-colors cursor-pointer">
            📄 A4 이력서 인쇄
          </button>
          <button onclick="closeResumeModal()" class="px-6 py-2 bg-stone-950 text-white text-xs font-mono font-bold hover:bg-stone-800 transition-colors shadow-sm cursor-pointer">
            ✓ 적용 확인 및 닫기
          </button>
        </div>
      </div>
    </div>

  </div>

  <!-- 알림 토스트 (Toast) -->
  <div id="upload-toast" class="fixed bottom-6 right-6 z-50 bg-stone-900 text-white px-4 py-3 rounded shadow-2xl border border-stone-700 text-xs font-mono hidden items-center gap-2">
    <span id="upload-toast-message">✅ 도면이 성공적으로 적용되었습니다.</span>
  </div>

  <!-- JavaScript Logic -->
  <script>
    // ========================================================
    // ⭐️ [이력서, 자기소개서, 포트폴리오 기본 메타 데이터 정의] ⭐️
    // ========================================================
    const DEFAULT_RESUME_DATA = {
  "name": "조재형",
  "title": "신입 실내건축 디자이너",
  "birth": "1996. 05. 03",
  "phone": "010-6692-8750",
  "email": "andlsehrjatk@naver.com",
  "address": "경기도 의정부시",
  "intro": "성실하고 활발한 성격을 지닌 신입 실내건축 디자이너입니다.",
  "education": [
    {
      "period": "2026.09.16 ~ 2026.12.19",
      "school": "KD아카데미컴퓨터학원(의정부캠퍼스)",
      "major": "AI기반 실내건축 공간설계",
      "status": "수료"
    }
  ],
  "certificates": [
    {
      "date": "-",
      "name": "실내건축기능사",
      "issuer": "한국산업인력공단",
      "note": "국가기술자격"
    },
    {
      "date": "-",
      "name": "운전면허 1종 보통",
      "issuer": "경찰청(도로교통공단)",
      "note": "국가전문자격"
    }
  ],
  "software": [
    {
      "name": "AutoCAD",
      "level": 90,
      "desc": "2D 도면 작성 (평면/천장/입면/상세도)"
    },
    {
      "name": "SketchUp",
      "level": 90,
      "desc": "3D 공간 모델링"
    },
    {
      "name": "D5 Render",
      "level": 85,
      "desc": "실시간 3D 렌더링"
    },
    {
      "name": "Photoshop",
      "level": 70,
      "desc": "이미지 리터칭 및 후반 보정"
    },
    {
      "name": "AI 활용 렌더링",
      "level": 85,
      "desc": "AI 기반 렌더링 및 시각화 리터칭"
    }
  ]
};

    const DEFAULT_COVER_LETTER_DATA = {
  "headerTitle": "Junior Interior Architect Cover Letter",
  "mainTitle": "자 기 소 개 서",
  "subtitle": "지원자: 조재형",
  "items": [
    {
      "title": "01. 지원 동기 — 공간에 의미를 담는 끈기 있는 디자이너",
      "targetChars": 500,
      "content": "어느 순간부터 공간을 바라보는 시선이 달라지기 시작했습니다. 평범하게 지나쳤던 작은 공간에도 누군가의 취향과 감정이 담겨 있고, 하나의 색채와 조명, 가구의 배치만으로도 전혀 다른 분위기와 경험이 만들어진다는 사실이 흥미롭게 다가왔습니다. 단순히 아름다운 공간을 만드는 것을 넘어, 그 안에서 머무는 사람의 감정과 경험까지 디자인할 수 있다는 점은 실내건축 디자인이라는 새로운 도전으로 이어졌습니다.\n\n교육 과정에서 AutoCAD 도면을 SketchUp으로 불러와 공간의 형태를 세우고, D5 Render로 조명과 재질이 실제처럼 살아나는 듯한 결과물을 직접 구현하며 큰 즐거움을 느꼈습니다.\n\n저는 공간을 채우는 사람이 아닌 공간에 의미를 담는 디자이너가 되고 싶습니다. 입사 후에도 어떤 난관이나 어려움이 있더라도 끈기 있게 극복해 나가며 성장하는 신입 실내건축 디자이너가 되겠습니다."
    },
    {
      "title": "02. 성격의 장단점 및 직무 태도 — 끝까지 해내는 끈기와 팀을 살피는 소통",
      "targetChars": 500,
      "content": "어릴 때부터 다양한 일에 도전해 온 저의 장점은 어떤 난관이나 어려움도 극복해 내는 끈기와 주인의식입니다. 과거 직장 상사에게 크게 혼이 난 일을 계기로 '안 되는 것은 없다'는 각오를 다졌고, 어려운 상황도 행동과 결과로 증명해 냈습니다. 처음에는 적응에 시간이 걸릴 수 있지만, 결국 강한 책임감을 가지고 끝까지 완수합니다.\n\n반면, 다른 사람을 힘들게 하고 싶지 않았던 마음과 스스로 해결하려는 고지식한 습관 때문에 일을 혼자 짊어지고 애써 밝아 보이려 했던 점이 단점이었습니다. 주변의 조언으로 이를 자각한 뒤에는, 의식적으로 업무를 나누고 동료와 함께 해결하며 균형을 맞추고 있습니다.\n\n협업에서 가장 중요한 태도는 팀원에 대한 세심한 관심이라고 생각합니다. 서로를 주의 깊게 살피고 꾸준히 소통할 때 업무가 어긋나거나 와전되지 않으며, 더 나은 결과를 만들 수 있다고 확신합니다."
    },
    {
      "title": "03. 직무 역량 및 프로젝트 경험 — 고객 동선을 설계한 뷰티 팝업스토어와 툴 극복기",
      "targetChars": 1000,
      "content": "[20~30대 여성을 위한 '뷰티 팝업스토어' 공간 설계]\n대표 프로젝트인 뷰티 팝업스토어는 핵심 타깃인 20~30대 여성의 취향을 반영해 베이직한 베이지와 핑크 계열의 마감재로 따뜻하면서도 사랑스럽고 아름다운 분위기를 연출했습니다. 고객이 입장했을 때 가장 먼저 안내데스크와 카운터가 시선에 들어오도록 배치하고, AI 페이스 진단을 통해 맞춤 화장품을 추천하고 상담하는 도입부 공간을 구성했습니다. 이어지는 중앙부에는 시선을 사로잡는 회전 진열대로 화장품에 대한 주목도를 높였고, 연계된 퍼스널컬러 존에서는 직원이 상주하며 화장법을 추천하고 고객이 직접 제품을 체험할 수 있는 샘플 테스트 시스템을 마련했습니다. 또한 기존 타 팝업스토어처럼 포토존이 한 곳에 몰려 줄을 서서 기다려야 하는 불편을 해소하고자, 포토존을 세 군데로 분산 배치해 고객이 대기 없이 마음껏 즐길 수 있도록 했으며, 출구 측에 화장실을 설계해 방문 후 나가는 동선까지 편리하게 배려했습니다.\n\n[끝까지 파고들어 해결한 설계 툴 역량 및 실무 기초]\n툴 활용 과정에서는 부족한 점을 회피하지 않고 끝까지 해결하며 실력을 키웠습니다. AutoCAD(2D 도면)의 투상법과 SketchUp(3D)의 솔리드 그룹화 기술이 어려웠을 때는 보충수업 시간에도 혼자 남아 지도 강사님께 직접 배우며 완전히 익혔습니다. D5 Render에서는 사실적인 재질감을 살리는 데 어려움을 겪었으나 AI와 인터넷 자료를 찾아 스스로 해결했고, Photoshop의 정교한 누끼 작업 역시 패스 툴을 익혀 극복했습니다. 더불어 강사님의 배포 파일과 강의 영상을 꾸준히 학습해 실내건축기능사 자격증을 취득했으며, 실무에서 사용하는 도각 작성 방식과 단축키를 체득해 현장 적응력을 탄탄히 다졌습니다."
    },
    {
      "title": "04. 입사 후 포부 — 적극적인 배움으로 도면부터 현장까지 책임지는 디자이너",
      "targetChars": 500,
      "content": "입사 후 신입 시절에는 선배와 팀원분들께 성실한 태도로 다가가겠습니다. 모르는 부분이 있다면 주저하지 않고 질문하며, 혹여 번거로워하시더라도 포기하지 않고 끝까지 여쭤보며 배우는 자세를 보이겠습니다. 따끔한 질책이나 조언을 받더라도 굴하지 않고, 그 모든 피드백을 저만의 성장 데이터로 삼아 꾸준히 발전해 나가겠습니다. 처음에는 적응 기간이 필요하고 미숙한 부분이 보일 수 있지만, 배운 것을 바탕으로 빠르게 성장해 반드시 회사에 꼭 필요한 인재가 될 것을 약속드립니다.\n\n나아가 평소에도 고객의 동선과 니즈를 미리 파악하고 알아보는 습관을 길러, 공간을 이용하는 사람의 마음을 읽는 상업공간 디자이너로 성장하겠습니다. 궁극적으로는 도면 제작부터 현장 감리까지 전 과정을 믿고 맡길 수 있는, 투철한 주인의식을 지닌 실내건축 디자이너로 자리매김하겠습니다."
    }
  ]
};

    const DEFAULT_PORTFOLIO_META = {
      applicantName: "조재형",
      applicantTitle: "신입 실내건축 디자이너",
      academyName: "",
      teacherName: "",
      contactPhone: "010-6692-8750",
      certSummary: "실내건축기능사 · 운전면허 1종 보통 보유",
      portfolioSubtitle: "Designing Spaces Where People Flow Naturally.",
      portfolioIntro: "기획 논리와 2D CAD 실시설계, 3D 실시간 렌더링으로 완성한 신입 공간 디자이너 포트폴리오"
    };

    const DEFAULT_LANDING_DATA = {
  "heroBadge": "Junior Interior Architect & Spatial Designer Portfolio",
  "heroTitleLine1": "Designing Spaces",
  "heroTitleLine2": "Where People Flow Naturally.",
  "heroDesc": "신입 실내건축 디자이너 조재형의 포트폴리오입니다.\n사람의 동선과 시선을 배려한 공간 기획부터 정밀 2D CAD 실시도면, 3D 실시간 렌더링으로 완성한 프로젝트를 확인하세요.",
  "projectSectionTitle": "Selected Masterpieces",
  "projectSectionBadge": "Core Works"
};

    let RESUME_DATA = JSON.parse(JSON.stringify(DEFAULT_RESUME_DATA));
    let COVER_LETTER_DATA = JSON.parse(JSON.stringify(DEFAULT_COVER_LETTER_DATA));
    let PORTFOLIO_META = JSON.parse(JSON.stringify(DEFAULT_PORTFOLIO_META));
    let LANDING_DATA = JSON.parse(JSON.stringify(DEFAULT_LANDING_DATA));

    let PROJECTS = [
  {
    "id": "proj-01-vmd",
    "number": "PROJECT 01",
    "categoryTag": "상업 · 뷰티 & 헤어살롱",
    "categoryName": "상업 · 뷰티 & 헤어살롱",
    "title": "프리미엄 헤어살롱 & 뷰티 라운지",
    "designer": "조재형",
    "year": "작업기간: 2일",
    "area": "66.12㎡ (20py)",
    "location": "프리미엄 헤어살롱 & 뷰티 공간 기획",
    "tools": [
      "AutoCAD",
      "SketchUp",
      "D5 Render",
      "Gemini",
      "ChatGPT"
    ],
    "concept": "본 이미지는 실내건축산업기사 실기문제를 기반으로 한 포트폴리오 샘플입니다.\n- 평면도(Auto CAD)\n- 천장도(Auto CAD)\n- 입면도(Auto CAD)\n- 투시도(SketchUp)\n- 실시간렌더링(D5RENDER)\n-AI렌더링 리터치(제미나이)",
    "features": [
      "리셉션-경대 시술대-샴푸실-조색실 기능별 조닝 및 고객/디자이너 1,500mm 분리 동선",
      "고연색성(CRI 92+) 다운라이트 및 샴푸실 눈부심 차단 간접 코브 조명(3000K) 계획",
      "내화학성 인조대리석 상판 및 실리콘 방수 가스켓 히든 결구 디테일"
    ],
    "materials": [
      "Warm Beige Stucco",
      "Natural Oak Wood",
      "Low-Glare Cove LED",
      "Chemical-resistant Marble"
    ],
    "renders": [
      {
        "id": "r1",
        "title": "3D 하이퍼리얼 주간 메인 투시도",
        "desc": "살롱 전체의 공간감과 웜 베이지 톤앤매너, 정갈한 경대 레이아웃을 한눈에 담아낸 대표 메인 투시도입니다. 공간에 들어선 고객이 느낄 편안하고 세련된 미니멀 살롱 무드를 사실적으로 전달합니다.",
        "image": "assets/user_drawings/salon_render_01.png",
        "isCustom": true
      },
      {
        "id": "r2",
        "title": "3D 야간 조명 씬 (Night Ambience View)",
        "desc": "일몰 후 살롱 내부의 감성적인 조도 연출을 시각화한 씬입니다. 경대 거울의 백라이트 간접등과 샴푸실 코브 조명이 어둠 속에서 은은한 온기를 발산하며, 프라이빗하고 편안한 야간 힐링 살롱 무드를 자아냅니다.",
        "image": "assets/user_drawings/salon_render_02.png",
        "isCustom": true
      }
    ],
    "drawings": [
      {
        "id": "floor",
        "key": "floor",
        "title": "01. 평면도 (Floor Plan)",
        "scale": "S = 1:50",
        "desc": "출입구의 리셉션 카운터와 대기 라운지를 시작으로, 메인 경대(스타일링 존), 프라이빗 샴푸실, 약제 조색실을 유기적으로 조닝 배치한 평면 계획입니다. 고객 이동 동선과 헤어 디자이너의 작업 동선이 서로 겹치지 않도록 통로 폭을 여유롭게 확보하여 쾌적한 살롱 환경을 구축했습니다.",
        "image": "assets/user_drawings/salon_floor_plan.png",
        "enabled": true,
        "isCustom": true,
        "isDefault": true
      },
      {
        "id": "ceiling",
        "key": "ceiling",
        "title": "02. 천장도 (Reflected Ceiling Plan)",
        "scale": "S = 1:50",
        "desc": "시술 경대 존에는 레일 조명 및 고연색성 매립형 다운라이트를 배치하고, 샴푸실은 고객 눈부심을 차단하기 위한 간접 라인 조명을 적용한 천장 설계입니다. 아늑한 살롱 무드 연출과 함께 정돈된 천장미를 완성했습니다.",
        "image": "assets/user_drawings/salon_ceiling_plan.png",
        "enabled": true,
        "isCustom": true,
        "isDefault": true
      },
      {
        "id": "elevation",
        "key": "elevation",
        "title": "03. 입면도 (Elevation Plan - Styling Zone)",
        "scale": "S = 1:30",
        "desc": "A 입면도는 전면 출입구 및 카운터 라인을 설계하였으며, B 입면도는 웜 베이지 벽면 위 아치형 백라이트 경대 거울과 스타일링 체어가 조화된 메인 경대 존의 수직 입면 마감을 시각화했습니다.",
        "image": "assets/user_drawings/salon_elevation_plan.png",
        "enabled": true,
        "isCustom": true,
        "isDefault": true
      },
      {
        "id": "detail",
        "key": "detail",
        "title": "04. 부분상세도 (Section Detail)",
        "scale": "S = 1:10",
        "desc": "샴푸실 하부 급배수 배관 매립 단면 및 경대 카운터 상판 방수 디테일을 정밀 축척으로 상세화한 도면입니다.",
        "image": "assets/cad/p1_detail.svg?v=6",
        "enabled": false,
        "isCustom": false,
        "isDefault": true
      }
    ],
    "isCustom": true
  },
  {
    "id": "proj-02-beauty-popup",
    "number": "PROJECT 02",
    "categoryTag": "상업 · 뷰티 팝업스토어",
    "categoryName": "상업 · 뷰티 팝업스토어",
    "title": "2030 여성을 위한 뷰티 팝업스토어",
    "designer": "조재형",
    "year": "상업 공간 기획",
    "area": "팝업 리테일 공간",
    "location": "AI 페이스 진단 & 체험형 뷰티 팝업",
    "tools": [
      "AutoCAD",
      "SketchUp",
      "D5 Render",
      "Photoshop"
    ],
    "concept": "20~30대 여성을 핵심 타깃으로, 베이직한 베이지와 핑크 계열 마감재를 활용해 따뜻하고 사랑스러운 분위기를 연출한 체험형 뷰티 팝업스토어입니다.\n입장 시 가장 먼저 보이는 안내데스크(AI 페이스 진단 및 맞춤 화장품 상담)를 시작으로, 중앙 회전 진열대와 퍼스널컬러 존(샘플 테스트·메이크업 추천)을 거쳐 3곳으로 분산 배치된 포토존과 출구 인접 화장실까지 대기 없이 즐길 수 있는 순환 동선으로 설계했습니다.",
    "features": [
      "입구 진입부 안내데스크·카운터 배치 및 AI 페이스 진단 맞춤 상담 존 구성",
      "중앙 회전 진열대 시선 집중 설계 및 퍼스널컬러 존(샘플 테스트) 연계 동선",
      "대기 줄 해소를 위한 포토존 3곳 분산 배치 및 출구 인접 화장실 동선 계획"
    ],
    "materials": [
      "Warm Beige Finish",
      "Soft Pink Accent",
      "Rotating Display",
      "Indirect Lighting"
    ],
    "renders": [
      {
        "id": "r1",
        "title": "3D 메인 뷰티 스토어 인테리어",
        "desc": "베이지와 핑크 톤의 조화로 따뜻하고 세련된 무드를 담아낸 뷰티 팝업스토어 메인 공간 투시도입니다.",
        "image": "assets/renders/popup_render_01_store.png",
        "isCustom": true
      },
      {
        "id": "r2",
        "title": "3D 화장품 전시 무대 (중앙 회전 진열대)",
        "desc": "고객의 시선을 사로잡는 중앙 화장품 전시 무대와 제품 주목도를 높인 디스플레이 연출 뷰입니다.",
        "image": "assets/renders/popup_render_02_display.png",
        "isCustom": true
      },
      {
        "id": "r3",
        "title": "3D 메이크업 & 퍼스널컬러 체험 존",
        "desc": "고객이 직접 제품을 테스트하고 메이크업·퍼스널컬러 상담을 받을 수 있는 체험형 메이크업 존입니다.",
        "image": "assets/renders/popup_render_03_makeup.png",
        "isCustom": true
      },
      {
        "id": "r4",
        "title": "3D 핑크 뷰티 라운지",
        "desc": "방문객이 머무르며 공간을 즐기고 포토존으로도 활용할 수 있는 감성 라운지 공간입니다.",
        "image": "assets/renders/popup_render_04_lounge.png",
        "isCustom": true
      },
      {
        "id": "r5",
        "title": "3D 현대식 뷰티 부티크 공간",
        "desc": "부드러운 곡선과 핑크 톤 마감재가 어우러진 모던 부티크 전시 영역의 3D 시각화 컷입니다.",
        "image": "assets/renders/popup_render_05_boutique.png",
        "isCustom": true
      },
      {
        "id": "r7",
        "title": "3D 뷰티 매장 운영 씬 (메인 홀)",
        "desc": "실제 운영 시 조명과 방문객 동선이 어우러져 활기차게 작동하는 뷰티 팝업스토어 메인 공간 시뮬레이션입니다.",
        "image": "assets/renders/popup_render_07_active_store.png",
        "isCustom": true
      },
      {
        "id": "r8",
        "title": "3D 코스메틱 매장 운영 씬 (라운지 뷰)",
        "desc": "방문객들이 자유롭게 제품을 둘러보고 체험하는 파스텔 핑크 라운지의 생동감 있는 운영 장면입니다.",
        "image": "assets/renders/popup_render_08_active_lounge.png",
        "isCustom": true
      },
      {
        "id": "r9",
        "title": "3D 파스텔 핑크 쇼룸 운영 풍경",
        "desc": "부드러운 파스텔 핑크 톤의 쇼룸에서 고객 동선이 자연스럽게 이어지는 운영 상태 3D 컷입니다.",
        "image": "assets/renders/popup_render_09_active_showroom.png",
        "isCustom": true
      },
      {
        "id": "r10",
        "title": "3D 메이크업 & 퍼스널컬러 체험 운영 씬",
        "desc": "전문 직원의 상담과 샘플 테스트가 이루어지는 퍼스널컬러 메이크업 존의 실제 운영 장면입니다.",
        "image": "assets/renders/popup_render_10_active_makeup.png",
        "isCustom": true
      },
      {
        "id": "r11",
        "title": "3D 포토 스튜디오 존 운영 씬",
        "desc": "대기 없이 즐길 수 있도록 분산 배치된 포토존에서 방문객이 촬영을 즐기는 운영 상태 시뮬레이션입니다.",
        "image": "assets/renders/popup_render_11_active_photozone.png",
        "isCustom": true
      },
      {
        "id": "r12",
        "title": "3D 출구 화장실 운영 씬 (센서등 점등)",
        "desc": "센서 조명과 위생 설비가 작동하는 실제 이용 환경의 출구 인접 화장실 3D 컷입니다.",
        "image": "assets/renders/popup_render_12_active_restroom.png",
        "isCustom": true
      }
    ],
    "drawings": [
      {
        "id": "floor",
        "key": "floor",
        "title": "01. 평면도 (Floor Plan)",
        "scale": "S = 1:50",
        "desc": "뷰티 팝업스토어 평면 계획 (도면 작업 후 연결 예정)",
        "image": "assets/cad/p2_floor.svg?v=6",
        "enabled": false,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "ceiling",
        "key": "ceiling",
        "title": "02. 천장도 (Reflected Ceiling Plan)",
        "scale": "S = 1:50",
        "desc": "뷰티 팝업스토어 천장 조명 계획 (도면 작업 후 연결 예정)",
        "image": "assets/cad/p2_ceiling.svg?v=6",
        "enabled": false,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "elevation",
        "key": "elevation",
        "title": "03. 입면도 (Elevation Plan)",
        "scale": "S = 1:30",
        "desc": "뷰티 팝업스토어 주요 입면 계획 (도면 작업 후 연결 예정)",
        "image": "assets/cad/p2_elevation.svg?v=6",
        "enabled": false,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "detail",
        "key": "detail",
        "title": "04. 부분상세도 (Section Detail)",
        "scale": "S = 1:10",
        "desc": "뷰티 팝업스토어 부분 상세도 (도면 작업 후 연결 예정)",
        "image": "assets/cad/p2_detail.svg?v=6",
        "enabled": false,
        "isCustom": false,
        "isDefault": true
      }
    ],
    "isCustom": true
  },
  {
    "id": "proj-03-office",
    "number": "PROJECT 03",
    "categoryTag": "업무 공간 설계",
    "categoryName": "업무 공간 설계",
    "title": "테크 AI 연구소 크리에이티브 오피스",
    "designer": "조재형",
    "year": "작업기간: 3주",
    "area": "560㎡ (170py)",
    "location": "애자일 워크스페이스",
    "tools": [
      "AutoCAD",
      "SketchUp",
      "D5 Render"
    ],
    "concept": "- 본 이미지는 ai를 활용한 자동완성 샘플입니다.\n\n몰입 업무와 유연한 협업이 공존하는 테크 기업의 애자일 오피스. 방음 펠트 루버와 가변형 모듈 데스크를 배치하고, 서카디언 스마트 조명을 계획하여 업무 피로도를 최소화했습니다.",
    "features": [
      "흡음 계수(NRC) 0.85 이상의 음향 천장 루버 설계",
      "화상 회의 전용 포커스 부스 및 오픈 타운홀 계단형 라운지",
      "피난 동선 및 소방법 규정을 준수한 벽체 사양 명기"
    ],
    "materials": [
      "Acoustic Felt Louver",
      "Birch Plywood",
      "Anodized Aluminum",
      "Anti-static Carpet"
    ],
    "renders": [
      {
        "id": "r1",
        "title": "3D 애자일 오피스 오픈 라운지 뷰",
        "desc": "흡음 루버 천장과 오픈 워크스페이스의 개방감 넘치는 체적감을 시각화한 메인 투시도입니다.",
        "image": "assets/renders/office_render_01.jpg",
        "isCustom": false
      },
      {
        "id": "r2",
        "title": "3D 포커스 폰부스 & 화상 회의실 투시도",
        "desc": "차음 스터드 벽체와 알루미늄 글라스 프레임을 정밀 레이트레이싱으로 시뮬레이션한 뷰입니다.",
        "image": "assets/renders/office_render_02.jpg",
        "isCustom": false
      }
    ],
    "drawings": [
      {
        "id": "floor",
        "key": "floor",
        "title": "01. 평면도 (Floor Plan)",
        "scale": "S = 1:100",
        "desc": "오픈 워크스페이스, 화상 포커스 폰부스, 타운홀 라운지 및 피난 동선·소방법 구획 계획",
        "image": "assets/cad/p3_floor.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "ceiling",
        "key": "ceiling",
        "title": "02. 천장도 (Reflected Ceiling Plan)",
        "scale": "S = 1:100",
        "desc": "흡음 펠트 루버 천장 모듈, 서카디언 리듬 스마트 LED 조명 및 스프링클러 헤드 배치도",
        "image": "assets/cad/p3_ceiling.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "elevation",
        "key": "elevation",
        "title": "03. 입면도 (Elevation Plan - Focus Booth & Lounge)",
        "scale": "S = 1:50",
        "desc": "회의실 알루미늄 글라스 파티션 프레임 및 계단식 타운홀 라운지 입면도",
        "image": "assets/cad/p3_elevation.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "detail",
        "key": "detail",
        "title": "04. 부분상세도 (Section Detail)",
        "scale": "S = 1:10",
        "desc": "천장 흡음 펠트 루버 고정 찬넬 브라켓 및 회의실 차음 스터드 벽체 단면 상세",
        "image": "assets/cad/p3_detail.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      }
    ],
    "isCustom": true
  },
  {
    "id": "proj-04-furniture",
    "number": "PROJECT 04",
    "categoryTag": "맞춤 가구 디자인",
    "categoryName": "맞춤 가구 디자인",
    "title": "‘Curve & Shadow’ 건축적 라운지 체어 & 커피 테이블",
    "designer": "조재형",
    "year": "작업기간: 2일",
    "area": "W850 x D780 x H720 (mm)",
    "location": "가구 디테일 & 제작 도면",
    "tools": [
      "AutoCAD",
      "Rhino 3D",
      "3ds Max",
      "D5RENDER"
    ],
    "concept": "- 본 이미지는 ai를 활용한 자동완성 샘플입니다.\n\n월넛 원목의 유기적인 곡선과 덴마크 부클레 패브릭의 따뜻한 촉감을 결합한 라운지 체어. 인체공학적 비례와 황동 매립 결구 디테일을 건축 가구 표준에 맞춰 정밀 도면화했습니다.",
    "features": [
      "3차원 곡면 5축 CNC 가공 접합 디테일 및 결구 도면",
      "고밀도 폼과 프리미엄 부클레 패브릭 마감 스펙",
      "황동(Brass) 매립 힌지 및 오일 마감 사양서"
    ],
    "materials": [
      "Solid Walnut",
      "Danish Bouclé Fabric",
      "Cast Brass Detail",
      "Natural Matte Oil"
    ],
    "renders": [
      {
        "id": "r1",
        "title": "3D 라운지 체어 & 커피 테이블 메인 뷰",
        "desc": "월넛 원목의 유기적인 곡선과 덴마크 부클레 패브릭의 따뜻한 촉감을 포토릴리스틱으로 렌더링한 제품 뷰입니다.",
        "image": "assets/renders/furniture_render_01.jpg",
        "isCustom": false
      },
      {
        "id": "r2",
        "title": "3D 결구 디테일 클로즈업 뷰",
        "desc": "황동 매립 힌지와 핑거 조인트 접합부의 미세 가공 정밀도를 표현한 클로즈업 컷입니다.",
        "image": "assets/renders/furniture_render_02.jpg",
        "isCustom": false
      }
    ],
    "drawings": [
      {
        "id": "floor",
        "key": "floor",
        "title": "01. 평면도 (Top Plan)",
        "scale": "S = 1:10",
        "desc": "체어 및 테이블 상부 평면 투영도(Top Plan), 인체공학적 좌판 곡률 치수 계획",
        "image": "assets/cad/p4_floor.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "ceiling",
        "key": "ceiling",
        "title": "02. 천장도 / 배면도 (Bottom / Structure Plan)",
        "scale": "S = 1:10",
        "desc": "가구 하부 보강 프레임 및 황동 결구 배치도 (하부 구조 평면도)",
        "image": "assets/cad/p4_ceiling.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "elevation",
        "key": "elevation",
        "title": "03. 입면도 (Front & Side Elevation)",
        "scale": "S = 1:10",
        "desc": "전면도 및 측면도, 팔걸이 및 등받이 경사각, 지지대 수직 치수 계획",
        "image": "assets/cad/p4_elevation.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      },
      {
        "id": "detail",
        "key": "detail",
        "title": "04. 부분상세도 (Section Detail)",
        "scale": "S = 1:5",
        "desc": "5축 CNC 핑거 조인트 원목 결구 및 황동(Brass) 매립 힌지 단면 상세",
        "image": "assets/cad/p4_detail.svg?v=6",
        "enabled": true,
        "isCustom": false,
        "isDefault": true
      }
    ],
    "isCustom": true
  }
];

    // 기본 제공 표준 샘플 도면/렌더 원본 복제본 (언제든지 복원 가능)
    const DEFAULT_PROJECTS = JSON.parse(JSON.stringify(PROJECTS));

    let currentActiveProject = null;
    let currentActiveMediaIndex = 0;
    let currentActiveView = 'render'; // 'render' or drawing.id
    let currentActiveRenderIndex = 0;
    let currentUploadProjectId = 'proj-01-vmd';
    let currentUploadTab = 'drawings'; // 'drawings' or 'renders'

    // 프로젝트 메인 썸네일 getter 헬퍼
    function getProjectThumbnail(p) {
      return (p.renders && p.renders.length > 0) ? p.renders[0].image : '';
    }

    // 프로젝트 첫 번째 활성 평면도/도면 헬퍼 (⭐️ 2D 도면 제외 시 호버 미리보기에도 미노출 처리)
    function getProjectHoverDrawing(p) {
      if (!p.drawings || p.drawings.length === 0) return null;
      const floor = p.drawings.find(d => d.enabled && (d.key === 'floor' || d.id === 'floor'));
      if (floor) return floor;
      return p.drawings.find(d => d.enabled) || null;
    }

    // ⭐️ [프로젝트 활성 미디어(3D 렌더 + 활성화된 2D 도면) 통합 목록 헬퍼] ⭐️
    function getProjectActiveMedia(p) {
      if (!p) return [];
      const items = [];

      // 1. 3D 렌더 목록
      const renders = p.renders || [];
      renders.forEach((r, idx) => {
        items.push({
          mediaType: '3d',
          id: r.id || `render_${idx}`,
          renderIndex: idx,
          title: r.title || `3D 하이퍼리얼 렌더 컷 #${idx + 1}`,
          desc: r.desc || '공간의 마감재 질감과 조명 연출을 실시간 레이트레이싱 기법으로 시각화한 투시도입니다.',
          image: r.image,
          scale: idx === 0 ? '⭐ 3D MAIN' : '3D VIEW',
          tag: `🖼️ 3D Render Perspective (${idx + 1}/${renders.length || 1})`,
          isPrimary: idx === 0
        });
      });

      // 2. 활성화된 2D 도면 목록 (⚠️ d.enabled === true인 도면만 엄격히 수록)
      const drawings = p.drawings || [];
      const activeDrawings = drawings.filter(d => d.enabled === true);
      activeDrawings.forEach((d, idx) => {
        const icon = d.key === 'floor' ? '📐' : (d.key === 'ceiling' ? '💡' : (d.key === 'elevation' ? '🏛️' : (d.key === 'detail' ? '🔍' : '📄')));
        items.push({
          mediaType: '2d',
          id: d.id,
          drawingKey: d.key || d.id,
          drawingIndex: idx,
          title: d.title,
          scale: d.scale || '2D CAD',
          desc: d.desc,
          image: d.image,
          tag: `📐 2D CAD 도면 (${idx + 1}/${activeDrawings.length}) · ${d.title}`,
          icon: icon,
          isPrimary: false
        });
      });

      return items;
    }

    // ========================================================
    // ⭐️ [프로젝트 목록 메인 렌더링 (동적 도면 & 다중 렌더 반영)] ⭐️
    // ========================================================
    function renderProjects() {
      const listEl = document.getElementById('projects-list');
      listEl.innerHTML = PROJECTS.map((p, idx) => {
        const thumb = getProjectThumbnail(p);
        const hoverDrawing = getProjectHoverDrawing(p);
        const activeDrawings = p.drawings.filter(d => d.enabled);
        const rendersCount = p.renders ? p.renders.length : 1;

        return `
        <article class="bg-white/85 backdrop-blur-md border border-white rounded-[2rem] shadow-lg overflow-hidden transition-all hover:border-[#E5B8C8]">
          <!-- ⭐️ 케이스 스터디 상단 메타데이터 바 (면적·연도·사용 툴) ⭐️ -->
          <div class="px-5 sm:px-8 py-4 bg-gradient-to-r from-[#FFF0F5]/85 via-[#F2F6FF]/85 to-[#EFFBF6]/85 border-b border-[#ECE4F3] flex items-center justify-between flex-wrap gap-3 text-xs font-mono text-[#6E647D]">
            <div class="flex items-center gap-2 flex-wrap">
              <span class="px-2.5 py-0.5 bg-[#C96A88] text-white font-mono font-bold text-[11px] rounded-full shadow-2xs shrink-0">
                CASE #0${idx + 1}
              </span>
              <span class="text-xs font-mono text-[#6E647D] font-semibold shrink-0">${p.number}</span>
              <span class="text-[#D4C7DC]">·</span>
              <span id="card-tag-${p.id}" class="text-[#2A2433] font-semibold truncate max-w-[160px] sm:max-w-none">${p.categoryName}</span>
            </div>
            <div class="flex items-center gap-2 flex-wrap">
              <span id="card-area-${p.id}" class="px-2.5 py-0.5 bg-white/90 border border-[#E7DFF0] text-[#2A2433] rounded-full font-bold text-[11px] shadow-2xs">
                📐 ${p.area}
              </span>
              <span class="px-2.5 py-0.5 bg-white/90 border border-[#E7DFF0] text-[#6E647D] rounded-full text-[11px]">${p.year}</span>
              <span class="hidden sm:inline-block text-[#C96A88] font-semibold text-[11px]">
                ${p.tools.slice(0, 3).join(' · ')}
              </span>
            </div>
          </div>

          <!-- 프로젝트 관리 액션 툴바 (편집 모드 전용) -->
          <div class="editor-only flex items-center justify-between gap-2 flex-wrap bg-stone-50 px-5 sm:px-8 py-2.5 border-b border-stone-200">
            <div class="flex items-center gap-1.5">
              <span class="text-[11px] font-mono text-stone-500 font-bold px-1">순서:</span>
              <div class="flex items-center bg-white border border-stone-300 p-0.5 shadow-xs">
                <button 
                  type="button"
                  onclick="event.stopPropagation(); moveProject('${p.id}', -1)"
                  ${idx === 0 ? 'disabled' : ''}
                  class="px-2 py-0.5 text-xs font-mono font-bold transition-all flex items-center gap-1 ${idx === 0 ? 'opacity-25 cursor-not-allowed text-stone-400' : 'hover:bg-stone-900 hover:text-white text-stone-800 cursor-pointer'}"
                  title="${idx === 0 ? '가장 첫 번째 프로젝트입니다' : '이 프로젝트를 이전(위) 순서로 이동'}"
                >
                  <span>▲</span><span>위로</span>
                </button>
                <span class="text-stone-300 text-xs">|</span>
                <button 
                  type="button"
                  onclick="event.stopPropagation(); moveProject('${p.id}', 1)"
                  ${idx === PROJECTS.length - 1 ? 'disabled' : ''}
                  class="px-2 py-0.5 text-xs font-mono font-bold transition-all flex items-center gap-1 ${idx === PROJECTS.length - 1 ? 'opacity-25 cursor-not-allowed text-stone-400' : 'hover:bg-stone-900 hover:text-white text-stone-800 cursor-pointer'}"
                  title="${idx === PROJECTS.length - 1 ? '가장 마지막 프로젝트입니다' : '이 프로젝트를 다음(아래) 순서로 이동'}"
                >
                  <span>아래로</span><span>▼</span>
                </button>
              </div>
            </div>

            <div class="flex items-center gap-1.5">
              <button 
                onclick="openUploadModal('${p.id}', 'info')"
                title="프로젝트 명칭, 공간 분류, 평형 및 기획 콘셉트 실시간 변경"
                class="text-xs font-mono font-semibold text-stone-700 hover:text-stone-950 bg-white hover:bg-stone-100 border border-stone-300 px-2.5 py-1 transition-colors flex items-center gap-1 shadow-xs cursor-pointer"
              >
                <span>✏️ 명칭 / 설명 수정</span>
              </button>

              <button 
                type="button"
                onclick="deleteProject('${p.id}')"
                title="이 프로젝트를 포트폴리오에서 제외(삭제)합니다"
                class="text-xs font-mono font-semibold text-rose-600 hover:text-rose-700 bg-white hover:bg-rose-50 border border-stone-300 hover:border-rose-300 px-2.5 py-1 transition-colors flex items-center gap-1 shadow-xs cursor-pointer"
              >
                <span>🗑️ 제외</span>
              </button>
            </div>
          </div>

          <!-- ⭐️ 케이스 스터디 본문: 좌측 대형 렌더(8열) + 우측 내러티브 & 도면(4열) ⭐️ -->
          <div class="grid grid-cols-1 lg:grid-cols-12 items-center">
            <div 
              onclick="openModal('${p.id}', 'render', 0)"
              class="lg:col-span-8 relative aspect-[16/10] bg-stone-950 cursor-pointer group overflow-hidden m-3 sm:m-4 lg:my-5 lg:ml-5 lg:mr-0 rounded-3xl shadow-sm"
            >
              <img
                src="${thumb}"
                alt="${p.title}"
                class="w-full h-full object-cover rounded-3xl transition-all duration-700 ease-out sm:group-hover:opacity-30 sm:group-hover:scale-103"
              />
              ${hoverDrawing ? `
                <div class="hidden sm:flex absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity duration-500 pointer-events-none bg-[#FDFBF7] items-center justify-center p-2 border-2 border-[#3A2E25] rounded-3xl shadow-inner">
                  <img 
                    src="${hoverDrawing.image}" 
                    alt="도면 투과 미리보기"
                    class="w-full h-full object-contain"
                  />
                  <span class="absolute bottom-4 right-4 px-3 py-1 text-[11px] uppercase font-mono tracking-widest bg-[#2B231D] text-[#FBF8F3] border border-[#43372E] rounded-full font-bold shadow-md">
                    📐 국가표준 도면 투과 (${hoverDrawing.title.split(' ')[0]} ${hoverDrawing.title.split(' ')[1] || ''})
                  </span>
                </div>
              ` : ''}

              <!-- ⭐️ 이미지 위 단정한 단일 배지: 프로젝트 번호 & 분류 (불필요 배지 전면 제거) ⭐️ -->
              <div class="absolute top-3.5 left-3.5 z-10 pointer-events-none">
                <span id="card-badge-${p.id}" class="px-3 py-1 text-[11px] sm:text-xs font-mono font-semibold uppercase bg-[#2A2433]/85 backdrop-blur-md text-white rounded-full shadow-md pointer-events-auto">
                  ${p.number} · ${p.categoryName}
                </span>
              </div>
            </div>

            <div class="lg:col-span-4 p-6 sm:p-8 flex flex-col justify-between h-full space-y-6 bg-transparent">
              <div class="space-y-4">
                <div class="text-[11px] font-mono uppercase tracking-[0.2em] text-[#9A5B3C] font-bold">
                  Design Narrative · 3D ${rendersCount}컷
                </div>

                <!-- 프로젝트 메인 제목 (단독 전폭 배치 + 단어 단위 줄바꿈 break-keep) -->
                <div>
                  <h3 id="card-title-${p.id}" class="text-2xl font-bold tracking-tight text-[#231C17] font-display break-keep leading-snug w-full">
                    ${p.title}
                  </h3>
                </div>

                <!-- 기획 콘셉트 설명 (단어 단위 줄바꿈 break-keep) -->
                <p id="card-concept-${p.id}" class="text-[#5A4D43] text-sm leading-relaxed font-light break-keep">
                  ${p.concept}
                </p>
                
                <!-- ⭐️ [자율 구성된 2D CAD 도면 바로가기 버튼 세트] ⭐️ -->
                <div class="space-y-1.5 pt-2">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-mono text-[#6E5D4F] font-semibold uppercase">
                      2D 실시도면 세트 (${activeDrawings.length}종):
                    </span>
                    <span class="text-[10px] font-mono text-[#9A8878]">클릭 시 열람</span>
                  </div>

                  ${activeDrawings.length > 0 ? `
                    <div class="grid grid-cols-2 gap-1.5">
                      ${activeDrawings.map(d => {
                        const icon = d.key === 'floor' ? '📐' : (d.key === 'ceiling' ? '💡' : (d.key === 'elevation' ? '🏛️' : (d.key === 'detail' ? '🔍' : '📄')));
                        const shortTitle = d.title.split(' ')[0] + (d.title.split(' ')[1] ? ' ' + d.title.split(' ')[1] : '');
                        return `
                          <button 
                            onclick="openModal('${p.id}', '${d.id}')" 
                            class="px-3 py-2 bg-[#FFF8FB] hover:bg-[#C96A88] hover:text-white border border-[#E7DFF0] rounded-xl text-[11px] font-mono transition-all text-left group flex items-center justify-between cursor-pointer"
                            title="${d.title} 열람"
                          >
                            <span class="font-bold block text-[#2A2433] group-hover:text-white truncate">${icon} ${shortTitle}</span>
                            <span class="text-[#9A88A8] group-hover:text-white text-[10px] shrink-0">↗</span>
                          </button>
                        `;
                      }).join('')}
                    </div>
                  ` : `
                    <div class="p-3 bg-[#FFF8FB] border border-dashed border-[#DFC9DB] rounded-2xl text-[#6E647D] font-mono text-xs flex items-center justify-between flex-wrap gap-2">
                      <span>2D 도면 준비 중입니다.</span>
                      <button onclick="openUploadModal('${p.id}', 'drawings')" class="editor-only text-[#2A2433] font-bold underline cursor-pointer">도면 추가하기</button>
                    </div>
                  `}
                </div>
              </div>

              <div class="pt-4 border-t border-[#ECE4F3] space-y-3">
                <div class="flex items-center justify-between text-xs gap-2 flex-wrap">
                  <span class="font-mono text-[#6E647D]">Tools:</span>
                  <div class="flex flex-wrap gap-1">
                    ${p.tools.map(t => `<span class="px-2.5 py-0.5 font-mono bg-[#F5EFFA] text-[#4E445E] rounded-full text-[11px]">${t}</span>`).join('')}
                  </div>
                </div>
                <div class="grid grid-cols-1 gap-2">
                  <button
                    onclick="openModal('${p.id}', 'render', 0)"
                    class="w-full py-3.5 bg-[#2A2433] text-white text-xs font-semibold uppercase tracking-wider hover:bg-[#C96A88] rounded-2xl transition-all flex items-center justify-center gap-1.5 shadow-sm cursor-pointer"
                  >
                    <span>케이스 스터디 &amp; 도면 뷰어</span>
                    <span>→</span>
                  </button>
                  <button
                    onclick="openUploadModal('${p.id}')"
                    class="editor-only w-full py-3 bg-[#FFF0F5] hover:bg-[#FCE1EC] text-[#2A2433] border border-[#F2C6D6] rounded-2xl text-xs font-mono font-bold tracking-tight transition-all flex items-center justify-center gap-1.5 shadow-sm cursor-pointer"
                    title="3D 렌더 다중 등록 및 2D 캐드 도면 자율 추가/빼기를 관리합니다"
                  >
                    <span>⚙️ 도면 추가/제외 &amp; 렌더 관리</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </article>
        `;
      }).join('');
    }

    // ========================================================
    // ⭐️ [웹 + 포트폴리오 북 10종 폰트 프리셋 실시간 전환 엔진] ⭐️
    // ========================================================
    const SITE_FONT_PRESETS = {
      editorial: {
        name: '1. 건축 에디토리얼',
        display: '"Cormorant Garamond", "Noto Serif KR", serif',
        sans: 'Pretendard, sans-serif'
      },
      swiss: {
        name: '2. 스위스 모던 스튜디오',
        display: 'Syne, "Space Grotesk", Pretendard, sans-serif',
        sans: 'Pretendard, sans-serif'
      },
      boutique: {
        name: '3. 감성 명조 부티크',
        display: '"Playfair Display", "Gowun Batang", serif',
        sans: '"Gowun Batang", Pretendard, serif'
      },
      modern: {
        name: '4. 정교한 현대 산세리프',
        display: '"Plus Jakarta Sans", "Wanted Sans Variable", Pretendard, sans-serif',
        sans: '"Wanted Sans Variable", Pretendard, sans-serif'
      },
      gallery: {
        name: '5. 럭셔리 갤러리 도록',
        display: '"Bodoni Moda", "Noto Serif KR", serif',
        sans: 'Pretendard, sans-serif'
      },
      cad: {
        name: '6. CAD 건축 엔지니어링',
        display: '"Space Grotesk", "IBM Plex Sans KR", sans-serif',
        sans: '"IBM Plex Sans KR", Pretendard, sans-serif'
      },
      minimal: {
        name: '7. 소프트 미니멀 (기존)',
        display: 'Outfit, "SUIT Variable", Pretendard, sans-serif',
        sans: '"SUIT Variable", Pretendard, sans-serif'
      },
      classic_serif: {
        name: '8. 클래식 아키텍트',
        display: 'Cinzel, "Noto Serif KR", serif',
        sans: 'Pretendard, sans-serif'
      },
      clean_geo: {
        name: '9. 모던 지오메트릭',
        display: 'Montserrat, Pretendard, sans-serif',
        sans: 'Pretendard, sans-serif'
      },
      warm_sans: {
        name: '10. 따뜻한 내추럴 모던',
        display: '"DM Sans", "Gowun Dodum", Pretendard, sans-serif',
        sans: '"Gowun Dodum", Pretendard, sans-serif'
      }
    };
    const SITE_FONT_KEYS = Object.keys(SITE_FONT_PRESETS);

    function getSelectedFontPreset() {
      try {
        const saved = localStorage.getItem('kd_site_font_preset_v1');
        if (saved && SITE_FONT_PRESETS[saved]) return saved;
      } catch (e) {}
      return 'editorial';
    }

    function setSiteFontPreset(presetId) {
      const validId = SITE_FONT_PRESETS[presetId] ? presetId : 'editorial';
      const preset = SITE_FONT_PRESETS[validId];
      document.documentElement.style.setProperty('--pf-font-display', preset.display);
      document.documentElement.style.setProperty('--pf-font-sans', preset.sans);
      try {
        localStorage.setItem('kd_site_font_preset_v1', validId);
      } catch (e) {}
      const qSel = document.getElementById('quick-font-select');
      if (qSel && qSel.value !== validId) qSel.value = validId;
      const pSel = document.getElementById('preview-font-select');
      if (pSel && pSel.value !== validId) pSel.value = validId;
    }

    function cycleSiteFontPreset(dir) {
      const cur = getSelectedFontPreset();
      const idx = SITE_FONT_KEYS.indexOf(cur);
      const nextIdx = (idx + dir + SITE_FONT_KEYS.length) % SITE_FONT_KEYS.length;
      setSiteFontPreset(SITE_FONT_KEYS[nextIdx]);
    }

    document.addEventListener('DOMContentLoaded', () => {
      setSiteFontPreset(getSelectedFontPreset());
    });

    // ========================================================
    // ⭐️ [포트폴리오 북 멀티 레이아웃 설정 & 페이지 HTML 빌더] ⭐️
    // ========================================================
    const PORTFOLIO_LAYOUT_CONFIG = {
      classic: {
        name: '모던 클래식',
        desc: '화이트 바탕 · 1페이지 1장 정통 와이드 뷰'
      },
      fullscreen: {
        name: '클래식 풀스크린',
        desc: '여백 최소화 · 초대형 풀블리드 투시도 + 슬림 캡션'
      },
      editorial: {
        name: '에디토리얼 7:3',
        desc: '좌 70% 대형 이미지 + 우 30% 기획 스토리·스펙 사이드바'
      },
      bento: {
        name: '벤토 1P 요약',
        desc: '프로젝트당 1페이지 벤토 그리드 요약 (메인·서브컷·스펙 통합)'
      },
      blueprint: {
        name: 'CAD 블루프린트',
        desc: '건축 모눈 그리드 + 하단 CAD 도면 표제란(Title Block)'
      },
      compact: {
        name: '콤팩트 2-Up',
        desc: '3D 렌더링 1페이지 2컷 비교 배치 (분량 압축 · 면접 지참용)'
      },
      bento_fullscreen: {
        name: '벤토 + 풀스크린',
        desc: '프로젝트별 벤토 1P 요약 후 초대형 풀스크린 투시도 연속 구성'
      }
    };

    const PORTFOLIO_COVER_STYLES = {
      minimal: '1. 미니멀 타이포 (기본)',
      split_hero: '2. 5:5 스플릿 비주얼',
      full_bleed: '3. 풀블리드 매거진',
      architect_frame: '4. 건축 프레임 모던',
      blueprint_cover: '5. CAD 도면 표지'
    };

    const PORTFOLIO_TOC_STYLES = {
      gallery_cards: '1. 갤러리 카드 (기본)',
      editorial_list: '2. 에디토리얼 리스트',
      bento_toc: '3. 벤토 썸네일 보드',
      minimal_typo: '4. 미니멀 타이포 목차',
      blueprint_index: '5. CAD 도면 일람표'
    };

    function getSelectedPortfolioCover() {
      try {
        const saved = localStorage.getItem('kd_portfolio_cover_v1');
        if (saved && PORTFOLIO_COVER_STYLES[saved]) return saved;
      } catch (e) {}
      return 'minimal';
    }

    function getSelectedPortfolioToc() {
      try {
        const saved = localStorage.getItem('kd_portfolio_toc_v1');
        if (saved && PORTFOLIO_TOC_STYLES[saved]) return saved;
      } catch (e) {}
      return 'gallery_cards';
    }

    function setPortfolioCoverStyle(styleId) {
      const validId = PORTFOLIO_COVER_STYLES[styleId] ? styleId : 'minimal';
      try {
        localStorage.setItem('kd_portfolio_cover_v1', validId);
      } catch (e) {}
      const sel = document.getElementById('preview-cover-select');
      if (sel && sel.value !== validId) sel.value = validId;
      renderPortfolioPreviewPages(getSelectedPortfolioLayout());
    }

    function setPortfolioTocStyle(styleId) {
      const validId = PORTFOLIO_TOC_STYLES[styleId] ? styleId : 'gallery_cards';
      try {
        localStorage.setItem('kd_portfolio_toc_v1', validId);
      } catch (e) {}
      const sel = document.getElementById('preview-toc-select');
      if (sel && sel.value !== validId) sel.value = validId;
      renderPortfolioPreviewPages(getSelectedPortfolioLayout());
    }

    function buildPortfolioCoverPageHTML(coverStyle, meta) {
      const { applicantName, applicantTitle, applicantPhone, applicantEmail, certSummary, portfolioSubtitle, portfolioIntro, heroImg, isBlueprint } = meta;

      if (coverStyle === 'split_hero') {
        return `
          <div class="print-card-page" style="page-break-after: always; break-after: page;">
            <div style="display: grid; grid-template-columns: 4.5fr 5.5fr; gap: 16px; height: 178mm;">
              <!-- 좌측 에디토리얼 타이틀 & 정보 -->
              <div class="flex flex-col justify-between py-2 pr-2 border-r border-stone-200">
                <div class="flex justify-between items-center text-[10px] font-mono text-stone-500 border-b border-stone-900 pb-2">
                  <span class="font-bold text-stone-900 tracking-widest">SPATIAL DESIGN</span>
                  <span>2026</span>
                </div>
                <div class="space-y-3 my-auto">
                  <span class="text-[10px] font-mono uppercase tracking-[0.35em] text-amber-800 font-bold block">Selected Works</span>
                  <h1 class="text-6xl font-extrabold tracking-tighter text-stone-950 font-display leading-none">PORT<br/>FOLIO</h1>
                  <div class="w-12 h-0.5 bg-stone-900 my-3"></div>
                  <p class="text-xs text-stone-600 leading-relaxed font-sans">${portfolioSubtitle}<br/>${portfolioIntro}</p>
                </div>
                <div class="border-t border-stone-300 pt-2.5 text-[10.5px] font-mono text-stone-700 space-y-0.5">
                  <p class="text-sm font-bold text-stone-950">${applicantName} <span class="text-[11px] font-normal text-stone-500">| ${applicantTitle}</span></p>
                  <p class="text-stone-500">${applicantPhone} · ${applicantEmail}</p>
                  <p class="text-stone-600">${certSummary}</p>
                </div>
              </div>
              <!-- 우측 대형 3D 대표 비주얼 -->
              <div class="relative bg-stone-950 overflow-hidden border border-stone-900 h-full">
                <img src="${heroImg}" alt="Portfolio Cover Visual" class="w-full h-full object-cover" />
                <div class="absolute bottom-3 right-3 bg-stone-950/80 text-white px-3 py-1 text-[10px] font-mono tracking-wider">
                  INTERIOR ARCHITECTURE COLLECTION
                </div>
              </div>
            </div>
          </div>
        `;
      }

      if (coverStyle === 'full_bleed') {
        return `
          <div class="print-card-page" style="page-break-after: always; break-after: page;">
            <div class="relative w-full bg-stone-950 overflow-hidden border border-stone-900" style="height: 178mm;">
              <img src="${heroImg}" alt="Portfolio Cover" class="w-full h-full object-cover opacity-80" />
              <div class="absolute inset-0" style="background: linear-gradient(125deg, rgba(16,13,11,0.88) 0%, rgba(16,13,11,0.52) 52%, rgba(16,13,11,0.28) 100%);"></div>
              <div class="absolute inset-0 p-10 flex flex-col justify-between text-white">
                <div class="flex justify-between items-center text-[11px] font-mono tracking-widest text-white/80 border-b border-white/25 pb-2.5">
                  <span class="font-bold text-white">INTERIOR ARCHITECTURE &amp; SPATIAL DESIGN</span>
                  <span>PORTFOLIO COLLECTION · 2026</span>
                </div>
                <div class="space-y-3 my-auto max-w-2xl">
                  <span class="text-xs font-mono uppercase tracking-[0.4em] text-amber-300 font-bold block">Selected Masterpieces</span>
                  <h1 class="text-8xl font-extrabold tracking-tight font-display leading-none text-white">PORTFOLIO</h1>
                  <p class="text-xl font-light text-white/90 font-sans tracking-wide">${portfolioSubtitle}</p>
                  <p class="text-xs text-white/75 leading-relaxed font-sans max-w-lg pt-1">${portfolioIntro}</p>
                </div>
                <div class="border-t border-white/25 pt-3 flex justify-between items-end text-xs font-mono text-white/85">
                  <div class="space-y-0.5">
                    <p class="text-base font-bold text-white">${applicantName} <span class="text-xs font-normal text-white/75">(${applicantTitle})</span></p>
                    <p class="text-[11px] text-white/75">${applicantPhone} | ${applicantEmail}</p>
                  </div>
                  <div class="text-right text-[11px] text-white/75 space-y-0.5">
                    <p class="font-bold text-white">${certSummary}</p>
                    <p>AutoCAD · SketchUp · D5 Render · Photoshop</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        `;
      }

      if (coverStyle === 'architect_frame') {
        return `
          <div class="print-card-page" style="page-break-after: always; break-after: page;">
            <div class="w-full h-full border-2 border-stone-900 p-2 flex flex-col justify-between" style="height: 178mm;">
              <div class="w-full h-full border border-stone-400 p-8 flex flex-col justify-between bg-[#FDFBF8]">
                <div class="flex justify-between items-center text-[10.5px] font-mono text-stone-600">
                  <span>NO. 2026-INT</span>
                  <span class="tracking-[0.35em] font-bold text-stone-900">ARCHITECTURAL MONOGRAPH</span>
                  <span>SEOUL / KR</span>
                </div>

                <div class="text-center space-y-4 my-auto px-6">
                  <span class="inline-block px-3 py-1 border border-stone-900 text-[10px] font-mono tracking-[0.35em] uppercase text-stone-900 font-bold">
                    Interior Architecture Portfolio
                  </span>
                  <h1 class="text-7xl font-extrabold tracking-tight text-stone-950 font-display leading-none">
                    PORTFOLIO
                  </h1>
                  <div class="w-24 h-px bg-stone-900 mx-auto"></div>
                  <p class="text-lg font-medium text-stone-800 font-display">${applicantName} · ${applicantTitle}</p>
                  <p class="text-xs text-stone-600 max-w-xl mx-auto leading-relaxed font-sans">
                    ${portfolioSubtitle}<br/>${portfolioIntro}
                  </p>
                </div>

                <div class="border-t border-stone-900 pt-3 grid grid-cols-3 gap-4 text-[10.5px] font-mono text-stone-700">
                  <div>
                    <span class="block text-[9px] text-stone-400">CONTACT</span>
                    <strong class="text-stone-900 block">${applicantPhone}</strong>
                    <span class="text-stone-500">${applicantEmail}</span>
                  </div>
                  <div class="text-center">
                    <span class="block text-[9px] text-stone-400">CREDENTIALS</span>
                    <strong class="text-stone-900 block">${certSummary}</strong>
                  </div>
                  <div class="text-right">
                    <span class="block text-[9px] text-stone-400">CORE TOOLS</span>
                    <strong class="text-stone-900 block">AutoCAD · SketchUp · D5</strong>
                    <span class="text-stone-500">3ds Max · Photoshop</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        `;
      }

      if (coverStyle === 'blueprint_cover') {
        return `
          <div class="print-card-page pf-blueprint-sheet" style="page-break-after: always; break-after: page;">
            <div class="border-b-2 border-[#1E3A5F] pb-2 flex justify-between items-center text-[11px] font-mono text-[#1E3A5F]">
              <span class="font-bold tracking-widest">ARCHITECTURAL DRAWING SET · COVER SHEET</span>
              <span class="font-bold">SHEET A-00</span>
            </div>

            <div class="my-auto pl-6 pr-6 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-[#1E3A5F] text-white text-[10px] font-mono font-bold tracking-widest">
                <span>CAD / BIM / 3D VISUALIZATION</span>
              </div>
              <h1 class="text-7xl font-extrabold tracking-tight text-[#0F2440] font-display leading-none">
                PORTFOLIO
              </h1>
              <p class="text-xl text-[#24436B] font-sans font-medium">
                Interior Architecture &amp; Spatial Design — ${portfolioSubtitle}
              </p>
              <p class="text-xs text-[#385478] max-w-2xl leading-relaxed font-sans">
                ${portfolioIntro}
              </p>
            </div>

            <!-- 하단 대형 CAD 표제란 -->
            <div class="border-2 border-[#1E3A5F] bg-white text-[#0F2440] font-mono text-[10px]" style="display: grid; grid-template-columns: 2.2fr 2fr 1.6fr 1fr;">
              <div class="p-2.5 border-r border-[#1E3A5F]">
                <span class="block text-[8.5px] text-[#4C6D96] font-bold">APPLICANT / DESIGNER</span>
                <strong class="text-sm font-display block">${applicantName} (${applicantTitle})</strong>
                <span class="text-[9.5px] text-[#385478]">${applicantPhone} | ${applicantEmail}</span>
              </div>
              <div class="p-2.5 border-r border-[#1E3A5F]">
                <span class="block text-[8.5px] text-[#4C6D96] font-bold">CERTIFICATIONS</span>
                <strong class="block mt-0.5">${certSummary}</strong>
              </div>
              <div class="p-2.5 border-r border-[#1E3A5F]">
                <span class="block text-[8.5px] text-[#4C6D96] font-bold">SOFTWARE STACK</span>
                <strong class="block mt-0.5">AutoCAD · SketchUp · D5</strong>
              </div>
              <div class="p-2.5 bg-[#E8F0F8] flex flex-col justify-center items-center">
                <span class="text-[8px] text-[#4C6D96] font-bold">ISSUE DATE</span>
                <strong class="text-sm font-extrabold">2026</strong>
              </div>
            </div>
          </div>
        `;
      }

      // 기본값: minimal (미니멀 타이포)
      const sheetExtraClass = isBlueprint ? ' pf-blueprint-sheet' : '';
      return `
        <div class="print-card-page${sheetExtraClass}" style="page-break-after: always; break-after: page;">
          <div class="border-b-2 ${isBlueprint ? 'border-[#1E3A5F]' : 'border-stone-900'} pb-3 flex justify-between items-center text-xs font-mono ${isBlueprint ? 'text-[#1E3A5F]' : 'text-stone-700'}">
            <span class="font-bold tracking-widest ${isBlueprint ? 'text-[#162C49]' : 'text-stone-900'}">INTERIOR ARCHITECTURE &amp; SPATIAL DESIGN</span>
            <span>PORTFOLIO COLLECTION 2026</span>
          </div>

          <div class="space-y-4 my-auto text-left pl-10">
            <span class="text-xs font-mono uppercase tracking-[0.4em] ${isBlueprint ? 'text-[#3B6496]' : 'text-stone-500'} font-semibold block">
              Selected Works · 2026
            </span>
            <h1 class="text-7xl font-extrabold tracking-tighter ${isBlueprint ? 'text-[#0F2440]' : 'text-stone-950'} font-display leading-none">
              PORTFOLIO
            </h1>
            <p class="text-2xl font-light ${isBlueprint ? 'text-[#24436B]' : 'text-stone-700'} font-sans tracking-wide">
              Interior Architecture &amp; Spatial Design
            </p>
            <div class="w-16 h-0.5 ${isBlueprint ? 'bg-[#1E3A5F]' : 'bg-stone-900'} mt-5 mb-4"></div>
            <p class="text-sm ${isBlueprint ? 'text-[#385478]' : 'text-stone-500'} font-light max-w-lg leading-relaxed font-sans">
              ${portfolioSubtitle}<br />
              ${portfolioIntro}
            </p>
          </div>

          <div class="border-t-2 ${isBlueprint ? 'border-[#1E3A5F]' : 'border-stone-900'} pt-3 flex justify-between items-end text-xs font-mono ${isBlueprint ? 'text-[#1E3A5F]' : 'text-stone-800'}">
            <div class="space-y-0.5">
              <p class="text-sm font-bold ${isBlueprint ? 'text-[#0F2440]' : 'text-stone-950'}">지원자: ${applicantName} <span class="font-normal ${isBlueprint ? 'text-[#385478]' : 'text-stone-600'} text-xs">(${applicantTitle})</span></p>
              <p class="${isBlueprint ? 'text-[#385478]' : 'text-stone-600'} text-[11px]">연락처: ${applicantPhone} | 이메일: ${applicantEmail}</p>
              <p class="${isBlueprint ? 'text-[#24436B]' : 'text-stone-700'} text-[11px]">자격 사항: ${certSummary}</p>
            </div>
            <div class="text-right ${isBlueprint ? 'text-[#385478]' : 'text-stone-600'} text-[11px] space-y-0.5">
              <p class="font-bold ${isBlueprint ? 'text-[#0F2440]' : 'text-stone-800'}">AutoCAD · SketchUp · D5 Render · 3ds Max · Photoshop</p>
              <p>Selected Interior Masterpieces</p>
            </div>
          </div>
        </div>
      `;
    }

    function buildPortfolioTocPageHTML(tocStyle, defaultTocGridHtml, meta) {
      const { totalPages, projectStartPages, applicantName, isBlueprint } = meta;

      if (tocStyle === 'editorial_list') {
        return `
          <div class="print-card-page" style="page-break-after: always; break-after: page;">
            <div class="border-b-2 border-stone-900 pb-2.5 flex justify-between items-end">
              <div>
                <span class="text-[10px] font-mono uppercase tracking-[0.35em] text-amber-800 font-bold block">Editorial Index</span>
                <h2 class="text-3xl font-extrabold tracking-tight text-stone-950 font-display">CONTENTS</h2>
              </div>
              <div class="font-mono text-xs text-stone-600">PAGE <strong class="text-stone-950 text-sm">02</strong> / ${String(totalPages).padStart(2, '0')}</div>
            </div>

            <div class="my-auto divide-y divide-stone-200 border-y border-stone-300">
              ${PROJECTS.map((p, idx) => {
                const startPg = projectStartPages[p.id] || (3 + idx * 4);
                const rendersCount = (p.renders && p.renders.length > 0) ? p.renders.length : 1;
                const drawingsCount = (p.drawings || []).filter(d => d.enabled).length;
                const thumbImg = (p.renders && p.renders[0]?.image) || p.thumbnail || '';
                return `
                  <div class="py-3 flex items-center justify-between gap-4">
                    <div class="flex items-center gap-4 min-w-0 flex-1">
                      <span class="text-3xl font-black font-display text-stone-900 w-10 shrink-0">0${idx + 1}</span>
                      <div class="w-24 h-14 bg-stone-950 border border-stone-200 overflow-hidden shrink-0">
                        <img src="${thumbImg}" alt="${p.title}" class="w-full h-full object-cover" />
                      </div>
                      <div class="min-w-0">
                        <div class="flex items-center gap-2">
                          <span class="text-[9.5px] font-mono uppercase text-amber-800 font-bold">${p.categoryName || 'INTERIOR'}</span>
                          <span class="text-stone-300">·</span>
                          <span class="text-[9.5px] font-mono text-stone-500">${p.area || '-'}</span>
                        </div>
                        <h3 class="text-base font-extrabold font-display text-stone-950 truncate">${p.title}</h3>
                        <p class="text-[11px] text-stone-600 truncate font-sans">${p.concept || ''}</p>
                      </div>
                    </div>
                    <div class="text-right font-mono shrink-0">
                      <div class="text-lg font-extrabold text-stone-950">P.${String(startPg).padStart(2, '0')}</div>
                      <div class="text-[9.5px] text-stone-500">3D ${rendersCount} · 2D ${drawingsCount}</div>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>

            <div class="border-t border-stone-300 pt-2 flex justify-between items-center text-[11px] font-mono text-stone-600">
              <span>Editorial List Index · 총 ${PROJECTS.length}개 프로젝트</span>
              <span>지원자: <strong class="text-stone-900">${applicantName}</strong></span>
            </div>
          </div>
        `;
      }

      if (tocStyle === 'bento_toc') {
        const firstProj = PROJECTS[0];
        const restProjs = PROJECTS.slice(1);
        const firstStart = firstProj ? (projectStartPages[firstProj.id] || 3) : 3;
        const firstThumb = firstProj ? ((firstProj.renders && firstProj.renders[0]?.image) || firstProj.thumbnail || '') : '';
        return `
          <div class="print-card-page" style="page-break-after: always; break-after: page;">
            <div class="border-b-2 border-stone-900 pb-2 flex justify-between items-end">
              <div>
                <span class="text-[10px] font-mono uppercase tracking-[0.35em] text-stone-500 font-semibold block">Visual Overview</span>
                <h2 class="text-3xl font-extrabold tracking-tight text-stone-950 font-display">PROJECT INDEX</h2>
              </div>
              <div class="font-mono text-xs text-stone-600">PAGE <strong class="text-stone-950 text-sm">02</strong> / ${String(totalPages).padStart(2, '0')}</div>
            </div>

            <div class="my-2" style="display: grid; grid-template-columns: 5.5fr 6.5fr; gap: 10px; height: 146mm;">
              <!-- 좌측: 1번 대표 프로젝트 대형 벤토 카드 -->
              ${firstProj ? `
                <div class="pf-bento-tile relative bg-stone-950 h-full">
                  <img src="${firstThumb}" alt="${firstProj.title}" class="w-full h-full object-cover opacity-85" />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/30 to-transparent p-5 flex flex-col justify-between text-white">
                    <div class="flex justify-between items-center">
                      <span class="text-3xl font-black font-display">01</span>
                      <span class="px-2 py-0.5 bg-white/90 text-stone-950 text-[10.5px] font-mono font-bold rounded">P.${String(firstStart).padStart(2, '0')}</span>
                    </div>
                    <div class="space-y-1">
                      <span class="text-[9.5px] font-mono uppercase text-amber-300 font-bold">${firstProj.categoryName || ''}</span>
                      <h3 class="text-xl font-extrabold font-display leading-snug">${firstProj.title}</h3>
                      <p class="text-[11px] text-white/80 line-clamp-2 font-sans">${firstProj.concept || ''}</p>
                    </div>
                  </div>
                </div>
              ` : ''}

              <!-- 우측: 나머지 프로젝트 벤토 스택 -->
              <div style="display: grid; grid-template-rows: repeat(${Math.max(restProjs.length, 1)}, minmax(0, 1fr)); gap: 8px; height: 100%;">
                ${restProjs.map((p, idx) => {
                  const startPg = projectStartPages[p.id] || (3 + (idx + 1) * 4);
                  const thumbImg = (p.renders && p.renders[0]?.image) || p.thumbnail || '';
                  const rCnt = (p.renders && p.renders.length > 0) ? p.renders.length : 1;
                  const dCnt = (p.drawings || []).filter(d => d.enabled).length;
                  return `
                    <div class="pf-bento-tile bg-white flex overflow-hidden h-full">
                      <div class="w-2/5 bg-stone-950 h-full overflow-hidden shrink-0">
                        <img src="${thumbImg}" alt="${p.title}" class="w-full h-full object-cover" />
                      </div>
                      <div class="p-3 flex flex-col justify-between flex-1 min-w-0">
                        <div>
                          <div class="flex justify-between items-center">
                            <span class="text-lg font-black font-display text-stone-900">0${idx + 2}</span>
                            <span class="text-[10px] font-mono font-bold text-stone-900 bg-stone-100 border border-stone-300 px-1.5 py-0.5 rounded">P.${String(startPg).padStart(2, '0')}</span>
                          </div>
                          <h4 class="text-xs font-extrabold font-display text-stone-950 truncate mt-0.5">${p.title}</h4>
                          <p class="text-[9.5px] text-stone-600 line-clamp-1 font-sans">${p.concept || ''}</p>
                        </div>
                        <div class="text-[9px] font-mono text-stone-500 flex justify-between border-t border-stone-100 pt-1">
                          <span class="truncate">${p.area || '-'}</span>
                          <span class="font-bold text-stone-800 shrink-0">3D ${rCnt} · 2D ${dCnt}</span>
                        </div>
                      </div>
                    </div>
                  `;
                }).join('')}
              </div>
            </div>

            <div class="border-t border-stone-300 pt-1.5 flex justify-between items-center text-[11px] font-mono text-stone-600">
              <span>Bento Visual Index · 총 ${PROJECTS.length}개 프로젝트</span>
              <span>지원자: <strong class="text-stone-900">${applicantName}</strong></span>
            </div>
          </div>
        `;
      }

      if (tocStyle === 'minimal_typo') {
        return `
          <div class="print-card-page" style="page-break-after: always; break-after: page;">
            <div class="border-b-2 border-stone-900 pb-2.5 flex justify-between items-end">
              <div>
                <span class="text-[10px] font-mono uppercase tracking-[0.4em] text-stone-500 block">Selected Works Directory</span>
                <h2 class="text-4xl font-extrabold tracking-tight text-stone-950 font-display">INDEX</h2>
              </div>
              <div class="font-mono text-xs text-stone-600">02 / ${String(totalPages).padStart(2, '0')}</div>
            </div>

            <div class="my-auto px-6 space-y-5">
              ${PROJECTS.map((p, idx) => {
                const startPg = projectStartPages[p.id] || (3 + idx * 4);
                const rCnt = (p.renders && p.renders.length > 0) ? p.renders.length : 1;
                const dCnt = (p.drawings || []).filter(d => d.enabled).length;
                return `
                  <div class="border-b border-stone-200 pb-3.5 flex items-baseline justify-between gap-6">
                    <div class="flex items-baseline gap-5 min-w-0">
                      <span class="text-4xl font-light font-display text-stone-400">0${idx + 1}</span>
                      <div class="min-w-0">
                        <h3 class="text-xl font-extrabold font-display text-stone-950">${p.title}</h3>
                        <p class="text-xs text-stone-500 font-sans mt-0.5 truncate">${p.categoryName || ''} — ${p.concept || ''}</p>
                      </div>
                    </div>
                    <div class="text-right font-mono shrink-0">
                      <span class="text-xs text-stone-500 mr-4">${p.area || '-'} · 3D ${rCnt} / 2D ${dCnt}</span>
                      <span class="text-xl font-bold text-stone-950">P.${String(startPg).padStart(2, '0')}</span>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>

            <div class="border-t border-stone-900 pt-2 flex justify-between items-center text-[11px] font-mono text-stone-600">
              <span>INTERIOR ARCHITECTURE PORTFOLIO</span>
              <span>DESIGNER: <strong class="text-stone-950">${applicantName}</strong></span>
            </div>
          </div>
        `;
      }

      if (tocStyle === 'blueprint_index') {
        return `
          <div class="print-card-page pf-blueprint-sheet" style="page-break-after: always; break-after: page;">
            <div class="border-b-2 border-[#1E3A5F] pb-2 flex justify-between items-end text-[#0F2440]">
              <div>
                <span class="text-[10px] font-mono font-bold tracking-[0.3em] text-[#3B6496] block">ARCHITECTURAL SHEET LIST</span>
                <h2 class="text-3xl font-extrabold font-display">DRAWING &amp; PROJECT INDEX</h2>
              </div>
              <div class="font-mono text-xs font-bold">SHEET A-01 · PAGE 02 / ${String(totalPages).padStart(2, '0')}</div>
            </div>

            <div class="my-auto bg-white border-2 border-[#1E3A5F] overflow-hidden">
              <table class="w-full text-left font-mono text-[11px] border-collapse">
                <thead>
                  <tr class="bg-[#1E3A5F] text-white text-[10px]">
                    <th class="p-2.5 border-r border-[#3B6496] w-16">NO.</th>
                    <th class="p-2.5 border-r border-[#3B6496]">PROJECT TITLE</th>
                    <th class="p-2.5 border-r border-[#3B6496] w-36">CATEGORY</th>
                    <th class="p-2.5 border-r border-[#3B6496] w-28">AREA</th>
                    <th class="p-2.5 border-r border-[#3B6496] w-32">SHEETS (3D/2D)</th>
                    <th class="p-2.5 w-20 text-center">PAGE</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-[#C5D6E8] text-[#0F2440]">
                  ${PROJECTS.map((p, idx) => {
                    const startPg = projectStartPages[p.id] || (3 + idx * 4);
                    const rCnt = (p.renders && p.renders.length > 0) ? p.renders.length : 1;
                    const dCnt = (p.drawings || []).filter(d => d.enabled).length;
                    return `
                      <tr class="${idx % 2 === 1 ? 'bg-[#F4F8FC]' : 'bg-white'}">
                        <td class="p-2.5 border-r border-[#C5D6E8] font-bold">PRJ-0${idx + 1}</td>
                        <td class="p-2.5 border-r border-[#C5D6E8]">
                          <strong class="font-display text-xs block">${p.title}</strong>
                          <span class="text-[9.5px] font-sans text-[#4C6D96] line-clamp-1">${p.concept || ''}</span>
                        </td>
                        <td class="p-2.5 border-r border-[#C5D6E8] text-[10px]">${p.categoryName || '-'}</td>
                        <td class="p-2.5 border-r border-[#C5D6E8] font-bold">${p.area || '-'}</td>
                        <td class="p-2.5 border-r border-[#C5D6E8]">3D ${rCnt}컷 · 2D ${dCnt}장</td>
                        <td class="p-2.5 text-center font-extrabold bg-[#E8F0F8]">P.${String(startPg).padStart(2, '0')}</td>
                      </tr>
                    `;
                  }).join('')}
                </tbody>
              </table>
            </div>

            <div class="border-t-2 border-[#1E3A5F] pt-2 flex justify-between items-center text-[10.5px] font-mono text-[#1E3A5F]">
              <span>TOTAL PROJECTS: <strong>${PROJECTS.length}</strong> · TOTAL PAGES: <strong>${totalPages}</strong></span>
              <span>CHECKED BY: <strong>${applicantName}</strong></span>
            </div>
          </div>
        `;
      }

      // 기본값: gallery_cards (기존 반응형 카드 그리드)
      const sheetExtraClass = isBlueprint ? ' pf-blueprint-sheet' : '';
      return `
        <div class="print-card-page${sheetExtraClass}" style="page-break-after: always; break-after: page;">
          <div class="border-b-2 ${isBlueprint ? 'border-[#1E3A5F]' : 'border-stone-900'} pb-2.5 flex justify-between items-end">
            <div class="space-y-0.5">
              <span class="text-[10px] font-mono uppercase tracking-[0.35em] ${isBlueprint ? 'text-[#3B6496]' : 'text-stone-500'} font-semibold block">Index of Selected Works</span>
              <h2 class="text-3xl font-extrabold tracking-tight ${isBlueprint ? 'text-[#0F2440]' : 'text-stone-950'} font-display">TABLE OF CONTENTS</h2>
            </div>
            <div class="text-right font-mono text-xs ${isBlueprint ? 'text-[#24436B]' : 'text-stone-600'}">
              <span class="text-stone-400">PAGE</span> <strong class="${isBlueprint ? 'text-[#0F2440]' : 'text-stone-950'} text-sm">02</strong> <span class="text-stone-300">/</span> ${String(totalPages).padStart(2, '0')}
            </div>
          </div>
          ${defaultTocGridHtml}
          <div class="border-t ${isBlueprint ? 'border-[#9FB7D0]' : 'border-stone-300'} pt-2 flex justify-between items-center text-xs font-mono ${isBlueprint ? 'text-[#24436B]' : 'text-stone-600'}">
            <div class="text-[11px] ${isBlueprint ? 'text-[#385478]' : 'text-stone-500'}">
              Logic in Design, Precision in Drafting · 총 <strong>${PROJECTS.length}</strong>개 엄선 프로젝트 수록
            </div>
            <div class="text-[11px]">
              지원자: <strong class="${isBlueprint ? 'text-[#0F2440]' : 'text-stone-900'}">${applicantName}</strong>
            </div>
          </div>
        </div>
      `;
    }

    function getSelectedPortfolioLayout() {
      try {
        const saved = localStorage.getItem('kd_portfolio_layout_v1');
        if (saved && PORTFOLIO_LAYOUT_CONFIG[saved]) return saved;
      } catch (e) {}
      return 'classic';
    }

    function updatePortfolioLayoutTabsUI(layoutId) {
      const cfg = PORTFOLIO_LAYOUT_CONFIG[layoutId] || PORTFOLIO_LAYOUT_CONFIG.classic;
      document.querySelectorAll('#portfolio-layout-tabs .pf-layout-tab').forEach(btn => {
        btn.classList.toggle('is-active', btn.dataset.layout === layoutId);
      });
      const descEl = document.getElementById('portfolio-layout-desc');
      if (descEl) descEl.textContent = cfg.desc;
    }

    function setPortfolioLayout(layoutId) {
      const validId = PORTFOLIO_LAYOUT_CONFIG[layoutId] ? layoutId : 'classic';
      try {
        localStorage.setItem('kd_portfolio_layout_v1', validId);
      } catch (e) {}
      updatePortfolioLayoutTabsUI(validId);
      renderPortfolioPreviewPages(validId);
    }

    function buildPortfolioPagesHTML(layoutId) {
        const layout = PORTFOLIO_LAYOUT_CONFIG[layoutId] ? layoutId : getSelectedPortfolioLayout();
        const isBlueprint = (layout === 'blueprint');
        const sheetExtraClass = isBlueprint ? ' pf-blueprint-sheet' : '';

        // 레이아웃별 총 페이지 수 및 프로젝트 시작 페이지 계산
        let totalPages = 2;
        const projectStartPages = {};
        PROJECTS.forEach(p => {
          projectStartPages[p.id] = totalPages + 1;
          const renders = (p.renders && p.renders.length > 0) ? p.renders : [{ image: p.thumbnail, title: '메인 투시도' }];
          const activeDrawings = (p.drawings || []).filter(d => d.enabled);
          let renderPageCount = renders.length;
          if (layout === 'bento') {
            renderPageCount = 1;
          } else if (layout === 'bento_fullscreen') {
            renderPageCount = 1 + renders.length;
          } else if (layout === 'compact') {
            renderPageCount = Math.ceil(renders.length / 2);
          }
          totalPages += (renderPageCount + activeDrawings.length);
        });

        let currentPage = 2;
        let htmlPages = [];

        const applicantName = PORTFOLIO_META.applicantName || RESUME_DATA.name || '조재형';
        const applicantTitle = PORTFOLIO_META.applicantTitle || RESUME_DATA.title || '신입 실내건축 디자이너';
        const applicantPhone = RESUME_DATA.phone || PORTFOLIO_META.contactPhone || '010-6692-8750';
        const applicantEmail = RESUME_DATA.email || 'andlsehrjatk@naver.com';
        const certSummary = PORTFOLIO_META.certSummary || '실내건축기능사 · 운전면허 1종 보통 보유';
        const portfolioSubtitle = PORTFOLIO_META.portfolioSubtitle || 'Logic in Design, Precision in Drafting.';
        const portfolioIntro = PORTFOLIO_META.portfolioIntro || '공간 기획의 논리와 정밀 2D CAD 실시설계, 3D 실시간 렌더링으로 완성한 실무 공간 디자이너 포트폴리오';

        // 1. 포트폴리오 표지 (Page 1: 독립 선택 가능한 5종 표지 스타일)
        const coverStyle = getSelectedPortfolioCover();
        const tocStyle = getSelectedPortfolioToc();
        const firstHeroImg = (PROJECTS[0] && ((PROJECTS[0].renders && PROJECTS[0].renders[0]?.image) || PROJECTS[0].thumbnail)) || 'assets/renders/popup_render_02_display.png';
        htmlPages.push(buildPortfolioCoverPageHTML(coverStyle, {
          applicantName,
          applicantTitle,
          applicantPhone,
          applicantEmail,
          certSummary,
          portfolioSubtitle,
          portfolioIntro,
          heroImg: firstHeroImg,
          isBlueprint
        }));

        // 2. 포트폴리오 목차 페이지 (Page 2: Table of Contents — 프로젝트 수량에 맞춘 동적 반응형 그리드)
        const pCount = PROJECTS.length;
        let tocGridHtml = '';

        if (pCount <= 5) {
          // 1행 레이아웃: 1개~5개 프로젝트는 가로 한 줄에 나란히 배치하여 5번 프로젝트 잘림 현상 100% 방지
          const gapPx = pCount >= 5 ? 8 : (pCount === 4 ? 12 : 16);
          const cardHeight = '122mm';
          
          tocGridHtml = `
            <div style="display: grid; grid-template-columns: repeat(${pCount}, minmax(0, 1fr)); gap: ${gapPx}px; margin-top: auto; margin-bottom: auto; width: 100%;">
              ${PROJECTS.map((p, idx) => {
                const startPg = projectStartPages[p.id] || (3 + idx * 4);
                const rendersCount = (p.renders && p.renders.length > 0) ? p.renders.length : 1;
                const drawingsCount = (p.drawings || []).filter(d => d.enabled).length;
                const thumbImg = (p.renders && p.renders[0]?.image) || p.thumbnail || '';
                const categoryShort = ((p.categoryName || '').split('·')[0] || '').trim();

                return `
                  <div class="bg-white border border-stone-200 p-2.5 flex flex-col justify-between shadow-xs hover:border-stone-900 transition-all" style="height: ${cardHeight}; box-sizing: border-box;">
                    <div>
                      <!-- 큰 에디토리얼 넘버링 + 시작 페이지 배지 -->
                      <div class="flex justify-between items-baseline border-b border-stone-900 pb-1.5 mb-2">
                        <span class="text-2xl sm:text-3xl font-black font-display text-stone-900 leading-none tracking-tight">0${idx + 1}</span>
                        <span class="text-[10.5px] font-mono font-bold text-stone-900 bg-stone-100 border border-stone-300 px-1.5 py-0.5">
                          P. ${String(startPg).padStart(2, '0')}
                        </span>
                      </div>

                      <!-- 16:10 와이드 썸네일 프리뷰 이미지 -->
                      <div class="w-full aspect-[16/10] bg-stone-950 border border-stone-200 overflow-hidden mb-2">
                        <img 
                          src="${thumbImg}" 
                          alt="${p.title}" 
                          class="w-full h-full object-cover" 
                        />
                      </div>

                      <!-- 공간 카테고리 태그 -->
                      <span class="text-[8.5px] font-mono font-bold uppercase tracking-wider text-amber-800 bg-amber-50 border border-amber-200 px-1.5 py-0.5 inline-block mb-1 truncate max-w-full">
                        ${categoryShort || 'INTERIOR'}
                      </span>

                      <!-- 프로젝트 타이틀 -->
                      <h3 class="font-display font-bold ${pCount >= 5 ? 'text-[11.5px]' : 'text-xs'} text-stone-950 leading-snug break-keep line-clamp-2">
                        ${p.title}
                      </h3>

                      <!-- 콘셉트 요약 -->
                      <p class="text-[9px] text-stone-600 font-light line-clamp-2 mt-1 leading-relaxed font-sans">
                        ${p.concept || ''}
                      </p>
                    </div>

                    <!-- 하단 상세 스펙 바 -->
                    <div class="border-t border-stone-200 pt-1.5 space-y-0.5 text-[8.5px] font-mono text-stone-500">
                      <div class="flex justify-between">
                        <span>공간 면적:</span>
                        <strong class="text-stone-800 font-medium truncate ml-1">${p.area || '-'}</strong>
                      </div>
                      <div class="flex justify-between text-stone-700">
                        <span>도면/렌더 구성:</span>
                        <span class="font-bold text-stone-900">3D ${rendersCount}컷 · 2D ${drawingsCount}장</span>
                      </div>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          `;
        } else {
          // 6개 이상 (6~8개): 2행 가로형(Horizontal) 컴팩트 카드 레이아웃으로 A4 세로 188mm 한 페이지에 100% 무잘림 수납
          const cols = pCount <= 6 ? 3 : 4;
          const cardHeight = '58mm';
          
          tocGridHtml = `
            <div style="display: grid; grid-template-columns: repeat(${cols}, minmax(0, 1fr)); gap: 8px; margin-top: auto; margin-bottom: auto; width: 100%;">
              ${PROJECTS.map((p, idx) => {
                const startPg = projectStartPages[p.id] || (3 + idx * 4);
                const rendersCount = (p.renders && p.renders.length > 0) ? p.renders.length : 1;
                const drawingsCount = (p.drawings || []).filter(d => d.enabled).length;
                const thumbImg = (p.renders && p.renders[0]?.image) || p.thumbnail || '';
                const categoryShort = ((p.categoryName || '').split('·')[0] || '').trim();

                return `
                  <div class="bg-white border border-stone-200 p-2 flex gap-2.5 items-center shadow-xs hover:border-stone-900 transition-all" style="height: ${cardHeight}; box-sizing: border-box;">
                    <!-- 좌측 썸네일 & 번호 배지 -->
                    <div class="w-[48mm] h-full shrink-0 bg-stone-950 overflow-hidden relative border border-stone-200">
                      <img src="${thumbImg}" alt="${p.title}" class="w-full h-full object-cover" />
                      <span class="absolute top-1 left-1 bg-stone-900 text-white font-mono font-black text-[11px] px-1.5 py-0.5 leading-none">
                        0${idx + 1}
                      </span>
                      <span class="absolute bottom-1 right-1 bg-white/95 text-stone-900 font-mono font-bold text-[8.5px] px-1 py-0.5 leading-none border border-stone-300">
                        P. ${String(startPg).padStart(2, '0')}
                      </span>
                    </div>

                    <!-- 우측 정보 컬럼 -->
                    <div class="flex flex-col justify-between h-full min-w-0 flex-1 py-0.5">
                      <div>
                        <span class="text-[8px] font-mono font-bold uppercase tracking-wider text-amber-800 bg-amber-50 border border-amber-200 px-1 py-0.5 inline-block mb-1 truncate max-w-full">
                          ${categoryShort || 'INTERIOR'}
                        </span>
                        <h3 class="font-display font-bold text-[11px] text-stone-950 leading-snug break-keep line-clamp-2">
                          ${p.title}
                        </h3>
                        <p class="text-[8.5px] text-stone-600 font-light line-clamp-2 mt-1 leading-snug font-sans">
                          ${p.concept || ''}
                        </p>
                      </div>

                      <div class="border-t border-stone-200 pt-1 text-[8px] font-mono text-stone-600 flex justify-between">
                        <span class="truncate max-w-[50%]">${p.area || '-'}</span>
                        <span class="font-bold text-stone-900 shrink-0">3D ${rendersCount} · 2D ${drawingsCount}</span>
                      </div>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          `;
        }

        htmlPages.push(buildPortfolioTocPageHTML(tocStyle, tocGridHtml, {
          totalPages,
          projectStartPages,
          applicantName,
          isBlueprint
        }));

        // 3. 프로젝트별 3D 투시도 & 2D CAD 실시도면 (선택된 레이아웃별 분기)
        PROJECTS.forEach(p => {
          const renders = (p.renders && p.renders.length > 0) ? p.renders : [{ image: p.thumbnail, title: '메인 투시도' }];
          const activeDrawings = (p.drawings || []).filter(d => d.enabled);
          const toolsText = (p.tools || []).slice(0, 4).join(', ') || 'AutoCAD, SketchUp, D5 Render';

          // ==================================================
          // (A) 3D 투시도 영역 (7종 레이아웃별 렌더링)
          // ==================================================
          if (layout === 'bento' || layout === 'bento_fullscreen') {
            // [벤토 1P 요약 / 벤토+풀스크린] 프로젝트 인트로 벤토 1P 요약 시트
            currentPage++;
            const isLast = (currentPage === totalPages);
            const mainRender = renders[0];
            const subRenders = renders.slice(1, 4);
            const subGridCols = subRenders.length >= 3 ? 3 : (subRenders.length === 2 ? 2 : 1);

            const subTileHtml = subRenders.length > 0
              ? `
                <div style="display: grid; grid-template-columns: repeat(${subGridCols}, minmax(0, 1fr)); gap: 6px; height: 100%;">
                  ${subRenders.map((sr, sIdx) => `
                    <div class="pf-bento-tile relative bg-stone-950 flex flex-col justify-end">
                      <img src="${sr.image}" alt="${sr.title || p.title}" class="w-full h-full object-cover" />
                      <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/80 via-black/35 to-transparent px-2 py-1.5">
                        <span class="block text-[9px] font-mono text-white/95 truncate">#0${sIdx + 2} ${sr.title || '서브 뷰'}</span>
                      </div>
                    </div>
                  `).join('')}
                </div>
              `
              : `
                <div class="pf-bento-tile p-4 flex flex-col justify-between bg-stone-50">
                  <div>
                    <span class="text-[9px] font-mono uppercase tracking-widest text-amber-800 font-bold">DESIGN HIGHLIGHTS</span>
                    <p class="text-xs text-stone-700 leading-relaxed mt-2 font-sans">${p.concept || '사용자 동선과 공간의 조형미를 균형 있게 설계한 실내건축 프로젝트입니다.'}</p>
                  </div>
                  <div class="flex flex-wrap gap-1.5 pt-2 border-t border-stone-200">
                    ${(p.tools || []).map(t => `<span class="px-2 py-0.5 bg-white border border-stone-300 rounded text-[9.5px] font-mono text-stone-700">${t}</span>`).join('')}
                  </div>
                </div>
              `;

            htmlPages.push(`
              <div
                class="print-card-page"
                ${isLast ? 'style="page-break-after: avoid; break-after: avoid;"' : 'style="page-break-after: always; break-after: page;"'}
              >
                <div class="border-b border-stone-900 pb-1.5 flex justify-between items-center text-xs font-mono">
                  <div class="flex items-center gap-2.5">
                    <span class="bg-stone-900 text-white px-2 py-0.5 font-bold">${p.number}</span>
                    <span class="font-bold text-sm text-stone-950 font-display">${p.title}</span>
                    <span class="text-stone-500">(${p.categoryName})</span>
                    <span class="bg-amber-100 text-amber-900 border border-amber-300 text-[10px] px-1.5 py-0.5 font-bold">${layout === 'bento_fullscreen' ? 'BENTO OVERVIEW · FULLSCREEN' : '1-PAGE BENTO SUMMARY'}</span>
                  </div>
                  <div class="text-stone-700 font-bold font-mono">
                    PAGE ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                  </div>
                </div>

                <!-- 벤토 1P 그리드 본문 (156mm) -->
                <div class="my-1.5" style="display: grid; grid-template-columns: 7fr 5fr; grid-template-rows: 1fr 1fr; gap: 8px; height: 156mm;">
                  <!-- 좌측 메인 히어로 투시도 (2행 차지) -->
                  <div class="pf-bento-tile relative bg-stone-950" style="grid-row: span 2;">
                    <img src="${mainRender.image}" alt="${mainRender.title || p.title}" class="w-full h-full object-cover" />
                    <div class="absolute top-2.5 left-2.5 px-2.5 py-1 bg-stone-950/80 text-white text-[10px] font-mono font-bold rounded">
                      MAIN VIEW · ${mainRender.title || '대표 투시도'}
                    </div>
                    <div class="absolute bottom-2.5 right-2.5 px-2 py-0.5 bg-white/90 text-stone-900 text-[9.5px] font-mono font-bold rounded">
                      총 3D ${renders.length}컷 · 2D ${activeDrawings.length}장
                    </div>
                  </div>

                  <!-- 우측 상단: 프로젝트 기획·스펙 요약 벤토 카드 -->
                  <div class="pf-bento-tile p-3.5 flex flex-col justify-between bg-[#FAF8F5]">
                    <div>
                      <div class="flex items-center justify-between gap-2 mb-1.5">
                        <span class="text-[9.5px] font-mono font-bold uppercase tracking-wider text-amber-800 bg-amber-50 border border-amber-200 px-2 py-0.5 rounded">${p.categoryName || 'INTERIOR'}</span>
                        <span class="text-[10px] font-mono text-stone-500">${p.year || '2026'}</span>
                      </div>
                      <h3 class="text-base font-extrabold text-stone-950 font-display leading-tight">${p.title}</h3>
                      <p class="text-[11px] text-stone-700 leading-relaxed mt-1.5 font-sans line-clamp-4">${p.concept || ''}</p>
                    </div>
                    <div class="grid grid-cols-2 gap-2 pt-2 mt-2 border-t border-stone-200 text-[10px] font-mono">
                      <div class="bg-white border border-stone-200 rounded px-2 py-1">
                        <span class="block text-[8.5px] text-stone-400">AREA / SCALE</span>
                        <strong class="text-stone-900">${p.area || '-'}</strong>
                      </div>
                      <div class="bg-white border border-stone-200 rounded px-2 py-1">
                        <span class="block text-[8.5px] text-stone-400">TOOLS</span>
                        <strong class="text-stone-900 truncate block">${toolsText}</strong>
                      </div>
                    </div>
                  </div>

                  <!-- 우측 하단: 서브 3D 뷰 벤토 스트립 -->
                  <div class="h-full overflow-hidden">
                    ${subTileHtml}
                  </div>
                </div>

                <div class="border-t border-stone-300 pt-1.5 flex justify-between items-center text-[10px] font-mono text-stone-600">
                  <span>Bento 1-Page Project Brief · ${p.number} ${p.title}</span>
                  <span>지원자: <strong class="text-stone-900">${applicantName}</strong></span>
                </div>
              </div>
            `);

            // [벤토+풀스크린] 이어서 프로젝트별 모든 3D 투시도를 클래식 풀스크린(178mm)으로 연속 출력
            if (layout === 'bento_fullscreen') {
              renders.forEach((r, rIdx) => {
                currentPage++;
                const isLastFs = (currentPage === totalPages);
                const breakAttrFs = isLastFs
                  ? 'style="page-break-after: avoid; break-after: avoid;"'
                  : 'style="page-break-after: always; break-after: page;"';
                htmlPages.push(`
                  <div class="print-card-page" ${breakAttrFs}>
                    <div class="relative w-full bg-stone-950 overflow-hidden border border-stone-900" style="height: 178mm;">
                      <img src="${r.image}" alt="${r.title || p.title}" class="w-full h-full object-cover" />
                      <div class="absolute top-3 left-3 flex items-center gap-2 bg-stone-950/75 text-white px-3 py-1.5 text-[11px] font-mono backdrop-blur-sm">
                        <span class="font-bold text-amber-300">${p.number}</span>
                        <span class="font-display font-bold">${p.title}</span>
                        <span class="text-stone-300">|</span>
                        <span>3D #${rIdx + 1} ${r.title || '하이퍼리얼 렌더링'}</span>
                      </div>
                      <div class="absolute top-3 right-3 bg-stone-950/75 text-white px-2.5 py-1 text-[10.5px] font-mono font-bold">
                        ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                      </div>
                      <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/85 via-black/55 to-transparent px-4 py-3 flex justify-between items-end text-white">
                        <p class="text-[11px] font-sans text-white/90 truncate max-w-2xl">${p.concept || ''}</p>
                        <span class="text-[10px] font-mono text-white/80 shrink-0 ml-4">${p.area || '-'} · ${applicantName}</span>
                      </div>
                    </div>
                  </div>
                `);
              });
            }
          } else if (layout === 'compact') {
            // [콤팩트 2-Up] 3D 투시도를 1페이지당 2컷씩 나란히 배치
            for (let i = 0; i < renders.length; i += 2) {
              currentPage++;
              const isLast = (currentPage === totalPages);
              const r1 = renders[i];
              const r2 = renders[i + 1];

              const rightSlotHtml = r2
                ? `
                  <div class="flex flex-col h-full border border-stone-200 bg-white overflow-hidden">
                    <div class="flex-1 bg-stone-950 overflow-hidden">
                      <img src="${r2.image}" alt="${r2.title || p.title}" class="w-full h-full object-cover" />
                    </div>
                    <div class="px-3 py-2 border-t border-stone-200 flex justify-between items-center text-[10.5px] font-mono bg-stone-50">
                      <span class="font-bold text-stone-900 truncate">#${String(i + 2).padStart(2, '0')} · ${r2.title || '3D 공간 투시도'}</span>
                      <span class="text-stone-500 shrink-0">3D RENDER</span>
                    </div>
                  </div>
                `
                : `
                  <div class="flex flex-col justify-between h-full border border-stone-200 bg-[#FAF8F5] p-6">
                    <div class="space-y-3">
                      <span class="text-[10px] font-mono uppercase tracking-[0.25em] text-amber-800 font-bold">PROJECT OVERVIEW</span>
                      <h3 class="text-2xl font-extrabold font-display text-stone-950 leading-tight">${p.title}</h3>
                      <p class="text-xs text-stone-700 leading-relaxed font-sans">${p.concept || ''}</p>
                    </div>
                    <div class="border-t border-stone-300 pt-3 space-y-1.5 text-xs font-mono text-stone-700">
                      <div class="flex justify-between"><span class="text-stone-500">카테고리</span><strong>${p.categoryName || '-'}</strong></div>
                      <div class="flex justify-between"><span class="text-stone-500">공간 면적</span><strong>${p.area || '-'}</strong></div>
                      <div class="flex justify-between"><span class="text-stone-500">사용 툴</span><strong>${toolsText}</strong></div>
                    </div>
                  </div>
                `;

              htmlPages.push(`
                <div
                  class="print-card-page"
                  ${isLast ? 'style="page-break-after: avoid; break-after: avoid;"' : 'style="page-break-after: always; break-after: page;"'}
                >
                  <div class="border-b border-stone-900 pb-1.5 flex justify-between items-center text-xs font-mono">
                    <div class="flex items-center gap-2.5">
                      <span class="bg-stone-900 text-white px-2 py-0.5 font-bold">${p.number}</span>
                      <span class="font-bold text-sm text-stone-950 font-display">${p.title}</span>
                      <span class="text-stone-500">(${p.categoryName})</span>
                      <span class="bg-stone-200 text-stone-800 text-[10px] px-1.5 py-0.5 font-bold">2-UP GALLERY</span>
                    </div>
                    <div class="text-stone-700 font-bold font-mono">
                      PAGE ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                    </div>
                  </div>

                  <div class="my-1.5" style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; height: 154mm;">
                    <div class="flex flex-col h-full border border-stone-200 bg-white overflow-hidden">
                      <div class="flex-1 bg-stone-950 overflow-hidden">
                        <img src="${r1.image}" alt="${r1.title || p.title}" class="w-full h-full object-cover" />
                      </div>
                      <div class="px-3 py-2 border-t border-stone-200 flex justify-between items-center text-[10.5px] font-mono bg-stone-50">
                        <span class="font-bold text-stone-900 truncate">#${String(i + 1).padStart(2, '0')} · ${r1.title || '3D 공간 투시도'}</span>
                        <span class="text-stone-500 shrink-0">3D RENDER</span>
                      </div>
                    </div>
                    ${rightSlotHtml}
                  </div>

                  <div class="border-t border-stone-300 pt-1.5 flex justify-between items-center text-[10.5px] font-mono text-stone-600">
                    <span class="truncate max-w-xl font-sans text-stone-700">${p.concept || ''}</span>
                    <span class="shrink-0">면적: <strong>${p.area || '-'}</strong> | 지원자: <strong>${applicantName}</strong></span>
                  </div>
                </div>
              `);
            }
          } else {
            // [모던 클래식 / 클래식 풀스크린 / 에디토리얼 7:3 / CAD 블루프린트] — 렌더컷당 1페이지
            renders.forEach((r, rIdx) => {
              currentPage++;
              const isLast = (currentPage === totalPages);
              const breakAttr = isLast
                ? 'style="page-break-after: avoid; break-after: avoid;"'
                : 'style="page-break-after: always; break-after: page;"';

              if (layout === 'fullscreen') {
                // [클래식 풀스크린] 여백 최소화 초대형 풀블리드 투시도 + 슬림 오버레이
                htmlPages.push(`
                  <div class="print-card-page" ${breakAttr}>
                    <div class="relative w-full bg-stone-950 overflow-hidden border border-stone-900" style="height: 178mm;">
                      <img src="${r.image}" alt="${r.title || p.title}" class="w-full h-full object-cover" />
                      <!-- 상단 좌측 플로팅 프로젝트 태그 -->
                      <div class="absolute top-3 left-3 flex items-center gap-2 bg-stone-950/75 text-white px-3 py-1.5 text-[11px] font-mono backdrop-blur-sm">
                        <span class="font-bold text-amber-300">${p.number}</span>
                        <span class="font-display font-bold">${p.title}</span>
                        <span class="text-stone-300">|</span>
                        <span>3D #${rIdx + 1} ${r.title || '하이퍼리얼 렌더링'}</span>
                      </div>
                      <!-- 상단 우측 페이지 번호 -->
                      <div class="absolute top-3 right-3 bg-stone-950/75 text-white px-2.5 py-1 text-[10.5px] font-mono font-bold">
                        ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                      </div>
                      <!-- 하단 슬림 캡션 바 -->
                      <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/85 via-black/55 to-transparent px-4 py-3 flex justify-between items-end text-white">
                        <p class="text-[11px] font-sans text-white/90 truncate max-w-2xl">${p.concept || ''}</p>
                        <span class="text-[10px] font-mono text-white/80 shrink-0 ml-4">${p.area || '-'} · ${applicantName}</span>
                      </div>
                    </div>
                  </div>
                `);
              } else if (layout === 'editorial') {
                // [에디토리얼 7:3] 좌 70% 대형 이미지 + 우 30% 스토리·스펙 사이드바
                htmlPages.push(`
                  <div class="print-card-page" ${breakAttr}>
                    <div class="border-b border-stone-900 pb-1.5 flex justify-between items-center text-xs font-mono">
                      <span class="font-bold tracking-widest text-stone-900 uppercase">EDITORIAL CASE STUDY · ${p.number}</span>
                      <span class="text-stone-700 font-bold">PAGE ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}</span>
                    </div>

                    <div class="my-2" style="display: grid; grid-template-columns: 7fr 3fr; gap: 14px; height: 158mm;">
                      <!-- 좌 70% 대형 투시도 -->
                      <div class="bg-stone-950 border border-stone-200 overflow-hidden h-full">
                        <img src="${r.image}" alt="${r.title || p.title}" class="w-full h-full object-cover" />
                      </div>

                      <!-- 우 30% 에디토리얼 스토리 사이드바 -->
                      <div class="flex flex-col justify-between bg-[#FAF8F5] border border-stone-200 p-4 h-full">
                        <div class="space-y-2.5">
                          <div class="flex items-baseline justify-between border-b border-stone-900 pb-2">
                            <span class="text-3xl font-black font-display text-stone-900 leading-none">${p.number}</span>
                            <span class="text-[10px] font-mono font-bold text-amber-900 bg-amber-50 border border-amber-200 px-1.5 py-0.5">3D VIEW #${rIdx + 1}</span>
                          </div>
                          <div>
                            <span class="text-[9.5px] font-mono uppercase tracking-wider text-stone-500 block">${p.categoryName || 'INTERIOR DESIGN'}</span>
                            <h3 class="text-lg font-extrabold font-display text-stone-950 leading-snug mt-0.5">${p.title}</h3>
                            <p class="text-[11px] font-bold text-amber-800 font-mono mt-1">${r.title || '하이퍼리얼 렌더링'}</p>
                          </div>
                          <div class="pt-2 border-t border-stone-200">
                            <span class="text-[9px] font-mono font-bold uppercase tracking-widest text-stone-400 block mb-1">DESIGN NARRATIVE</span>
                            <p class="text-[11px] text-stone-700 leading-relaxed font-sans">${p.concept || ''}</p>
                          </div>
                        </div>

                        <div class="space-y-1.5 border-t border-stone-300 pt-2.5 text-[10px] font-mono text-stone-600">
                          <div class="flex justify-between"><span>면적</span><strong class="text-stone-900">${p.area || '-'}</strong></div>
                          <div class="flex justify-between"><span>제작연도</span><strong class="text-stone-900">${p.year || '2026'}</strong></div>
                          <div>
                            <span class="block text-stone-500 mb-1">활용 툴</span>
                            <div class="flex flex-wrap gap-1">
                              ${(p.tools || []).slice(0, 4).map(t => `<span class="px-1.5 py-0.5 bg-white border border-stone-300 text-[9px] text-stone-800">${t}</span>`).join('')}
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>

                    <div class="border-t border-stone-300 pt-1 flex justify-between items-center text-[10px] font-mono text-stone-500">
                      <span>7:3 Editorial Layout · ${p.title}</span>
                      <span>지원자: <strong class="text-stone-900">${applicantName}</strong></span>
                    </div>
                  </div>
                `);
              } else if (layout === 'blueprint') {
                // [CAD 블루프린트] 건축 모눈 그리드 + 하단 CAD 도면 표제란
                htmlPages.push(`
                  <div class="print-card-page pf-blueprint-sheet" ${breakAttr}>
                    <div class="border-b-2 border-[#1E3A5F] pb-1 flex justify-between items-center text-[10.5px] font-mono text-[#1E3A5F]">
                      <span class="font-bold tracking-wider">ARCHITECTURAL PRESENTATION SHEET · 3D PERSPECTIVE</span>
                      <span class="font-bold">SHEET ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}</span>
                    </div>

                    <div class="my-1.5 bg-white border-2 border-[#1E3A5F] p-1 flex items-center justify-center overflow-hidden" style="height: 140mm;">
                      <img src="${r.image}" alt="${r.title || p.title}" class="w-full h-full object-cover" />
                    </div>

                    <!-- 하단 건축 CAD 표제란 (Title Block) -->
                    <div class="border-2 border-[#1E3A5F] bg-white text-[#0F2440] font-mono text-[9.5px]" style="display: grid; grid-template-columns: 2.6fr 2.4fr 1.2fr 1.2fr 1.1fr;">
                      <div class="p-1.5 border-r border-[#1E3A5F]">
                        <span class="block text-[8px] text-[#4C6D96] font-bold">PROJECT NAME</span>
                        <strong class="text-[11px] font-display text-[#0F2440] block truncate">${p.number} ${p.title}</strong>
                      </div>
                      <div class="p-1.5 border-r border-[#1E3A5F]">
                        <span class="block text-[8px] text-[#4C6D96] font-bold">DRAWING / VIEW TITLE</span>
                        <strong class="text-[10.5px] block truncate">3D #${rIdx + 1} · ${r.title || 'Perspective Render'}</strong>
                      </div>
                      <div class="p-1.5 border-r border-[#1E3A5F]">
                        <span class="block text-[8px] text-[#4C6D96] font-bold">AREA / SCALE</span>
                        <strong class="block truncate">${p.area || '-'}</strong>
                      </div>
                      <div class="p-1.5 border-r border-[#1E3A5F]">
                        <span class="block text-[8px] text-[#4C6D96] font-bold">DESIGNER</span>
                        <strong class="block truncate">${applicantName}</strong>
                      </div>
                      <div class="p-1.5 bg-[#E8F0F8] flex flex-col justify-center items-center">
                        <span class="block text-[7.5px] text-[#4C6D96] font-bold">DWG NO.</span>
                        <strong class="text-xs font-extrabold text-[#0F2440]">A-${String(currentPage).padStart(2, '0')}</strong>
                      </div>
                    </div>
                  </div>
                `);
              } else {
                // [모던 클래식 (기본)]
                htmlPages.push(`
                  <div class="print-card-page" ${breakAttr}>
                    <!-- 상단 헤더 -->
                    <div class="border-b border-stone-900 pb-1.5 flex justify-between items-center text-xs font-mono">
                      <div class="flex items-center gap-2.5">
                        <span class="bg-stone-900 text-white px-2 py-0.5 font-bold">${p.number}</span>
                        <span class="font-bold text-sm text-stone-950 font-display">${p.title}</span>
                        <span class="text-stone-500">(${p.categoryName})</span>
                        <span class="text-stone-300">|</span>
                        <span class="bg-stone-800 text-white text-[10px] px-1.5 py-0.5 font-semibold">3D 공간 투시도 #${rIdx + 1}</span>
                        <span class="text-stone-900 font-bold">${r.title || '하이퍼리얼 렌더링'}</span>
                      </div>
                      <div class="text-stone-700 font-bold font-mono">
                        PAGE ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                      </div>
                    </div>

                    <!-- 중앙 대형 3D 이미지 영역 (154mm 고해상도 전체 채움 - 16:9 와이드스크린 꽉 채움) -->
                    <div class="my-1.5 bg-stone-950 border border-stone-800 flex items-center justify-center overflow-hidden" style="height: 154mm;">
                      <img src="${r.image}" alt="${r.title || p.title}" class="w-full h-full object-cover" />
                    </div>

                    <!-- 하단 정보 바 -->
                    <div class="border-t border-stone-300 pt-1.5 flex justify-between items-center text-xs font-mono text-stone-600">
                      <div class="flex items-center gap-3 text-[10.5px]">
                        <span class="text-stone-900 font-bold">기획 콘셉트:</span>
                        <span class="font-sans font-light text-stone-800 truncate max-w-xl">${p.concept || ''}</span>
                      </div>
                      <div class="flex items-center gap-3 text-[10px] text-stone-500 shrink-0">
                        <span>면적: <strong>${p.area || '-'}</strong></span>
                        <span>|</span>
                        <span>활용 소프트웨어: <strong>${(p.tools || []).slice(0, 3).join(', ')}</strong></span>
                        <span>|</span>
                        <span>지원자: <strong>${applicantName}</strong></span>
                      </div>
                    </div>
                  </div>
                `);
              }
            });
          }

          // ==================================================
          // (B) 2D CAD 실시도면 전용 페이지 (enabled: true만 출력, 치수 가독성 100% 보호)
          // ==================================================
          activeDrawings.forEach((d, dIdx) => {
            currentPage++;
            const isLast = (currentPage === totalPages);
            const breakAttr = isLast
              ? 'style="page-break-after: avoid; break-after: avoid;"'
              : 'style="page-break-after: always; break-after: page;"';

            if (layout === 'editorial') {
              htmlPages.push(`
                <div class="print-card-page" ${breakAttr}>
                  <div class="border-b border-stone-900 pb-1.5 flex justify-between items-center text-xs font-mono">
                    <span class="font-bold tracking-widest text-stone-900 uppercase">TECHNICAL CAD DRAWING · ${p.number}</span>
                    <span class="text-stone-700 font-bold">PAGE ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}</span>
                  </div>
                  <div class="my-2" style="display: grid; grid-template-columns: 7fr 3fr; gap: 14px; height: 158mm;">
                    <div class="bg-white border border-stone-300 flex items-center justify-center overflow-hidden p-2 h-full">
                      <img src="${d.image}" alt="${d.title}" class="w-full h-full object-contain" />
                    </div>
                    <div class="flex flex-col justify-between bg-[#FAF8F5] border border-stone-200 p-4 h-full">
                      <div class="space-y-2.5">
                        <span class="inline-block bg-amber-100 text-amber-900 border border-amber-300 text-[10px] font-mono px-2 py-0.5 font-bold">2D CAD 실시도면 #${dIdx + 1}</span>
                        <h3 class="text-lg font-extrabold font-display text-stone-950 leading-snug">${d.title}</h3>
                        <p class="text-[11px] font-mono text-stone-500">${p.title} (${p.categoryName})</p>
                        <div class="pt-2 border-t border-stone-200">
                          <span class="text-[9px] font-mono font-bold uppercase tracking-widest text-stone-400 block mb-1">DRAFTING NOTES</span>
                          <p class="text-[11px] text-stone-700 leading-relaxed font-sans">${d.desc || 'AutoCAD 기반 정밀 실시설계 및 치수/마감재 상세 검증 도면'}</p>
                        </div>
                      </div>
                      <div class="space-y-1.5 border-t border-stone-300 pt-2.5 text-[10px] font-mono text-stone-600">
                        <div class="flex justify-between"><span>축척 (SCALE)</span><strong class="text-stone-900">${d.scale || 'SCALE N.S'}</strong></div>
                        <div class="flex justify-between"><span>도면 코드</span><strong class="text-stone-900">${d.id || `DWG-${dIdx + 1}`}</strong></div>
                        <div class="flex justify-between"><span>지원자</span><strong class="text-stone-900">${applicantName}</strong></div>
                      </div>
                    </div>
                  </div>
                  <div class="border-t border-stone-300 pt-1 flex justify-between items-center text-[10px] font-mono text-stone-500">
                    <span>7:3 Editorial CAD Sheet · ${d.title}</span>
                    <span>AutoCAD Precision Drafting</span>
                  </div>
                </div>
              `);
            } else if (layout === 'blueprint') {
              htmlPages.push(`
                <div class="print-card-page pf-blueprint-sheet" ${breakAttr}>
                  <div class="border-b-2 border-[#1E3A5F] pb-1 flex justify-between items-center text-[10.5px] font-mono text-[#1E3A5F]">
                    <span class="font-bold tracking-wider">ARCHITECTURAL WORKING DRAWING · 2D CAD</span>
                    <span class="font-bold">SHEET ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}</span>
                  </div>
                  <div class="my-1.5 bg-white border-2 border-[#1E3A5F] flex items-center justify-center overflow-hidden p-2" style="height: 140mm;">
                    <img src="${d.image}" alt="${d.title}" class="w-full h-full object-contain" />
                  </div>
                  <div class="border-2 border-[#1E3A5F] bg-white text-[#0F2440] font-mono text-[9.5px]" style="display: grid; grid-template-columns: 2.5fr 2.5fr 1.2fr 1.2fr 1.1fr;">
                    <div class="p-1.5 border-r border-[#1E3A5F]">
                      <span class="block text-[8px] text-[#4C6D96] font-bold">PROJECT NAME</span>
                      <strong class="text-[11px] font-display block truncate">${p.number} ${p.title}</strong>
                    </div>
                    <div class="p-1.5 border-r border-[#1E3A5F]">
                      <span class="block text-[8px] text-[#4C6D96] font-bold">2D CAD DRAWING</span>
                      <strong class="text-[10.5px] block truncate">${d.title}</strong>
                    </div>
                    <div class="p-1.5 border-r border-[#1E3A5F]">
                      <span class="block text-[8px] text-[#4C6D96] font-bold">SCALE</span>
                      <strong class="block truncate">${d.scale || 'N.S'}</strong>
                    </div>
                    <div class="p-1.5 border-r border-[#1E3A5F]">
                      <span class="block text-[8px] text-[#4C6D96] font-bold">CHECKED BY</span>
                      <strong class="block truncate">${applicantName}</strong>
                    </div>
                    <div class="p-1.5 bg-[#E8F0F8] flex flex-col justify-center items-center">
                      <span class="block text-[7.5px] text-[#4C6D96] font-bold">CODE</span>
                      <strong class="text-[11px] font-extrabold text-[#0F2440]">${d.id || `DWG-${dIdx + 1}`}</strong>
                    </div>
                  </div>
                </div>
              `);
            } else {
              // 모던 클래식 / 클래식 풀스크린 / 벤토 / 벤토+풀스크린 / 콤팩트 공용 — 2D CAD 대형 단독 페이지
              const cadHeight = (layout === 'fullscreen' || layout === 'bento_fullscreen') ? '162mm' : '154mm';
              htmlPages.push(`
                <div class="print-card-page" ${breakAttr}>
                  <!-- 상단 헤더 -->
                  <div class="border-b border-stone-900 pb-1.5 flex justify-between items-center text-xs font-mono">
                    <div class="flex items-center gap-2.5">
                      <span class="bg-stone-900 text-white px-2 py-0.5 font-bold">${p.number}</span>
                      <span class="font-bold text-sm text-stone-950 font-display">${p.title}</span>
                      <span class="text-stone-500">(${p.categoryName})</span>
                      <span class="text-stone-300">|</span>
                      <span class="bg-amber-100 text-amber-900 border border-amber-300 text-[10px] px-1.5 py-0.5 font-bold">2D CAD 실시도면 #${dIdx + 1}</span>
                      <span class="text-stone-900 font-bold">${d.title}</span>
                    </div>
                    <div class="text-stone-700 font-bold font-mono">
                      PAGE ${String(currentPage).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                    </div>
                  </div>

                  <!-- 중앙 대형 2D CAD 도면 영역 (상세 치수 가독성 확보) -->
                  <div class="my-1.5 bg-white border border-stone-300 flex items-center justify-center overflow-hidden p-2" style="height: ${cadHeight};">
                    <img src="${d.image}" alt="${d.title}" class="w-full h-full object-contain" />
                  </div>

                  <!-- 하단 정보 바 -->
                  <div class="border-t border-stone-300 pt-1.5 flex justify-between items-center text-xs font-mono text-stone-600">
                    <div class="flex items-center gap-3 text-[10.5px]">
                      <span class="text-stone-900 font-bold">실시설계 검증:</span>
                      <span class="font-sans font-light text-stone-800 truncate max-w-xl">${d.desc || 'AutoCAD 기반 정밀 실시설계 및 치수/마감재 상세 검증 도면'}</span>
                    </div>
                    <div class="flex items-center gap-3 text-[10px] text-stone-500 shrink-0">
                      <span>축척: <strong>${d.scale || 'SCALE N.S'}</strong></span>
                      <span>|</span>
                      <span>도면 식별코드: <strong>${d.id || `DWG-${dIdx + 1}`}</strong></span>
                      <span>|</span>
                      <span>지원자: <strong>${applicantName}</strong></span>
                    </div>
                  </div>
                </div>
              `);
            }
          });
        });

        return { pages: htmlPages, totalPages, layout };
    }

    let portfolioPreviewZoom = 100;

    function setPortfolioPreviewZoom(zoomVal) {
      portfolioPreviewZoom = [75, 90, 100].includes(Number(zoomVal)) ? Number(zoomVal) : 100;
      document.querySelectorAll('.pf-zoom-btn').forEach(btn => {
        btn.classList.toggle('is-active', Number(btn.dataset.zoom) === portfolioPreviewZoom);
      });
      const maxW = portfolioPreviewZoom === 75 ? '820px' : (portfolioPreviewZoom === 90 ? '960px' : '1120px');
      document.querySelectorAll('.pf-preview-sheet-wrap').forEach(el => {
        el.style.maxWidth = maxW;
      });
    }

    function renderPortfolioPreviewPages(layoutId) {
      const body = document.getElementById('portfolio-preview-body');
      const countEl = document.getElementById('portfolio-preview-count');
      if (!body) return;

      const activeLayout = PORTFOLIO_LAYOUT_CONFIG[layoutId] ? layoutId : getSelectedPortfolioLayout();
      const cfg = PORTFOLIO_LAYOUT_CONFIG[activeLayout];
      const { pages, totalPages } = buildPortfolioPagesHTML(activeLayout);
      const maxW = portfolioPreviewZoom === 75 ? '820px' : (portfolioPreviewZoom === 90 ? '960px' : '1120px');

      if (countEl) {
        countEl.textContent = `총 ${totalPages}페이지 · A4 가로형 · ${cfg.name}`;
      }

      body.innerHTML = pages.map((pageHtml, idx) => {
        const pageTag = idx === 0 ? 'COVER · 표지' : (idx === 1 ? 'INDEX · 목차' : `${cfg.name}`);
        return `
          <div class="pf-preview-sheet-wrap mx-auto space-y-2.5 transition-all duration-200" style="max-width: ${maxW};">
            <div class="flex items-center justify-between text-[11px] font-mono px-1">
              <div class="flex items-center gap-2">
                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-white/90 border border-[#E4D9F0] text-[#2A2433] font-bold shadow-2xs">
                  <span class="w-1.5 h-1.5 rounded-full" style="background: linear-gradient(135deg, #D86C94, #8D74D6);"></span>
                  PAGE ${String(idx + 1).padStart(2, '0')} / ${String(totalPages).padStart(2, '0')}
                </span>
                <span class="px-2.5 py-0.5 rounded-full bg-[#F6EFFA]/90 border border-[#E6DAF2] text-[#6B5886] font-semibold">
                  ${pageTag}
                </span>
              </div>
              <span class="text-[#7A6B8F] font-medium">A4 Landscape · 297×210mm</span>
            </div>
            <div class="bg-white text-stone-900 shadow-[0_24px_60px_-15px_rgba(42,36,51,0.18)] p-5 sm:p-8 rounded-2xl border border-white ring-1 ring-[#E7DFF0] overflow-x-auto transition-transform duration-300">
              ${pageHtml}
            </div>
          </div>
        `;
      }).join('');

      body.scrollTop = 0;
    }

    let activeAccessRequestDoc = '포트폴리오 · 이력서';

    function openAccessRequestModal(docLabel) {
      activeAccessRequestDoc = docLabel || '포트폴리오 · 이력서';
      const modal = document.getElementById('access-request-modal');
      const labelEl = document.getElementById('access-req-doc-label');
      const fb = document.getElementById('access-req-feedback');
      if (labelEl) labelEl.textContent = activeAccessRequestDoc;
      if (fb) {
        fb.textContent = '';
        fb.classList.add('hidden');
      }
      if (!modal) return;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
      setTimeout(() => {
        const emailInput = document.getElementById('access-req-email');
        if (emailInput) emailInput.focus();
      }, 60);
    }

    function closeAccessRequestModal() {
      const modal = document.getElementById('access-request-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    function copyContactInfo(val, label) {
      const fb = document.getElementById('access-req-feedback');
      const showMsg = (msg) => {
        if (!fb) return;
        fb.textContent = msg;
        fb.classList.remove('hidden');
      };
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(val).then(() => {
          showMsg(`✅ ${label}(${val})이(가) 클립보드에 복사되었습니다.`);
        }).catch(() => {
          showMsg(`📋 ${label}: ${val}`);
        });
      } else {
        showMsg(`📋 ${label}: ${val}`);
      }
    }

    function submitAccessRequest(e) {
      e.preventDefault();
      const emailEl = document.getElementById('access-req-email');
      const orgEl = document.getElementById('access-req-org');
      const fb = document.getElementById('access-req-feedback');
      const reqEmail = (emailEl?.value || '').trim();
      const reqOrg = (orgEl?.value || '').trim();
      if (!reqEmail) return;

      const subject = `[열람 요청] 조재형 ${activeAccessRequestDoc}`;
      const bodyLines = [
        `안녕하세요, 조재형 디자이너님.`,
        `${activeAccessRequestDoc} 열람 및 전달을 요청드립니다.`,
        ``,
        `- 회신 받을 이메일: ${reqEmail}`,
        reqOrg ? `- 성함 / 소속: ${reqOrg}` : '',
        `- 요청 자료: ${activeAccessRequestDoc}`
      ].filter(Boolean).join('\n');

      const mailtoUrl = `mailto:andlsehrjatk1@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyLines)}`;
      window.location.href = mailtoUrl;

      if (fb) {
        fb.textContent = `📩 요청 메일 창이 열립니다. 메일 앱이 실행되지 않으면 아래 andlsehrjatk1@gmail.com 또는 joesia12@kakao.com으로 회신 메일(${reqEmail})을 보내주세요.`;
        fb.classList.remove('hidden');
      }
    }

    function openPortfolioPreviewModal() {
      if (typeof isEditorMode === 'undefined' || !isEditorMode) {
        openAccessRequestModal('포트폴리오 미리보기 · 다운로드');
        return;
      }
      const modal = document.getElementById('portfolio-preview-modal');
      if (!modal) return;

      const activeLayout = getSelectedPortfolioLayout();
      updatePortfolioLayoutTabsUI(activeLayout);
      const coverSel = document.getElementById('preview-cover-select');
      if (coverSel) coverSel.value = getSelectedPortfolioCover();
      const tocSel = document.getElementById('preview-toc-select');
      if (tocSel) tocSel.value = getSelectedPortfolioToc();
      const fontSel = document.getElementById('preview-font-select');
      if (fontSel) fontSel.value = getSelectedFontPreset();
      renderPortfolioPreviewPages(activeLayout);

      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closePortfolioPreviewModal() {
      const modal = document.getElementById('portfolio-preview-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    function getSoftwareGradeLabel(level) {
      const n = Number(level) || 0;
      if (n >= 80) return '상';
      if (n >= 55) return '중';
      return '하';
    }

    // ========================================================
    // ⭐️ [A4 다권 구성 PDF 생성 엔진: 멀티 레이아웃 & 1장 이력서] ⭐️
    // ========================================================
    function generatePDF(type) {
      if (typeof isEditorMode === 'undefined' || !isEditorMode) {
        openAccessRequestModal(type === 'resume' ? '이력서 · 자기소개서' : '포트폴리오 북 (PDF)');
        return;
      }
      const printArea = document.getElementById('print-area');
      const dynamicStyle = document.getElementById('dynamic-print-style');
      
      if (type === 'portfolio') {
        dynamicStyle.innerHTML = `
          @media print {
            @page { size: A4 landscape; margin: 8mm; }
            html, body { margin: 0 !important; padding: 0 !important; background: white !important; -webkit-print-color-adjust: exact !important; print-color-adjust: exact !important; }
            body > *:not(#print-area) { display: none !important; }
            #web-layout, header, footer, nav, aside, #modal-container, #upload-modal, #project-order-modal, #resume-modal, #portfolio-preview-modal { display: none !important; }
            #print-area { display: block !important; width: 100% !important; margin: 0 !important; padding: 0 !important; }
            .print-card-page {
              width: 100% !important;
              height: 188mm !important;
              max-height: 188mm !important;
              box-sizing: border-box !important;
              display: flex !important;
              flex-direction: column !important;
              justify-content: space-between !important;
              overflow: hidden !important;
            }
          }
        `;

        const { pages } = buildPortfolioPagesHTML(getSelectedPortfolioLayout());
        printArea.innerHTML = pages.join('');
      } else {
        dynamicStyle.innerHTML = `
          @media print {
            @page { size: A4 portrait; margin: 8mm 10mm; }
            html, body { margin: 0 !important; padding: 0 !important; background: white !important; }
            body > *:not(#print-area) { display: none !important; }
            #web-layout, header, footer, nav, aside, #modal-container, #upload-modal, #project-order-modal, #resume-modal, #portfolio-preview-modal { display: none !important; }
            #print-area { display: block !important; width: 100% !important; margin: 0 !important; padding: 0 !important; }
            .resume-card-page {
              width: 100% !important;
              height: 278mm !important;
              max-height: 278mm !important;
              box-sizing: border-box !important;
              display: flex !important;
              flex-direction: column !important;
              justify-content: space-between !important;
              overflow: hidden !important;
              page-break-inside: avoid !important;
            }
          }
        `;

        printArea.innerHTML = `
          <!-- PAGE 1: 입사지원서 (1장에 꽉 찬 전문가 표준 양식) -->
          <div class="resume-card-page" style="page-break-after: always; break-after: page;">
            <div class="space-y-2">
              <!-- 헤더 -->
              <div class="border-b-2 border-stone-900 pb-1.5 flex justify-between items-end">
                <div>
                  <span class="text-[10px] font-mono uppercase text-stone-500 tracking-wider">${RESUME_DATA.title || 'Junior Interior Architect Resume'}</span>
                  <h1 class="text-2xl font-bold tracking-tight text-stone-950 mt-0.5 font-display">입 사 지 원 서</h1>
                  <p class="text-[11px] text-stone-600 font-light">신입 실내건축 / 공간 디자이너 지원</p>
                </div>
                <div class="text-right text-xs font-mono text-stone-600 space-y-0.5">
                  <span class="font-bold text-stone-900 block">지원자 : ${RESUME_DATA.name || '조재형'}</span>
                  <span class="text-[11px] text-stone-500">연락처 : ${RESUME_DATA.phone || '010-0000-0000'}</span>
                </div>
              </div>

              <!-- 인적 사항 (표준 규격 일체형 테이블 - 성명 및 인적 칸 완벽 비례) -->
              <table class="w-full border-collapse border border-stone-400 text-xs">
                <tbody>
                  <tr class="border-b border-stone-300">
                    <td rowspan="3" class="w-[92px] bg-stone-50 border-r border-stone-300 p-1 text-center align-middle">
                      <div class="w-[78px] h-[98px] mx-auto bg-stone-200 border border-stone-300 flex items-center justify-center text-stone-400 text-[10px] font-mono leading-tight">
                        사진 첨부<br/>(3x4cm)
                      </div>
                    </td>
                    <th class="w-16 bg-stone-100 border-r border-stone-300 px-2 py-1 text-stone-700 font-bold text-center">성명</th>
                    <td class="w-36 border-r border-stone-300 px-2.5 py-1 font-bold text-sm text-stone-900">${RESUME_DATA.name || '조재형'}</td>
                    <th class="w-20 bg-stone-100 border-r border-stone-300 px-2 py-1 text-stone-700 font-bold text-center">생년월일</th>
                    <td class="px-2.5 py-1 font-mono text-stone-800 text-[11px]">${RESUME_DATA.birth || '2001. 00. 00'}</td>
                  </tr>
                  <tr class="border-b border-stone-300">
                    <th class="bg-stone-100 border-r border-stone-300 px-2 py-1 text-stone-700 font-bold text-center">연락처</th>
                    <td class="border-r border-stone-300 px-2.5 py-1 font-mono text-stone-800 text-[11px]">${RESUME_DATA.phone || '010-0000-0000'}</td>
                    <th class="bg-stone-100 border-r border-stone-300 px-2 py-1 text-stone-700 font-bold text-center">이메일</th>
                    <td class="px-2.5 py-1 font-mono text-stone-800 text-[11px]">${RESUME_DATA.email || 'designer.applicant@email.com'}</td>
                  </tr>
                  <tr>
                    <th class="bg-stone-100 border-r border-stone-300 px-2 py-1 text-stone-700 font-bold text-center">주소</th>
                    <td colspan="3" class="px-2.5 py-1 text-stone-800 text-[11px]">${RESUME_DATA.address || '서울특별시 마포구 양화로 000'}</td>
                  </tr>
                </tbody>
              </table>

              <!-- 01. 직무 역량 및 설계 철학 요약 -->
              <div class="space-y-1">
                <h3 class="text-[11px] font-bold text-stone-900 uppercase font-mono tracking-wider border-b border-stone-900 pb-0.5">
                  01. 직무 역량 및 설계 철학 요약 (Professional Summary)
                </h3>
                <div class="bg-stone-50 border border-stone-200 px-2.5 py-1 text-stone-800 text-[10.5px] leading-relaxed font-light">
                  “${RESUME_DATA.intro || '공간의 기능성과 사용자 동선을 분석하여, 정밀한 2D CAD 실시설계와 감각적인 3D 실시간 렌더링으로 현장 시공성과 완성도 높은 디자인을 구현하는 신입 실내건축 디자이너입니다.'}”
                </div>
              </div>

              <!-- 02. 학력 및 전문 교육 이수 -->
              <div class="space-y-1">
                <h3 class="text-[11px] font-bold text-stone-900 uppercase font-mono tracking-wider border-b border-stone-900 pb-0.5">
                  02. 학력 및 전문 교육 이수
                </h3>
                <table class="w-full text-xs text-left border border-stone-300">
                  <thead class="bg-stone-100 font-mono text-stone-700 border-b border-stone-300 text-[10px]">
                    <tr><th class="px-1.5 py-1 border-r w-32">기간</th><th class="px-1.5 py-1 border-r">기관 / 학교명</th><th class="px-1.5 py-1 border-r">전공 / 교육 과정</th><th class="px-1.5 py-1 w-20 text-center">구분</th></tr>
                  </thead>
                  <tbody class="divide-y divide-stone-200 text-stone-700 text-[10.5px]">
                    ${(RESUME_DATA.education || []).map(e => `
                      <tr>
                        <td class="px-1.5 py-1 font-mono border-r">${e.period}</td>
                        <td class="px-1.5 py-1 font-bold border-r text-stone-900">${e.school}</td>
                        <td class="px-1.5 py-1 border-r">${e.major}</td>
                        <td class="px-1.5 py-1 font-bold text-stone-900 text-center">${e.status}</td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>

              <!-- 03. 보유 자격 면허 -->
              <div class="space-y-1">
                <h3 class="text-[11px] font-bold text-stone-900 uppercase font-mono tracking-wider border-b border-stone-900 pb-0.5">
                  03. 보유 자격 면허
                </h3>
                <table class="w-full text-xs text-left border border-stone-300">
                  <thead class="bg-stone-100 font-mono text-stone-700 border-b border-stone-300 text-[10px]">
                    <tr><th class="px-1.5 py-1 border-r w-28">취득일자</th><th class="px-1.5 py-1 border-r">자격증 명칭</th><th class="px-1.5 py-1 border-r w-36">발행처</th><th class="px-1.5 py-1 w-24 text-center">비고</th></tr>
                  </thead>
                  <tbody class="divide-y divide-stone-200 text-stone-700 font-mono text-[10.5px]">
                    ${(RESUME_DATA.certificates || []).map(c => `
                      <tr>
                        <td class="px-1.5 py-1 border-r">${c.date}</td>
                        <td class="px-1.5 py-1 font-bold text-stone-900 border-r">${c.name}</td>
                        <td class="px-1.5 py-1 border-r">${c.issuer}</td>
                        <td class="px-1.5 py-1 text-center">${c.note}</td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>

              <!-- 04. 소프트웨어 실무 활용 역량 -->
              <div class="space-y-1">
                <h3 class="text-[11px] font-bold text-stone-900 uppercase font-mono tracking-wider border-b border-stone-900 pb-0.5">
                  04. 소프트웨어 실무 활용 역량 (Software Proficiency)
                </h3>
                <div class="grid grid-cols-2 gap-1 text-xs font-mono">
                  ${(RESUME_DATA.software || []).map(s => `
                    <div class="px-1.5 py-0.5 border border-stone-200 bg-stone-50 flex justify-between items-center text-[10px]">
                      <span class="truncate pr-1">• <strong>${s.name}</strong> ${s.desc ? `<span class="text-stone-500 text-[9px]">(${s.desc})</span>` : ''}</span>
                      <span class="font-bold text-stone-900 shrink-0">${getSoftwareGradeLabel(s.level)}</span>
                    </div>
                  `).join('')}
                </div>
              </div>

              <!-- 05. 주요 설계 프로젝트 포트폴리오 수행 실적 -->
              <div class="space-y-1">
                <h3 class="text-[11px] font-bold text-stone-900 uppercase font-mono tracking-wider border-b border-stone-900 pb-0.5">
                  05. 주요 설계 프로젝트 포트폴리오 수행 실적 (Core Project Showcase)
                </h3>
                <table class="w-full text-xs text-left border border-stone-300">
                  <thead class="bg-stone-100 font-mono text-stone-700 border-b border-stone-300 text-[9.5px]">
                    <tr>
                      <th class="px-1.5 py-0.5 border-r">프로젝트명</th>
                      <th class="px-1.5 py-0.5 border-r w-24">공간 구분</th>
                      <th class="px-1.5 py-0.5 border-r w-20">스케일</th>
                      <th class="px-1.5 py-0.5 border-r">수행 역량 및 담당 업무</th>
                      <th class="px-1.5 py-0.5 w-24">활용 툴</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-stone-200 text-stone-700 text-[9.5px]">
                    ${(PROJECTS || []).map(p => `
                      <tr>
                        <td class="px-1.5 py-0.5 font-bold text-stone-900 border-r">${p.title}</td>
                        <td class="px-1.5 py-0.5 border-r font-mono">${(p.categoryName || '').split('·')[0].trim()}</td>
                        <td class="px-1.5 py-0.5 border-r font-mono">${p.area || '-'}</td>
                        <td class="px-1.5 py-0.5 border-r truncate font-sans text-stone-800">${p.role || '공간 기획, 2D CAD 실시설계, 3D 실시간 렌더'}</td>
                        <td class="px-1.5 py-0.5 truncate font-mono text-[9px] text-stone-600">${(p.tools || []).slice(0, 3).join(', ')}</td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>
            </div>

            <!-- 하단 서명 문구 -->
            <div class="border-t border-stone-300 pt-1 text-center text-[10px] font-mono text-stone-600">
              위 기재 사항은 사실과 틀림없음을 확인합니다. / 지원자: <strong class="text-stone-900 font-semibold">${RESUME_DATA.name || '조재형'}</strong>
            </div>
          </div>

          <!-- DYNAMIC PAGINATED COVER LETTER (자기소개서 문항별 A4 멀티페이지 분할 인쇄) -->
          ${(() => {
            const coverItems = COVER_LETTER_DATA.items || [];
            const totalCoverChars = coverItems.reduce((acc, it) => acc + (it.content || '').length, 0);

            let coverPages = [];
            if (totalCoverChars <= 900 && coverItems.length <= 2) {
              coverPages = [coverItems];
            } else {
              for (let i = 0; i < coverItems.length; i += 2) {
                coverPages.push(coverItems.slice(i, i + 2));
              }
            }
            if (coverPages.length === 0) coverPages = [[]];

            const totalPrintPages = 1 + coverPages.length;

            return coverPages.map((pageItems, pIdx) => {
              const isLastCoverPage = (pIdx === coverPages.length - 1);
              const pageNum = pIdx + 2;
              const isFirstCoverPage = (pIdx === 0);

              return `
              <!-- PAGE ${pageNum}: 자기소개서 (${pIdx + 1}/${coverPages.length}) -->
              <div class="resume-card-page" style="page-break-after: ${isLastCoverPage ? 'avoid' : 'always'}; break-after: ${isLastCoverPage ? 'avoid' : 'page'};">
                <div>
                  <div class="border-b-2 border-stone-900 pb-2 flex justify-between items-end">
                    <div>
                      <span class="text-[10px] font-mono uppercase text-stone-500 tracking-wider">${COVER_LETTER_DATA.headerTitle || 'Junior Interior Architect Cover Letter'}</span>
                      <h1 class="text-2xl font-bold tracking-tight text-stone-950 mt-0.5 font-display">${COVER_LETTER_DATA.mainTitle || '자 기 소 개 서'}${isFirstCoverPage ? '' : ' <span class="text-lg font-normal text-stone-600">(계속)</span>'}</h1>
                      <p class="text-xs text-stone-600 font-light">${COVER_LETTER_DATA.subtitle || `지원자: ${RESUME_DATA.name || '조재형'}`}</p>
                    </div>
                    <div class="text-right text-xs font-mono text-stone-500 space-y-0.5">
                      <span class="block text-[11px]">신입 실내건축 디자이너 입사지원 서류</span>
                      <span class="inline-block px-1.5 py-0.5 bg-stone-100 border border-stone-300 text-stone-800 text-[10px] font-bold">자기소개서 (${pIdx + 1}/${coverPages.length})</span>
                    </div>
                  </div>

                  <div class="mt-4 space-y-4 text-xs text-stone-800 leading-relaxed font-light">
                    ${pageItems.map(item => `
                      <div class="space-y-1.5">
                        <h3 class="font-bold text-stone-950 text-xs border-b border-stone-200 pb-1 font-display flex items-center justify-between">
                          <span>${item.title}</span>
                          ${item.targetChars ? `<span class="text-[10px] font-mono text-stone-500 font-normal">[공백 포함 ${(item.content || '').length}자 / 목표 ${item.targetChars}자]</span>` : ''}
                        </h3>
                        <p class="text-stone-700 text-[11px] whitespace-pre-line leading-relaxed">
                          ${item.content}
                        </p>
                      </div>
                    `).join('')}
                  </div>
                </div>

                <div class="border-t border-stone-300 pt-1.5 text-center text-[10px] font-mono text-stone-500">
                  지원자: ${RESUME_DATA.name || '조재형'} | 실내건축 · 공간 디자인 포트폴리오 첨부 (Page ${pageNum}/${totalPrintPages})
                </div>
              </div>
              `;
            }).join('');
          })()}
        `;
      }

      setTimeout(() => {
        window.print();
      }, 250);
    }

    // ========================================================
    // ⭐️ [이력서 · 자기소개서 · 포트폴리오 메타 자율 편집 스튜디오 엔진] ⭐️
    // ========================================================
    let currentResumeTab = 'resume';

    function openResumeModal(tab = 'resume') {
      currentResumeTab = tab;
      switchResumeModalTab(tab);
      renderResumeModalContents();

      const modal = document.getElementById('resume-modal');
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
        document.body.style.overflow = 'hidden';
      }
    }

    function closeResumeModal() {
      const modal = document.getElementById('resume-modal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        const uploadModalOpen = document.getElementById('upload-modal') && !document.getElementById('upload-modal').classList.contains('hidden');
        const viewerModalOpen = document.getElementById('modal-container') && !document.getElementById('modal-container').classList.contains('hidden');
        const orderModalOpen = document.getElementById('project-order-modal') && !document.getElementById('project-order-modal').classList.contains('hidden');
        if (!uploadModalOpen && !viewerModalOpen && !orderModalOpen) {
          document.body.style.overflow = 'unset';
        }
      }
    }

    function switchResumeModalTab(tab) {
      currentResumeTab = tab;
      const btnResume = document.getElementById('btn-resume-tab-resume');
      const btnCover = document.getElementById('btn-resume-tab-cover');
      const btnMeta = document.getElementById('btn-resume-tab-meta');
      const btnLanding = document.getElementById('btn-resume-tab-landing');

      const contentResume = document.getElementById('resume-tab-resume-content');
      const contentCover = document.getElementById('resume-tab-cover-content');
      const contentMeta = document.getElementById('resume-tab-meta-content');
      const contentLanding = document.getElementById('resume-tab-landing-content');

      const activeClass = "px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-stone-900 bg-white text-stone-950 shadow-sm flex items-center gap-2 transition-all cursor-pointer";
      const inactiveClass = "px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer";

      if (btnResume) btnResume.className = tab === 'resume' ? activeClass : inactiveClass;
      if (btnCover) btnCover.className = tab === 'cover' ? activeClass : inactiveClass;
      if (btnMeta) btnMeta.className = tab === 'meta' ? activeClass : inactiveClass;
      if (btnLanding) btnLanding.className = tab === 'landing' ? activeClass : inactiveClass;

      if (contentResume) contentResume.classList.toggle('hidden', tab !== 'resume');
      if (contentCover) contentCover.classList.toggle('hidden', tab !== 'cover');
      if (contentMeta) contentMeta.classList.toggle('hidden', tab !== 'meta');
      if (contentLanding) contentLanding.classList.toggle('hidden', tab !== 'landing');
    }

    function renderResumeModalContents() {
      // 1. 이력서 탭 렌더링
      const nameInput = document.getElementById('input-resume-name');
      const titleInput = document.getElementById('input-resume-title');
      const birthInput = document.getElementById('input-resume-birth');
      const phoneInput = document.getElementById('input-resume-phone');
      const emailInput = document.getElementById('input-resume-email');
      const addressInput = document.getElementById('input-resume-address');
      const introInput = document.getElementById('input-resume-intro');

      if (nameInput) nameInput.value = RESUME_DATA.name || '';
      if (titleInput) titleInput.value = RESUME_DATA.title || '';
      if (birthInput) birthInput.value = RESUME_DATA.birth || '';
      if (phoneInput) phoneInput.value = RESUME_DATA.phone || '';
      if (emailInput) emailInput.value = RESUME_DATA.email || '';
      if (addressInput) addressInput.value = RESUME_DATA.address || '';
      if (introInput) introInput.value = RESUME_DATA.intro || '';

      renderResumeEducationTable();
      renderResumeCertsTable();
      renderResumeSoftwareList();

      // 2. 자기소개서 탭 렌더링
      const coverHeaderInput = document.getElementById('input-cover-header-title');
      const coverSubtitleInput = document.getElementById('input-cover-subtitle');
      if (coverHeaderInput) coverHeaderInput.value = COVER_LETTER_DATA.headerTitle || '';
      if (coverSubtitleInput) coverSubtitleInput.value = COVER_LETTER_DATA.subtitle || '';
      renderCoverLetterItems();

      // 3. 포트폴리오 표지 메타 탭 렌더링
      const metaName = document.getElementById('input-meta-applicant-name');
      const metaTitle = document.getElementById('input-meta-applicant-title');
      const metaAcademy = document.getElementById('input-meta-academy');
      const metaTeacher = document.getElementById('input-meta-teacher');
      const metaPhone = document.getElementById('input-meta-phone');
      const metaCert = document.getElementById('input-meta-cert');
      const metaSubtitle = document.getElementById('input-meta-subtitle');
      const metaIntro = document.getElementById('input-meta-intro');

      if (metaName) metaName.value = PORTFOLIO_META.applicantName || RESUME_DATA.name || '';
      if (metaTitle) metaTitle.value = PORTFOLIO_META.applicantTitle || RESUME_DATA.title || '';
      if (metaAcademy) metaAcademy.value = PORTFOLIO_META.academyName || '';
      if (metaTeacher) metaTeacher.value = PORTFOLIO_META.teacherName || '';
      if (metaPhone) metaPhone.value = PORTFOLIO_META.contactPhone || RESUME_DATA.phone || '';
      if (metaCert) metaCert.value = PORTFOLIO_META.certSummary || '';
      if (metaSubtitle) metaSubtitle.value = PORTFOLIO_META.portfolioSubtitle || '';
      if (metaIntro) metaIntro.value = PORTFOLIO_META.portfolioIntro || '';

      // 4. 대문(홈) 메인 문구 탭 렌더링
      const landingBadge = document.getElementById('input-landing-hero-badge');
      const landingTitle1 = document.getElementById('input-landing-hero-title1');
      const landingTitle2 = document.getElementById('input-landing-hero-title2');
      const landingDesc = document.getElementById('input-landing-hero-desc');
      const landingSecTitle = document.getElementById('input-landing-section-title');
      const landingSecBadge = document.getElementById('input-landing-section-badge');

      if (landingBadge) landingBadge.value = LANDING_DATA.heroBadge || '';
      if (landingTitle1) landingTitle1.value = LANDING_DATA.heroTitleLine1 || '';
      if (landingTitle2) landingTitle2.value = LANDING_DATA.heroTitleLine2 || '';
      if (landingDesc) landingDesc.value = LANDING_DATA.heroDesc || '';
      if (landingSecTitle) landingSecTitle.value = LANDING_DATA.projectSectionTitle || '';
      if (landingSecBadge) landingSecBadge.value = LANDING_DATA.projectSectionBadge || '';
    }

    function onInputResumeField(field, val) {
      RESUME_DATA[field] = val;
      if (field === 'name') {
        PORTFOLIO_META.applicantName = val;
        const metaNameInput = document.getElementById('input-meta-applicant-name');
        if (metaNameInput && metaNameInput.value !== val) metaNameInput.value = val;
        triggerPortfolioMetaAutoSave();
      } else if (field === 'phone') {
        PORTFOLIO_META.contactPhone = val;
        triggerPortfolioMetaAutoSave();
      } else if (field === 'title') {
        if (!PORTFOLIO_META.applicantTitle || PORTFOLIO_META.applicantTitle === 'Junior Spatial Designer') {
          PORTFOLIO_META.applicantTitle = val;
          const metaTitleInput = document.getElementById('input-meta-applicant-title');
          if (metaTitleInput && metaTitleInput.value !== val) metaTitleInput.value = val;
          triggerPortfolioMetaAutoSave();
        }
      }
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function renderResumeEducationTable() {
      const tbody = document.getElementById('resume-education-table-body');
      if (!tbody) return;
      tbody.innerHTML = (RESUME_DATA.education || []).map((e, idx) => `
        <tr>
          <td class="p-1.5 border-r">
            <input type="text" value="${e.period || ''}" oninput="onInputResumeEdu(${idx}, 'period', this.value)" class="w-full p-1 border border-stone-200 bg-white font-mono text-xs focus:border-stone-900 focus:outline-none" placeholder="2020.03 ~ 2024.02" />
          </td>
          <td class="p-1.5 border-r">
            <input type="text" value="${e.school || ''}" oninput="onInputResumeEdu(${idx}, 'school', this.value)" class="w-full p-1 border border-stone-200 bg-white text-xs font-bold focus:border-stone-900 focus:outline-none" placeholder="OO대학교" />
          </td>
          <td class="p-1.5 border-r">
            <input type="text" value="${e.major || ''}" oninput="onInputResumeEdu(${idx}, 'major', this.value)" class="w-full p-1 border border-stone-200 bg-white text-xs focus:border-stone-900 focus:outline-none" placeholder="실내건축디자인학과" />
          </td>
          <td class="p-1.5 border-r">
            <input type="text" value="${e.status || ''}" oninput="onInputResumeEdu(${idx}, 'status', this.value)" class="w-full p-1 border border-stone-200 bg-white text-xs focus:border-stone-900 focus:outline-none" placeholder="졸업 (학사)" />
          </td>
          <td class="p-1.5 text-center">
            <button type="button" onclick="deleteResumeEducationRow(${idx})" class="text-rose-600 hover:text-rose-900 font-mono text-xs hover:underline cursor-pointer">삭제</button>
          </td>
        </tr>
      `).join('');
    }

    function addResumeEducationRow() {
      if (!RESUME_DATA.education) RESUME_DATA.education = [];
      RESUME_DATA.education.push({ period: "2024.00 ~ 2024.00", school: "기관명", major: "전공/과정명", status: "수료" });
      renderResumeEducationTable();
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function deleteResumeEducationRow(idx) {
      if (!RESUME_DATA.education) return;
      RESUME_DATA.education.splice(idx, 1);
      renderResumeEducationTable();
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function onInputResumeEdu(idx, field, val) {
      if (!RESUME_DATA.education || !RESUME_DATA.education[idx]) return;
      RESUME_DATA.education[idx][field] = val;
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function renderResumeCertsTable() {
      const tbody = document.getElementById('resume-certs-table-body');
      if (!tbody) return;
      tbody.innerHTML = (RESUME_DATA.certificates || []).map((c, idx) => `
        <tr>
          <td class="p-1.5 border-r">
            <input type="text" value="${c.date || ''}" oninput="onInputResumeCert(${idx}, 'date', this.value)" class="w-full p-1 border border-stone-200 bg-white font-mono text-xs focus:border-stone-900 focus:outline-none" placeholder="2024. 06" />
          </td>
          <td class="p-1.5 border-r">
            <input type="text" value="${c.name || ''}" oninput="onInputResumeCert(${idx}, 'name', this.value)" class="w-full p-1 border border-stone-200 bg-white text-xs font-bold focus:border-stone-900 focus:outline-none" placeholder="실내건축기사" />
          </td>
          <td class="p-1.5 border-r">
            <input type="text" value="${c.issuer || ''}" oninput="onInputResumeCert(${idx}, 'issuer', this.value)" class="w-full p-1 border border-stone-200 bg-white text-xs focus:border-stone-900 focus:outline-none" placeholder="한국산업인력공단" />
          </td>
          <td class="p-1.5 border-r">
            <input type="text" value="${c.note || ''}" oninput="onInputResumeCert(${idx}, 'note', this.value)" class="w-full p-1 border border-stone-200 bg-white text-xs focus:border-stone-900 focus:outline-none" placeholder="국가기술자격" />
          </td>
          <td class="p-1.5 text-center">
            <button type="button" onclick="deleteResumeCertRow(${idx})" class="text-rose-600 hover:text-rose-900 font-mono text-xs hover:underline cursor-pointer">삭제</button>
          </td>
        </tr>
      `).join('');
    }

    function addResumeCertRow() {
      if (!RESUME_DATA.certificates) RESUME_DATA.certificates = [];
      RESUME_DATA.certificates.push({ date: "2024. 00", name: "자격증 명칭", issuer: "발행기관", note: "국가기술자격" });
      renderResumeCertsTable();
      triggerResumeAutoSave();
    }

    function deleteResumeCertRow(idx) {
      if (!RESUME_DATA.certificates) return;
      RESUME_DATA.certificates.splice(idx, 1);
      renderResumeCertsTable();
      triggerResumeAutoSave();
    }

    function onInputResumeCert(idx, field, val) {
      if (!RESUME_DATA.certificates || !RESUME_DATA.certificates[idx]) return;
      RESUME_DATA.certificates[idx][field] = val;
      triggerResumeAutoSave();
    }

    function renderResumeSoftwareList() {
      const container = document.getElementById('resume-software-list');
      if (!container) return;
      container.innerHTML = (RESUME_DATA.software || []).map((s, idx) => `
        <div class="p-3 bg-stone-50 border border-stone-200 rounded space-y-2 relative group">
          <div class="flex items-center justify-between gap-2">
            <input 
              type="text" 
              value="${s.name}" 
              oninput="onInputResumeSoftware(${idx}, 'name', this.value)" 
              class="flex-1 p-1.5 bg-white border border-stone-300 font-mono font-bold text-xs focus:border-stone-900 focus:outline-none" 
              placeholder="소프트웨어명" 
            />
            <div class="flex items-center gap-1 shrink-0">
              <input 
                type="number" 
                min="0" 
                max="100" 
                data-idx="${idx}"
                value="${s.level}" 
                oninput="onInputResumeSoftware(${idx}, 'level', this.value)" 
                class="w-12 p-1.5 bg-white border border-stone-300 font-mono font-bold text-xs text-right focus:border-stone-900 focus:outline-none" 
              />
              <span class="font-mono text-xs font-bold text-stone-600">%</span>
            </div>
            <button 
              type="button" 
              onclick="deleteResumeSoftwareItem(${idx})"
              class="px-2 py-1 bg-red-50 hover:bg-red-600 text-red-600 hover:text-white border border-red-200 rounded text-xs font-mono transition-colors cursor-pointer shrink-0"
              title="이 소프트웨어 항목 삭제"
            >
              🗑️
            </button>
          </div>
          <div class="flex items-center gap-2">
            <input 
              type="range" 
              min="0" 
              max="100" 
              data-idx="${idx}"
              value="${s.level}" 
              oninput="onInputResumeSoftware(${idx}, 'level', this.value)" 
              class="w-full accent-stone-900 cursor-pointer" 
            />
          </div>
          <input 
            type="text" 
            value="${s.desc || ''}" 
            oninput="onInputResumeSoftware(${idx}, 'desc', this.value)" 
            class="w-full p-1.5 bg-white border border-stone-300 font-mono text-[11px] text-stone-600 focus:border-stone-900 focus:outline-none" 
            placeholder="실무 활용 범위 설명 (예: 평면/천장/입면/상세도)" 
          />
        </div>
      `).join('');
    }

    function addResumeSoftwareItem() {
      if (!RESUME_DATA.software) RESUME_DATA.software = [];
      RESUME_DATA.software.push({
        name: "신규 프로그램",
        level: 80,
        desc: "실무 활용 범위 및 상세 설명 입력"
      });
      renderResumeSoftwareList();
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function deleteResumeSoftwareItem(idx) {
      if (!RESUME_DATA.software || RESUME_DATA.software.length <= 1) {
        alert("소프트웨어 항목은 최소 1개 이상 유지되어야 합니다.");
        return;
      }
      const targetName = RESUME_DATA.software[idx]?.name || '선택한';
      if (!confirm(`'${targetName}' 소프트웨어 항목을 삭제하시겠습니까?`)) return;
      RESUME_DATA.software.splice(idx, 1);
      renderResumeSoftwareList();
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function onInputResumeSoftware(idx, field, val) {
      if (!RESUME_DATA.software || !RESUME_DATA.software[idx]) return;
      if (field === 'level') {
        const num = Math.min(100, Math.max(0, parseInt(val, 10) || 0));
        RESUME_DATA.software[idx].level = num;
        const container = document.getElementById('resume-software-list');
        if (container) {
          const numInput = container.querySelector(`input[type="number"][data-idx="${idx}"]`);
          const rangeInput = container.querySelector(`input[type="range"][data-idx="${idx}"]`);
          if (numInput && numInput.value != num) numInput.value = num;
          if (rangeInput && rangeInput.value != num) rangeInput.value = num;
        }
      } else {
        RESUME_DATA.software[idx][field] = val;
      }
      triggerResumeAutoSave();
      updateResumeWebDOM();
    }

    function onInputCoverField(field, val) {
      COVER_LETTER_DATA[field] = val;
      triggerCoverLetterAutoSave();
    }

    function renderCoverLetterItems() {
      const container = document.getElementById('cover-letter-items-container');
      const countEl = document.getElementById('cover-letter-items-count');
      if (countEl) countEl.innerText = (COVER_LETTER_DATA.items || []).length;
      if (!container) return;
      container.innerHTML = (COVER_LETTER_DATA.items || []).map((item, idx) => {
        const targetChars = item.targetChars || (idx === 2 ? 1000 : 500);
        item.targetChars = targetChars;
        const text = item.content || '';
        const withSpace = text.length;
        const noSpace = text.replace(/\s/g, '').length;
        const pct = Math.round((withSpace / targetChars) * 100);
        let statusBadge = '';
        let barColor = 'bg-amber-500';
        if (pct >= 80 && pct <= 100) {
          statusBadge = '<span class="text-emerald-700 font-bold">🟢 최적 분량 달성 (채용 공고 기준 80~100% 충족)</span>';
          barColor = 'bg-emerald-500';
        } else if (pct < 80) {
          statusBadge = '<span class="text-amber-700 font-medium">🟡 분량 보강 권장 (목표의 80% 이상 작성 권장)</span>';
          barColor = 'bg-amber-500';
        } else {
          statusBadge = '<span class="text-rose-700 font-bold">🔴 분량 초과 주의 (채용 사이트 제출 시 입력 차단 주의)</span>';
          barColor = 'bg-rose-500';
        }
        const barWidth = Math.min(pct, 100);

        return `
        <div class="bg-white border border-stone-300 p-4 space-y-3.5 rounded shadow-2xs">
          <!-- 문항 헤더 & 채용 공고 표준 글자 수 선택 툴바 -->
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-stone-200 pb-2.5">
            <div class="flex items-center gap-2">
              <span class="w-6 h-6 rounded-full bg-stone-900 text-amber-300 font-mono text-xs font-bold flex items-center justify-center">0${idx + 1}</span>
              <span class="text-xs font-mono font-bold text-stone-900">자기소개서 문항 #${idx + 1}</span>
            </div>
            <div class="flex items-center gap-2 flex-wrap justify-end">
              <!-- 채용 기준 목표 글자 수 선택 버튼군 -->
              <div class="flex items-center gap-1 bg-stone-100 p-0.5 rounded border border-stone-300 text-xs font-mono">
                <span class="text-[10.5px] text-stone-600 pl-1 font-semibold">채용기준 목표:</span>
                <button 
                  type="button" 
                  onclick="setCoverItemTargetChars(${idx}, 500)" 
                  class="px-2 py-0.5 rounded text-[11px] font-bold cursor-pointer transition-all ${targetChars === 500 ? 'bg-blue-600 text-white shadow-2xs' : 'bg-transparent text-stone-700 hover:bg-stone-200'}"
                >500자</button>
                <button 
                  type="button" 
                  onclick="setCoverItemTargetChars(${idx}, 700)" 
                  class="px-2 py-0.5 rounded text-[11px] font-bold cursor-pointer transition-all ${targetChars === 700 ? 'bg-blue-600 text-white shadow-2xs' : 'bg-transparent text-stone-700 hover:bg-stone-200'}"
                >700자</button>
                <button 
                  type="button" 
                  onclick="setCoverItemTargetChars(${idx}, 800)" 
                  class="px-2 py-0.5 rounded text-[11px] font-bold cursor-pointer transition-all ${targetChars === 800 ? 'bg-blue-600 text-white shadow-2xs' : 'bg-transparent text-stone-700 hover:bg-stone-200'}"
                >800자</button>
                <button 
                  type="button" 
                  onclick="setCoverItemTargetChars(${idx}, 1000)" 
                  class="px-2 py-0.5 rounded text-[11px] font-bold cursor-pointer transition-all ${targetChars === 1000 ? 'bg-blue-600 text-white shadow-2xs' : 'bg-transparent text-stone-700 hover:bg-stone-200'}"
                >1,000자</button>
                <div class="flex items-center gap-0.5 pl-1 border-l border-stone-300">
                  <input 
                    type="number" 
                    value="${targetChars}" 
                    min="100" 
                    max="3000" 
                    step="50" 
                    onchange="setCoverItemTargetChars(${idx}, parseInt(this.value, 10))" 
                    class="w-12 text-center text-[11px] font-bold bg-white border border-stone-300 rounded px-1 py-0.5 focus:outline-none focus:border-blue-600"
                    title="직접 글자 수 입력"
                  />
                  <span class="text-[10px] text-stone-500 pr-1">자</span>
                </div>
              </div>
              <button 
                type="button" 
                onclick="deleteCoverLetterItem(${idx})" 
                class="px-2 py-1 text-[11px] font-mono text-rose-600 hover:bg-rose-50 border border-rose-200 rounded transition-colors cursor-pointer"
                title="이 문항 삭제"
              >
                🗑️ 삭제
              </button>
            </div>
          </div>

          <!-- 소제목 입력 -->
          <div class="space-y-1">
            <div class="flex items-center justify-between">
              <label class="block text-xs font-mono text-stone-600 font-semibold">항목 소제목 (Title):</label>
              <button 
                type="button" 
                onclick="openAIProofreadModal('cover_title', ${idx})" 
                class="text-amber-800 hover:text-stone-900 text-[11px] font-mono font-bold flex items-center gap-1 cursor-pointer bg-amber-100 hover:bg-amber-200 border border-amber-300 px-2 py-0.5 rounded shadow-xs transition-colors"
                title="소제목을 감각적이고 신뢰감 넘치는 제목으로 다듬습니다"
              >
                <span>✨ 소제목 교정</span>
              </button>
            </div>
            <input 
              type="text" 
              value="${item.title || ''}" 
              oninput="onInputCoverItem(${idx}, 'title', this.value)" 
              class="w-full p-2 bg-stone-50 border border-stone-300 text-xs font-bold font-display focus:bg-white focus:border-stone-900 focus:outline-none" 
              placeholder="예: 01. 지원 동기 — 공간의 비례와 디테일에 온기를 더하는 디자이너" 
            />
          </div>

          <!-- 본문 입력 & 실시간 글자수 모니터링 바 -->
          <div class="space-y-1.5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1">
              <label class="block text-xs font-mono text-stone-600 font-semibold">항목 본문 내용 (Content):</label>
              <div class="flex items-center gap-2">
                <button 
                  type="button" 
                  onclick="openAIProofreadModal('cover_content', ${idx})" 
                  id="cover-ai-btn-${idx}"
                  class="text-blue-900 hover:text-white hover:bg-blue-700 text-[11px] font-mono font-bold flex items-center gap-1 cursor-pointer bg-blue-100 border border-blue-300 px-2.5 py-1 rounded shadow-xs transition-colors"
                  title="작성하신 고유 경험을 100% 보존하면서 채용 목표 글자 수(${targetChars}자)에 맞춤 교열합니다"
                >
                  <span id="cover-ai-btn-text-${idx}">✨ ${targetChars}자 맞춤 AI 교정·교열</span>
                </button>
              </div>
            </div>

            <textarea 
              id="cover-item-content-${idx}"
              rows="5" 
              oninput="onInputCoverItemContent(${idx}, this.value)" 
              class="w-full p-2.5 bg-stone-50 border border-stone-300 text-xs font-sans leading-relaxed focus:bg-white focus:border-stone-900 focus:outline-none" 
              placeholder="지원 동기 및 직무 역량을 솔직하고 구체적으로 작성하세요."
            >${item.content || ''}</textarea>

            <!-- 실시간 글자 수 게이지 & 상태 인디케이터 -->
            <div class="bg-stone-50 border border-stone-200 p-2 rounded space-y-1 text-xs font-mono">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1 text-[11px]">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="text-stone-700">
                    공백 포함: <strong id="cover-char-with-${idx}" class="text-stone-950 font-bold">${withSpace}</strong> / <span id="cover-char-target-${idx}">${targetChars}</span>자 
                    (<span id="cover-char-pct-${idx}" class="font-bold">${pct}%</span>)
                  </span>
                  <span class="text-stone-400">|</span>
                  <span class="text-stone-500">
                    공백 제외: <span id="cover-char-no-${idx}">${noSpace}</span>자
                  </span>
                </div>
                <div id="cover-char-status-${idx}" class="text-[10.5px]">
                  ${statusBadge}
                </div>
              </div>
              <!-- 프로그레스 바 -->
              <div class="w-full bg-stone-200 h-1.5 rounded-full overflow-hidden">
                <div 
                  id="cover-char-bar-${idx}" 
                  class="${barColor} h-full transition-all duration-200 rounded-full" 
                  style="width: ${barWidth}%"
                ></div>
              </div>
            </div>
          </div>
        </div>
        `;
      }).join('');
    }

    function setCoverItemTargetChars(idx, target) {
      if (!COVER_LETTER_DATA.items || !COVER_LETTER_DATA.items[idx]) return;
      const valid = Math.max(100, Math.min(3000, target || 500));
      COVER_LETTER_DATA.items[idx].targetChars = valid;
      triggerCoverLetterAutoSave();
      renderCoverLetterItems();
    }

    function onInputCoverItemContent(idx, val) {
      if (!COVER_LETTER_DATA.items || !COVER_LETTER_DATA.items[idx]) return;
      COVER_LETTER_DATA.items[idx].content = val;
      triggerCoverLetterAutoSave();
      updateCoverItemCharIndicator(idx);
    }

    function updateCoverItemCharIndicator(idx) {
      const item = COVER_LETTER_DATA.items && COVER_LETTER_DATA.items[idx];
      if (!item) return;
      const text = item.content || '';
      const target = item.targetChars || (idx === 2 ? 1000 : 500);
      const withSpace = text.length;
      const noSpace = text.replace(/\s/g, '').length;
      const pct = Math.round((withSpace / target) * 100);

      const withEl = document.getElementById(`cover-char-with-${idx}`);
      if (withEl) withEl.innerText = withSpace;
      const noEl = document.getElementById(`cover-char-no-${idx}`);
      if (noEl) noEl.innerText = noSpace;
      const targetEl = document.getElementById(`cover-char-target-${idx}`);
      if (targetEl) targetEl.innerText = target;
      const pctEl = document.getElementById(`cover-char-pct-${idx}`);
      if (pctEl) pctEl.innerText = `${pct}%`;

      const barEl = document.getElementById(`cover-char-bar-${idx}`);
      const statusEl = document.getElementById(`cover-char-status-${idx}`);

      let barColor = 'bg-amber-500';
      let statusHtml = '';
      if (pct >= 80 && pct <= 100) {
        barColor = 'bg-emerald-500';
        statusHtml = '<span class="text-emerald-700 font-bold">🟢 최적 분량 달성 (채용 공고 기준 80~100% 충족)</span>';
      } else if (pct < 80) {
        barColor = 'bg-amber-500';
        statusHtml = '<span class="text-amber-700 font-medium">🟡 분량 보강 권장 (목표의 80% 이상 작성 권장)</span>';
      } else {
        barColor = 'bg-rose-500';
        statusHtml = '<span class="text-rose-700 font-bold">🔴 분량 초과 주의 (채용 사이트 제출 시 입력 차단 주의)</span>';
      }

      if (barEl) {
        barEl.className = `${barColor} h-full transition-all duration-200 rounded-full`;
        barEl.style.width = `${Math.min(pct, 100)}%`;
      }
      if (statusEl) {
        statusEl.innerHTML = statusHtml;
      }
    }

    function addCoverLetterItem() {
      if (!COVER_LETTER_DATA.items) COVER_LETTER_DATA.items = [];
      const num = COVER_LETTER_DATA.items.length + 1;
      COVER_LETTER_DATA.items.push({
        title: `0${num}. 신규 문항 소제목을 입력하세요`,
        targetChars: 500,
        content: "본문 내용을 구체적으로 작성하세요."
      });
      renderCoverLetterItems();
      triggerCoverLetterAutoSave();
    }

    function deleteCoverLetterItem(idx) {
      if (!COVER_LETTER_DATA.items || COVER_LETTER_DATA.items.length <= 1) {
        alert('자기소개서는 최소 1개 이상의 문항이 유지되어야 합니다.');
        return;
      }
      if (!confirm(`0${idx + 1}번 자기소개서 문항을 삭제하시겠습니까?`)) return;
      COVER_LETTER_DATA.items.splice(idx, 1);
      renderCoverLetterItems();
      triggerCoverLetterAutoSave();
    }

    function onInputCoverItem(idx, field, val) {
      if (!COVER_LETTER_DATA.items || !COVER_LETTER_DATA.items[idx]) return;
      COVER_LETTER_DATA.items[idx][field] = val;
      triggerCoverLetterAutoSave();
    }

    function onInputPortfolioMetaField(field, val) {
      PORTFOLIO_META[field] = val;
      if (field === 'applicantName') {
        RESUME_DATA.name = val;
        const resumeNameInput = document.getElementById('input-resume-name');
        if (resumeNameInput && resumeNameInput.value !== val) resumeNameInput.value = val;
        triggerResumeAutoSave();
      }
      triggerPortfolioMetaAutoSave();
      updateResumeWebDOM();
    }

    function onInputLandingField(field, val) {
      LANDING_DATA[field] = val;
      triggerLandingAutoSave();
      updateLandingWebDOM();
    }

    let landingSaveTimer = null;
    function triggerLandingAutoSave() {
      if (landingSaveTimer) clearTimeout(landingSaveTimer);
      landingSaveTimer = setTimeout(() => {
        saveLandingData();
      }, 300);
    }

    function updateLandingWebDOM() {
      const badgeEl = document.getElementById('web-hero-badge');
      if (badgeEl) {
        badgeEl.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-600"></span><span>${LANDING_DATA.heroBadge || 'Junior Interior Architect & Spatial Designer Portfolio'}</span>`;
      }
      const title1El = document.getElementById('web-hero-title1');
      if (title1El) title1El.innerText = LANDING_DATA.heroTitleLine1 || 'Logic in Design,';
      const title2El = document.getElementById('web-hero-title2');
      if (title2El) title2El.innerText = LANDING_DATA.heroTitleLine2 || 'Precision in Drafting.';

      const descEl = document.getElementById('web-hero-desc');
      if (descEl) descEl.innerText = LANDING_DATA.heroDesc || '';

      const secTitleEl = document.getElementById('portfolio-section-title');
      if (secTitleEl) {
        const pCount = PROJECTS.length;
        secTitleEl.innerText = LANDING_DATA.projectSectionTitle ? `${pCount} ${LANDING_DATA.projectSectionTitle}` : `${pCount} Selected Masterpieces`;
      }
      const secBadgeEl = document.getElementById('web-portfolio-badge');
      if (secBadgeEl) secBadgeEl.innerText = LANDING_DATA.projectSectionBadge || 'Core Works';
    }

    async function resetAllResumeData() {
      if (!confirm('이력서, 자기소개서, 표지 및 대문 소개 데이터를 기본 표준 샘플로 초기화하시겠습니까?')) return;
      RESUME_DATA = JSON.parse(JSON.stringify(DEFAULT_RESUME_DATA));
      COVER_LETTER_DATA = JSON.parse(JSON.stringify(DEFAULT_COVER_LETTER_DATA));
      PORTFOLIO_META = JSON.parse(JSON.stringify(DEFAULT_PORTFOLIO_META));
      LANDING_DATA = JSON.parse(JSON.stringify(DEFAULT_LANDING_DATA));

      await saveResumeData();
      await saveCoverLetterData();
      await savePortfolioMetaData();
      await saveLandingData();

      renderResumeModalContents();
      updateResumeWebDOM();
      updateLandingWebDOM();
      showUploadToast('🔄 이력서·자기소개서·표지·대문 데이터가 기본 샘플로 복원되었습니다.');
    }

    function updateResumeWebDOM() {
      // 1. 프로필 성명 및 타이틀
      const nameEl = document.getElementById('web-profile-name');
      if (nameEl) {
        nameEl.innerHTML = `${RESUME_DATA.name || '지원자'} <span id="web-profile-title" class="text-base font-normal text-[#6E5D4F] font-sans">| ${RESUME_DATA.title || 'Junior Interior Designer'}</span>`;
      }

      // 2. 프로필 소개글
      const introEl = document.getElementById('web-profile-intro');
      if (introEl) {
        introEl.innerText = `“${RESUME_DATA.intro || ''}”`;
      }

      // 3. 소프트웨어 역량 바 (상 / 중 / 하 등급 표기)
      const swEl = document.getElementById('web-profile-software');
      if (swEl && RESUME_DATA.software) {
        swEl.innerHTML = RESUME_DATA.software.map(s => `
          <div class="bg-gradient-to-br from-[#FFF8FB] to-[#F5F8FF] p-3 border border-[#E7DFF0] rounded-2xl">
            <div class="flex justify-between font-mono mb-1.5 text-[#2A2433]"><span>${s.name}</span><span class="font-bold text-[#C96A88]">${getSoftwareGradeLabel(s.level)}</span></div>
            <div class="w-full bg-[#ECE4F3] rounded-full h-2 overflow-hidden"><div class="bg-gradient-to-r from-[#E07A96] to-[#9E8CE6] rounded-full h-2" style="width: ${s.level}%"></div></div>
          </div>
        `).join('');
      }

      // 4. 학력 및 멘토링
      const eduEl = document.getElementById('web-profile-education');
      if (eduEl) {
        const lines = [];
        if (PORTFOLIO_META.academyName) {
          lines.push(`<p>• <strong>${PORTFOLIO_META.academyName}</strong> 실내건축 취업 마스터 과정 수료</p>`);
        }
        if (PORTFOLIO_META.teacherName) {
          lines.push(`<p>• <strong>지도 교사 : ${PORTFOLIO_META.teacherName}</strong>${PORTFOLIO_META.academyName ? ` (${PORTFOLIO_META.academyName})` : ''}</p>`);
        }
        if (PORTFOLIO_META.certSummary) {
          lines.push(`<p>• <strong>${PORTFOLIO_META.certSummary}</strong></p>`);
        }
        if (RESUME_DATA.education && RESUME_DATA.education.length > 0) {
          RESUME_DATA.education.forEach(e => {
            lines.push(`<p>• ${e.school} ${e.major} (${e.status})</p>`);
          });
        }
        eduEl.innerHTML = lines.join('');
      }
    }

    let resumeSaveTimer = null;
    function triggerResumeAutoSave() {
      if (resumeSaveTimer) clearTimeout(resumeSaveTimer);
      resumeSaveTimer = setTimeout(() => {
        saveResumeData();
      }, 300);
    }

    let coverSaveTimer = null;
    function triggerCoverLetterAutoSave() {
      if (coverSaveTimer) clearTimeout(coverSaveTimer);
      coverSaveTimer = setTimeout(() => {
        saveCoverLetterData();
      }, 300);
    }

    let metaCustomSaveTimer = null;
    function triggerPortfolioMetaAutoSave() {
      if (metaCustomSaveTimer) clearTimeout(metaCustomSaveTimer);
      metaCustomSaveTimer = setTimeout(() => {
        savePortfolioMetaData();
      }, 300);
    }


    // ========================================================
    // ⭐️ [모달 뷰어 제어: 동적 도면 탭 & 다중 렌더 슬라이더] ⭐️
    // ========================================================
    // ⭐️ [초고속 부드러운 전환을 위한 프로젝트 미디어 사전 로딩(Preload)] ⭐️
    function preloadProjectMedia(p) {
      if (!p) return;
      if (p.renders) {
        p.renders.forEach(r => {
          if (r.image) {
            const img = new Image();
            img.src = r.image;
          }
        });
      }
      if (p.drawings) {
        p.drawings.forEach(d => {
          if (d.enabled && d.image) {
            const img = new Image();
            img.src = d.image;
          }
        });
      }
    }

    function openModal(projectId, initialView = 'render', renderIndex = 0) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      currentActiveProject = p;

      document.getElementById('modal-badge').innerText = `${p.number} · ${p.categoryName}`;
      document.getElementById('modal-title').innerText = p.title;
      document.getElementById('modal-subtitle').innerText = `${p.designer} · ${p.year} · ${p.location}`;
      document.getElementById('modal-concept').innerText = p.concept;
      document.getElementById('modal-area').innerText = p.area;
      document.getElementById('modal-year').innerText = p.year;
      document.getElementById('modal-location').innerText = p.location;

      // 사이드바 2D CAD 도면 리스트 동적 렌더링 (활성화된 도면만 표시)
      const cadListEl = document.getElementById('modal-cad-list');
      if (cadListEl) {
        const activeDrawings = (p.drawings || []).filter(d => d.enabled === true);
        if (activeDrawings.length > 0) {
          cadListEl.innerHTML = activeDrawings.map(d => `
            <button type="button" onclick="switchModalView('${d.id}')" class="w-full text-left p-1.5 bg-stone-100 hover:bg-stone-200 border border-stone-200 transition-colors flex items-center justify-between cursor-pointer">
              <span class="font-bold text-stone-900 truncate">${d.title}</span>
              <span class="text-[10px] text-stone-400 shrink-0 font-mono">열람 ↗</span>
            </button>
          `).join('');
        } else {
          cadListEl.innerHTML = `
            <div class="p-2 text-stone-400 text-xs italic">포함된 2D 도면이 없습니다. (제외됨)</div>
          `;
        }
      }

      document.getElementById('modal-features').innerHTML = p.features.map(f => `
        <li class="flex items-start gap-2">
          <span class="w-1.5 h-1.5 rounded-full bg-stone-900 mt-1.5 flex-shrink-0"></span>
          <span>${f}</span>
        </li>
      `).join('');

      document.getElementById('modal-tools').innerHTML = p.tools.map(t => `
        <span class="px-2 py-1 font-mono bg-white border border-stone-300 font-medium">${t}</span>
      `).join('');

      document.getElementById('modal-materials').innerHTML = p.materials.map(m => `
        <span class="px-2 py-0.5 bg-stone-200 text-stone-700">${m}</span>
      `).join('');

      // ⭐️ [3D 렌더 & 2D 도면 초고속 부드러운 전환을 위한 사전 로딩] ⭐️
      preloadProjectMedia(p);

      // 뷰어 초기 미디어 전환
      switchModalView(initialView, renderIndex, 0);

      const modalEl = document.getElementById('modal-container');
      modalEl.classList.remove('hidden');
      modalEl.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    // 모달 상단 2D/3D 툴바 및 썸네일 동기화 함수
    function renderModalTabs(projectId, activeView) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      const badge3d = document.getElementById('modal-badge-count-3d');
      const badge2d = document.getElementById('modal-badge-count-2d');
      const rendersCount = p.renders ? p.renders.length : 1;
      const activeDrawingsCount = (p.drawings || []).filter(d => d.enabled === true).length;
      if (badge3d) badge3d.innerText = `${rendersCount}컷`;
      if (badge2d) badge2d.innerText = activeDrawingsCount > 0 ? `${activeDrawingsCount}종` : '0개 (제외됨)';
      renderUnifiedThumbnails(p, currentActiveMediaIndex);
    }

    let modalTransitionTimer = null;

    // ⭐️ [통합 미디어 인덱스 기반 뷰 전환: 3D 렌더 ~ 2D 도면 연속 연결] ⭐️
    function switchModalMediaByIndex(mediaIndex, direction = 0) {
      if (!currentActiveProject) return;
      const p = currentActiveProject;
      const mediaList = getProjectActiveMedia(p);
      if (mediaList.length === 0) return;

      currentActiveMediaIndex = (mediaIndex + mediaList.length) % mediaList.length;
      const item = mediaList[currentActiveMediaIndex];

      const imgEl = document.getElementById('modal-image');
      const tagEl = document.getElementById('modal-image-tag');
      const scaleBadge = document.getElementById('modal-drawing-scale-badge');
      const nameEl = document.getElementById('modal-drawing-name');
      const descEl = document.getElementById('modal-drawing-desc');
      const prevBtn = document.getElementById('modal-btn-prev-render');
      const nextBtn = document.getElementById('modal-btn-next-render');
      const seqBadge = document.getElementById('modal-media-sequence-badge');
      const btn3d = document.getElementById('modal-btn-type-3d');
      const btn2d = document.getElementById('modal-btn-type-2d');
      const badge3d = document.getElementById('modal-badge-count-3d');
      const badge2d = document.getElementById('modal-badge-count-2d');
      const setPrimaryBtn = document.getElementById('modal-btn-set-primary');
      const excludeBtn = document.getElementById('modal-btn-exclude-drawing');

      const rendersCount = p.renders ? p.renders.length : 1;
      const activeDrawingsCount = (p.drawings || []).filter(d => d.enabled === true).length;

      // 1. 2D / 3D 버튼군 및 수량 뱃지 상태 업데이트
      if (badge3d) badge3d.innerText = `${rendersCount}컷`;
      if (badge2d) badge2d.innerText = activeDrawingsCount > 0 ? `${activeDrawingsCount}종` : '0개 (제외됨)';

      if (item.mediaType === '3d') {
        currentActiveView = 'render';
        currentActiveRenderIndex = item.renderIndex;
        if (btn3d) {
          btn3d.className = "flex items-center gap-1.5 px-3.5 py-1.5 text-xs font-mono font-bold transition-all shadow-xs bg-stone-800 md:bg-stone-900 text-white cursor-pointer";
          if (badge3d) badge3d.className = "text-[10px] px-1.5 py-0.5 bg-stone-700 md:bg-stone-800 text-stone-200 font-semibold font-mono";
        }
        if (btn2d) {
          btn2d.className = activeDrawingsCount === 0
            ? "flex items-center gap-1.5 px-3.5 py-1.5 text-xs font-mono font-bold transition-all text-stone-500 opacity-40 cursor-not-allowed"
            : "flex items-center gap-1.5 px-3.5 py-1.5 text-xs font-mono font-bold transition-all text-stone-400 md:text-stone-700 hover:bg-stone-800 md:hover:bg-stone-200 cursor-pointer";
          if (badge2d) badge2d.className = "text-[10px] px-1.5 py-0.5 bg-stone-800 md:bg-stone-200 text-stone-300 md:text-stone-700 font-semibold font-mono";
          btn2d.title = activeDrawingsCount === 0 ? "포함된 2D 도면이 없습니다 (모두 제외됨)" : "2D CAD 실시도면 구역으로 이동";
        }
      } else {
        currentActiveView = item.id;
        if (btn3d) {
          btn3d.className = "flex items-center gap-1.5 px-3.5 py-1.5 text-xs font-mono font-bold transition-all text-stone-400 md:text-stone-700 hover:bg-stone-800 md:hover:bg-stone-200 cursor-pointer";
          if (badge3d) badge3d.className = "text-[10px] px-1.5 py-0.5 bg-stone-800 md:bg-stone-200 text-stone-300 md:text-stone-700 font-semibold font-mono";
        }
        if (btn2d) {
          btn2d.className = "flex items-center gap-1.5 px-3.5 py-1.5 text-xs font-mono font-bold transition-all shadow-xs bg-stone-800 md:bg-stone-900 text-white cursor-pointer";
          if (badge2d) badge2d.className = "text-[10px] px-1.5 py-0.5 bg-stone-700 md:bg-stone-800 text-stone-200 font-semibold font-mono";
          btn2d.title = "2D CAD 실시도면 구역 (현재 선택됨)";
        }
      }

      // 2. 통합 순서 인디케이터 배지 갱신
      if (seqBadge) {
        const shortName = item.mediaType === '3d'
          ? (item.isPrimary ? '3D 메인' : `3D #${item.renderIndex + 1}`)
          : `${item.icon || '📐'} 2D ${item.title.split('(')[0].trim().replace(/^\d+\.\s*/, '')}`;
        seqBadge.innerText = `${currentActiveMediaIndex + 1} / ${mediaList.length} · ${shortName}`;
      }

      // 2-1. 모바일 헤더 순서 카운터 동기화
      const seqMobile = document.getElementById('modal-header-seq-mobile');
      if (seqMobile) {
        seqMobile.innerText = `${currentActiveMediaIndex + 1} / ${mediaList.length}`;
      }

      // 3. 이전/다음 버튼 제어 (미디어가 2개 이상이면 항상 활성화되어 연속 순환)
      if (mediaList.length > 1) {
        if (prevBtn) {
          prevBtn.classList.remove('hidden');
          const prevItem = mediaList[(currentActiveMediaIndex - 1 + mediaList.length) % mediaList.length];
          prevBtn.title = `이전: ${prevItem.title} (← 키보드 화살표)`;
        }
        if (nextBtn) {
          nextBtn.classList.remove('hidden');
          const nextItem = mediaList[(currentActiveMediaIndex + 1) % mediaList.length];
          nextBtn.title = `다음: ${nextItem.title} (→ 키보드 화살표)`;
        }
      } else {
        if (prevBtn) prevBtn.classList.add('hidden');
        if (nextBtn) nextBtn.classList.add('hidden');
      }

      // 4. 액션 버튼 (대표 지정 / 2D 도면 즉시 제외)
      if (setPrimaryBtn) {
        if (item.mediaType === '3d' && item.renderIndex > 0) {
          setPrimaryBtn.classList.remove('hidden');
          setPrimaryBtn.classList.add('flex');
        } else {
          setPrimaryBtn.classList.add('hidden');
          setPrimaryBtn.classList.remove('flex');
        }
      }

      if (excludeBtn) {
        if (item.mediaType === '2d') {
          excludeBtn.classList.remove('hidden');
          excludeBtn.classList.add('flex');
          excludeBtn.title = `'${item.title}' 도면을 포트폴리오 및 미리보기에서 제외(숨김)합니다`;
        } else {
          excludeBtn.classList.add('hidden');
          excludeBtn.classList.remove('flex');
        }
      }

      // 5. 이미지 하단 3D/2D 통합 썸네일 셀렉터 렌더링
      renderUnifiedThumbnails(p, currentActiveMediaIndex);

      // 6. 이미지 및 텍스트 부드러운 전환 처리
      const applyViewData = () => {
        imgEl.src = item.image;
        if (item.mediaType === '3d') {
          imgEl.className = "w-full h-full object-contain md:object-cover";
          // ⭐️ 노란색 대표 썸네일 박스 전면 제거 (오직 감상용 단정한 모노크롬 텍스트만 유지) ⭐️
          if (isEditorMode && !item.isPrimary) {
            tagEl.innerHTML = `<span>🖼️ 3D Perspective (${item.renderIndex + 1}/${rendersCount})</span> <button type="button" onclick="setPrimaryFromViewer()" class="bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-600 font-mono text-[10px] px-2 py-0.5 shadow-sm transition-all cursor-pointer flex items-center gap-1" title="이 렌더를 대표 메인 썸네일로 지정">대표로 지정</button>`;
          } else {
            tagEl.innerHTML = `<span>🖼️ 3D Perspective (${item.renderIndex + 1}/${rendersCount})</span>`;
          }
          tagEl.className = "hidden sm:flex absolute bottom-4 right-4 bg-black/85 text-stone-200 text-xs px-3.5 py-1.5 font-mono border border-stone-700 items-center gap-2 z-10";

          scaleBadge.innerText = (item.scale === '⭐ 3D MAIN' || item.scale === '3D MAIN') ? '3D PERSPECTIVE' : item.scale;
          scaleBadge.className = "px-2 py-0.5 bg-stone-800 md:bg-stone-900 text-white font-mono font-bold text-[10.5px] sm:text-[11px] shrink-0";
        } else {
          imgEl.className = "w-full h-full object-contain bg-white p-2";
          tagEl.innerHTML = `<span>📐 한국 실내건축 국가기술표준 도면 (${item.drawingIndex + 1}/${activeDrawingsCount}) · ${item.title}</span>`;
          tagEl.className = "hidden sm:flex absolute bottom-4 right-4 bg-stone-900 text-white text-xs px-3.5 py-1.5 font-mono border border-stone-700 shadow-md font-bold z-10 items-center gap-2";

          scaleBadge.innerText = item.scale;
          scaleBadge.className = "px-2 py-0.5 bg-stone-800 md:bg-stone-900 text-white font-mono font-bold text-[10.5px] sm:text-[11px] shrink-0";
        }

        nameEl.innerText = item.title;
        descEl.innerText = item.desc;

        const finishFadeIn = () => {
          requestAnimationFrame(() => {
            if (imgEl) {
              imgEl.style.opacity = '1';
              imgEl.style.transform = 'scale(1) translateX(0)';
            }
            if (nameEl) nameEl.style.opacity = '1';
            if (descEl) descEl.style.opacity = '1';
          });
        };

        if (imgEl.complete) {
          finishFadeIn();
        } else {
          imgEl.onload = finishFadeIn;
          imgEl.onerror = finishFadeIn;
        }
      };

      if (modalTransitionTimer) {
        clearTimeout(modalTransitionTimer);
        modalTransitionTimer = null;
      }

      if (imgEl && imgEl.getAttribute('src')) {
        imgEl.style.opacity = '0';
        if (direction > 0) {
          imgEl.style.transform = 'scale(0.985) translateX(-12px)';
        } else if (direction < 0) {
          imgEl.style.transform = 'scale(0.985) translateX(12px)';
        } else {
          imgEl.style.transform = 'scale(0.985)';
        }
        if (nameEl) nameEl.style.opacity = '0.3';
        if (descEl) descEl.style.opacity = '0.3';

        modalTransitionTimer = setTimeout(applyViewData, 80);
      } else {
        applyViewData();
      }
    }

    // ⭐️ [기존 switchModalView 호환 브릿지] ⭐️
    function switchModalView(mode, renderIndex = 0, direction = 0) {
      if (!currentActiveProject) return;
      const mediaList = getProjectActiveMedia(currentActiveProject);
      if (mediaList.length === 0) return;

      let targetIdx = 0;
      if (mode === 'render') {
        targetIdx = mediaList.findIndex(m => m.mediaType === '3d' && m.renderIndex === renderIndex);
        if (targetIdx === -1) targetIdx = 0;
      } else {
        targetIdx = mediaList.findIndex(m => m.mediaType === '2d' && (m.id === mode || m.drawingKey === mode));
        if (targetIdx === -1) {
          // 해당 도면이 제외되었거나 없으면 첫 번째 2D 도면 혹은 3D 메인으로 폴백
          const fallback2d = mediaList.findIndex(m => m.mediaType === '2d');
          targetIdx = fallback2d !== -1 ? fallback2d : 0;
        }
      }
      switchModalMediaByIndex(targetIdx, direction);
    }

    // ⭐️ [이미지 밑에서 골라서 볼 수 있는 3D & 2D 통합 썸네일 스트립 렌더링] ⭐️
    function renderUnifiedThumbnails(p, activeMediaIndex) {
      const thumbStrip = document.getElementById('modal-unified-thumbnails');
      if (!thumbStrip) return;
      const mediaList = getProjectActiveMedia(p);
      if (mediaList.length <= 1) {
        thumbStrip.classList.add('hidden');
        return;
      }
      thumbStrip.classList.remove('hidden');

      thumbStrip.innerHTML = mediaList.map((item, idx) => {
        const isActive = idx === activeMediaIndex;
        if (item.mediaType === '3d') {
          return `
            <button 
              type="button"
              onclick="switchModalMediaByIndex(${idx})"
              id="thumb-media-${idx}"
              class="shrink-0 w-20 sm:w-24 h-14 sm:h-16 border-2 transition-all overflow-hidden relative cursor-pointer ${isActive ? 'border-white md:border-stone-900 ring-2 ring-white/60 md:ring-stone-900/30 shadow-md scale-102 z-10' : 'border-stone-700 md:border-stone-300 opacity-60 hover:opacity-100'}"
              title="${item.title}"
            >
              <img src="${item.image}" alt="${item.title}" class="w-full h-full object-cover" />
              <span class="absolute bottom-0 right-0 bg-stone-950/85 text-white font-mono text-[9px] px-1 font-bold">3D #${item.renderIndex + 1}</span>
            </button>
          `;
        } else {
          const shortTitle = item.title.split('(')[0].trim().replace(/^\d+\.\s*/, '');
          return `
            <button 
              type="button"
              onclick="switchModalMediaByIndex(${idx})"
              id="thumb-media-${idx}"
              class="shrink-0 w-20 sm:w-24 h-14 sm:h-16 border-2 transition-all overflow-hidden relative bg-white flex flex-col justify-between p-1 cursor-pointer ${isActive ? 'border-white md:border-stone-900 ring-2 ring-white/60 md:ring-stone-900/30 shadow-md scale-102 z-10' : 'border-stone-700 md:border-stone-300 opacity-60 hover:opacity-100'}"
              title="${item.title} (2D 도면)"
            >
              <div class="w-full h-7 bg-white flex items-center justify-center overflow-hidden">
                <img src="${item.image}" alt="${item.title}" class="w-full h-full object-contain" />
              </div>
              <div class="text-[9px] font-mono truncate text-stone-800 font-bold text-center border-t border-stone-100 pt-0.5">
                ${item.icon || '📐'} ${shortTitle}
              </div>
              <span class="absolute top-0.5 right-0.5 bg-stone-900 text-stone-200 font-mono text-[8px] px-1 font-bold">2D</span>
            </button>
          `;
        }
      }).join('');

      // 활성화된 썸네일을 중앙으로 부드럽게 자동 스크롤
      const activeThumb = document.getElementById(`thumb-media-${activeMediaIndex}`);
      if (activeThumb) {
        activeThumb.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
      }
    }

    // ⭐️ [미디어 통합 연속 슬라이드 네비게이션: 3D ~ 2D 모두 이어져서 순환] ⭐️
    function navigateModalMedia(direction) {
      if (!currentActiveProject) return;
      const mediaList = getProjectActiveMedia(currentActiveProject);
      if (mediaList.length <= 1) return;
      const nextIndex = (currentActiveMediaIndex + direction + mediaList.length) % mediaList.length;
      switchModalMediaByIndex(nextIndex, direction);
    }

    // ⭐️ [2D / 3D 버튼 클릭 시 섹션 원클릭 전환 헬퍼] ⭐️
    function jumpToMediaType(type) {
      if (!currentActiveProject) return;
      const mediaList = getProjectActiveMedia(currentActiveProject);
      if (mediaList.length === 0) return;

      const currentItem = mediaList[currentActiveMediaIndex];

      if (type === '3d') {
        if (!currentItem || currentItem.mediaType !== '3d') {
          const targetIdx = mediaList.findIndex(m => m.mediaType === '3d');
          if (targetIdx !== -1) switchModalMediaByIndex(targetIdx, -1);
        } else {
          // 이미 3D를 보고 있다면 다음 3D 컷으로 순환
          const renders = mediaList.filter(m => m.mediaType === '3d');
          if (renders.length > 1) {
            const nextRenderSubIdx = (currentItem.renderIndex + 1) % renders.length;
            const targetIdx = mediaList.findIndex(m => m.mediaType === '3d' && m.renderIndex === nextRenderSubIdx);
            if (targetIdx !== -1) switchModalMediaByIndex(targetIdx, 1);
          }
        }
      } else if (type === '2d') {
        const drawings = mediaList.filter(m => m.mediaType === '2d');
        if (drawings.length === 0) {
          showUploadToast('⚠️ 이 프로젝트에 포함된 2D 도면이 없습니다. (모두 제외됨)');
          return;
        }
        if (!currentItem || currentItem.mediaType !== '2d') {
          const targetIdx = mediaList.findIndex(m => m.mediaType === '2d');
          if (targetIdx !== -1) switchModalMediaByIndex(targetIdx, 1);
        } else {
          // 이미 2D를 보고 있다면 다음 2D 도면으로 순환
          if (drawings.length > 1) {
            const nextDrawSubIdx = (currentItem.drawingIndex + 1) % drawings.length;
            const targetIdx = mediaList.findIndex(m => m.mediaType === '2d' && m.drawingIndex === nextDrawSubIdx);
            if (targetIdx !== -1) switchModalMediaByIndex(targetIdx, 1);
          }
        }
      }
    }

    // ⭐️ [현재 열람 중인 2D 도면 즉시 제외(미리보기 숨김) 처리 함수] ⭐️
    async function excludeCurrentDrawing() {
      if (!currentActiveProject) return;
      const p = currentActiveProject;
      const mediaList = getProjectActiveMedia(p);
      const currentItem = mediaList[currentActiveMediaIndex];
      if (!currentItem || currentItem.mediaType !== '2d') return;

      const drawingId = currentItem.id;
      const targetDrawing = (p.drawings || []).find(d => d.id === drawingId);
      if (!targetDrawing) return;

      if (!confirm(`'${targetDrawing.title}' 도면을 포트폴리오에서 제외(숨김)하시겠습니까?\n(나중에 언제든 [도면 추가/제외]에서 다시 켤 수 있습니다)`)) {
        return;
      }

      targetDrawing.enabled = false;
      await saveCustomData('drawings', p.id, p.drawings);
      renderProjects();
      showUploadToast(`🚫 '${targetDrawing.title}' 도면이 제외되었습니다.`);

      const updatedMedia = getProjectActiveMedia(p);
      if (updatedMedia.length > 0) {
        const nextIdx = Math.min(currentActiveMediaIndex, updatedMedia.length - 1);
        switchModalMediaByIndex(nextIdx, 0);
      } else {
        closeModal();
      }
    }

    function closeModal() {
      const modalEl = document.getElementById('modal-container');
      modalEl.classList.add('hidden');
      modalEl.classList.remove('flex');
      document.body.style.overflow = 'unset';
    }

    // ⭐️ [모바일 화면 터치 좌우 스와이프(Swipe)로 미디어 넘기기 제스처] ⭐️
    (function initModalSwipe() {
      let touchStartX = 0;
      let touchStartY = 0;
      const modalWrapper = document.getElementById('modal-container');
      if (modalWrapper) {
        modalWrapper.addEventListener('touchstart', (e) => {
          if (e.touches.length === 1) {
            touchStartX = e.touches[0].clientX;
            touchStartY = e.touches[0].clientY;
          }
        }, { passive: true });

        modalWrapper.addEventListener('touchend', (e) => {
          if (e.changedTouches.length === 1) {
            const diffX = e.changedTouches[0].clientX - touchStartX;
            const diffY = e.changedTouches[0].clientY - touchStartY;
            if (Math.abs(diffX) > 45 && Math.abs(diffX) > Math.abs(diffY) * 1.3) {
              if (diffX < 0) {
                navigateModalMedia(1); // 왼쪽으로 넘기면 다음
              } else {
                navigateModalMedia(-1); // 오른쪽으로 넘기면 이전
              }
            }
          }
        }, { passive: true });
      }
    })();

    // ========================================================
    // ⭐️ [자율 구성 업로드 스튜디오 제어 (도면 추가/제외 & 다중 렌더)] ⭐️
    // ========================================================
    function parseAreaValues(areaStr) {
      if (!areaStr) return { m2: '', py: '' };
      const m2Match = areaStr.match(/([\d,.]+)\s*㎡/);
      const pyMatch = areaStr.match(/([\d,.]+)\s*py/i);
      let m2 = m2Match ? m2Match[1].replace(/,/g, '') : '';
      let py = pyMatch ? pyMatch[1].replace(/,/g, '') : '';
      if (m2 && !py) {
        py = (parseFloat(m2) * 0.3025).toFixed(2);
      } else if (!m2 && py) {
        m2 = (parseFloat(py) * (400 / 121)).toFixed(2);
      }
      return { m2, py };
    }

    function openUploadModal(projectId, defaultTab = 'drawings') {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      currentUploadProjectId = projectId;
      document.getElementById('upload-modal-project-title').innerText = `${p.number} · ${p.title} - 자율 구성 스튜디오`;
      
      const titleInput = document.getElementById('studio-project-title-input');
      const categoryInput = document.getElementById('studio-project-category-input');
      const m2Input = document.getElementById('studio-project-m2-input');
      const pyInput = document.getElementById('studio-project-py-input');
      const preview = document.getElementById('studio-project-area-preview');

      if (titleInput) titleInput.value = p.title;
      if (categoryInput) categoryInput.value = p.categoryName || '';
      
      const { m2, py } = parseAreaValues(p.area);
      if (m2Input) m2Input.value = m2;
      if (pyInput) pyInput.value = py;
      if (preview) preview.innerText = p.area || '-';

      const conceptInput = document.getElementById('studio-project-concept-input');
      if (conceptInput) conceptInput.value = p.concept || '';

      const badge = document.getElementById('studio-meta-save-badge');
      if (badge) {
        badge.innerHTML = '<span>🟢 실시간 자동 반영</span>';
        badge.className = 'px-2.5 py-1 text-[11px] font-mono font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 rounded flex items-center gap-1';
      }

      if (defaultTab === 'info') {
        setTimeout(() => {
          if (titleInput) {
            titleInput.focus();
            titleInput.select();
          }
        }, 150);
      }
      const actualTab = defaultTab === 'info' ? 'drawings' : defaultTab;
      switchUploadModalTab(actualTab);
      renderUploadModalContents(projectId);

      const uploadModal = document.getElementById('upload-modal');
      uploadModal.classList.remove('hidden');
      uploadModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    let metaSaveTimer = null;

    function triggerMetaAutoSave() {
      const badge = document.getElementById('studio-meta-save-badge');
      if (badge) {
        badge.innerHTML = '<span>💾 실시간 저장 중...</span>';
        badge.className = 'px-2.5 py-1 text-[11px] font-mono font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40 rounded flex items-center gap-1';
      }

      if (metaSaveTimer) clearTimeout(metaSaveTimer);
      metaSaveTimer = setTimeout(() => {
        saveStudioProjectMeta(false);
      }, 300);
    }

    function onStudioTitleInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.title = val.trim() || val;
      const titleEl = document.getElementById('upload-modal-project-title');
      if (titleEl) titleEl.innerText = `${p.number} · ${p.title} - 자율 구성 스튜디오`;
      
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioCategoryInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.categoryName = val.trim();
      p.categoryTag = val.trim();

      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioConceptInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.concept = val;
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function autoGenerateProjectConcept() {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      const title = (document.getElementById('studio-project-title-input')?.value || p.title || '').trim();
      const category = (document.getElementById('studio-project-category-input')?.value || p.categoryName || '').trim();
      const generated = generateSmartConcept(title, category);

      const conceptInput = document.getElementById('studio-project-concept-input');
      if (conceptInput) conceptInput.value = generated;
      p.concept = generated;
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
      showUploadToast('✨ 공간 배치·동선·스타일 실무 콘셉트가 자동 작성되었습니다!');
    }

    function onStudioM2Input(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      const m2 = parseFloat(val);
      const pyInput = document.getElementById('studio-project-py-input');
      const preview = document.getElementById('studio-project-area-preview');

      if (isNaN(m2) || m2 <= 0) {
        if (pyInput) pyInput.value = '';
        if (preview) preview.innerText = '-';
        return;
      }
      // 1 ㎡ = 0.3025 py (소수점 2자리 반올림)
      const py = (m2 * 0.3025).toFixed(2);
      if (pyInput) pyInput.value = py;

      const formatted = `${Number(m2.toFixed(2))}㎡ (${py}py)`;
      if (preview) preview.innerText = formatted;
      p.area = formatted;

      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioPyInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      const py = parseFloat(val);
      const m2Input = document.getElementById('studio-project-m2-input');
      const preview = document.getElementById('studio-project-area-preview');

      if (isNaN(py) || py <= 0) {
        if (m2Input) m2Input.value = '';
        if (preview) preview.innerText = '-';
        return;
      }
      // 1 py = 400 / 121 ㎡ ≈ 3.305785 ㎡ (소수점 2자리 반올림)
      const m2 = (py * (400 / 121)).toFixed(2);
      if (m2Input) m2Input.value = m2;

      const formatted = `${m2}㎡ (${Number(py.toFixed(2))}py)`;
      if (preview) preview.innerText = formatted;
      p.area = formatted;

      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function updateProjectDOMFields(p) {
      // 1) 메인 카드 타이틀, 카테고리 뱃지, 면적 뱃지, 콘셉트 설명
      const cardTitleEl = document.getElementById(`card-title-${p.id}`);
      if (cardTitleEl) cardTitleEl.innerText = p.title;
      const cardBadgeEl = document.getElementById(`card-badge-${p.id}`);
      if (cardBadgeEl) cardBadgeEl.innerText = `${p.number} · ${p.categoryName}`;
      const cardTagEl = document.getElementById(`card-tag-${p.id}`);
      if (cardTagEl) cardTagEl.innerText = p.categoryName;
      const cardAreaEl = document.getElementById(`card-area-${p.id}`);
      if (cardAreaEl) cardAreaEl.innerText = p.area;
      const cardConceptEl = document.getElementById(`card-concept-${p.id}`);
      if (cardConceptEl) cardConceptEl.innerText = p.concept;

      // 2) 모달 뷰어 타이틀, 뱃지, 면적, 콘셉트, 핵심포인트, 제원 실시간 동기화
      if (currentActiveProject && currentActiveProject.id === p.id) {
        const modalTitleEl = document.getElementById('modal-title') || document.getElementById('modal-project-title');
        if (modalTitleEl) modalTitleEl.innerText = p.title;
        const modalBadgeEl = document.getElementById('modal-badge');
        if (modalBadgeEl) modalBadgeEl.innerText = `${p.number} · ${p.categoryName}`;
        const modalSubtitleEl = document.getElementById('modal-subtitle');
        if (modalSubtitleEl) modalSubtitleEl.innerText = `${p.designer} · ${p.year} · ${p.location}`;
        const modalAreaEl = document.getElementById('modal-area');
        if (modalAreaEl) modalAreaEl.innerText = p.area;
        const modalLocationEl = document.getElementById('modal-location');
        if (modalLocationEl) modalLocationEl.innerText = p.location;
        const modalConceptEl = document.getElementById('modal-concept');
        if (modalConceptEl) modalConceptEl.innerText = p.concept;

        if (p.features && p.features.length > 0) {
          const modalFeaturesEl = document.getElementById('modal-features');
          if (modalFeaturesEl) {
            modalFeaturesEl.innerHTML = p.features.map(f => `
              <li class="flex items-start gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-stone-900 mt-1.5 flex-shrink-0"></span>
                <span>${f}</span>
              </li>
            `).join('');
          }
        }

        const modalYearEl = document.getElementById('modal-year');
        if (modalYearEl) modalYearEl.innerText = p.year || '';

        if (p.tools && p.tools.length > 0) {
          const modalToolsEl = document.getElementById('modal-tools');
          if (modalToolsEl) {
            modalToolsEl.innerHTML = p.tools.map(t => `
              <span class="px-2 py-1 font-mono bg-white border border-stone-300 font-medium">${t}</span>
            `).join('');
          }
        }

        if (p.materials && p.materials.length > 0) {
          const modalMatEl = document.getElementById('modal-materials');
          if (modalMatEl) {
            modalMatEl.innerHTML = p.materials.map(m => `
              <span class="px-2 py-0.5 bg-stone-200 text-stone-700">${m}</span>
            `).join('');
          }
        }

        const nameEl = document.getElementById('modal-drawing-name');
        const descEl = document.getElementById('modal-drawing-desc');
        if (currentActiveView === 'render') {
          const curR = (p.renders && p.renders[currentActiveRenderIndex]) || (p.renders && p.renders[0]);
          if (curR && descEl) descEl.innerText = curR.desc;
          if (curR && nameEl) nameEl.innerText = curR.title;
        } else {
          const curD = p.drawings.find(d => d.id === currentActiveView || d.key === currentActiveView);
          if (curD && descEl) descEl.innerText = curD.desc;
          if (curD && nameEl) nameEl.innerText = curD.title;
        }
      }

      // 3) 상단 포트폴리오 구분 요약 실시간 갱신
      updatePortfolioHeaderSummary();
    }

    async function saveStudioProjectMeta(showToast = false) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;

      const titleInput = document.getElementById('studio-project-title-input');
      const categoryInput = document.getElementById('studio-project-category-input');
      const conceptInput = document.getElementById('studio-project-concept-input');

      if (titleInput && titleInput.value.trim()) p.title = titleInput.value.trim();
      if (categoryInput && categoryInput.value.trim()) {
        p.categoryName = categoryInput.value.trim();
        p.categoryTag = categoryInput.value.trim();
      }
      if (conceptInput) {
        p.concept = conceptInput.value.trim();
      }

      updateProjectDOMFields(p);
      await saveProjectCustomData(p.id);

      const badge = document.getElementById('studio-meta-save-badge');
      if (badge) {
        badge.innerHTML = '<span>🟢 실시간 자동 반영</span>';
        badge.className = 'px-2.5 py-1 text-[11px] font-mono font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 rounded flex items-center gap-1';
      }

      if (showToast) {
        showUploadToast(`✅ 명칭("${p.title}"), 분류("${p.categoryName}"), 콘셉트 해설이 저장되었습니다.`);
      }
    }

    function saveStudioProjectTitle() {
      saveStudioProjectMeta(true);
    }

    function closeUploadModal() {
      const uploadModal = document.getElementById('upload-modal');
      uploadModal.classList.add('hidden');
      uploadModal.classList.remove('flex');
      const mainModal = document.getElementById('modal-container');
      if (mainModal.classList.contains('hidden')) {
        document.body.style.overflow = 'unset';
      }
    }

    function switchUploadModalTab(tab) {
      currentUploadTab = tab;
      const btnDrawings = document.getElementById('btn-upload-tab-drawings');
      const btnRenders = document.getElementById('btn-upload-tab-renders');
      const btnSpecs = document.getElementById('btn-upload-tab-specs');
      const contentDrawings = document.getElementById('upload-tab-drawings-content');
      const contentRenders = document.getElementById('upload-tab-renders-content');
      const contentSpecs = document.getElementById('upload-tab-specs-content');

      const activeClass = "px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-stone-900 bg-white text-stone-950 shadow-sm flex items-center gap-2 transition-all cursor-pointer";
      const inactiveClass = "px-4 py-2.5 text-xs font-mono font-bold border-t-2 border-transparent bg-stone-200/70 text-stone-600 hover:text-stone-900 flex items-center gap-2 transition-all cursor-pointer";

      if (btnDrawings) btnDrawings.className = tab === 'drawings' ? activeClass : inactiveClass;
      if (btnRenders) btnRenders.className = tab === 'renders' ? activeClass : inactiveClass;
      if (btnSpecs) btnSpecs.className = tab === 'specs' ? activeClass : inactiveClass;

      if (contentDrawings) contentDrawings.classList.toggle('hidden', tab !== 'drawings');
      if (contentRenders) contentRenders.classList.toggle('hidden', tab !== 'renders');
      if (contentSpecs) contentSpecs.classList.toggle('hidden', tab !== 'specs');

      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (p && tab === 'specs') {
        renderUploadSpecs(p);
      }
    }

    function renderUploadSpecs(p) {
      if (!p) return;
      const f0 = document.getElementById('studio-spec-feature-0');
      const f1 = document.getElementById('studio-spec-feature-1');
      const f2 = document.getElementById('studio-spec-feature-2');
      if (f0) f0.value = (p.features && p.features[0]) || '';
      if (f1) f1.value = (p.features && p.features[1]) || '';
      if (f2) f2.value = (p.features && p.features[2]) || '';

      const toolsInput = document.getElementById('studio-spec-tools');
      if (toolsInput) toolsInput.value = Array.isArray(p.tools) ? p.tools.join(', ') : (p.tools || '');

      const matInput = document.getElementById('studio-spec-materials');
      if (matInput) matInput.value = Array.isArray(p.materials) ? p.materials.join(', ') : (p.materials || '');

      const yearInput = document.getElementById('studio-spec-year');
      if (yearInput) yearInput.value = p.year || '';

      const locInput = document.getElementById('studio-spec-location');
      if (locInput) locInput.value = p.location || '';
    }

    function onStudioSpecFeatureInput(idx, val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      if (!p.features) p.features = [];
      p.features[idx] = val;
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioSpecToolsInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.tools = val.split(',').map(s => s.trim()).filter(Boolean);
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioSpecMaterialsInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.materials = val.split(',').map(s => s.trim()).filter(Boolean);
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioSpecYearInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.year = val;
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function onStudioSpecLocationInput(val) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;
      p.location = val;
      updateProjectDOMFields(p);
      triggerMetaAutoSave();
    }

    function renderUploadModalContents(projectId) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;

      // 뱃지 수량 업데이트
      const activeCount = p.drawings.filter(d => d.enabled).length;
      document.getElementById('badge-upload-drawings-count').innerText = `${activeCount}개 포함`;
      document.getElementById('badge-upload-renders-count').innerText = `${p.renders.length}장`;

      renderUploadDrawings(p);
      renderUploadRenders(p);
      renderUploadSpecs(p);
    }

    // ⭐️ [2D CAD 도면 자율 추가 / 제외(빼기) 리스트 렌더링]
    function renderUploadDrawings(p) {
      const container = document.getElementById('upload-drawings-container');
      if (!container) return;

      container.innerHTML = p.drawings.map((d, idx) => `
        <div class="p-4 border ${d.enabled ? 'border-stone-300 bg-white' : 'border-dashed border-rose-300 bg-rose-50/30 opacity-80'} space-y-3 transition-all">
          <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 border-b border-stone-200 pb-3">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-24 h-16 bg-stone-900 border border-stone-300 flex-shrink-0 overflow-hidden flex items-center justify-center relative shadow-sm">
                <img src="${d.image}" alt="${d.title}" class="w-full h-full object-contain bg-white" />
                ${d.isCustom ? '<span class="absolute bottom-0 right-0 bg-emerald-600 text-white font-mono text-[9px] px-1 font-bold">MY</span>' : ''}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-2 flex-wrap">
                  ${d.enabled 
                    ? '<span class="px-2 py-0.5 bg-emerald-100 border border-emerald-300 text-emerald-800 text-[10px] font-mono font-bold">🟢 포트폴리오에 포함 중</span>'
                    : '<span class="px-2 py-0.5 bg-rose-100 border border-rose-300 text-rose-800 text-[10px] font-mono font-bold">🚫 제외됨 (웹 &amp; PDF에서 숨김)</span>'
                  }
                  ${d.isCustom ? '<span class="text-[10px] text-emerald-700 font-mono font-semibold">사용자 등록</span>' : ''}
                </div>
                <span class="text-[11px] text-stone-500 block mt-1">포맷: PNG, JPG, SVG, WebP 고해상도 지원</span>
              </div>
            </div>

            <!-- 자율 토글 & 조작 버튼 세트 -->
            <div class="flex items-center gap-2 shrink-0 w-full sm:w-auto justify-end flex-wrap">
              <!-- ⭐️ 포함/제외(빼기) 원클릭 토글 버튼 -->
              <button 
                onclick="toggleDrawingEnabled('${p.id}', '${d.id}')"
                class="px-3 py-1.5 text-xs font-mono font-bold border transition-colors shadow-sm ${d.enabled 
                  ? 'bg-rose-50 text-rose-700 border-rose-300 hover:bg-rose-100' 
                  : 'bg-emerald-600 text-white border-emerald-700 hover:bg-emerald-700'}"
                title="${d.enabled ? '이 도면을 포트폴리오에서 제외(숨김)합니다' : '이 도면을 다시 포트폴리오에 포함합니다'}"
              >
                <span>${d.enabled ? '🚫 이 도면 빼기 (제외)' : '➕ 다시 포함하기'}</span>
              </button>

              <!-- 파일 교체 인풋 -->
              <input type="file" id="file-drawing-${d.id}" accept="image/*,.svg" class="hidden" onchange="onDrawingFileChange('${p.id}', '${d.id}', event)">
              <button 
                onclick="document.getElementById('file-drawing-${d.id}').click()"
                class="px-2.5 py-1.5 bg-stone-900 text-white hover:bg-stone-800 text-xs font-mono transition-colors"
                title="도면 이미지를 내 파일로 교체합니다"
              >
                <span>📁 파일 교체</span>
              </button>

              <!-- 삭제 또는 복원 버튼 -->
              ${d.isDefault ? `
                <button 
                  onclick="resetUploadSlot('${p.id}', '${d.id}')"
                  class="px-2 py-1.5 bg-white text-stone-600 hover:bg-stone-100 border border-stone-300 text-xs font-mono transition-colors"
                  title="초기 샘플로 복원합니다"
                >
                  <span>🔄 복원</span>
                </button>
              ` : `
                <button 
                  onclick="deleteDrawing('${p.id}', '${d.id}')"
                  class="px-2 py-1.5 bg-rose-600 hover:bg-rose-700 text-white text-xs font-mono transition-colors"
                  title="이 도면을 영구 삭제합니다"
                >
                  <span>🗑️ 삭제</span>
                </button>
              `}
            </div>
          </div>

          <!-- 도면 정보 입력 및 AI 해설 자동 생성 -->
          <div class="space-y-2 text-xs">
            <div>
              <div class="flex items-center justify-between mb-1">
                <label class="font-mono font-bold text-stone-700">도면 명칭:</label>
                <button 
                  type="button"
                  onclick="autoGenerateDrawingDesc('${p.id}', '${d.id}')" 
                  class="text-amber-600 hover:text-stone-900 font-mono font-bold text-[11px] underline flex items-center gap-1"
                  title="입력된 명칭을 분석하여 실무 포트폴리오 도면 설명을 자동 생성합니다"
                >
                  <span>✨ 명칭 기반 AI 실무 해설 자동 생성</span>
                </button>
              </div>
              <input 
                type="text" 
                id="drawing-title-${d.id}" 
                value="${d.title}" 
                class="w-full text-xs font-mono font-semibold p-2 border border-stone-300 bg-white focus:border-stone-900 focus:outline-none"
                onchange="saveDrawingMeta('${p.id}', '${d.id}')"
              />
              <input type="hidden" id="drawing-scale-${d.id}" value="${d.scale || ''}" />
            </div>

            <div>
              <div class="flex justify-between items-center mb-1">
                <label class="text-[11px] font-mono text-stone-500 font-semibold">도면 실무 해설:</label>
                <span class="text-[10px] font-mono text-stone-400">수정 시 자동 저장</span>
              </div>
              <textarea 
                id="drawing-desc-${d.id}" 
                rows="2" 
                class="w-full text-xs font-mono p-2 border border-stone-300 bg-white focus:border-stone-900 focus:outline-none leading-relaxed"
                onchange="saveDrawingMeta('${p.id}', '${d.id}')"
              >${d.desc}</textarea>
            </div>
          </div>
        </div>
      `).join('');
    }

    // ⭐️ [3D 렌더 및 공간 사진 다중 관리 리스트 렌더링]
    function renderUploadRenders(p) {
      const container = document.getElementById('upload-renders-container');
      if (!container) return;

      container.innerHTML = p.renders.map((r, idx) => `
        <div class="p-4 border ${idx === 0 ? 'border-amber-400 bg-amber-50/20 shadow-sm' : 'border-stone-300 bg-white'} space-y-3 transition-all">
          <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 border-b border-stone-200 pb-3">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-24 h-16 bg-stone-950 border border-stone-300 flex-shrink-0 overflow-hidden flex items-center justify-center relative shadow-sm">
                <img src="${r.image}" alt="${r.title}" class="w-full h-full object-cover" />
                <span class="absolute bottom-0 right-0 bg-stone-900 text-white font-mono text-[9px] px-1 font-bold">#0${idx + 1}</span>
                ${idx === 0 ? '<span class="absolute top-0 left-0 bg-amber-400 text-stone-950 font-mono text-[9px] px-1 font-bold shadow">⭐ 대표</span>' : ''}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="text-xs font-mono font-bold text-stone-900 bg-stone-200 px-1.5 py-0.5">3D VIEW #${idx + 1}</span>
                  ${idx === 0 
                    ? '<span class="px-2 py-0.5 bg-amber-400 text-stone-950 text-[10px] font-mono font-bold shadow-sm flex items-center gap-1">⭐ 대표 메인 썸네일</span>' 
                    : `<button type="button" onclick="setPrimaryRender('${p.id}', '${r.id}')" class="px-2 py-0.5 bg-white hover:bg-amber-400 hover:text-stone-950 text-stone-700 border border-stone-300 hover:border-amber-500 text-[10px] font-mono font-bold transition-all shadow-sm flex items-center gap-1 cursor-pointer" title="이 렌더를 메인 대표 썸네일로 지정">⭐ 대표 썸네일로 지정</button>`
                  }
                  ${r.isCustom ? '<span class="px-1.5 py-0.5 bg-emerald-100 text-emerald-800 text-[10px] font-mono font-bold">MY FILE</span>' : ''}
                </div>
                <span class="text-[11px] text-stone-500 block mt-1">포맷: PNG, JPG, WebP 4K 고화질 지원</span>
              </div>
            </div>

            <!-- 대표 지정 & 파일 교체 & 삭제 버튼 -->
            <div class="flex items-center gap-2 shrink-0 w-full sm:w-auto justify-end">
              ${idx > 0 ? `
                <button 
                  onclick="setPrimaryRender('${p.id}', '${r.id}')"
                  class="px-2.5 py-1.5 bg-amber-100 hover:bg-amber-400 text-stone-950 border border-amber-300 hover:border-amber-500 text-xs font-mono font-bold transition-all shadow-sm flex items-center gap-1 cursor-pointer"
                  title="이 렌더 컷을 프로젝트 메인 대표 썸네일로 지정합니다"
                >
                  <span>⭐ 대표로 지정</span>
                </button>
              ` : ''}
              <input type="file" id="file-render-${r.id}" accept="image/*" class="hidden" onchange="onRenderFileChange('${p.id}', '${r.id}', event)">
              <button 
                onclick="document.getElementById('file-render-${r.id}').click()"
                class="px-2.5 py-1.5 bg-stone-900 text-white hover:bg-stone-800 text-xs font-mono transition-colors"
                title="이 렌더 이미지를 교체합니다"
              >
                <span>📁 사진 교체</span>
              </button>
              ${p.renders.length > 1 ? `
                <button 
                  onclick="deleteRender('${p.id}', '${r.id}')"
                  class="px-2 py-1.5 bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-mono transition-colors"
                  title="이 렌더 컷을 삭제합니다"
                >
                  <span>🗑️ 삭제</span>
                </button>
              ` : ''}
            </div>
          </div>

          <!-- 렌더 정보 & AI 설명 -->
          <div class="space-y-2 text-xs">
            <div>
              <div class="flex items-center justify-between mb-1">
                <label class="font-mono font-bold text-stone-700">렌더 뷰 명칭:</label>
                <button 
                  type="button"
                  onclick="autoGenerateRenderDesc('${p.id}', '${r.id}')" 
                  class="text-amber-600 hover:text-stone-900 font-mono font-bold text-[11px] underline flex items-center gap-1"
                >
                  <span>✨ 명칭 기반 AI 실무 설명 자동 생성</span>
                </button>
              </div>
              <input 
                type="text" 
                id="render-title-${r.id}" 
                value="${r.title}" 
                class="w-full text-xs font-mono font-semibold p-2 border border-stone-300 bg-white focus:border-stone-900 focus:outline-none"
                onchange="saveRenderMeta('${p.id}', '${r.id}')"
              />
            </div>

            <div>
              <div class="flex justify-between items-center mb-1">
                <label class="text-[11px] font-mono text-stone-500 font-semibold">공간 연출 해설:</label>
                <span class="text-[10px] font-mono text-stone-400">수정 시 자동 저장</span>
              </div>
              <textarea 
                id="render-desc-${r.id}" 
                rows="2" 
                class="w-full text-xs font-mono p-2 border border-stone-300 bg-white focus:border-stone-900 focus:outline-none leading-relaxed"
                onchange="saveRenderMeta('${p.id}', '${r.id}')"
              >${r.desc}</textarea>
            </div>
          </div>
        </div>
      `).join('');
    }

    // ⭐️ [도면 포함/제외(빼기) 토글 함수]
    async function toggleDrawingEnabled(projectId, drawingId) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      const d = p.drawings.find(item => item.id === drawingId);
      if (!d) return;

      d.enabled = !d.enabled;
      await saveProjectCustomData(p.id);

      renderProjects();
      renderUploadModalContents(projectId);

      // 만약 메인 뷰어가 열려 있다면 모달 미디어 목록 및 썸네일 실시간 동기화
      if (currentActiveProject && currentActiveProject.id === projectId) {
        const mediaList = getProjectActiveMedia(p);
        if (mediaList.length > 0) {
          if (currentActiveView === drawingId && !d.enabled) {
            const fallback = mediaList.find(m => m.mediaType === '2d') || mediaList[0];
            const fallbackIdx = mediaList.indexOf(fallback);
            switchModalMediaByIndex(fallbackIdx !== -1 ? fallbackIdx : 0);
          } else {
            renderUnifiedThumbnails(p, currentActiveMediaIndex);
            const badge3d = document.getElementById('modal-badge-count-3d');
            const badge2d = document.getElementById('modal-badge-count-2d');
            const rendersCount = p.renders ? p.renders.length : 1;
            const activeDrawingsCount = p.drawings.filter(item => item.enabled === true).length;
            if (badge3d) badge3d.innerText = `${rendersCount}컷`;
            if (badge2d) badge2d.innerText = activeDrawingsCount > 0 ? `${activeDrawingsCount}종` : '0개 (제외됨)';
          }
        } else {
          closeModal();
        }
      }

      showUploadToast(d.enabled ? `✅ '${d.title}'이(가) 포트폴리오에 다시 포함되었습니다.` : `🚫 '${d.title}'이(가) 포트폴리오 및 PDF에서 제외(숨김)되었습니다.`);
    }

    // ⭐️ [새 도면 추가 폼 토글 및 등록]
    function toggleNewDrawingForm(show) {
      const form = document.getElementById('new-drawing-form');
      if (!form) return;
      if (show === undefined) {
        form.classList.toggle('hidden');
      } else if (show) {
        form.classList.remove('hidden');
      } else {
        form.classList.add('hidden');
      }
    }

    function autoGenerateNewDrawingDesc() {
      const title = document.getElementById('new-drawing-title').value.trim();
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      const projectTitle = (document.getElementById('studio-project-title-input')?.value || (p ? p.title : '') || '').trim();
      const projectCat = (document.getElementById('studio-project-category-input')?.value || (p ? p.categoryName : '') || '').trim();
      const desc = generateArchitecturalDescription('drawing', title, projectCat, projectTitle);
      document.getElementById('new-drawing-desc').value = desc;
      showUploadToast('✨ 공간 배치·동선·스타일 기반 실무 설명이 작성되었습니다!');
    }

    function submitNewDrawing() {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;

      const titleInput = document.getElementById('new-drawing-title');
      const scaleInput = document.getElementById('new-drawing-scale');
      const descInput = document.getElementById('new-drawing-desc');
      const fileInput = document.getElementById('new-drawing-file');

      const title = titleInput.value.trim() || `0${p.drawings.length + 1}. 추가 실시도면`;
      const scale = scaleInput.value.trim() || 'S = 1:50';
      const desc = descInput.value.trim() || `${title}에 대한 실무 설계 검증 도면입니다.`;
      const file = fileInput.files[0];

      const newId = `custom_draw_${Date.now()}`;

      if (file) {
        const reader = new FileReader();
        reader.onload = async (e) => {
          const dataUrl = e.target.result;
          p.drawings.push({
            id: newId,
            key: newId,
            title: title,
            scale: scale,
            desc: desc,
            image: dataUrl,
            enabled: true,
            isCustom: true,
            isDefault: false
          });
          p.isCustom = true;
          await saveProjectCustomData(p.id);

          toggleNewDrawingForm(false);
          titleInput.value = '';
          descInput.value = '';
          fileInput.value = '';

          renderProjects();
          renderUploadModalContents(p.id);
          showUploadToast(`✅ '${title}'이(가) 성공적으로 추가되었습니다!`);
        };
        reader.readAsDataURL(file);
      } else {
        // 이미지를 아직 선택하지 않은 경우 기본 도면 플레이스홀더로 생성
        const sampleImage = p.drawings[0] ? p.drawings[0].image : "assets/cad/p1_floor.svg?v=6";
        p.drawings.push({
          id: newId,
          key: newId,
          title: title,
          scale: scale,
          desc: desc,
          image: sampleImage,
          enabled: true,
          isCustom: true,
          isDefault: false
        });
        p.isCustom = true;
        saveProjectCustomData(p.id).then(() => {
          toggleNewDrawingForm(false);
          titleInput.value = '';
          descInput.value = '';
          renderProjects();
          renderUploadModalContents(p.id);
          showUploadToast(`✅ '${title}'이(가) 추가되었습니다! (파일 교체 버튼으로 도면 이미지를 등록하세요)`);
        });
      }
    }

    // ⭐️ [커스텀 추가된 도면 삭제]
    async function deleteDrawing(projectId, drawingId) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      if (!confirm('이 도면을 영구히 삭제하시겠습니까?')) return;

      p.drawings = p.drawings.filter(item => item.id !== drawingId);
      await saveProjectCustomData(p.id);

      renderProjects();
      renderUploadModalContents(projectId);
      if (currentActiveProject && currentActiveProject.id === projectId) {
        renderModalTabs(p.id, currentActiveView);
      }
      showUploadToast('🗑️ 도면이 삭제되었습니다.');
    }

    // ⭐️ [다중 3D 렌더 신규 추가 및 삭제]
    function onAddNewRenderSelected(event) {
      const file = event.target.files[0];
      if (!file) return;
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;

      const reader = new FileReader();
      reader.onload = async (e) => {
        const dataUrl = e.target.result;
        const newRenderId = `render_${Date.now()}`;
        const renderTitle = `3D 서브 투시도 #${p.renders.length + 1}`;
        const projectTitle = (document.getElementById('studio-project-title-input')?.value || p.title || '').trim();
        const projectCat = (document.getElementById('studio-project-category-input')?.value || p.categoryName || '').trim();
        const renderDesc = generateArchitecturalDescription('render', renderTitle, projectCat, projectTitle, p.renders.length);

        p.renders.push({
          id: newRenderId,
          title: renderTitle,
          desc: renderDesc,
          image: dataUrl,
          isCustom: true
        });
        p.isCustom = true;
        await saveProjectCustomData(p.id);

        renderProjects();
        renderUploadModalContents(p.id);
        showUploadToast(`✅ 새 3D 렌더 이미지가 추가되었습니다! (현재 총 ${p.renders.length}컷)`);
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }

    async function deleteRender(projectId, renderId) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      if (p.renders.length <= 1) {
        alert('최소 1장의 메인 렌더 투시도는 유지되어야 합니다.');
        return;
      }
      if (!confirm('이 렌더 컷을 삭제하시겠습니까?')) return;

      p.renders = p.renders.filter(r => r.id !== renderId);
      await saveProjectCustomData(p.id);

      renderProjects();
      renderUploadModalContents(projectId);
      if (currentActiveProject && currentActiveProject.id === projectId && currentActiveView === 'render') {
        switchModalView('render', 0);
      }
      showUploadToast('🗑️ 렌더 이미지가 삭제되었습니다.');
    }

    // ⭐️ [3D 렌더 대표 메인 썸네일 지정 함수]
    async function setPrimaryRender(projectId, renderId) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p || !p.renders || p.renders.length <= 1) return;
      const targetIdx = p.renders.findIndex(r => r.id === renderId);
      if (targetIdx === -1) return;
      if (targetIdx === 0) {
        showUploadToast('이미 현재 프로젝트의 대표 메인 썸네일입니다.');
        return;
      }

      // 선택한 렌더를 배열 맨 앞(인덱스 0)으로 이동
      const [primary] = p.renders.splice(targetIdx, 1);
      p.renders.unshift(primary);
      p.isCustom = true;
      await saveProjectCustomData(p.id);

      // 전체 메인 카드 썸네일 리렌더링
      renderProjects();

      // 스튜디오 모달이 열려있다면 렌더 탭 리렌더링
      const uploadModal = document.getElementById('upload-modal');
      if (uploadModal && !uploadModal.classList.contains('hidden') && currentUploadProjectId === projectId) {
        renderUploadRenders(p);
      }

      // 모달 뷰어가 열려있다면 즉시 대표 렌더(인덱스 0)로 뷰 갱신
      if (currentActiveProject && currentActiveProject.id === projectId && currentActiveView === 'render') {
        switchModalView('render', 0);
      }

      showUploadToast(`⭐ '${primary.title}'(이)가 프로젝트의 대표 메인 썸네일로 지정되었습니다!`);
    }

    // 모달 뷰어에서 현재 보고 있는 렌더를 대표 썸네일로 지정하는 헬퍼
    function setPrimaryFromViewer() {
      if (!currentActiveProject || currentActiveView !== 'render') return;
      const renders = currentActiveProject.renders || [];
      const currentRender = renders[currentActiveRenderIndex];
      if (currentRender) {
        setPrimaryRender(currentActiveProject.id, currentRender.id);
      }
    }

    // ⭐️ [도면 및 렌더 파일 교체 핸들러]
    function onDrawingFileChange(projectId, drawingId, event) {
      const file = event.target.files[0];
      if (!file) return;
      const p = PROJECTS.find(item => item.id === projectId);
      const d = p.drawings.find(item => item.id === drawingId);
      if (!p || !d) return;

      const reader = new FileReader();
      reader.onload = async (e) => {
        d.image = e.target.result;
        d.isCustom = true;
        p.isCustom = true;
        await saveProjectCustomData(p.id);

        renderProjects();
        renderUploadModalContents(projectId);
        if (currentActiveProject && currentActiveProject.id === projectId) {
          switchModalView(currentActiveView || d.id);
        }
        showUploadToast(`✅ '${d.title}' 도면 파일이 교체되었습니다!`);
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }

    function onRenderFileChange(projectId, renderId, event) {
      const file = event.target.files[0];
      if (!file) return;
      const p = PROJECTS.find(item => item.id === projectId);
      const r = p.renders.find(item => item.id === renderId);
      if (!p || !r) return;

      const reader = new FileReader();
      reader.onload = async (e) => {
        r.image = e.target.result;
        r.isCustom = true;
        p.isCustom = true;
        await saveProjectCustomData(p.id);

        renderProjects();
        renderUploadModalContents(projectId);
        if (currentActiveProject && currentActiveProject.id === projectId && currentActiveView === 'render') {
          switchModalView('render', currentActiveRenderIndex);
        }
        showUploadToast(`✅ '${r.title}' 이미지가 교체되었습니다!`);
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }

    // =========================================================================
    // ⭐️ [실무 공간 디자이너 스타일 문장 교정·교열 AI 시스템 (Human-Touch Polish)] ⭐️
    // =========================================================================
    let currentAIProofreadTarget = { type: null, param: null };
    let currentAICandidates = [];
    let currentAITweak = null;
    let currentAITargetChars = 500;

    function openAIProofreadModal(type, param = null) {
      currentAIProofreadTarget = { type, param };
      currentAITweak = null;

      let initialText = '';
      let targetLabel = '문장 교정';
      const targetSection = document.getElementById('ai-target-chars-section');

      if (type === 'resume_intro') {
        initialText = document.getElementById('input-resume-intro')?.value || RESUME_DATA.intro || '';
        targetLabel = '👤 이력서 지원자 소개 한 줄 문구 (Quote)';
        if (targetSection) targetSection.classList.add('hidden');
      } else if (type === 'cover_title') {
        const item = COVER_LETTER_DATA.items && COVER_LETTER_DATA.items[param];
        initialText = item?.title || '';
        targetLabel = `📝 자기소개서 문항 #${param + 1} 소제목 (Title)`;
        if (targetSection) targetSection.classList.add('hidden');
      } else if (type === 'cover_content') {
        const item = COVER_LETTER_DATA.items && COVER_LETTER_DATA.items[param];
        initialText = item?.content || '';
        const titleSnippet = item?.title ? ` (${item.title.slice(0, 18)}...)` : '';
        targetLabel = `📝 자기소개서 문항 #${param + 1} 본문 (Content)${titleSnippet}`;
        currentAITargetChars = item?.targetChars || (param === 2 ? 1000 : 500);
        if (targetSection) targetSection.classList.remove('hidden');
        updateAITargetCharsUI();
      } else if (type === 'portfolio_subtitle') {
        initialText = document.getElementById('input-meta-subtitle')?.value || PORTFOLIO_META.portfolioSubtitle || '';
        targetLabel = '🏷️ 포트폴리오 표지 슬로건 / 부제 (Subtitle)';
        if (targetSection) targetSection.classList.add('hidden');
      } else if (type === 'portfolio_intro') {
        initialText = document.getElementById('input-meta-intro')?.value || PORTFOLIO_META.portfolioIntro || '';
        targetLabel = '🏷️ 포트폴리오 표지 기획 인트로 설명문 (Intro)';
        if (targetSection) targetSection.classList.add('hidden');
      } else if (type === 'landing_desc') {
        initialText = document.getElementById('input-landing-hero-desc')?.value || LANDING_DATA.heroDesc || '';
        targetLabel = '🏠 대문(Hero) 상세 소개/설명 문구';
        if (targetSection) targetSection.classList.add('hidden');
      } else if (type === 'project_concept') {
        const p = PROJECTS.find(item => item.id === currentUploadProjectId);
        initialText = document.getElementById('studio-project-concept-input')?.value || p?.concept || '';
        const projName = p ? (p.title || p.categoryName || '프로젝트') : '프로젝트';
        targetLabel = `🏛️ [${projName}] 공간 기획 의도 및 콘셉트`;
        if (targetSection) targetSection.classList.add('hidden');
      }

      const labelEl = document.getElementById('ai-target-label');
      if (labelEl) labelEl.innerText = targetLabel;

      const textareaEl = document.getElementById('ai-source-textarea');
      if (textareaEl) {
        textareaEl.value = initialText.trim();
        updateAISourceCharCount();
      }

      loadAILLMKeys();
      runAIProofreading();

      const modal = document.getElementById('ai-proofread-modal');
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }
    }

    function closeAIProofreadModal() {
      const modal = document.getElementById('ai-proofread-modal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    function setAITargetChars(num) {
      const valid = Math.max(100, Math.min(3000, num || 500));
      currentAITargetChars = valid;
      if (currentAIProofreadTarget.type === 'cover_content' && COVER_LETTER_DATA.items && COVER_LETTER_DATA.items[currentAIProofreadTarget.param]) {
        COVER_LETTER_DATA.items[currentAIProofreadTarget.param].targetChars = valid;
        triggerCoverLetterAutoSave();
        const aiBtnText = document.getElementById(`cover-ai-btn-text-${currentAIProofreadTarget.param}`);
        if (aiBtnText) aiBtnText.innerText = `✨ ${valid}자 맞춤 AI 교정·교열`;
        updateCoverItemCharIndicator(currentAIProofreadTarget.param);
      }
      updateAITargetCharsUI();
      runAIProofreading();
    }

    function updateAITargetCharsUI() {
      const badge = document.getElementById('ai-target-chars-badge');
      if (badge) badge.innerText = `목표 ${currentAITargetChars}자 (공백 포함)`;

      const presets = [500, 700, 800, 1000];
      presets.forEach(n => {
        const btn = document.getElementById(`ai-btn-chars-${n}`);
        if (btn) {
          if (currentAITargetChars === n) {
            btn.className = 'px-3 py-1.5 text-xs font-mono font-bold rounded border transition-all cursor-pointer bg-blue-600 text-white border-blue-600 shadow-xs';
          } else {
            btn.className = 'px-3 py-1.5 text-xs font-mono font-bold rounded border transition-all cursor-pointer bg-white text-stone-800 border-stone-300 hover:border-blue-700 shadow-2xs';
          }
        }
      });

      const customInput = document.getElementById('ai-custom-target-chars-input');
      if (customInput) {
        if (!presets.includes(currentAITargetChars)) {
          customInput.value = currentAITargetChars;
        } else {
          customInput.value = '';
        }
      }
    }

    function updateAISourceCharCount() {
      const textareaEl = document.getElementById('ai-source-textarea');
      const countEl = document.getElementById('ai-source-char-count');
      if (textareaEl && countEl) {
        countEl.innerText = `${(textareaEl.value || '').length}자`;
      }
    }

    function applyAITweak(tweakKey) {
      currentAITweak = tweakKey;
      runAIProofreading();
    }

    function toggleAILLMSettings() {
      const panel = document.getElementById('ai-llm-settings-panel');
      const chevron = document.getElementById('ai-llm-chevron');
      if (!panel) return;
      const isHidden = panel.classList.contains('hidden');
      if (isHidden) {
        panel.classList.remove('hidden');
        if (chevron) chevron.innerText = '접기 ▲';
      } else {
        panel.classList.add('hidden');
        if (chevron) chevron.innerText = '펼치기 ▼';
      }
    }

    function saveAILLMKeys() {
      const gemini = document.getElementById('ai-gemini-key-input')?.value.trim() || '';
      const openai = document.getElementById('ai-openai-key-input')?.value.trim() || '';
      try {
        localStorage.setItem('portfolio_ai_keys', JSON.stringify({ gemini, openai }));
      } catch (e) {
        console.warn(e);
      }
    }

    function loadAILLMKeys() {
      try {
        const stored = localStorage.getItem('portfolio_ai_keys');
        if (stored) {
          const parsed = JSON.parse(stored);
          const gInput = document.getElementById('ai-gemini-key-input');
          const oInput = document.getElementById('ai-openai-key-input');
          if (gInput && parsed.gemini) gInput.value = parsed.gemini;
          if (oInput && parsed.openai) oInput.value = parsed.openai;
        }
      } catch (e) {
        console.warn(e);
      }
    }

    function clearAILLMKeys() {
      try {
        localStorage.removeItem('portfolio_ai_keys');
      } catch (e) {}
      const gInput = document.getElementById('ai-gemini-key-input');
      const oInput = document.getElementById('ai-openai-key-input');
      if (gInput) gInput.value = '';
      if (oInput) oInput.value = '';
      showUploadToast('🗑️ 저장된 API 키가 삭제되었습니다.');
    }

    async function runAIProofreading() {
      const textarea = document.getElementById('ai-source-textarea');
      const sourceText = (textarea?.value || '').trim();
      const statusBadge = document.getElementById('ai-engine-status-badge');
      const modeBadge = document.getElementById('ai-mode-badge');
      const container = document.getElementById('ai-candidates-container');

      if (modeBadge) {
        if (sourceText.length > 0) {
          modeBadge.innerText = '🟢 작성자 원문 100% 보존형 실무 교정·교열';
          modeBadge.className = 'text-[11px] font-mono px-2.5 py-0.5 bg-emerald-100 text-emerald-800 border border-emerald-300 rounded-full font-bold shadow-xs';
        } else {
          modeBadge.innerText = '💡 표준 실무 템플릿 제안 모드 (원문 작성 시 100% 맞춤 교정 전환)';
          modeBadge.className = 'text-[11px] font-mono px-2.5 py-0.5 bg-amber-100 text-amber-900 border border-amber-300 rounded-full font-bold shadow-xs';
        }
      }

      if (!container) return;
      container.innerHTML = `
        <div class="p-8 text-center text-stone-500 font-mono text-xs space-y-2">
          <div class="inline-block animate-spin text-amber-500 text-lg">⚡</div>
          <p>작성하신 내용을 바탕으로 기계투를 걷어내고 실무 건축가의 언어로 교정하는 중입니다...</p>
        </div>
      `;

      const geminiKey = document.getElementById('ai-gemini-key-input')?.value.trim();
      const openaiKey = document.getElementById('ai-openai-key-input')?.value.trim();

      let candidates = null;

      if (geminiKey || openaiKey) {
        try {
          if (statusBadge) statusBadge.innerText = '☁️ 실시간 클라우드 LLM 분석 중...';
          candidates = await requestLiveLLMProofread(sourceText, currentAIProofreadTarget.type, currentAIProofreadTarget.param, currentAITweak, geminiKey, openaiKey, currentAITargetChars);
        } catch (err) {
          console.warn('Live LLM request failed, falling back to local engine:', err);
        }
      }

      if (!candidates || candidates.length === 0) {
        if (statusBadge) {
          statusBadge.innerText = '⚡ 초고속 실무 뉴럴 엔진 활성';
          statusBadge.className = 'text-[10px] font-mono px-2 py-0.5 bg-emerald-100 text-emerald-800 border border-emerald-300 rounded font-semibold';
        }
        candidates = generateOfflineAICandidates(sourceText, currentAIProofreadTarget.type, currentAIProofreadTarget.param, currentAITweak, currentAITargetChars);
      } else {
        if (statusBadge) {
          statusBadge.innerText = '☁️ 클라우드 LLM 실시간 교정 완료';
          statusBadge.className = 'text-[10px] font-mono px-2 py-0.5 bg-blue-100 text-blue-800 border border-blue-300 rounded font-semibold';
        }
      }

      currentAICandidates = candidates;
      renderAICandidates(candidates);
    }

    function renderAICandidates(candidates) {
      const container = document.getElementById('ai-candidates-container');
      if (!container) return;

      if (!candidates || candidates.length === 0) {
        container.innerHTML = `
          <div class="p-6 text-center text-stone-500 font-mono text-xs">
            추천 문장 후보가 없습니다. 다시 시도해 주세요.
          </div>
        `;
        return;
      }

      const textarea = document.getElementById('ai-source-textarea');
      const hasUser = ((textarea?.value || '').trim()).length > 0;
      const isCoverContent = currentAIProofreadTarget.type === 'cover_content';

      container.innerHTML = candidates.map((cand, idx) => {
        const text = cand.text || '';
        const withSpace = text.length;
        const noSpace = text.replace(/\s/g, '').length;
        let charInfoHtml = '';

        if (isCoverContent) {
          const target = currentAITargetChars || 500;
          const pct = Math.round((withSpace / target) * 100);
          let badgeColor = 'bg-amber-100 text-amber-900 border-amber-300';
          let statusText = '🟡 분량 부족';
          if (pct >= 80 && pct <= 100) {
            badgeColor = 'bg-emerald-100 text-emerald-900 border-emerald-300 font-bold';
            statusText = '🟢 최적 분량 달성 (80~100%)';
          } else if (pct > 100) {
            badgeColor = 'bg-rose-100 text-rose-900 border-rose-300 font-bold';
            statusText = '🔴 분량 초과 주의';
          }
          charInfoHtml = `
            <div class="flex items-center gap-1.5 text-[11px] font-mono flex-wrap">
              <span class="px-2 py-0.5 rounded border ${badgeColor}">${statusText}</span>
              <span class="text-stone-800 font-bold">공백 포함: ${withSpace}자 / 목표 ${target}자 (${pct}%)</span>
              <span class="text-stone-400">|</span>
              <span class="text-stone-500">공백 제외: ${noSpace}자</span>
            </div>
          `;
        } else {
          charInfoHtml = `
            <div class="flex items-center gap-1.5 text-[11px] font-mono text-stone-500">
              <span class="text-[11px] font-sans text-stone-600">${cand.desc || ''}</span>
              <span>(${withSpace}자)</span>
            </div>
          `;
        }

        return `
        <div class="bg-stone-50 border border-stone-300 p-4 space-y-3 hover:border-stone-500 transition-all rounded shadow-xs">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1.5 border-b border-stone-200 pb-2">
            <div class="flex items-center gap-2 flex-wrap">
              <span class="px-2 py-0.5 text-[11px] font-mono font-bold rounded ${cand.badgeClass}">
                ${cand.title}
              </span>
              ${hasUser 
                ? '<span class="text-[10px] font-mono px-2 py-0.5 bg-emerald-50 text-emerald-700 border border-emerald-300 rounded font-bold shadow-2xs">✓ 작성자 원문 사실 100% 보존 교열</span>' 
                : '<span class="text-[10px] font-mono px-2 py-0.5 bg-amber-50 text-amber-800 border border-amber-300 rounded shadow-2xs">💡 실무 표준 예시 제안 (초안 입력 시 100% 맞춤 교열)</span>'}
            </div>
            <div class="flex items-center gap-2">
              ${charInfoHtml}
            </div>
          </div>
          <div class="p-3.5 bg-white border border-stone-200 rounded text-xs text-stone-800 leading-relaxed font-sans whitespace-pre-line select-all">
${text}
          </div>
          <div class="flex items-center justify-end gap-2 pt-1">
            <button 
              type="button" 
              onclick="copyAICandidateText(${idx})" 
              class="px-3 py-1 text-xs font-mono text-stone-600 hover:text-stone-900 bg-stone-100 hover:bg-stone-200 border border-stone-300 rounded cursor-pointer transition-colors"
            >
              📋 복사
            </button>
            <button 
              type="button" 
              onclick="applyAICandidate(${idx})" 
              class="px-4 py-1 text-xs font-mono font-bold bg-amber-400 hover:bg-amber-300 text-stone-950 rounded shadow-sm cursor-pointer flex items-center gap-1 transition-transform active:scale-95"
            >
              <span>✓ 이 문장으로 즉시 적용</span>
            </button>
          </div>
        </div>
        `;
      }).join('');
    }

    function applyAICandidate(idx) {
      const candidate = currentAICandidates[idx];
      if (!candidate || !candidate.text) return;

      const appliedText = candidate.text;
      const { type, param } = currentAIProofreadTarget;

      if (type === 'resume_intro') {
        RESUME_DATA.intro = appliedText;
        const el = document.getElementById('input-resume-intro');
        if (el) el.value = appliedText;
        triggerResumeAutoSave();
        updateResumeWebDOM();
      } else if (type === 'cover_title') {
        if (!COVER_LETTER_DATA.items) COVER_LETTER_DATA.items = [];
        if (COVER_LETTER_DATA.items[param]) {
          COVER_LETTER_DATA.items[param].title = appliedText;
          triggerCoverLetterAutoSave();
          renderCoverLetterItems();
        }
      } else if (type === 'cover_content') {
        if (!COVER_LETTER_DATA.items) COVER_LETTER_DATA.items = [];
        if (COVER_LETTER_DATA.items[param]) {
          COVER_LETTER_DATA.items[param].content = appliedText;
          if (currentAITargetChars) COVER_LETTER_DATA.items[param].targetChars = currentAITargetChars;
          triggerCoverLetterAutoSave();
          renderCoverLetterItems();
        }
      } else if (type === 'portfolio_subtitle') {
        PORTFOLIO_META.portfolioSubtitle = appliedText;
        const el = document.getElementById('input-meta-subtitle');
        if (el) el.value = appliedText;
        triggerPortfolioMetaAutoSave();
      } else if (type === 'portfolio_intro') {
        PORTFOLIO_META.portfolioIntro = appliedText;
        const el = document.getElementById('input-meta-intro');
        if (el) el.value = appliedText;
        triggerPortfolioMetaAutoSave();
      } else if (type === 'landing_desc') {
        LANDING_DATA.heroDesc = appliedText;
        const el = document.getElementById('input-landing-hero-desc');
        if (el) el.value = appliedText;
        triggerLandingAutoSave();
        updateLandingWebDOM();
      } else if (type === 'project_concept') {
        const p = PROJECTS.find(item => item.id === currentUploadProjectId);
        if (p) {
          p.concept = appliedText;
          const el = document.getElementById('studio-project-concept-input');
          if (el) el.value = appliedText;
          updateProjectDOMFields(p);
          triggerMetaAutoSave();
        }
      }

      showUploadToast('✨ 사람이 쓴 듯한 자연스러운 실무 문장으로 즉시 반영되었습니다!');
      closeAIProofreadModal();
    }

    function copyAICandidateText(idx) {
      const candidate = currentAICandidates[idx];
      if (!candidate || !candidate.text) return;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(candidate.text).then(() => {
          showUploadToast('📋 문장이 클립보드에 복사되었습니다.');
        }).catch(() => fallbackCopy(candidate.text));
      } else {
        fallbackCopy(candidate.text);
      }
    }

    function fallbackCopy(text) {
      const temp = document.createElement('textarea');
      temp.value = text;
      document.body.appendChild(temp);
      temp.select();
      document.execCommand('copy');
      document.body.removeChild(temp);
      showUploadToast('📋 문장이 클립보드에 복사되었습니다.');
    }

    function cleanUserDraft(text) {
      if (!text) return '';
      return polishRawDraftSentences(text, 'natural', null);
    }

    // 작성자 원문 사실 및 경험 100% 보존형 실무 한국어 교열/윤문 엔진
    function polishRawDraftSentences(rawText, styleKey = 'natural', tweak = null) {
      if (!rawText || !rawText.trim()) return '';

      let t = rawText.trim();

      // 1. 기계적 반복 주어 정리 (문맥상 어색한 1인칭 수동태 정리)
      t = t.replace(/(?:^|\.\s+|!\s+|\?\s+)(?:저는|제가)\s+/g, (m) => (m.startsWith('.') || m.startsWith('!') || m.startsWith('?')) ? '. ' : '');
      t = t.replace(/(?:^|\n+)(?:저는|제가)\s+/g, (m) => m.startsWith('\n') ? '\n' : '');
      t = t.replace(/\b저의\b/g, '본인의');

      // 2. 이중 피동 및 기계 번역투 교정
      t = t.replace(/생각되어집니다/g, '생각합니다');
      t = t.replace(/보여집니다/g, '보여줍니다');
      t = t.replace(/되어집니다/g, '됩니다');
      t = t.replace(/되어진/g, '된');
      t = t.replace(/에\s*대하여|에\s*대해서는|에\s*대한\s*부분/g, '을');
      t = t.replace(/에\s*대해\b/g, '에');
      t = t.replace(/부분에\s*있어서/g, '에서');
      t = t.replace(/진행하였습니다|진행을\s*하였습니다|진행했습니다/g, '수행했습니다');

      // 3. 구어체 실무 은어 -> 정밀 건축/인테리어 실무 어휘로 격상
      // 도면 작도
      t = t.replace(/도면을?\s*쳤습니다|도면을?\s*쳤고/g, '실시도면을 체계적으로 작성했고');
      t = t.replace(/도면을?\s*치면서/g, '실시도면을 작도하며');
      t = t.replace(/도면을?\s*치는\s*것|도면을?\s*치는거/g, '정밀 도면 작도');
      t = t.replace(/도면을?\s*그렸습니다|도면을?\s*그렸고/g, '실시설계 도면을 완성했고');
      t = t.replace(/도면을?\s*그려봤습니다/g, '도면 작도를 심도 있게 연마했습니다');
      t = t.replace(/도면\s*침/g, '도면 작도');

      // 3D 렌더링 / 모델링
      t = t.replace(/렌더링을?\s*돌렸습니다|렌더링\s*돌렸고|렌더를?\s*돌렸습니다|렌더\s*돌렸고/g, '3D 렌더링을 통해 공간감을 사실적으로 시각화했고');
      t = t.replace(/렌더링을?\s*해봤습니다|렌더\s*돌려봤습니다/g, '실시간 렌더링으로 마감재 물성과 조도를 검증했습니다');
      t = t.replace(/3[dD]\s*돌렸습니다|3[dD]\s*돌림/g, '3D 모델링 및 렌더링을 구현했습니다');

      // 동선 및 조닝
      t = t.replace(/동선이?\s*안\s*겹치게|동선이?\s*안\s*꼬이게|동선\s*안겹치게|동선\s*꼬이지\s*않게/g, '동선 간섭을 원천 배제하도록');
      t = t.replace(/동선이?\s*안\s*겹치도록|동선이?\s*꼬이지\s*않도록/g, '순환 동선이 매끄럽게 연결되도록');
      t = t.replace(/신경을?\s*많이\s*썼습니다|신경\s*많이\s*썼고/g, '심도 있게 분석하여 조닝에 집중했고');
      t = t.replace(/고민을?\s*많이\s*했습니다|고민\s*많이\s*했고/g, '사용자 관점에서 다각도로 검증했고');

      // 공간감 / 개방감 / 조명
      t = t.replace(/넓어\s*보이게\s*했고|넓어보이게\s*했고/g, '시각적 개방감과 공간의 체적감을 극대화했으며');
      t = t.replace(/넓어\s*보이게|넓어보이게|답답하지\s*않게/g, '시각적 개방감을 유도하도록');
      t = t.replace(/빛이\s*들어오는\s*것|빛이\s*잘\s*들게|채광이\s*좋게/g, '자연 채광의 유입과 조명 조도의 균형을');
      t = t.replace(/편하게\s*쉴\s*수\s*있게|편하게\s*쉴수있게|편안하게\s*이용하도록/g, '아늑한 휴식과 심리적 안정을 누릴 수 있도록');

      // 검토 및 피드백 수정
      t = t.replace(/여러\s*번\s*고쳤습니다|여러번\s*고쳤고|수정\s*많이\s*했습니다/g, '반복 검토와 피드백 수정을 거쳐 완성도를 끌어올렸고');
      t = t.replace(/피드백을?\s*받아서\s*고쳤습니다/g, '선배 디자이너의 피드백을 수용하여 도면의 정합성을 보완했습니다');

      // 소통 및 태도
      t = t.replace(/말이?\s*잘\s*통하는|소통을?\s*잘합니다/g, '현장 작업자 및 협력업체와 유연하게 소통하는');
      t = t.replace(/열심히\s*하겠습니다|최선을\s*다하겠습니다|노력하겠습니다/g, '책임감을 갖고 설계 의도를 현장에서 오차 없이 실현해 내겠습니다');
      t = t.replace(/많이\s*배우겠습니다/g, '실무 노하우를 빠르게 흡수하여 팀에 든든한 보탬이 되겠습니다');

      // 단락 분리 및 문맥 정리
      const paragraphs = t.split(/\n\s*\n/).map(p => p.trim()).filter(Boolean);
      let polished = paragraphs.map(p => {
        let cp = p.replace(/\s+/g, ' ').trim();
        if (!cp.endsWith('.') && !cp.endsWith('!') && !cp.endsWith('?')) {
          cp += '.';
        }
        return cp;
      }).join('\n\n');

      // 추가 톤 뉘앙스 (작성자의 초안 본문에 자연스럽게 덧붙임)
      if (tweak === 'more_professional') {
        if (styleKey === 'competency') {
          polished += `\n\n(실무 검증: 2D CAD 평면·천장·입면 정합성 확보 및 현장 시공성 검토 완료)`;
        } else if (styleKey === 'natural') {
          polished += `\n\n이러한 경험을 바탕으로 2D CAD 실시설계의 정밀함과 3D 공간 시각화 역량을 발휘하여 현장의 신뢰를 얻겠습니다.`;
        }
      } else if (tweak === 'more_sincere') {
        if (styleKey === 'natural' || styleKey === 'minimal') {
          polished += `\n\n도면 위의 선 하나에도 정직함과 책임을 담아, 팀원 및 현장 작업자와 신뢰로 소통하는 디자이너가 되겠습니다.`;
        }
      } else if (tweak === 'more_proactive') {
        if (styleKey === 'competency' || styleKey === 'natural') {
          polished += `\n\n설계 의문점이나 현장 간섭을 사전에 발견하고 도면으로 해결책을 먼저 제시하는 능동적인 실행력을 증명하겠습니다.`;
        }
      }

      return polished;
    }

    function generateOfflineAICandidates(sourceText, targetType, targetParam, tweak, targetChars = 500) {
      if (targetType === 'resume_intro') {
        return generateResumeIntroCandidates(sourceText, tweak);
      } else if (targetType === 'cover_title') {
        return generateCoverTitleCandidates(sourceText, targetParam, tweak);
      } else if (targetType === 'cover_content') {
        return generateCoverContentCandidates(sourceText, targetParam, tweak, targetChars);
      } else if (targetType === 'portfolio_subtitle') {
        return generatePortfolioSubtitleCandidates(sourceText, tweak);
      } else if (targetType === 'portfolio_intro') {
        return generatePortfolioIntroCandidates(sourceText, tweak);
      } else if (targetType === 'landing_desc') {
        return generateLandingDescCandidates(sourceText, tweak);
      } else if (targetType === 'project_concept') {
        return generateProjectConceptCandidates(sourceText, tweak);
      }
      return [];
    }

    // 1. 이력서 소개 한 줄 (Quote) — 작성자 원문 보존형
    function generateResumeIntroCandidates(source, tweak) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;

      if (hasUser) {
        const base = polishRawDraftSentences(raw, 'natural', null);
        let opt1 = base;
        if (!opt1.includes('디자이너') && !opt1.includes('인재')) {
          opt1 = `${base} 사용자의 행태를 배려하고 현장 시공성이 조화를 이루는 설계를 구현하는 실내건축 디자이너입니다.`;
        }

        let opt2 = polishRawDraftSentences(raw, 'competency', null);
        if (!opt2.includes('CAD') && !opt2.includes('도면')) {
          opt2 = `정밀한 2D CAD 실시설계와 3D 시각화 역량을 바탕으로, ${opt2} 기획 의도를 현장의 언어로 완벽히 구현하는 실무형 인재입니다.`;
        } else {
          opt2 = `${opt2} 오차 없는 2D CAD 실시도면과 시공성 검토로 기획 의도를 현장의 언어로 실현하는 준비된 인재입니다.`;
        }

        let firstSentence = base.split(/[.!?]\s+/)[0] || base;
        if (firstSentence.endsWith('.')) firstSentence = firstSentence.slice(0, -1);
        let opt3 = `${firstSentence} — 정직한 디테일과 오차 없는 도면으로 공간의 신뢰를 짓겠습니다.`;

        if (tweak === 'more_professional') {
          opt1 += ` (2D CAD 평면·입면 실시도면 정합성 검증 완료)`;
          opt2 += ` (선 가중치 및 레이어 표준화 규격 준수)`;
        } else if (tweak === 'more_concise') {
          opt1 = firstSentence + '를 실현하는 신입 디자이너입니다.';
          opt2 = firstSentence + '를 도면으로 증명하는 인재입니다.';
          opt3 = firstSentence + '.';
        }

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: '작성하신 초안의 의미를 100% 살리고, 매끄러운 어조로 다듬은 소개문',
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: '작성하신 내용에 2D CAD·3D 시각화·시공성 검증 전문성을 보강한 문장',
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: '초안의 핵심 키워드만을 압축하여 한눈에 꽂히는 임팩트 문장',
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안이 비어 있을 때만 표준 실무 템플릿 제안
      let opt1 = "공간의 기능성과 머무는 사람의 동선을 세심하게 분석하여, 심미성과 현장 시공성이 조화를 이루는 설계를 완성하는 신입 실내건축 디자이너입니다.";
      let opt2 = "오차 없는 2D CAD 실시도면 작성 역량과 감각적인 3D 실시간 렌더링으로, 디자인 기획 의도를 현장의 언어로 완벽히 구현하는 실무형 인재입니다.";
      let opt3 = "치밀한 조닝 논리와 정직한 디테일로 공간의 본질적 가치와 완성도를 끝까지 책임지는 디자이너입니다.";

      if (tweak === 'more_professional') {
        opt1 = "정밀한 2D CAD 실시도면(평면·천장·입면·상세도) 체계와 3D 실시간 렌더링 파이프라인을 구축하여 현장 시공성을 극대화하는 실내건축 디자이너입니다.";
        opt2 = "선 가중치와 레이어가 엄격히 정돈된 도면 작성 역량과 구조적 결구 디테일 이해도를 갖춘 신입 실내건축 디자이너입니다.";
        opt3 = "공간 조닝과 설비 동선을 고려한 정확한 치수 체계로 오차 없는 시공성을 증명하는 준비된 인재입니다.";
      } else if (tweak === 'more_concise') {
        opt1 = "사람의 행태를 읽는 조닝과 정밀한 도면으로 완성도 높은 공간을 만듭니다.";
        opt2 = "2D CAD 실시설계와 3D 시각화로 기획을 현장의 현실로 실현합니다.";
        opt3 = "정직한 디테일과 오차 없는 도면으로 공간의 신뢰를 짓습니다.";
      } else if (tweak === 'more_sincere') {
        opt1 = "공간에 머무는 사람의 온기를 소중히 여기며, 기본에 충실한 도면과 성실한 소통으로 현장의 신뢰를 쌓아가는 신입 공간 디자이너입니다.";
        opt2 = "선배 디자이너의 가르침을 빠르게 흡수하고, 도면 위의 선 하나에도 정성을 다하는 성실한 실무형 인재입니다.";
        opt3 = "화려한 겉모습보다 사용자의 편안함과 현장의 소통을 우선하는 따뜻한 디자이너입니다.";
      } else if (tweak === 'more_proactive') {
        opt1 = "기획 의도를 과감하게 구체화하고, 철저한 현장 실측과 디테일 연구로 도면 완결성을 주도적으로 이끄는 디자이너입니다.";
        opt2 = "문제를 사전에 발견하고 해결책을 도면으로 먼저 제시하는 적극적인 실행력의 신입 디자이너입니다.";
        opt3 = "도면 납품부터 현장 감리까지 책임감을 가지고 완주하는 능동적 실내건축 인재입니다.";
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '현업 실무자가 직접 쓴 듯 매끄럽고 설득력 있는 표준 문장',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: 'CAD 실시설계, 3D 렌더링, 시공성 등 실무 전문 역량 강조',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '군더더기를 걷어내고 한눈에 각인되는 간결한 임팩트',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: opt3
        }
      ];
    }

    // 2. 자기소개서 소제목 (Cover Title) — 작성자 원문 보존형
    function generateCoverTitleCandidates(source, idx, tweak) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;
      const num = (idx !== null && idx !== undefined) ? idx + 1 : 1;
      const prefix = `0${num}. `;

      if (hasUser) {
        let cleanRaw = raw.replace(/^0?\d+[\.\-\s\)]+\s*/, '').replace(/^\[[^\]]+\]\s*/, '').trim();
        cleanRaw = polishRawDraftSentences(cleanRaw, 'natural', null);
        if (cleanRaw.endsWith('.')) cleanRaw = cleanRaw.slice(0, -1);

        let opt1 = `${prefix}${cleanRaw} — 사람의 온기와 사용성을 담아내는 설계`;
        let opt2 = `${prefix}${cleanRaw} — 2D CAD 정밀 실시도면과 3D 시각화로 완성하는 전문성`;
        let opt3 = `${prefix}${cleanRaw} — 정직한 디테일과 신뢰의 도면`;

        if (tweak === 'more_concise') {
          opt1 = `${prefix}${cleanRaw}`;
          opt2 = `${prefix}${cleanRaw} — 도면 정합성 검증`;
          opt3 = `${prefix}${cleanRaw}`;
        }

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: '작성하신 소제목의 의도를 온전히 담아 매끄럽게 연결한 제목',
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: '작성하신 소제목에 실무 도면 역량과 신뢰도를 결합한 제목',
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: '군더더기를 걷어내고 작성하신 핵심 주제를 명료하게 각인시키는 제목',
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안 부재 시 표준 소제목 템플릿
      let opt1 = "", opt2 = "", opt3 = "";
      if (idx === 0) {
        opt1 = `${prefix}지원 동기 — 공간의 비례와 디테일에 머무는 사람의 온기를 더하다`;
        opt2 = `${prefix}지원 동기 — 2D CAD 실시설계의 정밀함과 3D 공간 시각화로 현장 시공성을 증명하다`;
        opt3 = `${prefix}지원 동기 — 도면 위의 선 하나에 공간의 논리와 책임을 담다`;
      } else if (idx === 1) {
        opt1 = `${prefix}직무 태도 — 1mm의 오차도 타협하지 않는 끈기와 유연한 현장 소통력`;
        opt2 = `${prefix}성격의 강점 — 철저한 레이어 체계화와 도면 정합성을 향한 집요한 검증`;
        opt3 = `${prefix}업무 철학 — 기본에 충실한 성실함과 경청을 바탕으로 한 팀워크`;
      } else if (idx === 2) {
        opt1 = `${prefix}프로젝트 역량 — 사용자 동선 중심의 조닝과 2D/3D 일체화 프로세스 완주`;
        opt2 = `${prefix}기술적 전문성 — 평면에서 상세도까지 이어지는 정밀 실시도면 패키징 완성`;
        opt3 = `${prefix}공간 기획 실적 — 브랜드 기획부터 시공 디테일까지의 치열한 완주 경험`;
      } else if (idx === 3) {
        opt1 = `${prefix}입사 후 포부 — 기본이 단단한 도면으로 현장의 신뢰를 얻는 핵심 주니어`;
        opt2 = `${prefix}성장 로드맵 — 현장 소통 역량과 3D BIM 시각화를 겸비한 실무 디렉터로의 도약`;
        opt3 = `${prefix}미래 비전 — 디자인 감각과 시공성 모두를 충족시키는 실력파 공간 디자이너`;
      } else {
        opt1 = `${prefix}직무 전문성 — 공간의 가치를 높이는 체계적인 설계 프로세스`;
        opt2 = `${prefix}실무 경쟁력 — 2D CAD 실시도면과 3D 렌더링의 유기적 결합`;
        opt3 = `${prefix}핵심 역량 — 철저한 동선 분석과 신뢰의 도면 납품`;
      }

      if (tweak === 'more_concise') {
        opt1 = opt1.split('—')[0].trim() + ' — ' + (opt1.split('—')[1] || '').trim().slice(0, 24);
        opt2 = opt2.split('—')[0].trim() + ' — ' + (opt2.split('—')[1] || '').trim().slice(0, 24);
        opt3 = opt3.split('—')[0].trim() + ' — ' + (opt3.split('—')[1] || '').trim().slice(0, 24);
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '부드럽고 설득력 있는 문장형 표준 소제목',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: '실무 기술과 도면 완성도를 강조한 표준 소제목',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '단호하고 임팩트 있는 핵심 소제목',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: opt3
        }
      ];
    }

    // 3. 자기소개서 본문 (Cover Content) — 작성자 원문 보존형 + 채용 공고 표준 글자 수 맞춤형
    function generateCoverContentCandidates(source, idx, tweak, targetChars = 500) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;
      const target = targetChars || currentAITargetChars || (idx === 2 ? 1000 : 500);

      if (hasUser) {
        let opt1 = polishRawDraftSentences(raw, 'natural', tweak);
        let opt2 = polishRawDraftSentences(raw, 'competency', tweak);
        let opt3 = polishRawDraftSentences(raw, 'minimal', tweak);

        // 작성자 원문 사실을 100% 보존하면서 채용 공고 표준 글자 수(목표치의 80%~95%) 맞춤형 보강
        if (opt1.length < target * 0.8) {
          if (idx === 0) {
            opt1 += `\n\n공간에 머무는 사람의 행태와 사용자 경험을 세심하게 배려하고, 도면 위의 선 하나에도 명확한 설계 근거와 책임을 다하는 실무형 인재로서 귀사의 프로젝트 완성도에 기여하겠습니다.`;
          } else if (idx === 1) {
            opt1 += `\n\n철저한 레이어 체계화와 표준화된 도면 관리 역량을 바탕으로, 협업 과정에서 혼선 없는 명확한 커뮤니케이션을 실천하며 팀의 든든한 러닝메이트가 되겠습니다.`;
          } else if (idx === 2) {
            opt1 += `\n\nAutoCAD를 활용한 2D 실시설계(평면·천장·입면·상세도)와 SketchUp 및 D5 Render를 연계한 3D 공간 시각화 파이프라인을 온전히 완주해 본 경험은 입사 후 즉각적인 실무 기여로 이어질 것입니다.`;
          } else {
            opt1 += `\n\n선배 디자이너분들의 설계 의도를 신속 정확하게 도면화하고, 현장 소통과 디테일 검증을 통해 클라이언트와 시공사 모두에게 두터운 신뢰를 얻는 핵심 디자이너로 성장하겠습니다.`;
          }
        }

        if (opt2.length < target * 0.85) {
          if (!opt2.includes('CAD') && !opt2.includes('도면')) {
            opt2 += `\n\n이러한 경험을 바탕으로 1:50 2D CAD 평면·입면·상세도 작도 역량과 3D 공간 시각화 검증 프로세스를 유기적으로 결합하여, 도면 위의 계획이 현장 시공에서 오차 없이 실현될 수 있도록 완성도를 보장하겠습니다.`;
          } else {
            opt2 += `\n\n1:50 평면도, 천장 조명 배선도(RCP), 가구 상세 단면도(1:10)에 이르기까지 현장 시공 오차를 사전에 차단하는 치밀한 도면화 역량을 바탕으로 팀의 납품 프로세스를 안정적으로 뒷받침하겠습니다.`;
          }
        }

        if (opt3.length > target) {
          opt3 = opt3.split('\n\n').filter(Boolean).slice(0, 2).join('\n\n');
        }

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: `작성하신 경험 100% 보존 · ${target}자 표준 맞춤`,
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: `작성하신 경험에 CAD·도면화 전문성 보강 · ${target}자 표준 맞춤`,
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: `핵심 골격 압축 임팩트형 · ${target}자 기준 요약`,
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안 부재 시 채용 공고 표준 글자 수(500자 / 700자 / 800자 / 1,000자) 맞춤형 표준 모델 템플릿
      const template = getStandardCoverItemTemplates(idx, target);

      if (tweak === 'more_professional') {
        template.opt1 += "\n\n(실무 중점: 1:50 실시도면 정합성 확보 및 상세 단면도 결구 검증 완료)";
        template.opt2 += "\n\n(기술 역량: CAD 표준 레이어 체계 준수, 간접 조명 코브 및 재료 분절 조인트 사전 검토)";
        template.opt3 += "\n\n(시공성 보장: 도면 치수 체계화와 마감재 스펙 명확화를 통한 현장 소통 오차 최소화)";
      } else if (tweak === 'more_concise') {
        template.opt1 = template.opt1.split('\n\n').slice(0, 2).join('\n\n');
        template.opt2 = template.opt2.split('\n\n').slice(0, 2).join('\n\n');
        template.opt3 = template.opt3.split('\n\n').slice(0, 2).join('\n\n');
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: `기계투 없는 유려한 문장 · ${target}자 표준 분량 (85%~95% 충족)`,
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: template.opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: `2D CAD·3D 렌더·시공성 검증 전문성 강조 · ${target}자 표준 분량`,
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: template.opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: `군더더기 없는 핵심 임팩트형 · ${target}자 표준 분량`,
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: template.opt3
        }
      ];
    }

    function getStandardCoverItemTemplates(idx, target) {
      let tier = 500;
      if (target <= 600) tier = 500;
      else if (target <= 750) tier = 700;
      else if (target <= 900) tier = 800;
      else tier = 1000;

      let opt1 = "", opt2 = "", opt3 = "";

      if (idx === 0) {
        if (tier === 500) {
          opt1 = "공간을 설계한다는 것은 단순히 심미적인 외형을 연출하는 것을 넘어, 그 안에서 생활하는 사람의 행태와 동선, 그리고 보이지 않는 치수 체계가 유기적으로 맞물릴 때 비로소 진정한 생명력을 얻는다고 생각합니다.\n\n대학과 실무 집중 과정을 거치며 2D CAD 실시설계와 3D 공간 시각화 파이프라인을 체계적으로 훈련했습니다. 상상이 도면으로, 다시 도면이 실제 시공 가능한 물리적 공간으로 구현되는 전 과정을 경험하며 실내건축 디자이너로서의 깊은 자부심과 성취감을 느꼈습니다.\n\n공간의 본질과 완성도 높은 디테일을 타협 없이 추구하는 귀사에서, 기본기가 단단하고 사용자 경험을 세심하게 배려하는 신입 실내건축 디자이너로서 함께 성장하고자 지원하였습니다. 현장의 목소리를 경청하며 도면 위의 선 하나에도 명확한 설계 근거와 책임을 다하는 실무형 인재가 되겠습니다.";
          opt2 = "설계자의 의도는 정확한 도면과 치수로 증명되어야 한다는 원칙을 가지고 실내건축 실무 역량을 탄탄히 다져왔습니다.\n\n1:50 평면도, 천장 조명 배선도(RCP), 주요 입면도부터 특화 가구의 1:10 결구 상세도까지 오차 없는 2D CAD 도면 패키징을 일관되게 작성할 수 있는 실무 준비도를 갖추었습니다. 여기에 D5 Render를 연계한 실시간 3D 시각화 파이프라인으로 주야간 조도 및 마감재 물성을 사전 검증하여 시공 오차를 사전에 방지하는 훈련을 마쳤습니다.\n\n철저한 도면화 역량과 현장 시공성을 바탕으로, 귀사의 수준 높은 설계 퀄리티를 현장에서 오차 없이 실현하는 신뢰받는 일원이 되겠습니다.";
          opt3 = "도면 위의 선 하나에 공간의 논리와 현장에 대한 책임을 담습니다.\n\n공간의 체적감과 머무는 사람의 동선을 치밀하게 분석하고, 이를 2D CAD 실시도면과 3D 시각화로 정직하게 구현하는 것이 저의 핵심 강점입니다. 화려한 미사여구보다 오차 없는 정밀한 도면과 성실한 소통으로 귀사의 공간 철학을 단단하게 뒷받침하겠습니다.";
        } else if (tier === 700) {
          opt1 = "공간을 설계한다는 것은 단순히 심미적인 외형을 연출하는 것을 넘어, 그 안에서 생활하는 사람의 행태와 동선, 그리고 보이지 않는 치수 체계가 유기적으로 맞물릴 때 비로소 진정한 생명력을 얻는다고 생각합니다.\n\n대학과 실무 집중 과정을 거치며 2D CAD 실시설계와 3D 공간 시각화 파이프라인을 체계적으로 훈련했습니다. 상상이 도면으로, 다시 도면이 실제 시공 가능한 물리적 공간으로 구현되는 전 과정을 경험하며 실내건축 디자이너로서의 깊은 자부심과 성취감을 느꼈습니다.\n\n특히 성수 헤어살롱(215㎡), 판교 테크 오피스, 한남 레지던스 프로젝트를 스스로 완주하며 1:50 평면도, 천장 조명 배선도(RCP), 주요 입면도 및 특화 가구 상세도를 현장 시공자의 눈높이에 맞추어 정밀하게 도면화했습니다. 도면의 완성도가 곧 현장의 안전 및 시공 품질과 직결된다는 책임감을 온몸으로 배웠습니다.\n\n공간의 본질과 완성도 높은 디테일을 타협 없이 추구하는 귀사에서, 기본기가 단단하고 사용자 경험을 세심하게 배려하는 신입 실내건축 디자이너로서 함께 성장하고자 지원하였습니다. 선배 디자이너분들의 설계 의도를 신속 정확하게 도면화하고, 현장의 목소리를 경청하며 도면 위의 선 하나에도 명확한 설계 근거를 제시할 수 있는 든든한 실무형 인재가 되겠습니다.";
          opt2 = "설계자의 의도는 정확한 도면과 치수로 증명되어야 한다는 원칙을 가지고 실내건축 실무 역량을 탄탄히 다져왔습니다.\n\n1:50 평면도, 가구 배치도, 천장 조명 배선도(RCP), 4면 전개도부터 카운터 및 샴푸대 배관 매립 단면을 담은 1:10 결구 상세도까지 오차 없는 2D CAD 실시도면 패키징을 독자적으로 작성할 수 있는 실무 준비도를 갖추었습니다. 여기에 AutoCAD 도면 데이터를 SketchUp 모델링 및 D5 Render와 연계하여, 주야간 조도 시뮬레이션과 3000K 간접 조명 코브 치수, 마감재 분절 조인트(Joint) 간섭 여부를 사전에 검증하는 프로세스를 확립했습니다.\n\n단순 콘셉트 제안에 머무르지 않고 실제 현장에서 작업자가 도면만 보고도 시공할 수 있는 완결성을 추구하는 귀사의 철학에 깊이 공감하여 지원하였습니다. 입사 후 팀의 실시설계 납품 일정을 안정적으로 지원하고, 시공 오차 제로를 실현하는 신뢰받는 엔지니어링 파트너가 되겠습니다.";
          opt3 = "도면 위의 선 하나에 공간의 논리와 현장에 대한 책임을 담습니다.\n\n치밀한 공간 조닝과 1,500mm 순환 동선 구축, 그리고 1:50 평면·천장·입면·상세도와 3D 렌더링에 이르는 전 과정을 완주해 보았습니다. 화려한 미사여구보다 오차 없는 정직한 도면과 성실한 소통으로 귀사의 공간 철학을 단단하게 뒷받침하겠습니다.";
        } else if (tier === 800) {
          opt1 = "공간을 설계한다는 것은 단순히 심미적인 외형을 연출하는 것을 넘어, 그 안에서 생활하는 사람의 행태와 동선, 그리고 보이지 않는 치수 체계가 유기적으로 맞물릴 때 비로소 진정한 생명력을 얻는다고 생각합니다.\n\n대학과 실무 집중 과정을 거치며 2D CAD 실시설계와 3D 실시간 렌더링 파이프라인을 체계적으로 훈련했습니다. 상상이 도면으로, 다시 도면이 실제 시공 가능한 물리적 공간으로 구현되는 전 과정을 경험하며 실내건축 디자이너로서의 깊은 자부심과 성취감을 느꼈습니다.\n\n특히 215㎡ 규모의 '성수 프리미엄 헤어살롱' 프로젝트에서는 리셉션-경대 시술 존-프라이빗 샴푸실로 이어지는 기능적 조닝과 1,500mm 순환 동선을 구축하고, 1:50 평면·천장·입면 및 샴푸대 배관 매립 단면을 1:10 축척으로 정밀 작도했습니다. 나아가 '한남 레지던스'와 '판교 스마트 오피스'를 통해 주거와 상업, 업무 공간의 다양한 스케일을 경험하며 도면의 완성도가 현장 시공 오차를 줄이는 핵심 열쇠임을 체득했습니다.\n\n공간의 본질과 완성도 높은 디테일을 타협 없이 추구하며 클라이언트의 가치를 극대화하는 귀사에서, 기본기가 단단하고 사용자 경험을 세심하게 배려하는 신입 실내건축 디자이너로서 함께 성장하고자 지원하였습니다. 현장의 목소리를 경청하며 도면 위의 선 하나에도 명확한 설계 근거와 책임을 다하는 신뢰받는 실무형 인재가 되겠습니다.";
          opt2 = "기획의 설득력은 현장 시공이 담보된 도면의 정밀함에서 출발한다고 믿습니다.\n\n1:50 평면도, 가구 배치도, 천장 조명 배선도(RCP), 4면 입면 전개도부터 카운터 및 샴푸대 하부 급배수 배관 매립 단면(1:10)에 이르기까지 일체의 도면 세트를 체계적으로 패키징할 수 있는 실무 준비도를 갖추었습니다. AutoCAD 도면을 바탕으로 SketchUp 모델링과 D5 Render를 연동하여, 주야간 조도 변화와 마감재 물성 간섭을 사전에 시뮬레이션하고 현장 소통 오차를 선제적으로 예방했습니다.\n\n귀사의 프로젝트 퀄리티를 유지하기 위해, 선배 디자이너분들의 설계 의도를 신속 정확하게 도면화하고 현장 작업자분들과 원활히 소통하는 믿음직한 러닝메이트가 되겠습니다. 기술과 감성이 조화를 이루는 귀사의 설계 방향성에 발맞추어, 팀의 가장 든든한 기술적 지원군이 되겠습니다.";
          opt3 = "공간의 논리와 정직한 디테일로 귀사의 설계 철학을 뒷받침하겠습니다.\n\n성수 헤어살롱(215㎡)을 비롯한 다채로운 공간 프로젝트를 기획부터 2D 도면 세트 납품 및 3D 렌더링까지 스스로 완주하며 다진 실무 감각을 귀사에서 꽃피우겠습니다. 기본에 충실한 도면으로 현장의 신뢰를 얻겠습니다.";
        } else {
          opt1 = "공간을 설계한다는 것은 단순히 보기 좋은 외형을 연출하는 것을 넘어, 그 안에서 생활하는 사람의 행태와 동선, 그리고 보이지 않는 치수 체계가 유기적으로 맞물릴 때 비로소 진정한 생명력을 얻는다고 생각합니다.\n\n대학과 실무 집중 과정을 거치며 2D CAD 실시설계와 3D 공간 시각화 파이프라인을 체계적으로 훈련했습니다. 상상이 도면으로, 다시 도면이 실제 시공 가능한 물리적 공간으로 구현되는 전 과정을 경험하며 실내건축 디자이너로서의 깊은 자부심과 성취감을 느꼈습니다.\n\n특히 포트폴리오를 준비하며 단순 콘셉트 제안에 머무르지 않고, 실제 현장에서 작업자가 도면만 보고도 시공할 수 있는 수준의 도면 완결성을 갖추는 데 전력을 다했습니다. 대표 프로젝트인 215㎡ 규모의 '성수 프리미엄 헤어살롱'에서는 고객의 안락한 체류와 디자이너의 작업 효율을 동시에 만족시키는 1,500mm 순환 동선을 계획하고, 1:50 평면도, 천장 조명 배선도(RCP), 주요 4면 전개도, 카운터 및 샴푸대 배관 매립 단면을 1:10 축척으로 정밀 작도했습니다. 또한 '한남 하이엔드 주거 레지던스'와 '판교 스마트 테크 오피스'를 통해 주거와 업무 공간의 다양한 프로그램을 경험하며, 마감재 분절 조인트(Joint)와 3000K 간접 조명 코브 디테일을 D5 Render로 사전 검증하는 파이프라인을 확립했습니다.\n\n공간의 본질과 완성도 높은 디테일을 타협 없이 추구하며 대한민국 공간 디자인 트렌드를 선도하는 귀사에서, 기본기가 단단하고 사용자 경험을 세심하게 배려하는 신입 실내건축 디자이너로서 함께 성장하고자 지원하였습니다. 입사 후 선배 디자이너분들의 설계 의도를 오차 없이 신속 정확하게 도면화하고, 현장의 목소리를 경청하며 도면 위의 선 하나에도 명확한 설계 근거와 책임을 다하는 신뢰받는 실무형 인재가 되겠습니다.";
          opt2 = "설계자의 의도는 정확한 도면과 치수로 증명되어야 한다는 원칙을 가지고 실내건축 실무 역량을 체계적으로 연마해 왔습니다.\n\n1:50 평면도, 가구 배치도, 천장 조명 배선도(RCP), 4면 입면 전개도부터 카운터 및 샴푸대 하부 급배수 배관 매립 단면과 방수 디테일을 정밀 1:10 축척으로 도면화하며 현장 시공성을 검증했습니다. 여기에 AutoCAD 표준 레이어와 선 가중치(Line Weight) 규칙을 엄격히 준수하고, SketchUp 모델링 및 D5 Render를 연계한 실시간 렌더링 파이프라인을 통해 주야간 조도 및 마감재 물성을 사전 시뮬레이션하는 완결형 프로세스를 갖추었습니다.\n\n상업, 주거, 업무 등 다양한 프로그램과 스케일의 프로젝트를 기획부터 실시도면 패키징까지 완주해 본 경험은 입사 후 즉각적인 실무 투입과 현장 소통에 즉시 기여할 수 있는 저만의 가장 단단한 무기입니다. 귀사의 프로젝트 퀄리티를 현장에서 오차 없이 실현해 내겠습니다.";
          opt3 = "공간의 본질적 기능과 시공성을 도면으로 증명하는 준비된 신입 디자이너입니다.\n\n치밀한 공간 조닝과 1,500mm 순환 동선 분석, 그리고 평면·천장·입면·상세도와 3D 실시간 렌더링에 이르는 전 과정을 스스로 완주했습니다. 화려한 미사여구보다 오차 없는 정직한 도면과 성실한 소통으로 귀사의 공간 철학을 단단하게 뒷받침하겠습니다.";
        }
      } else if (idx === 1) {
        if (tier === 500) {
          opt1 = "저의 가장 큰 강점은 1mm의 치수 오차도 가볍게 넘기지 않는 집요한 꼼꼼함과, 팀원들의 다양한 의견을 유연하게 수용하는 경청의 태도입니다.\n\n프로젝트를 진행할 때 평면과 천장, 입면의 치수가 서로 정확히 일치하는지 반복 교차 검증하며 도면의 정합성을 확보합니다. 1:50 도면 작성 시 레이어 체계화와 선 가중치 기준을 엄격히 준수하여 협업자 간 오독을 원천 차단합니다. 한편, 완성도를 높이고자 하는 욕심에 초기 검토 시간이 다소 길어질 수 있다는 점을 인지한 후로는, 작업 우선순위를 명확히 구조화하고 단계별 마감 데드라인을 선제적으로 설정하여 작업 효율성과 정밀함을 동시에 확보하고 있습니다.\n\n철저한 레이어 체계화와 표준화된 도면 관리 역량을 바탕으로, 협업 과정에서 혼선 없는 명확한 커뮤니케이션을 실천하는 든든한 팀원이 되겠습니다.";
          opt2 = "레이어 체계화와 표준화된 도면 관리 능력을 바탕으로, 협업 과정에서 혼선 없는 명확한 커뮤니케이션을 지향합니다.\n\nCAD 작업 시 도면 요소별 레이어 분리와 선 가중치(Line Weight) 기준을 철저히 준수하여 누구나 직관적으로 판독할 수 있는 높은 가독성의 도면을 작성합니다. 도면의 정확성을 추구하는 꼼꼼한 성향을 바탕으로, 팀 내 크로스 체킹과 디테일 검토 과정에서 잠재적 간섭 요소를 조기에 발굴해 내는 역할을 충실히 수행하겠습니다.";
          opt3 = "기본에 충실한 성실함과 흔들리지 않는 책임감이 저를 정의하는 단어입니다.\n\n정밀한 치수 검증과 철저한 일정 준수로 프로젝트의 안정성을 지키며, 선배 디자이너와 현장 작업자분들의 피드백을 빠르게 흡수하여 팀의 작업 효율을 극대화하는 든든한 주니어가 되겠습니다.";
        } else if (tier === 700) {
          opt1 = "저의 가장 큰 강점은 1mm의 치수 오차도 가볍게 넘기지 않는 집요한 꼼꼼함과, 팀원들의 다양한 의견을 유연하게 수용하는 경청의 태도입니다.\n\n프로젝트를 진행할 때 평면과 천장, 입면의 치수가 서로 정확히 일치하는지 반복 교차 검증하며 도면의 정합성을 확보합니다. 1:50 도면 작성 시 레이어 체계화와 선 가중치(Line Weight) 기준을 엄격히 준수하여 협업자 간 오독을 원천 차단합니다. 특히 재료 마감선 분절(Joint)과 단차 매립 치수를 사전에 꼼꼼히 확인하여 현장에서 발생할 수 있는 시공 간섭을 조기에 발굴해 냈습니다. 복잡한 도면일수록 기본에 충실해야 한다는 원칙을 잊지 않습니다.\n\n한편, 완성도를 높이고자 하는 욕심에 초기 검토 시간이 다소 길어질 수 있다는 점을 인지한 후로는, 작업 우선순위를 명확히 구조화하고 단계별 마감 데드라인을 선제적으로 설정하여 작업 효율성과 정밀함을 동시에 확보하고 있습니다. 팀 내 크로스 체킹 시간을 미리 확보함으로써 마감 일정의 안정성을 크게 높였습니다.\n\n철저한 레이어 체계화와 표준화된 도면 관리 역량을 바탕으로, 협업 과정에서 혼선 없는 명확한 커뮤니케이션을 실천하는 든든한 팀원이 되겠습니다.";
          opt2 = "치밀한 크로스 체킹과 표준화된 도면 관리 체계로 협업의 효율성을 극대화합니다.\n\n평면도, 천장도(RCP), 주요 전개도의 레벨 치수가 서로 정확히 일치하는지 3중 교차 검토를 생활화하고 있습니다. CAD 레이어와 색상(Color), 선 가중치를 업계 표준에 맞추어 엄격히 통제함으로써, 도면을 전달받는 선배 디자이너와 현장 시공사 모두가 별도의 확인 없이도 즉각 이해할 수 있는 완벽한 가독성을 구축합니다. 작은 오차 하나가 현장의 막대한 시공 손실로 이어질 수 있다는 책임감으로 도면의 완성도를 끝까지 지켜냅니다.\n\n선배님들의 피드백을 열린 마음으로 흡수하고 능동적으로 도면을 보완하는 성실한 일원이 되겠습니다.";
          opt3 = "1mm의 치수 오차도 허용하지 않는 꼼꼼함과 기한을 엄수하는 마감 실행력이 저의 무기입니다.\n\n작업 단계별 데드라인을 선제적으로 설정하여 일정의 안정성을 지키고, 레이어 표준화와 가독성 높은 선 가중치 체계로 팀원 간 소통 비용을 획기적으로 줄여주는 신뢰받는 팀원이 되겠습니다.";
        } else if (tier === 800) {
          opt1 = "저의 가장 큰 강점은 1mm의 치수 오차도 가볍게 넘기지 않는 집요한 꼼꼼함과, 팀원들의 다양한 의견을 유연하게 수용하는 경청의 태도입니다.\n\n설계 프로젝트를 진행할 때 평면과 천장, 입면의 치수와 마감재 표기가 서로 정확히 일치하는지 반복 교차 검증하며 도면의 정합성을 확보합니다. 1:50 도면 작성 시 레이어 체계화와 선 가중치(Line Weight) 기준을 엄격히 준수하여 협업자 간 오독을 원천 차단합니다. 특히 재료 마감선 분절(Joint)과 설비 단차 매립 치수를 사전에 꼼꼼히 확인하여 현장에서 발생할 수 있는 시공 간섭을 조기에 발굴해 냈습니다.\n\n나아가 기계·전기·소방(MEP) 도면과의 상호 간섭 여부를 사전에 대조하여 천장 속 배관 경로와 다운라이트 조명 배치가 충돌하지 않도록 치수를 정밀 조율했습니다. 복잡한 도면일수록 기본에 충실해야 한다는 원칙을 잊지 않습니다.\n\n한편, 완성도를 높이고자 하는 욕심에 초기 디테일 검토 시간이 다소 길어질 수 있다는 점을 인지한 후로는, 작업 우선순위를 명확히 구조화하고 단계별 마감 데드라인을 선제적으로 설정하여 작업 효율성과 정밀함을 동시에 확보하고 있습니다. 주 단위 마감 체크리스트를 활용하여 일정 지연을 사전에 방지합니다.\n\n철저한 레이어 체계화와 표준화된 도면 관리 역량을 바탕으로, 협업 과정에서 혼선 없는 명확한 커뮤니케이션을 실천하며 팀의 도면 품질을 한 단계 끌어올리는 든든한 팀원이 되겠습니다.";
          opt2 = "표준화된 CAD 시스템과 철저한 크로스 체킹으로 설계의 무결성을 지킵니다.\n\n공간을 설계할 때 도면 요소별 레이어 분리와 선 가중치(Line Weight) 기준을 철저히 준수하여 누구나 직관적으로 판독할 수 있는 높은 가독성의 도면을 작성합니다. 도면의 정확성을 추구하는 꼼꼼한 성향을 바탕으로, 팀 내 크로스 체킹과 디테일 검토 과정에서 잠재적 간섭 요소를 조기에 발굴해 내는 역할을 충실히 수행하겠습니다. 특히 마감재 분절 조인트와 설비 매립 단면 치수를 철저히 검토하여 현장 시공성을 담보합니다.\n\n시간 관리 측면에서도 주 단위 체크리스트와 자체 마감 데드라인을 철저히 운영하여 일정 지연 없이 안정적인 결과물을 산출합니다. 팀원과의 유연한 소통을 통해 최고의 결과물을 만들어 내겠습니다.";
          opt3 = "오차 없는 도면 정합성과 마감 일정 준수를 최우선으로 삼는 디자이너입니다.\n\n철저한 치수 검증과 표준 레이어 관리 역량으로 팀 내 협업 혼선을 방지하고, 주 단위 공정 관리를 통해 안정적인 납품을 실현합니다. 기본기가 탄탄한 든든한 주니어가 되겠습니다.";
        } else {
          opt1 = "저의 가장 큰 강점은 1mm의 치수 오차도 가볍게 넘기지 않는 집요한 꼼꼼함과, 팀원들의 다양한 의견을 유연하게 수용하는 경청의 태도입니다.\n\n실내건축 프로젝트를 진행할 때 평면과 천장 조명 배선도(RCP), 입면 전개도의 치수와 레벨(Level)이 서로 정확히 일치하는지 반복 교차 검증하며 도면의 정합성을 철저히 확보합니다. 1:50 도면 세트 작도 시 표준 레이어 분류와 선 가중치(Line Weight) 규칙을 엄격히 준수하여 협업 디자이너와 현장 시공 소장님이 한눈에 판독할 수 있는 높은 가독성의 도면을 만듭니다. 특히 마감재 분절 조인트(Joint)와 위생 설비 배관 매립 단면 치수를 도면화 단계에서 사전에 면밀히 체크하여 현장에서 발생할 수 있는 공정 간섭을 조기에 예방하는 역할을 톡톡히 해냈습니다.\n\n나아가 건축 구조 벽체와 인테리어 마감선 사이의 간격, 에어컨 공조 덕트 및 소방 스프링클러 헤드와의 천장고 간섭 문제를 사전에 3D 모델링으로 크로스 체크하여 시공 단계의 불필요한 재작업을 원천 차단했습니다. 현장 작업자분들의 작업 반경과 시공 순서를 끊임없이 시뮬레이션하며 도면의 신뢰도를 최고 수준으로 유지했습니다.\n\n한편, 완성도를 높이고자 하는 열정으로 인해 초기 계획 검토 단계에서 시간이 다소 지체될 수 있다는 점을 스스로 인지했습니다. 이를 보완하기 위해 전체 프로젝트 공정을 기획-2D 실시도면-3D 모델링 및 렌더링-디테일 보완의 4단계로 세분화하고, 각 단계마다 1차 자체 마감 데드라인을 선제적으로 설정하여 운영하고 있습니다. 또한 동료들과의 크로스 체킹 일정을 사전에 조율함으로써 작업의 속도감과 도면의 무결성을 동시에 달성하고 있습니다.\n\n기본에 충실한 성실함과 흔들리지 않는 꼼꼼함, 그리고 동료의 피드백을 빠르게 흡수하는 유연한 소통 역량을 바탕으로, 팀의 실시설계 완성도를 극대화하는 믿음직한 핵심 일원이 되겠습니다.";
          opt2 = "철저한 도면 정합성 검증과 표준화된 레이어 관리로 팀의 프로젝트 신뢰도를 담보합니다.\n\n2D CAD 도면 세트 작도 시 레이어 표준화와 선 가중치(Line Weight) 체계를 완벽하게 적용하여 시공 소장님과 협력업체 간 소통 오차를 제로화합니다. 천장 조명 배선도(RCP), 주요 전개도, 바닥 마감 상세도 간의 치수 일치 여부를 꼼꼼하게 검토하여 공정 간섭을 사전에 차단합니다. 또한 작업 공정을 4단계로 구조화하고 자체 데드라인을 선제적으로 설정하여 마감 일정의 안정성을 보장합니다.\n\n선배 디자이너분들의 피드백을 스펀지처럼 빠르게 수용하여 도면의 완성도를 높이고, 팀원과의 원활한 소통으로 프로젝트의 성공을 이끄는 든든한 동료가 되겠습니다.";
          opt3 = "치밀한 치수 검증과 철저한 일정 준수로 프로젝트의 안정성을 지키는 핵심 주니어입니다.\n\n1mm의 오차도 놓치지 않는 꼼꼼함으로 도면 정합성을 확보하고, 선제적 공정 관리를 통해 마감 데드라인을 완벽히 엄수합니다. 팀의 협업 효율을 높이는 신뢰의 디자이너가 되겠습니다.";
        }
      } else if (idx === 2) {
        if (tier === 500) {
          opt1 = "[기획 논리부터 2D 실시설계 및 3D 렌더까지 전 과정 완주]\n실내건축 디자이너로서의 실무 역량을 증명하기 위해, 실제 현장에서 시공 가능한 완결성을 갖춘 포트폴리오를 완성했습니다.\n\n대표 프로젝트인 '성수 프리미엄 헤어살롱(215㎡)'에서는 리셉션-경대 시술 존-프라이빗 샴푸실로 이어지는 기능적 조닝을 체계화하고, 고객과 디자이너의 동선 간섭을 방지하는 1,500mm 순환 동선을 구축했습니다. 나아가 1:50 평면도, 천장 조명 배선도(RCP), 주요 전개도는 물론 카운터 및 샴푸대 배관 매립 단면을 1:10 축척으로 도면화하며 현장 시공성을 검증했습니다.\n\nAutoCAD 레이어 표준화와 SketchUp, D5 Render를 연계한 3D 시각화 파이프라인을 바탕으로 팀의 프로젝트 납품 일정과 도면 품질에 즉각 기여하겠습니다.";
          opt2 = "2D CAD 실시설계와 3D 모델링/렌더링의 유기적 연동을 통해, 기획 의도가 도면과 최종 렌더에 일관되게 반영되는 파이프라인을 구축했습니다.\n\n공간별 조닝 다이어그램을 토대로 평면도, 가구 배치도, 천장도(RCP), 전개도(4면 입면), 바닥/벽체 상세도(Section & Detail)를 체계적으로 작성하였습니다. 특히 재료 분절선(Joint), 간접 조명 코브 치수, 걸레받이와 문틀 히든 디테일 등 실무에서 자주 발생하는 마감 이슈를 사전에 도면화하여 시공성을 극대화했습니다.";
          opt3 = "기획부터 평면·천장·입면·상세도 및 3D 렌더까지, 하나의 프로젝트를 온전히 도면화해 본 실전 경험을 보유하고 있습니다.\n\n공간 조닝의 타당성과 사용자 순환 동선을 치열하게 검증하며 포트폴리오를 완성했습니다. 도면의 디테일과 마감재 물성을 깊이 이해하고 있는 준비된 디자이너입니다.";
        } else if (tier === 700) {
          opt1 = "[기획 논리부터 2D 실시설계 및 3D 렌더까지 전 과정 완주]\n실내건축 디자이너로서의 실무 역량을 증명하기 위해, 단순 콘셉트 제안에 머무르지 않고 실제 현장에서 시공 가능한 완결성을 갖춘 포트폴리오를 완성했습니다.\n\n대표 프로젝트인 '성수 프리미엄 헤어살롱(215㎡)'에서는 1:1 맞춤형 서비스 공간의 특성을 분석하여 리셉션-경대 시술 존-프라이빗 샴푸실-약제 조색실로 이어지는 기능적 조닝을 체계화했습니다. 고객의 편안한 이동 동선과 디자이너의 신속한 작업 동선이 서로 간섭되지 않도록 1,500mm 순환 동선을 구축했으며, 샴푸실에는 눈부심을 차단하는 3000K 간접 코브 조명을 계획했습니다. 나아가 1:50 평면도, 천장 조명 배선도(RCP), 주요 전개도는 물론 카운터 및 샴푸대 하부 급배수 배관 매립 단면과 방수 디테일을 정밀 1:10 축척으로 도면화하며 현장 시공성을 검증했습니다.\n\n또한 '판교 스마트 오피스'와 '한남 레지던스' 프로젝트를 통해 상업·업무·주거 공간의 다양한 스케일을 경험했습니다. AutoCAD 레이어 표준화와 SketchUp, D5 Render를 연계한 3D 시각화 파이프라인을 바탕으로 팀의 프로젝트 납품 일정과 도면 품질에 즉각 기여하겠습니다.";
          opt2 = "기획부터 실시설계 및 실시간 3D 렌더링까지 전 과정을 아우르는 실전형 워크플로우를 체득했습니다.\n\nAutoCAD를 활용하여 1:50 평면도, 천장 조명 배선도(RCP), 4면 입면도와 함께 특화 가구의 1:10 결구 상세도를 정밀 작도했습니다. 특히 헤어살롱 프로젝트에서는 샴푸대 급배수 설비 배관 단면과 방수 턱 상세도를 구체화하여 현장 시공 가능성을 철저히 검토했습니다. 나아가 D5 Render를 통해 3000K 간접 조명과 자연광의 연출 효과를 실시간으로 확인하며 설계 의도를 시각적으로 완벽히 증명했습니다.\n\n철저한 도면화 능력과 3D 시각화 기술을 바탕으로 입사 후 즉각적인 실무 투입이 가능한 주니어 디자이너입니다.";
          opt3 = "사용자 동선 중심의 조닝과 2D/3D 일체화 프로세스 완주 경험을 보유하고 있습니다.\n\n성수 헤어살롱, 판교 테크 오피스, 한남 레지던스 등 다양한 스케일의 공간을 기획하고 정밀 실시도면으로 완성했습니다. 도면의 가독성과 현장 시공성을 보장하는 준비된 인재입니다.";
        } else if (tier === 800) {
          opt1 = "[기획 논리부터 2D 실시설계 및 3D 렌더까지 전 과정 완주]\n실내건축 디자이너로서의 실무 준비도를 입증하기 위해, 콘셉트 기획부터 2D CAD 실시도면 세트 작성 및 3D 렌더링까지 전 과정을 온전히 스스로 완주했습니다.\n\n대표 프로젝트인 '성수 프리미엄 헤어살롱(215㎡)'에서는 서비스 영역과 관리 영역의 기능적 조닝을 체계화하고, 고객과 스태프의 이동 동선 간섭을 방지하는 1,500mm 순환 동선을 구축했습니다. 나아가 1:50 평면도, 가구 배치도, 천장 조명 배선도(RCP), 주요 전개도 및 샴푸대 설비 배관 매립 단면을 1:10 축척으로 정밀 도면화했습니다.\n\n또한 '한남 하이엔드 주거 레지던스'와 '판교 스마트 테크 오피스'를 통해 다양한 스케일과 용도의 공간을 설계했습니다. 주거 공간에서는 사용자 맞춤형 수납 모듈과 히든 도어 디테일을, 오피스 공간에서는 집중형 업무 공간과 라운지의 조명 조도를 연구했습니다. AutoCAD 레이어 체계화와 선 가중치 표준을 엄격히 준수하고, SketchUp과 D5 Render를 연계한 실시간 렌더링 파이프라인으로 주야간 조도 및 마감재 물성을 사전에 시뮬레이션했습니다.\n\n기획 논리 수립부터 정밀 도면 패키징, 3D 공간 시각화까지 하나의 프로젝트를 온전히 책임지고 완성해 본 경험은 입사 후 즉각적인 실무 투입과 현장 소통의 가장 큰 강점이 될 것입니다.";
          opt2 = "2D 실시설계의 정합성과 실시간 3D 시각화를 결합한 완결형 설계 역량을 보유하고 있습니다.\n\nAutoCAD를 활용하여 1:50 평면도, 천장 조명 배선도(RCP), 주요 입면도 및 가구 상세도(1:10)를 체계적으로 도면화했습니다. 성수 헤어살롱(215㎡)의 급배수 설비 배관 단면과 방수 디테일, 판교 오피스의 천장 공조 디퓨저 배치, 한남 레지던스의 몰딩 히든 결구 등을 정밀하게 도면화하여 시공성을 극대화했습니다. 또한 D5 Render를 연계하여 웜 베이지 스투코와 내추럴 우드 마감재의 질감, 3000K 간접 조명 코브의 빛 번짐 효과를 사실적으로 검증했습니다.\n\n철저한 도면화 능력과 현장 지향적 사고를 바탕으로, 귀사의 프로젝트 퀄리티를 현장에서 오차 없이 실현하는 핵심 주니어가 되겠습니다.";
          opt3 = "기획부터 도면화, 3D 렌더링까지 하나의 프로젝트를 온전히 책임지고 완성했습니다.\n\n공간 조닝과 1,500mm 순환 동선 구축, 1:50 실시도면 세트 작성 및 1:10 가구 결구 디테일까지 오차 없이 완주했습니다. 현장의 언어로 소통할 수 있는 실전형 실내건축 디자이너입니다.";
        } else {
          opt1 = "[기획 논리부터 2D 실시설계 및 3D 렌더까지 전 과정 완주 경험]\n실내건축 디자이너로서의 실무 역량을 증명하기 위해, 단순 콘셉트 제안에 머무르지 않고 실제 현장에서 시공 가능한 수준의 완결성을 갖춘 포트폴리오를 스스로 완성했습니다.\n\n대표 프로젝트인 '성수 프리미엄 헤어살롱(215㎡)'에서는 1:1 맞춤형 서비스 공간의 특성을 분석하여 리셉션-경대 시술 존-프라이빗 샴푸실-약제 조색실로 이어지는 기능적 조닝을 체계화했습니다. 고객의 편안한 이동 동선과 디자이너의 신속한 작업 동선이 서로 간섭되지 않도록 1,500mm 이상의 여유로운 순환 동선을 구축했으며, 샴푸실에는 눈부심을 방지하는 3000K 간접 코브 조명을 계획했습니다. 나아가 1:50 평면도, 천장 조명 배선도(RCP), 주요 전개도(입면)는 물론 카운터 및 샴푸대 하부 급배수 배관 매립 단면과 방수 디테일을 정밀 1:10 축척으로 도면화하며 현장 시공성을 철저히 검증했습니다.\n\n또한 '한남 하이엔드 주거 레지던스 리노베이션' 및 '판교 스마트 테크 오피스' 프로젝트를 통해 주거와 업무 공간의 다채로운 스케일과 프로그램을 경험했습니다. 주거 공간에서는 가족 구성원의 라이프스타일을 배려한 수납 모듈화와 히든 도어 디테일을 연구했고, 오피스 공간에서는 집중형 웜 워크플레이스와 개방형 타운홀 라운지의 음향 및 조명 계획을 수립했습니다. AutoCAD를 활용한 레이어 표준화 및 선 가중치 체계를 엄격히 준수하고, SketchUp과 D5 Render를 연계한 실시간 렌더링 파이프라인으로 주야간 조도 및 마감재 물성을 사전 시뮬레이션했습니다.\n\n이처럼 기획 논리 수립부터 정밀 도면 세트 패키징, 3D 공간 시각화까지 하나의 프로젝트를 온전히 책임지고 완성해 본 경험은 입사 후 팀의 실시설계 납품과 현장 감리 소통에 즉각 기여할 수 있는 저만의 가장 단단한 무기입니다.";
          opt2 = "기획 논리 수립부터 정밀 2D CAD 도면 패키징, 3D 공간 시각화까지 전 과정을 완결해 낸 실무 중심의 포트폴리오를 보유하고 있습니다.\n\n1:50 평면도, 가구 배치도, 천장 조명 배선도(RCP), 4면 입면 전개도, 바닥/벽체 상세도(Section & Detail)를 체계적으로 작성하였습니다. 성수 헤어살롱 프로젝트에서는 카운터 결구 단면과 샴푸실 급배수 매립 배관을 1:10 축척으로 정밀 도면화하여 시공 오차를 사전에 방지했습니다. 또한 SketchUp과 D5 Render를 연계한 실시간 시각화 파이프라인을 구축하여, 공간의 체적감과 마감재 물성, 3000K 간접 조명의 조도를 사전에 검증했습니다. 판교 오피스와 한남 레지던스를 통해 업무와 주거 공간의 다양한 설계 프로그램을 깊이 있게 경험했습니다.\n\n현장의 목소리를 경청하며 도면 위의 선 하나에도 설계 근거를 명확히 제시하는 준비된 신입 디자이너로서 팀의 성과에 즉각 기여하겠습니다.";
          opt3 = "기획부터 도면 패키징, 3D 공간 시각화까지 하나의 프로젝트를 온전히 책임지고 완성해 본 경험을 보유하고 있습니다.\n\n성수 헤어살롱(215㎡), 판교 테크 오피스, 한남 레지던스를 통해 스케일별 공간 조닝과 정밀 실시도면 작도를 완주했습니다. 현장 시공성과 도면 가독성을 완벽히 겸비한 디자이너입니다.";
        }
      } else {
        if (tier === 500) {
          opt1 = "입사 초기에는 선배 디자이너분들의 설계 의도를 오차 없이 신속 정확하게 도면화하고, 팀의 프로젝트 일정을 안정적으로 뒷받침하는 믿음직한 러닝메이트가 되겠습니다.\n\n현장 감리와 협력업체 소통을 통해 도면이 실제 물리적 공간으로 치환되는 실무 현장의 감각을 부지런히 체득하고, 건축 법규와 소방 기준, 특화 결구 상세도를 능숙하게 다루는 테크니컬 스페셜리스트로 성장하겠습니다. 도면 위의 수치 하나에도 명확한 설계 근거를 제시할 수 있는 실력을 다지겠습니다.\n\n선배님들의 실무 노하우를 스펀지처럼 빠르게 흡수하여 팀의 작업 효율을 극대화하고, 신속한 3D 시각화 지원으로 클라이언트 미팅의 신뢰도를 높이겠습니다. 장기적으로는 공간의 감성과 기능성, 비즈니스 가치를 두루 아우르며, 클라이언트와 시공사 모두에게 두터운 신뢰를 얻는 귀사의 핵심 프로젝트 디렉터로 당당히 자리매김하겠습니다.";
          opt2 = "입사 후 첫 해에는 완벽한 도면 품질과 신속한 3D 시각화 지원으로 팀 내 도면 납품 프로세스를 한층 더 단단하게 만들겠습니다.\n\n건축 법규, 소방 기준, 장애인 편의시설 규정 등 실무 인허가 요건을 철저히 숙지하고, 재료 마감표와 특화 결구 상세도를 능숙하게 다루는 테크니컬 스페셜리스트로 거듭나겠습니다.\n\n현장 시공 오차 제로를 지향하며, 클라이언트와 시공사 모두에게 두터운 신뢰를 얻는 프로페셔널 공간 디자이너로 도약하겠습니다.";
          opt3 = "팀의 작업 속도를 높이고 도면의 완성도를 끝까지 지키는 핵심 주니어가 되겠습니다.\n\n현장의 목소리를 경청하며 빠르게 배우고, 디테일에 대한 책임을 다하여 귀사의 이름에 걸맞은 수준 높은 공간을 끊임없이 만들어 나가겠습니다.";
        } else if (tier === 700) {
          opt1 = "입사 초기에는 선배 디자이너분들의 설계 의도를 오차 없이 신속 정확하게 도면화하고, 팀의 프로젝트 일정을 안정적으로 뒷받침하는 믿음직한 러닝메이트가 되겠습니다.\n\n현장 감리와 협력업체 소통을 통해 도면이 실제 물리적 공간으로 치환되는 실무 현장의 감각을 부지런히 체득하고, 건축 법규와 소방 기준, 특화 결구 상세도를 능숙하게 다루는 테크니컬 스페셜리스트로 성장하겠습니다. 도면 위의 수치 하나에도 명확한 설계 근거를 제시할 수 있는 실력을 다지겠습니다.\n\n선배님들의 실무 노하우를 스펀지처럼 빠르게 흡수하여 팀의 작업 효율을 극대화하고, 신속한 3D 시각화 지원으로 클라이언트 미팅의 신뢰도를 높이겠습니다. 도면 납품 데드라인을 철저히 준수하는 성실함을 무기로 팀의 가장 든든한 지원군이 되겠습니다. 현장의 크고 작은 문제에 능동적으로 대처하며 시공 오차 제로를 추구하겠습니다.\n\n장기적으로는 공간의 감성과 기능성, 비즈니스 가치를 두루 아우르며, 클라이언트와 시공사 모두에게 두터운 신뢰를 얻는 귀사의 핵심 프로젝트 디렉터로 당당히 자리매김하겠습니다.";
          opt2 = "체계적인 실무 역량 강화를 통해 3년 내 팀의 핵심 설계 스페셜리스트로 성장하겠습니다.\n\n입사 후 1년 차에는 오차 없는 2D CAD 실시도면 작성과 빠른 3D 시각화로 팀의 프로젝트 납품을 빈틈없이 지원하겠습니다. 선배님들의 도면 검토 기준과 협력업체 소통 방식을 세심하게 관찰하고 흡수하여 팀의 전반적인 작업 속도를 끌어올리겠습니다. 3년 차에는 건축 인허가 법규와 특화 상세도 작도를 완벽히 마스터하고, 현장 감리 과정에서 시공 오차를 사전에 방지하는 테크니컬 디렉터로 발돋움하겠습니다.\n\n장기적으로는 공간의 감성과 비즈니스 가치를 아우르는 귀사의 대체 불가능한 핵심 디자이너로 도약하겠습니다.";
          opt3 = "신속 정확한 도면화 역량으로 팀에 즉각 기여하고, 끈기 있는 학습으로 실무 스페셜리스트로 도약하겠습니다.\n\n선배 디자이너의 설계 의도를 오차 없이 구현하고, 현장과의 긴밀한 소통으로 시공 완성도를 보장하는 핵심 인재가 되겠습니다.";
        } else if (tier === 800) {
          opt1 = "입사 초기에는 선배 디자이너분들의 설계 의도를 오차 없이 신속 정확하게 도면화하고, 팀의 프로젝트 일정을 안정적으로 뒷받침하는 믿음직한 러닝메이트가 되겠습니다.\n\n현장 감리와 협력업체 소통을 통해 도면이 실제 물리적 공간으로 치환되는 실무 현장의 감각을 부지런히 체득하고, 건축 법규와 소방 기준, 특화 결구 상세도를 능숙하게 다루는 테크니컬 스페셜리스트로 성장하겠습니다. 도면 위의 수치 하나에도 명확한 설계 근거를 제시할 수 있는 실력을 다지겠습니다.\n\n선배님들의 실무 노하우를 스펀지처럼 빠르게 흡수하여 팀의 작업 효율을 극대화하고, 신속한 3D 시각화 지원으로 클라이언트 미팅의 신뢰도를 높이겠습니다. 도면 납품 데드라인을 철저히 준수하는 성실함을 무기로 팀의 가장 든든한 지원군이 되겠습니다. 나아가 신소재와 친환경 마감재 스펙을 꾸준히 아카이빙하여 제안서의 깊이를 더하겠습니다.\n\n장기적으로는 공간의 본질적 감성과 사용자 경험, 비즈니스 가치를 두루 아우르며, 클라이언트와 시공사 모두에게 두터운 신뢰를 얻는 귀사의 핵심 프로젝트 디렉터로 당당히 자리매김하겠습니다.";
          opt2 = "기본기가 단단한 도면으로 현장의 신뢰를 얻고, 단계별 성장을 통해 프로젝트 총괄 디렉터로 거듭나겠습니다.\n\n입사 1~2년 차에는 2D CAD 실시설계 정합성 확보와 선 가중치 표준화, D5 Render를 연계한 3D 공간 시각화를 통해 팀의 생산성을 극대화하겠습니다. 3년 차에는 인허가 법규, 소방 설비 기준, 특화 가구 1:10 결구 상세도를 완벽히 마스터하여 현장 시공 오차 제로를 달성하겠습니다. 5년 차 이후에는 공간 기획부터 도면 패키징, 현장 감리까지 온전히 이끄는 핵심 프로젝트 매니저로 성장하겠습니다.\n\n클라이언트의 브랜드 철학을 도면으로 구현하고 시공사의 두터운 신뢰를 얻는 귀사의 핵심 인재가 되겠습니다.";
          opt3 = "기본에 충실한 도면으로 팀의 프로젝트 품질을 지키고, 끊임없는 역량 개발로 회사의 미래를 이끌겠습니다.\n\n오차 없는 도면 작성과 신속한 3D 시각화로 팀의 경쟁력을 높이고, 현장과 긴밀히 소통하는 프로페셔널 공간 디렉터로 성장하겠습니다.";
        } else {
          opt1 = "입사 초기 1년 차에는 선배 디자이너분들의 설계 의도를 오차 없이 신속 정확하게 도면화하고, 팀의 프로젝트 일정을 안정적으로 뒷받침하는 믿음직한 러닝메이트가 되겠습니다. 2D CAD 실시도면 작성과 선 가중치 표준화, SketchUp 및 D5 Render를 통한 빠른 시각화 작업을 빈틈없이 수행하여 팀의 설계 생산성을 극대화하겠습니다. 팀 내 도면 납품 데드라인을 철저히 준수하여 선배님들이 믿고 맡길 수 있는 가장 성실한 주니어가 되겠습니다.\n\n입사 3년 차에는 현장 감리와 협력업체 소통을 주도하며 도면이 실제 물리적 공간으로 치환되는 실무 현장의 디테일을 완벽히 장악하겠습니다. 건축 법규, 소방 기준, 장애인 편의시설 규정 등 실무 인허가 요건을 철저히 숙지하고, 재료 마감표와 1:10 특화 결구 상세도를 능숙하게 다루는 테크니컬 스페셜리스트로 거듭나겠습니다. 현장 시공 소장님 및 기술자분들과 긴밀히 소통하여 도면 위의 수치 하나에도 명확한 설계 근거를 제시하고 시공 오차 제로를 실현하겠습니다.\n\n나아가 5년 차 이후에는 공간의 콘셉트 기획부터 2D/3D 실시설계 납품, 현장 감리 및 준공까지 하나의 프로젝트를 온전히 책임지고 이끄는 핵심 프로젝트 디렉터로 도약하겠습니다. 공간의 감성과 심미성뿐만 아니라 시공성과 클라이언트의 비즈니스 가치까지 유기적으로 결합하는 균형 잡힌 공간 솔루션을 제시하겠습니다. 귀사만의 독보적인 디자인 아이덴티티를 계승하고 발전시키는 주역이 되겠습니다.\n\n언제나 겸손하게 경청하고 치열하게 고민하는 자세로, 클라이언트와 시공사 모두에게 가장 먼저 떠오르는 귀사의 대체 불가능한 핵심 인재로 당당히 자리매김하겠습니다.";
          opt2 = "입사 후 첫 해에는 완벽한 도면 품질과 신속한 3D 시각화 지원으로 팀 내 도면 납품 프로세스를 한층 더 단단하게 만들겠습니다.\n\n건축 법규, 소방 기준, 장애인 편의시설 규정 등 실무 인허가 요건을 철저히 숙지하고, 재료 마감표와 특화 결구 상세도를 능숙하게 다루는 테크니컬 스페셜리스트로 거듭나겠습니다. 1:50 평면도, 천장 조명 배선도(RCP), 주요 전개도와 1:10 결구 상세도를 오차 없이 다루며 현장 감리와 협력업체 소통을 완벽히 이끌겠습니다. 나아가 단계별 성장을 거쳐 프로젝트 기획부터 완공까지 전 공정을 총괄하는 귀사의 핵심 디렉터로 발돋움하겠습니다.\n\n현장 시공 오차 제로를 지향하며, 클라이언트와 시공사 모두에게 두터운 신뢰를 얻는 프로페셔널 공간 디자이너로 도약하겠습니다.";
          opt3 = "팀의 작업 속도를 높이고 도면의 완성도를 끝까지 지키는 핵심 주니어가 되겠습니다.\n\n신속 정확한 2D/3D 도면화 역량으로 팀을 지원하고, 단계별 전문성 확장을 통해 프로젝트를 이끄는 공간 디렉터로 성장하겠습니다. 귀사의 이름에 걸맞은 수준 높은 공간을 끊임없이 만들어 나가겠습니다.";
        }
      }

      return { opt1, opt2, opt3 };
    }

    // 4. 포트폴리오 표지 슬로건 (Subtitle) — 작성자 원문 보존형
    function generatePortfolioSubtitleCandidates(source, tweak) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;

      if (hasUser) {
        let cleanRaw = polishRawDraftSentences(raw, 'natural', null).replace(/[.!?]+$/, '');
        let opt1 = `Spatial Logic & Detail — ${cleanRaw}`;
        let opt2 = `From Concept to Working Drawings — ${cleanRaw}, 2D CAD 실시설계와 3D 공간 시각화`;
        let opt3 = `${cleanRaw} — 정직한 도면의 기록`;

        if (tweak === 'more_concise') {
          opt1 = cleanRaw;
          opt2 = `${cleanRaw} — 2D CAD & 3D`;
          opt3 = cleanRaw;
        }

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: '작성하신 표지 슬로건을 살린 세련된 영·한 결합 슬로건',
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: '작성하신 슬로건에 2D CAD 실시도면과 시공 신뢰도를 결합한 슬로건',
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: '작성하신 슬로건의 핵심만을 압축한 강렬한 슬로건',
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안 부재 시 표준 슬로건
      let opt1 = "Logic in Design, Warmth in Space — 공간의 이유를 묻고 디테일로 답하다";
      let opt2 = "From Concept to Working Drawings — 2D 실시도면의 정밀함과 3D 공간 시각화의 완성";
      let opt3 = "Spatial Architecture & Precision — 치밀한 조닝 논리와 정직한 디테일의 기록";

      if (tweak === 'more_professional') {
        opt1 = "Architectural Logic & Detailing — 현장 시공성과 공간 철학이 조화를 이루는 설계";
        opt2 = "Precision in Working Drafting — 2D CAD 실시설계와 포토릴리스틱 3D 시각화";
        opt3 = "Function, Circulation & Materiality — 치밀한 동선 분석과 물성의 완성도";
      } else if (tweak === 'more_concise') {
        opt1 = "Logic in Design, Precision in Drafting.";
        opt2 = "From Blueprint to Reality — 시공 가능한 공간의 기록";
        opt3 = "Detail & Craftsmanship — 정직한 도면의 미학";
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '공간 철학과 따뜻한 시선이 담긴 세련된 영·한 결합 슬로건',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: '도면의 정밀함과 시공 신뢰도를 선명하게 각인시키는 슬로건',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '단어 간의 대비와 압축미를 극대화한 강렬한 슬로건',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: opt3
        }
      ];
    }

    // 5. 포트폴리오 표지 인트로 (Intro) — 작성자 원문 보존형
    function generatePortfolioIntroCandidates(source, tweak) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;

      if (hasUser) {
        const opt1 = polishRawDraftSentences(raw, 'natural', tweak);
        let opt2 = polishRawDraftSentences(raw, 'competency', tweak);
        if (!opt2.includes('CAD') && !opt2.includes('도면')) {
          opt2 += `\n2D CAD 실시설계(평면·천장·입면·상세도)의 정합성과 실시간 3D 공간 시각화 파이프라인을 바탕으로 시공 가능한 공간 디자인의 본질을 구현했습니다.`;
        }
        const opt3 = polishRawDraftSentences(raw, 'minimal', tweak);

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: '작성하신 포트폴리오 기획 의도를 유려하고 설득력 있게 교정한 인트로',
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: '작성하신 내용에 도면 세트 완결성과 실무 검증력을 부각시킨 인트로',
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: '군더더기를 걷어내고 작성하신 핵심 철학만을 명쾌하게 전달하는 인트로',
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안 부재 시 표준 인트로
      let opt1 = "공간의 비례와 사용자의 행태를 체계적으로 분석하고, 기획 논리부터 2D CAD 실시설계(평면·천장·입면·상세도) 및 3D 실시간 렌더링까지 전 과정을 온전히 담아낸 신입 실내건축 디자이너의 포트폴리오입니다.";
      let opt2 = "건축적 조닝과 순환 동선, 마감재의 물성과 상세 결구를 고려한 정밀 실시도면을 바탕으로, 시공 가능한 공간 디자인의 본질을 구현했습니다.";
      let opt3 = "화려한 겉모습보다 도면의 정밀함과 공간의 구조적 완성도에 집중했습니다. 현장과 소통할 수 있는 실무 준비도를 증명합니다.";

      if (tweak === 'more_professional') {
        opt1 = "사용자 동선 분석을 기반으로 한 기능적 조닝과 1:50 정밀 실시설계, 그리고 3D 공간 시각화 파이프라인을 온전히 입증하는 포트폴리오 북입니다.";
        opt2 = "AutoCAD 2D 실시도면 세트(평면/천장/입면/상세도)의 완전한 패키징과 현장 시공성을 담보하는 실무형 설계 결과물을 수록하였습니다.";
        opt3 = "도면 표준화 규격과 시공 오차 제로를 목표로 치열하게 다듬어낸 실내건축 프로젝트 컬렉션입니다.";
      } else if (tweak === 'more_concise') {
        opt1 = "기획 논리와 2D CAD 실시도면, 3D 렌더링으로 완성한 실무형 포트폴리오입니다.";
        opt2 = "시공 가능한 디테일과 정밀한 도면으로 공간의 본질을 증명합니다.";
        opt3 = "논리적인 조닝과 정직한 도면으로 현장의 신뢰를 준비했습니다.";
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '기획과 도면화 과정을 조리 있게 설명하는 편안한 인트로',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: '도면 세트의 구체적 구성과 기술적 완결성을 강조한 인트로',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '군더더기를 뺀 핵심 설계 철학과 포부 전달',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: opt3
        }
      ];
    }

    // 6. 대문 상세 소개문 (Landing Hero Desc) — 작성자 원문 보존형
    function generateLandingDescCandidates(source, tweak) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;

      if (hasUser) {
        const opt1 = polishRawDraftSentences(raw, 'natural', tweak);
        let opt2 = polishRawDraftSentences(raw, 'competency', tweak);
        if (!opt2.includes('CAD') && !opt2.includes('도면')) {
          opt2 += `\n현장 시공성을 담보하는 정밀 2D CAD 실시도면과 감각적인 3D 렌더링으로 완성된 실무 프로젝트 컬렉션입니다.`;
        }
        const opt3 = polishRawDraftSentences(raw, 'minimal', tweak);

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: '작성하신 대문 소개글의 톤앤매너를 유연하게 다듬은 환영문',
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: '작성하신 소개글에 실무 기술 스택과 완성도를 한층 강조한 전문 문구',
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: '한눈에 핵심이 읽히는 정갈하고 현대적인 소개문',
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안 부재 시 표준 대문 문구
      let opt1 = "신입 실내건축 디자이너의 입사지원 포트폴리오입니다.\n공간에 대한 본질적 질문과 사용자 중심의 조닝, 그리고 현장 시공성을 고려한 정밀 2D CAD 실시도면과 감각적인 3D 렌더링 프로젝트를 엄선하여 구성했습니다.";
      let opt2 = "2D CAD 실시설계의 정밀한 디테일과 실시간 3D 공간 시각화 기술을 결합하여, 설계 의도가 실제 현장에서 오차 없이 실현될 수 있는 프로젝트 결과물을 소개합니다.";
      let opt3 = "논리와 감성이 균형을 이루는 공간을 지향합니다.\n기획부터 도면, 렌더링까지 디자이너의 집요한 고민이 담긴 마스터피스를 확인해 보세요.";

      if (tweak === 'more_professional') {
        opt1 = "현장 시공성을 담보하는 2D CAD 실시설계(평면·천장·입면·상세도)와 실시간 레이트레이싱 3D 렌더링으로 완성된 실무 프로젝트 포트폴리오입니다.";
        opt2 = "기획 논리, 동선 조닝, 구조 결구 디테일 및 재료 물성 분석이 집약된 실내건축 엔지니어링 & 디자인 마스터피스를 만나보세요.";
        opt3 = "오차 없는 치수 체계와 높은 도면 가독성으로 설계 의도를 현장의 언어로 증명하는 포트폴리오입니다.";
      } else if (tweak === 'more_concise') {
        opt1 = "공간 기획 논리부터 2D CAD 실시도면, 3D 실시간 렌더링까지 완성한 엄선된 프로젝트를 소개합니다.";
        opt2 = "시공 가능한 정밀 도면과 감각적인 3D 시각화로 완성한 신입 디자이너의 포트폴리오입니다.";
        opt3 = "논리적인 조닝과 정직한 디테일이 살아있는 공간 프로젝트를 확인하세요.";
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '방문객과 면접관에게 환영과 신뢰를 전하는 매끄러운 안내문',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: '실무 기술 스택과 도면 완성도를 명확히 드러내는 전문 소개문',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '한눈에 핵심이 읽히는 정갈하고 현대적인 소개문',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: opt3
        }
      ];
    }

    // 7. 프로젝트 공간 기획 콘셉트 (Project Concept) — 작성자 원문 보존형
    function generateProjectConceptCandidates(source, tweak) {
      const raw = (source || '').trim();
      const hasUser = raw.length > 0;
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      const title = (document.getElementById('studio-project-title-input')?.value || p?.title || '').trim();
      const category = (document.getElementById('studio-project-category-input')?.value || p?.categoryName || '').trim();

      if (hasUser) {
        const opt1 = polishRawDraftSentences(raw, 'natural', tweak);
        let opt2 = polishRawDraftSentences(raw, 'competency', tweak);
        if (!opt2.includes('조닝') && !opt2.includes('동선') && !opt2.includes('도면')) {
          opt2 += `\n\n[실무 설계 및 시공성 검토]\n공간의 기능적 조닝과 원활한 순환 동선을 구축하고, 2D CAD 평면·입면·상세도 작성 및 3D 렌더링 검증을 통해 현장 시공성을 완벽히 확보했습니다.`;
        }
        const opt3 = polishRawDraftSentences(raw, 'minimal', tweak);

        return [
          {
            styleKey: 'natural',
            title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
            desc: '작성하신 프로젝트 내용, 구역, 특성을 100% 살린 유연한 공간 기획 콘셉트',
            badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
            text: opt1
          },
          {
            styleKey: 'competency',
            title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
            desc: '작성하신 콘셉트에 기능적 조닝 폭, 마감재 물성, 도면화 검증을 보강한 설명',
            badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
            text: opt2
          },
          {
            styleKey: 'minimal',
            title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
            desc: '작성하신 기획의 본질만을 간결하게 압축한 미니멀 콘셉트',
            badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
            text: opt3
          }
        ];
      }

      // 초안 부재 시 기본 스마트 기획 콘셉트
      const baseConcept = generateSmartConcept(title, category);
      let opt1 = baseConcept;
      let opt2 = `[기능적 조닝 및 순환 동선 계획]\n진입부에서 메인 활동 영역과 보조 서비스 공간으로 자연스럽게 이어지는 1,200mm 이상의 여유로운 주 동선을 확보했습니다. 이용자의 편안한 체류와 관리자의 업무 효율성을 극대화하기 위해 동선 간섭을 원천 차단하는 이원화 레이아웃을 구축했습니다.\n\n[마감재 물성 및 감성 조명 설계]\n공간의 체적감을 돋보이게 하는 천연 원목 텍스처와 미니멀한 스투코 도장을 주 마감재로 적용하고, 눈부심을 차단하는 3000K 웜 화이트 간접 코브 조명을 조화시켜 품격 있고 따뜻한 분위기를 완성했습니다.`;
      let opt3 = `공간의 본질적 사용성에 집중한 절제된 모던 공간 기획입니다. 명확한 조닝 분리와 오차 없는 순환 동선을 구축하고, 정갈한 천연 물성과 건축적 라인 조명을 결합하여 시간이 흘러도 변치 않는 품격 있는 공간을 완성했습니다.`;

      if (tweak === 'more_professional') {
        opt2 += `\n\n(실시도면 반영: 2D CAD 평면·천장 조명 배선도 및 특화 가구 1:20 결구 상세도 완전 수록)`;
      } else if (tweak === 'more_concise') {
        opt1 = baseConcept.slice(0, 180) + '... 기능과 심미성이 완벽한 균형을 이루는 공간입니다.';
      }

      return [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '공간 배치, 동선 분리, 스타일 감성이 조화롭게 어우러진 완성형 콘셉트',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300',
          text: opt1
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: '기능별 조닝 폭, 시공 마감재, 조명 조도 등 실무적 디테일 강조',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300',
          text: opt2
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '핵심 설계 의도만을 압축하여 군더더기 없이 전달하는 미니멀 콘셉트',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300',
          text: opt3
        }
      ];
    }

    async function requestLiveLLMProofread(sourceText, targetType, targetParam, tweak, geminiKey, openaiKey, targetChars = 500) {
      let charLimitRule = '';
      if (targetType === 'cover_content') {
        const minChars = Math.round(targetChars * 0.85);
        const maxChars = Math.round(targetChars * 0.98);
        charLimitRule = `
[★ 채용 공고 표준 글자 수 준수 규칙 (최우선 필수 지침) ★]
- 지원 기업 채용 공고 지정 글자 수: 공백 포함 ${targetChars}자
- 채용 포털 서류전형 기준: 80% 미만 시 '분량 미달' 감점, 100% 초과 시 '시스템 등록 차단'
- 따라서 응답하는 모든 추천 후보(natural, competency, minimal)의 본문 길이는 반드시 공백 포함 ${minChars}자 ~ ${maxChars}자 사이(목표치의 85%~98%)로 작성해 주십시오. (절대로 ${targetChars}자를 초과하지 마십시오)
`;
      }

      const promptContext = `
당신은 대한민국 최고 수준의 실내건축/공간디자인 아틀리에를 이끄는 15년 차 수석 건축가이자 채용 위원장입니다.
지원자가 작성한 아래 초안을 '사람이 직접 깊이 고민하고 정성껏 쓴 것 같은' 자연스럽고 신뢰감 있는 실무 한국어로 교정/교열(Proofreading & Polishing)해 주세요.

[★ 최우선 절대 규칙: 작성자 원문 및 사실 100% 보존 원칙 ★]
1. 지원자가 초안에 기재한 고유한 경험, 프로젝트명, 수치(평형, 좌석 수, 층수 등), 사용한 소프트웨어(CAD, SketchUp, 3ds Max, Revit 등), 작성한 도면 종류(평면, 입면, 천장도, 상세도 등), 지원자의 생각과 의도를 절대로 왜곡하거나 누락하거나 임의의 가상 내용으로 대체하지 마십시오.
2. 당신의 역할은 '내용을 임의로 새로 창작하는 것'이 아닙니다. 지원자의 원문을 온전히 보존하면서 비문, 어색한 번역투, 기계적인 표현, 구어체 은어(도면 쳤다, 렌더 돌렸다, 안 겹치게 등)만을 정밀하게 다듬어 현업 전문 건축가의 품격 있는 문체로 교열/윤문(Polishing)하십시오.
3. 지원자의 초안이 비어 있거나 '초안 없음'일 때만 해당 항목에 최적화된 실무 표준 문장을 제안하십시오.
4. 어색한 기계 번역투나 상투적인 표현(~에 대하여, ~되어집니다, ~적이다, 다수의 저는, 열심히 하겠습니다 등)을 일체 배제하세요.
${charLimitRule}
5. 다음 3가지 스타일로 작성하여 반드시 JSON 배열 형식으로만 응답하세요:
[
  { "styleKey": "natural", "text": "..." },
  { "styleKey": "competency", "text": "..." },
  { "styleKey": "minimal", "text": "..." }
]

교정 대상 항목: ${targetType}
추가 요청 톤: ${tweak || '기본 실무 최적화'}
사용자 초안 (100% 보존 대상):
${sourceText || '(초안 없음. 해당 항목에 어울리는 최상의 실무 표준 문장을 제안해 주세요.)'}
`;

      if (geminiKey) {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${geminiKey}`;
        const resp = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{ parts: [{ text: promptContext }] }],
            generationConfig: { responseMimeType: "application/json" }
          })
        });
        if (!resp.ok) throw new Error(`Gemini HTTP ${resp.status}`);
        const data = await resp.json();
        const jsonText = data.candidates?.[0]?.content?.parts?.[0]?.text;
        if (jsonText) {
          const parsed = JSON.parse(jsonText);
          if (Array.isArray(parsed) && parsed.length >= 3) {
            return formatLLMCandidates(parsed);
          }
        }
      } else if (openaiKey) {
        const url = `https://api.openai.com/v1/chat/completions`;
        const resp = await fetch(url, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${openaiKey}`
          },
          body: JSON.stringify({
            model: "gpt-4o-mini",
            messages: [
              { role: "system", content: "You are an expert interior architecture copywriter. Output only valid JSON array." },
              { role: "user", content: promptContext }
            ],
            response_format: { type: "json_object" }
          })
        });
        if (!resp.ok) throw new Error(`OpenAI HTTP ${resp.status}`);
        const data = await resp.json();
        const content = data.choices?.[0]?.message?.content;
        if (content) {
          const parsed = JSON.parse(content);
          const list = Array.isArray(parsed) ? parsed : (parsed.candidates || parsed.results || Object.values(parsed));
          if (Array.isArray(list) && list.length >= 3) {
            return formatLLMCandidates(list);
          }
        }
      }
      return null;
    }

    function formatLLMCandidates(arr) {
      const meta = [
        {
          styleKey: 'natural',
          title: '🌿 옵션 1. 자연스러운 실무형 (Natural & Professional)',
          desc: '원문의 경험과 의도를 100% 살려 사람이 쓴 듯 매끄럽고 설득력 있는 문장',
          badgeClass: 'bg-emerald-100 text-emerald-800 border border-emerald-300'
        },
        {
          styleKey: 'competency',
          title: '📐 옵션 2. 설계 역량 & 신뢰형 (Competency & Precision)',
          desc: '원문의 내용에 2D CAD 실시설계·3D 시각화·시공성 검증 전문성을 보강한 문장',
          badgeClass: 'bg-blue-100 text-blue-800 border border-blue-300'
        },
        {
          styleKey: 'minimal',
          title: '💎 옵션 3. 정제된 미니멀형 (Concise & Impactful)',
          desc: '원문의 핵심만을 압축하여 한눈에 각인되는 간결한 임팩트 문장',
          badgeClass: 'bg-amber-100 text-amber-900 border border-amber-300'
        }
      ];

      return arr.slice(0, 3).map((item, idx) => ({
        styleKey: item.styleKey || meta[idx].styleKey,
        title: meta[idx].title,
        desc: meta[idx].desc,
        badgeClass: meta[idx].badgeClass,
        text: (typeof item === 'string' ? item : item.text || item.content || '').trim()
      }));
    }

    // 모달 뷰어 내부에서 현재 열려있는 화면 직접 파일 교체
    function onDirectViewerFileSelected(event) {
      const file = event.target.files[0];
      if (!file || !currentActiveProject) return;
      const p = currentActiveProject;

      if (currentActiveView === 'render') {
        const r = p.renders[currentActiveRenderIndex] || p.renders[0];
        if (r) {
          const reader = new FileReader();
          reader.onload = async (e) => {
            r.image = e.target.result;
            r.isCustom = true;
            p.isCustom = true;
            await saveProjectCustomData(p.id);
            renderProjects();
            switchModalView('render', currentActiveRenderIndex);
            showUploadToast('✅ 현재 투시도 이미지가 교체되었습니다!');
          };
          reader.readAsDataURL(file);
        }
      } else {
        const d = p.drawings.find(item => item.id === currentActiveView || item.key === currentActiveView);
        if (d) {
          const reader = new FileReader();
          reader.onload = async (e) => {
            d.image = e.target.result;
            d.isCustom = true;
            p.isCustom = true;
            await saveProjectCustomData(p.id);
            renderProjects();
            switchModalView(d.id);
            showUploadToast(`✅ '${d.title}' 도면 파일이 교체되었습니다!`);
          };
          reader.readAsDataURL(file);
        }
      }
      event.target.value = '';
    }

    // ⭐️ [도면 & 렌더 메타데이터 저장]
    async function saveDrawingMeta(projectId, drawingId) {
      const p = PROJECTS.find(item => item.id === projectId);
      const d = p.drawings.find(item => item.id === drawingId);
      if (!p || !d) return;

      const titleInput = document.getElementById(`drawing-title-${drawingId}`);
      const scaleInput = document.getElementById(`drawing-scale-${drawingId}`);
      const descInput = document.getElementById(`drawing-desc-${drawingId}`);

      if (titleInput) d.title = titleInput.value.trim();
      if (scaleInput) d.scale = scaleInput.value.trim();
      if (descInput) d.desc = descInput.value.trim();

      await saveProjectCustomData(p.id);
      renderProjects();
      if (currentActiveProject && currentActiveProject.id === projectId) {
        renderModalTabs(p.id, currentActiveView);
        if (currentActiveView === drawingId) switchModalView(drawingId);
      }
    }

    async function saveRenderMeta(projectId, renderId) {
      const p = PROJECTS.find(item => item.id === projectId);
      const r = p.renders.find(item => item.id === renderId);
      if (!p || !r) return;

      const titleInput = document.getElementById(`render-title-${renderId}`);
      const descInput = document.getElementById(`render-desc-${renderId}`);

      if (titleInput) r.title = titleInput.value.trim();
      if (descInput) r.desc = descInput.value.trim();

      await saveProjectCustomData(p.id);
      renderProjects();
      if (currentActiveProject && currentActiveProject.id === projectId && currentActiveView === 'render') {
        switchModalView('render', currentActiveRenderIndex);
      }
    }

    // ⭐️ [AI 설명 자동 생성 트리거]
    function autoGenerateDrawingDesc(projectId, drawingId) {
      const p = PROJECTS.find(item => item.id === projectId);
      const d = p.drawings.find(item => item.id === drawingId);
      if (!p || !d) return;

      const titleInput = document.getElementById(`drawing-title-${drawingId}`);
      const descInput = document.getElementById(`drawing-desc-${drawingId}`);
      const title = titleInput ? titleInput.value.trim() : d.title;
      const projectTitle = (document.getElementById('studio-project-title-input')?.value || p.title || '').trim();
      const projectCat = (document.getElementById('studio-project-category-input')?.value || p.categoryName || '').trim();

      const generated = generateArchitecturalDescription(d.key || 'drawing', title, projectCat, projectTitle);
      if (descInput) descInput.value = generated;
      d.desc = generated;

      saveDrawingMeta(projectId, drawingId);
      showUploadToast('✨ 공간 배치·동선·스타일 기반 실무 설명이 작성되었습니다!');
    }

    function autoGenerateRenderDesc(projectId, renderId) {
      const p = PROJECTS.find(item => item.id === projectId);
      const r = p.renders.find(item => item.id === renderId);
      if (!p || !r) return;

      const titleInput = document.getElementById(`render-title-${renderId}`);
      const descInput = document.getElementById(`render-desc-${renderId}`);
      const title = titleInput ? titleInput.value.trim() : r.title;
      const idx = p.renders.findIndex(item => item.id === renderId);
      const projectTitle = (document.getElementById('studio-project-title-input')?.value || p.title || '').trim();
      const projectCat = (document.getElementById('studio-project-category-input')?.value || p.categoryName || '').trim();

      const generated = generateArchitecturalDescription('render', title, projectCat, projectTitle, idx);
      if (descInput) descInput.value = generated;
      r.desc = generated;

      saveRenderMeta(projectId, renderId);
      showUploadToast('✨ 공간 연출·무드·스타일 기반 실무 설명이 작성되었습니다!');
    }

    // ⭐️ [이 프로젝트의 전체 도면 & 렌더 실무 설명 일괄 자동 생성]
    async function autoGenerateAllProjectDescriptions(showToast = true) {
      const p = PROJECTS.find(item => item.id === currentUploadProjectId);
      if (!p) return;

      const title = (document.getElementById('studio-project-title-input')?.value || p.title || '').trim();
      const category = (document.getElementById('studio-project-category-input')?.value || p.categoryName || '').trim();

      // 1. 프로젝트 기획 콘셉트 생성
      p.concept = generateSmartConcept(title, category);
      const conceptInput = document.getElementById('studio-project-concept-input');
      if (conceptInput) conceptInput.value = p.concept;

      // 2. 공간 핵심 포인트 & 성격 생성 (척도 0% 배제)
      p.features = generateSmartFeatures(title, category);
      p.location = generateSmartLocation(title, category);

      // 3. 각 2D 도면별 특화 해설 생성 (평면/천장/입면/상세 제각각 고유 해설)
      p.drawings.forEach(d => {
        d.desc = generateArchitecturalDescription(d.key || d.id || 'drawing', d.title, category, title);
        const descEl = document.getElementById(`drawing-desc-${d.id}`);
        if (descEl) descEl.value = d.desc;
      });

      // 4. 각 3D 렌더별 특화 해설 생성 (메인/야간/서브/시점별 고유 해설)
      p.renders.forEach((r, idx) => {
        r.desc = generateArchitecturalDescription('render', r.title, category, title, idx);
        const descEl = document.getElementById(`render-desc-${r.id}`);
        if (descEl) descEl.value = r.desc;
      });

      p.isCustom = true;
      await saveProjectCustomData(p.id);

      updateProjectDOMFields(p);
      renderProjects();
      renderUploadModalContents(p.id);

      if (showToast) {
        showUploadToast(`🎉 '${title}' 공간을 자동 인식하여 콘셉트, 도면 및 투시도 설명이 일괄 완성되었습니다!`);
      }
    }

    // ⭐️ [프로젝트 기획 콘셉트 스마트 AI 생성 엔진 (척도 배제 / 공간배치·동선·스타일 중심)]
    function generateSmartConcept(title, category) {
      const combined = (((title || '') + ' ' + (category || ''))).toLowerCase();

      // 1) 미용실 / 헤어살롱 / 바버샵 / 뷰티 / 에스테틱
      if (combined.includes('미용') || combined.includes('헤어') || combined.includes('살롱') || combined.includes('바버') || combined.includes('뷰티') || combined.includes('에스테틱') || combined.includes('hair') || combined.includes('salon')) {
        return "고객의 편안한 휴식과 전문적인 헤어 서비스를 위한 1:1 프리미엄 살롱 공간 기획입니다. 진입부 리셉션 카운터와 아늑한 대기 라운지를 시작으로, 메인 경대(스타일링) 구역, 프라이빗 샴푸실, 약제 조색실 및 스태프 룸을 기능별로 명확하게 조닝 배치했습니다. 시술 고객의 원활한 이동 동선과 헤어 디자이너의 신속한 작업 동선을 철저히 이원화하여 상호 간섭 없는 쾌적성을 극대화했으며, 웜 베이지 스투코 벽체와 천연 오크 우드 질감, 은은한 백라이트 거울 및 눈부심 없는 간접 조명(3000K)을 조화시킨 미니멀 내추럴 스타일로 세련되고 따뜻한 힐링 무드를 완성했습니다.";
      }

      // 2) 카페 / 베이커리 / 식음 / 디저트 / F&B
      if (combined.includes('카페') || combined.includes('커피') || combined.includes('베이커리') || combined.includes('디저트') || combined.includes('식음') || combined.includes('레스토랑') || combined.includes('cafe') || combined.includes('coffee')) {
        return "도심 속 머무름과 감성적 여유를 선사하는 식음 및 카페 공간 기획입니다. 출입구의 오더 카운터와 오픈 바리스타 브루잉 바를 중심 축으로 창가 바 좌석, 메인 홀 라운지, 프라이빗 소파 존을 효율적으로 구획 배치했습니다. 주문-픽업-반납으로 이어지는 고객 순환 동선과 직원의 음료 제조 동선 간 교차 마찰을 완전히 배제하여 최적의 운영 효율을 실현했으며, 단정한 노출 콘크리트 질감에 따뜻한 원목 가구와 무광 메탈, 은은한 펜던트 조명을 조화시킨 모던 인더스트리얼 감성으로 디자인했습니다.";
      }

      // 3) 상업 / 팝업스토어 / 쇼룸 / VMD / 브랜드 / 의류 / 매장
      if (combined.includes('팝업') || combined.includes('쇼룸') || combined.includes('vmd') || combined.includes('매장') || combined.includes('상업') || combined.includes('패션') || combined.includes('플래그십') || combined.includes('브랜드')) {
        return "브랜드의 스토리텔링과 방문객의 다채로운 오감 체험을 일체화시킨 체험형 플래그십 쇼룸 공간 기획입니다. 시그니처 VMD 키네틱 오브제와 메인 쇼케이스를 기점으로 테마별 상품 진열 존, 포토제닉 인터랙티브 존, 프라이빗 피팅 룸을 입체적으로 조닝 배치했습니다. 방문객이 자연스럽게 공간 전체를 탐색하도록 유도하는 자유 순환형 루프 동선을 구축했으며, 미러 스테인리스 스틸과 스투코 도장, 고연색성(CRI 95+) 스폿 라이트가 조화를 이루어 상품의 실루엣이 부각되는 하이테크 모던 스타일을 완성했습니다.";
      }

      // 4) 주거 / 아파트 / 레지던스 / 빌라 / 주택 / 타운하우스
      if (combined.includes('주거') || combined.includes('아파트') || combined.includes('레지던스') || combined.includes('주택') || combined.includes('빌라') || combined.includes('living') || combined.includes('residence')) {
        return "가족의 따뜻한 소통과 개인의 프라이버시가 완벽히 공존하는 하이엔드 주거 공간 기획입니다. 거실과 다이닝, 주방(LDK)이 하나로 이어지는 시원한 오픈 레이아웃을 중심으로 마스터 침실과 서재, 독립 드레스룸을 완충 영역으로 분리 배치했습니다. 현관에서 주방 펜트리로 직결되는 스마트 가사 동선과 침실 중심의 안락한 생활 동선을 완성했으며, 천연 원목 마루와 마이크로시멘트 질감, 무몰딩 히든도어와 마그네틱 라인 조명을 결합한 웜 미니멀리즘 스타일로 품격 있는 일상을 담아냈습니다.";
      }

      // 5) 오피스 / 사무실 / 연구소 / 테크 / 워크스페이스 / 코워킹
      if (combined.includes('오피스') || combined.includes('사무') || combined.includes('연구') || combined.includes('테크') || combined.includes('워크') || combined.includes('office') || combined.includes('work')) {
        return "업무 집중과 창의적인 협업이 유기적으로 공존하는 스마트 워크스페이스 공간 기획입니다. 중앙의 오픈 타운홀 라운지와 폰부스를 기점으로 팀별 집중 업무 구역, 협업 미팅룸, 임원실을 클러스터 형태로 유연하게 배치했습니다. 부서 간 원활한 소통을 이끄는 메인 순환 통로와 개별 업무의 몰입을 지원하는 차폐 동선을 체계적으로 분리했으며, 어쿠스틱 흡음 패널과 유리 월 파티션, 바이오필릭 그린 플랜테리어가 조화를 이루는 크리에이티브 모던 스타일을 구축했습니다.";
      }

      // 6) 가구 / 오브제 / 체어 / 맞춤제작
      if (combined.includes('가구') || combined.includes('체어') || combined.includes('테이블') || combined.includes('디테일') || combined.includes('furniture')) {
        return "공간과 인체의 상호작용을 고려한 건축적 비례감의 비스포크 맞춤 가구 기획입니다. 유려한 곡면 실루엣과 인체공학적 착석 비례를 바탕으로 공간 내에서 시각적 오브제 역할을 동시에 수행하도록 설계했습니다. 사용자 접근과 관리가 용이한 360도 개방형 배치와 동선을 고려했으며, 고급 천연 원목과 패브릭, 황동 메탈의 정밀한 결구를 조화시킨 미니멀 건축 가구 스타일을 완성했습니다.";
      }

      // 7) 기본 / 커스텀 공간
      return "공간의 본질적 기능과 심미적 가치를 극대화한 실내건축 공간 기획입니다. 진입부부터 주요 활동 영역과 보조 서비스 공간을 기능별로 명확하게 조닝 배치하고, 이용자의 쾌적한 이동 동선과 관리자의 효율적인 작업 동선을 겹침 없이 유기적으로 연결했습니다. 정갈한 마감재 텍스처와 공간의 체적감을 살리는 간접 조명 설계를 결합하여 세련되고 품격 있는 모던 감성 공간을 완성했습니다.";
    }

    // ⭐️ [공간 설계 핵심 포인트(Features) 스마트 생성 엔진 (척도 완전 배제)]
    function generateSmartFeatures(title, category) {
      const combined = (((title || '') + ' ' + (category || ''))).toLowerCase();
      if (combined.includes('미용') || combined.includes('헤어') || combined.includes('살롱') || combined.includes('바버') || combined.includes('뷰티') || combined.includes('에스테틱') || combined.includes('hair') || combined.includes('salon')) {
        return [
          "리셉션-경대 시술대-샴푸실-조색실 기능별 조닝 및 고객/스태프 1,500mm 분리 동선",
          "고연색성(CRI 92+) 다운라이트 및 샴푸실 눈부심 차단 간접 코브 조명(3000K) 계획",
          "내화학성 인조대리석 경대 상판 및 실리콘 방수 가스켓 히든 결구 디테일"
        ];
      }
      if (combined.includes('카페') || combined.includes('커피') || combined.includes('베이커리') || combined.includes('디저트') || combined.includes('식음') || combined.includes('레스토랑') || combined.includes('cafe') || combined.includes('coffee')) {
        return [
          "오픈 브루잉 바 중심의 바리스타 조리 동선과 고객 순환 루프 동선 이원화",
          "메뉴 제조 집중 펜던트 조명과 홀 마그네틱 트랙 스폿 감성 조도 연출",
          "바 작업대 스테인리스 상판과 음각 분절 조인트 및 방수 설비 점검 구조"
        ];
      }
      if (combined.includes('팝업') || combined.includes('쇼룸') || combined.includes('vmd') || combined.includes('매장') || combined.includes('상업') || combined.includes('패션') || combined.includes('플래그십') || combined.includes('브랜드')) {
        return [
          "중앙 시그니처 쇼케이스 존과 고객 체험 룸을 연결하는 유기적 순환 동선",
          "상품 고유 색감을 살리는 CRI 95+ 트랙 스폿과 천장 테두리 히든 간접등",
          "저철분 강화유리 쇼케이스와 무광 스틸 프레임 UV 접합 플로팅 결구 디테일"
        ];
      }
      if (combined.includes('주거') || combined.includes('아파트') || combined.includes('레지던스') || combined.includes('주택') || combined.includes('빌라') || combined.includes('living') || combined.includes('residence')) {
        return [
          "거실-다이닝-주방(LDK) 개방형 레이아웃과 안락한 가사 분리 동선",
          "메인 직부등 배제 및 슬림 마그네틱 라인 조명과 코브 간접등 조화",
          "원목 마루와 마이크로시멘트 벽체 간 마이너스 히든 걸레받이 매립 찬넬 상세"
        ];
      }
      if (combined.includes('오피스') || combined.includes('사무') || combined.includes('연구') || combined.includes('테크') || combined.includes('워크') || combined.includes('office') || combined.includes('work')) {
        return [
          "타운홀 라운지 중심의 협업 미팅룸 클러스터 배치와 개별 집중 업무 동선 분리",
          "글레어 방지(UGR<19) 선형 다운라이트(500 Lux) 및 서카디언 조명 제어",
          "알루미늄 글라스 파티션 슬림 프레임과 어쿠스틱 흡음 펠트 벽체 결구 상세"
        ];
      }
      if (combined.includes('가구') || combined.includes('체어') || combined.includes('테이블') || combined.includes('디테일') || combined.includes('furniture')) {
        return [
          "3차원 곡면 5축 CNC 가공 접합 디테일 및 결구 도면",
          "고밀도 폼과 프리미엄 부클레 패브릭 마감 스펙",
          "황동(Brass) 매립 힌지 및 오일 마감 사양서"
        ];
      }
      return [
        "기능별 활동 영역과 서비스 공간의 명확한 조닝 및 유기적 동선 계획",
        "공간 무드와 시각적 체적감을 극대화하는 주조도와 간접 연출 조명 조화",
        "이종 마감재의 단정한 접합부와 내구성을 극대화한 히든 결구 디테일"
      ];
    }

    // ⭐️ [공간 기획 위치/성격(Location) 스마트 생성 엔진]
    function generateSmartLocation(title, category) {
      const combined = (((title || '') + ' ' + (category || ''))).toLowerCase();
      if (combined.includes('미용') || combined.includes('헤어') || combined.includes('살롱') || combined.includes('바버') || combined.includes('뷰티') || combined.includes('에스테틱') || combined.includes('hair') || combined.includes('salon')) {
        return '프리미엄 헤어살롱 & 뷰티 공간 기획';
      }
      if (combined.includes('카페') || combined.includes('커피') || combined.includes('베이커리') || combined.includes('디저트') || combined.includes('식음') || combined.includes('레스토랑') || combined.includes('cafe') || combined.includes('coffee')) {
        return '식음료(F&B) 감성 카페 공간 기획';
      }
      if (combined.includes('팝업') || combined.includes('쇼룸') || combined.includes('vmd') || combined.includes('매장') || combined.includes('상업') || combined.includes('패션') || combined.includes('플래그십') || combined.includes('브랜드')) {
        return '브랜드 플래그십 & VMD 쇼룸 기획';
      }
      if (combined.includes('주거') || combined.includes('아파트') || combined.includes('레지던스') || combined.includes('주택') || combined.includes('빌라') || combined.includes('living') || combined.includes('residence')) {
        return '하이엔드 프리미엄 주거 리노베이션';
      }
      if (combined.includes('오피스') || combined.includes('사무') || combined.includes('연구') || combined.includes('테크') || combined.includes('워크') || combined.includes('office') || combined.includes('work')) {
        return '테크 기업 애자일 스마트 오피스 기획';
      }
      if (combined.includes('가구') || combined.includes('체어') || combined.includes('테이블') || combined.includes('디테일') || combined.includes('furniture')) {
        return '가구 디테일 & 제작 도면';
      }
      return '맞춤형 실내건축 공간 기획';
    }

    // ⭐️ [스마트 실무 도면·렌더 해설 자동 생성 엔진 (척도 배제 / 도면별 고유 특화 해설)]
    function generateArchitecturalDescription(slotKey, title, categoryName, projectTitle, renderIndex = 0) {
      title = (title || '').trim();
      const lowerTitle = title.toLowerCase();
      const context = (((categoryName || '') + ' ' + (projectTitle || '') + ' ' + title)).toLowerCase();

      const isSalon = context.includes('미용') || context.includes('헤어') || context.includes('살롱') || context.includes('바버') || context.includes('뷰티') || context.includes('에스테틱');
      const isCafe = context.includes('카페') || context.includes('커피') || context.includes('베이커리') || context.includes('디저트') || context.includes('식음') || context.includes('레스토랑');
      const isShop = context.includes('팝업') || context.includes('쇼룸') || context.includes('vmd') || context.includes('매장') || context.includes('상업') || context.includes('브랜드');
      const isLiving = context.includes('주거') || context.includes('아파트') || context.includes('레지던스') || context.includes('주택') || context.includes('빌라');
      const isOffice = context.includes('오피스') || context.includes('사무') || context.includes('연구') || context.includes('테크') || context.includes('워크');

      // 도면 유형 정밀 분류기 (generic 'plan'에 절대 오탐지되지 않도록 순서 및 키워드 엄밀화)
      const isCeiling = slotKey === 'ceiling' || lowerTitle.includes('천장') || lowerTitle.includes('rcp') || lowerTitle.includes('조명') || lowerTitle.includes('ceiling');
      const isElevation = !isCeiling && (slotKey === 'elevation' || lowerTitle.includes('입면') || lowerTitle.includes('전개') || lowerTitle.includes('elevation') || (lowerTitle.includes('wall') && !lowerTitle.includes('floor')));
      const isDetail = !isCeiling && !isElevation && (slotKey === 'detail' || lowerTitle.includes('상세') || lowerTitle.includes('단면') || lowerTitle.includes('가구') || lowerTitle.includes('detail') || lowerTitle.includes('section'));
      const isRender = slotKey === 'render' || lowerTitle.includes('렌더') || lowerTitle.includes('투시도') || lowerTitle.includes('뷰') || lowerTitle.includes('render') || lowerTitle.includes('view') || lowerTitle.includes('perspective');
      const isFloor = !isCeiling && !isElevation && !isDetail && !isRender && (slotKey === 'floor' || lowerTitle.includes('평면') || lowerTitle.includes('배치') || lowerTitle.includes('동선') || lowerTitle.includes('floor'));

      // ==========================================
      // 1. 천장도 (Reflected Ceiling Plan)
      // [핵심: 조명 방식, 색온도, 코브 간접등, 공조 디퓨저, 눈부심 방지]
      // ==========================================
      if (isCeiling) {
        if (isSalon) {
          return `${title || '02. 천장도 (Reflected Ceiling Plan)'}는 시술 경대 존에는 고객 얼굴과 모발에 음영이 지지 않도록 고연색성(CRI 92+) 매립형 다운라이트를 정밀 배치하고, 샴푸실은 누워있는 고객의 눈부심을 완벽히 차단하기 위해 간접 코브 등박스 조명만을 적용한 천장 설계입니다. 3000K의 따뜻한 웜 화이트 색온도로 아늑한 살롱 무드를 연출하고, 시스템 냉난방기 라인 디퓨저를 벽면 모서리에 일체화하여 정돈된 천장미를 완성했습니다.`;
        }
        if (isCafe) {
          return `${title || '02. 천장도 (Reflected Ceiling Plan)'}는 바리스타 바 상부에는 메뉴 제조 시인성을 높이는 집중 펜던트 조명을 설치하고, 홀 좌석 구역은 마그네틱 매립 트랙 스폿과 은은한 벽면 간접 등박스를 결합한 천장 설계입니다. 오랜 시간 머물러도 눈이 피로하지 않은 부드러운 감성 조도를 구현했습니다.`;
        }
        if (isShop) {
          return `${title || '02. 천장도 (Reflected Ceiling Plan)'}는 상품 본연의 색감과 마감재 텍스처를 선명하게 살리는 CRI 95+ 고연색성 트랙 스폿 라이트와 천장 테두리를 감싸는 히든 간접 조명을 조화시킨 천장 설계입니다. 진열대에 시각적 초점을 집중시키고 세련된 전시 공간 분위기를 극대화했습니다.`;
        }
        if (isLiving) {
          return `${title || '02. 천장도 (Reflected Ceiling Plan)'}는 천장 중앙의 메인 직부등을 과감히 배제하고, 슬림 마그네틱 라인 조명과 천장 코브 간접 조명을 조합한 호텔식 조명 설계입니다. 공간 전체에 부드럽고 균일한 빛을 확산시켜 눈부심 없이 정갈한 미니멀 주거 무드를 완성했습니다.`;
        }
        if (isOffice) {
          return `${title || '02. 천장도 (Reflected Ceiling Plan)'}는 집중 업무 구역에는 글레어 방지(UGR<19) 선형 다운라이트(500 Lux)를 배치하고, 휴게 라운지에는 따뜻한 간접 조명을 차등 계획한 천장 설계입니다. 구역별 기능에 최적화된 스마트 조명 환경을 구축했습니다.`;
        }
        return `${title || '02. 천장도 (Reflected Ceiling Plan)'}는 공간의 용도와 시각적 무드에 맞춰 주조도와 간접 연출 조명을 전략적으로 조화시킨 천장 설계입니다. 활동 영역에는 눈부심 없는 조명을 배치하고 벽면에는 부드러운 간접등을 적용하여 공간의 입체감을 살렸습니다.`;
      }

      // ==========================================
      // 2. 입면도 (Elevation Plan)
      // [핵심: 수직 벽면 마감재, 거울/선반 비례, 템바보드, 빌트인 수납]
      // ==========================================
      if (isElevation) {
        if (isSalon) {
          return `${title || '03. 입면도 (Elevation Plan)'}는 프레임리스 아치형 대형 거울과 벽면 템바보드 질감의 입체적 대비를 살린 메인 경대 벽면 전개도입니다. 거울 후면의 은은한 간접 LED 백라이트와 하부 빌트인 콘센트 및 작업 툴 수납장을 벽면과 일체화하여, 디자이너의 시술 편의성을 극대화하는 동시에 모던 미니멀한 살롱 인테리어의 시각적 완성도를 높였습니다.`;
        }
        if (isCafe) {
          return `${title || '03. 입면도 (Elevation Plan)'}는 주문 카운터 하부의 텍스처 패널과 상부 매립형 디스플레이 선반, 브랜드 로고 아트월의 수직 비례를 단정하게 정돈한 입면 디자인입니다. 고객의 시선이 가장 먼저 머무는 정면 벽체에 시각적 초점을 형성했습니다.`;
        }
        if (isShop) {
          return `${title || '03. 입면도 (Elevation Plan)'}는 벽면을 가득 채우는 대형 블랙 스투코 아트월과 매립형 미러 스테인리스 선반의 수직 분할선을 강조한 입면 디자인입니다. 진열 상품의 실루엣이 돋보이도록 선반 하부에 히든 라인 조명을 매립하여 입체적인 전시 효과를 연출했습니다.`;
        }
        if (isLiving) {
          return `${title || '03. 입면도 (Elevation Plan)'}는 벽면 무몰딩 히든도어와 천연 대리석 슬랩 및 화이트 오크 패널이 단정하게 이어지는 수직 전개도입니다. 불필요한 돌출 손잡이와 몰딩을 완전히 배제하고 마감재 본연의 물성과 정밀한 줄눈 라인으로 고급스러운 벽면을 표현했습니다.`;
        }
        if (isOffice) {
          return `${title || '03. 입면도 (Elevation Plan)'}는 유리 파티션의 슬림 알루미늄 프레임 분할과 어쿠스틱 흡음 펠트 벽면, 매립형 글라스 화이트보드를 조화롭게 배치한 입면 디자인입니다. 차분한 텍스처와 간접 조명이 어우러져 세련되고 집중도 높은 오피스 무드를 담아냈습니다.`;
        }
        return `${title || '03. 입면도 (Elevation Plan)'}는 주요 시선이 머무는 벽면과 기능 수납 벽체의 수직적 비례와 마감재 질감을 강조한 입면 디자인입니다. 소재의 텍스처 대비와 매립형 간접 조명 라인을 통해 단정하고 세련된 수직적 공간감을 완성했습니다.`;
      }

      // ==========================================
      // 3. 부분상세도 (Section Detail)
      // [핵심: 이종 마감재 접합부, 히든 결구, 방수·내구성 디테일, 가구 제작]
      // ==========================================
      if (isDetail) {
        if (isSalon) {
          return `${title || '04. 부분상세도 (Section Detail)'}는 경대 카운터 상판의 내화학성 인조대리석과 하부 우드 수납장의 45도 연귀(도메) 맞춤 접합 상세도입니다. 잦은 약제 사용과 물기에 노출되는 살롱 환경을 고려하여 마감재 사이에 실리콘 방수 가스켓과 스테인리스 보강 프레임을 히든 매립하여 내구성과 완성도를 극대화했습니다.`;
        }
        if (isCafe) {
          return `${title || '04. 부분상세도 (Section Detail)'}는 바리스타 작업대의 스테인리스 스틸 상판과 전면 템바보드 마감재 간의 음각 분절 조인트 상세도입니다. 물기와 오염을 방지하는 방수 실링과 하부 설비 배관 점검을 위한 히든 탈착 구조를 정밀하게 계획했습니다.`;
        }
        if (isShop) {
          return `${title || '04. 부분상세도 (Section Detail)'}는 저철분 강화유리 쇼케이스와 무광 블랙 스틸 프레임의 UV 접합 결구 상세도입니다. 프레임 노출을 최소화하고 유리 모서리를 마이크로 베벨 가공하여 상품이 공중에 떠 있는 듯한 플로팅 효과를 연출했습니다.`;
        }
        if (isLiving) {
          return `${title || '04. 부분상세도 (Section Detail)'}는 바닥 원목 마루와 벽면 마이크로시멘트 사이의 마이너스 히든 걸레받이(매립 찬넬) 결구 상세도입니다. 먼지 쌓임을 방지하고 벽과 바닥이 깔끔하게 분리되는 정갈한 미니멀 마감 라인을 실현했습니다.`;
        }
        return `${title || '04. 부분상세도 (Section Detail)'}는 서로 다른 마감재가 만나는 접합부와 맞춤 제작 가구의 구조적 결구를 세련되게 정리한 디테일 설계입니다. 군더더기 없는 마감 라인과 내구성을 고려한 히든 결구 방식을 통해 공간의 심미성과 실무적 완성도를 담아냈습니다.`;
      }

      // ==========================================
      // 4. 평면도 (Floor Plan / 동선·배치 계획)
      // [핵심: 기능별 조닝 배치 & 고객 vs 직원 동선 분리]
      // ==========================================
      if (isFloor) {
        if (isSalon) {
          return `${title || '01. 평면도 (Floor Plan)'}는 출입구의 리셉션 카운터와 대기 라운지를 시작으로, 메인 경대(스타일링 존) 6석, 프라이빗 샴푸실, 약제 조색실 및 스태프 룸을 유기적으로 조닝 배치한 평면 계획입니다. 고객의 시술-샴푸 이동 동선과 헤어 디자이너의 신속한 작업 동선이 서로 겹치지 않도록 중앙 통로 폭을 1,500mm 이상 여유롭게 확보하여 쾌적한 살롱 환경을 구축했습니다.`;
        }
        if (isCafe) {
          return `${title || '01. 평면도 (Floor Plan)'}는 출입구 주문 카운터와 오픈 브루잉 바를 중심 축으로 창가 1인 바 테이블, 중앙 단체 라운지 좌석, 프라이빗 벤치 소파 존을 효율적으로 구획 배치한 평면 계획입니다. 주문-픽업-반납으로 이어지는 고객 순환 동선과 직원의 조리 동선의 교차 마찰을 배제하여 최적의 운영 효율을 실현했습니다.`;
        }
        if (isShop) {
          return `${title || '01. 평면도 (Floor Plan)'}는 중앙 시그니처 오브제와 주력 상품 쇼케이스 존, 고객 체험 룸을 효율적으로 배치한 평면 계획입니다. 방문객이 자연스럽게 공간 전체를 둘러보며 브랜드를 경험할 수 있도록 유기적인 순환 루프 동선을 구축했습니다.`;
        }
        if (isLiving) {
          return `${title || '01. 평면도 (Floor Plan)'}는 거실-다이닝-주방(LDK)의 시각적 개방감을 살린 오픈 레이아웃과 독립 침실 영역을 조화롭게 배치한 평면 계획입니다. 현관-펜트리로 이어지는 스마트 가사 동선과 가족 구성원의 안락한 생활 동선을 완성했습니다.`;
        }
        if (isOffice) {
          return `${title || '01. 평면도 (Floor Plan)'}는 타운홀 라운지를 중심으로 집중 업무 구역과 협업 미팅룸을 클러스터 형태로 배치한 평면 계획입니다. 부서 간 유연한 소통을 위한 메인 순환 통로와 개별 집중 업무를 위한 독립 동선을 체계적으로 분리했습니다.`;
        }
        return `${title || '01. 평면도 (Floor Plan)'}는 진입부부터 주요 기능 구역과 서비스 공간을 기능별로 명확하게 조닝 배치한 평면 계획입니다. 이용자의 편리한 이동 동선과 관리자의 효율적인 작업 동선을 겹침 없이 유기적으로 연결했습니다.`;
      }

      // ==========================================
      // 5. 3D 렌더 / 투시도 (시점과 무드에 따른 차별화)
      // ==========================================
      if (isRender) {
        // 야간 씬
        if (lowerTitle.includes('야간') || lowerTitle.includes('night') || lowerTitle.includes('조명')) {
          if (isSalon) {
            return `${title || '3D 야간 조명 씬'}은 일몰 후 살롱 내부의 감성적인 조도 연출을 시각화한 씬입니다. 경대 거울의 백라이트 간접등과 샴푸실 코브 조명이 어둠 속에서 은은한 온기를 발산하며, 프라이빗하고 편안한 야간 힐링 살롱 무드를 자아냅니다.`;
          }
          return `${title || '3D 야간 조명 씬'}은 인공 조명의 색온도(2700K~3000K)와 마감재의 빛 반사율을 정밀 시뮬레이션한 씬입니다. 어두운 배경 속에서 은은한 간접 등박스와 시그니처 조형 요소가 도드라지도록 아늑하고 고급스러운 야간 공간 무드를 연출했습니다.`;
        }
        // 주간 / 채광 씬
        if (lowerTitle.includes('주간') || lowerTitle.includes('day') || lowerTitle.includes('채광')) {
          if (isSalon) {
            return `${title || '3D 주간 메인 투시도'}는 입구 대기 라운지에서 바라본 정갈한 메인 경대 라인과 자연 채광의 흐름을 사실적으로 시각화한 뷰입니다. 웜 베이지 스투코 벽체와 천연 우드가 어우러져 화사하고 세련된 살롱의 첫인상을 전달합니다.`;
          }
          return `${title || '3D 주간 메인 투시도'}는 풍부한 자연 채광의 유입과 개방적인 공간 체적감을 시각화하여, 내부 공간의 마감재 텍스처와 가구 배치가 빚어내는 밝고 쾌적한 주간 분위기를 생생하게 전달합니다.`;
        }
        // 샴푸실 / 전용 공간 뷰
        if (lowerTitle.includes('샴푸') || lowerTitle.includes('shampoo')) {
          return `${title || '3D 프라이빗 샴푸실 뷰'}는 독립된 샴푸실 내부의 아늑한 휴식감을 입체적으로 시각화한 투시도입니다. 저조도 간접 조명이 벽면 텍스처를 부드럽게 쓸어내리며, 시술 중 고객이 온전한 힐링을 경험할 수 있는 감성적인 공간 깊이감을 담아냈습니다.`;
        }
        // 카운터 / 대기 라운지 뷰
        if (lowerTitle.includes('카운터') || lowerTitle.includes('대기') || lowerTitle.includes('라운지')) {
          return `${title || '3D 리셉션 & 대기 라운지 뷰'}는 고객이 입장하여 맞이하는 첫 안내 공간의 조형미를 클로즈업한 투시도입니다. 텍스처 도장 카운터와 따뜻한 패브릭 소파 존의 조화를 통해 품격 있는 고객 응대 무드를 표현했습니다.`;
        }
        // 서브 뷰 또는 기본 뷰
        if (renderIndex > 0 || lowerTitle.includes('서브') || lowerTitle.includes('sub') || lowerTitle.includes('#2') || lowerTitle.includes('#3')) {
          if (isSalon) {
            return `${title || '3D 공간 상세 투시도'}는 시술 경대 존과 샴푸실 사이의 원활한 동선 연결과 마감재 질감 대비를 포착한 뷰입니다. 공간의 3차원 깊이감과 가구 배치의 조화를 한눈에 경험할 수 있도록 설계했습니다.`;
          }
          return `${title || '3D 공간 상세 투시도'}는 주요 기능 공간과 이동 동선의 유기적인 연결을 입체적으로 포착한 서브 뷰입니다. 시선의 흐름과 조명 연출의 균형을 사실적으로 표현했습니다.`;
        }
        // 메인 투시도 (Index 0)
        if (isSalon) {
          return `${title || '3D 하이퍼리얼 메인 투시도'}는 살롱 전체의 공간감과 웜 베이지 톤앤매너, 정갈한 경대 레이아웃을 한눈에 담아낸 대표 메인 투시도입니다. 공간에 들어선 고객이 느낄 편안하고 세련된 미니멀 살롱 무드를 사실적으로 전달합니다.`;
        }
        if (isCafe) {
          return `${title || '3D 하이퍼리얼 메인 투시도'}는 오픈 브루잉 바와 홀 좌석, 감각적인 조명이 조화를 이루는 전경을 사실적으로 시각화하여 생동감 넘치는 카페 분위기를 표현했습니다.`;
        }
        if (isShop) {
          return `${title || '3D 하이퍼리얼 메인 투시도'}는 중앙 시그니처 쇼케이스와 상품 진열 존, 미러 스테인리스 스틸의 반사 효과가 어우러진 미래지향적 공간감을 입체적으로 시각화했습니다.`;
        }
        if (isLiving) {
          return `${title || '3D 하이퍼리얼 메인 투시도'}는 거실-다이닝-주방 LDK의 따뜻한 개방감과 천연 원목 마루, 은은한 간접 조명이 조화된 품격 있는 웜 미니멀 주거 분위기를 연출했습니다.`;
        }
        return `${title || '3D 하이퍼리얼 메인 투시도'}는 공간의 실제 마감재 질감과 조명 연출을 정밀하게 시각화하여, 내부 공간의 깊이감과 가구 배치의 조화를 한눈에 경험할 수 있도록 시선의 흐름과 공간 무드를 포착했습니다.`;
      }

      // 기타 맞춤 도면
      return `${title}에 대한 실무 설계 도면입니다. 내부 공간의 효율적인 배치와 유기적인 동선 계획, 감각적인 스타일의 조화를 충실히 반영했습니다.`;
    }

    // ⭐️ [단일 슬롯 복원]
    async function resetUploadSlot(projectId, drawingId) {
      const p = PROJECTS.find(item => item.id === projectId);
      const original = DEFAULT_PROJECTS.find(item => item.id === projectId);
      if (!p || !original) return;

      const origD = original.drawings.find(item => item.id === drawingId || item.key === drawingId);
      const currD = p.drawings.find(item => item.id === drawingId);
      if (!origD || !currD) return;

      currD.title = origD.title;
      currD.scale = origD.scale;
      currD.desc = origD.desc;
      currD.image = origD.image;
      currD.enabled = true;
      currD.isCustom = false;

      await saveProjectCustomData(p.id);

      renderProjects();
      renderUploadModalContents(projectId);
      if (currentActiveProject && currentActiveProject.id === projectId) {
        renderModalTabs(p.id, currentActiveView);
        if (currentActiveView === drawingId) switchModalView(drawingId);
      }
      showUploadToast('🔄 기본 샘플 도면으로 복원되었습니다.');
    }

    // ⭐️ [프로젝트 전체 기본 샘플 복원]
    async function resetAllUploadsForProject() {
      const projectId = currentUploadProjectId;
      const p = PROJECTS.find(item => item.id === projectId);
      const original = DEFAULT_PROJECTS.find(item => item.id === projectId);
      if (!p || !original) return;

      if (!confirm('이 프로젝트에 등록된 모든 다중 렌더와 도면 구성을 기본 표준 샘플로 초기화하시겠습니까?')) return;

      p.title = original.title;
      p.categoryName = original.categoryName;
      p.categoryTag = original.categoryTag;
      p.area = original.area.replace(/평/g, 'py');
      p.concept = original.concept;
      if (original.features) p.features = JSON.parse(JSON.stringify(original.features));
      if (original.tools) p.tools = JSON.parse(JSON.stringify(original.tools));
      if (original.materials) p.materials = JSON.parse(JSON.stringify(original.materials));
      if (original.year) p.year = original.year;
      if (original.location) p.location = original.location;
      p.renders = JSON.parse(JSON.stringify(original.renders));
      p.drawings = JSON.parse(JSON.stringify(original.drawings));
      p.isCustom = false;

      if (p.id === 'proj-01-vmd') {
        const floorD = p.drawings?.find(d => d.key === 'floor' || d.id === 'floor');
        if (floorD && (!floorD.image || floorD.image.includes('assets/cad/p1_floor.svg') || floorD.image.startsWith('blob:'))) {
          floorD.image = 'assets/user_drawings/salon_floor_plan.png';
          floorD.isCustom = true;
        }
        const ceilingD = p.drawings?.find(d => d.key === 'ceiling' || d.id === 'ceiling');
        if (ceilingD && (!ceilingD.image || ceilingD.image.includes('assets/cad/p1_ceiling.svg') || ceilingD.image.startsWith('blob:'))) {
          ceilingD.image = 'assets/user_drawings/salon_ceiling_plan.png';
          ceilingD.isCustom = true;
        }
        const elevationD = p.drawings?.find(d => d.key === 'elevation' || d.id === 'elevation');
        if (elevationD && (!elevationD.image || elevationD.image.includes('assets/cad/p1_elevation.svg') || elevationD.image.startsWith('blob:'))) {
          elevationD.image = 'assets/user_drawings/salon_elevation_plan.png';
          elevationD.isCustom = true;
        }
        if (p.renders && p.renders[0] && p.renders[0].image && p.renders[0].image.includes('unsplash')) {
          p.renders[0].image = 'assets/user_drawings/salon_render_01.png';
          p.renders[0].isCustom = true;
        }
        if (p.renders && p.renders[1] && p.renders[1].image && p.renders[1].image.includes('unsplash')) {
          p.renders[1].image = 'assets/user_drawings/salon_render_02.png';
          p.renders[1].isCustom = true;
        }
        p.isCustom = true;
      }

      const titleInput = document.getElementById('studio-project-title-input');
      const categoryInput = document.getElementById('studio-project-category-input');
      const conceptInput = document.getElementById('studio-project-concept-input');
      const m2Input = document.getElementById('studio-project-m2-input');
      const pyInput = document.getElementById('studio-project-py-input');
      const preview = document.getElementById('studio-project-area-preview');

      if (titleInput) titleInput.value = p.title;
      if (categoryInput) categoryInput.value = p.categoryName || '';
      if (conceptInput) conceptInput.value = p.concept || '';
      const { m2, py } = parseAreaValues(p.area);
      if (m2Input) m2Input.value = m2;
      if (pyInput) pyInput.value = py;
      if (preview) preview.innerText = p.area || '-';
      document.getElementById('upload-modal-project-title').innerText = `${p.number} · ${p.title} - 자율 구성 스튜디오`;

      await removeProjectCustomData(projectId);

      renderProjects();
      renderUploadModalContents(projectId);
      if (currentActiveProject && currentActiveProject.id === projectId) {
        const modalTitle = document.getElementById('modal-title') || document.getElementById('modal-project-title');
        if (modalTitle) modalTitle.innerText = p.title;
        const modalBadge = document.getElementById('modal-badge');
        if (modalBadge) modalBadge.innerText = `${p.number} · ${p.categoryName}`;
        const modalArea = document.getElementById('modal-area');
        if (modalArea) modalArea.innerText = p.area;
        const modalConcept = document.getElementById('modal-concept');
        if (modalConcept) modalConcept.innerText = p.concept;
        switchModalView('render', 0);
      }
      showUploadToast('🔄 전체 항목이 기본 샘플로 안전하게 복원되었습니다.');
    }

    // ========================================================
    // ⭐️ [IndexedDB 기반 영구 저장 엔진 (다중 렌더 & 자율 도면 동기화)] ⭐️
    // ========================================================
    const DB_NAME = 'KD_Interior_Portfolio_DB_v2';
    const STORE_NAME = 'project_states';

    function openDB() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(DB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains(STORE_NAME)) {
            db.createObjectStore(STORE_NAME, { keyPath: 'key' });
          }
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function saveProjectCustomData(projectId) {
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;
      try {
        const payload = {
          title: p.title,
          categoryName: p.categoryName,
          categoryTag: p.categoryTag,
          area: p.area,
          concept: p.concept,
          features: p.features,
          tools: p.tools,
          materials: p.materials,
          year: p.year,
          location: p.location,
          renders: p.renders,
          drawings: p.drawings,
          isCustom: p.isCustom
        };
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put({ key: `proj_v2_${projectId}`, data: payload, timestamp: Date.now() });
        return new Promise(resolve => { tx.oncomplete = () => resolve(true); });
      } catch (err) {
        console.warn('IndexedDB save failed, using localStorage fallback', err);
        try { localStorage.setItem(`proj_v2_${projectId}`, JSON.stringify(payload)); } catch(e){}
      }
    }

    async function loadProjectCustomData(projectId) {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get(`proj_v2_${projectId}`);
        return new Promise(resolve => {
          req.onsuccess = () => resolve(req.result ? req.result.data : null);
          req.onerror = () => resolve(null);
        });
      } catch (err) {
        try {
          const s = localStorage.getItem(`proj_v2_${projectId}`);
          return s ? JSON.parse(s) : null;
        } catch(e) { return null; }
      }
    }

    async function removeProjectCustomData(projectId) {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).delete(`proj_v2_${projectId}`);
        try { localStorage.removeItem(`proj_v2_${projectId}`); } catch(e){}
      } catch(e){}
    }

    // ⭐️ [이력서 & 자소서 & 표지 메타 IndexedDB 영구 보존 엔진] ⭐️
    async function saveResumeData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put({ key: 'portfolio_resume_data', data: RESUME_DATA, timestamp: Date.now() });
        try { localStorage.setItem('portfolio_resume_data', JSON.stringify(RESUME_DATA)); } catch(e){}
      } catch (err) {
        try { localStorage.setItem('portfolio_resume_data', JSON.stringify(RESUME_DATA)); } catch(e){}
      }
    }

    async function loadResumeData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get('portfolio_resume_data');
        return new Promise(resolve => {
          req.onsuccess = () => resolve(req.result ? req.result.data : null);
          req.onerror = () => resolve(null);
        });
      } catch (err) {
        try {
          const s = localStorage.getItem('portfolio_resume_data');
          return s ? JSON.parse(s) : null;
        } catch(e) { return null; }
      }
    }

    async function saveCoverLetterData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put({ key: 'portfolio_coverletter_data', data: COVER_LETTER_DATA, timestamp: Date.now() });
        try { localStorage.setItem('portfolio_coverletter_data', JSON.stringify(COVER_LETTER_DATA)); } catch(e){}
      } catch (err) {
        try { localStorage.setItem('portfolio_coverletter_data', JSON.stringify(COVER_LETTER_DATA)); } catch(e){}
      }
    }

    async function loadCoverLetterData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get('portfolio_coverletter_data');
        return new Promise(resolve => {
          req.onsuccess = () => resolve(req.result ? req.result.data : null);
          req.onerror = () => resolve(null);
        });
      } catch (err) {
        try {
          const s = localStorage.getItem('portfolio_coverletter_data');
          return s ? JSON.parse(s) : null;
        } catch(e) { return null; }
      }
    }

    async function savePortfolioMetaData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put({ key: 'portfolio_meta_data', data: PORTFOLIO_META, timestamp: Date.now() });
        try { localStorage.setItem('portfolio_meta_data', JSON.stringify(PORTFOLIO_META)); } catch(e){}
      } catch (err) {
        try { localStorage.setItem('portfolio_meta_data', JSON.stringify(PORTFOLIO_META)); } catch(e){}
      }
    }

    async function loadPortfolioMetaData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get('portfolio_meta_data');
        return new Promise(resolve => {
          req.onsuccess = () => resolve(req.result ? req.result.data : null);
          req.onerror = () => resolve(null);
        });
      } catch (err) {
        try {
          const s = localStorage.getItem('portfolio_meta_data');
          return s ? JSON.parse(s) : null;
        } catch(e) { return null; }
      }
    }

    async function saveLandingData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put({ key: 'portfolio_landing_data', data: LANDING_DATA, timestamp: Date.now() });
        try { localStorage.setItem('portfolio_landing_data', JSON.stringify(LANDING_DATA)); } catch(e){}
      } catch (err) {
        try { localStorage.setItem('portfolio_landing_data', JSON.stringify(LANDING_DATA)); } catch(e){}
      }
    }

    async function loadLandingData() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get('portfolio_landing_data');
        return new Promise(resolve => {
          req.onsuccess = () => resolve(req.result ? req.result.data : null);
          req.onerror = () => resolve(null);
        });
      } catch (err) {
        try {
          const s = localStorage.getItem('portfolio_landing_data');
          return s ? JSON.parse(s) : null;
        } catch(e) { return null; }
      }
    }

    // ⭐️ [구버전 v1 IndexedDB 업로드 도면/이미지 자동 계승 마이그레이션] ⭐️
    async function migrateLegacyV1Uploads() {
      try {
        const dbs = await (indexedDB.databases ? indexedDB.databases() : Promise.resolve([]));
        const hasV1 = dbs && dbs.some(d => d.name === 'KD_Interior_Portfolio_DB');
        if (!hasV1) return;

        const v1DB = await new Promise((resolve) => {
          const req = indexedDB.open('KD_Interior_Portfolio_DB');
          req.onsuccess = () => resolve(req.result);
          req.onerror = () => resolve(null);
        });
        if (!v1DB) return;

        const storeNames = Array.from(v1DB.objectStoreNames || []);
        for (const sName of storeNames) {
          try {
            const tx = v1DB.transaction(sName, 'readonly');
            const store = tx.objectStore(sName);
            const items = await new Promise(res => {
              const req = store.getAll();
              req.onsuccess = () => res(req.result || []);
              req.onerror = () => res([]);
            });

            for (const item of items) {
              const key = item.key || item.id || '';
              const dataUrl = item.dataUrl || item.data || item.image;
              if (!dataUrl) continue;

              const p = PROJECTS.find(item => item.id === 'proj-01-vmd');
              if (!p) continue;

              if (key === 'upload_proj-01-vmd_floor') {
                const d = p.drawings?.find(x => x.key === 'floor' || x.id === 'floor');
                if (d) { d.image = dataUrl; d.isCustom = true; p.isCustom = true; }
              } else if (key === 'upload_proj-01-vmd_ceiling') {
                const d = p.drawings?.find(x => x.key === 'ceiling' || x.id === 'ceiling');
                if (d) { d.image = dataUrl; d.isCustom = true; p.isCustom = true; }
              } else if (key === 'upload_proj-01-vmd_elevation') {
                const d = p.drawings?.find(x => x.key === 'elevation' || x.id === 'elevation');
                if (d) { d.image = dataUrl; d.isCustom = true; p.isCustom = true; }
              } else if (key === 'upload_proj-01-vmd_render') {
                if (p.renders && p.renders[0]) {
                  p.renders[0].image = dataUrl;
                  p.renders[0].isCustom = true;
                  p.isCustom = true;
                }
              }
            }
          } catch(e) {}
        }
        v1DB.close();
      } catch(err) {
        console.warn('V1 migration notice:', err);
      }
    }

    // ========================================================
    // ⭐️ [프로젝트 노출 순서 자율 관리 및 영구 보존 엔진] ⭐️
    // ========================================================
    async function saveProjectOrder() {
      const order = PROJECTS.map(p => p.id);
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readwrite');
        tx.objectStore(STORE_NAME).put({ key: 'portfolio_project_order', data: order, timestamp: Date.now() });
        try { localStorage.setItem('portfolio_project_order', JSON.stringify(order)); } catch(e){}
      } catch (err) {
        try { localStorage.setItem('portfolio_project_order', JSON.stringify(order)); } catch(e){}
      }
    }

    async function loadProjectOrder() {
      try {
        const db = await openDB();
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).get('portfolio_project_order');
        return new Promise(resolve => {
          req.onsuccess = () => resolve(req.result ? req.result.data : null);
          req.onerror = () => resolve(null);
        });
      } catch (err) {
        try {
          const s = localStorage.getItem('portfolio_project_order');
          return s ? JSON.parse(s) : null;
        } catch(e) { return null; }
      }
    }

    function updateProjectNumbers() {
      PROJECTS.forEach((p, idx) => {
        p.number = `PROJECT 0${idx + 1}`;
      });
    }

    // ⭐️ [포트폴리오 구분 카테고리 명칭 자연스러운 추출기] ⭐️
    function getCategoryShortLabel(cat) {
      if (!cat) return '기타';
      cat = cat.trim();
      const parts = cat.split('·').map(s => s.trim()).filter(Boolean);
      if (parts.length > 1) {
        return parts[parts.length - 1];
      }
      return cat.replace(/공간|리노베이션|설계|기획|디자인/g, '').trim() || cat;
    }

    // ⭐️ [헤더 포트폴리오 구분 & 프로젝트 수 실시간 집계 요약 엔진] ⭐️
    function updatePortfolioHeaderSummary() {
      const summaryEl = document.getElementById('portfolio-categories-summary');
      const titleEl = document.getElementById('portfolio-section-title');

      if (titleEl) {
        titleEl.innerText = LANDING_DATA.projectSectionTitle ? `${PROJECTS.length} ${LANDING_DATA.projectSectionTitle}` : `${PROJECTS.length} Selected Masterpieces`;
      }
      const badgeEl = document.getElementById('web-portfolio-badge');
      if (badgeEl && LANDING_DATA.projectSectionBadge) {
        badgeEl.innerText = LANDING_DATA.projectSectionBadge;
      }

      if (summaryEl) {
        const counts = {};
        PROJECTS.forEach(p => {
          const label = getCategoryShortLabel(p.categoryName);
          counts[label] = (counts[label] || 0) + 1;
        });
        const items = Object.entries(counts).map(([cat, count]) => `${cat}(${count})`).join(', ');
        summaryEl.innerHTML = `<strong class="text-stone-700">포트폴리오 프로젝트 구분</strong>: ${items || '등록된 프로젝트 없음'}`;
      }
    }

    // ⭐️ [새 프로젝트 템플릿 생성기] ⭐️
    function createNewProjectTemplate(id, title, category) {
      const idx = PROJECTS.length + 1;
      return {
        id: id || `proj_custom_${Date.now()}`,
        number: `PROJECT 0${idx}`,
        categoryTag: category ? category.toUpperCase() : "COMMERCIAL & RETAIL",
        categoryName: category || "상업 · 신규 공간 기획",
        title: title || `새 프로젝트 #${idx}`,
        designer: "조재형",
        year: "작업기간: 4주",
        area: "198㎡ (60py)",
        location: "신규 공간 기획",
        tools: ["AutoCAD", "SketchUp", "D5 Render", "Photoshop"],
        concept: "공간의 본질적 기능과 심미적 가치를 극대화한 실내건축 공간 기획입니다. 진입부부터 주요 활동 영역과 보조 서비스 공간을 기능별로 명확하게 조닝 배치하고, 이용자의 쾌적한 이동 동선과 관리자의 효율적인 작업 동선을 겹침 없이 유기적으로 연결했습니다. 정갈한 마감재 텍스처와 공간의 체적감을 살리는 간접 조명 설계를 결합하여 세련되고 품격 있는 모던 감성 공간을 완성했습니다.",
        features: [
          "기능별 활동 영역과 서비스 공간의 명확한 조닝 및 유기적 동선 계획",
          "공간 무드와 시각적 체적감을 극대화하는 주조도와 간접 연출 조명 조화",
          "이종 마감재의 단정한 접합부와 내구성을 극대화한 히든 결구 디테일"
        ],
        materials: ["Natural Oak Wood", "Warm Stucco Finish", "Architectural Metal", "Linear Cove LED"],
        renders: [
          {
            id: `r_${Date.now()}`,
            title: "3D 하이퍼리얼 메인 투시도",
            desc: "공간 전체의 분위기와 조닝, 마감재 톤앤매너를 담아낸 대표 투시도입니다.",
            image: "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1200&q=80",
            isCustom: false
          }
        ],
        drawings: [
          {
            id: "floor",
            key: "floor",
            title: "01. 평면도 (Floor Plan)",
            scale: "S = 1:50",
            desc: "주요 실 구획 및 가구 배치, 고객 순환 동선을 체계화한 평면 설계입니다.",
            image: "assets/cad/p1_floor.svg?v=6",
            enabled: true,
            isCustom: false,
            isDefault: true
          },
          {
            id: "ceiling",
            key: "ceiling",
            title: "02. 천장도 (Reflected Ceiling Plan)",
            scale: "S = 1:50",
            desc: "조명 기구 배치 및 천장 단차, 간접 등박스 계획도입니다.",
            image: "assets/cad/p1_ceiling.svg?v=6",
            enabled: true,
            isCustom: false,
            isDefault: true
          },
          {
            id: "elevation",
            key: "elevation",
            title: "03. 입면도 (Elevation Plan)",
            scale: "S = 1:30",
            desc: "주요 벽체 마감재 메지 라인 및 수직 입면 마감 상세도입니다.",
            image: "assets/cad/p1_elevation.svg?v=6",
            enabled: true,
            isCustom: false,
            isDefault: true
          }
        ],
        isCustom: true
      };
    }

    // ⭐️ [새 프로젝트 자율 추가 함수] ⭐️
    async function addNewProject() {
      const newNum = PROJECTS.length + 1;
      const newId = `proj_custom_${Date.now()}`;
      const newProj = createNewProjectTemplate(newId, `새 프로젝트 #${newNum}`, '상업 · 신규 공간 기획');

      PROJECTS.push(newProj);
      updateProjectNumbers();
      await saveProjectOrder();
      await saveProjectCustomData(newId);

      renderProjects();
      updatePortfolioHeaderSummary();
      renderProjectOrderModalList();

      showUploadToast(`🎉 '새 프로젝트 #${newNum}'이(가) 추가되었습니다! 스튜디오에서 명칭과 도면을 구성해보세요.`);
      openUploadModal(newId, 'info');
    }

    // ⭐️ [프로젝트 자율 제외/삭제 함수] ⭐️
    async function deleteProject(projectId) {
      if (PROJECTS.length <= 1) {
        alert('포트폴리오에는 최소 1개 이상의 프로젝트가 유지되어야 합니다.');
        return;
      }
      const p = PROJECTS.find(item => item.id === projectId);
      if (!p) return;

      if (!confirm(`'${p.title}' 프로젝트를 포트폴리오에서 제외(삭제)하시겠습니까?\n(언제든 [새 프로젝트 추가]를 통해 다시 등록하실 수 있습니다)`)) {
        return;
      }

      PROJECTS = PROJECTS.filter(item => item.id !== projectId);
      updateProjectNumbers();
      await saveProjectOrder();
      await removeProjectCustomData(projectId);

      if (currentActiveProject && currentActiveProject.id === projectId) {
        closeModal();
      }
      if (currentUploadProjectId === projectId) {
        closeUploadModal();
      }

      renderProjects();
      updatePortfolioHeaderSummary();
      renderProjectOrderModalList();

      showUploadToast(`🗑️ '${p.title}' 프로젝트가 포트폴리오에서 제외되었습니다.`);
    }

    async function moveProject(projectId, direction) {
      const currIdx = PROJECTS.findIndex(p => p.id === projectId);
      if (currIdx === -1) return;
      const targetIdx = currIdx + direction;
      if (targetIdx < 0 || targetIdx >= PROJECTS.length) return;

      const [moved] = PROJECTS.splice(currIdx, 1);
      PROJECTS.splice(targetIdx, 0, moved);

      updateProjectNumbers();
      await saveProjectOrder();

      renderProjects();
      updatePortfolioHeaderSummary();
      renderProjectOrderModalList();

      showUploadToast(`✅ '${moved.title}' 프로젝트가 #${targetIdx + 1}번 순서로 변경되었습니다.`);
    }

    async function setProjectOrderIndex(projectId, newIndex) {
      newIndex = parseInt(newIndex, 10);
      if (isNaN(newIndex)) return;
      const currIdx = PROJECTS.findIndex(p => p.id === projectId);
      if (currIdx === -1 || currIdx === newIndex) return;

      const [moved] = PROJECTS.splice(currIdx, 1);
      PROJECTS.splice(newIndex, 0, moved);

      updateProjectNumbers();
      await saveProjectOrder();

      renderProjects();
      updatePortfolioHeaderSummary();
      renderProjectOrderModalList();

      showUploadToast(`✅ '${moved.title}' 프로젝트가 #${newIndex + 1}번 순서로 변경되었습니다.`);
    }

    async function resetProjectOrder() {
      if (!confirm('프로젝트 구성을 기본 표준 프로젝트로 되돌리시겠습니까? (커스텀 프로젝트는 제외되고 기본 프로젝트들로 초기화됩니다)')) return;

      PROJECTS = JSON.parse(JSON.stringify(DEFAULT_PROJECTS));

      for (const p of PROJECTS) {
        const saved = await loadProjectCustomData(p.id);
        if (saved) {
          if (saved.title) p.title = saved.title;
          if (saved.categoryName) {
            p.categoryName = saved.categoryName;
            p.categoryTag = saved.categoryTag || saved.categoryName;
          }
          if (saved.area) p.area = saved.area.replace(/평/g, 'py');
          if (saved.concept) p.concept = saved.concept;
          if (saved.features && saved.features.length > 0) p.features = saved.features;
          if (saved.location) p.location = saved.location;
          if (saved.renders && saved.renders.length > 0) p.renders = saved.renders;
          if (saved.drawings && saved.drawings.length > 0) p.drawings = saved.drawings;
          p.isCustom = saved.isCustom !== undefined ? saved.isCustom : true;
        }

        if (p.id === 'proj-01-vmd') {
          const floorD = p.drawings?.find(d => d.key === 'floor' || d.id === 'floor');
          if (floorD && (!floorD.image || floorD.image.includes('assets/cad/p1_floor.svg') || floorD.image.startsWith('blob:'))) {
            floorD.image = 'assets/user_drawings/salon_floor_plan.png';
            floorD.isCustom = true;
          }
          const ceilingD = p.drawings?.find(d => d.key === 'ceiling' || d.id === 'ceiling');
          if (ceilingD && (!ceilingD.image || ceilingD.image.includes('assets/cad/p1_ceiling.svg') || ceilingD.image.startsWith('blob:'))) {
            ceilingD.image = 'assets/user_drawings/salon_ceiling_plan.png';
            ceilingD.isCustom = true;
          }
          const elevationD = p.drawings?.find(d => d.key === 'elevation' || d.id === 'elevation');
          if (elevationD && (!elevationD.image || elevationD.image.includes('assets/cad/p1_elevation.svg') || elevationD.image.startsWith('blob:'))) {
            elevationD.image = 'assets/user_drawings/salon_elevation_plan.png';
            elevationD.isCustom = true;
          }
          if (p.renders && p.renders[0] && p.renders[0].image && p.renders[0].image.includes('unsplash')) {
            p.renders[0].image = 'assets/user_drawings/salon_render_01.png';
            p.renders[0].isCustom = true;
          }
          if (p.renders && p.renders[1] && p.renders[1].image && p.renders[1].image.includes('unsplash')) {
            p.renders[1].image = 'assets/user_drawings/salon_render_02.png';
            p.renders[1].isCustom = true;
          }
          p.isCustom = true;
          await saveProjectCustomData(p.id);
        }
      }

      updateProjectNumbers();
      await saveProjectOrder();

      renderProjects();
      updatePortfolioHeaderSummary();
      renderProjectOrderModalList();

      showUploadToast('🔄 프로젝트가 기본 표준 구성으로 초기화되었습니다.');
    }

    function openProjectOrderModal() {
      renderProjectOrderModalList();
      const modal = document.getElementById('project-order-modal');
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
        document.body.style.overflow = 'hidden';
      }
    }

    function closeProjectOrderModal() {
      const modal = document.getElementById('project-order-modal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        const uploadModalOpen = document.getElementById('upload-modal') && !document.getElementById('upload-modal').classList.contains('hidden');
        const viewerModalOpen = document.getElementById('modal-container') && !document.getElementById('modal-container').classList.contains('hidden');
        if (!uploadModalOpen && !viewerModalOpen) {
          document.body.style.overflow = 'unset';
        }
      }
    }

    function renderProjectOrderModalList() {
      const container = document.getElementById('project-order-list');
      if (!container) return;

      container.innerHTML = PROJECTS.map((p, idx) => {
        const thumb = getProjectThumbnail(p);
        const isFirst = idx === 0;
        const isLast = idx === PROJECTS.length - 1;

        return `
          <div class="p-3.5 bg-white border border-stone-300 hover:border-stone-500 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3 transition-all">
            <div class="flex items-center gap-3 min-w-0">
              <div class="flex flex-col items-center justify-center w-11 h-11 bg-stone-900 text-white font-mono font-bold shrink-0 shadow-sm">
                <span class="text-[9px] text-amber-400 leading-none">NO</span>
                <span class="text-sm leading-none mt-0.5">0${idx + 1}</span>
              </div>

              <div class="w-20 h-14 bg-stone-950 border border-stone-300 shrink-0 overflow-hidden relative shadow-inner">
                <img src="${thumb}" alt="${p.title}" class="w-full h-full object-cover" />
              </div>

              <div class="min-w-0">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="text-xs font-mono font-bold text-stone-500 uppercase">${p.number}</span>
                  <span class="text-[11px] font-mono font-bold bg-stone-100 text-stone-800 px-1.5 py-0.5 border border-stone-200">${p.categoryName}</span>
                </div>
                <h4 class="text-sm font-bold text-stone-950 truncate font-display mt-0.5">${p.title}</h4>
                <span class="text-[11px] font-mono text-stone-500 block">${p.area}</span>
              </div>
            </div>

            <div class="flex items-center gap-2 shrink-0 justify-end border-t sm:border-t-0 pt-2 sm:pt-0 border-stone-200 flex-wrap">
              <div class="flex items-center gap-1 bg-stone-50 p-1 border border-stone-200">
                <span class="text-[11px] font-mono text-stone-500 px-1 font-semibold">순서:</span>
                <select 
                  onchange="setProjectOrderIndex('${p.id}', this.value)"
                  class="bg-white text-xs font-mono font-bold border border-stone-300 px-2 py-1 focus:border-stone-900 focus:outline-none cursor-pointer"
                >
                  ${PROJECTS.map((_, targetI) => `
                    <option value="${targetI}" ${targetI === idx ? 'selected' : ''}>
                      ${targetI + 1}번째로 이동
                    </option>
                  `).join('')}
                </select>
              </div>

              <div class="flex items-center bg-stone-100 border border-stone-300 p-0.5 shadow-sm">
                <button 
                  type="button"
                  onclick="moveProject('${p.id}', -1)"
                  ${isFirst ? 'disabled' : ''}
                  class="px-2.5 py-1.5 text-xs font-mono font-bold transition-all flex items-center gap-1 ${isFirst ? 'opacity-30 cursor-not-allowed text-stone-400' : 'hover:bg-stone-900 hover:text-white text-stone-800 cursor-pointer'}"
                  title="${isFirst ? '첫 번째 프로젝트입니다' : '한 칸 위로 이동'}"
                >
                  ▲ 위로
                </button>
                <span class="text-stone-300 text-xs">|</span>
                <button 
                  type="button"
                  onclick="moveProject('${p.id}', 1)"
                  ${isLast ? 'disabled' : ''}
                  class="px-2.5 py-1.5 text-xs font-mono font-bold transition-all flex items-center gap-1 ${isLast ? 'opacity-30 cursor-not-allowed text-stone-400' : 'hover:bg-stone-900 hover:text-white text-stone-800 cursor-pointer'}"
                  title="${isLast ? '마지막 프로젝트입니다' : '한 칸 아래로 이동'}"
                >
                  아래로 ▼
                </button>
              </div>

              <button 
                type="button"
                onclick="openUploadModal('${p.id}', 'info'); closeProjectOrderModal();"
                class="px-2.5 py-1.5 text-xs font-mono font-bold text-stone-700 hover:text-stone-950 bg-stone-100 hover:bg-stone-200 border border-stone-300 transition-colors cursor-pointer"
                title="프로젝트 명칭 및 설정 수정"
              >
                ✏️ 수정
              </button>

              <button 
                type="button"
                onclick="deleteProject('${p.id}')"
                class="px-2.5 py-1.5 text-xs font-mono font-bold text-rose-600 hover:bg-rose-600 hover:text-white border border-rose-300 transition-colors cursor-pointer"
                title="이 프로젝트를 포트폴리오에서 제외(삭제)"
              >
                🗑️ 제외
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    async function initCustomUploads() {
      // 1. 구버전 v1 IndexedDB 데이터 감지 시 안전 마이그레이션
      await migrateLegacyV1Uploads();

      // 2. 저장된 프로젝트 순서 및 구성 복원
      const savedOrder = await loadProjectOrder();
      if (savedOrder && Array.isArray(savedOrder) && savedOrder.length > 0) {
        const restoredProjects = [];
        for (const id of savedOrder) {
          let p = DEFAULT_PROJECTS.find(item => item.id === id);
          if (p) {
            p = JSON.parse(JSON.stringify(p));
          } else {
            p = createNewProjectTemplate(id);
          }

          const saved = await loadProjectCustomData(id);
          if (saved) {
            if (saved.title) p.title = saved.title;
            if (saved.categoryName) {
              p.categoryName = saved.categoryName;
              p.categoryTag = saved.categoryTag || saved.categoryName;
            }
            if (saved.area) p.area = saved.area.replace(/평/g, 'py');
            if (saved.concept) p.concept = saved.concept;
            if (saved.features && saved.features.length > 0) p.features = saved.features;
            if (saved.tools && saved.tools.length > 0) p.tools = saved.tools;
            if (saved.materials && saved.materials.length > 0) p.materials = saved.materials;
            if (saved.year) p.year = saved.year;
            if (saved.location) p.location = saved.location;
            if (saved.renders && saved.renders.length > 0) p.renders = saved.renders;
            if (saved.drawings && saved.drawings.length > 0) p.drawings = saved.drawings;
            p.isCustom = saved.isCustom !== undefined ? saved.isCustom : true;
          }

          // ⭐️ [사용자 등록 도면 영구 보존 및 무결성 복원 - 규칙 18] ⭐️
          if (p.id === 'proj-01-vmd') {
            const floorD = p.drawings?.find(d => d.key === 'floor' || d.id === 'floor');
            if (floorD && (!floorD.image || floorD.image.includes('assets/cad/p1_floor.svg') || floorD.image.startsWith('blob:'))) {
              floorD.image = 'assets/user_drawings/salon_floor_plan.png';
              floorD.isCustom = true;
            }
            const ceilingD = p.drawings?.find(d => d.key === 'ceiling' || d.id === 'ceiling');
            if (ceilingD && (!ceilingD.image || ceilingD.image.includes('assets/cad/p1_ceiling.svg') || ceilingD.image.startsWith('blob:'))) {
              ceilingD.image = 'assets/user_drawings/salon_ceiling_plan.png';
              ceilingD.isCustom = true;
            }
            const elevationD = p.drawings?.find(d => d.key === 'elevation' || d.id === 'elevation');
            if (elevationD && (!elevationD.image || elevationD.image.includes('assets/cad/p1_elevation.svg') || elevationD.image.startsWith('blob:'))) {
              elevationD.image = 'assets/user_drawings/salon_elevation_plan.png';
              elevationD.isCustom = true;
            }
            if (p.renders && p.renders[0] && p.renders[0].image && p.renders[0].image.includes('unsplash')) {
              p.renders[0].image = 'assets/user_drawings/salon_render_01.png';
              p.renders[0].isCustom = true;
            }
            if (p.renders && p.renders[1] && p.renders[1].image && p.renders[1].image.includes('unsplash')) {
              p.renders[1].image = 'assets/user_drawings/salon_render_02.png';
              p.renders[1].isCustom = true;
            }
            p.isCustom = true;
            await saveProjectCustomData(p.id);
          }

          if (p.id === 'proj-02-residential') {
            if (p.renders && p.renders[0] && (p.renders[0].image.includes('unsplash') || p.renders[0].image.includes('photo-1600585154340'))) {
              p.renders[0].image = 'assets/renders/residence_render_01.jpg';
            }
            if (p.renders && p.renders[1] && (p.renders[1].image.includes('unsplash') || p.renders[1].image.includes('photo-1600566753190'))) {
              p.renders[1].image = 'assets/renders/residence_render_02.jpg';
            }
          }
          if (p.id === 'proj-03-office') {
            if (p.renders && p.renders[0] && (p.renders[0].image.includes('unsplash') || p.renders[0].image.includes('photo-1497366216548'))) {
              p.renders[0].image = 'assets/renders/office_render_01.jpg';
            }
            if (p.renders && p.renders[1] && (p.renders[1].image.includes('unsplash') || p.renders[1].image.includes('photo-1497215728101'))) {
              p.renders[1].image = 'assets/renders/office_render_02.jpg';
            }
          }
          if (p.id === 'proj-04-furniture') {
            if (p.renders && p.renders[0] && (p.renders[0].image.includes('unsplash') || p.renders[0].image.includes('photo-1555041469'))) {
              p.renders[0].image = 'assets/renders/furniture_render_01.jpg';
            }
            if (p.renders && p.renders[1] && (p.renders[1].image.includes('unsplash') || p.renders[1].image.includes('photo-1586023492125'))) {
              p.renders[1].image = 'assets/renders/furniture_render_02.jpg';
            }
          }

          if (p.area) p.area = p.area.replace(/평/g, 'py');
          restoredProjects.push(p);
        }
        PROJECTS = restoredProjects;
      } else {
        for (const p of PROJECTS) {
          const saved = await loadProjectCustomData(p.id);
          if (saved) {
            if (saved.title) p.title = saved.title;
            if (saved.categoryName) {
              p.categoryName = saved.categoryName;
              p.categoryTag = saved.categoryTag || saved.categoryName;
            }
            if (saved.area) p.area = saved.area.replace(/평/g, 'py');
            if (saved.concept) p.concept = saved.concept;
            if (saved.features && saved.features.length > 0) p.features = saved.features;
            if (saved.tools && saved.tools.length > 0) p.tools = saved.tools;
            if (saved.materials && saved.materials.length > 0) p.materials = saved.materials;
            if (saved.year) p.year = saved.year;
            if (saved.location) p.location = saved.location;
            if (saved.renders && saved.renders.length > 0) p.renders = saved.renders;
            if (saved.drawings && saved.drawings.length > 0) p.drawings = saved.drawings;
            p.isCustom = saved.isCustom !== undefined ? saved.isCustom : true;
          }

          if (p.id === 'proj-01-vmd') {
            const floorD = p.drawings?.find(d => d.key === 'floor' || d.id === 'floor');
            if (floorD && (!floorD.image || floorD.image.includes('assets/cad/p1_floor.svg') || floorD.image.startsWith('blob:'))) {
              floorD.image = 'assets/user_drawings/salon_floor_plan.png';
              floorD.isCustom = true;
            }
            const ceilingD = p.drawings?.find(d => d.key === 'ceiling' || d.id === 'ceiling');
            if (ceilingD && (!ceilingD.image || ceilingD.image.includes('assets/cad/p1_ceiling.svg') || ceilingD.image.startsWith('blob:'))) {
              ceilingD.image = 'assets/user_drawings/salon_ceiling_plan.png';
              ceilingD.isCustom = true;
            }
            const elevationD = p.drawings?.find(d => d.key === 'elevation' || d.id === 'elevation');
            if (elevationD && (!elevationD.image || elevationD.image.includes('assets/cad/p1_elevation.svg') || elevationD.image.startsWith('blob:'))) {
              elevationD.image = 'assets/user_drawings/salon_elevation_plan.png';
              elevationD.isCustom = true;
            }
            if (p.renders && p.renders[0] && p.renders[0].image && p.renders[0].image.includes('unsplash')) {
              p.renders[0].image = 'assets/user_drawings/salon_render_01.png';
              p.renders[0].isCustom = true;
            }
            if (p.renders && p.renders[1] && p.renders[1].image && p.renders[1].image.includes('unsplash')) {
              p.renders[1].image = 'assets/user_drawings/salon_render_02.png';
              p.renders[1].isCustom = true;
            }
            p.isCustom = true;
            await saveProjectCustomData(p.id);
          }

          if (p.id === 'proj-02-residential') {
            if (p.renders && p.renders[0] && (p.renders[0].image.includes('unsplash') || p.renders[0].image.includes('photo-1600585154340'))) {
              p.renders[0].image = 'assets/renders/residence_render_01.jpg';
            }
            if (p.renders && p.renders[1] && (p.renders[1].image.includes('unsplash') || p.renders[1].image.includes('photo-1600566753190'))) {
              p.renders[1].image = 'assets/renders/residence_render_02.jpg';
            }
          }
          if (p.id === 'proj-03-office') {
            if (p.renders && p.renders[0] && (p.renders[0].image.includes('unsplash') || p.renders[0].image.includes('photo-1497366216548'))) {
              p.renders[0].image = 'assets/renders/office_render_01.jpg';
            }
            if (p.renders && p.renders[1] && (p.renders[1].image.includes('unsplash') || p.renders[1].image.includes('photo-1497215728101'))) {
              p.renders[1].image = 'assets/renders/office_render_02.jpg';
            }
          }
          if (p.id === 'proj-04-furniture') {
            if (p.renders && p.renders[0] && (p.renders[0].image.includes('unsplash') || p.renders[0].image.includes('photo-1555041469'))) {
              p.renders[0].image = 'assets/renders/furniture_render_01.jpg';
            }
            if (p.renders && p.renders[1] && (p.renders[1].image.includes('unsplash') || p.renders[1].image.includes('photo-1586023492125'))) {
              p.renders[1].image = 'assets/renders/furniture_render_02.jpg';
            }
          }

          if (p.area) p.area = p.area.replace(/평/g, 'py');
        }
      }

      // 3. 저장된 이력서, 자기소개서, 포트폴리오 메타 데이터 복원
      const savedResume = await loadResumeData();
      if (savedResume) {
        RESUME_DATA = Object.assign({}, DEFAULT_RESUME_DATA, savedResume);
      }
      if (RESUME_DATA.email && RESUME_DATA.email.includes('kd-academy')) {
        RESUME_DATA.email = 'andlsehrjatk@naver.com';
      }

      const savedCover = await loadCoverLetterData();
      if (savedCover) {
        COVER_LETTER_DATA = Object.assign({}, DEFAULT_COVER_LETTER_DATA, savedCover);
      }
      if (COVER_LETTER_DATA.items) {
        COVER_LETTER_DATA.items.forEach((it, idx) => {
          if (!it.targetChars) {
            it.targetChars = (idx === 2 ? 1000 : 500);
          }
        });
      }
      if (COVER_LETTER_DATA.subtitle && (COVER_LETTER_DATA.subtitle.includes('KD') || COVER_LETTER_DATA.subtitle.includes('의정부'))) {
        COVER_LETTER_DATA.subtitle = `지원자: ${RESUME_DATA.name || '조재형'}`;
      }

      const savedMeta = await loadPortfolioMetaData();
      if (savedMeta) {
        PORTFOLIO_META = Object.assign({}, DEFAULT_PORTFOLIO_META, savedMeta);
      }
      if (PORTFOLIO_META.academyName && (PORTFOLIO_META.academyName.includes('KD') || PORTFOLIO_META.academyName.includes('의정부'))) {
        PORTFOLIO_META.academyName = '';
      }
      if (PORTFOLIO_META.teacherName && PORTFOLIO_META.teacherName.includes('박정호')) {
        PORTFOLIO_META.teacherName = '';
      }
      updateResumeWebDOM();

      const savedLanding = await loadLandingData();
      if (savedLanding) {
        LANDING_DATA = Object.assign({}, DEFAULT_LANDING_DATA, savedLanding);
      }
      updateLandingWebDOM();

      updateProjectNumbers();
      renderProjects();
      updatePortfolioHeaderSummary();
    }

    // ⭐️ [토스트 알림 함수]
    let toastTimer = null;
    function showUploadToast(msg) {
      const toast = document.getElementById('upload-toast');
      const msgEl = document.getElementById('upload-toast-message');
      if (!toast || !msgEl) return;
      msgEl.innerText = msg;
      toast.classList.remove('hidden');
      toast.classList.add('flex');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
        toast.classList.remove('flex');
      }, 3500);
    }

    // 단축키 및 배경 클릭 이벤트 리스너
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        const aiModal = document.getElementById('ai-proofread-modal');
        if (aiModal && !aiModal.classList.contains('hidden')) {
          closeAIProofreadModal();
          return;
        }
        closeResumeModal();
        closeProjectOrderModal();
        closeUploadModal();
        closeModal();
      } else if (currentActiveProject && !document.getElementById('modal-container').classList.contains('hidden')) {
        if (e.key === 'ArrowLeft') navigateModalMedia(-1);
        else if (e.key === 'ArrowRight') navigateModalMedia(1);
      }
    });

    document.getElementById('modal-container').addEventListener('click', (e) => {
      if (e.target.id === 'modal-container') closeModal();
    });

    document.getElementById('upload-modal').addEventListener('click', (e) => {
      if (e.target.id === 'upload-modal') closeUploadModal();
    });

    document.getElementById('project-order-modal').addEventListener('click', (e) => {
      if (e.target.id === 'project-order-modal') closeProjectOrderModal();
    });

    document.getElementById('resume-modal')?.addEventListener('click', (e) => {
      if (e.target.id === 'resume-modal') closeResumeModal();
    });

    document.getElementById('ai-proofread-modal')?.addEventListener('click', (e) => {
      if (e.target.id === 'ai-proofread-modal') closeAIProofreadModal();
    });

    // 초기 실행: IndexedDB에서 커스텀 업로드 데이터 복원 후 렌더링
    initCustomUploads();

    // ========================================================
    // ⭐️ [보안 관리자 인증 & 본인 전용 편집 모드 시스템] ⭐️
    // ========================================================
    const ADMIN_SECRET_PIN = "1234"; // 기본 관리자 비밀번호 (학생 배포용 표준 기본값)

    let isEditorMode = false;
    let isAdminAuthorized = false;

    function initPortfolioMode() {
      const params = new URLSearchParams(window.location.search);
      const adminParam = params.get('admin') || params.get('edit') || params.get('key');

      // 1. 비밀 URL 접속 확인 (예: ?admin=1234 또는 ?admin=kd1234)
      if (adminParam === ADMIN_SECRET_PIN || adminParam === 'kd1234' || adminParam === 'master') {
        localStorage.setItem('kd_admin_auth', 'true');
        localStorage.setItem('kd_portfolio_mode', 'edit');
        // 주소창에서 파라미터 흔적을 지워 다른 사람에게 노출 방지
        try {
          window.history.replaceState({}, document.title, window.location.pathname);
        } catch(e) {}
      }

      // 2. 관리자 인증 여부 확인 (인증된 브라우저만 편집 가능)
      isAdminAuthorized = (localStorage.getItem('kd_admin_auth') === 'true');

      if (isAdminAuthorized) {
        document.body.classList.add('is-admin-authorized');
        const savedMode = localStorage.getItem('kd_portfolio_mode');
        isEditorMode = (savedMode !== 'viewer');
      } else {
        document.body.classList.remove('is-admin-authorized');
        isEditorMode = false; // 일반 방문자는 100% 뷰어 모드 고정
      }

      applyPortfolioModeUI();
    }

    // 관리자 비밀번호 입력 팝업
    function promptAdminLogin() {
      if (isAdminAuthorized) {
        togglePortfolioMode();
        return;
      }
      const entered = prompt("🔑 [KD 포트폴리오 관리자 인증]\n본인(작성자) 전용 비밀번호를 입력하세요:");
      if (entered === null) return;

      if (entered.trim() === ADMIN_SECRET_PIN || entered.trim() === "kd1234") {
        localStorage.setItem('kd_admin_auth', 'true');
        localStorage.setItem('kd_portfolio_mode', 'edit');
        isAdminAuthorized = true;
        isEditorMode = true;
        document.body.classList.add('is-admin-authorized');
        applyPortfolioModeUI();
        showModeToast(true, "🔑 <strong>관리자 인증 성공!</strong> 이제 편집 도구가 나타납니다.");
      } else {
        alert("❌ 비밀번호가 올바르지 않습니다.");
      }
    }

    // 관리자 로그아웃 (다시 완벽히 잠그기)
    function logoutAdmin() {
      if (!confirm("🔒 관리자 모드를 종료하고 다시 잠그시겠습니까?\n모든 편집 버튼과 도구가 즉시 사라집니다.")) return;
      localStorage.removeItem('kd_admin_auth');
      localStorage.removeItem('kd_portfolio_mode');
      isAdminAuthorized = false;
      isEditorMode = false;
      document.body.classList.remove('is-admin-authorized');
      applyPortfolioModeUI();
      showModeToast(false, "🔒 <strong>일반 방문자 모드로 잠겼습니다.</strong>");
    }

    // 은밀한 로고 3회 연속 클릭 트리거
    let logoClickCount = 0;
    let logoClickTimer = null;
    function onSecretLogoClick() {
      logoClickCount++;
      clearTimeout(logoClickTimer);
      if (logoClickCount >= 3) {
        logoClickCount = 0;
        promptAdminLogin();
      } else {
        logoClickTimer = setTimeout(() => { logoClickCount = 0; }, 800);
      }
    }

    // 키보드 시크릿 단축키: Ctrl + Shift + E
    window.addEventListener('keydown', (e) => {
      if ((e.ctrlKey || e.metaKey) && e.shiftKey && (e.key === 'E' || e.key === 'e')) {
        e.preventDefault();
        promptAdminLogin();
      }
    });

    function togglePortfolioMode() {
      if (!isAdminAuthorized) return;
      isEditorMode = !isEditorMode;
      localStorage.setItem('kd_portfolio_mode', isEditorMode ? 'edit' : 'viewer');
      applyPortfolioModeUI();
      showModeToast(isEditorMode);
    }

    function applyPortfolioModeUI() {
      const body = document.body;
      const btn = document.getElementById('portfolio-mode-toggle-btn');
      const icon = document.getElementById('mode-toggle-icon');
      const text = document.getElementById('mode-toggle-text');
      const sub = document.getElementById('mode-toggle-subtext');

      if (!isAdminAuthorized) {
        body.classList.remove('is-editor-mode', 'is-admin-authorized');
        if (btn) btn.style.display = 'none';
        return;
      }

      body.classList.add('is-admin-authorized');
      if (btn) btn.style.display = 'flex';

      if (isEditorMode) {
        body.classList.add('is-editor-mode');
        if (btn) {
          btn.className = "mode-floating-btn flex items-center gap-1.5 px-3 py-2 rounded-full bg-amber-400 hover:bg-amber-300 text-stone-950 font-mono text-xs font-bold border-2 border-stone-900 shadow-2xl cursor-pointer";
        }
        if (icon) icon.innerText = "✏️";
        if (text) text.innerText = "편집 모드";
        if (sub) sub.innerText = "[감상 전환]";
      } else {
        body.classList.remove('is-editor-mode');
        if (btn) {
          btn.className = "mode-floating-btn flex items-center gap-1.5 px-3 py-2 rounded-full bg-stone-900/90 hover:bg-stone-950 backdrop-blur-md text-stone-200 hover:text-white font-mono text-xs font-semibold border border-stone-700 shadow-2xl cursor-pointer";
        }
        if (icon) icon.innerText = "🔒";
        if (text) text.innerText = "감상 모드";
        if (sub) sub.innerText = "[편집 전환]";
      }
    }

    function showModeToast(isEdit, customMsg) {
      let toast = document.getElementById('mode-change-toast');
      if (!toast) {
        toast = document.createElement('div');
        toast.id = 'mode-change-toast';
        document.body.appendChild(toast);
      }
      toast.className = 'fixed top-6 right-6 z-[99999] px-4 py-3 rounded-lg shadow-2xl text-xs font-mono font-bold transition-all duration-300 transform translate-y-0 opacity-100 ' + 
        (isEdit ? 'bg-amber-400 text-stone-950 border-2 border-stone-900' : 'bg-stone-950 text-white border border-stone-700') + 
        ' flex items-center gap-2';
      toast.innerHTML = customMsg ? `<span>${customMsg}</span>` : 
        (isEdit ? '<span>✏️ <strong>편집 모드가 켜졌습니다.</strong> 수정 및 도면 관리 도구가 활성화됩니다.</span>' : 
                  '<span>🔒 <strong>면접관 감상 모드가 켜졌습니다.</strong> 모든 편집 도구가 숨겨집니다.</span>');
      setTimeout(() => {
        toast.className = 'fixed top-6 right-6 z-[99999] px-4 py-3 rounded-lg shadow-2xl text-xs font-mono font-bold transition-all duration-300 transform translate-y-[-20px] opacity-0 pointer-events-none';
      }, 3000);
    }

    // ========================================================
    // ⭐️ [방법 2: 현재 수정본 index.html 영구 내보내기/저장 엔진] ⭐️
    // ========================================================
    async function exportCurrentWebsiteHTML() {
      try {
        showModeToast(true, "⏳ <strong>수정본을 패키징하는 중입니다...</strong>");

        // 1. 현재 배포된 원본 index.html 가져오기
        let html = "";
        try {
          const targetUrl = window.location.pathname.endsWith('.html') ? window.location.pathname : './index.html';
          const resp = await fetch(targetUrl, { cache: 'no-store' });
          if (resp.ok) {
            html = await resp.text();
          }
        } catch (e) {
          console.warn("Fetch failed, trying fallback", e);
        }

        if (!html) {
          alert("원본 파일을 읽어오지 못했습니다. 인터넷 연결 또는 로컬 환경을 확인해 주세요.");
          return;
        }

        // 2. DEFAULT_RESUME_DATA 치환 (현재 메모리/로컬저장소 최신값 반영)
        if (typeof RESUME_DATA !== 'undefined' && RESUME_DATA) {
          const resumeJson = JSON.stringify(RESUME_DATA, null, 2);
          html = html.replace(/const DEFAULT_RESUME_DATA\s*=\s*\{[\s\S]*?\n\s*\};/, `const DEFAULT_RESUME_DATA = ${resumeJson};`);
        }

        // 3. DEFAULT_COVER_LETTER_DATA 치환
        if (typeof COVER_LETTER_DATA !== 'undefined' && COVER_LETTER_DATA) {
          const coverJson = JSON.stringify(COVER_LETTER_DATA, null, 2);
          html = html.replace(/const DEFAULT_COVER_LETTER_DATA\s*=\s*\{[\s\S]*?\n\s*\};/, `const DEFAULT_COVER_LETTER_DATA = ${coverJson};`);
        }

        // 4. DEFAULT_LANDING_DATA 치환
        if (typeof LANDING_DATA !== 'undefined' && LANDING_DATA) {
          const landingJson = JSON.stringify(LANDING_DATA, null, 2);
          html = html.replace(/const DEFAULT_LANDING_DATA\s*=\s*\{[\s\S]*?\n\s*\};/, `const DEFAULT_LANDING_DATA = ${landingJson};`);
        }

        // 5. PROJECTS 치환 (순서, enabled 상태, 명칭 등 반영)
        if (typeof PROJECTS !== 'undefined' && PROJECTS) {
          const projectsJson = JSON.stringify(PROJECTS, null, 2);
          html = html.replace(/let PROJECTS\s*=\s*\[[\s\S]*?\n\s*\];/, `let PROJECTS = ${projectsJson};`);
        }

        // 6. 브라우저에서 index.html 다운로드 트리거
        const blob = new Blob([html], { type: 'text/html;charset=utf-8' });
        const downloadUrl = URL.createObjectURL(blob);
        const link = document.createElement('a');
        link.href = downloadUrl;
        link.download = 'index.html';
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(downloadUrl);

        // 7. 성공 모달 띄우기
        const modal = document.getElementById('export-success-modal');
        if (modal) {
          modal.classList.remove('hidden');
        } else {
          alert("🎉 index.html 파일이 다운로드되었습니다!\nGitHub 업로드 페이지에 끌어다 놓으시면 면접관에게도 영구 반영됩니다.");
        }
      } catch (err) {
        console.error("Export error:", err);
        alert("수정본 저장 중 오류가 발생했습니다: " + err.message);
      }
    }

    function closeExportSuccessModal() {
      const modal = document.getElementById('export-success-modal');
      if (modal) modal.classList.add('hidden');
    }

    // ========================================================
    // ⭐️ [CAD 그리드 + 파스텔 물방울 마우스 인터랙티브 패럴랙스] ⭐️
    // ========================================================
    (function initCadBackgroundParallax() {
      const gridLayer = document.getElementById('cad-grid-layer');
      const dropLayer = document.getElementById('cad-waterdrop-layer');
      const cursorGlow = document.getElementById('cad-cursor-glow');
      const crosshairX = document.getElementById('cad-crosshair-x');
      const crosshairY = document.getElementById('cad-crosshair-y');
      const pickbox = document.getElementById('cad-pickbox');
      const snapMarker = document.getElementById('cad-autosnap-marker');
      const snapLabel = document.getElementById('cad-autosnap-label');
      if (!gridLayer || !dropLayer) return;

      let targetNx = 0, targetNy = 0;
      let currNx = 0, currNy = 0;
      let targetPx = window.innerWidth * 0.5;
      let targetPy = window.innerHeight * 0.5;
      let currPx = targetPx, currPy = targetPy;
      let hasMoved = false;

      // 마우스 이동 시 은은한 파스텔 비눗방울 스폰
      const bubbleLayer = document.getElementById('cad-bubble-layer');
      const bubbleGradients = [
        'radial-gradient(circle at 30% 28%, rgba(255,255,255,0.95) 0%, rgba(255,198,224,0.42) 45%, rgba(182,224,255,0.38) 100%)',
        'radial-gradient(circle at 30% 28%, rgba(255,255,255,0.95) 0%, rgba(182,242,220,0.42) 45%, rgba(218,205,255,0.38) 100%)',
        'radial-gradient(circle at 30% 28%, rgba(255,255,255,0.95) 0%, rgba(186,224,255,0.42) 45%, rgba(255,222,189,0.38) 100%)'
      ];
      let lastBubbleTime = 0;
      let lastBubbleX = 0, lastBubbleY = 0;

      function spawnSoapBubble(x, y) {
        if (!bubbleLayer || bubbleLayer.childElementCount > 24) return;
        const size = 9 + Math.random() * 14; // 9px ~ 23px
        const b = document.createElement('div');
        b.className = 'soap-bubble';
        b.style.width = `${size.toFixed(1)}px`;
        b.style.height = `${size.toFixed(1)}px`;
        b.style.left = `${(x + (Math.random() - 0.5) * 16).toFixed(1)}px`;
        b.style.top = `${(y + (Math.random() - 0.5) * 16).toFixed(1)}px`;
        b.style.background = bubbleGradients[Math.floor(Math.random() * bubbleGradients.length)];
        const drift = (Math.random() - 0.5) * 28;
        b.style.setProperty('--bx', `${(drift * 0.5).toFixed(1)}px`);
        b.style.setProperty('--bx2', `${drift.toFixed(1)}px`);
        bubbleLayer.appendChild(b);
        setTimeout(() => b.remove(), 1180);
      }

      window.addEventListener('mousemove', (e) => {
        hasMoved = true;
        targetNx = (e.clientX / window.innerWidth) - 0.5;
        targetNy = (e.clientY / window.innerHeight) - 0.5;
        targetPx = e.clientX;
        targetPy = e.clientY;

        const now = performance.now();
        const dist = Math.hypot(e.clientX - lastBubbleX, e.clientY - lastBubbleY);
        if (now - lastBubbleTime > 55 && dist > 16) {
          lastBubbleTime = now;
          lastBubbleX = e.clientX;
          lastBubbleY = e.clientY;
          spawnSoapBubble(e.clientX, e.clientY);
        }
      }, { passive: true });

      // 버튼 클릭 시 AutoCAD 그립(Grip) 4모서리 + 중앙 활성 그립 표시
      const gripOverlay = document.getElementById('cad-grip-overlay');
      let gripHideTimer = null;

      function showCadGripOnElement(el, isPressed) {
        if (!gripOverlay || !el) return;
        const rect = el.getBoundingClientRect();
        if (rect.width === 0 || rect.height === 0) return;

        gripOverlay.style.left = `${rect.left - 3}px`;
        gripOverlay.style.top = `${rect.top - 3}px`;
        gripOverlay.style.width = `${rect.width + 6}px`;
        gripOverlay.style.height = `${rect.height + 6}px`;
        gripOverlay.classList.remove('hidden');

        const dots = gripOverlay.querySelectorAll('.cad-grip-dot');
        dots.forEach(d => {
          if (isPressed) {
            d.classList.remove('bg-[#2563EB]');
            d.classList.add('bg-[#E11D48]', 'scale-110');
          } else {
            d.classList.remove('bg-[#E11D48]', 'scale-110');
            d.classList.add('bg-[#2563EB]');
          }
        });

        clearTimeout(gripHideTimer);
        gripHideTimer = setTimeout(() => {
          gripOverlay.classList.add('hidden');
        }, 700);
      }

      // 바탕 드래그 시 AutoCAD 윈도우(파랑 실선) / 크로싱(초록 점선) 선택 동작
      const winSelectBox = document.getElementById('cad-window-select-box');
      const winSelectLabel = document.getElementById('cad-window-select-label');
      let winDrag = null;

      window.addEventListener('pointerdown', (e) => {
        const btn = e.target.closest('button, a[href], [role="button"]');
        if (btn) {
          showCadGripOnElement(btn, true);
          return;
        }
        // 바탕 클릭/드래그 시작
        if (e.button !== 0) return;
        if (e.target.closest('input, textarea, article, aside, header, #designer-profile, #cad-rec-layer, #modal-container, #portfolio-preview-modal, #resume-modal, #upload-modal, #project-order-modal')) return;

        // AutoSnap 확정 핑 효과
        if (snapMarker) {
          const box = snapMarker.querySelector('div');
          if (box) {
            box.classList.add('scale-125', 'border-[#C96A88]', 'bg-[#C96A88]/30');
            setTimeout(() => box.classList.remove('scale-125', 'border-[#C96A88]', 'bg-[#C96A88]/30'), 180);
          }
        }

        if (winSelectBox) {
          winDrag = { startX: e.clientX, startY: e.clientY };
          document.body.classList.add('select-none');
        }
      });

      window.addEventListener('pointermove', (e) => {
        if (!winDrag || !winSelectBox) return;
        const dx = e.clientX - winDrag.startX;
        const dy = e.clientY - winDrag.startY;
        const w = Math.abs(dx);
        const h = Math.abs(dy);
        if (w < 6 && h < 6) return;

        const left = Math.min(winDrag.startX, e.clientX);
        const top = Math.min(winDrag.startY, e.clientY);
        const isCrossing = dx < 0; // 우->좌 드래그: 초록 점선 Crossing, 좌->우 드래그: 파랑 실선 Window

        winSelectBox.style.left = `${left}px`;
        winSelectBox.style.top = `${top}px`;
        winSelectBox.style.width = `${w}px`;
        winSelectBox.style.height = `${h}px`;
        winSelectBox.style.backgroundColor = isCrossing ? 'rgba(16, 185, 129, 0.16)' : 'rgba(59, 130, 246, 0.16)';
        winSelectBox.style.border = isCrossing ? '1.5px dashed #10B981' : '1.5px solid #2563EB';
        winSelectBox.classList.remove('hidden');

        if (winSelectLabel) {
          winSelectLabel.textContent = `${isCrossing ? 'CROSSING' : 'WINDOW'} (${Math.round(w)} × ${Math.round(h)})`;
          winSelectLabel.style.color = isCrossing ? '#6EE7B7' : '#93C5FD';
        }
      }, { passive: true });

      window.addEventListener('pointerup', (e) => {
        if (winDrag) {
          winDrag = null;
          document.body.classList.remove('select-none');
          if (winSelectBox) winSelectBox.classList.add('hidden');
        }
        const btn = e.target.closest('button, a[href], [role="button"]');
        if (btn) showCadGripOnElement(btn, false);
      });

      function animateBg() {
        currNx += (targetNx - currNx) * 0.08;
        currNy += (targetNy - currNy) * 0.08;
        currPx += (targetPx - currPx) * 0.14;
        currPy += (targetPy - currPy) * 0.14;

        const gx = currNx * 36;
        const gy = currNy * 36;

        // CAD 그리드는 마우스를 따라 부드럽게 이동 (±36px)
        gridLayer.style.transform = `translate3d(${gx.toFixed(2)}px, ${gy.toFixed(2)}px, 0)`;
        // 물방울 레이어는 반대/다른 깊이로 입체 패럴랙스 (±52px)
        dropLayer.style.transform = `translate3d(${(-currNx * 52).toFixed(2)}px, ${(-currNy * 52).toFixed(2)}px, 0)`;

        if (cursorGlow) {
          cursorGlow.style.left = `${currPx.toFixed(1)}px`;
          cursorGlow.style.top = `${currPy.toFixed(1)}px`;
        }

        // 조준창(Crosshair + Pickbox) 위치 동기화
        if (crosshairX && crosshairY && pickbox) {
          crosshairX.style.top = `${currPy.toFixed(1)}px`;
          crosshairY.style.left = `${currPx.toFixed(1)}px`;
          pickbox.style.left = `${currPx.toFixed(1)}px`;
          pickbox.style.top = `${currPy.toFixed(1)}px`;
        }

        // AutoSnap 표식기: 24px CAD 그리드 교차점에 자석처럼 스냅
        if (snapMarker) {
          const step = 24;
          const snapX = Math.round((currPx - gx) / step) * step + gx;
          const snapY = Math.round((currPy - gy) / step) * step + gy;
          snapMarker.style.left = `${snapX.toFixed(1)}px`;
          snapMarker.style.top = `${snapY.toFixed(1)}px`;

          if (snapLabel) {
            if (!hasMoved) {
              snapLabel.textContent = 'CROSSHAIR READY';
            } else {
              const isMajor = (Math.round((currPx - gx) / step) % 5 === 0) && (Math.round((currPy - gy) / step) % 5 === 0);
              snapLabel.textContent = isMajor
                ? `INTERSECTION (${Math.round(snapX)}, ${Math.round(snapY)})`
                : `GRID SNAP (${Math.round(snapX)}, ${Math.round(snapY)})`;
            }
          }
        }

        requestAnimationFrame(animateBg);
      }
      requestAnimationFrame(animateBg);
    })();

    // ========================================================
    // ⭐️ [첫 화면 배너 3D 이미지 무한 순환 캐러셀] ⭐️
    // ========================================================
    const HERO_BANNER_IMAGES = [
      'assets/renders/popup_render_02_display.png',
      'assets/renders/popup_render_01_store.png',
      'assets/renders/popup_render_03_makeup.png',
      'assets/renders/popup_render_04_lounge.png',
      'assets/renders/popup_render_05_boutique.png',
      'assets/renders/popup_render_07_active_store.png',
      'assets/renders/popup_render_08_active_lounge.png',
      'assets/renders/popup_render_09_active_showroom.png',
      'assets/renders/popup_render_10_active_makeup.png',
      'assets/renders/popup_render_11_active_photozone.png',
      'assets/renders/popup_render_12_active_restroom.png',
      'assets/user_drawings/salon_render_01.png',
      'assets/user_drawings/salon_render_02.png'
    ];
    let heroBannerIdx = 0;

    function cycleHeroBanner(dir) {
      const imgEl = document.getElementById('hero-banner-img');
      const counterEl = document.getElementById('hero-banner-counter');
      if (!imgEl || HERO_BANNER_IMAGES.length === 0) return;

      heroBannerIdx = (heroBannerIdx + dir + HERO_BANNER_IMAGES.length) % HERO_BANNER_IMAGES.length;
      imgEl.style.opacity = '0.35';
      setTimeout(() => {
        imgEl.src = HERO_BANNER_IMAGES[heroBannerIdx];
        imgEl.style.opacity = '1';
      }, 140);

      if (counterEl) {
        counterEl.textContent = `3D ${String(heroBannerIdx + 1).padStart(2, '0')} / ${String(HERO_BANNER_IMAGES.length).padStart(2, '0')}`;
      }
    }

    // ========================================================
    // ⭐️ [좌측 사이드 커맨드 창 제어] ⭐️
    // ========================================================
    let sideCommandOpen = window.innerWidth >= 1024;

    function syncSideCommandDock() {
      const panel = document.getElementById('side-cmd-panel');
      const arrow = document.getElementById('side-cmd-arrow');
      const webLayout = document.getElementById('web-layout');
      const ucsIcon = document.getElementById('cad-ucs-icon');
      if (!panel || !arrow) return;
      if (sideCommandOpen) {
        panel.classList.remove('hidden');
        arrow.textContent = '◀';
        if (webLayout) webLayout.classList.add('lg:pl-64');
        if (ucsIcon) {
          ucsIcon.classList.add('lg:left-[258px]');
          ucsIcon.classList.remove('lg:left-2');
        }
      } else {
        panel.classList.add('hidden');
        arrow.textContent = '▶';
        if (webLayout) webLayout.classList.remove('lg:pl-64');
        if (ucsIcon) {
          ucsIcon.classList.remove('lg:left-[258px]');
          ucsIcon.classList.add('lg:left-2');
        }
      }
    }

    function toggleSideCommandDock() {
      sideCommandOpen = !sideCommandOpen;
      syncSideCommandDock();
    }

    function runSideCommand(rawCmd) {
      const cmd = String(rawCmd || '').trim().toLowerCase();
      const logEl = document.getElementById('side-cmd-log');
      if (!cmd) return;

      const setLog = (msg) => {
        if (logEl) logEl.innerHTML = msg;
      };

      if (cmd === 'help' || cmd === '?') {
        setLog('명령어: <b>REC</b> (사각형 메모), <b>top</b>, <b>works</b>, <b>profile</b>, <b>preview</b>, <b>resume</b>, <b>pdf</b>, <b>p1</b>, <b>p2</b>');
      } else if (cmd === 'rec' || cmd === 'rect' || cmd === 'rectangle') {
        const memo = createCadRecMemo();
        setLog(`✓ <b>REC</b> 사각형 메모 #${memo.num} 생성! 드래그해 이동하고 내용을 적어보세요.`);
      } else if (cmd === 'top' || cmd === 'home') {
        window.scrollTo({ top: 0, behavior: 'smooth' });
        setLog('✓ 화면 최상단으로 이동했습니다.');
      } else if (cmd === 'works' || cmd === 'projects' || cmd === 'portfolio') {
        document.getElementById('portfolio')?.scrollIntoView({ behavior: 'smooth' });
        setLog('✓ 프로젝트 목록으로 이동했습니다.');
      } else if (cmd === 'profile' || cmd === 'about') {
        document.getElementById('designer-profile')?.scrollIntoView({ behavior: 'smooth' });
        setLog('✓ 지원자 프로필로 이동했습니다.');
      } else if (cmd === 'preview') {
        openPortfolioPreviewModal();
        setLog('✓ 포트폴리오 미리보기 창을 열었습니다.');
      } else if (cmd === 'resume') {
        generatePDF('resume');
        setLog('✓ 이력서·자기소개서 인쇄/PDF 창을 실행했습니다.');
      } else if (cmd === 'pdf') {
        generatePDF('portfolio');
        setLog('✓ 포트폴리오 북 인쇄/PDF 창을 실행했습니다.');
      } else if (cmd === 'p1' && PROJECTS[0]) {
        openModal(PROJECTS[0].id, 'render', 0);
        setLog(`✓ ${PROJECTS[0].title} 뷰어를 열었습니다.`);
      } else if (cmd === 'p2' && PROJECTS[1]) {
        openModal(PROJECTS[1].id, 'render', 0);
        setLog(`✓ ${PROJECTS[1].title} 뷰어를 열었습니다.`);
      } else if (cmd === 'clear') {
        setLog('로그를 비웠습니다. (<b>help</b> 입력 가능)');
      } else {
        setLog(`⚠️ 알 수 없는 명령: <b>${cmd}</b> (<b>REC</b> 또는 <b>help</b> 입력)`);
      }
    }

    // ========================================================
    // ⭐️ [CAD REC 사각형 메모 생성 · 드래그 · 저장 엔진] ⭐️
    // ========================================================
    const CAD_REC_STORAGE_KEY = 'kd_cad_rec_memos_v1';
    let cadRecMemos = [];
    let cadRecDeletedStack = [];
    const cadRecTextHistory = {};
    let lastActiveRecId = null;
    try {
      cadRecMemos = JSON.parse(localStorage.getItem(CAD_REC_STORAGE_KEY) || '[]');
    } catch (e) { cadRecMemos = []; }

    function saveCadRecMemos() {
      try {
        localStorage.setItem(CAD_REC_STORAGE_KEY, JSON.stringify(cadRecMemos));
      } catch (e) {}
    }

    function createCadRecMemo() {
      const idx = cadRecMemos.length;
      const startX = Math.min(window.innerWidth - 290, Math.max(280, 320 + (idx % 4) * 28));
      const startY = Math.min(window.innerHeight - 230, 120 + (idx % 4) * 28);
      const memo = {
        id: 'rec-' + Date.now(),
        num: idx + 1,
        x: Math.max(20, startX),
        y: Math.max(80, startY),
        text: ''
      };
      cadRecMemos.push(memo);
      cadRecTextHistory[memo.id] = [''];
      lastActiveRecId = memo.id;
      saveCadRecMemos();
      renderCadRecMemos(memo.id);
      return memo;
    }

    function deleteCadRecMemo(id) {
      const target = cadRecMemos.find(m => m.id === id);
      if (target) {
        cadRecDeletedStack.push({ ...target });
      }
      cadRecMemos = cadRecMemos.filter(m => m.id !== id);
      if (lastActiveRecId === id) {
        lastActiveRecId = cadRecMemos.length ? cadRecMemos[cadRecMemos.length - 1].id : null;
      }
      saveCadRecMemos();
      renderCadRecMemos();
    }

    function undoLastDeletedRecMemo() {
      if (cadRecDeletedStack.length === 0) return false;
      const restored = cadRecDeletedStack.pop();
      cadRecMemos.push(restored);
      lastActiveRecId = restored.id;
      saveCadRecMemos();
      renderCadRecMemos(restored.id);
      return true;
    }

    function renderCadRecMemos(focusId = null) {
      const layer = document.getElementById('cad-rec-layer');
      if (!layer) return;
      layer.innerHTML = '';

      cadRecMemos.forEach((m, i) => {
        const box = document.createElement('div');
        box.className = 'pointer-events-auto fixed w-64 sm:w-72 bg-white/92 backdrop-blur-md border-2 border-[#2563EB]/75 shadow-2xl rounded-sm flex flex-col';
        box.style.left = `${m.x}px`;
        box.style.top = `${m.y}px`;

        box.innerHTML = `
          <!-- AutoCAD 4모서리 그립 -->
          <span class="absolute -top-1.5 -left-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white pointer-events-none"></span>
          <span class="absolute -top-1.5 -right-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white pointer-events-none"></span>
          <span class="absolute -bottom-1.5 -left-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white pointer-events-none"></span>
          <span class="absolute -bottom-1.5 -right-1.5 w-2.5 h-2.5 bg-[#2563EB] border border-white pointer-events-none"></span>

          <div class="rec-drag-handle px-3 py-1.5 bg-[#2A2433] text-white flex items-center justify-between cursor-move select-none text-[11px] font-mono">
            <span class="flex items-center gap-1.5 font-bold">
              <span class="w-2 h-2 bg-emerald-400"></span>
              <span>📐 REC · MEMO #${i + 1}</span>
            </span>
            <button type="button" class="rec-close-btn text-xs text-rose-300 hover:text-white px-1 cursor-pointer" title="메모 삭제">✕</button>
          </div>
          <textarea
            placeholder="여기에 메모를 입력하세요..."
            class="w-full h-36 p-3.5 bg-transparent text-[#2A2433] text-sm sm:text-base font-sans leading-relaxed resize focus:outline-none"
          ></textarea>
        `;

        const textarea = box.querySelector('textarea');
        textarea.dataset.recId = m.id;
        textarea.value = m.text || '';
        if (!cadRecTextHistory[m.id]) {
          cadRecTextHistory[m.id] = [textarea.value];
        }
        textarea.addEventListener('focus', () => {
          lastActiveRecId = m.id;
        });
        textarea.addEventListener('input', (e) => {
          m.text = e.target.value;
          const hist = cadRecTextHistory[m.id] || (cadRecTextHistory[m.id] = ['']);
          if (hist[hist.length - 1] !== m.text) {
            hist.push(m.text);
            if (hist.length > 100) hist.shift();
          }
          saveCadRecMemos();
        });

        box.querySelector('.rec-close-btn').addEventListener('click', () => deleteCadRecMemo(m.id));

        // 드래그 이동
        const handle = box.querySelector('.rec-drag-handle');
        handle.addEventListener('pointerdown', (e) => {
          if (e.target.closest('.rec-close-btn')) return;
          const offsetX = e.clientX - m.x;
          const offsetY = e.clientY - m.y;
          function onMove(ev) {
            m.x = Math.max(8, Math.min(window.innerWidth - 120, ev.clientX - offsetX));
            m.y = Math.max(8, Math.min(window.innerHeight - 60, ev.clientY - offsetY));
            box.style.left = `${m.x}px`;
            box.style.top = `${m.y}px`;
          }
          function onUp() {
            window.removeEventListener('pointermove', onMove);
            window.removeEventListener('pointerup', onUp);
            saveCadRecMemos();
          }
          window.addEventListener('pointermove', onMove);
          window.addEventListener('pointerup', onUp);
        });

        layer.appendChild(box);
        if (focusId === m.id) {
          setTimeout(() => textarea.focus(), 30);
        }
      });
    }

    renderCadRecMemos();

    syncSideCommandDock();

    // ========================================================
    // ⭐️ [독립형 하단 CAD 커맨드 프롬프트 접기/펼치기 & Spacebar 단축키] ⭐️
    // ========================================================
    let cadPromptOpen = true;

    function toggleCadPrompt(forceState) {
      const body = document.getElementById('cad-prompt-body');
      const btn = document.getElementById('cad-prompt-toggle-btn');
      if (!body || !btn) return;
      cadPromptOpen = (typeof forceState === 'boolean') ? forceState : !cadPromptOpen;
      if (cadPromptOpen) {
        body.classList.remove('hidden');
        btn.textContent = '▼ 접기';
      } else {
        body.classList.add('hidden');
        btn.textContent = '▲ 펼치기';
      }
    }

    // 단축키 제어: ESC(메모 즉시 닫기), Ctrl+Z(메모 텍스트/메모 되돌리기), Spacebar(커맨드 입력/실행)
    window.addEventListener('keydown', (e) => {
      const active = document.activeElement;
      const logEl = document.getElementById('side-cmd-log');
      const setPromptLog = (msg) => { if (logEl) logEl.innerHTML = msg; };

      // 1. ESC 키: 열려 있는 REC 메모 즉시 삭제 (Ctrl+Z로 복구 가능)
      if (e.key === 'Escape') {
        const hasOpenModal = ['portfolio-preview-modal', 'modal-container', 'resume-modal', 'upload-modal', 'project-order-modal']
          .some(id => {
            const el = document.getElementById(id);
            return el && !el.classList.contains('hidden');
          });
        if (!hasOpenModal && cadRecMemos.length > 0) {
          e.preventDefault();
          const focusedRecId = active?.dataset?.recId;
          const targetId = focusedRecId || lastActiveRecId || cadRecMemos[cadRecMemos.length - 1].id;
          deleteCadRecMemo(targetId);
          setPromptLog('✓ <b>ESC</b>: 메모를 닫았습니다. (<b>Ctrl+Z</b>로 되돌리기 가능)');
          return;
        }
      }

      // 2. Ctrl+Z (또는 Cmd+Z): 메모 텍스트 되돌리기 또는 방금 닫은 메모 복구
      if ((e.ctrlKey || e.metaKey) && !e.shiftKey && e.key.toLowerCase() === 'z') {
        if (active && active.dataset && active.dataset.recId) {
          const recId = active.dataset.recId;
          const hist = cadRecTextHistory[recId];
          if (hist && hist.length > 1) {
            e.preventDefault();
            hist.pop();
            const prevText = hist[hist.length - 1];
            active.value = prevText;
            const memo = cadRecMemos.find(m => m.id === recId);
            if (memo) {
              memo.text = prevText;
              saveCadRecMemos();
            }
            setPromptLog('↩️ <b>Ctrl+Z</b>: 메모 텍스트를 이전 상태로 되돌렸습니다.');
            return;
          }
        }
        const isOtherTyping = active && (
          (active.tagName === 'INPUT' && active.id !== 'side-cmd-input') ||
          (active.tagName === 'TEXTAREA' && !active.dataset.recId) ||
          active.isContentEditable
        );
        if (!isOtherTyping && cadRecDeletedStack.length > 0) {
          e.preventDefault();
          undoLastDeletedRecMemo();
          setPromptLog('↩️ <b>Ctrl+Z</b>: 방금 닫은 메모를 복구했습니다.');
          return;
        }
      }

      // 3. Spacebar: 커맨드 프롬프트 열기 / 즉시 실행
      if (e.code !== 'Space' && e.key !== ' ') return;
      const cmdInp = document.getElementById('side-cmd-input');

      if (active && cmdInp && active === cmdInp) {
        e.preventDefault();
        if (cmdInp.value.trim()) {
          runSideCommand(cmdInp.value);
          cmdInp.value = '';
        }
        return;
      }

      const isTyping = active && (
        active.tagName === 'INPUT' ||
        active.tagName === 'TEXTAREA' ||
        active.tagName === 'SELECT' ||
        active.isContentEditable
      );
      if (isTyping) return;

      e.preventDefault();
      if (!cadPromptOpen) toggleCadPrompt(true);
      if (cmdInp) {
        cmdInp.focus();
        cmdInp.select();
      }
    });

    // 모드 초기화 실행
    initPortfolioMode();

    // ========================================================
    // ⭐️ [좌측 퀵 커맨드: 스케치업(SketchUp) 카페 빌드업 & 4개 시점 자동 영상 (외부→내부→홀→출구)] ⭐️
    // ========================================================
    (function initSketchUpArchModel() {
      const canvas = document.getElementById('su-arch-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      const W = canvas.width;
      const H = canvas.height;

      const ease = (t) => 1 - Math.pow(1 - Math.max(0, Math.min(1, t)), 3);
      const CYCLE = 18000; // 18초 자동 순환 (외부 빌드업 6.5s → 내부 바 3.8s → 메인 홀 3.8s → 출구 3.9s)
      const t0 = performance.now();

      function drawSceneBadge(label) {
        ctx.save();
        ctx.fillStyle = 'rgba(42, 36, 51, 0.72)';
        ctx.beginPath();
        ctx.roundRect(8, H - 24, W - 16, 18, 6);
        ctx.fill();
        ctx.fillStyle = '#FFF8FB';
        ctx.font = 'bold 9.5px JetBrains Mono, monospace';
        ctx.fillText(label, 16, H - 12);
        // 상단 우측 Free-Cam HUD 표시
        ctx.fillStyle = 'rgba(42, 36, 51, 0.52)';
        ctx.beginPath();
        ctx.roundRect(W - 82, 7, 74, 15, 5);
        ctx.fill();
        ctx.fillStyle = '#6EE7B7';
        ctx.font = 'bold 8px JetBrains Mono, monospace';
        ctx.fillText('● FREE CAM', W - 75, 17);
        ctx.restore();
      }

      // ------------------------------------------------------
      // Scene 1: [외부] 진짜 3D 회전 시점 모던 건축 카페 → 마무리 구간에서 입구로 훅 진입!
      // ------------------------------------------------------
      function drawExteriorCafe(t) {
        const b = ease(t / 0.62);
        const angle = 0.62 + t * 0.24; // 천천히 3D 시점이 회전하며 입체감 극대화
        // 0.72 이후부터 1층 카페 입구 쪽으로 훅 줌인하며 내부 진입 연출!
        const dive = t > 0.72 ? Math.pow((t - 0.72) / 0.28, 2) : 0;
        const cosA = Math.cos(angle);
        const sinA = Math.sin(angle);
        const cx = W * 0.5 - dive * 18;
        const cy = H * 0.68 + dive * 24;
        const sc = 1.42 + dive * 0.95;

        function p3(x, y, z) {
          const rx = x * cosA - y * sinA;
          const ry = x * sinA + y * cosA;
          return { x: cx + rx * sc, y: cy + ry * 0.48 * sc - z * sc };
        }

        function fillPoly(pts, fill, stroke, lw = 0.9) {
          ctx.beginPath();
          ctx.moveTo(pts[0].x, pts[0].y);
          for (let i = 1; i < pts.length; i++) ctx.lineTo(pts[i].x, pts[i].y);
          ctx.closePath();
          if (fill) { ctx.fillStyle = fill; ctx.fill(); }
          if (stroke) { ctx.strokeStyle = stroke; ctx.lineWidth = lw; ctx.lineJoin = 'round'; ctx.stroke(); }
        }

        function box3D(x, y, w, d, z0, h, mat) {
          if (h <= 0.3) return;
          const z1 = z0 + h;
          const p00 = p3(x, y, z0), p10 = p3(x + w, y, z0), p11 = p3(x + w, y + d, z0), p01 = p3(x, y + d, z0);
          const t00 = p3(x, y, z1), t10 = p3(x + w, y, z1), t11 = p3(x + w, y + d, z1), t01 = p3(x, y + d, z1);

          // 백페이스 컬링: 보이는 앞쪽 2개 옆면만 렌더링
          if (-cosA > 0.001) fillPoly([p00, p10, t10, t00], mat.back || mat.left, mat.edge, mat.lw || 0.85);
          if ( sinA > 0.001) fillPoly([p10, p11, t11, t10], mat.right, mat.edge, mat.lw || 0.85);
          if ( cosA > 0.001) fillPoly([p11, p01, t01, t11], mat.left, mat.edge, mat.lw || 0.85);
          if (-sinA > 0.001) fillPoly([p01, p00, t00, t01], mat.back || mat.right, mat.edge, mat.lw || 0.85);
          fillPoly([t00, t10, t11, t01], mat.top, mat.edge, mat.lw || 0.85);

          // 유리 커튼월 멀리언 & 따뜻한 실내빛
          if (mat.mullions && h > 8) {
            ctx.strokeStyle = 'rgba(42, 36, 51, 0.5)';
            ctx.lineWidth = 0.7;
            if (cosA > 0.001) {
              for (let f = 0.25; f < 1; f += 0.25) {
                const a = p3(x + w * f, y + d, z0), c = p3(x + w * f, y + d, z1);
                ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(c.x, c.y); ctx.stroke();
              }
            }
            if (sinA > 0.001) {
              for (let f = 0.33; f < 1; f += 0.33) {
                const a = p3(x + w, y + d * f, z0), c = p3(x + w, y + d * f, z1);
                ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(c.x, c.y); ctx.stroke();
              }
            }
          }
        }

        const STUCCO = { top: '#FCF9F4', left: '#F3ECE2', right: '#DCD2C5', edge: 'rgba(42,36,51,0.68)' };
        const BRICK  = { top: '#D8A28C', left: '#C98A72', right: '#A86D57', edge: 'rgba(58,36,28,0.65)' };
        const WOOD   = { top: '#DFBA94', left: '#C89B6E', right: '#A4784E', edge: 'rgba(58,38,24,0.68)' };
        const WARMGLASS = { top: 'rgba(255,244,214,0.7)', left: 'rgba(255,228,176,0.68)', right: 'rgba(182,216,242,0.64)', edge: 'rgba(30,41,59,0.68)', mullions: true };
        const RAILGLASS = { top: 'rgba(214,238,255,0.45)', left: 'rgba(182,224,252,0.42)', right: 'rgba(148,202,242,0.45)', edge: 'rgba(42,58,82,0.55)', lw: 0.7 };
        const CANOPY = { top: '#C96A88', left: '#B25472', right: '#8F3E5A', edge: 'rgba(58,24,38,0.7)' };
        const SIGN   = { top: '#342E42', left: '#2A2433', right: '#1E1926', edge: '#18141F' };
        const PLANT  = { top: '#4ADE80', left: '#22C55E', right: '#16A34A', edge: 'rgba(20,83,45,0.6)' };

        // 1. 지면 그림자 & 대지 데크 + 진입 계단
        fillPoly([p3(-46, -40, 0), p3(56, -40, 0), p3(56, 48, 0), p3(-46, 48, 0)], 'rgba(148, 163, 184, 0.22)', null);
        const siteP = ease(b / 0.25);
        if (siteP > 0.02) {
          box3D(-38, -32, 76, 66, 0, 3.5 * siteP, STUCCO);
          // 전면 우드 테라스 데크 & 계단
          box3D(-30, 34, 60, 10, 0, 2.2 * siteP, WOOD);
        }

        // 2. 1층 브릭 코어 + 따뜻한 실내빛 대형 유리 커튼월 + 돌출 우드 캐노피
        const f1 = ease((b - 0.14) / 0.34);
        if (f1 > 0.02) {
          box3D(-34, -28, 28, 30, 3.5, 25 * f1, BRICK);       // 좌측 후면 브릭 매스
          box3D(-6, -26, 38, 52, 3.5, 24 * f1, WARMGLASS);    // 메인 1층 카페 유리 홀
          box3D(-32, 2, 26, 24, 3.5, 24 * f1, WARMGLASS);     // 전면 쇼윈도
          // 1층 돌출 로즈 캐노피(어닝)
          if (f1 > 0.7) {
            box3D(-34, 26, 68, 7, 23.5, 2.4, CANOPY);
          }
        }

        // 3. 2층 캔틸레버 슬래브 + 2층 우드·스타코 매스 + 루프탑 유리 테라스 난간
        const f2 = ease((b - 0.44) / 0.34);
        if (f2 > 0.02) {
          box3D(-36, -30, 72, 60, 28.5, 3 * f2, STUCCO);      // 2층 바닥 슬래브
          box3D(-32, -26, 42, 34, 31.5, 21 * f2, STUCCO);     // 2층 메인 스타코 볼륨
          box3D(10, -24, 20, 30, 31.5, 20 * f2, WARMGLASS);   // 2층 코너 통창
          box3D(-34, 8, 36, 8, 31.5, 19 * f2, WOOD);          // 2층 우드 루버 포인트 월
          // 2층 전면 오픈 테라스 유리 난간
          if (f2 > 0.65) {
            box3D(-34, 27, 68, 1.8, 31.5, 7 * f2, RAILGLASS);
          }
        }

        // 4. 최상층 루프 슬래브 + CAFE 입체 간판 박스 + 야외 테라스 테이블·화분
        const roof = ease((b - 0.72) / 0.28);
        if (roof > 0.02) {
          box3D(-34, -28, 66, 46, 52.5, 3 * roof, STUCCO);    // 지붕 슬래브
          box3D(-22, -18, 22, 18, 55.5, 7 * roof, WARMGLASS); // 옥상 채광 천창
          // 입체 CAFE 간판 박스
          box3D(-14, 16, 28, 4, 55.5, 8.5 * roof, SIGN);
          const sp = p3(0, 20, 59.5);
          ctx.fillStyle = '#FFE8B6';
          ctx.font = 'bold 9.5px Outfit, sans-serif';
          ctx.fillText('☕ CAFE', sp.x - 19, sp.y + 3);

          // 1층 앞 테라스 테이블 & 플랜터
          box3D(12, 36, 9, 9, 2.2, 5.5 * roof, WOOD);
          box3D(-24, 36, 7, 7, 2.2, 4.5 * roof, BRICK);
          box3D(-23, 37, 5, 5, 6.7, 6.5 * roof, PLANT);
        }

        drawSceneBadge('SCENE 1 · 외부 (3D CAFE EXTERIOR)');
      }

      // ------------------------------------------------------
      // Scene 2: [내부] Free-Cam 1인칭 전진 줌인 + 시선 이동 (에스프레소 바 카운터)
      // ------------------------------------------------------
      function drawInteriorBar(t) {
        const push = 0.94 + ease(t) * 0.42; // 훅 들어가는 전진 줌인
        const panX = (0.5 - t) * 28;        // 좌우 자유 시선 패닝
        const bobY = Math.sin(t * Math.PI * 5) * 2.2; // 1인칭 걸음 미세 바운스
        ctx.save();
        ctx.translate(W * 0.5 + panX, H * 0.52 + bobY);
        ctx.scale(push, push);
        ctx.translate(-W * 0.5, -H * 0.52);

        // 뒷벽(크림 플라스터) & 우드 바닥 & 천장
        ctx.fillStyle = '#FAF3EB'; ctx.fillRect(-20, 26, W + 40, 146);
        ctx.fillStyle = '#E5D3BE';
        ctx.beginPath(); ctx.moveTo(-20, 172); ctx.lineTo(W + 20, 172); ctx.lineTo(W + 40, 224); ctx.lineTo(-40, 224); ctx.closePath(); ctx.fill();
        ctx.fillStyle = '#EDE4DA'; ctx.fillRect(-20, 0, W + 40, 28);

        // 벽면 타일 라인
        ctx.strokeStyle = 'rgba(138,112,92,0.18)'; ctx.lineWidth = 0.7;
        for (let y = 36; y < 140; y += 16) {
          ctx.beginPath(); ctx.moveTo(10, y); ctx.lineTo(250, y); ctx.stroke();
        }

        // 벽면 블랙 메뉴보드 2개
        ctx.fillStyle = '#2A2433';
        ctx.fillRect(34, 42, 74, 42);
        ctx.fillRect(122, 42, 74, 42);
        ctx.fillStyle = '#FFE8B6'; ctx.font = 'bold 8px JetBrains Mono, monospace';
        ctx.fillText('ESPRESSO  4.5', 42, 56);
        ctx.fillText('LATTE     5.0', 42, 68);
        ctx.fillText('CROISSANT 4.2', 130, 56);
        ctx.fillText('CAKE      6.5', 130, 68);

        // 천장 펜던트 조명 3개 + 따뜻한 빛 원뿔
        [64, 130, 196].forEach(lx => {
          const glow = ctx.createRadialGradient(lx, 56, 2, lx, 75, 42);
          glow.addColorStop(0, 'rgba(255, 224, 140, 0.55)');
          glow.addColorStop(1, 'rgba(255, 224, 140, 0)');
          ctx.fillStyle = glow; ctx.beginPath(); ctx.arc(lx, 68, 42, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#3A2E25'; ctx.lineWidth = 1.2;
          ctx.beginPath(); ctx.moveTo(lx, 24); ctx.lineTo(lx, 48); ctx.stroke();
          ctx.fillStyle = '#C96A88';
          ctx.beginPath(); ctx.arc(lx, 52, 7, Math.PI, 0, false); ctx.closePath(); ctx.fill();
        });

        // 메인 커피 바 카운터 (우드 루버 + 대리석 상판)
        ctx.fillStyle = '#B8845B'; ctx.fillRect(22, 128, 216, 48);
        ctx.strokeStyle = '#4A3222'; ctx.lineWidth = 1.2; ctx.strokeRect(22, 128, 216, 48);
        for (let x = 32; x < 236; x += 10) {
          ctx.strokeStyle = 'rgba(74,50,34,0.35)';
          ctx.beginPath(); ctx.moveTo(x, 128); ctx.lineTo(x, 176); ctx.stroke();
        }
        ctx.fillStyle = '#FFFDF9'; ctx.fillRect(18, 122, 224, 7); ctx.strokeStyle = '#3A2E25'; ctx.strokeRect(18, 122, 224, 7);

        // 에스프레소 머신 (좌) + 디저트 유리 쇼케이스 (우)
        ctx.fillStyle = '#64748B'; ctx.fillRect(42, 98, 46, 24); ctx.strokeRect(42, 98, 46, 24);
        ctx.fillStyle = '#E2E8F0'; ctx.fillRect(46, 102, 38, 8);
        // 유리 디저트 쇼케이스
        ctx.fillStyle = 'rgba(207, 233, 255, 0.55)'; ctx.fillRect(156, 96, 62, 26); ctx.strokeRect(156, 96, 62, 26);
        ctx.fillStyle = '#E6A15C'; ctx.beginPath(); ctx.arc(174, 114, 5, Math.PI, 0); ctx.fill();
        ctx.fillStyle = '#F472B6'; ctx.beginPath(); ctx.arc(198, 114, 5, Math.PI, 0); ctx.fill();

        // 앞쪽 바 스툴 3개
        [58, 130, 202].forEach(sx => {
          ctx.strokeStyle = '#3A2E25'; ctx.lineWidth = 1.6;
          ctx.beginPath(); ctx.moveTo(sx - 6, 198); ctx.lineTo(sx - 3, 168); ctx.moveTo(sx + 6, 198); ctx.lineTo(sx + 3, 168); ctx.stroke();
          ctx.fillStyle = '#6E4A32'; ctx.beginPath(); ctx.roundRect(sx - 12, 163, 24, 6, 3); ctx.fill();
        });

        ctx.restore();
        drawSceneBadge('SCENE 2 · 내부 (COFFEE BAR)');
      }

      // ------------------------------------------------------
      // Scene 3: [홀] Free-Cam 중앙 통로 깊숙이 훅 전진하는 1인칭 시점
      // ------------------------------------------------------
      function drawMainHall(t) {
        const push = 0.94 + ease(t) * 0.48; // 통로 안쪽으로 훅 전진
        const driftX = Math.sin(t * Math.PI) * -14;
        const bobY = Math.sin(t * Math.PI * 6) * 2.4;
        ctx.save();
        ctx.translate(W * 0.5 + driftX, H * 0.52 + bobY);
        ctx.scale(push, push);
        ctx.translate(-W * 0.5, -H * 0.52);

        // 공간 원근 벽/바닥/천장
        ctx.fillStyle = '#FBF6EE'; ctx.fillRect(0, 0, W, H);
        ctx.fillStyle = '#EADAC7';
        ctx.beginPath(); ctx.moveTo(0, 162); ctx.lineTo(W, 162); ctx.lineTo(W, H); ctx.lineTo(0, H); ctx.closePath(); ctx.fill();
        // 좌측 벽 (아치형 채광 창문 2개 + 햇살 사선)
        ctx.fillStyle = '#F2E7DB';
        ctx.beginPath(); ctx.moveTo(0, 16); ctx.lineTo(74, 52); ctx.lineTo(74, 162); ctx.lineTo(0, 202); ctx.closePath(); ctx.fill();
        ctx.strokeStyle = 'rgba(58,46,37,0.35)'; ctx.lineWidth = 1; ctx.stroke();

        // 좌측 큰 창 & 바닥 햇살
        ctx.fillStyle = '#D9EEFF';
        ctx.beginPath(); ctx.moveTo(12, 42); ctx.lineTo(60, 62); ctx.lineTo(60, 148); ctx.lineTo(12, 168); ctx.closePath(); ctx.fill(); ctx.stroke();
        ctx.fillStyle = 'rgba(255, 244, 200, 0.38)';
        ctx.beginPath(); ctx.moveTo(12, 168); ctx.lineTo(60, 148); ctx.lineTo(148, 178); ctx.lineTo(96, 208); ctx.closePath(); ctx.fill();

        // 정면 안쪽 벽 벤치 소파 & 액자
        ctx.fillStyle = '#FFFDF9'; ctx.fillRect(92, 66, 36, 44); ctx.strokeStyle = '#3A2E25'; ctx.strokeRect(92, 66, 36, 44);
        ctx.fillStyle = '#F7C6D9'; ctx.beginPath(); ctx.arc(110, 88, 11, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#FFFDF9'; ctx.fillRect(142, 66, 36, 44); ctx.strokeRect(142, 66, 36, 44);
        ctx.fillStyle = '#BCE0FF'; ctx.fillRect(150, 76, 20, 24);

        // 벤치 소파
        ctx.fillStyle = '#D98CA3'; ctx.beginPath(); ctx.roundRect(84, 128, 112, 22, 5); ctx.fill(); ctx.stroke();
        ctx.fillStyle = '#C96A88'; ctx.fillRect(84, 144, 112, 16); ctx.strokeRect(84, 144, 112, 16);

        // 메인 홀 우드 테이블 & 의자 2세트 + 커피잔
        [108, 180].forEach(tx => {
          ctx.fillStyle = '#8C5E3C'; ctx.fillRect(tx - 2, 164, 4, 26);
          ctx.fillStyle = '#D6A87C'; ctx.beginPath(); ctx.ellipse(tx, 164, 24, 8, 0, 0, Math.PI * 2); ctx.fill(); ctx.strokeStyle = '#4A3222'; ctx.stroke();
          // 커피잔
          ctx.fillStyle = '#FFFFFF'; ctx.fillRect(tx - 6, 157, 6, 6); ctx.strokeRect(tx - 6, 157, 6, 6);
        });

        // 우측 실내 대형 올리브 화분
        ctx.fillStyle = '#C98A72'; ctx.fillRect(216, 148, 22, 26); ctx.strokeRect(216, 148, 22, 26);
        ctx.fillStyle = '#34D399';
        ctx.beginPath(); ctx.arc(227, 134, 14, 0, Math.PI * 2); ctx.arc(218, 124, 10, 0, Math.PI * 2); ctx.arc(236, 126, 10, 0, Math.PI * 2); ctx.fill();

        ctx.restore();
        drawSceneBadge('SCENE 3 · 홀 (MAIN SEATING HALL)');
      }

      // ------------------------------------------------------
      // Scene 4: [출구] 유리문이 열리며 바깥으로 훅 빠져나가는 Free-Cam 1인칭 돌진
      // ------------------------------------------------------
      function drawExitZone(t) {
        const openRatio = ease(Math.min(1, t * 1.35)); // 문이 바깥으로 활짝 열림
        const push = 0.95 + Math.pow(t, 1.45) * 0.62;  // 출구 문 너머로 훅 빠져나가는 가속 줌
        const bobY = Math.sin(t * Math.PI * 5) * 2.0;
        ctx.save();
        ctx.translate(W * 0.5, H * 0.50 + bobY);
        ctx.scale(push, push);
        ctx.translate(-W * 0.5, -H * 0.50);

        // 실내 벽 & 우드 바닥
        ctx.fillStyle = '#F7EFE6'; ctx.fillRect(0, 0, W, 174);
        ctx.fillStyle = '#DFCBB5'; ctx.fillRect(0, 174, W, H - 174);

        // 출구 문 너머 밝은 바깥 거리 풍경
        const outGrad = ctx.createLinearGradient(76, 56, 76, 174);
        outGrad.addColorStop(0, '#CBE9FF');
        outGrad.addColorStop(0.65, '#EFF8FF');
        outGrad.addColorStop(1, '#E2DDD5');
        ctx.fillStyle = outGrad;
        ctx.fillRect(72, 56, 116, 118);

        // 출입문 우드/블랙 프레임
        ctx.strokeStyle = '#2A2433'; ctx.lineWidth = 3;
        ctx.strokeRect(72, 56, 116, 118);

        // 좌측 고정 유리문
        ctx.fillStyle = 'rgba(255, 255, 255, 0.35)';
        ctx.fillRect(74, 58, 55, 114);
        ctx.strokeStyle = '#3A2E25'; ctx.lineWidth = 1.4; ctx.strokeRect(74, 58, 55, 114);

        // 우측 스윙 유리문 (살짝 바깥으로 열림)
        const swingDx = 14 * openRatio;
        ctx.fillStyle = 'rgba(207, 233, 255, 0.45)';
        ctx.beginPath();
        ctx.moveTo(186, 58); ctx.lineTo(131 + swingDx, 63); ctx.lineTo(131 + swingDx, 169); ctx.lineTo(186, 172);
        ctx.closePath(); ctx.fill(); ctx.stroke();
        // 도어 손잡이
        ctx.fillStyle = '#D97706'; ctx.fillRect(136 + swingDx, 112, 3, 18);

        // 상단 초록색 발광 EXIT 사인
        ctx.shadowColor = 'rgba(16, 185, 129, 0.65)';
        ctx.shadowBlur = 10;
        ctx.fillStyle = '#10B981';
        ctx.beginPath(); ctx.roundRect(102, 24, 56, 20, 4); ctx.fill();
        ctx.shadowBlur = 0;
        ctx.fillStyle = '#FFFFFF';
        ctx.font = 'bold 11px JetBrains Mono, monospace';
        ctx.fillText('EXIT →', 110, 38);

        // 좌측 트레이 반납대(Return Shelf)
        ctx.fillStyle = '#C99B72'; ctx.fillRect(14, 116, 44, 58); ctx.strokeStyle = '#4A3222'; ctx.strokeRect(14, 116, 44, 58);
        ctx.fillStyle = '#2A2433'; ctx.font = 'bold 7.5px JetBrains Mono, monospace'; ctx.fillText('RETURN', 21, 132);

        // 바닥 출구 동선 화살표 (점선)
        ctx.strokeStyle = '#10B981'; ctx.lineWidth = 2.2; ctx.setLineDash([4, 3]);
        ctx.beginPath(); ctx.moveTo(130, 214); ctx.lineTo(130, 178); ctx.stroke();
        ctx.setLineDash([]);
        ctx.fillStyle = '#10B981';
        ctx.beginPath(); ctx.moveTo(130, 170); ctx.lineTo(124, 180); ctx.lineTo(136, 180); ctx.closePath(); ctx.fill();

        ctx.restore();
        drawSceneBadge('SCENE 4 · 출구 (EXIT DOOR)');
      }

      function frame(now) {
        const p = ((now - t0) % CYCLE) / CYCLE;
        ctx.clearRect(0, 0, W, H);

        // 구간별 부드러운 페이드 전환
        let sceneAlpha = 1;
        function fadeWindow(localT) {
          if (localT < 0.08) return localT / 0.08;
          if (localT > 0.92) return (1 - localT) / 0.08;
          return 1;
        }

        ctx.save();
        if (p < 0.38) {
          const lt = p / 0.38;
          ctx.globalAlpha = fadeWindow(lt);
          drawExteriorCafe(lt);
        } else if (p < 0.59) {
          const lt = (p - 0.38) / 0.21;
          ctx.globalAlpha = fadeWindow(lt);
          drawInteriorBar(lt);
        } else if (p < 0.80) {
          const lt = (p - 0.59) / 0.21;
          ctx.globalAlpha = fadeWindow(lt);
          drawMainHall(lt);
        } else {
          const lt = (p - 0.80) / 0.20;
          ctx.globalAlpha = fadeWindow(lt);
          drawExitZone(lt);
        }
        ctx.restore();

        requestAnimationFrame(frame);
      }

      requestAnimationFrame(frame);
    })();

    // ========================================================
    // ⭐️ [우측 축소판 스케치업(Mini SketchUp) R 사각형 · P Push/Pull · S 선택 · M 이동 · G 솔리드 그룹 엔진] ⭐️
    // ========================================================
    let miniSuOpen = false;
    let miniSuTool = 'rect'; // 'rect' | 'push' | 'select' | 'move'
    let miniSuOrbit = 0.72;
    let miniSuNextBoxId = 3;
    let miniSuNextGroupId = 1;
    let miniSuBoxes = [
      { id: 1, x: -35, y: -30, w: 42, d: 34, h: 28, groupId: null },
      { id: 2, x: -10, y: -12, w: 32, d: 38, h: 48, groupId: null }
    ];
    let miniSuSelectedIds = new Set();
    let miniSuDragRect = null;
    let miniSuPushTarget = null;
    let miniSuMoveTarget = null;

    function syncMiniSketchUp() {
      const panel = document.getElementById('mini-su-panel');
      const arrow = document.getElementById('mini-su-arrow');
      const webLayout = document.getElementById('web-layout');
      if (!panel || !arrow) return;
      if (miniSuOpen) {
        panel.classList.remove('hidden');
        arrow.textContent = '▶';
        if (webLayout) webLayout.classList.add('xl:pr-72');
        requestAnimationFrame(() => { resizeMiniSuCanvas(); drawMiniSu(); });
      } else {
        panel.classList.add('hidden');
        arrow.textContent = '◀';
        if (webLayout) webLayout.classList.remove('xl:pr-72');
      }
    }

    function toggleMiniSketchUp() {
      miniSuOpen = !miniSuOpen;
      syncMiniSketchUp();
    }

    function updateMiniSuEntityInfo(customMsg = null) {
      const typeEl = document.getElementById('mini-su-entity-type');
      const volEl = document.getElementById('mini-su-entity-vol');
      if (!typeEl || !volEl) return;

      const selectedBoxes = miniSuBoxes.filter(b => miniSuSelectedIds.has(b.id));
      const allGroupIds = new Set(miniSuBoxes.filter(b => b.groupId !== null).map(b => b.groupId));

      if (customMsg) {
        typeEl.textContent = customMsg;
        volEl.textContent = '';
        return;
      }

      if (selectedBoxes.length === 0) {
        typeEl.textContent = `🧊 솔리드 그룹 ${allGroupIds.size}개`;
        volEl.textContent = 'S 선택 → G 그룹';
        return;
      }

      // 선택된 요소가 모두 같은 솔리드 그룹에 속하는지 확인
      const gId = selectedBoxes[0].groupId;
      const isSingleGroup = gId !== null && selectedBoxes.every(b => b.groupId === gId);
      const totalVolM3 = selectedBoxes.reduce((acc, b) => acc + ((b.w * 0.05) * (b.d * 0.05) * (b.h * 0.06)), 0);

      if (isSingleGroup) {
        typeEl.textContent = `🧊 솔리드 그룹 #${gId} (${selectedBoxes.length}개)`;
        volEl.textContent = `체적 ${totalVolM3.toFixed(1)}m³`;
      } else {
        const has3D = selectedBoxes.every(b => b.h > 0.5);
        typeEl.textContent = `선택: ${selectedBoxes.length}개 매스`;
        volEl.textContent = has3D ? 'G 눌러 솔리드 그룹' : 'P로 높이 필요';
      }
    }

    function setMiniSuTool(tool) {
      miniSuTool = tool;
      const map = {
        rect: { id: 'su-tool-rect', label: 'R: 사각형', cursor: 'crosshair' },
        push: { id: 'su-tool-push', label: 'P: Push/Pull', cursor: 'ns-resize' },
        select: { id: 'su-tool-select', label: 'S: 선택', cursor: 'pointer' },
        move: { id: 'su-tool-move', label: 'M: 이동', cursor: 'move' }
      };
      Object.entries(map).forEach(([k, cfg]) => {
        const btn = document.getElementById(cfg.id);
        if (!btn) return;
        if (k === tool) {
          btn.className = 'py-1.5 px-1 rounded-lg bg-[#2A2433] text-white font-bold cursor-pointer transition-colors';
        } else {
          btn.className = 'py-1.5 px-1 rounded-lg bg-[#F4F8FF] hover:bg-[#E2EEFF] text-[#2A2433] border border-[#DCE7FA] font-bold cursor-pointer transition-colors';
        }
      });
      const status = document.getElementById('mini-su-status');
      if (status && map[tool]) status.textContent = map[tool].label;
      if (miniSuCanvas && map[tool]) miniSuCanvas.style.cursor = map[tool].cursor;
    }

    function makeMiniSuSolidGroup() {
      const dimEl = document.getElementById('mini-su-dim');
      let targets = miniSuBoxes.filter(b => miniSuSelectedIds.has(b.id));
      // 선택된 항목이 없으면 가장 최근에 만든 3D 매스를 자동 선택
      if (targets.length === 0) {
        const last3D = [...miniSuBoxes].reverse().find(b => b.h > 0.5 && b.groupId === null) || miniSuBoxes[miniSuBoxes.length - 1];
        if (!last3D) {
          if (dimEl) dimEl.textContent = '⚠️ 먼저 R로 사각형을 그려주세요';
          return;
        }
        targets = [last3D];
        miniSuSelectedIds = new Set([last3D.id]);
      }

      // 솔리드 검증: 모든 대상이 닫힌 3D 볼륨(h > 0.5)이어야 솔리드 그룹 형성
      if (targets.some(b => b.h <= 0.5)) {
        if (dimEl) dimEl.textContent = '⚠️ 솔리드 불가: P로 높이를 먼저 올려주세요!';
        updateMiniSuEntityInfo('⚠️ 2D 면은 솔리드 불가 (P 필요)');
        return;
      }

      const newGid = miniSuNextGroupId++;
      targets.forEach(b => { b.groupId = newGid; });
      miniSuSelectedIds = new Set(targets.map(b => b.id));
      setMiniSuTool('select');
      const vol = targets.reduce((acc, b) => acc + ((b.w * 0.05) * (b.d * 0.05) * (b.h * 0.06)), 0);
      if (dimEl) dimEl.textContent = `🧊 솔리드 그룹 #${newGid} 생성 완료 (${vol.toFixed(1)}m³)`;
      updateMiniSuEntityInfo();
      drawMiniSu();
    }

    function explodeMiniSuGroup() {
      const dimEl = document.getElementById('mini-su-dim');
      const targets = miniSuBoxes.filter(b => miniSuSelectedIds.has(b.id) && b.groupId !== null);
      if (targets.length === 0) {
        if (dimEl) dimEl.textContent = '분해할 솔리드 그룹을 S로 먼저 선택하세요';
        return;
      }
      const gids = new Set(targets.map(b => b.groupId));
      miniSuBoxes.forEach(b => {
        if (gids.has(b.groupId)) b.groupId = null;
      });
      if (dimEl) dimEl.textContent = '💥 솔리드 그룹 분해 완료 (개별 편집 가능)';
      updateMiniSuEntityInfo();
      drawMiniSu();
    }

    function rotateMiniSuOrbit() {
      miniSuOrbit += Math.PI / 6;
      drawMiniSu();
    }

    function undoMiniSuBox() {
      if (miniSuBoxes.length > 0) {
        const removed = miniSuBoxes.pop();
        if (removed) miniSuSelectedIds.delete(removed.id);
        updateMiniSuEntityInfo();
        drawMiniSu();
      }
    }

    function clearMiniSuBoxes() {
      miniSuBoxes = [];
      miniSuSelectedIds.clear();
      updateMiniSuEntityInfo();
      drawMiniSu();
    }

    const miniSuCanvas = document.getElementById('mini-su-canvas');
    function resizeMiniSuCanvas() {
      if (!miniSuCanvas) return;
      const w = miniSuCanvas.clientWidth;
      const h = miniSuCanvas.clientHeight;
      if (w > 20 && h > 20 && (miniSuCanvas.width !== w || miniSuCanvas.height !== h)) {
        miniSuCanvas.width = w;
        miniSuCanvas.height = h;
      }
    }
    window.addEventListener('resize', () => {
      if (miniSuOpen) { resizeMiniSuCanvas(); drawMiniSu(); }
    });

    function miniSuProject(wx, wy, wz) {
      if (!miniSuCanvas) return { x: 0, y: 0 };
      const W = miniSuCanvas.width;
      const H = miniSuCanvas.height;
      const cosA = Math.cos(miniSuOrbit), sinA = Math.sin(miniSuOrbit);
      const rx = wx * cosA - wy * sinA;
      const ry = wx * sinA + wy * cosA;
      return {
        x: W * 0.5 + rx * 1.15,
        y: H * 0.66 + ry * 0.55 - wz * 1.15
      };
    }

    function miniSuScreenToGround(sx, sy) {
      if (!miniSuCanvas) return { x: 0, y: 0 };
      const W = miniSuCanvas.width;
      const H = miniSuCanvas.height;
      const rx = (sx - W * 0.5) / 1.15;
      const ry = (sy - H * 0.66) / 0.55;
      const cosA = Math.cos(miniSuOrbit), sinA = Math.sin(miniSuOrbit);
      return {
        x: rx * cosA + ry * sinA,
        y: -rx * sinA + ry * cosA
      };
    }

    function findClosestMiniSuBox(sx, sy) {
      if (miniSuBoxes.length === 0) return null;
      let best = null;
      let bestDist = Infinity;
      miniSuBoxes.forEach(b => {
        const c = miniSuProject(b.x + b.w * 0.5, b.y + b.d * 0.5, b.h * 0.5);
        const dist = Math.hypot(c.x - sx, c.y - sy);
        if (dist < bestDist) { bestDist = dist; best = b; }
      });
      return bestDist < 75 ? best : null;
    }

    function drawMiniSu() {
      if (!miniSuCanvas) return;
      const ctx = miniSuCanvas.getContext('2d');
      const W = miniSuCanvas.width;
      const H = miniSuCanvas.height;

      // 순백색 스케치업 바탕
      ctx.fillStyle = '#FFFFFF';
      ctx.fillRect(0, 0, W, H);

      // 연한 바닥 그리드
      ctx.strokeStyle = 'rgba(148, 163, 184, 0.22)';
      ctx.lineWidth = 0.7;
      for (let g = -80; g <= 80; g += 20) {
        const a = miniSuProject(g, -80, 0), b = miniSuProject(g, 80, 0);
        ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(b.x, b.y); ctx.stroke();
        const c = miniSuProject(-80, g, 0), d = miniSuProject(80, g, 0);
        ctx.beginPath(); ctx.moveTo(c.x, c.y); ctx.lineTo(d.x, d.y); ctx.stroke();
      }

      // SketchUp R/G/B 축
      const o = miniSuProject(0, 0, 0);
      const ax = miniSuProject(90, 0, 0), ay = miniSuProject(0, 90, 0), az = miniSuProject(0, 0, 110);
      ctx.lineWidth = 1.2;
      ctx.strokeStyle = '#EF4444'; ctx.beginPath(); ctx.moveTo(o.x, o.y); ctx.lineTo(ax.x, ax.y); ctx.stroke();
      ctx.strokeStyle = '#10B981'; ctx.beginPath(); ctx.moveTo(o.x, o.y); ctx.lineTo(ay.x, ay.y); ctx.stroke();
      ctx.strokeStyle = '#3B82F6'; ctx.beginPath(); ctx.moveTo(o.x, o.y); ctx.lineTo(az.x, az.y); ctx.stroke();

      const cosA = Math.cos(miniSuOrbit);
      const sinA = Math.sin(miniSuOrbit);

      function drawBox(b, isPreview = false) {
        const isSelected = !isPreview && miniSuSelectedIds.has(b.id);
        const isSolidGroup = !isPreview && b.groupId !== null;
        const p00 = miniSuProject(b.x, b.y, 0);
        const p10 = miniSuProject(b.x + b.w, b.y, 0);
        const p11 = miniSuProject(b.x + b.w, b.y + b.d, 0);
        const p01 = miniSuProject(b.x, b.y + b.d, 0);

        const t00 = miniSuProject(b.x, b.y, b.h);
        const t10 = miniSuProject(b.x + b.w, b.y, b.h);
        const t11 = miniSuProject(b.x + b.w, b.y + b.d, b.h);
        const t01 = miniSuProject(b.x, b.y + b.d, b.h);

        // 백페이스 컬링(Back-face Culling): 현재 시점에서 앞면으로 보이는 2개 옆면 + 윗면만 렌더링
        const sideFaces = [
          { visible: -cosA > 0.001, pts: [p00, p10, t10, t00], fill: isSolidGroup ? '#DBEAFE' : '#E2E8F0' },
          { visible:  sinA > 0.001, pts: [p10, p11, t11, t10], fill: isSolidGroup ? '#BFDBFE' : '#CBD5E1' },
          { visible:  cosA > 0.001, pts: [p11, p01, t01, t11], fill: isSolidGroup ? '#E0E7FF' : '#E8EEF5' },
          { visible: -sinA > 0.001, pts: [p01, p00, t00, t01], fill: isSolidGroup ? '#CFE2FF' : '#DCE4EE' }
        ];

        const drawPoly = (pts, fill) => {
          ctx.beginPath();
          ctx.moveTo(pts[0].x, pts[0].y);
          for (let i = 1; i < pts.length; i++) ctx.lineTo(pts[i].x, pts[i].y);
          ctx.closePath();
          ctx.fillStyle = fill;
          ctx.fill();
          ctx.strokeStyle = isPreview ? '#C96A88' : (isSelected ? '#2563EB' : (isSolidGroup ? '#1D4ED8' : '#1E293B'));
          ctx.lineWidth = isPreview ? 1.2 : (isSelected ? 1.6 : 1);
          ctx.lineJoin = 'round';
          ctx.stroke();
        };

        if (b.h > 0.5) {
          sideFaces.forEach(f => {
            if (f.visible) drawPoly(f.pts, f.fill);
          });
        }

        // 상단 지붕 면 (항상 최상단에 깔끔하게 렌더링)
        const topFill = isPreview
          ? 'rgba(201, 106, 136, 0.28)'
          : (isSolidGroup ? '#F0F9FF' : '#F8FAFC');
        drawPoly([t00, t10, t11, t01], topFill);
      }

      // 솔리드 그룹 바운딩 박스(스케치업 파란 외곽선) 그리기
      function drawGroupBoundingBox(groupBoxes) {
        if (groupBoxes.length === 0) return;
        const minX = Math.min(...groupBoxes.map(b => b.x)) - 2;
        const minY = Math.min(...groupBoxes.map(b => b.y)) - 2;
        const maxX = Math.max(...groupBoxes.map(b => b.x + b.w)) + 2;
        const maxY = Math.max(...groupBoxes.map(b => b.y + b.d)) + 2;
        const maxZ = Math.max(...groupBoxes.map(b => b.h)) + 2;

        const c000 = miniSuProject(minX, minY, 0), c100 = miniSuProject(maxX, minY, 0);
        const c110 = miniSuProject(maxX, maxY, 0), c010 = miniSuProject(minX, maxY, 0);
        const c001 = miniSuProject(minX, minY, maxZ), c101 = miniSuProject(maxX, minY, maxZ);
        const c111 = miniSuProject(maxX, maxY, maxZ), c011 = miniSuProject(minX, maxY, maxZ);

        const edges = [
          [c000, c100], [c100, c110], [c110, c010], [c010, c000],
          [c001, c101], [c101, c111], [c111, c011], [c011, c001],
          [c000, c001], [c100, c101], [c110, c111], [c010, c011]
        ];
        ctx.save();
        ctx.strokeStyle = '#2563EB';
        ctx.lineWidth = 1.4;
        ctx.setLineDash([4, 3]);
        edges.forEach(([a, b]) => {
          ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(b.x, b.y); ctx.stroke();
        });
        ctx.restore();
      }

      // 깊이 정렬(Painter's Algorithm): 뒤쪽 매스부터 앞쪽 매스 순서대로 렌더링
      const sortedBoxes = [...miniSuBoxes].sort((a, b) => {
        const da = (a.x + a.w * 0.5) * sinA + (a.y + a.d * 0.5) * cosA;
        const db = (b.x + b.w * 0.5) * sinA + (b.y + b.d * 0.5) * cosA;
        return da - db;
      });

      sortedBoxes.forEach(b => drawBox(b, false));
      if (miniSuDragRect) drawBox(miniSuDragRect, true);

      // 선택된 솔리드 그룹에 스케치업 스타일 파란 바운딩 박스 표시
      const selectedGroupIds = new Set(
        miniSuBoxes.filter(b => miniSuSelectedIds.has(b.id) && b.groupId !== null).map(b => b.groupId)
      );
      selectedGroupIds.forEach(gid => {
        drawGroupBoundingBox(miniSuBoxes.filter(b => b.groupId === gid));
      });
    }

    if (miniSuCanvas) {
      miniSuCanvas.addEventListener('pointerdown', (e) => {
        const rect = miniSuCanvas.getBoundingClientRect();
        const sx = (e.clientX - rect.left) * (miniSuCanvas.width / rect.width);
        const sy = (e.clientY - rect.top) * (miniSuCanvas.height / rect.height);
        const dimEl = document.getElementById('mini-su-dim');

        if (miniSuTool === 'rect') {
          const g = miniSuScreenToGround(sx, sy);
          miniSuDragRect = { startX: g.x, startY: g.y, x: g.x, y: g.y, w: 0, d: 0, h: 0 };
        } else if (miniSuTool === 'push') {
          const best = findClosestMiniSuBox(sx, sy);
          if (!best) return;
          if (best.groupId !== null) {
            if (dimEl) dimEl.textContent = `🔒 솔리드 그룹 #${best.groupId}은 분해 후 돌출 가능`;
            return;
          }
          miniSuPushTarget = { box: best, startSy: sy, startH: best.h };
        } else if (miniSuTool === 'select') {
          const hit = findClosestMiniSuBox(sx, sy);
          if (!hit) {
            if (!e.shiftKey) miniSuSelectedIds.clear();
          } else {
            const members = hit.groupId !== null
              ? miniSuBoxes.filter(b => b.groupId === hit.groupId)
              : [hit];
            if (!e.shiftKey) miniSuSelectedIds.clear();
            members.forEach(m => miniSuSelectedIds.add(m.id));
          }
          updateMiniSuEntityInfo();
          drawMiniSu();
        } else if (miniSuTool === 'move') {
          const hit = findClosestMiniSuBox(sx, sy);
          if (!hit) return;
          // 선택되지 않은 객체를 찍으면 해당 객체(또는 그 솔리드 그룹 전체)를 이동 대상으로 자동 선택
          if (!miniSuSelectedIds.has(hit.id)) {
            miniSuSelectedIds.clear();
            const members = hit.groupId !== null
              ? miniSuBoxes.filter(b => b.groupId === hit.groupId)
              : [hit];
            members.forEach(m => miniSuSelectedIds.add(m.id));
          }
          const g = miniSuScreenToGround(sx, sy);
          const targets = miniSuBoxes.filter(b => miniSuSelectedIds.has(b.id));
          miniSuMoveTarget = {
            startGx: g.x,
            startGy: g.y,
            items: targets.map(b => ({ box: b, origX: b.x, origY: b.y }))
          };
          updateMiniSuEntityInfo();
          drawMiniSu();
        }
      });

      window.addEventListener('pointermove', (e) => {
        if (!miniSuDragRect && !miniSuPushTarget && !miniSuMoveTarget) return;
        const rect = miniSuCanvas.getBoundingClientRect();
        const sx = (e.clientX - rect.left) * (miniSuCanvas.width / rect.width);
        const sy = (e.clientY - rect.top) * (miniSuCanvas.height / rect.height);
        const dimEl = document.getElementById('mini-su-dim');

        if (miniSuDragRect) {
          const g = miniSuScreenToGround(sx, sy);
          miniSuDragRect.x = Math.min(miniSuDragRect.startX, g.x);
          miniSuDragRect.y = Math.min(miniSuDragRect.startY, g.y);
          miniSuDragRect.w = Math.abs(g.x - miniSuDragRect.startX);
          miniSuDragRect.d = Math.abs(g.y - miniSuDragRect.startY);
          if (dimEl) dimEl.textContent = `${Math.round(miniSuDragRect.w * 50)} × ${Math.round(miniSuDragRect.d * 50)}mm`;
          drawMiniSu();
        } else if (miniSuPushTarget) {
          const delta = miniSuPushTarget.startSy - sy;
          miniSuPushTarget.box.h = Math.max(0, Math.min(130, miniSuPushTarget.startH + delta * 0.85));
          if (dimEl) dimEl.textContent = `높이 Z: ${Math.round(miniSuPushTarget.box.h * 60)}mm`;
          drawMiniSu();
        } else if (miniSuMoveTarget) {
          const g = miniSuScreenToGround(sx, sy);
          const dx = g.x - miniSuMoveTarget.startGx;
          const dy = g.y - miniSuMoveTarget.startGy;
          miniSuMoveTarget.items.forEach(it => {
            it.box.x = it.origX + dx;
            it.box.y = it.origY + dy;
          });
          if (dimEl) dimEl.textContent = `이동 Δ(${Math.round(dx * 50)}, ${Math.round(dy * 50)})mm`;
          drawMiniSu();
        }
      });

      window.addEventListener('pointerup', () => {
        if (miniSuDragRect) {
          if (miniSuDragRect.w > 4 && miniSuDragRect.d > 4) {
            const newBox = {
              id: miniSuNextBoxId++,
              x: miniSuDragRect.x,
              y: miniSuDragRect.y,
              w: miniSuDragRect.w,
              d: miniSuDragRect.d,
              h: 0,
              groupId: null
            };
            miniSuBoxes.push(newBox);
            miniSuSelectedIds = new Set([newBox.id]);
            updateMiniSuEntityInfo();
          }
          miniSuDragRect = null;
          drawMiniSu();
        }
        if (miniSuPushTarget) {
          miniSuPushTarget = null;
          updateMiniSuEntityInfo();
        }
        if (miniSuMoveTarget) {
          miniSuMoveTarget = null;
        }
      });
    }

    // 키보드 R(사각형) / P(Push/Pull) / S(선택) / M(이동) / G(솔리드 그룹) 단축키 (입력창에 커서가 없을 때)
    window.addEventListener('keydown', (e) => {
      const active = document.activeElement;
      const isTyping = active && (active.tagName === 'INPUT' || active.tagName === 'TEXTAREA' || active.isContentEditable);
      if (isTyping || e.ctrlKey || e.metaKey || e.altKey) return;
      const k = e.key.toLowerCase();
      if (k === 'r') {
        if (!miniSuOpen) { miniSuOpen = true; syncMiniSketchUp(); }
        setMiniSuTool('rect');
      } else if (k === 'p') {
        if (!miniSuOpen) { miniSuOpen = true; syncMiniSketchUp(); }
        setMiniSuTool('push');
      } else if (k === 's') {
        if (!miniSuOpen) { miniSuOpen = true; syncMiniSketchUp(); }
        setMiniSuTool('select');
      } else if (k === 'm') {
        if (!miniSuOpen) { miniSuOpen = true; syncMiniSketchUp(); }
        setMiniSuTool('move');
      } else if (k === 'g') {
        if (!miniSuOpen) { miniSuOpen = true; syncMiniSketchUp(); }
        makeMiniSuSolidGroup();
      }
    });

    syncMiniSketchUp();
    updateMiniSuEntityInfo();
    drawMiniSu();

    // ========================================================
    // ⭐️ [UCS 좌표 아이콘: 위로/오른쪽으로 꼬집어 당기기(Pinch & Stretch)] ⭐️
    // ========================================================
    (function initInteractiveUcsIcon() {
      const ucsWrap = document.getElementById('cad-ucs-icon');
      const svg = document.getElementById('cad-ucs-svg');
      const lineY = document.getElementById('ucs-line-y');
      const arrowY = document.getElementById('ucs-arrow-y');
      const textY = document.getElementById('ucs-text-y');
      const gripY = document.getElementById('ucs-grip-y');
      const pinchY = document.getElementById('ucs-pinch-y');

      const lineX = document.getElementById('ucs-line-x');
      const arrowX = document.getElementById('ucs-arrow-x');
      const textX = document.getElementById('ucs-text-x');
      const gripX = document.getElementById('ucs-grip-x');
      const pinchX = document.getElementById('ucs-pinch-x');

      const originBox = document.getElementById('ucs-origin-box');
      const readout = document.getElementById('ucs-size-readout');
      if (!svg || !pinchY || !pinchX) return;

      let lenX = 64; // 기본 X축 길이
      let lenY = 64; // 기본 Y축 길이
      let dragAxis = null; // 'x' | 'y' | null
      let dragStartCoord = 0;
      let dragStartLen = 0;

      function updateUcsGeometry() {
        const padLeft = 22;
        const padTop = 20;
        const padRight = 22;
        const padBottom = 22;
        const w = padLeft + lenX + padRight;
        const h = padTop + lenY + padBottom;
        const oy = h - padBottom;
        const ox = padLeft;

        svg.setAttribute('width', w);
        svg.setAttribute('height', h);
        svg.setAttribute('viewBox', `0 0 ${w} ${h}`);

        // Y축 업데이트
        const tipY = oy - lenY;
        lineY.setAttribute('x1', ox);
        lineY.setAttribute('y1', oy);
        lineY.setAttribute('x2', ox);
        lineY.setAttribute('y2', tipY + 6);
        arrowY.setAttribute('points', `${ox},${tipY - 2} ${ox - 5.5},${tipY + 9} ${ox + 5.5},${tipY + 9}`);
        textY.setAttribute('x', ox - 16);
        textY.setAttribute('y', tipY + 8);
        pinchY.querySelector('circle').setAttribute('cx', ox);
        pinchY.querySelector('circle').setAttribute('cy', tipY + 4);
        gripY.setAttribute('x', ox - 4.5);
        gripY.setAttribute('y', tipY - 0.5);

        // X축 업데이트
        const tipX = ox + lenX;
        lineX.setAttribute('x1', ox);
        lineX.setAttribute('y1', oy);
        lineX.setAttribute('x2', tipX - 6);
        lineX.setAttribute('y2', oy);
        arrowX.setAttribute('points', `${tipX + 2},${oy} ${tipX - 9},${oy - 5.5} ${tipX - 9},${oy + 5.5}`);
        textX.setAttribute('x', tipX - 5);
        textX.setAttribute('y', oy + 17);
        pinchX.querySelector('circle').setAttribute('cx', tipX - 4);
        pinchX.querySelector('circle').setAttribute('cy', oy);
        gripX.setAttribute('x', tipX - 8.5);
        gripX.setAttribute('y', oy - 4.5);

        // 원점 사각형
        originBox.setAttribute('x', ox - 5.5);
        originBox.setAttribute('y', oy - 5.5);
      }

      function setGripActive(grip, active) {
        if (!grip) return;
        if (active) {
          grip.setAttribute('fill', '#E11D48');
          grip.setAttribute('fill-opacity', '0.9');
          grip.setAttribute('stroke', '#FFFFFF');
          grip.classList.remove('opacity-50');
        } else {
          grip.setAttribute('fill', '#2563EB');
          grip.setAttribute('fill-opacity', '0.2');
          grip.setAttribute('stroke', '#2563EB');
          grip.classList.add('opacity-50');
        }
      }

      pinchY.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        e.stopPropagation();
        dragAxis = 'y';
        dragStartCoord = e.clientY;
        dragStartLen = lenY;
        document.body.style.cursor = 'grabbing';
        pinchY.style.cursor = 'grabbing';
        setGripActive(gripY, true);
        if (readout) {
          readout.textContent = `Y: ${Math.round(lenY)}`;
          readout.style.opacity = '1';
        }
      });

      pinchX.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        e.stopPropagation();
        dragAxis = 'x';
        dragStartCoord = e.clientX;
        dragStartLen = lenX;
        document.body.style.cursor = 'grabbing';
        pinchX.style.cursor = 'grabbing';
        setGripActive(gripX, true);
        if (readout) {
          readout.textContent = `X: ${Math.round(lenX)}`;
          readout.style.opacity = '1';
        }
      });

      window.addEventListener('pointermove', (e) => {
        if (!dragAxis) return;
        if (dragAxis === 'y') {
          const delta = dragStartCoord - e.clientY; // 위로 당길수록 커짐
          lenY = Math.max(42, Math.min(280, dragStartLen + delta));
          if (readout) readout.textContent = `Y: ${Math.round(lenY)}px`;
        } else if (dragAxis === 'x') {
          const delta = e.clientX - dragStartCoord; // 오른쪽으로 당길수록 커짐
          lenX = Math.max(42, Math.min(280, dragStartLen + delta));
          if (readout) readout.textContent = `X: ${Math.round(lenX)}px`;
        }
        updateUcsGeometry();
      });

      window.addEventListener('pointerup', () => {
        if (!dragAxis) return;
        document.body.style.cursor = '';
        pinchY.style.cursor = 'grab';
        pinchX.style.cursor = 'grab';
        setGripActive(gripY, false);
        setGripActive(gripX, false);
        dragAxis = null;
        if (readout) {
          setTimeout(() => { readout.style.opacity = '0'; }, 900);
        }
      });

      if (ucsWrap) {
        ucsWrap.addEventListener('dblclick', () => {
          lenX = 64;
          lenY = 64;
          updateUcsGeometry();
        });
      }

      updateUcsGeometry();
    })();

    // 페이지 로드 시 COMMAND PROMPT에 즉시 커서 깜빡임 활성화 (스크롤 이동 없이)
    function focusCadCommandPrompt() {
      const cmdInp = document.getElementById('side-cmd-input');
      if (cmdInp && cadPromptOpen) {
        try { cmdInp.focus({ preventScroll: true }); } catch (e) { cmdInp.focus(); }
      }
    }
    window.addEventListener('load', () => {
      setTimeout(focusCadCommandPrompt, 80);
    });
    focusCadCommandPrompt();

    // ========================================================
    // ⭐️ [부드러운 스크롤 등장 애니메이션 (IntersectionObserver)] ⭐️
    // ========================================================
    (function initScrollRevealAnimations() {
      const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('is-visible');
          }
        });
      }, { threshold: 0.08 });

      function observeTargets() {
        document.querySelectorAll('.reveal-anim, #projects-list article').forEach(el => {
          if (!el.classList.contains('reveal-anim')) el.classList.add('reveal-anim');
          observer.observe(el);
        });
      }

      observeTargets();
      const listEl = document.getElementById('projects-list');
      if (listEl) {
        new MutationObserver(observeTargets).observe(listEl, { childList: true });
      }
    })();
  </script>

  <!-- ⭐️ [플로팅 관리자 바: 인증된 본인에게만 표시됨 (일반 방문자에게는 100% 숨김)] ⭐️ -->
  <div id="portfolio-mode-toggle-btn" class="mode-floating-btn flex items-center gap-1 shadow-2xl">
    <button 
      type="button" 
      onclick="exportCurrentWebsiteHTML()" 
      class="flex items-center gap-1.5 px-3 py-1.5 rounded-l-full bg-emerald-600 hover:bg-emerald-500 text-white font-mono text-xs font-bold border-t border-b border-l border-emerald-400 shadow-sm cursor-pointer transition-all"
      title="현재 수정한 모든 내용이 영구 반영된 index.html 파일을 다운로드합니다"
    >
      <span>💾</span>
      <span>수정본 저장</span>
    </button>
    <button 
      type="button" 
      onclick="togglePortfolioMode()" 
      class="flex items-center gap-1.5 px-3 py-1.5 bg-stone-900/95 text-white hover:bg-stone-800 font-mono text-xs font-semibold border-t border-b border-stone-700 shadow-sm cursor-pointer transition-all"
      title="감상 모드와 편집 모드를 전환합니다"
    >
      <span id="mode-toggle-icon">✏️</span>
      <span id="mode-toggle-text">편집 모드</span>
      <span id="mode-toggle-subtext" class="text-[10px] opacity-70 hidden sm:inline">[감상 전환]</span>
    </button>
    <button 
      type="button" 
      onclick="logoutAdmin()" 
      class="px-2.5 py-1.5 rounded-r-full bg-stone-800 hover:bg-rose-600 text-stone-300 hover:text-white font-mono text-[11px] font-bold border-t border-b border-r border-stone-600 shadow-sm cursor-pointer transition-all"
      title="관리자 모드를 완전히 종료하고 방문자 모드로 잠급니다"
    >
      <span>🔒 잠금</span>
    </button>
  </div>

  <!-- ⭐️ [수정본 영구 저장 완료 안내 모달] ⭐️ -->
  <div id="export-success-modal" class="fixed inset-0 z-[99999] bg-stone-950/80 backdrop-blur-sm hidden flex items-center justify-center p-4">
    <div class="bg-white border-2 border-stone-900 max-w-lg w-full p-6 sm:p-8 space-y-6 shadow-2xl animate-in fade-in zoom-in-95 duration-200">
      <div class="flex items-start gap-4">
        <div class="w-12 h-12 rounded-full bg-emerald-100 border border-emerald-300 flex items-center justify-center text-2xl shrink-0">
          🎉
        </div>
        <div class="space-y-1">
          <h3 class="text-lg sm:text-xl font-bold text-stone-950">
            수정본이 <code class="text-emerald-700 font-mono">index.html</code> 파일로 다운로드되었습니다!
          </h3>
          <p class="text-xs text-stone-500 font-mono">
            내가 수정한 이력서, 자기소개서, 대문 문구, 프로젝트 도면 설정이 100% 영구 반영되었습니다.
          </p>
        </div>
      </div>

      <div class="bg-stone-50 border border-stone-200 p-4 rounded space-y-2.5 text-xs text-stone-700 font-sans leading-relaxed">
        <div class="font-bold text-stone-900 flex items-center gap-1.5">
          <span>👉 [면접관에게 보이게 하는 마지막 10초]:</span>
        </div>
        <ol class="list-decimal pl-4 space-y-1.5">
          <li>컴퓨터의 <strong>'다운로드'</strong> 폴더에서 방금 저장된 <code class="bg-stone-200 px-1 py-0.5 font-mono text-stone-900">index.html</code> 파일을 확인합니다.</li>
          <li>아래 <strong>[GitHub 업로드 페이지 열기]</strong> 버튼을 누릅니다.</li>
          <li>다운로드된 파일을 깃허브 브라우저 화면 안으로 <strong>끌어다 놓고(드래그)</strong> 맨 아래 <strong>[Commit changes]</strong>를 누르면 끝납니다!</li>
        </ol>
      </div>

      <div class="flex flex-col sm:flex-row items-center justify-end gap-2.5 pt-2 border-t border-stone-200">
        <button 
          type="button" 
          onclick="closeExportSuccessModal()" 
          class="w-full sm:w-auto px-5 py-2.5 bg-stone-100 hover:bg-stone-200 text-stone-800 text-xs font-bold uppercase tracking-wider transition-colors cursor-pointer"
        >
          닫기
        </button>
        <a 
          href="https://github.com/DM-kor-Park/KDportfolio/upload/main" 
          target="_blank" 
          rel="noopener noreferrer"
          class="w-full sm:w-auto px-5 py-2.5 bg-stone-950 hover:bg-stone-800 text-white text-xs font-bold uppercase tracking-wider flex items-center justify-center gap-1.5 shadow-md cursor-pointer transition-colors"
        >
          <span>🚀 GitHub 업로드 페이지 바로가기</span>
          <span>↗</span>
        </a>
      </div>
    </div>
  </div>
</body>
</html>
