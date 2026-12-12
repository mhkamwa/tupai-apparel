# tupai-apparel
<!DOCTYPE html>
<html lang="ms" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TUPAI APPAREL — MH01 Premium Polo LUXEBLEND</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Space Grotesk -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            black: '#0A0A0A',
                            charcoal: '#171717',
                            gray: '#737373',
                            light: '#F5F5F5',
                            border: '#E5E5E5',
                            navy: '#1B2A4A',
                            toyyib: '#0066CC',
                            toyyibDark: '#004C99'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom scrollbar for clean editorial look */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f5f5f5;
        }
        ::-webkit-scrollbar-thumb {
            background: #a3a3a3;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #525252;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* Subtle image hover zoom */
        .product-img-wrap img {
            transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .product-card:hover .product-img-wrap img {
            transform: scale(1.04);
        }
    </style>
</head>
<body class="bg-white text-brand-black antialiased selection:bg-brand-black selection:text-white flex flex-col min-h-screen">

    <!-- 1. TOP ANNOUNCEMENT BAR -->
    <div class="bg-brand-black text-white text-[11px] sm:text-xs tracking-wider uppercase py-2.5 px-4 text-center font-medium">
        <span>PENGHANTARAN PERCUMA KE SELURUH MALAYSIA UNTUK PEMBELIAN MELEBIHI RM150 &nbsp;|&nbsp; PEMBAYARAN PANTAS FPX VIA TOYYIBPAY</span>
    </div>

    <!-- 2. STICKY HEADER -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-brand-border">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Left: Settings & Quick Image Upload Trigger -->
                <div class="flex items-center space-x-2">
                    <button type="button" onclick="openToyyibSettings()" class="flex items-center gap-1.5 text-xs font-medium text-neutral-700 hover:text-black bg-neutral-100 hover:bg-neutral-200 px-3 py-2 rounded-full transition" title="Tetapan Kedai, Gambar & ToyyibPay">
                        <i data-lucide="settings" class="w-3.5 h-3.5"></i>
                        <span>Tetapan</span>
                        <span id="api-status-dot" class="w-2 h-2 rounded-full bg-amber-500"></span>
                    </button>
                    <button type="button" onclick="triggerDirectImageUpload('product')" class="flex items-center gap-1.5 text-xs font-medium text-neutral-700 hover:text-black bg-neutral-100 hover:bg-neutral-200 px-3 py-2 rounded-full transition" title="Muat naik gambar produk sebenar">
                        <i data-lucide="image-plus" class="w-3.5 h-3.5"></i>
                        <span class="hidden sm:inline">Tukar Gambar</span>
                    </button>
                </div>

                <!-- Center: Official TUPAI APPAREL Black Transparent Logo -->
                <a href="#produk" class="group flex items-center justify-center py-1" aria-label="TUPAI APPAREL Utama">
                    <img id="header-logo-img"
                         src="watermarked_img_16814205987782764889.png"
                         onerror="handleLogoFallback(this)"
                         alt="Logo Rasmi TUPAI APPAREL"
                         class="h-11 sm:h-14 w-auto object-contain transition-transform duration-300 group-hover:scale-105">
                </a>

                <!-- Right: Live Shopping Bag Button -->
                <div class="flex items-center">
                    <button type="button" onclick="toggleBagDrawer(true)" class="relative flex items-center gap-2 bg-brand-black text-white hover:bg-neutral-800 px-4 py-2.5 rounded-full text-xs sm:text-sm font-medium transition shadow-sm" aria-label="Buka Beg Beli-Belah">
                        <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Beg</span>
                        <span id="bag-count-badge" class="bg-white text-brand-black text-[11px] font-bold px-1.5 py-0.2 rounded-full min-w-[20px] text-center">0</span>
                    </button>
                </div>
            </div>

            <!-- Single-Release Sub-bar -->
            <nav class="flex items-center justify-center py-2.5 border-t border-neutral-100">
                <span class="text-[11px] font-semibold uppercase tracking-[0.22em] text-neutral-500">
                    EDISI PENGENALAN &bull; KOLEKSI TUNGGAL LUXEBLEND
                </span>
            </nav>
        </div>
    </header>

    <!-- 3. SINGLE FLAGSHIP PRODUCT SHOWCASE (ZARA EDITORIAL MINIMALIST STYLE) -->
    <main id="produk" class="flex-grow max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 py-8 sm:py-14">
        <div id="flagship-showcase" class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-14 items-start">
            <!-- Left Column: High-Resolution Studio Image (7 cols) -->
            <div class="lg:col-span-7 space-y-4">
                <div onclick="openImageZoom()" role="button" tabindex="0" onkeydown="if(event.key==='Enter')openImageZoom()" title="Klik untuk zum gambar penuh"
                     class="product-card product-img-wrap group cursor-zoom-in relative rounded-2xl overflow-hidden bg-[#F4F3EF] border border-neutral-200/80 aspect-[4/5] sm:aspect-square shadow-xs">
                    <img id="flagship-main-img"
                         src="GEM_PHOTO_FE5E3360-2C37-4E93-AD12-4C5076A00AF3_L0_001_371554B9-4474-4435-B84F-76C6F3839F24_IMG_2628.jpeg"
                         onerror="handleProductImgFallback(this)"
                         alt="MH01 Premium Polo LUXEBLEND - Navy Blue"
                         class="w-full h-full object-cover object-top block">
                    <div class="absolute top-4 left-4 flex items-center gap-2 pointer-events-none">
                        <span class="bg-brand-black text-white text-[10px] font-bold tracking-[0.18em] uppercase px-3 py-1.5 rounded-full">
                            EDISI TERHAD
                        </span>
                        <span class="bg-white/90 backdrop-blur-xs text-brand-black text-[10px] font-semibold tracking-wider uppercase px-3 py-1.5 rounded-full border border-neutral-200/60">
                            READY STOCK MY
                        </span>
                    </div>
                    <div class="absolute bottom-4 left-4 right-4 flex items-center justify-between gap-2">
                        <button type="button"
                                onclick="event.stopPropagation(); triggerDirectImageUpload('product')"
                                class="bg-brand-black/85 hover:bg-brand-black backdrop-blur-xs text-white text-[11px] font-semibold px-3.5 py-2 rounded-full shadow-sm flex items-center gap-1.5 transition">
                            <i data-lucide="upload" class="w-3.5 h-3.5"></i>
                            <span>Muat Naik Gambar Sebenar</span>
                        </button>
                        <div class="bg-white/90 backdrop-blur-xs text-brand-black text-[11px] font-semibold px-3.5 py-2 rounded-full border border-neutral-200/80 shadow-xs flex items-center gap-1.5 opacity-90 group-hover:opacity-100 transition pointer-events-none">
                            <i data-lucide="zoom-in" class="w-3.5 h-3.5"></i>
                            <span class="hidden sm:inline">Klik untuk Zum</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right Column: Editorial Product Details & Interactive Selector (5 cols) -->
            <div class="lg:col-span-5 lg:sticky lg:top-28 space-y-6">
                <!-- Title & Price -->
                <div class="space-y-2 border-b border-neutral-200 pb-6">
                    <div class="flex items-center justify-between text-[11px] font-semibold uppercase tracking-[0.2em] text-neutral-400">
                        <span>KOD: MH01 &bull; LUXEBLEND SERIES</span>
                        <span class="text-emerald-600 flex items-center gap-1">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Stok Tersedia
                        </span>
                    </div>
                    <h1 class="font-display text-2xl sm:text-4xl font-bold tracking-tight text-brand-black leading-tight">
                        MH01 Premium Polo LUXEBLEND
                    </h1>
                    <div class="flex items-baseline gap-3 pt-1">
                        <span class="font-display text-2xl sm:text-3xl font-bold text-brand-black">RM 39.90</span>
                        <span class="text-xs text-neutral-400">Termasuk SST &bull; Penghantaran Pantas</span>
                    </div>
                </div>

                <!-- Color Option (Single Navy Blue Swatch #1B2A4A) -->
                <div class="space-y-2.5">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-semibold uppercase tracking-wider text-neutral-500">Pilihan Warna</span>
                        <span class="font-bold text-brand-black">Navy Blue</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <button type="button"
                                aria-label="Navy Blue"
                                class="group flex items-center gap-2.5 px-3.5 py-2 rounded-xl border-2 border-brand-black bg-neutral-50 transition">
                            <span class="w-5 h-5 rounded-full border border-black/20 shadow-inner" style="background-color: #1B2A4A;"></span>
                            <span class="text-xs font-semibold text-brand-black">Navy Blue</span>
                        </button>
                    </div>
                </div>

                <!-- Size Selector (XS - 7XL, explicitly excluding 6XL) -->
                <div class="space-y-2.5">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-semibold uppercase tracking-wider text-neutral-500">Pilih Saiz</span>
                        <span id="selected-size-display" class="font-bold text-brand-black">L</span>
                    </div>
                    <div id="flagship-size-grid" class="grid grid-cols-5 gap-2">
                        <!-- Size buttons injected via JS -->
                    </div>
                </div>

                <!-- Quantity & Primary Add to Bag CTA -->
                <div class="space-y-3 pt-2">
                    <div class="flex items-center gap-3">
                        <!-- Quantity Stepper -->
                        <div class="inline-flex items-center border border-neutral-300 rounded-xl bg-white">
                            <button type="button" onclick="adjustFlagshipQty(-1)" class="px-4 py-3.5 text-sm font-bold text-neutral-700 hover:bg-neutral-100 rounded-l-xl transition" aria-label="Kurangkan kuantiti">
                                &minus;
                            </button>
                            <span id="flagship-qty-display" class="px-4 py-3.5 text-sm font-bold text-brand-black min-w-[44px] text-center">1</span>
                            <button type="button" onclick="adjustFlagshipQty(1)" class="px-4 py-3.5 text-sm font-bold text-neutral-700 hover:bg-neutral-100 rounded-r-xl transition" aria-label="Tambah kuantiti">
                                +
                            </button>
                        </div>

                        <!-- Main Add to Bag Button -->
                        <button type="button"
                                onclick="addFlagshipToBag()"
                                id="btn-flagship-add"
                                class="flex-1 bg-brand-black hover:bg-neutral-800 active:scale-[0.99] text-white font-semibold text-xs sm:text-sm tracking-wider uppercase py-4 px-6 rounded-xl shadow-md transition flex items-center justify-center gap-2.5">
                            <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                            <span id="btn-flagship-add-text">ADD TO BAG &mdash; RM 39.90</span>
                        </button>
                    </div>
                </div>

                <!-- Editorial Product Description & Fabric Specs -->
                <div class="border-t border-neutral-200 pt-5 space-y-4 text-xs text-neutral-600 leading-relaxed">
                    <p>
                        Baju polo berkolar potongan kemas moden yang diperbuat daripada fabrik eksklusif <strong>LUXEBLEND</strong> — gabungan kapas halus dan gentian mikro bertekstur lembut yang sejuk, tidak mudah renyuk, serta mengekalkan bentuk kolar sepanjang hari.
                    </p>
                    <ul class="space-y-2 text-neutral-700">
                        <li class="flex items-center gap-2">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-black shrink-0"></i>
                            <span>Fabrik LUXEBLEND bernafas &amp; selesa untuk cuaca Malaysia</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-black shrink-0"></i>
                            <span>Plaket 3 butang kemas dengan kolar berstruktur anti-gulung</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-black shrink-0"></i>
                            <span>Saiz lengkap daripada XS hingga 7XL (Potongan Regular-Tailored)</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </main>

    <!-- 4. FOOTER -->
    <footer class="bg-brand-black text-neutral-400 border-t border-neutral-800 mt-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-neutral-800">
                <div>
                    <div class="mb-3.5">
                        <img id="footer-logo-img"
                             src="watermarked_img_16814205987782764889.png"
                             onerror="handleLogoFallback(this)"
                             alt="Logo Rasmi TUPAI APPAREL"
                             class="h-12 sm:h-14 w-auto object-contain brightness-0 invert">
                    </div>
                    <p class="text-xs leading-relaxed max-w-xs">
                        Jenama pakaian streetwear minimalis tempatan. Dihantar terus dari hab logistik kami di Kuala Lumpur ke seluruh Malaysia.
                    </p>
                </div>
                <div>
                    <h3 class="text-white text-xs font-semibold uppercase tracking-wider mb-3">Maklumat Penghantaran</h3>
                    <ul class="text-xs space-y-2">
                        <li>Semenanjung Malaysia: RM 8.00 (1-3 Hari Bekerja)</li>
                        <li>Sabah, Sarawak &amp; WP Labuan: RM 15.00 (3-5 Hari Bekerja)</li>
                        <li class="text-white font-medium">Percuma untuk pesanan RM150 ke atas</li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-white text-xs font-semibold uppercase tracking-wider mb-3">Gerbang Pembayaran</h3>
                    <div class="inline-flex items-center gap-2 bg-neutral-900 border border-neutral-800 px-3.5 py-2 rounded-xl">
                        <span class="w-2.5 h-2.5 rounded-full bg-blue-500"></span>
                        <span class="text-xs text-white font-semibold">ToyyibPay FPX Online Banking</span>
                    </div>
                    <p class="text-[11px] mt-2 text-neutral-500">Menyokong Maybank2u, CIMB Clicks, Public Bank, RHB, Bank Islam &amp; semua bank utama Malaysia.</p>
                </div>
            </div>
            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-2">
                <p>&copy; 2026 Anwars Studio. Hak Cipta Terpelihara.</p>
                <p>Dibina untuk pengalaman beli-belah pantas di Malaysia.</p>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- SLIDE-OUT SHOPPING BAG DRAWER                                         -->
    <!-- ===================================================================== -->
    <div id="bag-overlay" onclick="toggleBagDrawer(false)" class="fixed inset-0 bg-black/50 backdrop-blur-xs z-40 hidden transition-opacity opacity-0"></div>
    <aside id="bag-drawer" class="fixed top-0 right-0 h-full w-full sm:w-[440px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 ease-out flex flex-col">
        <!-- Drawer Header -->
        <div class="px-6 py-5 border-b border-brand-border flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                <h2 class="font-display text-lg font-bold tracking-tight">Beg Beli-Belah</h2>
                <span id="drawer-item-count" class="text-xs bg-neutral-100 text-neutral-700 font-semibold px-2.5 py-0.5 rounded-full">0 item</span>
            </div>
            <button type="button" onclick="toggleBagDrawer(false)" class="p-2 rounded-full hover:bg-neutral-100 transition" aria-label="Tutup Beg">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- Free Shipping Progress Bar -->
        <div class="bg-neutral-50 px-6 py-3 border-b border-brand-border">
            <p id="free-shipping-text" class="text-xs text-neutral-700 font-medium mb-1.5">
                Tambah <span class="font-bold">RM 150.00</span> lagi untuk penghantaran PERCUMA!
            </p>
            <div class="w-full bg-neutral-200 h-1.5 rounded-full overflow-hidden">
                <div id="free-shipping-bar" class="bg-brand-black h-full transition-all duration-300" style="width: 0%"></div>
            </div>
        </div>

        <!-- Bag Items List -->
        <div id="bag-items-container" class="flex-grow overflow-y-auto px-6 py-4 space-y-4">
            <!-- Empty state or items injected via JS -->
        </div>

        <!-- Drawer Footer / Summary -->
        <div id="bag-footer" class="border-t border-brand-border p-6 bg-white space-y-4 hidden">
            <!-- Region Selector for Shipping Preview -->
            <div class="flex items-center justify-between text-xs">
                <label for="drawer-region" class="text-neutral-600 font-medium">Kawasan Penghantaran:</label>
                <select id="drawer-region" onchange="updateShippingRegion(this.value)" class="bg-neutral-100 border border-neutral-200 rounded-lg px-2.5 py-1.5 font-medium text-brand-black focus:outline-none">
                    <option value="semenanjung">Semenanjung Malaysia (RM 8)</option>
                    <option value="borneo">Sabah, Sarawak &amp; Labuan (RM 15)</option>
                </select>
            </div>

            <div class="space-y-1.5 text-sm">
                <div class="flex justify-between text-neutral-600">
                    <span>Subjumlah</span>
                    <span id="bag-subtotal" class="font-medium text-brand-black">RM 0.00</span>
                </div>
                <div class="flex justify-between text-neutral-600">
                    <span>Kos Penghantaran</span>
                    <span id="bag-shipping" class="font-medium text-brand-black">RM 8.00</span>
                </div>
                <div class="flex justify-between text-base font-bold text-brand-black pt-2 border-t border-neutral-100">
                    <span>Jumlah Keseluruhan</span>
                    <span id="bag-total">RM 0.00</span>
                </div>
            </div>

            <button type="button" onclick="openCheckoutModal()" class="w-full bg-brand-black text-white hover:bg-neutral-800 py-3.5 px-6 rounded-xl font-semibold text-sm tracking-wide flex items-center justify-center gap-2 transition shadow-md">
                <span>Teruskan ke Pembayaran</span>
                <i data-lucide="arrow-right" class="w-4 h-4"></i>
            </button>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- CHECKOUT MODAL (ALAMAT, NO FON, NAMA & RINGKASAN)                     -->
    <!-- ===================================================================== -->
    <div id="checkout-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-black/60 backdrop-blur-xs p-4 sm:p-6">
        <div class="min-h-full flex items-center justify-center">
            <div class="bg-white w-full max-w-4xl rounded-2xl shadow-2xl overflow-hidden border border-neutral-200 my-4">
                <!-- Modal Header -->
                <div class="px-6 py-4 border-b border-brand-border flex items-center justify-between bg-neutral-50">
                    <div class="flex items-center gap-2">
                        <span class="w-7 h-7 rounded-full bg-brand-black text-white text-xs font-bold flex items-center justify-center">1</span>
                        <h2 class="font-display text-lg font-bold">Maklumat Penghantaran &amp; Pesanan</h2>
                    </div>
                    <button type="button" onclick="closeCheckoutModal()" class="p-2 rounded-full hover:bg-neutral-200 transition">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>

                <!-- Modal Body: 2 Columns -->
                <form id="checkout-form" onsubmit="handleCheckoutSubmit(event)" class="grid grid-cols-1 lg:grid-cols-12">
                    <!-- Left Column: Customer Form (7 cols) -->
                    <div class="lg:col-span-7 p-6 sm:p-8 space-y-5 border-b lg:border-b-0 lg:border-r border-brand-border">
                        <div>
                            <h3 class="text-xs font-bold uppercase tracking-wider text-neutral-400 mb-3">Butiran Penerima</h3>
                            <div class="space-y-4">
                                <div>
                                    <label for="cust-name" class="block text-xs font-semibold text-neutral-700 mb-1.5">Nama Penuh <span class="text-red-500">*</span></label>
                                    <input type="text" id="cust-name" required minlength="3" placeholder="Contoh: Ahmad Zulkifli bin Osman"
                                           class="w-full px-4 py-2.5 text-sm border border-neutral-300 rounded-xl focus:outline-none focus:border-brand-black transition">
                                </div>

                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div>
                                        <label for="cust-phone" class="block text-xs font-semibold text-neutral-700 mb-1.5">No. Telefon (WhatsApp) <span class="text-red-500">*</span></label>
                                        <input type="tel" id="cust-phone" required pattern="^[0-9+\-\s]{9,15}$" placeholder="Contoh: 012-3456789"
                                               class="w-full px-4 py-2.5 text-sm border border-neutral-300 rounded-xl focus:outline-none focus:border-brand-black transition">
                                    </div>
                                    <div>
                                        <label for="cust-email" class="block text-xs font-semibold text-neutral-700 mb-1.5">E-mel (Untuk Resit) <span class="text-red-500">*</span></label>
                                        <input type="email" id="cust-email" required placeholder="nama@email.com"
                                               class="w-full px-4 py-2.5 text-sm border border-neutral-300 rounded-xl focus:outline-none focus:border-brand-black transition">
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="pt-2">
                            <h3 class="text-xs font-bold uppercase tracking-wider text-neutral-400 mb-3">Alamat Penghantaran Lengkap</h3>
                            <div class="space-y-4">
                                <div>
                                    <label for="cust-address" class="block text-xs font-semibold text-neutral-700 mb-1.5">Alamat Penghantaran Lengkap <span class="text-red-500">*</span></label>
                                    <textarea id="cust-address" rows="2" required minlength="8" placeholder="Contoh: No. 18, Jalan Setia Perdana U13/25, Setia Alam"
                                              class="w-full px-4 py-2.5 text-sm border border-neutral-300 rounded-xl focus:outline-none focus:border-brand-black transition"></textarea>
                                </div>

                                <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                                    <div>
                                        <label for="cust-postcode" class="block text-xs font-semibold text-neutral-700 mb-1.5">Poskod <span class="text-red-500">*</span></label>
                                        <input type="text" id="cust-postcode" required maxlength="5" pattern="[0-9]{5}" placeholder="40170"
                                               class="w-full px-4 py-2.5 text-sm border border-neutral-300 rounded-xl focus:outline-none focus:border-brand-black transition">
                                    </div>
                                    <div>
                                        <label for="cust-city" class="block text-xs font-semibold text-neutral-700 mb-1.5">Bandar <span class="text-red-500">*</span></label>
                                        <input type="text" id="cust-city" required placeholder="Shah Alam"
                                               class="w-full px-4 py-2.5 text-sm border border-neutral-300 rounded-xl focus:outline-none focus:border-brand-black transition">
                                    </div>
                                    <div class="col-span-2 sm:col-span-1">
                                        <label for="cust-state" class="block text-xs font-semibold text-neutral-700 mb-1.5">Negeri <span class="text-red-500">*</span></label>
                                        <select id="cust-state" required onchange="handleStateChange(this.value)"
                                                class="w-full px-3 py-2.5 text-sm border border-neutral-300 rounded-xl bg-white focus:outline-none focus:border-brand-black transition">
                                            <option value="">Pilih Negeri</option>
                                            <option value="Johor">Johor</option>
                                            <option value="Kedah">Kedah</option>
                                            <option value="Kelantan">Kelantan</option>
                                            <option value="Melaka">Melaka</option>
                                            <option value="Negeri Sembilan">Negeri Sembilan</option>
                                            <option value="Pahang">Pahang</option>
                                            <option value="Perak">Perak</option>
                                            <option value="Perlis">Perlis</option>
                                            <option value="Pulau Pinang">Pulau Pinang</option>
                                            <option value="Sabah">Sabah</option>
                                            <option value="Sarawak">Sarawak</option>
                                            <option value="Selangor" selected>Selangor</option>
                                            <option value="Terengganu">Terengganu</option>
                                            <option value="WP Kuala Lumpur">WP Kuala Lumpur</option>
                                            <option value="WP Labuan">WP Labuan</option>
                                            <option value="WP Putrajaya">WP Putrajaya</option>
                                        </select>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Right Column: Order Summary & ToyyibPay Button (5 cols) -->
                    <div class="lg:col-span-5 p-6 sm:p-8 bg-neutral-50 flex flex-col justify-between">
                        <div>
                            <h3 class="text-xs font-bold uppercase tracking-wider text-neutral-400 mb-4">Ringkasan Pesanan</h3>
                            <div id="checkout-items-list" class="space-y-3 max-h-56 overflow-y-auto pr-1 mb-5">
                                <!-- Checkout items summary injected via JS -->
                            </div>

                            <div class="border-t border-neutral-200 pt-4 space-y-2 text-sm">
                                <div class="flex justify-between text-neutral-600">
                                    <span>Subjumlah Produk</span>
                                    <span id="checkout-subtotal" class="font-medium text-brand-black">RM 0.00</span>
                                </div>
                                <div class="flex justify-between text-neutral-600">
                                    <span id="checkout-shipping-label">Pos (Semenanjung)</span>
                                    <span id="checkout-shipping" class="font-medium text-brand-black">RM 8.00</span>
                                </div>
                                <div class="flex justify-between text-lg font-bold text-brand-black pt-3 border-t border-neutral-200">
                                    <span>Jumlah Bayaran</span>
                                    <span id="checkout-total">RM 0.00</span>
                                </div>
                            </div>
                        </div>

                        <div class="mt-6 space-y-3">
                            <button type="submit" id="btn-pay-toyyibpay" class="w-full bg-[#0066CC] hover:bg-[#004C99] text-white font-semibold py-4 px-5 rounded-xl shadow-lg transition flex items-center justify-center gap-2.5 text-sm tracking-wide uppercase">
                                <i data-lucide="lock" class="w-4 h-4"></i>
                                <span>BAYAR KE TOYYIBPAY</span>
                            </button>
                            <p class="text-[11px] text-center text-neutral-500 leading-normal">
                                Anda akan dibawa ke gerbang pembayaran rasmi <strong>ToyyibPay</strong> untuk melengkapkan transaksi FPX secara selamat.
                            </p>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- TOYYIBPAY FPX PAYMENT GATEWAY SIMULATOR MODAL                         -->
    <!-- ===================================================================== -->
    <div id="toyyibpay-gateway-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-slate-900/75 backdrop-blur-xs p-4">
        <div class="min-h-full flex items-center justify-center">
            <div class="bg-white w-full max-w-md rounded-2xl shadow-2xl overflow-hidden border border-slate-200">
                <!-- ToyyibPay Branded Top Header -->
                <div class="bg-[#0066CC] text-white px-6 py-5 flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 bg-white rounded-xl flex items-center justify-center text-[#0066CC] font-display font-bold text-lg shadow-xs">
                            tP
                        </div>
                        <div>
                            <div class="font-bold text-base tracking-tight leading-none">toyyibPay</div>
                            <div class="text-[11px] text-blue-100 mt-0.5">FPX Online Banking Gateway</div>
                        </div>
                    </div>
                    <span class="bg-blue-800/70 text-[10px] font-mono px-2.5 py-1 rounded-full border border-blue-400/30">
                        BILL: <span id="tp-bill-code">tp892104</span>
                    </span>
                </div>

                <!-- Bill Info Card -->
                <div class="p-6 space-y-5">
                    <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-4 space-y-2.5">
                        <div class="flex justify-between text-xs text-slate-500">
                            <span>Peniaga (Merchant)</span>
                            <span class="font-semibold text-slate-800">TUPAI APPAREL</span>
                        </div>
                        <div class="flex justify-between text-xs text-slate-500">
                            <span>No. Rujukan</span>
                            <span id="tp-ref-no" class="font-mono font-medium text-slate-800">ORD-2026-8812</span>
                        </div>
                        <div class="flex justify-between text-xs text-slate-500">
                            <span>Pembayar</span>
                            <span id="tp-payer-name" class="font-medium text-slate-800 truncate max-w-[180px]">Ahmad Zulkifli</span>
                        </div>
                        <div class="pt-2.5 border-t border-slate-200 flex items-baseline justify-between">
                            <span class="text-xs font-semibold text-slate-600">Jumlah Perlu Dibayar</span>
                            <span id="tp-amount" class="text-xl font-bold text-[#0066CC]">RM 0.00</span>
                        </div>
                    </div>

                    <!-- Bank Selection -->
                    <div>
                        <label for="fpx-bank-select" class="block text-xs font-bold text-slate-700 mb-2">
                            Pilih Bank Perbankan Internet (FPX Individual)
                        </label>
                        <select id="fpx-bank-select" class="w-full px-3.5 py-3 text-sm font-medium border border-slate-300 rounded-xl bg-white text-slate-800 focus:outline-none focus:border-[#0066CC]">
                            <option value="Maybank2u">Maybank2u (Malayan Banking Berhad)</option>
                            <option value="CIMB Clicks">CIMB Clicks (CIMB Bank Berhad)</option>
                            <option value="Public Bank">Public Bank (PBe Online Banking)</option>
                            <option value="RHB">RHB (RHB Now Internet Banking)</option>
                            <option value="Bank Islam">Bank Islam Internet Banking</option>
                            <option value="Hong Leong">Hong Leong Connect</option>
                            <option value="AmBank">AmBank (AmOnline)</option>
                            <option value="BSN">BSN (myBSN Internet Banking)</option>
                        </select>
                    </div>

                    <!-- Demo Notice -->
                    <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 flex items-start gap-2.5 text-[11px] text-amber-800">
                        <i data-lucide="info" class="w-4 h-4 shrink-0 text-amber-600 mt-0.5"></i>
                        <p><strong>Mod Simulasi ToyyibPay:</strong> Pilih hasil ujian di bawah untuk menguji kelulusan atau kegagalan transaksi FPX.</p>
                    </div>

                    <!-- Approve / Decline Test Action Buttons -->
                    <div class="space-y-2.5 pt-1">
                        <button type="button" onclick="processSimulatedFPXPayment(true)" id="btn-confirm-fpx" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2 text-sm">
                            <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                            <span>Luluskan Pembayaran (Approve FPX)</span>
                        </button>
                        <button type="button" onclick="processSimulatedFPXPayment(false)" id="btn-decline-fpx" class="w-full bg-red-50 hover:bg-red-100 text-red-700 font-semibold py-3 rounded-xl border border-red-200 transition flex items-center justify-center gap-2 text-xs">
                            <i data-lucide="x-circle" class="w-4 h-4"></i>
                            <span>Tolak Transaksi (Decline Test)</span>
                        </button>
                        <button type="button" onclick="cancelToyyibGateway()" class="w-full bg-white hover:bg-slate-100 text-slate-500 font-medium py-2 rounded-xl transition text-xs">
                            Batal &amp; Kembali
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- DIGITAL RECEIPT / RESIT PEMBAYARAN MODAL                              -->
    <!-- ===================================================================== -->
    <div id="receipt-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-black/70 backdrop-blur-xs p-4">
        <div class="min-h-full flex items-center justify-center">
            <div class="bg-white w-full max-w-lg rounded-2xl shadow-2xl overflow-hidden border border-neutral-200 my-4">
                <!-- Top Success Banner -->
                <div class="bg-emerald-600 text-white p-6 text-center space-y-2.5">
                    <div class="flex flex-col items-center justify-center gap-2">
                        <div class="bg-white/95 px-4 py-2 rounded-xl shadow-sm">
                            <img id="receipt-logo-img"
                                 src="watermarked_img_16814205987782764889.png"
                                 onerror="handleLogoFallback(this)"
                                 alt="Logo Rasmi TUPAI APPAREL"
                                 class="h-10 sm:h-11 w-auto object-contain">
                        </div>
                        <div class="inline-flex items-center gap-1.5 bg-white/20 px-3 py-1 rounded-full text-xs font-semibold">
                            <i data-lucide="check-circle-2" class="w-4 h-4 text-white"></i>
                            <span>Transaksi Disahkan</span>
                        </div>
                    </div>
                    <h2 class="font-display text-xl font-bold tracking-tight">Pembayaran Berjaya!</h2>
                    <p class="text-xs text-emerald-100">Resit rasmi transaksi FPX melalui ToyyibPay &bull; TUPAI APPAREL</p>
                </div>

                <!-- Receipt Content -->
                <div class="p-6 sm:p-8 space-y-5 text-sm">
                    <div class="flex items-center justify-between border-b border-dashed border-neutral-300 pb-4">
                        <div>
                            <div class="text-[11px] uppercase tracking-wider text-neutral-400 font-semibold">No. Resit / ID Pesanan</div>
                            <div id="rcpt-order-id" class="font-mono font-bold text-base text-brand-black">ORD-2026-0000</div>
                        </div>
                        <div class="text-right">
                            <div class="text-[11px] uppercase tracking-wider text-neutral-400 font-semibold">Tarikh &amp; Masa</div>
                            <div id="rcpt-date" class="text-xs font-medium text-neutral-700">12 Dis 2026, 02:24 AM</div>
                        </div>
                    </div>

                    <!-- Payment Metadata -->
                    <div class="grid grid-cols-2 gap-3 bg-neutral-50 p-4 rounded-xl text-xs">
                        <div>
                            <span class="text-neutral-500 block">Status Pembayaran</span>
                            <span class="font-bold text-emerald-600">BERJAYA (FPX PAID)</span>
                        </div>
                        <div>
                            <span class="text-neutral-500 block">Saluran Bank</span>
                            <span id="rcpt-bank" class="font-semibold text-brand-black">Maybank2u</span>
                        </div>
                        <div>
                            <span class="text-neutral-500 block">Kod Bil ToyyibPay</span>
                            <span id="rcpt-billcode" class="font-mono font-medium text-brand-black">tp892104</span>
                        </div>
                        <div>
                            <span class="text-neutral-500 block">Jumlah Dibayar</span>
                            <span id="rcpt-total" class="font-bold text-brand-black">RM 0.00</span>
                        </div>
                    </div>

                    <!-- Customer Delivery Info -->
                    <div class="space-y-1 text-xs border-b border-neutral-200 pb-4">
                        <div class="text-[11px] uppercase tracking-wider text-neutral-400 font-semibold mb-1">Dihantar Kepada</div>
                        <p id="rcpt-cust-name" class="font-bold text-brand-black text-sm">Nama Pelanggan</p>
                        <p id="rcpt-cust-phone" class="text-neutral-600">012-3456789</p>
                        <p id="rcpt-cust-address" class="text-neutral-600 leading-relaxed">Alamat Lengkap</p>
                    </div>

                    <!-- Purchased Items -->
                    <div>
                        <div class="text-[11px] uppercase tracking-wider text-neutral-400 font-semibold mb-2">Ringkasan Item Dibeli</div>
                        <div id="rcpt-items" class="space-y-2 text-xs max-h-40 overflow-y-auto">
                            <!-- Items injected via JS -->
                        </div>
                    </div>

                    <!-- Action Buttons -->
                    <div class="pt-2 space-y-2.5">
                        <button type="button" onclick="sendOrderViaWhatsApp()" class="w-full bg-[#25D366] hover:bg-[#1EBE5D] text-white font-semibold py-3.5 px-5 rounded-xl shadow-sm transition flex items-center justify-center gap-2 text-sm">
                            <i data-lucide="message-circle" class="w-4 h-4"></i>
                            <span>Hantar Resit ke WhatsApp</span>
                        </button>
                        <button type="button" onclick="closeReceiptAndReset()" class="w-full bg-brand-black hover:bg-neutral-800 text-white font-medium py-3 px-5 rounded-xl transition text-xs">
                            Selesai &amp; Kembali ke Kedai
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- TOYYIBPAY & STORE MEDIA CONFIGURATION MODAL ('TETAPAN')               -->
    <!-- ===================================================================== -->
    <div id="settings-modal" class="fixed inset-0 z-50 hidden overflow-y-auto bg-black/60 backdrop-blur-xs p-4">
        <div class="min-h-full flex items-center justify-center">
            <div class="bg-white w-full max-w-md rounded-2xl shadow-2xl overflow-hidden border border-neutral-200 my-4">
                <div class="px-6 py-4 border-b border-brand-border flex items-center justify-between bg-neutral-50">
                    <div class="flex items-center gap-2">
                        <i data-lucide="sliders-horizontal" class="w-4 h-4 text-[#0066CC]"></i>
                        <h3 class="font-display text-base font-bold">Tetapan Kedai &amp; ToyyibPay</h3>
                    </div>
                    <button type="button" onclick="closeToyyibSettings()" class="p-1.5 rounded-full hover:bg-neutral-200 transition">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <div class="p-6 space-y-5 text-xs max-h-[82vh] overflow-y-auto">
                    <!-- Section A: Store Visuals Upload -->
                    <div class="bg-neutral-50 border border-neutral-200/80 rounded-xl p-4 space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="font-bold text-brand-black uppercase tracking-wider text-[11px]">1. Gambar Produk &amp; Logo Rasmi</span>
                            <button type="button" onclick="resetCustomMedia()" class="text-[11px] text-red-600 hover:underline font-medium">Reset Gambar Asal</button>
                        </div>
                        <p class="text-neutral-600 leading-relaxed">
                            Muat naik fail gambar (`.jpg` / `.png`) terus dari peranti anda atau tampal pautan URL luaran untuk simpanan kekal dalam pelayar.
                        </p>
                        <div class="grid grid-cols-2 gap-2.5">
                            <button type="button" onclick="triggerDirectImageUpload('product')" class="flex items-center justify-center gap-1.5 bg-brand-black hover:bg-neutral-800 text-white font-semibold py-2.5 px-3 rounded-xl transition">
                                <i data-lucide="shirt" class="w-3.5 h-3.5"></i>
                                <span>Muat Naik Baju</span>
                            </button>
                            <button type="button" onclick="triggerDirectImageUpload('logo')" class="flex items-center justify-center gap-1.5 bg-white hover:bg-neutral-100 text-brand-black border border-neutral-300 font-semibold py-2.5 px-3 rounded-xl transition">
                                <i data-lucide="badge-check" class="w-3.5 h-3.5"></i>
                                <span>Muat Naik Logo</span>
                            </button>
                        </div>
                        <div>
                            <label for="custom-product-url" class="block font-semibold text-neutral-700 mb-1">URL Gambar Produk (Pilihan)</label>
                            <input type="url" id="custom-product-url" placeholder="https://contoh.com/polo-mh01.jpg"
                                   class="w-full px-3 py-2 border border-neutral-300 rounded-xl bg-white focus:outline-none focus:border-brand-black">
                        </div>
                        <div>
                            <label for="custom-logo-url" class="block font-semibold text-neutral-700 mb-1">URL Logo Jenama (Pilihan)</label>
                            <input type="url" id="custom-logo-url" placeholder="https://contoh.com/logo-tupai.png"
                                   class="w-full px-3 py-2 border border-neutral-300 rounded-xl bg-white focus:outline-none focus:border-brand-black">
                        </div>
                    </div>

                    <!-- Section B: ToyyibPay API Keys & Seller WhatsApp -->
                    <div class="space-y-3.5">
                        <span class="block font-bold text-brand-black uppercase tracking-wider text-[11px]">2. Integrasi ToyyibPay &amp; WhatsApp</span>
                        <p class="text-neutral-600 leading-relaxed">
                            Masukkan <strong>User Secret Key</strong> dan <strong>Category Code</strong> daripada akaun ToyyibPay anda untuk bil FPX langsung.
                        </p>

                        <div>
                            <label for="tp-secret-key" class="block font-semibold text-neutral-700 mb-1">User Secret Key</label>
                            <input type="password" id="tp-secret-key" placeholder="Contoh: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
                                   class="w-full px-3.5 py-2.5 border border-neutral-300 rounded-xl focus:outline-none focus:border-[#0066CC]">
                        </div>

                        <div>
                            <label for="tp-category-code" class="block font-semibold text-neutral-700 mb-1">Category Code</label>
                            <input type="text" id="tp-category-code" placeholder="Contoh: j0x892ab"
                                   class="w-full px-3.5 py-2.5 border border-neutral-300 rounded-xl focus:outline-none focus:border-[#0066CC]">
                        </div>

                        <div>
                            <label for="tp-env-mode" class="block font-semibold text-neutral-700 mb-1">Persekitaran API ToyyibPay</label>
                            <select id="tp-env-mode" class="w-full px-3.5 py-2.5 border border-neutral-300 rounded-xl bg-white focus:outline-none focus:border-[#0066CC]">
                                <option value="production">Production (toyyibpay.com)</option>
                                <option value="sandbox">Sandbox / Ujian (dev.toyyibpay.com)</option>
                            </select>
                        </div>

                        <div>
                            <label for="seller-whatsapp" class="block font-semibold text-neutral-700 mb-1">No. WhatsApp Penjual (Untuk Terima Resit)</label>
                            <input type="text" id="seller-whatsapp" value="60123456789" placeholder="60123456789"
                                   class="w-full px-3.5 py-2.5 border border-neutral-300 rounded-xl focus:outline-none focus:border-[#0066CC]">
                        </div>
                    </div>

                    <div class="pt-2 flex items-center gap-2.5">
                        <button type="button" onclick="saveToyyibSettings()" class="flex-1 bg-brand-black hover:bg-neutral-800 text-white font-semibold py-3 rounded-xl transition">
                            Simpan Tetapan
                        </button>
                        <button type="button" onclick="clearToyyibSettings()" class="px-4 py-3 bg-neutral-100 hover:bg-neutral-200 text-neutral-700 font-medium rounded-xl transition">
                            Reset API
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Hidden File Input for Direct Image / Logo Upload -->
    <input type="file" id="direct-image-file-input" accept="image/*" class="hidden" onchange="handleDirectImageFileSelected(event)">

    <!-- TOAST NOTIFICATION BANNER -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ===================================================================== -->
    <!-- FULLSCREEN PRODUCT IMAGE ZOOM LIGHTBOX MODAL                          -->
    <!-- ===================================================================== -->
    <div id="image-zoom-modal" onclick="closeImageZoom()" class="fixed inset-0 z-50 hidden bg-black/85 backdrop-blur-sm p-4 sm:p-8 flex items-center justify-center cursor-zoom-out">
        <div onclick="event.stopPropagation()" class="relative max-w-3xl w-full bg-[#F4F3EF] rounded-2xl overflow-hidden shadow-2xl border border-white/15 cursor-default">
            <button type="button" onclick="closeImageZoom()" aria-label="Tutup Zum Gambar"
                    class="absolute top-3.5 right-3.5 z-10 bg-brand-black/85 hover:bg-brand-black text-white p-2.5 rounded-full shadow-md transition">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <img id="zoom-modal-img"
                 src="GEM_PHOTO_FE5E3360-2C37-4E93-AD12-4C5076A00AF3_L0_001_371554B9-4474-4435-B84F-76C6F3839F24_IMG_2628.jpeg"
                 onerror="handleProductImgFallback(this)"
                 alt="Pratonton Penuh MH01 Premium Polo LUXEBLEND"
                 class="w-full max-h-[82vh] object-contain mx-auto block">
            <div class="bg-white px-5 py-3.5 border-t border-neutral-200 flex items-center justify-between text-xs">
                <div>
                    <span class="font-bold text-brand-black">MH01 Premium Polo LUXEBLEND</span>
                    <span class="text-neutral-500 ml-2">&bull; Navy Blue</span>
                </div>
                <span class="font-display font-bold text-sm text-brand-black">RM 39.90</span>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT APPLICATION LOGIC                                          -->
    <!-- ===================================================================== -->
    <script>
        // 1. SINGLE FLAGSHIP PRODUCT DATA (MH01 Premium Polo LUXEBLEND)
        // Sizes strictly from XS to 7XL, excluding 6XL
        const STANDARD_CLOTHING_SIZES = ['XS', 'S', 'M', 'L', 'XL', '2XL', '3XL', '4XL', '5XL', '7XL'];
        const DEFAULT_LOGO_IMAGE = 'watermarked_img_16814205987782764889.png';
        const PRODUCT_IMAGE_PRIMARY = 'GEM_PHOTO_FE5E3360-2C37-4E93-AD12-4C5076A00AF3_L0_001_371554B9-4474-4435-B84F-76C6F3839F24_IMG_2628.jpeg';
        const PRODUCT_IMAGE_BACKUP = 'GEM_PHOTO_FE5E3360-2C37-4E93-AD12-4C5076A00AF3_L0_001_C3AA81F2-E792-4895-94B5-E181F13AC0A8_IMG_2628.jpeg';
        let activeUploadTarget = 'product'; // 'product' | 'logo'

        // Monochrome Leaping Squirrel above 'TUPAI APPAREL' vector fallback (never breaks offline)
        const TUPAI_LOGO_VECTOR_FALLBACK_SVG = 'data:image/svg+xml;utf8,' + encodeURIComponent(`
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 150" width="360" height="150">
                <g fill="#0A0A0A">
                    <!-- Stylized Leaping Squirrel Silhouette -->
                    <path d="M108,58 C88,54 78,38 86,24 C92,14 108,14 118,22 C110,23 105,30 109,37 C115,31 126,28 138,31 C152,34 166,30 180,25 C194,20 212,21 224,28 L232,18 L235,28 L242,21 L243,31 C250,35 253,42 248,47 C242,52 232,50 226,47 L238,57 C240,59 237,63 233,61 L217,51 C206,50 194,52 184,58 L173,70 C170,73 165,70 167,66 L174,54 C162,54 150,58 142,67 L135,72 C131,74 128,70 131,66 L139,55 C128,58 118,60 108,58 Z"/>
                    <!-- Bold Geometric TUPAI Wordmark -->
                    <text x="180" y="114" text-anchor="middle" font-family="'Space Grotesk', 'Inter', sans-serif" font-weight="800" font-size="46" letter-spacing="6">TUPAI</text>
                    <!-- Clean APPAREL Subtitle -->
                    <text x="180" y="138" text-anchor="middle" font-family="'Inter', sans-serif" font-weight="600" font-size="15" letter-spacing="9">APPAREL</text>
                </g>
            </svg>
        `);

        // Realistic Navy Blue Polo Shirt SVG fallback (never breaks even offline)
        const POLO_VECTOR_FALLBACK_SVG = 'data:image/svg+xml;utf8,' + encodeURIComponent(`
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 660" width="600" height="660">
                <defs>
                    <linearGradient id="navyGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" stop-color="#22355C"/>
                        <stop offset="55%" stop-color="#1B2A4A"/>
                        <stop offset="100%" stop-color="#111C33"/>
                    </linearGradient>
                    <linearGradient id="collarGrad" x1="0%" y1="0%" x2="0%" y2="100%">
                        <stop offset="0%" stop-color="#273D69"/>
                        <stop offset="100%" stop-color="#142038"/>
                    </linearGradient>
                </defs>
                <rect width="600" height="660" fill="#F4F3EF"/>
                <g transform="translate(80, 50)">
                    <!-- Main Polo Torso & Sleeves -->
                    <path d="M145,32 L295,32 L418,102 L382,204 L326,182 L326,545 L114,545 L114,182 L58,204 L22,102 Z" fill="url(#navyGrad)" stroke="#0F182B" stroke-width="3.5" stroke-linejoin="round"/>
                    <!-- Sleeve Ribbing Cuffs -->
                    <path d="M58,204 L114,182 L114,195 L63,215 Z" fill="#131F38"/>
                    <path d="M382,204 L326,182 L326,195 L377,215 Z" fill="#131F38"/>
                    <!-- Tailored Polo Collar -->
                    <path d="M158,32 L220,86 L282,32 L264,14 L176,14 Z" fill="url(#collarGrad)" stroke="#0D1526" stroke-width="2.5"/>
                    <path d="M158,32 L204,88 L184,102 L145,42 Z" fill="#1F3154" stroke="#0D1526" stroke-width="2"/>
                    <path d="M282,32 L236,88 L256,102 L295,42 Z" fill="#1F3154" stroke="#0D1526" stroke-width="2"/>
                    <!-- 3-Button Placket -->
                    <rect x="206" y="82" width="28" height="122" rx="4" fill="#172542" stroke="#0D1526" stroke-width="2"/>
                    <circle cx="220" cy="112" r="4.5" fill="#E5E7EB" stroke="#9CA3AF" stroke-width="1"/>
                    <circle cx="220" cy="145" r="4.5" fill="#E5E7EB" stroke="#9CA3AF" stroke-width="1"/>
                    <circle cx="220" cy="178" r="4.5" fill="#E5E7EB" stroke="#9CA3AF" stroke-width="1"/>
                    <!-- Subtle Fabric Seam Highlights -->
                    <line x1="114" y1="182" x2="145" y2="32" stroke="#2B4270" stroke-width="1.5" opacity="0.6"/>
                    <line x1="326" y1="182" x2="295" y2="32" stroke="#2B4270" stroke-width="1.5" opacity="0.6"/>
                    <text x="220" y="590" text-anchor="middle" font-family="'Space Grotesk', sans-serif" font-size="16" font-weight="700" fill="#1B2A4A" letter-spacing="2.5">MH01 PREMIUM POLO LUXEBLEND</text>
                </g>
            </svg>
        `);

        function handleLogoFallback(imgEl) {
            imgEl.onerror = null;
            imgEl.src = TUPAI_LOGO_VECTOR_FALLBACK_SVG;
        }

        function handleProductImgFallback(imgEl) {
            if (!imgEl.dataset.triedBackup) {
                imgEl.dataset.triedBackup = '1';
                imgEl.src = PRODUCT_IMAGE_BACKUP;
            } else {
                imgEl.onerror = null;
                imgEl.src = POLO_VECTOR_FALLBACK_SVG;
            }
        }

        function openImageZoom() {
            const modal = document.getElementById('image-zoom-modal');
            const mainImg = document.getElementById('flagship-main-img');
            const zoomImg = document.getElementById('zoom-modal-img');
            zoomImg.src = mainImg.currentSrc || PRODUCT_IMAGE_PRIMARY;
            modal.classList.remove('hidden');
            lucide.createIcons();
        }

        function closeImageZoom() {
            document.getElementById('image-zoom-modal').classList.add('hidden');
        }

        const FLAGSHIP_PRODUCT = {
            id: 'mh01-polo-luxeblend',
            name: 'MH01 Premium Polo LUXEBLEND',
            price: 39.90,
            color: { name: 'Navy Blue', hex: '#1B2A4A' },
            sizes: STANDARD_CLOTHING_SIZES,
            image: PRODUCT_IMAGE_PRIMARY
        };

        // 2. APPLICATION STATE
        let state = {
            cart: [], // { key, id, name, price, size, color, qty, image }
            shippingRegion: 'semenanjung', // 'semenanjung' (RM8) | 'borneo' (RM15)
            selectedSize: 'L',
            selectedQty: 1,
            toyyibConfig: {
                secretKey: localStorage.getItem('tp_secret_key') || '',
                categoryCode: localStorage.getItem('tp_category_code') || '',
                envMode: localStorage.getItem('tp_env_mode') || 'production',
                sellerWhatsapp: localStorage.getItem('tp_seller_wa') || '60123456789'
            },
            activeOrder: null
        };

        // 3. INITIALIZATION
        document.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            applySavedCustomMedia();
            renderFlagshipSizes();
            updateFlagshipCTA();
            updateCartUI();
            updateApiStatusIndicator();

            // Load saved settings into modal inputs
            document.getElementById('tp-secret-key').value = state.toyyibConfig.secretKey;
            document.getElementById('tp-category-code').value = state.toyyibConfig.categoryCode;
            document.getElementById('tp-env-mode').value = state.toyyibConfig.envMode;
            document.getElementById('seller-whatsapp').value = state.toyyibConfig.sellerWhatsapp;
        });

        // 3B. DIRECT IMAGE & LOGO UPLOAD HANDLERS (SAVED IN LOCALSTORAGE)
        function triggerDirectImageUpload(target) {
            activeUploadTarget = target;
            const input = document.getElementById('direct-image-file-input');
            input.value = '';
            input.click();
        }

        function handleDirectImageFileSelected(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    // Compress & resize cleanly so it fits comfortably in localStorage
                    const maxDim = activeUploadTarget === 'logo' ? 600 : 1200;
                    let width = img.width;
                    let height = img.height;

                    if (width > maxDim || height > maxDim) {
                        if (width > height) {
                            height = Math.round((height * maxDim) / width);
                            width = maxDim;
                        } else {
                            width = Math.round((width * maxDim) / height);
                            height = maxDim;
                        }
                    }

                    const canvas = document.createElement('canvas');
                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);

                    const mime = activeUploadTarget === 'logo' ? 'image/png' : 'image/jpeg';
                    const optimizedDataUrl = canvas.toDataURL(mime, 0.88);

                    try {
                        if (activeUploadTarget === 'logo') {
                            localStorage.setItem('tupai_custom_logo', optimizedDataUrl);
                            applyLogoSource(optimizedDataUrl);
                            showToast('Logo rasmi berjaya dikemas kini!');
                        } else {
                            localStorage.setItem('tupai_custom_product_img', optimizedDataUrl);
                            applyProductImageSource(optimizedDataUrl);
                            showToast('Gambar produk MH01 berjaya dikemas kini!');
                        }
                    } catch (err) {
                        if (activeUploadTarget === 'logo') {
                            applyLogoSource(optimizedDataUrl);
                        } else {
                            applyProductImageSource(optimizedDataUrl);
                        }
                        showToast('Gambar dipaparkan untuk sesi semasa.');
                    }
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function applyProductImageSource(src) {
            FLAGSHIP_PRODUCT.image = src;
            const mainImg = document.getElementById('flagship-main-img');
            const zoomImg = document.getElementById('zoom-modal-img');
            if (mainImg) {
                mainImg.removeAttribute('data-tried-backup');
                mainImg.src = src;
            }
            if (zoomImg) {
                zoomImg.src = src;
            }
            state.cart.forEach(item => {
                if (item.id === FLAGSHIP_PRODUCT.id) item.image = src;
            });
            updateCartUI();
        }

        function applyLogoSource(src) {
            ['header-logo-img', 'footer-logo-img', 'receipt-logo-img'].forEach(id => {
                const el = document.getElementById(id);
                if (el) el.src = src;
            });
        }

        function applySavedCustomMedia() {
            const savedProdImg = localStorage.getItem('tupai_custom_product_img');
            const savedLogo = localStorage.getItem('tupai_custom_logo');
            if (savedProdImg) {
                applyProductImageSource(savedProdImg);
                const urlInput = document.getElementById('custom-product-url');
                if (urlInput && savedProdImg.startsWith('http')) urlInput.value = savedProdImg;
            }
            if (savedLogo) {
                applyLogoSource(savedLogo);
                const logoUrlInput = document.getElementById('custom-logo-url');
                if (logoUrlInput && savedLogo.startsWith('http')) logoUrlInput.value = savedLogo;
            }
        }

        function resetCustomMedia() {
            localStorage.removeItem('tupai_custom_product_img');
            localStorage.removeItem('tupai_custom_logo');
            const urlInput = document.getElementById('custom-product-url');
            const logoUrlInput = document.getElementById('custom-logo-url');
            if (urlInput) urlInput.value = '';
            if (logoUrlInput) logoUrlInput.value = '';
            applyProductImageSource(PRODUCT_IMAGE_PRIMARY);
            applyLogoSource(DEFAULT_LOGO_IMAGE);
            showToast('Gambar produk & logo dikembalikan kepada asal.');
        }

        // 4. RENDER FLAGSHIP SIZE SELECTOR & QUANTITY CONTROLS
        function renderFlagshipSizes() {
            const container = document.getElementById('flagship-size-grid');
            document.getElementById('selected-size-display').textContent = state.selectedSize;

            container.innerHTML = FLAGSHIP_PRODUCT.sizes.map(sz => {
                const isSelected = state.selectedSize === sz;
                return `
                    <button type="button"
                            onclick="selectFlagshipSize('${sz}')"
                            class="py-2.5 px-2 rounded-xl text-xs font-bold border transition ${
                                isSelected
                                    ? 'bg-brand-black text-white border-brand-black shadow-xs'
                                    : 'bg-white text-neutral-700 border-neutral-200 hover:border-neutral-400'
                            }">
                        ${sz}
                    </button>
                `;
            }).join('');
        }

        function selectFlagshipSize(size) {
            state.selectedSize = size;
            renderFlagshipSizes();
        }

        function adjustFlagshipQty(delta) {
            state.selectedQty = Math.max(1, state.selectedQty + delta);
            document.getElementById('flagship-qty-display').textContent = state.selectedQty;
            updateFlagshipCTA();
        }

        function updateFlagshipCTA() {
            const lineTotal = (FLAGSHIP_PRODUCT.price * state.selectedQty).toFixed(2);
            document.getElementById('btn-flagship-add-text').innerHTML = `ADD TO BAG &mdash; RM ${lineTotal}`;
        }

        // 5. SHOPPING BAG LOGIC
        function addFlagshipToBag() {
            const size = state.selectedSize;
            const color = FLAGSHIP_PRODUCT.color.name;
            const qtyToAdd = state.selectedQty;
            const itemKey = `${FLAGSHIP_PRODUCT.id}_${size}_${color}`;

            const existingItem = state.cart.find(item => item.key === itemKey);
            if (existingItem) {
                existingItem.qty += qtyToAdd;
            } else {
                state.cart.push({
                    key: itemKey,
                    id: FLAGSHIP_PRODUCT.id,
                    name: FLAGSHIP_PRODUCT.name,
                    price: FLAGSHIP_PRODUCT.price,
                    size,
                    color,
                    qty: qtyToAdd,
                    image: FLAGSHIP_PRODUCT.image
                });
            }

            // Reset quantity selector back to 1 after adding
            state.selectedQty = 1;
            document.getElementById('flagship-qty-display').textContent = '1';
            updateFlagshipCTA();

            updateCartUI();
            showToast(`Ditambah ke beg: ${FLAGSHIP_PRODUCT.name} (Saiz ${size} x${qtyToAdd})`);
            toggleBagDrawer(true);
        }

        function updateItemQty(key, delta) {
            const idx = state.cart.findIndex(item => item.key === key);
            if (idx === -1) return;

            state.cart[idx].qty += delta;
            if (state.cart[idx].qty <= 0) {
                state.cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function removeCartItem(key) {
            state.cart = state.cart.filter(item => item.key !== key);
            updateCartUI();
        }

        function updateShippingRegion(region) {
            state.shippingRegion = region;
            updateCartUI();
        }

        function calculateTotals() {
            const subtotal = state.cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const baseShipping = state.shippingRegion === 'borneo' ? 15.00 : 8.00;
            const shipping = subtotal === 0 ? 0 : (subtotal >= 150 ? 0 : baseShipping);
            const total = subtotal + shipping;
            return { subtotal, shipping, total };
        }

        function updateCartUI() {
            const totalItems = state.cart.reduce((sum, item) => sum + item.qty, 0);
            document.getElementById('bag-count-badge').textContent = totalItems;
            document.getElementById('drawer-item-count').textContent = `${totalItems} item`;

            const container = document.getElementById('bag-items-container');
            const footer = document.getElementById('bag-footer');
            const { subtotal, shipping, total } = calculateTotals();

            // Free shipping progress bar (Threshold RM150)
            const threshold = 150;
            const pct = Math.min(100, (subtotal / threshold) * 100);
            document.getElementById('free-shipping-bar').style.width = `${pct}%`;

            if (subtotal >= threshold) {
                document.getElementById('free-shipping-text').innerHTML =
                    `<span class="text-emerald-700 font-bold">Tahniah! Anda layak mendapat Penghantaran PERCUMA.</span>`;
            } else {
                const remaining = (threshold - subtotal).toFixed(2);
                document.getElementById('free-shipping-text').innerHTML =
                    `Tambah <span class="font-bold">RM ${remaining}</span> lagi untuk penghantaran PERCUMA!`;
            }

            if (state.cart.length === 0) {
                footer.classList.add('hidden');
                container.innerHTML = `
                    <div class="h-full flex flex-col items-center justify-center text-center py-12 space-y-3">
                        <div class="w-14 h-14 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-400">
                            <i data-lucide="shopping-bag" class="w-6 h-6"></i>
                        </div>
                        <p class="font-display font-bold text-base text-brand-black">Beg anda masih kosong</p>
                        <p class="text-xs text-neutral-500 max-w-xs">Pilih saiz dan klik "ADD TO BAG" untuk memulakan tempahan.</p>
                        <button type="button" onclick="toggleBagDrawer(false)" class="mt-2 bg-brand-black text-white text-xs font-medium px-5 py-2.5 rounded-full">
                            Mula Membeli-Belah
                        </button>
                    </div>
                `;
            } else {
                footer.classList.remove('hidden');
                container.innerHTML = state.cart.map(item => `
                    <div class="flex gap-3.5 pb-4 border-b border-neutral-100">
                        <img src="${item.image}"
                             onerror="handleProductImgFallback(this)"
                             alt="${item.name}"
                             class="w-20 h-24 object-cover object-top rounded-xl bg-[#F4F3EF] border border-neutral-200/70 shrink-0">
                        <div class="flex-grow flex flex-col justify-between">
                            <div>
                                <div class="flex items-start justify-between gap-2">
                                    <h4 class="font-semibold text-xs sm:text-sm text-brand-black leading-snug">${item.name}</h4>
                                    <button type="button" onclick="removeCartItem('${item.key}')" class="text-neutral-400 hover:text-red-500 transition p-0.5" title="Buang item">
                                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                                    </button>
                                </div>
                                <p class="text-[11px] text-neutral-500 mt-0.5">Warna: ${item.color} &bull; Saiz: <strong class="text-neutral-800">${item.size}</strong></p>
                            </div>

                            <div class="flex items-center justify-between mt-2">
                                <div class="inline-flex items-center border border-neutral-200 rounded-lg bg-neutral-50">
                                    <button type="button" onclick="updateItemQty('${item.key}', -1)" class="px-2.5 py-1 text-xs font-bold hover:bg-neutral-200 rounded-l-lg transition">-</button>
                                    <span class="px-2.5 py-1 text-xs font-semibold">${item.qty}</span>
                                    <button type="button" onclick="updateItemQty('${item.key}', 1)" class="px-2.5 py-1 text-xs font-bold hover:bg-neutral-200 rounded-r-lg transition">+</button>
                                </div>
                                <span class="font-bold text-sm text-brand-black">RM ${(item.price * item.qty).toFixed(2)}</span>
                            </div>
                        </div>
                    </div>
                `).join('');

                document.getElementById('bag-subtotal').textContent = `RM ${subtotal.toFixed(2)}`;
                document.getElementById('bag-shipping').textContent = shipping === 0 ? 'PERCUMA' : `RM ${shipping.toFixed(2)}`;
                document.getElementById('bag-total').textContent = `RM ${total.toFixed(2)}`;
            }

            lucide.createIcons();
        }

        function toggleBagDrawer(open) {
            const overlay = document.getElementById('bag-overlay');
            const drawer = document.getElementById('bag-drawer');

            if (open) {
                overlay.classList.remove('hidden');
                setTimeout(() => {
                    overlay.classList.remove('opacity-0');
                    drawer.classList.remove('translate-x-full');
                }, 10);
            } else {
                overlay.classList.add('opacity-0');
                drawer.classList.add('translate-x-full');
                setTimeout(() => {
                    overlay.classList.add('hidden');
                }, 300);
            }
        }

        // 6. CHECKOUT MODAL LOGIC
        function openCheckoutModal() {
            if (state.cart.length === 0) {
                showToast('Sila tambah sekurang-kurangnya 1 item ke dalam beg.');
                return;
            }
            toggleBagDrawer(false);
            handleStateChange(document.getElementById('cust-state').value);
            document.getElementById('checkout-modal').classList.remove('hidden');
        }

        function closeCheckoutModal() {
            document.getElementById('checkout-modal').classList.add('hidden');
        }

        function handleStateChange(selectedState) {
            if (selectedState === 'Sabah' || selectedState === 'Sarawak' || selectedState === 'WP Labuan') {
                state.shippingRegion = 'borneo';
            } else {
                state.shippingRegion = 'semenanjung';
            }
            document.getElementById('drawer-region').value = state.shippingRegion;
            updateCartUI();
            syncCheckoutSummary();
        }

        function syncCheckoutSummary() {
            const { subtotal, shipping, total } = calculateTotals();
            const listEl = document.getElementById('checkout-items-list');

            listEl.innerHTML = state.cart.map(item => `
                <div class="flex items-center justify-between gap-3 text-xs bg-white p-2.5 rounded-xl border border-neutral-200/70">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <img src="${item.image}" onerror="handleProductImgFallback(this)" alt="${item.name}" class="w-11 h-12 rounded-lg object-cover object-top bg-[#F4F3EF] border border-neutral-200/60 shrink-0">
                        <div class="truncate">
                            <p class="font-semibold text-brand-black truncate">${item.name}</p>
                            <p class="text-[11px] text-neutral-500">${item.color} / ${item.size} &times; ${item.qty}</p>
                        </div>
                    </div>
                    <span class="font-bold text-brand-black shrink-0">RM ${(item.price * item.qty).toFixed(2)}</span>
                </div>
            `).join('');

            const regionLabel = state.shippingRegion === 'borneo' ? 'Pos (Sabah, Sarawak & Labuan)' : 'Pos (Semenanjung)';
            document.getElementById('checkout-shipping-label').textContent = regionLabel;
            document.getElementById('checkout-subtotal').textContent = `RM ${subtotal.toFixed(2)}`;
            document.getElementById('checkout-shipping').textContent = shipping === 0 ? 'PERCUMA' : `RM ${shipping.toFixed(2)}`;
            document.getElementById('checkout-total').textContent = `RM ${total.toFixed(2)}`;
        }

        // 7. TOYYIBPAY PAYMENT INTEGRATION (REAL API + SIMULATED FPX GATEWAY)
        async function handleCheckoutSubmit(e) {
            e.preventDefault();

            const name = document.getElementById('cust-name').value.trim();
            const phone = document.getElementById('cust-phone').value.trim();
            const email = document.getElementById('cust-email').value.trim();
            const address = document.getElementById('cust-address').value.trim();
            const postcode = document.getElementById('cust-postcode').value.trim();
            const city = document.getElementById('cust-city').value.trim();
            const negeri = document.getElementById('cust-state').value;

            const { subtotal, shipping, total } = calculateTotals();
            const orderId = 'ORD-' + new Date().getFullYear() + '-' + Math.floor(1000 + Math.random() * 9000);
            const randomBillCode = 'tp' + Math.floor(100000 + Math.random() * 900000);

            state.activeOrder = {
                orderId,
                billCode: randomBillCode,
                date: new Date().toLocaleString('ms-MY', {
                    day: '2-digit', month: 'short', year: 'numeric',
                    hour: '2-digit', minute: '2-digit'
                }),
                customer: {
                    name,
                    phone,
                    email,
                    fullAddress: `${address}, ${postcode} ${city}, ${negeri}`
                },
                items: JSON.parse(JSON.stringify(state.cart)),
                subtotal,
                shipping,
                total,
                bank: ''
            };

            const payBtn = document.getElementById('btn-pay-toyyibpay');
            const originalBtnHtml = payBtn.innerHTML;
            payBtn.disabled = true;
            payBtn.innerHTML = `<span class="animate-spin inline-block w-4 h-4 border-2 border-white border-t-transparent rounded-full"></span><span>Menghubungkan ke ToyyibPay...</span>`;

            const { secretKey, categoryCode, envMode } = state.toyyibConfig;
            const baseDomain = envMode === 'sandbox' ? 'https://dev.toyyibpay.com' : 'https://toyyibpay.com';

            if (secretKey && categoryCode) {
                try {
                    const amountInCents = Math.round(total * 100);
                    const formData = new URLSearchParams();
                    formData.append('userSecretKey', secretKey);
                    formData.append('categoryCode', categoryCode);
                    formData.append('billName', `Pesanan ${orderId}`);
                    formData.append('billDescription', `MH01 Premium Polo LUXEBLEND (${orderId})`);
                    formData.append('billPriceSetting', '1');
                    formData.append('billPayorInfo', '1');
                    formData.append('billAmount', amountInCents.toString());
                    formData.append('billReturnUrl', window.location.href);
                    formData.append('billCallbackUrl', window.location.href);
                    formData.append('billExternalReferenceNo', orderId);
                    formData.append('billTo', name);
                    formData.append('billEmail', email);
                    formData.append('billPhone', phone.replace(/[^0-9]/g, ''));

                    const response = await fetch(`${baseDomain}/index.php/api/createBill`, {
                        method: 'POST',
                        body: formData
                    });

                    const data = await response.json();
                    if (Array.isArray(data) && data[0] && data[0].BillCode) {
                        const liveBillCode = data[0].BillCode;
                        window.location.href = `${baseDomain}/${liveBillCode}`;
                        return;
                    } else {
                        throw new Error('Respons tidak sah daripada ToyyibPay');
                    }
                } catch (err) {
                    showToast('Mod Simulasi FPX diaktifkan (Sambungan terus API disekat CORS pelayar).');
                }
            }

            setTimeout(() => {
                payBtn.disabled = false;
                payBtn.innerHTML = originalBtnHtml;
                closeCheckoutModal();
                openToyyibGatewaySimulator();
            }, 600);
        }

        function openToyyibGatewaySimulator() {
            const ord = state.activeOrder;
            if (!ord) return;

            document.getElementById('tp-bill-code').textContent = ord.billCode;
            document.getElementById('tp-ref-no').textContent = ord.orderId;
            document.getElementById('tp-payer-name').textContent = ord.customer.name;
            document.getElementById('tp-amount').textContent = `RM ${ord.total.toFixed(2)}`;

            document.getElementById('toyyibpay-gateway-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function cancelToyyibGateway() {
            document.getElementById('toyyibpay-gateway-modal').classList.add('hidden');
            showToast('Transaksi ToyyibPay dibatalkan.');
        }

        function processSimulatedFPXPayment(isApproved) {
            const bank = document.getElementById('fpx-bank-select').value;
            const approveBtn = document.getElementById('btn-confirm-fpx');
            const declineBtn = document.getElementById('btn-decline-fpx');
            const origApproveHtml = approveBtn.innerHTML;
            const origDeclineHtml = declineBtn.innerHTML;

            approveBtn.disabled = true;
            declineBtn.disabled = true;

            if (isApproved) {
                approveBtn.innerHTML = `<span class="animate-spin inline-block w-4 h-4 border-2 border-white border-t-transparent rounded-full"></span><span>Mengesahkan dengan ${bank}...</span>`;
            } else {
                declineBtn.innerHTML = `<span class="animate-spin inline-block w-3.5 h-3.5 border-2 border-red-600 border-t-transparent rounded-full"></span><span>Memproses penolakan ${bank}...</span>`;
            }

            setTimeout(() => {
                approveBtn.disabled = false;
                declineBtn.disabled = false;
                approveBtn.innerHTML = origApproveHtml;
                declineBtn.innerHTML = origDeclineHtml;
                document.getElementById('toyyibpay-gateway-modal').classList.add('hidden');

                if (isApproved) {
                    state.activeOrder.bank = bank;
                    showDigitalReceipt();
                } else {
                    showToast(`Transaksi FPX (${bank}) ditolak. Sila cuba semula atau pilih bank lain.`);
                    openCheckoutModal();
                }
            }, 900);
        }

        // 8. DIGITAL RECEIPT & WHATSAPP ORDER DISPATCH
        function showDigitalReceipt() {
            const ord = state.activeOrder;
            if (!ord) return;

            document.getElementById('rcpt-order-id').textContent = ord.orderId;
            document.getElementById('rcpt-date').textContent = ord.date;
            document.getElementById('rcpt-bank').textContent = ord.bank;
            document.getElementById('rcpt-billcode').textContent = ord.billCode;
            document.getElementById('rcpt-total').textContent = `RM ${ord.total.toFixed(2)}`;

            document.getElementById('rcpt-cust-name').textContent = ord.customer.name;
            document.getElementById('rcpt-cust-phone').textContent = ord.customer.phone;
            document.getElementById('rcpt-cust-address').textContent = ord.customer.fullAddress;

            document.getElementById('rcpt-items').innerHTML = ord.items.map(item => `
                <div class="flex justify-between items-center gap-2.5 py-1.5 border-b border-neutral-100 last:border-0">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <img src="${item.image}" onerror="handleProductImgFallback(this)" alt="${item.name}" class="w-9 h-10 rounded-lg object-cover object-top bg-[#F4F3EF] border border-neutral-200/60 shrink-0">
                        <span class="truncate">${item.name} <span class="text-neutral-500">(${item.color}, ${item.size}) x${item.qty}</span></span>
                    </div>
                    <span class="font-semibold shrink-0">RM ${(item.price * item.qty).toFixed(2)}</span>
                </div>
            `).join('');

            // Clear bag after successful payment
            state.cart = [];
            updateCartUI();

            document.getElementById('receipt-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function sendOrderViaWhatsApp() {
            const ord = state.activeOrder;
            if (!ord) return;

            const itemLines = ord.items
                .map(i => `- ${i.name} [${i.color} | Saiz ${i.size}] x${i.qty} = RM ${(i.price * i.qty).toFixed(2)}`)
                .join('%0A');

            const message =
                `*RESIT PEMBAYARAN TUPAI APPAREL*%0A` +
                `--------------------------------%0A` +
                `*No. Resit:* ${ord.orderId}%0A` +
                `*Kod Bil ToyyibPay:* ${ord.billCode} (BERJAYA - ${ord.bank})%0A` +
                `*Jumlah Bayaran:* RM ${ord.total.toFixed(2)}%0A%0A` +
                `*Butiran Penerima:*%0A` +
                `Nama: ${ord.customer.name}%0A` +
                `No. Fon: ${ord.customer.phone}%0A` +
                `Alamat: ${ord.customer.fullAddress}%0A%0A` +
                `*Senarai Item:*%0A${itemLines}`;

            const waNumber = state.toyyibConfig.sellerWhatsapp.replace(/[^0-9]/g, '') || '60123456789';
            window.open(`https://wa.me/${waNumber}?text=${message}`, '_blank');
        }

        function closeReceiptAndReset() {
            document.getElementById('receipt-modal').classList.add('hidden');
            document.getElementById('checkout-form').reset();
            showToast('Terima kasih atas pembelian anda!');
        }

        // 9. TOYYIBPAY & MEDIA SETTINGS MODAL ('TETAPAN')
        function openToyyibSettings() {
            document.getElementById('settings-modal').classList.remove('hidden');
        }

        function closeToyyibSettings() {
            document.getElementById('settings-modal').classList.add('hidden');
        }

        function saveToyyibSettings() {
            const customUrl = document.getElementById('custom-product-url').value.trim();
            if (customUrl) {
                localStorage.setItem('tupai_custom_product_img', customUrl);
                applyProductImageSource(customUrl);
            }

            const customLogoUrl = document.getElementById('custom-logo-url').value.trim();
            if (customLogoUrl) {
                localStorage.setItem('tupai_custom_logo', customLogoUrl);
                applyLogoSource(customLogoUrl);
            }

            const secretKey = document.getElementById('tp-secret-key').value.trim();
            const categoryCode = document.getElementById('tp-category-code').value.trim();
            const envMode = document.getElementById('tp-env-mode').value || 'production';
            const sellerWhatsapp = document.getElementById('seller-whatsapp').value.trim() || '60123456789';

            state.toyyibConfig = { secretKey, categoryCode, envMode, sellerWhatsapp };
            localStorage.setItem('tp_secret_key', secretKey);
            localStorage.setItem('tp_category_code', categoryCode);
            localStorage.setItem('tp_env_mode', envMode);
            localStorage.setItem('tp_seller_wa', sellerWhatsapp);

            updateApiStatusIndicator();
            closeToyyibSettings();
            showToast('Tetapan kedai & ToyyibPay berjaya disimpan.');
        }

        function clearToyyibSettings() {
            document.getElementById('tp-secret-key').value = '';
            document.getElementById('tp-category-code').value = '';
            document.getElementById('tp-env-mode').value = 'production';
            state.toyyibConfig.secretKey = '';
            state.toyyibConfig.categoryCode = '';
            state.toyyibConfig.envMode = 'production';
            localStorage.removeItem('tp_secret_key');
            localStorage.removeItem('tp_category_code');
            localStorage.removeItem('tp_env_mode');
            updateApiStatusIndicator();
            showToast('Kunci API direset. Mod Simulasi FPX aktif.');
        }

        function updateApiStatusIndicator() {
            const dot = document.getElementById('api-status-dot');
            if (state.toyyibConfig.secretKey && state.toyyibConfig.categoryCode) {
                dot.classList.remove('bg-amber-500');
                dot.classList.add('bg-emerald-500');
            } else {
                dot.classList.remove('bg-emerald-500');
                dot.classList.add('bg-amber-500');
            }
        }

        // 10. NON-INTRUSIVE TOAST NOTIFICATION
        function showToast(text) {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            toast.className = 'bg-brand-black text-white text-xs font-medium px-4 py-3 rounded-xl shadow-lg border border-neutral-800 flex items-center gap-2 transition-all duration-300 transform translate-y-2 opacity-0';
            toast.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400"></span><span>${text}</span>`;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }
    </script>
</body>
</html>
