<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#059669">
    <title>🛒 ថវិកាគ្រឿងទេស & ម្ហូប | Grocery & Food Fund (KHR ៛)</title>
    
    <!-- Google Fonts: Noto Sans Khmer & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Khmer:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans Khmer"', '"Inter"', 'system-ui', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        /* Mobile-first utilities and iOS safe-area support */
        body {
            font-family: 'Noto Sans Khmer', 'Inter', system-ui, -apple-system, sans-serif;
            -webkit-tap-highlight-color: transparent;
            min-height: 100dvh;
            padding-bottom: calc(5.25rem + env(safe-area-inset-bottom));
        }
        .safe-top {
            padding-top: max(1rem, env(safe-area-inset-top));
        }
        .safe-bottom {
            padding-bottom: max(0.5rem, env(safe-area-inset-bottom));
        }
        /* Hide scrollbar on horizontal filter pills */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        @keyframes pulse-ring {
            0% { transform: scale(0.95); opacity: 0.8; }
            70% { transform: scale(1.15); opacity: 0; }
            100% { transform: scale(0.95); opacity: 0; }
        }
        .mic-pulse::before {
            content: '';
            position: absolute;
            inset: -6px;
            border-radius: 9999px;
            background-color: rgba(239, 68, 68, 0.35);
            animation: pulse-ring 1.5s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 antialiased selection:bg-emerald-200 selection:text-emerald-900">

    <!-- Main Mobile Container -->
    <div class="max-w-lg mx-auto min-h-[100dvh] bg-slate-50 shadow-sm relative">
        
        <!-- Sticky Top Header -->
        <header class="sticky top-0 z-30 bg-gradient-to-r from-emerald-600 via-emerald-600 to-teal-600 text-white px-4 pb-4 safe-top shadow-md rounded-b-2xl">
            <div class="flex items-center justify-between gap-2">
                <div>
                    <h1 class="text-lg sm:text-xl font-bold tracking-tight leading-snug">🛒 ថវិកាគ្រឿងទេស & ម្ហូប</h1>
                    <p class="text-xs text-emerald-100 font-medium">Grocery & Food Fund (KHR ៛)</p>
                </div>
                <button onclick="openMembersModal()" id="headerBadgeBtn" class="flex items-center gap-1.5 bg-white/15 hover:bg-white/25 active:scale-95 transition px-3 py-1.5 rounded-full text-xs font-semibold backdrop-blur-sm border border-white/20">
                    <span id="tgHeaderDot" class="w-2 h-2 rounded-full bg-amber-300"></span>
                    <span>Telegram 👥 <span id="memberCountKhmer">៤/៥</span></span>
                </button>
            </div>

            <!-- Single-Row Balance Summary Card (3 Compact Columns) -->
            <div class="mt-3.5 bg-white text-slate-800 rounded-2xl p-3 shadow-lg border border-emerald-50 grid grid-cols-3 divide-x divide-slate-100">
                <!-- Fund -->
                <div class="px-1.5 text-center">
                    <div class="text-[11px] font-semibold text-slate-500 truncate">លុយរួម (Fund)</div>
                    <div id="totalFundDisplay" class="text-sm sm:text-base font-extrabold text-emerald-600 mt-0.5 truncate">០ ៛</div>
                </div>
                <!-- Spent -->
                <div class="px-1.5 text-center">
                    <div class="text-[11px] font-semibold text-slate-500 truncate">ចំណាយ (Spent)</div>
                    <div id="totalSpentDisplay" class="text-sm sm:text-base font-extrabold text-rose-600 mt-0.5 truncate">០ ៛</div>
                </div>
                <!-- Left -->
                <div class="px-1.5 text-center">
                    <div class="text-[11px] font-semibold text-slate-500 truncate">ប្រាក់សល់ (Left)</div>
                    <div id="totalLeftDisplay" class="text-sm sm:text-base font-extrabold text-indigo-600 mt-0.5 truncate">០ ៛</div>
                </div>
            </div>
        </header>

        <!-- ==================== TAB 1: HOME (ទំព័រដើម) ==================== -->
        <main id="tab-home" class="p-4 space-y-4">
            
            <!-- Quick Action Bar -->
            <div class="grid grid-cols-2 gap-2.5">
                <button onclick="openVoiceModal()" class="flex items-center justify-center gap-2 bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 active:scale-[0.98] text-white font-semibold text-xs sm:text-sm py-3 px-3 rounded-2xl shadow-sm transition">
                    <span>🎙️ និយាយបញ្ចូល (Voice AI)</span>
                </button>
                <button onclick="syncTelegramUpdates(true)" id="quickSyncBtn" class="flex items-center justify-center gap-2 bg-white hover:bg-sky-50 active:scale-[0.98] text-sky-700 border border-sky-200 font-semibold text-xs sm:text-sm py-3 px-3 rounded-2xl shadow-sm transition">
                    <span id="quickSyncIcon">🔄</span>
                    <span>Sync TG</span>
                </button>
            </div>

            <!-- New Entry Card -->
            <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
                <h2 class="text-sm sm:text-base font-bold text-slate-800 mb-3 flex items-center gap-1.5">
                    <span>➕ បញ្ចូលទឹកប្រាក់ ឬ ចំណាយថ្មី</span>
                    <span class="text-xs font-medium text-slate-400">New Entry</span>
                </h2>

                <form id="entryForm" onsubmit="handleFormSubmit(event)" class="space-y-3.5">
                    <!-- Type Selector -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1.5">ប្រភេទ (Type)</label>
                        <div class="grid grid-cols-2 gap-2">
                            <label class="cursor-pointer">
                                <input type="radio" name="txType" value="expense" class="peer sr-only" checked>
                                <div class="text-center py-2.5 px-2 rounded-xl border border-slate-200 bg-slate-50 text-slate-600 font-semibold text-xs sm:text-sm peer-checked:bg-rose-50 peer-checked:border-rose-500 peer-checked:text-rose-700 transition">
                                    🛒 ចំណាយ (Expense)
                                </div>
                            </label>
                            <label class="cursor-pointer">
                                <input type="radio" name="txType" value="fund" class="peer sr-only">
                                <div class="text-center py-2.5 px-2 rounded-xl border border-slate-200 bg-slate-50 text-slate-600 font-semibold text-xs sm:text-sm peer-checked:bg-emerald-50 peer-checked:border-emerald-500 peer-checked:text-emerald-700 transition">
                                    📥 ដាក់លុយរួម (Fund)
                                </div>
                            </label>
                        </div>
                    </div>

                    <!-- Member Dropdown -->
                    <div>
                        <div class="flex items-center justify-between mb-1">
                            <label for="entryMember" class="block text-xs font-semibold text-slate-600">សមាជិក (Member)</label>
                            <button type="button" onclick="openMembersModal()" class="text-[11px] font-semibold text-emerald-600 hover:underline">កែឈ្មោះសមាជិក</button>
                        </div>
                        <select id="entryMember" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2.5 text-sm font-medium text-slate-800 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none transition">
                            <!-- Populated dynamically -->
                        </select>
                    </div>

                    <!-- Description -->
                    <div>
                        <label for="descInput" class="block text-xs font-semibold text-slate-600 mb-1">បរិយាយ / ទំនិញ (Description)</label>
                        <input type="text" id="descInput" placeholder="ឧ. ទិញសាច់គោ បន្លែ ឬ ដាក់លុយប្រចាំខែ..." class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2.5 text-sm text-slate-800 placeholder-slate-400 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none transition">
                    </div>

                    <!-- Amount KHR -->
                    <div>
                        <label for="amountInput" class="block text-xs font-semibold text-slate-600 mb-1">ទឹកប្រាក់ជាលុយរៀល (Amount KHR)</label>
                        <div class="relative">
                            <input type="text" inputmode="numeric" id="amountInput" placeholder="0" required class="w-full rounded-xl border border-slate-300 bg-white pl-3 pr-10 py-2.5 text-base font-bold text-slate-900 placeholder-slate-400 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none transition">
                            <span class="absolute inset-y-0 right-3.5 flex items-center text-sm font-bold text-slate-500">៛</span>
                        </div>
                        <!-- Quick-Amount Preset Pills -->
                        <div class="grid grid-cols-4 gap-1.5 mt-2">
                            <button type="button" onclick="setQuickAmount(5000)" class="py-1.5 px-1 rounded-lg bg-slate-100 hover:bg-emerald-50 hover:text-emerald-700 hover:border-emerald-200 border border-slate-200 text-xs font-semibold text-slate-700 active:scale-95 transition">5,000៛</button>
                            <button type="button" onclick="setQuickAmount(10000)" class="py-1.5 px-1 rounded-lg bg-slate-100 hover:bg-emerald-50 hover:text-emerald-700 hover:border-emerald-200 border border-slate-200 text-xs font-semibold text-slate-700 active:scale-95 transition">10,000៛</button>
                            <button type="button" onclick="setQuickAmount(20000)" class="py-1.5 px-1 rounded-lg bg-slate-100 hover:bg-emerald-50 hover:text-emerald-700 hover:border-emerald-200 border border-slate-200 text-xs font-semibold text-slate-700 active:scale-95 transition">20,000៛</button>
                            <button type="button" onclick="setQuickAmount(50000)" class="py-1.5 px-1 rounded-lg bg-slate-100 hover:bg-emerald-50 hover:text-emerald-700 hover:border-emerald-200 border border-slate-200 text-xs font-semibold text-slate-700 active:scale-95 transition">50,000៛</button>
                        </div>
                    </div>

                    <!-- Save Button -->
                    <button type="submit" id="saveTxBtn" class="w-full bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] disabled:opacity-60 text-white font-bold text-sm py-3 px-4 rounded-xl shadow-md shadow-emerald-600/20 transition flex items-center justify-center gap-2">
                        <span>💾 រក្សាទុក (Save Transaction)</span>
                    </button>
                </form>
            </section>

            <!-- Recent Transactions Card -->
            <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
                <div class="flex items-center justify-between mb-3">
                    <h2 class="text-sm sm:text-base font-bold text-slate-800">📋 ប្រតិបត្តិការថ្មីៗ (Recent)</h2>
                    <button onclick="switchTab('history')" class="text-xs font-bold text-emerald-600 hover:text-emerald-700 py-1 px-2 rounded-lg hover:bg-emerald-50 transition">
                        មើលទាំងអស់ →
                    </button>
                </div>
                <div id="recentTransactionsList" class="space-y-2.5">
                    <!-- Populated dynamically -->
                </div>
            </section>
        </main>

        <!-- ==================== TAB 2: HISTORY (ប្រវត្តិ) ==================== -->
        <main id="tab-history" class="hidden p-4 space-y-4">
            <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
                <div class="flex items-center justify-between gap-2 mb-3">
                    <h2 class="text-sm sm:text-base font-bold text-slate-800">📋 ប្រវត្តិប្រតិបត្តិការទាំងអស់</h2>
                    <div class="flex items-center gap-1.5">
                        <button onclick="exportCSV()" class="bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 text-xs font-bold px-2.5 py-1.5 rounded-xl active:scale-95 transition">
                            📥 CSV
                        </button>
                        <button onclick="confirmClearAll()" class="bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold px-2.5 py-1.5 rounded-xl active:scale-95 transition">
                            🗑️ លុប
                        </button>
                    </div>
                </div>

                <!-- Filter Pills -->
                <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-2 mb-3 border-b border-slate-100">
                    <button onclick="setHistoryFilter('all')" id="filter-all" class="filter-pill px-3 py-1.5 rounded-full text-xs font-bold bg-slate-800 text-white whitespace-nowrap transition">
                        ទាំងអស់ (All)
                    </button>
                    <button onclick="setHistoryFilter('fund')" id="filter-fund" class="filter-pill px-3 py-1.5 rounded-full text-xs font-bold bg-slate-100 text-slate-600 hover:bg-slate-200 whitespace-nowrap transition">
                        📥 លុយរួម
                    </button>
                    <button onclick="setHistoryFilter('expense')" id="filter-expense" class="filter-pill px-3 py-1.5 rounded-full text-xs font-bold bg-slate-100 text-slate-600 hover:bg-slate-200 whitespace-nowrap transition">
                        🛒 ចំណាយ
                    </button>
                </div>

                <!-- Full History List -->
                <div id="allTransactionsList" class="space-y-2.5">
                    <!-- Populated dynamically -->
                </div>
            </section>
        </main>

        <!-- ==================== TAB 3: TELEGRAM BOT SETUP ==================== -->
        <main id="tab-telegram" class="hidden p-4 space-y-4">
            <!-- Connection Card -->
            <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80 space-y-3.5">
                <div class="flex items-start justify-between gap-2">
                    <div class="flex items-center gap-2.5">
                        <div class="w-10 h-10 rounded-2xl bg-sky-100 text-sky-600 flex items-center justify-center text-xl font-bold shrink-0">
                            ✈️
                        </div>
                        <div>
                            <h2 class="text-sm sm:text-base font-bold text-slate-800">ភ្ជាប់ជាមួយ Telegram Bot</h2>
                            <p class="text-xs text-slate-500">Real-time Two-Way Bot Sync</p>
                        </div>
                    </div>
                    <span id="tgStatusBadge" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800 whitespace-nowrap">
                        មិនទាន់ភ្ជាប់
                    </span>
                </div>

                <!-- Bot Token -->
                <div>
                    <label for="tgTokenInput" class="block text-xs font-semibold text-slate-700 mb-1">1. Telegram Bot Token (ពី @BotFather)</label>
                    <input type="text" id="tgTokenInput" placeholder="123456789:ABCdefGHIjklMNOpqrsTUVwxyz" class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3 py-2.5 text-xs font-mono text-slate-800 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 outline-none transition">
                </div>

                <!-- Chat ID & Auto Detect -->
                <div>
                    <label for="tgChatIdInput" class="block text-xs font-semibold text-slate-700 mb-1">2. Chat ID / Group ID</label>
                    <div class="flex flex-col sm:flex-row gap-2">
                        <input type="text" id="tgChatIdInput" placeholder="-1001234567890" class="flex-1 rounded-xl border border-slate-300 bg-slate-50 px-3 py-2.5 text-xs font-mono text-slate-800 focus:bg-white focus:border-sky-500 focus:ring-2 focus:ring-sky-200 outline-none transition">
                        <button type="button" onclick="autoDetectChatId()" id="detectChatBtn" class="bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 font-bold text-xs px-3 py-2.5 rounded-xl active:scale-95 transition whitespace-nowrap">
                            🔍 ស្វែងរក Chat ID ស្វ័យប្រវត្តិ
                        </button>
                    </div>
                </div>

                <!-- Checkboxes -->
                <div class="space-y-2.5 pt-1">
                    <label class="flex items-start gap-2.5 cursor-pointer select-none">
                        <input type="checkbox" id="tgAutoSendCheck" class="mt-0.5 w-4 h-4 rounded text-sky-600 focus:ring-sky-500 border-slate-300" checked>
                        <span class="text-xs font-medium text-slate-700 leading-relaxed">📤 ផ្ញើសារជូនដំណឹងទៅ Telegram ពេលកត់ត្រាថ្មី</span>
                    </label>
                    <label class="flex items-start gap-2.5 cursor-pointer select-none">
                        <input type="checkbox" id="tgAutoSyncCheck" onchange="toggleAutoSyncInterval()" class="mt-0.5 w-4 h-4 rounded text-sky-600 focus:ring-sky-500 border-slate-300">
                        <span class="text-xs font-medium text-slate-700 leading-relaxed">🔄 ទាញទិន្នន័យស្វ័យប្រវត្តិរៀងរាល់ ១០ វិនាទី (Auto-Sync)</span>
                    </label>
                </div>

                <!-- Save & Summary Buttons -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1">
                    <button type="button" onclick="saveTelegramSettings()" class="bg-sky-600 hover:bg-sky-700 active:scale-[0.98] text-white font-bold text-xs py-2.5 px-3 rounded-xl shadow-sm transition">
                        💾 រក្សាទុកការភ្ជាប់
                    </button>
                    <button type="button" id="sendReportBtn" onclick="sendTelegramSummaryReport()" class="bg-emerald-600 hover:bg-emerald-700 active:scale-[0.98] disabled:opacity-60 text-white font-bold text-xs py-2.5 px-3 rounded-xl shadow-sm transition">
                        📊 ផ្ញើរបាយការណ៍សរុប
                    </button>
                </div>
            </section>

            <!-- Sync Messages Box -->
            <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80 space-y-3">
                <div class="flex items-center justify-between">
                    <h3 class="text-sm font-bold text-slate-800">📥 ទាញទិន្នន័យពី Telegram (Sync Messages)</h3>
                    <span id="lastSyncLabel" class="text-[11px] font-medium text-slate-400">មិនទាន់ Sync</span>
                </div>

                <button type="button" id="fetchUpdatesBtn" onclick="syncTelegramUpdates(true)" class="w-full bg-slate-800 hover:bg-slate-900 active:scale-[0.99] disabled:opacity-60 text-white font-bold text-xs py-2.5 px-3 rounded-xl transition">
                    🔄 ទាញសារថ្មីពី Telegram ឥឡូវនេះ (Fetch Updates)
                </button>

                <!-- Format Guide -->
                <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3 text-xs text-slate-600 space-y-1">
                    <div class="font-bold text-slate-700">📝 ទម្រង់សារដែលអាចផ្ញើចូល Telegram Bot:</div>
                    <div>• ដាក់លុយរួម៖ <code class="bg-white px-1.5 py-0.5 rounded border text-emerald-700 font-semibold">+ 50000 ដាក់លុយរួម</code> ឬ <code class="bg-white px-1.5 py-0.5 rounded border text-emerald-700 font-semibold">ដាក់លុយ 50000</code></div>
                    <div>• កត់ចំណាយ៖ <code class="bg-white px-1.5 py-0.5 rounded border text-rose-700 font-semibold">- 15000 ទិញសាច់គោ</code> ឬ <code class="bg-white px-1.5 py-0.5 rounded border text-rose-700 font-semibold">ទិញ 15000 បន្លែ</code></div>
                    <div>• មើលសមតុល្យ៖ <code class="bg-white px-1.5 py-0.5 rounded border text-sky-700 font-semibold">/report</code> ឬ <code class="bg-white px-1.5 py-0.5 rounded border text-sky-700 font-semibold">របាយការណ៍</code></div>
                </div>
            </section>

            <!-- Sync Messages Box -->
            <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80 space-y-3">
                <div class="flex items-center justify-between">
                    <h3 class="text-sm font-bold text-slate-800">📥 ទាញទិន្នន័យពី Telegram (Sync Messages)</h3>
                    <span id="lastSyncLabel" class="text-[11px] font-medium text-slate-400">មិនទាន់ Sync</span>
                </div>

                <button type="button" onclick="syncTelegramUpdates(true)" class="w-full bg-slate-800 hover:bg-slate-900 active:scale-[0.99] text-white font-bold text-xs py-2.5 px-3 rounded-xl transition">
                    🔄 ទាញសារថ្មីពី Telegram ឥឡូវនេះ (Fetch Updates)
                </button>

                <!-- Format Guide -->
                <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3 text-xs text-slate-600 space-y-1">
                    <div class="font-bold text-slate-700">📝 ទម្រង់សារដែលអាចផ្ញើចូល Telegram Bot:</div>
                    <div>• ដាក់លុយរួម៖ <code class="bg-white px-1.5 py-0.5 rounded border text-emerald-700 font-semibold">+ 50000 ដាក់លុយរួម</code> ឬ <code class="bg-white px-1.5 py-0.5 rounded border text-emerald-700 font-semibold">ដាក់លុយ 50000</code></div>
                    <div>• កត់ចំណាយ៖ <code class="bg-white px-1.5 py-0.5 rounded border text-rose-700 font-semibold">- 15000 ទិញសាច់គោ</code> ឬ <code class="bg-white px-1.5 py-0.5 rounded border text-rose-700 font-semibold">ទិញ 15000 បន្លែ</code></div>
                </div>

                <!-- Test Command -->
                <div class="pt-1">
                    <label class="block text-xs font-bold text-slate-700 mb-1.5">🧪 សាកល្បងផ្ញើសារដូចក្នុង Telegram (Test Command):</label>
                    <div class="flex gap-2">
                        <input type="text" id="testCmdInput" placeholder="ឧ. - 15000 ទិញសាច់គោ" class="flex-1 rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs text-slate-800 focus:border-sky-500 outline-none">
                        <button type="button" onclick="runTestCommand()" class="bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white font-bold text-xs px-3.5 py-2 rounded-xl transition">
                            សាកល្បង
                        </button>
                    </div>
                </div>
            </section>

            <!-- Setup Guide -->
            <section class="bg-amber-50/70 rounded-2xl p-4 border border-amber-200/80 space-y-2 text-xs text-slate-700">
                <h3 class="text-sm font-bold text-amber-900">📖 របៀបបង្កើត និងភ្ជាប់ (Setup Guide)</h3>
                <p class="leading-relaxed"><span class="font-bold text-amber-900">ជំហានទី ១៖</span> បើក Telegram ស្វែងរក <span class="font-mono font-bold text-sky-700">@BotFather</span> រួចវាយ <code class="bg-white px-1.5 py-0.5 rounded border">/newbot</code> ដើម្បីបង្កើត Bot និងចម្លង Bot Token មកដាក់ខាងលើ។</p>
                <p class="leading-relaxed"><span class="font-bold text-amber-900">ជំហានទី ២៖</span> ចូលទៅកាន់ Bot របស់អ្នក (ឬបញ្ចូល Bot ទៅក្នុង Group ៤-៥ នាក់) រួចផ្ញើសារអ្វីមួយ (ឧ. Hello)។</p>
                <p class="leading-relaxed"><span class="font-bold text-amber-900">ជំហានទី ៣៖</span> ចុចប៊ូតុង <span class="font-bold">"🔍 ស្វែងរក Chat ID ស្វ័យប្រវត្តិ"</span> ខាងលើ រួចចុច <span class="font-bold">"រក្សាទុកការភ្ជាប់"</span> ជាការស្រេច!</p>
            </section>
        </main>

        <!-- ==================== Bottom Navigation Bar (4 Tabs) ==================== -->
        <nav class="fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 safe-bottom">
            <div class="max-w-lg mx-auto grid grid-cols-4 h-14">
                <button onclick="switchTab('home')" id="nav-home" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-emerald-600 font-bold text-[11px] transition">
                    <span class="text-lg leading-none">🏠</span>
                    <span>ទំព័រដើម</span>
                </button>
                <button onclick="switchTab('history')" id="nav-history" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-slate-500 hover:text-slate-800 font-medium text-[11px] transition">
                    <span class="text-lg leading-none">📋</span>
                    <span>ប្រវត្តិ</span>
                </button>
                <button onclick="switchTab('telegram')" id="nav-telegram" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-slate-500 hover:text-slate-800 font-medium text-[11px] transition">
                    <span class="text-lg leading-none">✈️</span>
                    <span>Telegram</span>
                </button>
                <button onclick="openMembersModal()" id="nav-members" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-slate-500 hover:text-slate-800 font-medium text-[11px] transition">
                    <span class="text-lg leading-none">👥</span>
                    <span>សមាជិក</span>
                </button>
            </div>
        </nav>
    </div>

    <!-- ==================== MODAL 1: VOICE AI ==================== -->
    <div id="voiceModal" onclick="if(event.target===this) closeVoiceModal()" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-3 sm:p-4">
        <div class="bg-white w-full max-w-md rounded-3xl p-5 shadow-2xl space-y-4 animate-fade-in">
            <div class="flex flex-col items-center text-center">
                <button type="button" onclick="toggleSpeechRecognition()" id="micCircleBtn" class="relative w-16 h-16 rounded-full bg-rose-500 text-white flex items-center justify-center text-3xl shadow-lg shadow-rose-500/30 active:scale-95 transition">
                    🎙️
                </button>
                <h3 class="text-base font-bold text-slate-800 mt-3">និយាយបញ្ចូលទិន្នន័យ (Voice AI)</h3>
                <p id="voiceStatusText" class="text-xs text-slate-500 mt-1">ចុចលើរូបមេក្រូដើម្បីនិយាយ ឬវាយអក្សរខាងក្រោម</p>
            </div>

            <div class="bg-indigo-50/70 border border-indigo-100 rounded-2xl p-3 text-center text-xs text-indigo-900">
                ឧទាហរណ៍៖ <span class="font-bold">"ទិញសាច់គោ ២៥០០០ រៀល"</span> ឬ <span class="font-bold">"ដាក់លុយរួម ៥០០០០"</span>
            </div>

            <!-- Live Transcript / Manual Fallback Input -->
            <div>
                <label class="block text-[11px] font-semibold text-slate-500 mb-1">អត្ថបទដែលស្ដាប់បាន (អាចកែសម្រួលបាន):</label>
                <textarea id="voiceTranscriptInput" rows="2" oninput="previewVoiceParse()" placeholder="និយាយ ឬ សរសេរនៅទីនេះ..." class="w-full rounded-xl border border-slate-300 p-2.5 text-sm text-slate-800 focus:border-indigo-500 outline-none"></textarea>
            </div>

            <!-- Live Parsed Preview -->
            <div id="voiceParsedPreview" class="hidden bg-slate-50 border border-slate-200 rounded-xl p-2.5 text-xs flex items-center justify-between gap-2">
                <div class="flex items-center gap-1.5 min-w-0">
                    <span id="voicePreviewType" class="font-bold text-rose-600 shrink-0">🛒 ចំណាយ</span>
                    <span id="voicePreviewMember" class="bg-slate-200/80 text-slate-700 px-1.5 py-0.5 rounded text-[10px] font-semibold shrink-0"></span>
                    <span id="voicePreviewDesc" class="text-slate-600 truncate">-</span>
                </div>
                <span id="voicePreviewAmount" class="font-extrabold text-slate-900 shrink-0">0 ៛</span>
            </div>

            <div class="grid grid-cols-2 gap-2.5 pt-1">
                <button type="button" onclick="closeVoiceModal()" class="py-2.5 px-4 rounded-xl border border-slate-300 bg-white text-slate-700 font-bold text-xs hover:bg-slate-50 active:scale-95 transition">
                    បោះបង់
                </button>
                <button type="button" onclick="confirmVoiceTransaction()" class="py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs shadow-sm active:scale-95 transition">
                    ✅ កត់ត្រា
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL 2: MEMBERS (សមាជិកក្រុម) ==================== -->
    <div id="membersModal" onclick="if(event.target===this) closeMembersModal()" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-3 sm:p-4">
        <div class="bg-white w-full max-w-md rounded-3xl p-5 shadow-2xl max-h-[88dvh] flex flex-col">
            <div class="flex items-start justify-between gap-2 pb-3 border-b border-slate-100">
                <div>
                    <h3 class="text-base font-bold text-slate-800">👥 សមាជិកក្រុម (៤-៥ នាក់)</h3>
                    <p class="text-xs text-slate-500">កែឈ្មោះសមាជិក និងមើលសមតុល្យម្នាក់ៗ</p>
                </div>
                <button type="button" onclick="closeMembersModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold text-sm flex items-center justify-center transition">
                    ✕
                </button>
            </div>

            <!-- Scrollable Members List -->
            <div id="membersListContainer" class="py-3 space-y-2.5 overflow-y-auto flex-1">
                <!-- Populated dynamically -->
            </div>

            <!-- Add Member Input -->
            <div class="pt-3 border-t border-slate-100 space-y-2.5">
                <div class="flex gap-2">
                    <input type="text" id="newMemberNameInput" placeholder="បញ្ចូលឈ្មោះសមាជិកថ្មី..." class="flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-emerald-500 outline-none">
                    <button type="button" onclick="addMember()" class="bg-emerald-600 hover:bg-emerald-700 active:scale-95 text-white font-bold text-xs px-3.5 py-2 rounded-xl whitespace-nowrap transition">
                        ➕ បន្ថែម
                    </button>
                </div>
                <button type="button" onclick="closeMembersModal()" class="w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs transition">
                    ✅ យល់ព្រម (OK)
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL 3: CUSTOM ALERT / CONFIRM ==================== -->
    <div id="dialogModal" onclick="if(event.target===this) closeDialog()" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-xs rounded-3xl p-5 shadow-2xl text-center space-y-3.5">
            <div id="dialogIcon" class="text-3xl">✅</div>
            <h3 id="dialogTitle" class="text-base font-bold text-slate-800">ជោគជ័យ</h3>
            <p id="dialogMessage" class="text-xs text-slate-600 leading-relaxed"></p>
            <div id="dialogButtons" class="flex gap-2 pt-1">
                <button type="button" onclick="closeDialog()" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs transition">
                    យល់ព្រម (OK)
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT APPLICATION LOGIC ==================== -->
    <script>
        // --- Storage Keys ---
        const STORAGE_KEYS = {
            TRANSACTIONS: 'khr_food_fund_tx_v1',
            MEMBERS: 'khr_food_fund_members_v1',
            TG_CONFIG: 'khr_food_fund_tg_v1'
        };

        // --- Default State ---
        const DEFAULT_MEMBERS = [
            { id: 'm1', name: 'សមាជិក ១ (Member 1)' },
            { id: 'm2', name: 'សមាជិក ២ (Member 2)' },
            { id: 'm3', name: 'សមាជិក ៣ (Member 3)' },
            { id: 'm4', name: 'សមាជិក ៤ (Member 4)' }
        ];

        let state = {
            transactions: [],
            members: [],
            historyFilter: 'all',
            tg: {
                token: '',
                chatId: '',
                autoSend: true,
                autoSync: false,
                lastUpdateId: 0,
                lastSyncTime: null
            }
        };

        let autoSyncTimer = null;
        let recognition = null;
        let isRecording = false;
        let isSyncing = false;
        let isSubmitting = false;

        // --- Khmer & Number Formatting Helpers ---
        const KHMER_DIGITS = ['០', '១', '២', '៣', '៤', '៥', '៦', '៧', '៨', '៩'];

        function toKhmerDigits(num) {
            return String(num).replace(/\d/g, d => KHMER_DIGITS[Number(d)]);
        }

        function normalizeDigits(str) {
            if (!str) return '';
            return String(str).replace(/[០-៩]/g, d => KHMER_DIGITS.indexOf(d));
        }

        function formatKHR(amount, useKhmerZero = false) {
            const num = Math.round(Number(amount) || 0);
            if (num === 0 && useKhmerZero) return '០ ៛';
            return num.toLocaleString('en-US') + ' ៛';
        }

        function escapeHTML(str) {
            if (str === null || str === undefined) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        // Safe JSON parser for corrupted localStorage recovery
        function safeLoadJSON(key, fallback) {
            try {
                const raw = localStorage.getItem(key);
                if (!raw) return fallback;
                const parsed = JSON.parse(raw);
                return parsed !== null && parsed !== undefined ? parsed : fallback;
            } catch (e) {
                console.warn(`Resetting corrupted storage key: ${key}`, e);
                try { localStorage.removeItem(key); } catch (_) {}
                return fallback;
            }
        }

        // --- Initialization ---
        function initApp() {
            const savedMembers = safeLoadJSON(STORAGE_KEYS.MEMBERS, null);
            state.members = (Array.isArray(savedMembers) && savedMembers.length > 0)
                ? savedMembers.filter(m => m && m.name)
                : [...DEFAULT_MEMBERS];
            if (state.members.length === 0) state.members = [...DEFAULT_MEMBERS];

            const savedTx = safeLoadJSON(STORAGE_KEYS.TRANSACTIONS, []);
            state.transactions = Array.isArray(savedTx) ? savedTx : [];

            const savedTg = safeLoadJSON(STORAGE_KEYS.TG_CONFIG, null);
            if (savedTg && typeof savedTg === 'object') {
                state.tg = { ...state.tg, ...savedTg };
            }

            // Populate Telegram inputs
            document.getElementById('tgTokenInput').value = state.tg.token || '';
            document.getElementById('tgChatIdInput').value = state.tg.chatId || '';
            document.getElementById('tgAutoSendCheck').checked = state.tg.autoSend !== false;
            document.getElementById('tgAutoSyncCheck').checked = Boolean(state.tg.autoSync);
            if (state.tg.lastSyncTime) {
                document.getElementById('lastSyncLabel').textContent = 'Sync ចុងក្រោយ៖ ' + state.tg.lastSyncTime;
            }

            // Format amount input dynamically as user types
            const amountInput = document.getElementById('amountInput');
            amountInput.addEventListener('input', (e) => {
                const normalized = normalizeDigits(e.target.value).replace(/[^\d]/g, '');
                e.target.value = normalized ? Number(normalized).toLocaleString('en-US') : '';
            });

            renderAll();
            updateTelegramUIStatus();
            setupAutoSync();
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEYS.TRANSACTIONS, JSON.stringify(state.transactions));
                localStorage.setItem(STORAGE_KEYS.MEMBERS, JSON.stringify(state.members));
                localStorage.setItem(STORAGE_KEYS.TG_CONFIG, JSON.stringify(state.tg));
            } catch (e) {
                console.error('Failed to persist state to localStorage:', e);
            }
        }

        // --- Render Functions ---
        function renderAll() {
            renderBalances();
            renderMemberDropdown();
            renderRecentTransactions();
            renderHistoryTransactions();
            updateHeaderMemberBadge();
        }

        function updateHeaderMemberBadge() {
            const count = state.members.length;
            const target = Math.max(5, count);
            document.getElementById('memberCountKhmer').textContent = `${toKhmerDigits(count)}/${toKhmerDigits(target)}`;
        }

        function renderBalances() {
            let totalFund = 0;
            let totalSpent = 0;

            state.transactions.forEach(tx => {
                if (tx.type === 'fund') totalFund += Number(tx.amount) || 0;
                else totalSpent += Number(tx.amount) || 0;
            });

            const totalLeft = totalFund - totalSpent;

            document.getElementById('totalFundDisplay').textContent = formatKHR(totalFund, true);
            document.getElementById('totalSpentDisplay').textContent = formatKHR(totalSpent, true);
            
            const leftEl = document.getElementById('totalLeftDisplay');
            leftEl.textContent = formatKHR(totalLeft, true);
            leftEl.className = `text-sm sm:text-base font-extrabold mt-0.5 truncate ${totalLeft < 0 ? 'text-rose-600' : 'text-indigo-600'}`;
        }

        function renderMemberDropdown() {
            const select = document.getElementById('entryMember');
            if (!select) return;
            const currentVal = select.value;
            select.innerHTML = state.members.map(m => 
                `<option value="${escapeHTML(m.name)}">${escapeHTML(m.name)}</option>`
            ).join('');
            if (currentVal && state.members.some(m => m.name === currentVal)) {
                select.value = currentVal;
            }
        }

        function createTransactionCardHTML(tx, allowDelete = false) {
            const isFund = tx.type === 'fund';
            const badgeBg = isFund ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800';
            const icon = isFund ? '📥' : '🛒';
            const amountColor = isFund ? 'text-emerald-600' : 'text-rose-600';
            const sign = isFund ? '+' : '-';
            const sourceBadge = tx.source === 'telegram' ? '<span class="text-[10px] bg-sky-100 text-sky-700 px-1.5 py-0.5 rounded font-semibold">TG</span>' : '';

            return `
                <div class="flex items-center justify-between gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200/70">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <div class="w-9 h-9 rounded-xl ${badgeBg} flex items-center justify-center text-base shrink-0">
                            ${icon}
                        </div>
                        <div class="min-w-0">
                            <div class="text-xs sm:text-sm font-bold text-slate-800 truncate">
                                ${escapeHTML(tx.description || (isFund ? 'ដាក់លុយរួម' : 'ចំណាយទូទៅ'))}
                            </div>
                            <div class="flex items-center gap-1.5 text-[11px] text-slate-500 mt-0.5 flex-wrap">
                                <span class="font-semibold text-slate-700">${escapeHTML(tx.member)}</span>
                                <span>•</span>
                                <span>${escapeHTML(tx.dateStr)}</span>
                                ${sourceBadge}
                            </div>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <span class="text-xs sm:text-sm font-extrabold ${amountColor}">
                            ${sign}${formatKHR(tx.amount)}
                        </span>
                        ${allowDelete ? `
                            <button onclick="deleteTransaction('${tx.id}')" class="w-7 h-7 rounded-lg bg-white hover:bg-rose-50 text-slate-400 hover:text-rose-600 border border-slate-200 flex items-center justify-center text-xs transition" title="លុប">
                                ✕
                            </button>
                        ` : ''}
                    </div>
                </div>
            `;
        }

        function renderRecentTransactions() {
            const container = document.getElementById('recentTransactionsList');
            const recent = state.transactions.slice(0, 5);
            if (recent.length === 0) {
                container.innerHTML = `<div class="text-center py-6 text-xs text-slate-400">មិនទាន់មានប្រតិបត្តិការនៅឡើយទេ</div>`;
                return;
            }
            container.innerHTML = recent.map(tx => createTransactionCardHTML(tx, false)).join('');
        }

        function renderHistoryTransactions() {
            const container = document.getElementById('allTransactionsList');
            const filtered = state.transactions.filter(tx => {
                if (state.historyFilter === 'all') return true;
                return tx.type === state.historyFilter;
            });

            if (filtered.length === 0) {
                container.innerHTML = `<div class="text-center py-8 text-xs text-slate-400">មិនមានទិន្នន័យត្រូវបង្ហាញទេ</div>`;
                return;
            }
            container.innerHTML = filtered.map(tx => createTransactionCardHTML(tx, true)).join('');
        }

        // --- Navigation & Tabs ---
        function switchTab(tabName) {
            ['home', 'history', 'telegram'].forEach(t => {
                document.getElementById(`tab-${t}`).classList.toggle('hidden', t !== tabName);
                const navBtn = document.getElementById(`nav-${t}`);
                if (t === tabName) {
                    navBtn.classList.remove('text-slate-500', 'font-medium');
                    navBtn.classList.add('text-emerald-600', 'font-bold');
                } else {
                    navBtn.classList.remove('text-emerald-600', 'font-bold');
                    navBtn.classList.add('text-slate-500', 'font-medium');
                }
            });
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function setHistoryFilter(filter) {
            state.historyFilter = filter;
            ['all', 'fund', 'expense'].forEach(f => {
                const btn = document.getElementById(`filter-${f}`);
                if (f === filter) {
                    btn.className = 'filter-pill px-3 py-1.5 rounded-full text-xs font-bold bg-slate-800 text-white whitespace-nowrap transition';
                } else {
                    btn.className = 'filter-pill px-3 py-1.5 rounded-full text-xs font-bold bg-slate-100 text-slate-600 hover:bg-slate-200 whitespace-nowrap transition';
                }
            });
            renderHistoryTransactions();
        }

        // --- Form & Transactions ---
        function setQuickAmount(val) {
            document.getElementById('amountInput').value = Number(val).toLocaleString('en-US');
        }

        function formatNowKhmer() {
            const now = new Date();
            const d = String(now.getDate()).padStart(2, '0');
            const m = String(now.getMonth() + 1).padStart(2, '0');
            const hh = String(now.getHours()).padStart(2, '0');
            const mm = String(now.getMinutes()).padStart(2, '0');
            return `${d}/${m} ${hh}:${mm}`;
        }

        async function handleFormSubmit(e) {
            e.preventDefault();
            if (isSubmitting) return;

            const type = document.querySelector('input[name="txType"]:checked').value;
            const memberSelect = document.getElementById('entryMember');
            const member = memberSelect.value || (state.members[0]?.name || 'សមាជិក');
            const desc = document.getElementById('descInput').value.trim();
            const rawAmount = normalizeDigits(document.getElementById('amountInput').value).replace(/[^\d]/g, '');
            const amount = Number(rawAmount);

            if (!amount || amount <= 0) {
                showDialog('⚠️', 'សូមបញ្ចូលទឹកប្រាក់', 'សូមបញ្ចូលចំនួនទឹកប្រាក់ជាលុយរៀលឱ្យបានត្រឹមត្រូវ។');
                return;
            }

            isSubmitting = true;
            const saveBtn = document.getElementById('saveTxBtn');
            if (saveBtn) saveBtn.disabled = true;

            try {
                await addTransaction({
                    type,
                    member,
                    description: desc || (type === 'fund' ? 'ដាក់លុយរួម' : 'ទិញគ្រឿងទេស/ម្ហូប'),
                    amount,
                    source: 'app'
                });

                document.getElementById('descInput').value = '';
                document.getElementById('amountInput').value = '';
                // Preserve selected member in dropdown
                if (state.members.some(m => m.name === member)) {
                    memberSelect.value = member;
                }
            } finally {
                isSubmitting = false;
                if (saveBtn) saveBtn.disabled = false;
            }
        }

        async function addTransaction({ type, member, description, amount, source = 'app', skipTgNotify = false }) {
            const tx = {
                id: 'tx_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
                type,
                member,
                description,
                amount: Number(amount),
                dateStr: formatNowKhmer(),
                timestamp: Date.now(),
                source
            };

            state.transactions.unshift(tx);
            saveState();
            renderAll();

            // Send notification to Telegram using HTML parse_mode (escaped safely for '&', '<', '>')
            if (!skipTgNotify && state.tg.autoSend && state.tg.token && state.tg.chatId) {
                const isFund = type === 'fund';
                const totalFund = state.transactions.filter(t => t.type === 'fund').reduce((s, t) => s + t.amount, 0);
                const totalSpent = state.transactions.filter(t => t.type !== 'fund').reduce((s, t) => s + t.amount, 0);
                const left = totalFund - totalSpent;

                const msg = [
                    isFund ? '📥 <b>ដាក់លុយរួមថ្មី (New Fund)</b>' : '🛒 <b>កត់ត្រាចំណាយថ្មី (New Expense)</b>',
                    `👤 សមាជិក៖ <b>${escapeHTML(member)}</b>`,
                    `📝 បរិយាយ៖ ${escapeHTML(description)}`,
                    `💰 ទឹកប្រាក់៖ <b>${isFund ? '+' : '-'}${escapeHTML(formatKHR(amount))}</b>`,
                    `━━━━━━━━━━━━━━`,
                    `💵 ប្រាក់សល់សរុប៖ <b>${escapeHTML(formatKHR(left))}</b>`
                ].join('\n');

                await sendTelegramMessage(msg);
            }
        }

        function deleteTransaction(id) {
            state.transactions = state.transactions.filter(t => t.id !== id);
            saveState();
            renderAll();
        }

        function confirmClearAll() {
            if (state.transactions.length === 0) return;
            showDialog(
                '🗑️',
                'លុបប្រវត្តិទាំងអស់?',
                'តើអ្នកពិតជាចង់លុបទិន្នន័យប្រតិបត្តិការទាំងអស់មែនទេ? សកម្មភាពនេះមិនអាចត្រឡប់វិញបានទេ។',
                true,
                () => {
                    state.transactions = [];
                    saveState();
                    renderAll();
                }
            );
        }

        // --- CSV Export (UTF-8 BOM for Khmer Excel compatibility) ---
        function exportCSV() {
            if (state.transactions.length === 0) {
                showDialog('ℹ️', 'គ្មានទិន្នន័យ', 'មិនទាន់មានប្រតិបត្តិការសម្រាប់ទាញយក CSV នៅឡើយទេ។');
                return;
            }
            const headers = ['កាលបរិច្ឆេទ (Date)', 'ប្រភេទ (Type)', 'សមាជិក (Member)', 'បរិយាយ (Description)', 'ទឹកប្រាក់ KHR (Amount)', 'ប្រភព (Source)'];
            const rows = state.transactions.map(tx => [
                `"${tx.dateStr}"`,
                `"${tx.type === 'fund' ? 'ដាក់លុយរួម (Fund)' : 'ចំណាយ (Expense)'}"`,
                `"${tx.member.replace(/"/g, '""')}"`,
                `"${tx.description.replace(/"/g, '""')}"`,
                tx.type === 'fund' ? tx.amount : -tx.amount,
                `"${tx.source || 'app'}"`
            ].join(','));

            const csvContent = '\uFEFF' + [headers.join(','), ...rows].join('\n');
            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `grocery-food-fund-${new Date().toISOString().slice(0, 10)}.csv`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        // --- Smart Khmer/English Text Parser (for Telegram & Voice AI) ---
        const KHMER_WORD_NUMBERS = [
            { pattern: /(មួយរយពាន់|១រយពាន់|ដប់ម៉ឺន|១០ម៉ឺន)/g, value: 100000 },
            { pattern: /(ប្រាំបួនម៉ឺន|៩ម៉ឺន)/g, value: 90000 },
            { pattern: /(ប្រាំបីម៉ឺន|៨ម៉ឺន)/g, value: 80000 },
            { pattern: /(ប្រាំពីរម៉ឺន|៧ម៉ឺន)/g, value: 70000 },
            { pattern: /(ប្រាំមួយម៉ឺន|៦ម៉ឺន)/g, value: 60000 },
            { pattern: /(ប្រាំម៉ឺន|៥ម៉ឺន|ហាសិបពាន់|៥០ពាន់)/g, value: 50000 },
            { pattern: /(បួនម៉ឺន|៤ម៉ឺន|សែសិបពាន់|៤០ពាន់)/g, value: 40000 },
            { pattern: /(បីម៉ឺន|៣ម៉ឺន|សាមសិបពាន់|៣០ពាន់)/g, value: 30000 },
            { pattern: /(ម្ភៃប្រាំពាន់|២៥ពាន់)/g, value: 25000 },
            { pattern: /(ពីរម៉ឺន|២ម៉ឺន|ម្ភៃពាន់|២០ពាន់)/g, value: 20000 },
            { pattern: /(ដប់ប្រាំពាន់|១៥ពាន់)/g, value: 15000 },
            { pattern: /(មួយម៉ឺន|១ម៉ឺន|ដប់ពាន់|១០ពាន់)/g, value: 10000 },
            { pattern: /(ប្រាំពាន់|៥ពាន់)/g, value: 5000 },
            { pattern: /(បួនពាន់|៤ពាន់)/g, value: 4000 },
            { pattern: /(បីពាន់|៣ពាន់)/g, value: 3000 },
            { pattern: /(ពីរពាន់|២ពាន់)/g, value: 2000 },
            { pattern: /(មួយពាន់|១ពាន់)/g, value: 1000 }
        ];

        function parseNaturalCommand(rawText) {
            if (!rawText || !rawText.trim()) return null;
            let text = normalizeDigits(rawText.trim());

            // 1. Convert spoken Khmer number words into numeric tokens
            for (const entry of KHMER_WORD_NUMBERS) {
                text = text.replace(entry.pattern, ` ${entry.value} `);
            }

            // 2. Support shorthand 'k' (e.g., 25k -> 25000, 15.5k -> 15500)
            text = text.replace(/(\d+(?:\.\d+)?)\s*k\b/gi, (_, numStr) => {
                return String(Math.round(parseFloat(numStr) * 1000));
            });

            // 3. Extract first numeric amount (supports commas/spaces inside numbers like 25,000 or 25 000)
            const numMatch = text.match(/(\d[\d,\s]*\d|\d+)/);
            if (!numMatch) return null;

            const amount = Number(numMatch[0].replace(/[^\d]/g, ''));
            if (!amount || amount <= 0) return null;

            const lower = text.toLowerCase();
            // Determine type: '+' or keywords for fund
            const isFund = text.startsWith('+') ||
                /(\+|ដាក់លុយ|លុយរួម|បញ្ចូលលុយ|ថែមលុយ|រួមលុយ|fund|deposit|add|in)/i.test(lower);

            // 4. Match member name if spoken or written in the command
            let matchedMember = null;
            for (const m of state.members) {
                const fullName = m.name.trim();
                const shortName = fullName.split('(')[0].trim();
                if (fullName && lower.includes(fullName.toLowerCase())) {
                    matchedMember = m.name;
                    break;
                }
                if (shortName && shortName.length >= 2 && lower.includes(shortName.toLowerCase())) {
                    matchedMember = m.name;
                    break;
                }
            }

            // 5. Clean description by removing leading +/-, matched number, and currency words
            let desc = text
                .replace(/^[+-]\s*/, '')
                .replace(numMatch[0], '')
                .replace(/(រៀល|khr|riel)/gi, '')
                .replace(/\s+/g, ' ')
                .trim();

            if (!desc) {
                desc = isFund ? 'ដាក់លុយរួម' : 'ទិញគ្រឿងទេស/ម្ហូប';
            }

            return {
                type: isFund ? 'fund' : 'expense',
                amount,
                description: desc,
                member: matchedMember
            };
        }

        // --- Telegram Bot Integration ---
        function updateTelegramUIStatus() {
            const connected = Boolean(state.tg.token && state.tg.chatId);
            const badge = document.getElementById('tgStatusBadge');
            const dot = document.getElementById('tgHeaderDot');

            if (connected) {
                badge.textContent = 'បានភ្ជាប់ ✅';
                badge.className = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800 whitespace-nowrap';
                dot.className = 'w-2 h-2 rounded-full bg-emerald-300';
            } else {
                badge.textContent = 'មិនទាន់ភ្ជាប់';
                badge.className = 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800 whitespace-nowrap';
                dot.className = 'w-2 h-2 rounded-full bg-amber-300';
            }
        }

        function saveTelegramSettings() {
            state.tg.token = document.getElementById('tgTokenInput').value.trim();
            state.tg.chatId = document.getElementById('tgChatIdInput').value.trim();
            state.tg.autoSend = document.getElementById('tgAutoSendCheck').checked;
            state.tg.autoSync = document.getElementById('tgAutoSyncCheck').checked;

            saveState();
            updateTelegramUIStatus();
            setupAutoSync();

            showDialog('✅', 'រក្សាទុកការភ្ជាប់ជោគជ័យ', 'ការកំណត់ Telegram Bot របស់អ្នកត្រូវបានរក្សាទុករួចរាល់។');
        }

        function toggleAutoSyncInterval() {
            state.tg.autoSync = document.getElementById('tgAutoSyncCheck').checked;
            saveState();
            setupAutoSync();
        }

        function setupAutoSync() {
            if (autoSyncTimer) {
                clearInterval(autoSyncTimer);
                autoSyncTimer = null;
            }
            if (state.tg.autoSync && state.tg.token) {
                autoSyncTimer = setInterval(() => {
                    syncTelegramUpdates(false);
                }, 10000);
            }
        }

        // Fetch Telegram updates with automatic HTTP 409 Webhook conflict recovery
        async function fetchTelegramUpdatesSafe(token, params = '') {
            const url = `https://api.telegram.org/bot${token}/getUpdates?${params}`;
            let res = await fetch(url);
            let data = await res.json();

            if (!data.ok && (res.status === 409 || /webhook/i.test(data.description || ''))) {
                // Remove active webhook once and retry getUpdates seamlessly
                await fetch(`https://api.telegram.org/bot${token}/deleteWebhook`);
                res = await fetch(url);
                data = await res.json();
            }
            return data;
        }

        async function autoDetectChatId() {
            const token = document.getElementById('tgTokenInput').value.trim();
            if (!token) {
                showDialog('⚠️', 'ខ្វះ Bot Token', 'សូមបញ្ចូល Telegram Bot Token ជាមុនសិន!');
                return;
            }

            const btn = document.getElementById('detectChatBtn');
            const origText = btn.textContent;
            btn.textContent = '⏳ កំពុងស្វែងរក...';
            btn.disabled = true;

            try {
                const data = await fetchTelegramUpdatesSafe(token, 'limit=30');

                if (!data.ok) {
                    throw new Error(data.description || 'Token មិនត្រឹមត្រូវ');
                }

                const updates = data.result || [];
                let foundChat = null;

                for (let i = updates.length - 1; i >= 0; i--) {
                    const upd = updates[i];
                    const msg = upd.message || upd.edited_message || upd.my_chat_member || upd.chat_member || upd.channel_post;
                    if (msg && msg.chat) {
                        foundChat = msg.chat;
                        break;
                    }
                }

                if (foundChat) {
                    document.getElementById('tgChatIdInput').value = foundChat.id;
                    const chatTitle = foundChat.title || [foundChat.first_name, foundChat.last_name].filter(Boolean).join(' ') || foundChat.username || foundChat.id;
                    showDialog('✅', 'រកឃើញ Chat ID ហើយ!', `បានភ្ជាប់ទៅកាន់៖ ${chatTitle} (${foundChat.id})។ កុំភ្លេចចុច "រក្សាទុកការភ្ជាប់"!`);
                } else {
                    showDialog('🔍', 'រកមិនទាន់ឃើញសារថ្មី', 'សូមចូលទៅកាន់ Telegram Bot ឬ Group របស់អ្នក រួចផ្ញើសារ "Hello" មួយសិន បន្ទាប់មកចុចស្វែងរកម្ដងទៀត។');
                }
            } catch (err) {
                showDialog('❌', 'មានបញ្ហាក្នុងការតភ្ជាប់', err.message);
            } finally {
                btn.textContent = origText;
                btn.disabled = false;
            }
        }

        async function sendTelegramMessage(htmlText) {
            if (!state.tg.token || !state.tg.chatId) return false;
            try {
                const res = await fetch(`https://api.telegram.org/bot${state.tg.token}/sendMessage`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        chat_id: state.tg.chatId,
                        text: htmlText,
                        parse_mode: 'HTML'
                    })
                });
                const data = await res.json();
                return data.ok;
            } catch (e) {
                console.error('Telegram send failed:', e);
                return false;
            }
        }

        function buildSummaryReportHTML() {
            const totalFund = state.transactions.filter(t => t.type === 'fund').reduce((s, t) => s + t.amount, 0);
            const totalSpent = state.transactions.filter(t => t.type !== 'fund').reduce((s, t) => s + t.amount, 0);
            const left = totalFund - totalSpent;

            const memberLines = state.members.map(m => {
                const mFund = state.transactions.filter(t => t.type === 'fund' && t.member === m.name).reduce((s, t) => s + t.amount, 0);
                const mSpent = state.transactions.filter(t => t.type !== 'fund' && t.member === m.name).reduce((s, t) => s + t.amount, 0);
                return `• <b>${escapeHTML(m.name)}</b>: ដាក់ ${escapeHTML(formatKHR(mFund))} | ចាយ ${escapeHTML(formatKHR(mSpent))}`;
            }).join('\n');

            return [
                '📊 <b>របាយការណ៍ថវិកាគ្រឿងទេស &amp; ម្ហូប</b>',
                `━━━━━━━━━━━━━━`,
                `📥 លុយរួមសរុប (Fund): <b>${escapeHTML(formatKHR(totalFund))}</b>`,
                `🛒 ចំណាយសរុប (Spent): <b>${escapeHTML(formatKHR(totalSpent))}</b>`,
                `💵 ប្រាក់សល់ (Left): <b>${escapeHTML(formatKHR(left))}</b>`,
                `━━━━━━━━━━━━━━`,
                `👥 <b>សង្ខេបតាមសមាជិក៖</b>`,
                memberLines
            ].join('\n');
        }

        async function sendTelegramSummaryReport() {
            const token = document.getElementById('tgTokenInput').value.trim() || state.tg.token;
            const chatId = document.getElementById('tgChatIdInput').value.trim() || state.tg.chatId;

            if (!token || !chatId) {
                showDialog('⚠️', 'មិនទាន់ភ្ជាប់ Telegram', 'សូមបញ្ចូល Bot Token និង Chat ID រួចរក្សាទុកជាមុនសិន។');
                return;
            }

            state.tg.token = token;
            state.tg.chatId = chatId;

            const btn = document.getElementById('sendReportBtn');
            if (btn) btn.disabled = true;

            try {
                const report = buildSummaryReportHTML();
                const ok = await sendTelegramMessage(report);
                if (ok) {
                    showDialog('✅', 'បានផ្ញើរបាយការណ៍!', 'របាយការណ៍សរុបត្រូវបានផ្ញើទៅកាន់ Telegram រួចរាល់។');
                } else {
                    showDialog('❌', 'ផ្ញើមិនបានសម្រេច', 'សូមពិនិត្យ Bot Token និង Chat ID របស់អ្នកឡើងវិញ។');
                }
            } finally {
                if (btn) btn.disabled = false;
            }
        }

        async function syncTelegramUpdates(manualFeedback = false) {
            if (isSyncing) return;
            if (!state.tg.token) {
                if (manualFeedback) {
                    showDialog('⚠️', 'មិនទាន់ភ្ជាប់ Telegram', 'សូមចូលទៅកាន់ផ្ទាំង ✈️ Telegram ដើម្បីបញ្ចូល Bot Token ជាមុនសិន។');
                }
                return;
            }

            isSyncing = true;
            const icon = document.getElementById('quickSyncIcon');
            const quickBtn = document.getElementById('quickSyncBtn');
            const fetchBtn = document.getElementById('fetchUpdatesBtn');
            if (icon) icon.classList.add('animate-spin');
            if (quickBtn) quickBtn.disabled = true;
            if (fetchBtn) fetchBtn.disabled = true;

            try {
                const offsetParam = state.tg.lastUpdateId ? `&offset=${state.tg.lastUpdateId + 1}` : '';
                const data = await fetchTelegramUpdatesSafe(state.tg.token, `limit=50${offsetParam}`);

                if (!data.ok) {
                    throw new Error(data.description || 'Failed to fetch Telegram updates');
                }

                const updates = data.result || [];
                let importedCount = 0;
                let reportRequested = false;

                for (const upd of updates) {
                    state.tg.lastUpdateId = Math.max(state.tg.lastUpdateId || 0, upd.update_id);
                    const msg = upd.message;
                    if (!msg || !msg.text) continue;

                    // Ignore messages sent by bots to avoid self-loops
                    if (msg.from && msg.from.is_bot) continue;

                    // If chatId is configured, only accept messages from that chat/group
                    if (state.tg.chatId && String(msg.chat.id) !== String(state.tg.chatId)) {
                        continue;
                    }

                    const trimmedText = msg.text.trim();

                    // Check for /report, /balance, or របាយការណ៍ commands
                    if (/^(\/report|\/balance|របាយការណ៍)(@\w+)?$/i.test(trimmedText)) {
                        reportRequested = true;
                        continue;
                    }

                    const parsed = parseNaturalCommand(trimmedText);
                    if (parsed) {
                        const senderFirst = msg.from?.first_name || '';
                        const matchedBySender = state.members.find(m =>
                            senderFirst && m.name.toLowerCase().includes(senderFirst.toLowerCase())
                        );
                        const memberName = parsed.member || (matchedBySender ? matchedBySender.name : (senderFirst || state.members[0]?.name || 'Telegram'));

                        await addTransaction({
                            type: parsed.type,
                            member: memberName,
                            description: parsed.description,
                            amount: parsed.amount,
                            source: 'telegram',
                            skipTgNotify: true
                        });
                        importedCount++;
                    }
                }

                state.tg.lastSyncTime = formatNowKhmer();
                saveState();
                document.getElementById('lastSyncLabel').textContent = 'Sync ចុងក្រោយ៖ ' + state.tg.lastSyncTime;

                // Auto-reply with summary report if requested in Telegram group
                if (reportRequested && state.tg.chatId) {
                    await sendTelegramMessage(buildSummaryReportHTML());
                }

                if (manualFeedback) {
                    if (importedCount > 0) {
                        showDialog('✅', 'ទាញទិន្នន័យជោគជ័យ!', `បានបញ្ចូលប្រតិបត្តិការថ្មីចំនួន ${toKhmerDigits(importedCount)} ពី Telegram។`);
                    } else if (reportRequested) {
                        showDialog('📊', 'បានផ្ញើរបាយការណ៍!', 'បានឆ្លើយតបរបាយការណ៍សមតុល្យទៅកាន់ Telegram រួចរាល់។');
                    } else {
                        showDialog('🔄', 'ទិន្នន័យទាន់សម័យហើយ', 'មិនមានសារកត់ត្រាថ្មីពី Telegram ទេ។');
                    }
                }
            } catch (err) {
                if (manualFeedback) {
                    showDialog('❌', 'មានបញ្ហាក្នុងការ Sync', err.message);
                }
            } finally {
                isSyncing = false;
                if (icon) icon.classList.remove('animate-spin');
                if (quickBtn) quickBtn.disabled = false;
                if (fetchBtn) fetchBtn.disabled = false;
            }
        }

        async function runTestCommand() {
            const input = document.getElementById('testCmdInput');
            const text = input.value.trim();
            if (!text) return;

            const parsed = parseNaturalCommand(text);
            if (!parsed) {
                showDialog('⚠️', 'ទម្រង់មិនត្រឹមត្រូវ', 'សូមបញ្ចូលចំនួនទឹកប្រាក់ ឧ. "- 15000 ទិញសាច់គោ" ឬ "+ 50000 ដាក់លុយរួម"');
                return;
            }

            const defaultMember = parsed.member || state.members[0]?.name || 'សមាជិក ១';
            await addTransaction({
                type: parsed.type,
                member: defaultMember,
                description: parsed.description,
                amount: parsed.amount,
                source: 'telegram',
                skipTgNotify: true
            });

            input.value = '';
            showDialog('✅', 'សាកល្បងជោគជ័យ!', `បានកត់ត្រា៖ ${parsed.type === 'fund' ? '📥 ដាក់លុយរួម' : '🛒 ចំណាយ'} ${formatKHR(parsed.amount)} (${parsed.description})`);
        }

        // --- Voice AI Modal & Web Speech API (iOS Safari & Chrome resilient) ---
        function openVoiceModal() {
            document.getElementById('voiceModal').classList.remove('hidden');
            document.getElementById('voiceTranscriptInput').value = '';
            document.getElementById('voiceParsedPreview').classList.add('hidden');
            startSpeechRecognition('km-KH');
        }

        function closeVoiceModal() {
            stopSpeechRecognition();
            document.getElementById('voiceModal').classList.add('hidden');
        }

        function toggleSpeechRecognition() {
            if (isRecording) stopSpeechRecognition();
            else startSpeechRecognition('km-KH');
        }

        function startSpeechRecognition(langCode = 'km-KH') {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            const micBtn = document.getElementById('micCircleBtn');
            const statusText = document.getElementById('voiceStatusText');

            if (!SpeechRecognition) {
                statusText.textContent = 'កម្មវិធីនេះមិនគាំទ្រមេក្រូផ្ទាល់ទេ សូមវាយ ឬ បិទភ្ជាប់ (Paste) អត្ថបទខាងក្រោម៖';
                return;
            }

            stopSpeechRecognition();

            try {
                recognition = new SpeechRecognition();
                recognition.lang = langCode;
                recognition.interimResults = true;
                // Keep continuous false for iOS Safari compatibility
                recognition.continuous = false;
                recognition.maxAlternatives = 1;

                let hasRetriedFallback = false;

                recognition.onstart = () => {
                    isRecording = true;
                    micBtn.classList.add('mic-pulse');
                    statusText.textContent = langCode === 'km-KH'
                        ? '🔴 កំពុងស្ដាប់ (ខ្មែរ)... សូមនិយាយឥឡូវនេះ'
                        : '🔴 កំពុងស្ដាប់ (EN/Khmer)... សូមនិយាយឥឡូវនេះ';
                };

                recognition.onresult = (event) => {
                    let transcript = '';
                    for (let i = 0; i < event.results.length; i++) {
                        transcript += event.results[i][0].transcript;
                    }
                    document.getElementById('voiceTranscriptInput').value = transcript;
                    previewVoiceParse();
                };

                recognition.onerror = (event) => {
                    isRecording = false;
                    micBtn.classList.remove('mic-pulse');

                    // Graceful fallback from km-KH to en-US if iOS Safari rejects km-KH locale
                    if (langCode === 'km-KH' && !hasRetriedFallback && (event.error === 'language-not-supported' || event.error === 'service-not-allowed')) {
                        hasRetriedFallback = true;
                        setTimeout(() => startSpeechRecognition('en-US'), 150);
                        return;
                    }

                    if (event.error === 'not-allowed') {
                        statusText.textContent = 'មិនមានសិទ្ធិប្រើមេក្រូទេ សូមវាយអក្សរខាងក្រោមរួចចុច "✅ កត់ត្រា"';
                    } else {
                        statusText.textContent = 'មិនអាចស្ដាប់សំឡេងបានទេ សូមចុចមេក្រូម្ដងទៀត ឬវាយអក្សរខាងក្រោម';
                    }
                };

                recognition.onend = () => {
                    isRecording = false;
                    micBtn.classList.remove('mic-pulse');
                    if (document.getElementById('voiceTranscriptInput').value.trim()) {
                        statusText.textContent = 'រួចរាល់! ពិនិត្យអត្ថបទខាងក្រោម រួចចុច "✅ កត់ត្រា"';
                    }
                };

                recognition.start();
            } catch (e) {
                isRecording = false;
                micBtn.classList.remove('mic-pulse');
                statusText.textContent = 'សូមវាយបញ្ចូលអត្ថបទខាងក្រោមរួចចុច "✅ កត់ត្រា"៖';
            }
        }

        function stopSpeechRecognition() {
            if (recognition) {
                try { recognition.abort(); } catch (e) {}
                recognition = null;
            }
            isRecording = false;
            const micBtn = document.getElementById('micCircleBtn');
            if (micBtn) micBtn.classList.remove('mic-pulse');
        }

        function previewVoiceParse() {
            const text = document.getElementById('voiceTranscriptInput').value;
            const parsed = parseNaturalCommand(text);
            const previewBox = document.getElementById('voiceParsedPreview');

            if (!parsed) {
                previewBox.classList.add('hidden');
                return;
            }

            previewBox.classList.remove('hidden');
            const typeEl = document.getElementById('voicePreviewType');
            typeEl.textContent = parsed.type === 'fund' ? '📥 ដាក់លុយរួម' : '🛒 ចំណាយ';
            typeEl.className = `font-bold shrink-0 ${parsed.type === 'fund' ? 'text-emerald-600' : 'text-rose-600'}`;

            const selectedMember = parsed.member || document.getElementById('entryMember').value || state.members[0]?.name || '';
            document.getElementById('voicePreviewMember').textContent = selectedMember;
            document.getElementById('voicePreviewDesc').textContent = parsed.description;
            document.getElementById('voicePreviewAmount').textContent = formatKHR(parsed.amount);
        }

        async function confirmVoiceTransaction() {
            const text = document.getElementById('voiceTranscriptInput').value.trim();
            const parsed = parseNaturalCommand(text);

            if (!parsed) {
                showDialog('⚠️', 'មិនទាន់មានចំនួនទឹកប្រាក់', 'សូមនិយាយ ឬ សរសេរឱ្យមានចំនួនទឹកប្រាក់ ឧ. "ទិញសាច់គោ ២៥០០០ រៀល"');
                return;
            }

            const selectedMember = parsed.member || document.getElementById('entryMember').value || state.members[0]?.name || 'សមាជិក ១';
            closeVoiceModal();

            await addTransaction({
                type: parsed.type,
                member: selectedMember,
                description: parsed.description,
                amount: parsed.amount,
                source: 'app'
            });
        }

        // --- Members Management Modal ---
        function openMembersModal() {
            renderMembersModalList();
            document.getElementById('membersModal').classList.remove('hidden');
        }

        function closeMembersModal() {
            document.getElementById('membersModal').classList.add('hidden');
            renderAll();
        }

        function renderMembersModalList() {
            const container = document.getElementById('membersListContainer');
            container.innerHTML = state.members.map((m, idx) => {
                const contributed = state.transactions
                    .filter(t => t.type === 'fund' && t.member === m.name)
                    .reduce((s, t) => s + t.amount, 0);
                const spent = state.transactions
                    .filter(t => t.type !== 'fund' && t.member === m.name)
                    .reduce((s, t) => s + t.amount, 0);

                return `
                    <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-2">
                        <div class="flex items-center gap-2">
                            <span class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 font-bold text-xs flex items-center justify-center shrink-0">
                                ${toKhmerDigits(idx + 1)}
                            </span>
                            <input type="text" value="${escapeHTML(m.name)}" onchange="renameMember('${m.id}', this.value)" class="flex-1 bg-white border border-slate-300 rounded-xl px-2.5 py-1.5 text-xs font-bold text-slate-800 focus:border-emerald-500 outline-none">
                            ${state.members.length > 1 ? `
                                <button type="button" onclick="removeMember('${m.id}')" class="w-7 h-7 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-600 font-bold text-xs flex items-center justify-center shrink-0 transition" title="លុបសមាជិក">
                                    ✕
                                </button>
                            ` : ''}
                        </div>
                        <div class="flex items-center justify-between text-[11px] px-1">
                            <span class="text-emerald-700 font-semibold">📥 ដាក់រួម៖ ${formatKHR(contributed, true)}</span>
                            <span class="text-rose-600 font-semibold">🛒 ចំណាយ៖ ${formatKHR(spent, true)}</span>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renameMember(id, newName) {
            const trimmed = newName.trim();
            if (!trimmed) return;
            const member = state.members.find(m => m.id === id);
            if (!member) return;

            const oldName = member.name;
            member.name = trimmed;

            // Update existing transactions to match renamed member
            state.transactions.forEach(tx => {
                if (tx.member === oldName) tx.member = trimmed;
            });

            saveState();
            renderAll();
        }

        function addMember() {
            const input = document.getElementById('newMemberNameInput');
            const name = input.value.trim();
            if (!name) return;

            state.members.push({
                id: 'm_' + Date.now(),
                name
            });
            input.value = '';
            saveState();
            renderMembersModalList();
            renderAll();
        }

        function removeMember(id) {
            if (state.members.length <= 1) return;
            state.members = state.members.filter(m => m.id !== id);
            saveState();
            renderMembersModalList();
            renderAll();
        }

        // --- Custom Dialog Modal (Replaces alert / confirm) ---
        function showDialog(icon, title, message, isConfirm = false, onConfirm = null) {
            document.getElementById('dialogIcon').textContent = icon;
            document.getElementById('dialogTitle').textContent = title;
            document.getElementById('dialogMessage').textContent = message;

            const btnContainer = document.getElementById('dialogButtons');
            if (isConfirm) {
                btnContainer.innerHTML = `
                    <button type="button" onclick="closeDialog()" class="flex-1 py-2.5 px-3 rounded-xl border border-slate-300 bg-white text-slate-700 font-bold text-xs hover:bg-slate-50 transition">
                        បោះបង់
                    </button>
                    <button type="button" id="dialogConfirmBtn" class="flex-1 py-2.5 px-3 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs transition">
                        យល់ព្រម (OK)
                    </button>
                `;
                document.getElementById('dialogConfirmBtn').onclick = () => {
                    closeDialog();
                    if (onConfirm) onConfirm();
                };
            } else {
                btnContainer.innerHTML = `
                    <button type="button" onclick="closeDialog()" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs transition">
                        យល់ព្រម (OK)
                    </button>
                `;
            }

            document.getElementById('dialogModal').classList.remove('hidden');
        }

        function closeDialog() {
            document.getElementById('dialogModal').classList.add('hidden');
        }

        // Start App on DOM Ready
        window.addEventListener('DOMContentLoaded', initApp);
    </script>
</body>
</html>
