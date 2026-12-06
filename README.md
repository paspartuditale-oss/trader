[monitoraggio_materie_prime.html](https://github.com/user-attachments/files/35948073/monitoraggio_materie_prime.html)
# trader
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CommodityPulse Italia — Prezzi Materie Prime in Ordine Alfabetico</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono per i numeri -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet">
    <!-- Phosphor Icons per icone pulite e moderne -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    animation: {
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'flash-green': 'flashGreen 0.8s ease-out',
                        'flash-red': 'flashRed 0.8s ease-out',
                    },
                    keyframes: {
                        flashGreen: {
                            '0%': { backgroundColor: 'rgba(16, 185, 129, 0.25)' },
                            '100%': { backgroundColor: 'transparent' },
                        },
                        flashRed: {
                            '0%': { backgroundColor: 'rgba(239, 68, 68, 0.25)' },
                            '100%': { backgroundColor: 'transparent' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Stili personalizzati minimi per scrollbar e transizioni fluide */
        body {
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }
        /* Nascondi scrollbar su barra filtri orizzontale su mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 min-h-screen flex flex-col">

    <!-- Avviso Superiore Trasparente / Banner Informativo -->
    <div class="bg-gradient-to-r from-indigo-600 via-purple-600 to-pink-600 text-white text-xs sm:text-sm py-2 px-4 shadow-sm">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-center sm:text-left">
            <div class="flex items-center gap-2">
                <i class="ph-fill ph-info text-base shrink-0 text-amber-200"></i>
                <span>
                    <strong>Nota informativa:</strong> Quotazioni indicative simulate a scopo dimostrativo. Puoi cliccare su qualsiasi materia prima per visualizzare i dettagli o <strong>personalizzare manualmente il prezzo</strong>.
                </span>
            </div>
            <div class="flex items-center gap-3 shrink-0 text-xs font-medium bg-white/15 px-2.5 py-1 rounded-full">
                <span>Cambio di rif.: <strong>1 USD = 0,92 EUR</strong></span>
            </div>
        </div>
    </div>

    <!-- Header Principale -->
    <header class="sticky top-0 z-30 bg-white/85 dark:bg-slate-900/85 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5">
            <div class="flex flex-wrap items-center justify-between gap-4">
                <!-- Logo & Titolo -->
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 via-orange-500 to-rose-500 flex items-center justify-center text-white shadow-lg shadow-orange-500/25">
                        <i class="ph-bold ph-chart-line-up text-2xl"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h1 class="text-xl sm:text-2xl font-extrabold tracking-tight bg-clip-text text-transparent bg-gradient-to-r from-slate-900 to-slate-600 dark:from-white dark:to-slate-300">
                                CommodityPulse
                            </h1>
                            <span class="px-2 py-0.5 text-[11px] font-bold uppercase tracking-wider bg-indigo-100 text-indigo-700 dark:bg-indigo-900/50 dark:text-indigo-300 rounded-full">
                                A → Z
                            </span>
                        </div>
                        <p class="text-xs text-slate-500 dark:text-slate-400 flex items-center gap-1.5 mt-0.5">
                            <span id="status-dot" class="w-2 h-2 rounded-full bg-emerald-500 inline-block"></span>
                            <span id="status-text">Aggiornato alle <strong id="last-updated-time">--:--:--</strong></span>
                        </p>
                    </div>
                </div>

                <!-- Controlli Destra: Valuta, Live Ticker, Refresh, Tema -->
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <!-- Selettore Valuta USD / EUR -->
                    <div class="bg-slate-100 dark:bg-slate-800 p-1 rounded-xl flex items-center border border-slate-200 dark:border-slate-700" role="group" aria-label="Seleziona valuta">
                        <button id="btn-usd" onclick="setCurrency('USD')" class="px-3 py-1.5 rounded-lg text-xs font-bold transition-all bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm">
                            USD $
                        </button>
                        <button id="btn-eur" onclick="setCurrency('EUR')" class="px-3 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
                            EUR €
                        </button>
                    </div>

                    <!-- Toggle Live Ticker -->
                    <button id="btn-live-toggle" onclick="toggleLiveMode()" class="flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-bold border transition-all bg-emerald-50 border-emerald-200 text-emerald-700 dark:bg-emerald-950/50 dark:border-emerald-800 dark:text-emerald-300 shadow-sm hover:shadow">
                        <span id="live-ping" class="relative flex h-2.5 w-2.5">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
                        </span>
                        <span id="live-label">Live Ticker: ON</span>
                    </button>

                    <!-- Pulsante Aggiorna Ora -->
                    <button id="btn-refresh" onclick="manualRefresh()" class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white shadow-md shadow-indigo-600/20 transition-all">
                        <i id="refresh-icon" class="ph-bold ph-arrows-clockwise text-sm"></i>
                        <span class="hidden sm:inline">Aggiorna Prezzi</span>
                    </button>

                    <!-- Toggle Dark/Light Mode -->
                    <button onclick="toggleDarkMode()" aria-label="Cambia tema chiaro/scuro" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 transition-colors">
                        <i id="theme-icon" class="ph-bold ph-moon text-base"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Contenuto Principale -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- Riepilogo Rapido: Migliore, Peggiore, Preferiti -->
        <section class="grid grid-cols-1 md:grid-cols-3 gap-4" aria-label="Riepilogo di mercato">
            <!-- Card Migliore del Giorno -->
            <div id="summary-best" onclick="openModalById(this.dataset.id)" class="cursor-pointer group bg-gradient-to-br from-emerald-500 to-teal-600 rounded-2xl p-4 text-white shadow-lg shadow-emerald-500/15 hover:shadow-emerald-500/25 transition-all flex items-center justify-between">
                <div>
                    <div class="flex items-center gap-1.5 text-emerald-100 text-xs font-semibold uppercase tracking-wider">
                        <i class="ph-bold ph-trend-up text-sm"></i>
                        <span>Migliore del Giorno</span>
                    </div>
                    <div class="mt-1 flex items-baseline gap-2">
                        <h2 id="best-name" class="text-lg font-extrabold truncate">--</h2>
                        <span id="best-symbol" class="text-xs font-mono bg-white/20 px-1.5 py-0.5 rounded">--</span>
                    </div>
                    <p id="best-price" class="text-sm font-mono text-emerald-50 mt-0.5">--</p>
                </div>
                <div class="text-right">
                    <span id="best-change" class="inline-flex items-center gap-1 bg-white text-emerald-700 font-mono font-bold text-sm px-2.5 py-1 rounded-xl shadow-sm">
                        +0.00%
                    </span>
                    <span class="block text-[11px] text-emerald-100 mt-1 group-hover:underline">Dettagli →</span>
                </div>
            </div>

            <!-- Card Peggiore del Giorno -->
            <div id="summary-worst" onclick="openModalById(this.dataset.id)" class="cursor-pointer group bg-gradient-to-br from-rose-500 to-pink-600 rounded-2xl p-4 text-white shadow-lg shadow-rose-500/15 hover:shadow-rose-500/25 transition-all flex items-center justify-between">
                <div>
                    <div class="flex items-center gap-1.5 text-rose-100 text-xs font-semibold uppercase tracking-wider">
                        <i class="ph-bold ph-trend-down text-sm"></i>
                        <span>Peggiore del Giorno</span>
                    </div>
                    <div class="mt-1 flex items-baseline gap-2">
                        <h2 id="worst-name" class="text-lg font-extrabold truncate">--</h2>
                        <span id="worst-symbol" class="text-xs font-mono bg-white/20 px-1.5 py-0.5 rounded">--</span>
                    </div>
                    <p id="worst-price" class="text-sm font-mono text-rose-50 mt-0.5">--</p>
                </div>
                <div class="text-right">
                    <span id="worst-change" class="inline-flex items-center gap-1 bg-white text-rose-600 font-mono font-bold text-sm px-2.5 py-1 rounded-xl shadow-sm">
                        -0.00%
                    </span>
                    <span class="block text-[11px] text-rose-100 mt-1 group-hover:underline">Dettagli →</span>
                </div>
            </div>

            <!-- Card Riepilogo Preferiti -->
            <div class="bg-gradient-to-br from-amber-400 via-orange-500 to-amber-600 rounded-2xl p-4 text-white shadow-lg shadow-orange-500/15 flex flex-col justify-between">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-1.5 text-amber-100 text-xs font-semibold uppercase tracking-wider">
                        <i class="ph-fill ph-star text-sm"></i>
                        <span>I Tuoi Preferiti</span>
                    </div>
                    <button id="btn-filter-fav" onclick="toggleFavoritesOnly()" class="text-xs font-bold bg-white/20 hover:bg-white/30 px-2.5 py-1 rounded-lg transition-colors">
                        Mostra solo preferiti
                    </button>
                </div>
                <div id="favorites-pills" class="mt-2 flex flex-wrap gap-1.5 max-h-14 overflow-y-auto no-scrollbar">
                    <!-- Popolato dinamicamente -->
                </div>
            </div>
        </section>

        <!-- Barra Ricerca e Filtri Categoria -->
        <section class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-4">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                <!-- Ricerca Rapida -->
                <div class="relative flex-1 max-w-md">
                    <i class="ph-bold ph-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-lg"></i>
                    <input
                        type="text"
                        id="search-input"
                        oninput="handleSearch(this.value)"
                        placeholder="Cerca materia prima (es. Oro, Gas, Rame, Caffè)..."
                        class="w-full pl-10 pr-9 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-transparent focus:border-indigo-500 focus:bg-white dark:focus:bg-slate-900 text-sm outline-none transition-all"
                    >
                    <button id="clear-search" onclick="clearSearch()" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200">
                        <i class="ph-bold ph-x-circle text-lg"></i>
                    </button>
                </div>

                <!-- Filtri Categoria -->
                <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1 lg:pb-0" id="category-filters">
                    <button onclick="setCategory('Tutti')" data-cat="Tutti" class="cat-btn active shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-indigo-600 text-white shadow-sm">
                        🌍 Tutti (18)
                    </button>
                    <button onclick="setCategory('Energia')" data-cat="Energia" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                        ⚡ Energia
                    </button>
                    <button onclick="setCategory('Metalli Preziosi')" data-cat="Metalli Preziosi" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                        ✨ Metalli Preziosi
                    </button>
                    <button onclick="setCategory('Metalli Industriali')" data-cat="Metalli Industriali" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                        🏗️ Metalli Industriali
                    </button>
                    <button onclick="setCategory('Agricoltura')" data-cat="Agricoltura" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                        🌾 Agricoltura
                    </button>
                </div>
            </div>

            <!-- Barra informativa ordinamento alfabetico -->
            <div class="flex items-center justify-between text-xs text-slate-500 dark:text-slate-400 pt-2 border-t border-slate-100 dark:border-slate-800">
                <div class="flex items-center gap-1.5">
                    <i class="ph-bold ph-sort-ascending text-indigo-500 text-base"></i>
                    <span>Ordinamento rigoroso: <strong class="text-slate-700 dark:text-slate-200">Alfabetico (A → Z)</strong></span>
                </div>
                <span id="results-count" class="font-medium">18 materie prime visualizzate</span>
            </div>
        </section>

        <!-- Griglia Principale Materie Prime (Rigidamente Ordinate A-Z) -->
        <section id="commodities-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 sm:gap-5" aria-label="Elenco materie prime in ordine alfabetico">
            <!-- Le card vengono generate dinamicamente in JavaScript -->
        </section>

        <!-- Stato Nessun Risultato -->
        <div id="empty-state" class="hidden text-center py-16 bg-white dark:bg-slate-900 rounded-3xl border border-dashed border-slate-300 dark:border-slate-700">
            <div class="w-16 h-16 mx-auto bg-slate-100 dark:bg-slate-800 rounded-full flex items-center justify-center text-3xl mb-3">
                🔍
            </div>
            <h3 class="text-lg font-bold text-slate-800 dark:text-slate-100">Nessuna materia prima trovata</h3>
            <p class="text-sm text-slate-500 dark:text-slate-400 mt-1 max-w-md mx-auto">
                Prova a modificare i filtri di categoria o a cercare un altro nome.
            </p>
            <button onclick="resetAllFilters()" class="mt-4 px-4 py-2 bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold rounded-xl transition-colors">
                Ripristina tutti i filtri
            </button>
        </div>

    </main>

    <!-- Footer -->
    <footer class="bg-white dark:bg-slate-900 border-t border-slate-200 dark:border-slate-800 py-6 mt-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 dark:text-slate-400">
            <div class="flex items-center gap-2">
                <span class="font-bold text-slate-700 dark:text-slate-200">CommodityPulse Italia</span>
                <span>•</span>
                <span>Monitoraggio Materie Prime (A-Z)</span>
            </div>
            <p class="text-center sm:text-right">
                I valori mostrati sono quotazioni di riferimento simulate e aggiornate dinamicamente. Puoi impostare prezzi personalizzati in qualsiasi momento.
            </p>
        </div>
    </footer>

    <!-- MODALE DETTAGLIO MATERIA PRIMA & MODIFICA PREZZO -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/60 backdrop-blur-sm transition-opacity" role="dialog" aria-modal="true" aria-labelledby="modal-title">
        <div class="bg-white dark:bg-slate-900 w-full max-w-2xl rounded-3xl shadow-2xl border border-slate-200 dark:border-slate-800 overflow-hidden transform transition-all max-h-[92vh] flex flex-col">
            
            <!-- Header Modale Colorato Dinamicamente -->
            <div id="modal-header-bg" class="p-5 sm:p-6 text-white bg-gradient-to-r from-indigo-600 to-purple-600 flex items-start justify-between gap-4">
                <div class="flex items-center gap-3.5">
                    <div id="modal-icon" class="w-14 h-14 rounded-2xl bg-white/20 backdrop-blur-md flex items-center justify-center text-3xl shadow-inner">
                        🪙
                    </div>
                    <div>
                        <div class="flex items-center gap-2 flex-wrap">
                            <h2 id="modal-title" class="text-2xl font-extrabold tracking-tight">Oro</h2>
                            <span id="modal-ticker" class="px-2 py-0.5 text-xs font-mono font-bold bg-black/25 rounded-lg">XAU</span>
                            <span id="modal-category-badge" class="px-2.5 py-0.5 text-xs font-semibold bg-white/20 rounded-full">Metalli Preziosi</span>
                        </div>
                        <p id="modal-unit-subtitle" class="text-xs text-white/85 mt-1">Quotazione internazionale • Unità: oncia troy</p>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <button id="modal-fav-btn" onclick="toggleFavoriteFromModal()" class="p-2.5 rounded-xl bg-white/15 hover:bg-white/25 transition-colors" title="Aggiungi/Rimuovi dai preferiti">
                        <i id="modal-fav-icon" class="ph-bold ph-star text-xl"></i>
                    </button>
                    <button onclick="closeModal()" class="p-2.5 rounded-xl bg-white/15 hover:bg-white/25 transition-colors" aria-label="Chiudi dettaglio">
                        <i class="ph-bold ph-x text-xl"></i>
                    </button>
                </div>
            </div>

            <!-- Corpo Modale Scrollabile -->
            <div class="p-5 sm:p-6 overflow-y-auto space-y-6">
                
                <!-- Prezzo Attuale & Modifica Manuale -->
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-slate-50 dark:bg-slate-800/60 p-4 rounded-2xl border border-slate-200/70 dark:border-slate-700/70">
                    <div>
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Prezzo Corrente</span>
                        <div class="flex items-baseline gap-2.5 mt-0.5">
                            <span id="modal-price" class="text-3xl sm:text-4xl font-extrabold font-mono tabular-nums text-slate-900 dark:text-white">$2,745.50</span>
                            <span id="modal-unit" class="text-xs font-medium text-slate-500 dark:text-slate-400">/ oncia</span>
                        </div>
                        <div class="mt-1 flex items-center gap-2">
                            <span id="modal-change-badge" class="inline-flex items-center gap-1 text-xs font-mono font-bold px-2 py-0.5 rounded-lg bg-emerald-100 text-emerald-700">
                                ▲ +1.24% (+$33.60)
                            </span>
                            <span id="modal-custom-tag" class="hidden text-[11px] font-semibold px-2 py-0.5 rounded-md bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300">
                                Prezzo personalizzato
                            </span>
                        </div>
                    </div>

                    <!-- Box Modifica Manuale Prezzo -->
                    <div class="bg-white dark:bg-slate-900 p-3 rounded-xl border border-slate-200 dark:border-slate-700 shadow-sm sm:w-64">
                        <label for="manual-price-input" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">
                            Imposta Prezzo Manuale (<span id="manual-currency-label">USD</span>)
                        </label>
                        <div class="flex items-center gap-1.5">
                            <input type="number" step="any" id="manual-price-input" placeholder="Es. 2750.00" class="w-full px-2.5 py-1.5 text-sm font-mono rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-600 focus:border-indigo-500 outline-none">
                            <button onclick="applyManualPrice()" class="px-3 py-1.5 bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold rounded-lg transition-colors shrink-0">
                                Salva
                            </button>
                        </div>
                        <button id="btn-reset-price" onclick="resetSinglePrice()" class="hidden mt-1.5 text-[11px] text-indigo-600 dark:text-indigo-400 hover:underline font-medium">
                            Ripristina quotazione automatica
                        </button>
                    </div>
                </div>

                <!-- Grafico Storico Interattivo -->
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="text-sm font-bold text-slate-800 dark:text-slate-200 flex items-center gap-1.5">
                            <i class="ph-bold ph-chart-line text-indigo-500"></i>
                            <span>Andamento Storico</span>
                        </h3>
                        <!-- Selettore Timeframe -->
                        <div class="flex items-center gap-1 bg-slate-100 dark:bg-slate-800 p-1 rounded-xl">
                            <button onclick="setChartTimeframe('7G')" data-tf="7G" class="tf-btn px-2.5 py-1 rounded-lg text-xs font-bold bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm">7G</button>
                            <button onclick="setChartTimeframe('1M')" data-tf="1M" class="tf-btn px-2.5 py-1 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400">1M</button>
                            <button onclick="setChartTimeframe('1A')" data-tf="1A" class="tf-btn px-2.5 py-1 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400">1A</button>
                        </div>
                    </div>

                    <!-- Contenitore Canvas Grafico -->
                    <div class="relative h-52 w-full bg-slate-50 dark:bg-slate-800/50 rounded-2xl p-3 border border-slate-200/70 dark:border-slate-700/70">
                        <canvas id="history-canvas" class="w-full h-full"></canvas>
                        <!-- Tooltip interattivo sul grafico -->
                        <div id="chart-tooltip" class="hidden pointer-events-none absolute bg-slate-900 text-white text-xs font-mono px-2.5 py-1.5 rounded-lg shadow-lg z-10">
                        </div>
                    </div>
                </div>

                <!-- Statistiche Giornaliere -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                    <div class="bg-slate-50 dark:bg-slate-800/60 p-3 rounded-xl border border-slate-200/60 dark:border-slate-700/60">
                        <span class="text-[11px] text-slate-500 dark:text-slate-400 block">Minimo Oggi</span>
                        <span id="modal-low" class="text-sm font-bold font-mono text-slate-800 dark:text-slate-100 mt-0.5 block">--</span>
                    </div>
                    <div class="bg-slate-50 dark:bg-slate-800/60 p-3 rounded-xl border border-slate-200/60 dark:border-slate-700/60">
                        <span class="text-[11px] text-slate-500 dark:text-slate-400 block">Massimo Oggi</span>
                        <span id="modal-high" class="text-sm font-bold font-mono text-slate-800 dark:text-slate-100 mt-0.5 block">--</span>
                    </div>
                    <div class="bg-slate-50 dark:bg-slate-800/60 p-3 rounded-xl border border-slate-200/60 dark:border-slate-700/60">
                        <span class="text-[11px] text-slate-500 dark:text-slate-400 block">Volume Indicativo</span>
                        <span id="modal-volume" class="text-sm font-bold font-mono text-slate-800 dark:text-slate-100 mt-0.5 block">--</span>
                    </div>
                    <div class="bg-slate-50 dark:bg-slate-800/60 p-3 rounded-xl border border-slate-200/60 dark:border-slate-700/60">
                        <span class="text-[11px] text-slate-500 dark:text-slate-400 block">Borsa di Riferimento</span>
                        <span id="modal-exchange" class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5 block">--</span>
                    </div>
                </div>

                <!-- Descrizione & Utilizzi Principali -->
                <div class="bg-indigo-50/70 dark:bg-indigo-950/30 p-4 rounded-2xl border border-indigo-100 dark:border-indigo-900/50">
                    <h4 class="text-xs font-bold uppercase tracking-wider text-indigo-700 dark:text-indigo-300 mb-1.5 flex items-center gap-1.5">
                        <i class="ph-bold ph-book-open-text"></i>
                        <span>Utilizzo Industriale e Mercato</span>
                    </h4>
                    <p id="modal-description" class="text-sm text-slate-700 dark:text-slate-300 leading-relaxed">
                        Descrizione della materia prima...
                    </p>
                </div>

            </div>
        </div>
    </div>

    <!-- Toast Notifica Elegante (Sostituisce alert) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <script>
        /**
         * CONFIGURAZIONE E DATI DELLE MATERIE PRIME
         * Tutte le materie prime sono definite in italiano e verranno sempre ordinate
         * rigorosamente in ordine alfabetico tramite localeCompare('it').
         */
        const EUR_RATE = 0.92; // Tasso di conversione indicativo USD -> EUR

        const INITIAL_COMMODITIES = [
            {
                id: 'alluminio',
                name: 'Alluminio',
                symbol: 'ALI',
                category: 'Metalli Industriali',
                icon: '🪙',
                accentGradient: 'from-slate-500 to-zinc-600',
                badgeBg: 'bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300',
                priceUSD: 2645.00,
                basePriceUSD: 2645.00,
                unit: 'tonnellata',
                changePct: 0.85,
                volume: '142.3K contratti',
                exchange: 'LME / COMEX',
                description: 'Metallo leggero, resistente alla corrosione e altamente riciclabile. Fondamentale nei settori aerospaziale, automobilistico, edilizia, imballaggi alimentari e reti elettriche.',
                history7D: [2590, 2605, 2612, 2598, 2620, 2635, 2645],
                history1M: [2510, 2530, 2555, 2540, 2575, 2590, 2610, 2625, 2615, 2645],
                history1Y: [2240, 2310, 2380, 2450, 2520, 2490, 2540, 2580, 2600, 2615, 2630, 2645]
            },
            {
                id: 'argento',
                name: 'Argento',
                symbol: 'XAG',
                category: 'Metalli Preziosi',
                icon: '🥈',
                accentGradient: 'from-sky-400 to-indigo-500',
                badgeBg: 'bg-sky-100 text-sky-700 dark:bg-sky-900/50 dark:text-sky-300',
                priceUSD: 32.45,
                basePriceUSD: 32.45,
                unit: 'oncia',
                changePct: 1.65,
                volume: '89.4K contratti',
                exchange: 'COMEX',
                description: 'Metallo prezioso con la più alta conducibilità elettrica e termica. Oltre alla gioielleria e all’investimento, è indispensabile nei pannelli fotovoltaici, nell’elettronica avanzata e nei dispositivi medici.',
                history7D: [31.20, 31.45, 31.30, 31.80, 32.05, 32.15, 32.45],
                history1M: [29.80, 30.10, 30.50, 30.25, 30.90, 31.40, 31.75, 32.00, 32.20, 32.45],
                history1Y: [24.10, 25.30, 27.20, 28.50, 29.90, 29.10, 30.40, 31.10, 31.80, 32.10, 32.30, 32.45]
            },
            {
                id: 'cacao',
                name: 'Cacao',
                symbol: 'CC',
                category: 'Agricoltura',
                icon: '🍫',
                accentGradient: 'from-amber-700 to-stone-800',
                badgeBg: 'bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300',
                priceUSD: 7890.00,
                basePriceUSD: 7890.00,
                unit: 'tonnellata',
                changePct: -1.42,
                volume: '34.1K contratti',
                exchange: 'ICE Futures',
                description: 'Materia prima agricola tropicale coltivata principalmente in Africa Occidentale (Costa d’Avorio e Ghana). Utilizzata nell’industria dolciaria, cosmetica e farmaceutica (burro di cacao).',
                history7D: [8150, 8090, 8110, 8020, 7960, 7930, 7890],
                history1M: [8450, 8320, 8280, 8190, 8250, 8120, 8050, 7990, 7940, 7890],
                history1Y: [4800, 5600, 6900, 8900, 9500, 8700, 8200, 8400, 8150, 8050, 7950, 7890]
            },
            {
                id: 'caffe',
                name: 'Caffè Arabica',
                symbol: 'KC',
                category: 'Agricoltura',
                icon: '☕',
                accentGradient: 'from-orange-700 to-amber-900',
                badgeBg: 'bg-orange-100 text-orange-800 dark:bg-orange-900/50 dark:text-orange-300',
                priceUSD: 2.68,
                basePriceUSD: 2.68,
                unit: 'libbra',
                changePct: 2.15,
                volume: '51.8K contratti',
                exchange: 'ICE Futures',
                description: 'Una delle bevande più consumate al mondo. La varietà Arabica, coltivata soprattutto in Brasile e Colombia, rappresenta circa il 60% della produzione globale ed è molto sensibile alle condizioni climatiche.',
                history7D: [2.54, 2.57, 2.56, 2.60, 2.63, 2.65, 2.68],
                history1M: [2.42, 2.45, 2.48, 2.46, 2.51, 2.55, 2.59, 2.62, 2.65, 2.68],
                history1Y: [1.85, 1.92, 2.05, 2.18, 2.25, 2.34, 2.41, 2.49, 2.55, 2.60, 2.64, 2.68]
            },
            {
                id: 'carbone',
                name: 'Carbone Termico',
                symbol: 'NCF',
                category: 'Energia',
                icon: '🪨',
                accentGradient: 'from-neutral-700 to-stone-900',
                badgeBg: 'bg-neutral-200 text-neutral-800 dark:bg-neutral-800 dark:text-neutral-300',
                priceUSD: 138.50,
                basePriceUSD: 138.50,
                unit: 'tonnellata',
                changePct: -0.45,
                volume: '28.9K contratti',
                exchange: 'ICE Newcastle',
                description: 'Combustibile fossile impiegato principalmente per la generazione di energia elettrica nelle centrali termoelettriche e nella produzione di cemento e acciaio (carbone metallurgico).',
                history7D: [140.2, 139.8, 139.5, 140.1, 139.2, 138.9, 138.5],
                history1M: [144.0, 143.2, 142.5, 141.8, 141.0, 140.5, 139.9, 139.4, 138.9, 138.5],
                history1Y: [132.0, 130.5, 135.0, 142.0, 146.5, 144.0, 141.5, 143.0, 141.0, 140.0, 139.2, 138.5]
            },
            {
                id: 'cotone',
                name: 'Cotone',
                symbol: 'CT',
                category: 'Agricoltura',
                icon: '☁️',
                accentGradient: 'from-cyan-500 to-blue-500',
                badgeBg: 'bg-cyan-100 text-cyan-800 dark:bg-cyan-900/50 dark:text-cyan-300',
                priceUSD: 0.72,
                basePriceUSD: 0.72,
                unit: 'libbra',
                changePct: 0.42,
                volume: '31.2K contratti',
                exchange: 'ICE Futures',
                description: 'La fibra naturale più utilizzata nell’industria tessile e dell’abbigliamento mondiale. I semi di cotone sono inoltre impiegati per produrre olio alimentare e mangimi zootecnici.',
                history7D: [0.70, 0.71, 0.71, 0.70, 0.71, 0.72, 0.72],
                history1M: [0.69, 0.70, 0.69, 0.70, 0.71, 0.70, 0.71, 0.71, 0.72, 0.72],
                history1Y: [0.81, 0.84, 0.82, 0.78, 0.75, 0.73, 0.71, 0.70, 0.71, 0.71, 0.72, 0.72]
            },
            {
                id: 'ferro',
                name: 'Ferro (Minerale di Ferro)',
                symbol: 'TIO',
                category: 'Metalli Industriali',
                icon: '🏗️',
                accentGradient: 'from-red-600 to-orange-700',
                badgeBg: 'bg-red-100 text-red-800 dark:bg-red-900/50 dark:text-red-300',
                priceUSD: 104.80,
                basePriceUSD: 104.80,
                unit: 'tonnellata',
                changePct: 1.12,
                volume: '118.6K contratti',
                exchange: 'SGX / DCE',
                description: 'Materia prima essenziale per la produzione dell’acciaio (oltre il 98% del minerale estratto è destinato alle acciaierie). Termometro diretto dell’attività edilizia e infrastrutturale globale.',
                history7D: [101.5, 102.1, 101.9, 103.0, 103.8, 104.2, 104.8],
                history1M: [98.5, 99.2, 100.4, 101.0, 100.2, 101.8, 102.9, 103.5, 104.1, 104.8],
                history1Y: [118.0, 114.5, 109.0, 112.0, 115.5, 108.0, 104.0, 101.5, 102.5, 103.5, 104.2, 104.8]
            },
            {
                id: 'gas-naturale',
                name: 'Gas Naturale',
                symbol: 'NG',
                category: 'Energia',
                icon: '🔥',
                accentGradient: 'from-blue-500 to-cyan-600',
                badgeBg: 'bg-blue-100 text-blue-800 dark:bg-blue-900/50 dark:text-blue-300',
                priceUSD: 2.89,
                basePriceUSD: 2.89,
                unit: 'MMBtu',
                changePct: -2.03,
                volume: '195.4K contratti',
                exchange: 'NYMEX',
                description: 'Fonte energetica cruciale per il riscaldamento domestico, la generazione elettrica, l’industria chimica e la produzione di fertilizzanti. Altamente sensibile alle temperature stagionali e alle scorte.',
                history7D: [3.05, 3.01, 2.98, 2.95, 2.96, 2.92, 2.89],
                history1M: [2.65, 2.72, 2.80, 2.95, 3.08, 3.02, 2.98, 2.94, 2.91, 2.89],
                history1Y: [2.40, 2.15, 1.95, 2.10, 2.45, 2.65, 2.50, 2.35, 2.60, 2.75, 2.82, 2.89]
            },
            {
                id: 'grano',
                name: 'Grano (Frumento)',
                symbol: 'ZW',
                category: 'Agricoltura',
                icon: '🌾',
                accentGradient: 'from-yellow-500 to-amber-600',
                badgeBg: 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900/50 dark:text-yellow-300',
                priceUSD: 5.74,
                basePriceUSD: 5.74,
                unit: 'bushel',
                changePct: 0.70,
                volume: '76.2K contratti',
                exchange: 'CBOT',
                description: 'Cereale fondamentale per l’alimentazione umana globale (pane, pasta, prodotti da forno). Le quotazioni dipendono dai raccolti in Nord America, Europa e area del Mar Nero.',
                history7D: [5.62, 5.65, 5.64, 5.68, 5.70, 5.72, 5.74],
                history1M: [5.48, 5.52, 5.55, 5.50, 5.58, 5.63, 5.66, 5.69, 5.71, 5.74],
                history1Y: [6.15, 5.95, 5.80, 6.20, 6.45, 6.10, 5.85, 5.60, 5.65, 5.68, 5.71, 5.74]
            },
            {
                id: 'litio',
                name: 'Litio (Carbonato)',
                symbol: 'LTH',
                category: 'Metalli Industriali',
                icon: '🔋',
                accentGradient: 'from-teal-500 to-emerald-600',
                badgeBg: 'bg-teal-100 text-teal-800 dark:bg-teal-900/50 dark:text-teal-300',
                priceUSD: 11250.00,
                basePriceUSD: 11250.00,
                unit: 'tonnellata',
                changePct: -0.88,
                volume: '18.5K contratti',
                exchange: 'GFEX / LME',
                description: 'Elemento chiave della transizione energetica ("oro bianco"), indispensabile per la produzione di batterie agli ioni di litio per veicoli elettrici, smartphone e sistemi di accumulo energetico.',
                history7D: [11480, 11420, 11390, 11350, 11310, 11280, 11250],
                history1M: [11900, 11800, 11720, 11650, 11580, 11500, 11420, 11360, 11300, 11250],
                history1Y: [15200, 14500, 14100, 13800, 13200, 12800, 12400, 12000, 11750, 11500, 11380, 11250]
            },
            {
                id: 'mais',
                name: 'Mais',
                symbol: 'ZC',
                category: 'Agricoltura',
                icon: '🌽',
                accentGradient: 'from-lime-500 to-green-600',
                badgeBg: 'bg-lime-100 text-lime-800 dark:bg-lime-900/50 dark:text-lime-300',
                priceUSD: 4.32,
                basePriceUSD: 4.32,
                unit: 'bushel',
                changePct: 0.47,
                volume: '134.0K contratti',
                exchange: 'CBOT',
                description: 'Il cereale più prodotto al mondo per volume. Utilizzato per l’alimentazione zootecnica, la produzione di biocarburanti (bioetanolo), amidi industriali e prodotti alimentari.',
                history7D: [4.25, 4.27, 4.26, 4.28, 4.30, 4.31, 4.32],
                history1M: [4.15, 4.18, 4.20, 4.19, 4.22, 4.25, 4.27, 4.29, 4.30, 4.32],
                history1Y: [4.75, 4.60, 4.45, 4.55, 4.65, 4.40, 4.25, 4.18, 4.22, 4.26, 4.29, 4.32]
            },
            {
                id: 'nichel',
                name: 'Nichel',
                symbol: 'NID',
                category: 'Metalli Industriali',
                icon: '⚙️',
                accentGradient: 'from-emerald-600 to-teal-700',
                badgeBg: 'bg-emerald-100 text-emerald-800 dark:bg-emerald-900/50 dark:text-emerald-300',
                priceUSD: 16120.00,
                basePriceUSD: 16120.00,
                unit: 'tonnellata',
                changePct: 1.38,
                volume: '41.7K contratti',
                exchange: 'LME',
                description: 'Metallo strategico usato per circa due terzi nella produzione di acciaio inossidabile e, in quota crescente, nei catodi delle batterie ad alta densità energetica per veicoli elettrici.',
                history7D: [15750, 15820, 15890, 15910, 15980, 16050, 16120],
                history1M: [15400, 15520, 15600, 15580, 15710, 15800, 15890, 15960, 16040, 16120],
                history1Y: [16800, 16500, 17200, 18500, 17900, 17100, 16400, 16100, 15950, 16020, 16080, 16120]
            },
            {
                id: 'oro',
                name: 'Oro',
                symbol: 'XAU',
                category: 'Metalli Preziosi',
                icon: '👑',
                accentGradient: 'from-amber-400 via-yellow-500 to-orange-500',
                badgeBg: 'bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300',
                priceUSD: 2745.50,
                basePriceUSD: 2745.50,
                unit: 'oncia',
                changePct: 1.24,
                volume: '215.8K contratti',
                exchange: 'COMEX / LBMA',
                description: 'Il bene rifugio per eccellenza contro inflazione e instabilità geopolitica. Riserve delle banche centrali, gioielleria di alta gamma e microelettronica di precisione.',
                history7D: [2695, 2708, 2712, 2720, 2728, 2736, 2745.5],
                history1M: [2610, 2635, 2650, 2642, 2670, 2690, 2705, 2720, 2732, 2745.5],
                history1Y: [2040, 2080, 2190, 2320, 2380, 2350, 2440, 2510, 2590, 2650, 2700, 2745.5]
            },
            {
                id: 'palladio',
                name: 'Palladio',
                symbol: 'XPD',
                category: 'Metalli Preziosi',
                icon: '💎',
                accentGradient: 'from-violet-500 to-purple-600',
                badgeBg: 'bg-violet-100 text-violet-800 dark:bg-violet-900/50 dark:text-violet-300',
                priceUSD: 1085.00,
                basePriceUSD: 1085.00,
                unit: 'oncia',
                changePct: -0.64,
                volume: '14.2K contratti',
                exchange: 'NYMEX',
                description: 'Metallo del gruppo del platino impiegato prevalentemente nei convertitori catalitici delle auto a benzina per ridurre le emissioni nocive, oltre che in odontoiatria ed elettronica.',
                history7D: [1102, 1098, 1095, 1099, 1092, 1088, 1085],
                history1M: [1040, 1065, 1090, 1115, 1105, 1100, 1095, 1092, 1088, 1085],
                history1Y: [1150, 1020, 1050, 1010, 980, 960, 990, 1020, 1060, 1095, 1090, 1085]
            },
            {
                id: 'petrolio-brent',
                name: 'Petrolio Brent',
                symbol: 'BZ',
                category: 'Energia',
                icon: '🛢️',
                accentGradient: 'from-slate-800 via-indigo-900 to-slate-900',
                badgeBg: 'bg-indigo-100 text-indigo-800 dark:bg-indigo-900/50 dark:text-indigo-300',
                priceUSD: 74.60,
                basePriceUSD: 74.60,
                unit: 'barile',
                changePct: 0.95,
                volume: '312.5K contratti',
                exchange: 'ICE Europe',
                description: 'Greggio di riferimento internazionale estratto nel Mare del Nord. Determina il prezzo di circa due terzi del petrolio scambiato a livello mondiale, inclusi i mercati europei.',
                history7D: [73.10, 73.45, 73.20, 73.80, 74.10, 74.30, 74.60],
                history1M: [71.80, 72.40, 73.90, 75.20, 74.50, 73.80, 74.00, 74.20, 74.40, 74.60],
                history1Y: [78.50, 81.20, 84.50, 87.00, 83.40, 82.00, 79.50, 76.80, 74.20, 75.10, 74.80, 74.60]
            },
            {
                id: 'petrolio-wti',
                name: 'Petrolio WTI',
                symbol: 'CL',
                category: 'Energia',
                icon: '⛽',
                accentGradient: 'from-rose-600 to-orange-600',
                badgeBg: 'bg-rose-100 text-rose-800 dark:bg-rose-900/50 dark:text-rose-300',
                priceUSD: 70.85,
                basePriceUSD: 70.85,
                unit: 'barile',
                changePct: 0.88,
                volume: '389.1K contratti',
                exchange: 'NYMEX',
                description: 'West Texas Intermediate: greggio leggero e dolce (a basso contenuto di zolfo) estratto negli Stati Uniti. È il benchmark principale per il mercato energetico nordamericano.',
                history7D: [69.40, 69.75, 69.55, 70.10, 70.35, 70.60, 70.85],
                history1M: [68.20, 68.80, 70.10, 71.40, 70.70, 70.00, 70.25, 70.45, 70.65, 70.85],
                history1Y: [73.80, 76.50, 80.10, 82.80, 79.00, 77.80, 75.20, 72.90, 70.40, 71.20, 71.00, 70.85]
            },
            {
                id: 'platino',
                name: 'Platino',
                symbol: 'XPT',
                category: 'Metalli Preziosi',
                icon: '💍',
                accentGradient: 'from-indigo-500 to-blue-600',
                badgeBg: 'bg-indigo-100 text-indigo-800 dark:bg-indigo-900/50 dark:text-indigo-300',
                priceUSD: 998.40,
                basePriceUSD: 998.40,
                unit: 'oncia',
                changePct: 0.54,
                volume: '26.4K contratti',
                exchange: 'NYMEX',
                description: 'Metallo nobile estremamente raro e denso. Utilizzato in alta gioielleria, marmitte catalitiche diesel, celle a combustibile a idrogeno verde e apparecchiature chimiche.',
                history7D: [985.0, 988.5, 987.0, 991.2, 994.0, 996.1, 998.4],
                history1M: [965.0, 972.0, 980.0, 978.0, 984.0, 989.0, 992.0, 994.5, 996.5, 998.4],
                history1Y: [920.0, 905.0, 935.0, 960.0, 1015.0, 990.0, 975.0, 965.0, 980.0, 990.0, 995.0, 998.4]
            },
            {
                id: 'rame',
                name: 'Rame',
                symbol: 'HG',
                category: 'Metalli Industriali',
                icon: '🔌',
                accentGradient: 'from-orange-500 to-red-600',
                badgeBg: 'bg-orange-100 text-orange-800 dark:bg-orange-900/50 dark:text-orange-300',
                priceUSD: 4.38,
                basePriceUSD: 4.38,
                unit: 'libbra',
                changePct: 1.86,
                volume: '164.7K contratti',
                exchange: 'COMEX / LME',
                description: 'Soprannominato "Dottor Rame" per la sua capacità di anticipare la salute dell’economia globale. Pilastro dell’elettrificazione, cavi, energie rinnovabili, edilizia e motori elettrici.',
                history7D: [4.24, 4.27, 4.26, 4.30, 4.33, 4.35, 4.38],
                history1M: [4.12, 4.16, 4.20, 4.18, 4.23, 4.27, 4.30, 4.33, 4.36, 4.38],
                history1Y: [3.85, 3.92, 4.08, 4.35, 4.65, 4.48, 4.30, 4.18, 4.25, 4.31, 4.35, 4.38]
            },
            {
                id: 'soia',
                name: 'Soia',
                symbol: 'ZS',
                category: 'Agricoltura',
                icon: '🌱',
                accentGradient: 'from-green-500 to-emerald-600',
                badgeBg: 'bg-green-100 text-green-800 dark:bg-green-900/50 dark:text-green-300',
                priceUSD: 10.12,
                basePriceUSD: 10.12,
                unit: 'bushel',
                changePct: -0.39,
                volume: '108.9K contratti',
                exchange: 'CBOT',
                description: 'Leguminosa ad altissimo contenuto proteico. Trasformata in farina proteica per allevamenti, olio vegetale alimentare e biodiesel. Principali esportatori: Brasile e Stati Uniti.',
                history7D: [10.22, 10.19, 10.20, 10.17, 10.15, 10.14, 10.12],
                history1M: [10.35, 10.30, 10.28, 10.24, 10.26, 10.21, 10.18, 10.16, 10.14, 10.12],
                history1Y: [11.80, 11.50, 11.65, 11.90, 11.40, 10.95, 10.45, 10.10, 10.25, 10.20, 10.15, 10.12]
            },
            {
                id: 'zucchero',
                name: 'Zucchero Grezzo',
                symbol: 'SB',
                category: 'Agricoltura',
                icon: '🍬',
                accentGradient: 'from-pink-500 to-rose-500',
                badgeBg: 'bg-pink-100 text-pink-800 dark:bg-pink-900/50 dark:text-pink-300',
                priceUSD: 0.22,
                basePriceUSD: 0.22,
                unit: 'libbra',
                changePct: 0.92,
                volume: '88.3K contratti',
                exchange: 'ICE Futures',
                description: 'Estratto principalmente dalla canna da zucchero (Brasile, India) e dalla barbabietola. Oltre all’industria alimentare e delle bevande, è strettamente legato alla produzione di etanolo.',
                history7D: [0.21, 0.21, 0.22, 0.21, 0.22, 0.22, 0.22],
                history1M: [0.20, 0.20, 0.21, 0.21, 0.21, 0.22, 0.21, 0.22, 0.22, 0.22],
                history1Y: [0.23, 0.22, 0.21, 0.20, 0.19, 0.20, 0.21, 0.21, 0.22, 0.22, 0.22, 0.22]
            }
        ];

        // Stato dell'applicazione
        let state = {
            commodities: [],
            currency: 'USD', // 'USD' | 'EUR'
            category: 'Tutti',
            searchQuery: '',
            favoritesOnly: false,
            favorites: ['oro', 'petrolio-brent', 'gas-naturale', 'rame'],
            isLive: true,
            selectedModalId: null,
            chartTimeframe: '7G',
            darkMode: false
        };

        let liveInterval = null;
        let currentChartPoints = []; // Per tooltip interattivo sul canvas

        /**
         * INIZIALIZZAZIONE
         */
        window.addEventListener('DOMContentLoaded', () => {
            loadSavedState();
            sortCommoditiesAlphabetically();
            updateCategoryCounts();
            updateTimestamp();
            renderAll();
            startLiveTicker();
        });

        /**
         * Carica eventuali preferiti, prezzi personalizzati e preferenze da localStorage
         */
        function loadSavedState() {
            try {
                const savedFavs = localStorage.getItem('cp_favorites');
                if (savedFavs) state.favorites = JSON.parse(savedFavs);

                const savedCurrency = localStorage.getItem('cp_currency');
                if (savedCurrency === 'EUR' || savedCurrency === 'USD') {
                    state.currency = savedCurrency;
                }

                const savedTheme = localStorage.getItem('cp_dark');
                if (savedTheme === 'true') {
                    state.darkMode = true;
                    document.documentElement.classList.add('dark');
                }

                const customPrices = JSON.parse(localStorage.getItem('cp_custom_prices') || '{}');

                state.commodities = INITIAL_COMMODITIES.map(item => {
                    const customUSD = customPrices[item.id];
                    const hasCustom = typeof customUSD === 'number' && !isNaN(customUSD);
                    const price = hasCustom ? customUSD : item.priceUSD;
                    return {
                        ...item,
                        priceUSD: price,
                        isCustomPrice: hasCustom,
                        flashDirection: null
                    };
                });
            } catch (e) {
                state.commodities = INITIAL_COMMODITIES.map(item => ({ ...item, isCustomPrice: false, flashDirection: null }));
            }
            updateCurrencyButtonsUI();
            updateThemeIconUI();
        }

        function saveStateToStorage() {
            try {
                localStorage.setItem('cp_favorites', JSON.stringify(state.favorites));
                localStorage.setItem('cp_currency', state.currency);
                localStorage.setItem('cp_dark', state.darkMode ? 'true' : 'false');

                const customPrices = {};
                state.commodities.forEach(c => {
                    if (c.isCustomPrice) {
                        customPrices[c.id] = c.priceUSD;
                    }
                });
                localStorage.setItem('cp_custom_prices', JSON.stringify(customPrices));
            } catch (e) {
                // Ignora errori storage in ambienti sandbox
            }
        }

        /**
         * ORDINAMENTO RIGOROSAMENTE ALFABETICO IN ITALIANO (A -> Z)
         */
        function sortCommoditiesAlphabetically() {
            state.commodities.sort((a, b) => a.name.localeCompare(b.name, 'it', { sensitivity: 'base' }));
        }

        /**
         * FORMATTAZIONE VALUTA E PREZZI
         */
        function convertPrice(priceUSD) {
            return state.currency === 'EUR' ? priceUSD * EUR_RATE : priceUSD;
        }

        function formatPrice(priceUSD, includeSymbol = true) {
            const val = convertPrice(priceUSD);
            const symbol = state.currency === 'EUR' ? '€' : '$';
            // Usa 2 decimali, o 3 se il prezzo è molto basso (< 1)
            const decimals = val < 1 ? 3 : 2;
            const formatted = val.toLocaleString('it-IT', {
                minimumFractionDigits: decimals,
                maximumFractionDigits: decimals
            });
            return includeSymbol ? `${symbol} ${formatted}` : formatted;
        }

        function formatSignedChange(priceUSD, changePct) {
            const val = convertPrice(priceUSD);
            const prevVal = val / (1 + (changePct / 100));
            const diff = val - prevVal;
            const symbol = state.currency === 'EUR' ? '€' : '$';
            const decimals = val < 1 ? 3 : 2;
            const sign = diff >= 0 ? '+' : '-';
            const absDiff = Math.abs(diff).toLocaleString('it-IT', {
                minimumFractionDigits: decimals,
                maximumFractionDigits: decimals
            });
            return `${sign}${symbol}${absDiff}`;
        }

        /**
         * RENDERING COMPLETO DELL'INTERFACCIA
         */
        function renderAll() {
            renderSummaryCards();
            renderCommoditiesGrid();
            if (state.selectedModalId) {
                updateModalContent(state.selectedModalId);
            }
        }

        /**
         * Renderizza i box riepilogativi in alto (Migliore, Peggiore, Preferiti)
         */
        function renderSummaryCards() {
            if (state.commodities.length === 0) return;

            // Trova migliore e peggiore variazione percentuale
            let best = state.commodities[0];
            let worst = state.commodities[0];

            state.commodities.forEach(item => {
                if (item.changePct > best.changePct) best = item;
                if (item.changePct < worst.changePct) worst = item;
            });

            // Migliore
            const bestEl = document.getElementById('summary-best');
            bestEl.dataset.id = best.id;
            document.getElementById('best-name').textContent = best.name;
            document.getElementById('best-symbol').textContent = best.symbol;
            document.getElementById('best-price').textContent = `${formatPrice(best.priceUSD)} / ${best.unit}`;
            document.getElementById('best-change').textContent = `▲ +${best.changePct.toFixed(2).replace('.', ',')}%`;

            // Peggiore
            const worstEl = document.getElementById('summary-worst');
            worstEl.dataset.id = worst.id;
            document.getElementById('worst-name').textContent = worst.name;
            document.getElementById('worst-symbol').textContent = worst.symbol;
            document.getElementById('worst-price').textContent = `${formatPrice(worst.priceUSD)} / ${worst.unit}`;
            const worstSign = worst.changePct >= 0 ? '▲ +' : '▼ ';
            document.getElementById('worst-change').textContent = `${worstSign}${worst.changePct.toFixed(2).replace('.', ',')}%`;

            // Preferiti
            const favContainer = document.getElementById('favorites-pills');
            const favItems = state.commodities
                .filter(c => state.favorites.includes(c.id))
                .sort((a, b) => a.name.localeCompare(b.name, 'it'));

            if (favItems.length === 0) {
                favContainer.innerHTML = `<span class="text-xs text-amber-100/90 italic">Clicca sulla stellina ★ di una card per aggiungerla qui.</span>`;
            } else {
                favContainer.innerHTML = favItems.map(item => `
                    <button onclick="openModalById('${item.id}')" class="inline-flex items-center gap-1.5 bg-white/20 hover:bg-white/30 backdrop-blur-sm px-2.5 py-1 rounded-lg text-xs font-semibold transition-all">
                        <span>${item.icon}</span>
                        <span>${item.name}</span>
                        <span class="font-mono text-[11px] opacity-90">${formatPrice(item.priceUSD)}</span>
                    </button>
                `).join('');
            }

            // Aggiorna testo bottone filtro preferiti
            const btnFavFilter = document.getElementById('btn-filter-fav');
            if (state.favoritesOnly) {
                btnFavFilter.textContent = 'Mostra tutti';
                btnFavFilter.classList.add('bg-white', 'text-orange-600');
                btnFavFilter.classList.remove('bg-white/20', 'text-white');
            } else {
                btnFavFilter.textContent = `Solo preferiti (${favItems.length})`;
                btnFavFilter.classList.remove('bg-white', 'text-orange-600');
                btnFavFilter.classList.add('bg-white/20', 'text-white');
            }
        }

        /**
         * Genera SVG Mini Sparkline per ogni card
         */
        function generateSparklineSVG(dataPoints, isPositive) {
            if (!dataPoints || dataPoints.length < 2) return '';
            const width = 110;
            const height = 36;
            const padding = 3;

            const min = Math.min(...dataPoints);
            const max = Math.max(...dataPoints);
            const range = max - min || 1;

            const points = dataPoints.map((val, idx) => {
                const x = padding + (idx / (dataPoints.length - 1)) * (width - padding * 2);
                const y = height - padding - ((val - min) / range) * (height - padding * 2);
                return `${x.toFixed(1)},${y.toFixed(1)}`;
            });

            const polylinePoints = points.join(' ');
            const areaPoints = `${padding},${height} ${polylinePoints} ${width - padding},${height}`;
            const strokeColor = isPositive ? '#10b981' : '#f43f5e';
            const fillId = isPositive ? 'grad-up' : 'grad-down';

            return `
                <svg viewBox="0 0 ${width} ${height}" class="w-28 h-9 overflow-visible" aria-hidden="true">
                    <defs>
                        <linearGradient id="${fillId}" x1="0" y1="0" x2="0" y2="1">
                            <stop offset="0%" stop-color="${strokeColor}" stop-opacity="0.28"/>
                            <stop offset="100%" stop-color="${strokeColor}" stop-opacity="0.0"/>
                        </linearGradient>
                    </defs>
                    <polygon points="${areaPoints}" fill="url(#${fillId})" />
                    <polyline fill="none" stroke="${strokeColor}" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" points="${polylinePoints}" />
                    <circle cx="${points[points.length - 1].split(',')[0]}" cy="${points[points.length - 1].split(',')[1]}" r="2.8" fill="${strokeColor}" />
                </svg>
            `;
        }

        /**
         * Renderizza la griglia delle materie prime mantenendo l'ordine alfabetico
         */
        function renderCommoditiesGrid() {
            const grid = document.getElementById('commodities-grid');
            const emptyState = document.getElementById('empty-state');
            const resultsCount = document.getElementById('results-count');

            // Filtra mantenendo l'ordine alfabetico già presente in state.commodities
            const filtered = state.commodities.filter(item => {
                const matchesCat = state.category === 'Tutti' || item.category === state.category;
                const q = state.searchQuery.trim().toLowerCase();
                const matchesSearch = !q ||
                    item.name.toLowerCase().includes(q) ||
                    item.symbol.toLowerCase().includes(q) ||
                    item.category.toLowerCase().includes(q);
                const matchesFav = !state.favoritesOnly || state.favorites.includes(item.id);
                return matchesCat && matchesSearch && matchesFav;
            });

            resultsCount.textContent = `${filtered.length} ${filtered.length === 1 ? 'materia prima visualizzata' : 'materie prime visualizzate'}`;

            if (filtered.length === 0) {
                grid.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');

            grid.innerHTML = filtered.map(item => {
                const isPos = item.changePct >= 0;
                const isFav = state.favorites.includes(item.id);
                const changeColorClass = isPos
                    ? 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-950/60 dark:text-emerald-300 dark:border-emerald-800/60'
                    : 'bg-rose-50 text-rose-700 border-rose-200 dark:bg-rose-950/60 dark:text-rose-300 dark:border-rose-800/60';
                const arrow = isPos ? '▲' : '▼';
                const sign = isPos ? '+' : '';
                const flashClass = item.flashDirection === 'up'
                    ? 'animate-flash-green'
                    : item.flashDirection === 'down'
                        ? 'animate-flash-red'
                        : '';

                return `
                    <article
                        onclick="openModalById('${item.id}')"
                        class="group relative bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/90 dark:border-slate-800 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-200 cursor-pointer overflow-hidden flex flex-col justify-between ${flashClass}"
                    >
                        <!-- Barra superiore colorata distintiva -->
                        <div class="h-1.5 w-full bg-gradient-to-r ${item.accentGradient}"></div>

                        <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between space-y-4">
                            <!-- Top Row: Icona, Nome, Ticker, Stellina -->
                            <div class="flex items-start justify-between gap-2">
                                <div class="flex items-center gap-3 min-w-0">
                                    <div class="w-11 h-11 rounded-xl bg-gradient-to-br ${item.accentGradient} text-white flex items-center justify-center text-xl shadow-sm shrink-0">
                                        ${item.icon}
                                    </div>
                                    <div class="min-w-0">
                                        <div class="flex items-center gap-1.5">
                                            <h3 class="font-bold text-base text-slate-900 dark:text-white truncate group-hover:text-indigo-600 dark:group-hover:text-indigo-400 transition-colors">
                                                ${item.name}
                                            </h3>
                                        </div>
                                        <div class="flex items-center gap-1.5 mt-0.5 flex-wrap">
                                            <span class="text-[11px] font-mono font-bold px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">
                                                ${item.symbol}
                                            </span>
                                            <span class="text-[11px] font-medium px-2 py-0.5 rounded-full ${item.badgeBg}">
                                                ${item.category}
                                            </span>
                                        </div>
                                    </div>
                                </div>

                                <!-- Bottone Preferito (Stellina) -->
                                <button
                                    type="button"
                                    onclick="event.stopPropagation(); toggleFavorite('${item.id}')"
                                    aria-label="${isFav ? 'Rimuovi dai preferiti' : 'Aggiungi ai preferiti'}"
                                    class="p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors shrink-0"
                                >
                                    <i class="${isFav ? 'ph-fill text-amber-400' : 'ph-bold text-slate-300 dark:text-slate-600 hover:text-amber-400'} ph-star text-lg"></i>
                                </button>
                            </div>

                            <!-- Middle Row: Prezzo Grande & Unità di misura -->
                            <div>
                                <div class="flex items-baseline justify-between gap-2">
                                    <div>
                                        <span class="text-2xl font-extrabold font-mono tabular-nums tracking-tight text-slate-900 dark:text-white">
                                            ${formatPrice(item.priceUSD)}
                                        </span>
                                        <span class="text-xs font-medium text-slate-500 dark:text-slate-400 ml-1">
                                            / ${item.unit}
                                        </span>
                                    </div>
                                    ${item.isCustomPrice ? `
                                        <span title="Prezzo impostato manualmente" class="text-[10px] font-bold uppercase px-1.5 py-0.5 rounded bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300">
                                            Manuale
                                        </span>
                                    ` : ''}
                                </div>
                            </div>

                            <!-- Bottom Row: Variazione %/Assoluta + Sparkline -->
                            <div class="pt-3 border-t border-slate-100 dark:border-slate-800/80 flex items-center justify-between gap-2">
                                <div class="space-y-0.5">
                                    <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg text-xs font-mono font-bold border ${changeColorClass}">
                                        ${arrow} ${sign}${item.changePct.toFixed(2).replace('.', ',')}%
                                    </span>
                                    <span class="block text-[11px] font-mono text-slate-500 dark:text-slate-400 pl-0.5">
                                        ${formatSignedChange(item.priceUSD, item.changePct)} oggi
                                    </span>
                                </div>

                                <!-- Mini Grafico Sparkline -->
                                <div class="shrink-0">
                                    ${generateSparklineSVG(item.history7D, isPos)}
                                </div>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        /**
         * AGGIORNAMENTO PREZZI SIMULATO (LIVE TICKER E REFRESH MANUALE)
         */
        function simulateMarketTick(intensity = 0.0025) {
            state.commodities.forEach(item => {
                // Non sovrascrivere se l'utente ha bloccato un prezzo manuale
                if (item.isCustomPrice) {
                    item.flashDirection = null;
                    return;
                }

                // Piccola oscillazione casuale realistica
                const randomDelta = (Math.random() - 0.49) * 2 * intensity;
                const oldPrice = item.priceUSD;
                const newPrice = Math.max(0.01, oldPrice * (1 + randomDelta));

                item.priceUSD = newPrice;
                item.changePct = parseFloat((item.changePct + randomDelta * 100).toFixed(2));
                item.flashDirection = newPrice > oldPrice ? 'up' : newPrice < oldPrice ? 'down' : null;

                // Aggiorna l'ultimo punto dello storico 7G
                if (item.history7D && item.history7D.length > 0) {
                    item.history7D[item.history7D.length - 1] = newPrice;
                }
            });

            updateTimestamp();
            renderAll();

            // Pulisci classe flash dopo l'animazione
            setTimeout(() => {
                state.commodities.forEach(c => c.flashDirection = null);
            }, 850);
        }

        function startLiveTicker() {
            if (liveInterval) clearInterval(liveInterval);
            liveInterval = setInterval(() => {
                if (state.isLive) {
                    simulateMarketTick(0.0018);
                }
            }, 3500);
        }

        function toggleLiveMode() {
            state.isLive = !state.isLive;
            const btn = document.getElementById('btn-live-toggle');
            const label = document.getElementById('live-label');
            const ping = document.getElementById('live-ping');
            const statusDot = document.getElementById('status-dot');

            if (state.isLive) {
                btn.className = 'flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-bold border transition-all bg-emerald-50 border-emerald-200 text-emerald-700 dark:bg-emerald-950/50 dark:border-emerald-800 dark:text-emerald-300 shadow-sm hover:shadow';
                label.textContent = 'Live Ticker: ON';
                ping.classList.remove('hidden');
                statusDot.className = 'w-2 h-2 rounded-full bg-emerald-500 inline-block';
                showToast('Live Ticker attivato: oscillazioni in tempo reale attive.', 'success');
            } else {
                btn.className = 'flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-bold border transition-all bg-slate-100 border-slate-200 text-slate-600 dark:bg-slate-800 dark:border-slate-700 dark:text-slate-400';
                label.textContent = 'Live Ticker: OFF';
                ping.classList.add('hidden');
                statusDot.className = 'w-2 h-2 rounded-full bg-slate-400 inline-block';
                showToast('Live Ticker in pausa.', 'info');
            }
        }

        function manualRefresh() {
            const icon = document.getElementById('refresh-icon');
            icon.classList.add('animate-spin');
            simulateMarketTick(0.006);
            showToast('Quotazioni aggiornate con successo!', 'success');
            setTimeout(() => {
                icon.classList.remove('animate-spin');
            }, 600);
        }

        function updateTimestamp() {
            const now = new Date();
            const timeStr = now.toLocaleTimeString('it-IT', {
                hour: '2-digit',
                minute: '2-digit',
                second: '2-digit'
            });
            const el = document.getElementById('last-updated-time');
            if (el) el.textContent = timeStr;
        }

        /**
         * FILTRI, RICERCA E VALUTA
         */
        function setCurrency(curr) {
            state.currency = curr;
            saveStateToStorage();
            updateCurrencyButtonsUI();
            renderAll();
        }

        function updateCurrencyButtonsUI() {
            const btnUsd = document.getElementById('btn-usd');
            const btnEur = document.getElementById('btn-eur');
            const activeClass = 'px-3 py-1.5 rounded-lg text-xs font-bold transition-all bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm';
            const inactiveClass = 'px-3 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white';

            if (state.currency === 'USD') {
                btnUsd.className = activeClass;
                btnEur.className = inactiveClass;
            } else {
                btnEur.className = activeClass;
                btnUsd.className = inactiveClass;
            }
        }

        function setCategory(cat) {
            state.category = cat;
            document.querySelectorAll('.cat-btn').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.className = 'cat-btn active shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-indigo-600 text-white shadow-sm';
                } else {
                    btn.className = 'cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold transition-all bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700';
                }
            });
            renderCommoditiesGrid();
        }

        function updateCategoryCounts() {
            const counts = {
                'Tutti': state.commodities.length,
                'Energia': 0,
                'Metalli Preziosi': 0,
                'Metalli Industriali': 0,
                'Agricoltura': 0
            };
            state.commodities.forEach(c => {
                if (counts[c.category] !== undefined) counts[c.category]++;
            });
            document.querySelectorAll('.cat-btn').forEach(btn => {
                const cat = btn.dataset.cat;
                if (cat === 'Tutti') {
                    btn.textContent = `🌍 Tutti (${counts['Tutti']})`;
                }
            });
        }

        function handleSearch(val) {
            state.searchQuery = val;
            const clearBtn = document.getElementById('clear-search');
            if (val.length > 0) {
                clearBtn.classList.remove('hidden');
            } else {
                clearBtn.classList.add('hidden');
            }
            renderCommoditiesGrid();
        }

        function clearSearch() {
            const input = document.getElementById('search-input');
            input.value = '';
            handleSearch('');
            input.focus();
        }

        function toggleFavoritesOnly() {
            state.favoritesOnly = !state.favoritesOnly;
            renderSummaryCards();
            renderCommoditiesGrid();
        }

        function resetAllFilters() {
            state.category = 'Tutti';
            state.searchQuery = '';
            state.favoritesOnly = false;
            document.getElementById('search-input').value = '';
            document.getElementById('clear-search').classList.add('hidden');
            setCategory('Tutti');
            renderSummaryCards();
        }

        function toggleFavorite(id) {
            const idx = state.favorites.indexOf(id);
            const item = state.commodities.find(c => c.id === id);
            if (idx > -1) {
                state.favorites.splice(idx, 1);
                if (item) showToast(`${item.name} rimosso dai preferiti.`, 'info');
            } else {
                state.favorites.push(id);
                if (item) showToast(`${item.name} aggiunto ai preferiti ★`, 'success');
            }
            saveStateToStorage();
            renderAll();
        }

        /**
         * MODALE DI DETTAGLIO & GRAFICO STORICO INTERATTIVO
         */
        function openModalById(id) {
            const item = state.commodities.find(c => c.id === id);
            if (!item) return;

            state.selectedModalId = id;
            const modal = document.getElementById('detail-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';

            updateModalContent(id);
        }

        function closeModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
            state.selectedModalId = null;
        }

        // Chiudi modale cliccando fuori o premendo ESC
        document.getElementById('detail-modal').addEventListener('click', (e) => {
            if (e.target.id === 'detail-modal') closeModal();
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && state.selectedModalId) closeModal();
        });

        function toggleFavoriteFromModal() {
            if (state.selectedModalId) {
                toggleFavorite(state.selectedModalId);
            }
        }

        function updateModalContent(id) {
            const item = state.commodities.find(c => c.id === id);
            if (!item) return;

            const isPos = item.changePct >= 0;
            const isFav = state.favorites.includes(item.id);

            // Header
            document.getElementById('modal-header-bg').className = `p-5 sm:p-6 text-white bg-gradient-to-r ${item.accentGradient} flex items-start justify-between gap-4`;
            document.getElementById('modal-icon').textContent = item.icon;
            document.getElementById('modal-title').textContent = item.name;
            document.getElementById('modal-ticker').textContent = item.symbol;
            document.getElementById('modal-category-badge').textContent = item.category;
            document.getElementById('modal-unit-subtitle').textContent = `Borsa: ${item.exchange} • Unità di misura: ${item.unit}`;

            // Icona preferito nella modale
            const favIcon = document.getElementById('modal-fav-icon');
            favIcon.className = isFav ? 'ph-fill ph-star text-xl text-amber-300' : 'ph-bold ph-star text-xl text-white';

            // Prezzo e variazione
            document.getElementById('modal-price').textContent = formatPrice(item.priceUSD);
            document.getElementById('modal-unit').textContent = `/ ${item.unit}`;

            const changeBadge = document.getElementById('modal-change-badge');
            const arrow = isPos ? '▲' : '▼';
            const sign = isPos ? '+' : '';
            changeBadge.textContent = `${arrow} ${sign}${item.changePct.toFixed(2).replace('.', ',')}% (${formatSignedChange(item.priceUSD, item.changePct)})`;
            changeBadge.className = isPos
                ? 'inline-flex items-center gap-1 text-xs font-mono font-bold px-2.5 py-0.5 rounded-lg bg-emerald-100 text-emerald-700 dark:bg-emerald-950 dark:text-emerald-300'
                : 'inline-flex items-center gap-1 text-xs font-mono font-bold px-2.5 py-0.5 rounded-lg bg-rose-100 text-rose-700 dark:bg-rose-950 dark:text-rose-300';

            // Tag prezzo manuale
            const customTag = document.getElementById('modal-custom-tag');
            const resetBtn = document.getElementById('btn-reset-price');
            if (item.isCustomPrice) {
                customTag.classList.remove('hidden');
                resetBtn.classList.remove('hidden');
            } else {
                customTag.classList.add('hidden');
                resetBtn.classList.add('hidden');
            }

            // Input modifica manuale
            document.getElementById('manual-currency-label').textContent = state.currency;
            const inputEl = document.getElementById('manual-price-input');
            if (document.activeElement !== inputEl) {
                inputEl.placeholder = convertPrice(item.priceUSD).toFixed(2);
            }

            // Statistiche giornaliere derivate
            const lowUSD = item.priceUSD * 0.986;
            const highUSD = item.priceUSD * 1.014;
            document.getElementById('modal-low').textContent = formatPrice(lowUSD);
            document.getElementById('modal-high').textContent = formatPrice(highUSD);
            document.getElementById('modal-volume').textContent = item.volume;
            document.getElementById('modal-exchange').textContent = item.exchange;
            document.getElementById('modal-description').textContent = item.description;

            // Disegna grafico storico
            drawHistoryChart(item);
        }

        /**
         * Modifica manuale del prezzo da parte dell'utente
         */
        function applyManualPrice() {
            if (!state.selectedModalId) return;
            const input = document.getElementById('manual-price-input');
            const rawVal = parseFloat(input.value);

            if (isNaN(rawVal) || rawVal <= 0) {
                showToast('Inserisci un valore numerico valido maggiore di zero.', 'error');
                return;
            }

            const item = state.commodities.find(c => c.id === state.selectedModalId);
            if (!item) return;

            // Converti in USD se l'utente sta visualizzando in EUR
            const priceInUSD = state.currency === 'EUR' ? rawVal / EUR_RATE : rawVal;
            const pctDiff = ((priceInUSD - item.basePriceUSD) / item.basePriceUSD) * 100;

            item.priceUSD = priceInUSD;
            item.changePct = parseFloat(pctDiff.toFixed(2));
            item.isCustomPrice = true;
            if (item.history7D && item.history7D.length > 0) {
                item.history7D[item.history7D.length - 1] = priceInUSD;
            }

            input.value = '';
            saveStateToStorage();
            renderAll();
            showToast(`Prezzo personalizzato salvato per ${item.name}!`, 'success');
        }

        function resetSinglePrice() {
            if (!state.selectedModalId) return;
            const item = state.commodities.find(c => c.id === state.selectedModalId);
            if (!item) return;

            const original = INITIAL_COMMODITIES.find(c => c.id === item.id);
            if (original) {
                item.priceUSD = original.basePriceUSD;
                item.changePct = original.changePct;
                item.isCustomPrice = false;
                item.history7D = [...original.history7D];
            }

            saveStateToStorage();
            renderAll();
            showToast(`Quotazione automatica ripristinata per ${item.name}.`, 'info');
        }

        /**
         * GRAFICO STORICO INTERATTIVO SU CANVAS
         */
        function setChartTimeframe(tf) {
            state.chartTimeframe = tf;
            document.querySelectorAll('.tf-btn').forEach(btn => {
                if (btn.dataset.tf === tf) {
                    btn.className = 'tf-btn px-2.5 py-1 rounded-lg text-xs font-bold bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm';
                } else {
                    btn.className = 'tf-btn px-2.5 py-1 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-400';
                }
            });
            if (state.selectedModalId) {
                const item = state.commodities.find(c => c.id === state.selectedModalId);
                if (item) drawHistoryChart(item);
            }
        }

        function drawHistoryChart(item) {
            const canvas = document.getElementById('history-canvas');
            if (!canvas) return;

            // Adatta dimensioni al contenitore per nitidezza Retina
            const rect = canvas.parentElement.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            canvas.width = (rect.width - 24) * dpr;
            canvas.height = (rect.height - 24) * dpr;

            const ctx = canvas.getContext('2d');
            ctx.scale(dpr, dpr);

            const width = rect.width - 24;
            const height = rect.height - 24;

            let rawSeries = item.history7D;
            let labels = ['6g fa', '5g fa', '4g fa', '3g fa', '2g fa', 'Ieri', 'Oggi'];

            if (state.chartTimeframe === '1M') {
                rawSeries = item.history1M;
                labels = rawSeries.map((_, i) => i === rawSeries.length - 1 ? 'Oggi' : `-${(rawSeries.length - 1 - i) * 3}g`);
            } else if (state.chartTimeframe === '1A') {
                rawSeries = item.history1Y;
                labels = ['Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Oggi'];
            }

            // Assicura che l'ultimo punto corrisponda al prezzo corrente
            const series = rawSeries.map((val, i) =>
                i === rawSeries.length - 1 ? convertPrice(item.priceUSD) : convertPrice(val)
            );

            const minVal = Math.min(...series);
            const maxVal = Math.max(...series);
            const paddingVal = (maxVal - minVal) * 0.15 || maxVal * 0.05;
            const plotMin = minVal - paddingVal;
            const plotMax = maxVal + paddingVal;
            const range = plotMax - plotMin || 1;

            const padLeft = 52;
            const padRight = 14;
            const padTop = 14;
            const padBottom = 24;
            const plotW = width - padLeft - padRight;
            const plotH = height - padTop - padBottom;

            ctx.clearRect(0, 0, width, height);

            // Griglia orizzontale e etichette asse Y
            const gridLines = 4;
            ctx.font = '11px "JetBrains Mono", monospace';
            ctx.textAlign = 'right';
            ctx.textBaseline = 'middle';

            const isDark = document.documentElement.classList.contains('dark');
            const gridColor = isDark ? 'rgba(148, 163, 184, 0.15)' : 'rgba(148, 163, 184, 0.25)';
            const textColor = isDark ? '#94a3b8' : '#64748b';

            for (let i = 0; i <= gridLines; i++) {
                const ratio = i / gridLines;
                const y = padTop + ratio * plotH;
                const val = plotMax - ratio * range;

                ctx.strokeStyle = gridColor;
                ctx.lineWidth = 1;
                ctx.beginPath();
                ctx.moveTo(padLeft, y);
                ctx.lineTo(width - padRight, y);
                ctx.stroke();

                ctx.fillStyle = textColor;
                const decimals = val < 1 ? 3 : val > 500 ? 0 : 2;
                const sym = state.currency === 'EUR' ? '€' : '$';
                ctx.fillText(`${sym}${val.toFixed(decimals)}`, padLeft - 8, y);
            }

            // Calcola coordinate punti
            currentChartPoints = series.map((val, idx) => {
                const x = padLeft + (idx / (series.length - 1)) * plotW;
                const y = padTop + plotH - ((val - plotMin) / range) * plotH;
                return { x, y, val, label: labels[idx] || '' };
            });

            // Etichette asse X
            ctx.textAlign = 'center';
            ctx.textBaseline = 'top';
            currentChartPoints.forEach((pt, idx) => {
                if (idx === 0 || idx === Math.floor(currentChartPoints.length / 2) || idx === currentChartPoints.length - 1) {
                    ctx.fillStyle = textColor;
                    ctx.fillText(pt.label, pt.x, height - padBottom + 7);
                }
            });

            // Colore linea in base al trend del periodo
            const isTrendUp = series[series.length - 1] >= series[0];
            const mainColor = isTrendUp ? '#10b981' : '#f43f5e';

            // Area sfumata sotto la curva
            const gradient = ctx.createLinearGradient(0, padTop, 0, padTop + plotH);
            gradient.addColorStop(0, isTrendUp ? 'rgba(16, 185, 129, 0.28)' : 'rgba(244, 63, 94, 0.28)');
            gradient.addColorStop(1, 'rgba(16, 185, 129, 0.0)');

            ctx.beginPath();
            ctx.moveTo(currentChartPoints[0].x, padTop + plotH);
            currentChartPoints.forEach(pt => ctx.lineTo(pt.x, pt.y));
            ctx.lineTo(currentChartPoints[currentChartPoints.length - 1].x, padTop + plotH);
            ctx.closePath();
            ctx.fillStyle = gradient;
            ctx.fill();

            // Linea principale
            ctx.beginPath();
            currentChartPoints.forEach((pt, i) => {
                if (i === 0) ctx.moveTo(pt.x, pt.y);
                else ctx.lineTo(pt.x, pt.y);
            });
            ctx.strokeStyle = mainColor;
            ctx.lineWidth = 2.8;
            ctx.lineJoin = 'round';
            ctx.lineCap = 'round';
            ctx.stroke();

            // Pallini sui punti
            currentChartPoints.forEach((pt, idx) => {
                ctx.beginPath();
                ctx.arc(pt.x, pt.y, idx === currentChartPoints.length - 1 ? 4.5 : 3, 0, Math.PI * 2);
                ctx.fillStyle = mainColor;
                ctx.fill();
                ctx.strokeStyle = isDark ? '#0f172a' : '#ffffff';
                ctx.lineWidth = 1.5;
                ctx.stroke();
            });
        }

        // Interazione mouse/touch sul grafico storico
        const historyCanvas = document.getElementById('history-canvas');
        const chartTooltip = document.getElementById('chart-tooltip');

        function handleChartPointer(clientX) {
            if (!currentChartPoints.length) return;
            const rect = historyCanvas.getBoundingClientRect();
            const relX = clientX - rect.left;

            let closest = currentChartPoints[0];
            let minDist = Math.abs(relX - closest.x);

            currentChartPoints.forEach(pt => {
                const dist = Math.abs(relX - pt.x);
                if (dist < minDist) {
                    minDist = dist;
                    closest = pt;
                }
            });

            const sym = state.currency === 'EUR' ? '€' : '$';
            const decimals = closest.val < 1 ? 3 : 2;
            const formatted = closest.val.toLocaleString('it-IT', {
                minimumFractionDigits: decimals,
                maximumFractionDigits: decimals
            });

            chartTooltip.innerHTML = `<span class="text-slate-400">${closest.label}:</span> <strong>${sym} ${formatted}</strong>`;
            chartTooltip.classList.remove('hidden');

            const leftPos = Math.min(Math.max(closest.x - 40, 8), rect.width - 120);
            const topPos = Math.max(closest.y - 32, 6);
            chartTooltip.style.left = `${leftPos}px`;
            chartTooltip.style.top = `${topPos}px`;
        }

        historyCanvas.addEventListener('mousemove', (e) => handleChartPointer(e.clientX));
        historyCanvas.addEventListener('touchmove', (e) => {
            if (e.touches[0]) handleChartPointer(e.touches[0].clientX);
        }, { passive: true });
        historyCanvas.addEventListener('mouseleave', () => chartTooltip.classList.add('hidden'));
        historyCanvas.addEventListener('touchend', () => chartTooltip.classList.add('hidden'));

        window.addEventListener('resize', () => {
            if (state.selectedModalId) {
                const item = state.commodities.find(c => c.id === state.selectedModalId);
                if (item) drawHistoryChart(item);
            }
        });

        /**
         * TEMA CHIARO / SCURO
         */
        function toggleDarkMode() {
            state.darkMode = !state.darkMode;
            document.documentElement.classList.toggle('dark', state.darkMode);
            updateThemeIconUI();
            saveStateToStorage();
            if (state.selectedModalId) {
                const item = state.commodities.find(c => c.id === state.selectedModalId);
                if (item) drawHistoryChart(item);
            }
        }

        function updateThemeIconUI() {
            const icon = document.getElementById('theme-icon');
            if (state.darkMode) {
                icon.className = 'ph-bold ph-sun text-base text-amber-400';
            } else {
                icon.className = 'ph-bold ph-moon text-base';
            }
        }

        /**
         * SISTEMA TOAST NOTIFICHE NON INVASIVO
         */
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');

            const colors = {
                success: 'bg-emerald-600 text-white',
                error: 'bg-rose-600 text-white',
                info: 'bg-slate-800 text-white dark:bg-slate-700'
            };

            const icons = {
                success: 'ph-check-circle',
                error: 'ph-warning-circle',
                info: 'ph-info'
            };

            toast.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-xl shadow-lg text-xs font-semibold flex items-center gap-2 transform transition-all duration-300 translate-y-2 opacity-0`;
            toast.innerHTML = `<i class="ph-fill ${icons[type] || icons.info} text-base"></i><span>${message}</span>`;

            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 2600);
        }
    </script>
</body>
</html>monitoraggio valori materie prime
