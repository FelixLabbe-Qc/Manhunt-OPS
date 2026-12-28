<!DOCTYPE html>
<html lang="fr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MANHUNT OPS — Jeu GPS Tactique</title>

    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: '#0b0f17',
                        tactical: '#131a26',
                        panel: '#1a2333',
                    }
                }
            }
        }
    </script>

    <!-- Leaflet CSS & JS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <!-- QRCode.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        html, body {
            margin: 0;
            padding: 0;
            height: 100%;
            width: 100%;
            overflow: hidden;
            background-color: #0b0f17;
            color: #e2e8f0;
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        #map {
            position: absolute;
            inset: 0;
            z-index: 1;
            background-color: #0b0f17;
        }
        /* Dark tactical filter for standard OSM tiles */
        .map-dark-filter .leaflet-tile-pane {
            filter: invert(100%) hue-rotate(180deg) brightness(88%) contrast(95%) saturate(85%);
        }
        .leaflet-container {
            background: #0b0f17 !important;
            font-family: 'Inter', sans-serif;
        }
        /* Radar ping ring animation */
        @keyframes radarPulse {
            0% { transform: scale(0.6); opacity: 0.95; }
            100% { transform: scale(2.8); opacity: 0; }
        }
        .radar-ping-ring {
            position: absolute;
            width: 36px;
            height: 36px;
            left: -18px;
            top: -18px;
            border-radius: 9999px;
            border: 3px solid #22c55e;
            background: rgba(34, 197, 94, 0.25);
            animation: radarPulse 1.4s ease-out infinite;
            pointer-events: none;
        }
        @keyframes shakeError {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-8px); }
            40%, 80% { transform: translateX(8px); }
        }
        .animate-shake {
            animation: shakeError 0.35s ease-in-out;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.18); border-radius: 999px; }
    </style>
</head>
<body class="bg-obsidian text-slate-100 select-none">

    <!-- Language Toggle (Always visible top-right on home/lobby) -->
    <button id="lang-toggle-btn" onclick="toggleLanguage()" class="fixed top-3 right-3 z-[700] px-2.5 py-1.5 rounded-xl bg-tactical/90 hover:bg-panel border border-white/15 text-[11px] font-mono font-bold text-slate-200 flex items-center gap-1.5 shadow-lg backdrop-blur-md transition">
        <i data-lucide="globe" class="w-3.5 h-3.5 text-amber-400"></i>
        <span id="lang-toggle-label">FR</span>
    </button>

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed top-14 left-1/2 -translate-x-1/2 z-[900] flex flex-col gap-2 w-[90%] max-w-sm pointer-events-none"></div>

    <!-- Capture Flash Overlay -->
    <div id="capture-flash" class="hidden fixed inset-0 z-[850] bg-red-600/40 pointer-events-none transition-opacity duration-300"></div>

    <!-- ==================== SCREEN 1: HOME ==================== -->
    <div id="screen-home" class="fixed inset-0 z-[600] flex items-center justify-center p-4 bg-gradient-to-b from-obsidian via-[#0f1624] to-obsidian overflow-y-auto">
        <div class="w-full max-w-md bg-tactical/95 border border-white/10 rounded-3xl p-6 shadow-2xl my-auto">
            <!-- Header -->
            <div class="text-center mb-6">
                <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-red-500/15 border border-red-500/30 mb-3">
                    <i data-lucide="crosshair" class="w-7 h-7 text-red-400"></i>
                </div>
                <h1 class="text-2xl font-extrabold tracking-tight text-white">MANHUNT <span class="text-red-400">OPS</span></h1>
                <p id="t-home-subtitle" class="text-xs text-slate-400 mt-1">Chasse à l'homme GPS tactique en temps réel</p>
            </div>

            <!-- Pseudo Input (empty by default) -->
            <div class="mb-4">
                <label id="t-pseudo-label" class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Ton Pseudo</label>
                <input id="input-pseudo" type="text" maxlength="16" value="" placeholder="Ex: Phantom, Viper..." autocomplete="off"
                    class="w-full px-4 py-3 rounded-xl bg-obsidian border border-white/15 focus:border-amber-400 focus:outline-none text-sm font-medium text-white placeholder-slate-500 transition">
            </div>

            <!-- Role Selector -->
            <div class="mb-5">
                <label id="t-role-label" class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Choisis ton rôle</label>
                <div class="grid grid-cols-2 gap-3">
                    <button id="role-btn-chasseur" onclick="selectRole('chasseur')" class="p-3 rounded-2xl border-2 border-red-500 bg-red-500/15 text-left transition">
                        <div class="flex items-center gap-2 text-red-400 font-bold text-sm">
                            <i data-lucide="skull" class="w-4 h-4"></i>
                            <span id="t-role-hunter">Chasseur</span>
                        </div>
                        <div id="t-role-hunter-desc" class="text-[11px] text-slate-400 mt-1">Traque & capture</div>
                    </button>
                    <button id="role-btn-fugitif" onclick="selectRole('fugitif')" class="p-3 rounded-2xl border-2 border-white/10 bg-obsidian/60 text-left hover:border-emerald-500/50 transition">
                        <div class="flex items-center gap-2 text-emerald-400 font-bold text-sm">
                            <i data-lucide="footprints" class="w-4 h-4"></i>
                            <span id="t-role-runner">Fugitif</span>
                        </div>
                        <div id="t-role-runner-desc" class="text-[11px] text-slate-400 mt-1">Fuis & survis</div>
                    </button>
                </div>
            </div>

            <!-- Create / Join Buttons -->
            <button onclick="createLobby()" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-red-600 to-rose-600 hover:from-red-500 hover:to-rose-500 text-white font-bold text-sm shadow-lg shadow-red-600/25 flex items-center justify-center gap-2 mb-3 transition active:scale-[0.98]">
                <i data-lucide="plus-circle" class="w-4 h-4"></i>
                <span id="t-btn-create">Créer une partie</span>
            </button>

            <div class="flex gap-2 mb-3">
                <input id="input-join-code" type="text" maxlength="4" placeholder="CODE (ex: A7K9)"
                    class="flex-1 px-4 py-3 rounded-xl bg-obsidian border border-white/15 focus:border-amber-400 focus:outline-none text-sm font-mono font-bold uppercase tracking-widest text-white placeholder-slate-500">
                <button onclick="joinLobbyByCode()" class="px-5 py-3 rounded-xl bg-panel hover:bg-slate-700 border border-white/15 font-bold text-sm text-white transition">
                    <span id="t-btn-join">Rejoindre</span>
                </button>
            </div>

            <!-- Demo Mode Button -->
            <button onclick="startDemoGame()" class="w-full py-2.5 rounded-xl bg-amber-500/10 hover:bg-amber-500/20 border border-amber-500/30 text-amber-300 font-semibold text-xs flex items-center justify-center gap-2 transition">
                <i data-lucide="play" class="w-3.5 h-3.5"></i>
                <span id="t-btn-demo">Mode Démo (Tester à l'intérieur)</span>
            </button>
        </div>
    </div>

    <!-- ==================== SCREEN 2: LOBBY ==================== -->
    <div id="screen-lobby" class="hidden fixed inset-0 z-[600] flex items-center justify-center p-4 bg-gradient-to-b from-obsidian via-[#0f1624] to-obsidian overflow-y-auto">
        <div class="w-full max-w-md bg-tactical/95 border border-white/10 rounded-3xl p-5 shadow-2xl my-auto">
            <!-- Lobby Header -->
            <div class="flex items-center justify-between mb-4">
                <div>
                    <div id="t-lobby-code-lbl" class="text-[10px] font-semibold uppercase tracking-wider text-slate-400">Code du Lobby</div>
                    <div id="lobby-room-code" class="text-2xl font-mono font-extrabold text-amber-400 tracking-widest">----</div>
                </div>
                <button onclick="leaveToHome()" class="px-3 py-1.5 rounded-xl bg-obsidian hover:bg-red-500/20 border border-white/10 text-xs text-slate-300 hover:text-red-300 transition">
                    <span id="t-btn-back">Retour</span>
                </button>
            </div>

            <!-- QR Code -->
            <div class="flex flex-col items-center justify-center p-3 bg-white rounded-2xl mb-4">
                <div id="lobby-qrcode"></div>
                <div class="text-[10px] font-mono font-bold text-slate-800 mt-1.5">Scannez pour rejoindre</div>
            </div>

            <!-- Zone Config in Lobby -->
            <div class="bg-obsidian/80 border border-white/10 rounded-2xl p-3 mb-3">
                <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2 flex items-center gap-1.5">
                    <i data-lucide="map-pin" class="w-3.5 h-3.5 text-amber-400"></i>
                    <span id="t-zone-config">Zone de jeu</span>
                </div>
                <div class="grid grid-cols-2 gap-2 mb-2.5">
                    <button id="lobby-zone-circle-btn" onclick="setZoneMode('circle')" class="py-2 rounded-xl text-xs font-bold bg-amber-500/20 border border-amber-400 text-amber-300 transition">Cercle</button>
                    <button id="lobby-zone-city-btn" onclick="setZoneMode('city')" class="py-2 rounded-xl text-xs font-bold bg-panel border border-white/10 text-slate-300 transition">Ville entière</button>
                </div>

                <!-- Quick My Location Actions -->
                <div class="grid grid-cols-2 gap-2 mb-2.5">
                    <button onclick="setZoneAroundCurrentLocation('circle')" class="py-1.5 px-2 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 border border-sky-400/40 text-sky-300 text-[11px] font-bold flex items-center justify-center gap-1.5 transition">
                        <i data-lucide="locate-fixed" class="w-3.5 h-3.5"></i>
                        <span>Cercle ici</span>
                    </button>
                    <button onclick="setZoneAroundCurrentLocation('city')" class="py-1.5 px-2 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-400/40 text-emerald-300 text-[11px] font-bold flex items-center justify-center gap-1.5 transition">
                        <i data-lucide="map" class="w-3.5 h-3.5"></i>
                        <span>Ma ville</span>
                    </button>
                </div>

                <!-- Circle radius slider -->
                <div id="lobby-circle-controls">
                    <div class="flex justify-between text-[11px] text-slate-400 mb-1">
                        <span>Rayon</span>
                        <span id="lobby-radius-label" class="font-mono text-amber-400 font-bold">800 m</span>
                    </div>
                    <input id="lobby-radius-slider" type="range" min="100" max="5000" step="50" value="800" oninput="updateCircleRadius(this.value)" class="w-full accent-amber-400">
                </div>

                <!-- City autocomplete -->
                <div id="lobby-city-controls" class="hidden relative">
                    <div class="flex gap-1.5">
                        <input id="lobby-city-input" type="text" placeholder="Rechercher une ville..." oninput="handleCityAutocomplete(this.value, 'lobby')"
                            class="flex-1 px-3 py-2 rounded-xl bg-panel border border-white/15 text-xs text-white focus:outline-none focus:border-amber-400">
                        <button onclick="searchCityBoundary('lobby')" class="px-3 py-2 rounded-xl bg-amber-500 text-obsidian font-bold text-xs">OK</button>
                    </div>
                    <div id="lobby-city-suggestions" class="hidden absolute left-0 right-0 top-10 z-50 bg-panel border border-white/15 rounded-xl overflow-hidden shadow-2xl max-h-40 overflow-y-auto"></div>
                </div>
            </div>

            <!-- Transport Rules -->
            <div class="bg-obsidian/80 border border-white/10 rounded-2xl p-3 mb-3">
                <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2">Transports autorisés</div>
                <div class="grid grid-cols-2 gap-2">
                    <button id="lobby-bikes-btn" onclick="toggleTransport('bikes')" class="py-2 px-3 rounded-xl border border-white/10 bg-panel text-xs font-bold flex items-center justify-between transition">
                        <span class="flex items-center gap-1.5"><i data-lucide="bike" class="w-3.5 h-3.5"></i> Vélos</span>
                        <span id="lobby-bikes-status" class="text-red-400">NON</span>
                    </button>
                    <button id="lobby-vehicles-btn" onclick="toggleTransport('vehicles')" class="py-2 px-3 rounded-xl border border-white/10 bg-panel text-xs font-bold flex items-center justify-between transition">
                        <span class="flex items-center gap-1.5"><i data-lucide="car" class="w-3.5 h-3.5"></i> Motorisés</span>
                        <span id="lobby-vehicles-status" class="text-red-400">NON</span>
                    </button>
                </div>
            </div>

            <!-- Shrinking Zone Option -->
            <div class="bg-obsidian/80 border border-white/10 rounded-2xl p-3 mb-4">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-1.5 text-[11px] font-bold uppercase tracking-wider text-slate-300">
                        <i data-lucide="shrink" class="w-3.5 h-3.5 text-amber-400"></i>
                        <span>Zone qui rétrécit</span>
                    </div>
                    <button id="lobby-shrink-btn" onclick="toggleShrinkZone()" class="px-3 py-1 rounded-xl border border-white/10 bg-panel text-[11px] font-bold text-red-400 transition">
                        <span id="lobby-shrink-status">NON</span>
                    </button>
                </div>
                <div id="lobby-shrink-options" class="hidden mt-2.5 pt-2.5 border-t border-white/10 space-y-2">
                    <div class="flex items-center justify-between text-[11px] text-slate-400">
                        <span>Début du rétrécissement</span>
                        <select id="lobby-shrink-delay" onchange="updateShrinkSettings()" class="bg-panel border border-white/15 rounded-lg px-2 py-1 text-xs font-mono font-bold text-amber-300 focus:outline-none">
                            <option value="120">2 min (test)</option>
                            <option value="300">5 min</option>
                            <option value="600" selected>10 min</option>
                            <option value="900">15 min</option>
                            <option value="1200">20 min</option>
                        </select>
                    </div>
                    <div class="flex items-center justify-between text-[11px] text-slate-400">
                        <span>Vitesse</span>
                        <span class="font-mono text-amber-400 font-bold">-20% / 2 min</span>
                    </div>
                </div>
            </div>

            <!-- Start Game Button -->
            <button onclick="enterGameScreen()" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-emerald-600 to-green-600 hover:from-emerald-500 hover:to-green-500 text-white font-extrabold text-sm shadow-lg flex items-center justify-center gap-2 transition">
                <i data-lucide="radar" class="w-4 h-4"></i>
                <span id="t-btn-start">Lancer la partie</span>
            </button>
        </div>
    </div>

    <!-- ==================== SCREEN 3: GAME ==================== -->
    <div id="screen-game" class="hidden fixed inset-0 z-[500]">
        <!-- Leaflet Map -->
        <div id="map" class="map-dark-filter"></div>

        <!-- Top HUD Bar -->
        <div class="absolute top-2.5 left-2.5 right-14 z-[520] flex flex-wrap items-center justify-between gap-2 pointer-events-none">
            <!-- Left: Role & Room -->
            <div class="flex items-center gap-2 pointer-events-auto">
                <div id="hud-role-badge" class="px-3 py-1.5 rounded-xl bg-red-600/90 border border-red-400/50 backdrop-blur-md shadow-lg text-xs font-extrabold uppercase tracking-wider text-white flex items-center gap-1.5">
                    <i data-lucide="skull" class="w-3.5 h-3.5"></i>
                    <span id="hud-role-text">CHASSEUR</span>
                </div>
                <div class="px-2.5 py-1.5 rounded-xl bg-obsidian/90 border border-white/15 backdrop-blur-md shadow-lg text-[11px] font-mono font-bold text-amber-400" id="hud-room-code">DEMO</div>
            </div>

            <!-- Right: Transport, Speed, Radar, Zone -->
            <div class="flex items-center gap-1.5 pointer-events-auto">
                <div class="px-2 py-1.5 rounded-xl bg-obsidian/90 border border-white/15 backdrop-blur-md shadow-lg flex items-center gap-1.5">
                    <span id="hud-bikes-badge" class="text-slate-600 line-through" title="Vélos"><i data-lucide="bike" class="w-3.5 h-3.5"></i></span>
                    <span id="hud-vehicles-badge" class="text-slate-600 line-through" title="Motorisés"><i data-lucide="car" class="w-3.5 h-3.5"></i></span>
                </div>
                <div id="hud-shrink-box" class="hidden px-2 py-1 rounded-xl bg-amber-600/25 border border-amber-400/50 backdrop-blur-md shadow-lg text-right">
                    <div class="text-[8px] text-amber-300 uppercase font-semibold leading-none">Rétrécit</div>
                    <div id="hud-shrink-timer" class="text-[11px] font-mono font-extrabold text-amber-300">10:00</div>
                </div>
                <div id="hud-speed-box" class="px-2.5 py-1 rounded-xl bg-obsidian/90 border border-white/15 backdrop-blur-md shadow-lg text-right">
                    <div class="text-[8px] text-slate-400 uppercase font-semibold leading-none">Vitesse</div>
                    <div id="hud-speed-value" class="text-xs font-mono font-bold text-slate-200">0 km/h</div>
                </div>
                <div class="px-2.5 py-1 rounded-xl bg-obsidian/90 border border-white/15 backdrop-blur-md shadow-lg text-right">
                    <div class="text-[8px] text-slate-400 uppercase font-semibold leading-none">Radar</div>
                    <div id="hud-radar-timer" class="text-xs font-mono font-extrabold text-amber-400">03:00</div>
                </div>
                <button onclick="toggleZonePanel()" class="px-2.5 py-1 rounded-xl bg-obsidian/90 hover:bg-tactical border border-white/15 backdrop-blur-md shadow-lg text-right transition">
                    <div class="text-[8px] text-slate-400 uppercase font-semibold leading-none flex items-center justify-end gap-0.5">
                        <span>Zone</span>
                        <i data-lucide="chevron-down" class="w-2.5 h-2.5"></i>
                    </div>
                    <div id="hud-zone-status" class="text-[11px] font-mono font-bold text-slate-200 max-w-[95px] truncate">800 m</div>
                </button>
            </div>
        </div>

        <!-- Speed Anti-Cheat Warning Banner -->
        <div id="speed-warning-banner" class="hidden absolute top-[62px] left-1/2 -translate-x-1/2 z-[525] px-4 py-1.5 rounded-full bg-amber-600/95 border border-amber-300 text-white text-[11px] font-mono font-extrabold flex items-center gap-2 shadow-2xl animate-pulse whitespace-nowrap">
            <i data-lucide="gauge" class="w-3.5 h-3.5"></i>
            <span id="speed-warning-text">VITESSE SUSPECTE !</span>
        </div>

        <!-- Out of Zone Warning Banner -->
        <div id="out-of-zone-banner" class="hidden absolute top-[96px] left-1/2 -translate-x-1/2 z-[525] px-4 py-1.5 rounded-full bg-red-600/95 border border-red-300 text-white text-[11px] font-mono font-extrabold flex items-center gap-2 shadow-2xl animate-pulse whitespace-nowrap">
            <i data-lucide="alert-triangle" class="w-3.5 h-3.5"></i>
            <span>HORS DE LA ZONE DE JEU !</span>
        </div>

        <!-- Ping Active Banner -->
        <div id="ping-alert-banner" class="hidden absolute top-[130px] left-1/2 -translate-x-1/2 z-[525] px-4 py-1.5 rounded-full bg-emerald-600/95 border border-emerald-300 text-white text-[11px] font-mono font-extrabold flex items-center gap-2 shadow-2xl whitespace-nowrap">
            <i data-lucide="radio" class="w-3.5 h-3.5 animate-ping"></i>
            <span>PING RADAR ACTIF !</span>
        </div>

        <!-- Collapsible Zone & Map Settings Panel -->
        <div id="zone-settings-panel" class="hidden absolute top-14 right-3 z-[530] w-72 max-w-[92vw] bg-tactical/95 border border-white/15 backdrop-blur-xl rounded-2xl p-3.5 shadow-2xl">
            <div class="flex items-center justify-between mb-2.5">
                <span class="text-xs font-extrabold uppercase tracking-wider text-amber-400">Zone & Carte</span>
                <button onclick="toggleZonePanel()" class="p-1 text-slate-400 hover:text-white"><i data-lucide="x" class="w-4 h-4"></i></button>
            </div>

            <!-- Map Theme Switcher -->
            <div class="mb-3">
                <div class="text-[10px] font-semibold uppercase text-slate-400 mb-1">Fond de carte</div>
                <div class="grid grid-cols-3 gap-1">
                    <button onclick="setMapLayer('dark')" id="layer-btn-dark" class="py-1.5 rounded-lg text-[10px] font-bold bg-amber-500/20 border border-amber-400 text-amber-300">Sombre</button>
                    <button onclick="setMapLayer('light')" id="layer-btn-light" class="py-1.5 rounded-lg text-[10px] font-bold bg-panel border border-white/10 text-slate-300">Clair</button>
                    <button onclick="setMapLayer('satellite')" id="layer-btn-satellite" class="py-1.5 rounded-lg text-[10px] font-bold bg-panel border border-white/10 text-slate-300">Satellite</button>
                </div>
            </div>

            <!-- Zone Mode -->
            <div class="grid grid-cols-2 gap-1.5 mb-2">
                <button id="map-zone-circle-btn" onclick="setZoneMode('circle')" class="py-1.5 rounded-lg text-[11px] font-bold bg-amber-500/20 border border-amber-400 text-amber-300">Cercle</button>
                <button id="map-zone-city-btn" onclick="setZoneMode('city')" class="py-1.5 rounded-lg text-[11px] font-bold bg-panel border border-white/10 text-slate-300">Ville</button>
            </div>

            <!-- Quick My Location Actions (Map) -->
            <div class="grid grid-cols-2 gap-1.5 mb-2.5">
                <button onclick="setZoneAroundCurrentLocation('circle')" class="py-1.5 px-2 rounded-lg bg-sky-500/15 hover:bg-sky-500/25 border border-sky-400/40 text-sky-300 text-[10px] font-bold flex items-center justify-center gap-1 transition">
                    <i data-lucide="locate-fixed" class="w-3 h-3"></i>
                    <span>Cercle ici</span>
                </button>
                <button onclick="setZoneAroundCurrentLocation('city')" class="py-1.5 px-2 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-400/40 text-emerald-300 text-[10px] font-bold flex items-center justify-center gap-1 transition">
                    <i data-lucide="map" class="w-3 h-3"></i>
                    <span>Ma ville</span>
                </button>
            </div>

            <div id="map-circle-controls" class="mb-3">
                <div class="flex justify-between text-[10px] text-slate-400 mb-1">
                    <span>Rayon (clic carte = centre)</span>
                    <span id="map-radius-label" class="font-mono text-amber-400 font-bold">800 m</span>
                </div>
                <input id="map-radius-slider" type="range" min="100" max="5000" step="50" value="800" oninput="updateCircleRadius(this.value)" class="w-full accent-amber-400">
            </div>

            <div id="map-city-controls" class="hidden relative mb-3">
                <div class="flex gap-1.5">
                    <input id="map-city-input" type="text" placeholder="Rechercher une ville..." oninput="handleCityAutocomplete(this.value, 'map')"
                        class="flex-1 px-2.5 py-1.5 rounded-lg bg-panel border border-white/15 text-xs text-white focus:outline-none focus:border-amber-400">
                    <button onclick="searchCityBoundary('map')" class="px-2.5 py-1.5 rounded-lg bg-amber-500 text-obsidian font-bold text-xs">OK</button>
                </div>
                <div id="map-city-suggestions" class="hidden absolute left-0 right-0 top-9 z-50 bg-panel border border-white/15 rounded-xl overflow-hidden shadow-2xl max-h-36 overflow-y-auto"></div>
            </div>

            <!-- Transport toggles in game -->
            <div class="grid grid-cols-2 gap-1.5 mb-3">
                <button onclick="toggleTransport('bikes')" class="py-1.5 px-2 rounded-lg border border-white/10 bg-panel text-[10px] font-bold flex items-center justify-between">
                    <span>Vélos</span><span id="map-bikes-status" class="text-red-400">NON</span>
                </button>
                <button onclick="toggleTransport('vehicles')" class="py-1.5 px-2 rounded-lg border border-white/10 bg-panel text-[10px] font-bold flex items-center justify-between">
                    <span>Motorisés</span><span id="map-vehicles-status" class="text-red-400">NON</span>
                </button>
            </div>

            <!-- Demo Tools -->
            <div id="demo-tools-box" class="border-t border-white/10 pt-2.5 mb-2.5 flex gap-1.5">
                <button onclick="simulateGpsStep()" class="flex-1 py-1.5 rounded-lg bg-sky-500/15 border border-sky-400/40 text-sky-300 text-[10px] font-bold">Simuler GPS</button>
                <button onclick="triggerRadarPing()" class="flex-1 py-1.5 rounded-lg bg-emerald-500/15 border border-emerald-400/40 text-emerald-300 text-[10px] font-bold">Simuler Ping</button>
            </div>

            <!-- Host Restart & Leave -->
            <div class="border-t border-white/10 pt-2.5 flex flex-col gap-1.5">
                <button id="btn-owner-restart" onclick="performGameRestart(true)" class="w-full py-2 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 border border-amber-400/50 text-amber-300 text-[11px] font-bold flex items-center justify-center gap-1.5">
                    <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                    <span>Recommencer (Owner)</span>
                </button>
                <button onclick="openLeaveModal()" class="w-full py-2 rounded-xl bg-red-500/15 hover:bg-red-500/25 border border-red-400/40 text-red-300 text-[11px] font-bold flex items-center justify-center gap-1.5">
                    <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
                    <span>Quitter la partie</span>
                </button>
            </div>
        </div>

        <!-- Bottom Action Bar -->
        <div class="absolute bottom-4 left-3 right-3 z-[520] flex items-center justify-center gap-2.5 pointer-events-none">
            <!-- Runner PIN button / Hunter Capture button -->
            <button id="btn-action-capture" onclick="openCaptureModal()" class="pointer-events-auto px-5 py-3 rounded-2xl bg-red-600 hover:bg-red-500 border border-red-400/60 text-white font-extrabold text-xs uppercase tracking-wider shadow-xl flex items-center gap-2 transition active:scale-95">
                <i data-lucide="shield-alert" class="w-4 h-4"></i>
                <span>CAPTURER</span>
            </button>
            <button id="btn-action-mycode" onclick="openMyCodeModal()" class="hidden pointer-events-auto px-5 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 border border-emerald-400/60 text-white font-extrabold text-xs uppercase tracking-wider shadow-xl flex items-center gap-2 transition active:scale-95">
                <i data-lucide="key-round" class="w-4 h-4"></i>
                <span>MON CODE</span>
            </button>

            <!-- Center Map -->
            <button onclick="centerOnMe()" class="pointer-events-auto p-3 rounded-2xl bg-obsidian/90 hover:bg-tactical border border-white/15 text-slate-200 shadow-xl backdrop-blur-md">
                <i data-lucide="locate-fixed" class="w-5 h-5"></i>
            </button>

            <!-- Isolated Team Chat -->
            <button onclick="toggleChatPanel()" class="pointer-events-auto px-4 py-3 rounded-2xl bg-obsidian/90 hover:bg-tactical border border-white/15 text-white font-bold text-xs shadow-xl backdrop-blur-md flex items-center gap-2">
                <i data-lucide="message-square" class="w-4 h-4 text-amber-400"></i>
                <span>Chat</span>
            </button>
        </div>

        <!-- Team Chat Drawer -->
        <div id="chat-panel" class="hidden fixed bottom-20 left-3 right-3 sm:left-auto sm:right-3 sm:w-80 z-[540] bg-tactical/95 border border-white/15 backdrop-blur-xl rounded-2xl shadow-2xl flex flex-col max-h-[60vh]">
            <div class="px-3.5 py-2.5 border-b border-white/10 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span id="chat-team-dot" class="w-2.5 h-2.5 rounded-full bg-red-500"></span>
                    <span id="chat-team-title" class="text-xs font-extrabold uppercase tracking-wider text-white">Canal Chasseurs</span>
                </div>
                <button onclick="toggleChatPanel()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-4 h-4"></i></button>
            </div>
            <div id="chat-messages" class="flex-1 overflow-y-auto p-3 space-y-2 min-h-[140px]"></div>
            <div class="px-2.5 pt-1.5 flex gap-1 overflow-x-auto pb-1.5 border-t border-white/5">
                <button onclick="sendQuickMessage('En vue !')" class="shrink-0 px-2.5 py-1 rounded-full bg-panel text-[10px] font-semibold text-slate-300 border border-white/10">En vue !</button>
                <button onclick="sendQuickMessage('On se regroupe')" class="shrink-0 px-2.5 py-1 rounded-full bg-panel text-[10px] font-semibold text-slate-300 border border-white/10">Regroupe</button>
                <button onclick="sendQuickMessage('Attention radar !')" class="shrink-0 px-2.5 py-1 rounded-full bg-panel text-[10px] font-semibold text-slate-300 border border-white/10">Radar !</button>
            </div>
            <form onsubmit="handleChatSubmit(event)" class="p-2 flex gap-1.5 border-t border-white/10">
                <input id="chat-input" type="text" placeholder="Message à ton équipe..." class="flex-1 px-3 py-2 rounded-xl bg-obsidian border border-white/15 text-xs text-white focus:outline-none focus:border-amber-400">
                <button type="submit" class="px-3 py-2 rounded-xl bg-amber-500 text-obsidian font-bold text-xs"><i data-lucide="send" class="w-3.5 h-3.5"></i></button>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL: RUNNER MY CODE ==================== -->
    <div id="modal-mycode" class="hidden fixed inset-0 z-[750] bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="w-full max-w-xs bg-tactical border border-emerald-500/40 rounded-3xl p-6 text-center shadow-2xl">
            <div class="text-xs font-bold uppercase tracking-wider text-emerald-400 mb-1">Code Anti-Triche</div>
            <p class="text-[11px] text-slate-400 mb-4">Montre ce code au chasseur uniquement s'il t'attrape physiquement.</p>
            <div id="my-capture-pin-display" class="text-5xl font-mono font-extrabold tracking-[0.25em] text-white bg-obsidian border border-white/15 rounded-2xl py-4 mb-4">0000</div>
            <div class="flex gap-2">
                <button onclick="regenerateCapturePin()" class="flex-1 py-2.5 rounded-xl bg-panel border border-white/15 text-xs font-bold text-slate-200">Régénérer</button>
                <button onclick="closeMyCodeModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-xs font-bold text-white">Fermer</button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: HUNTER CAPTURE KEYPAD ==================== -->
    <div id="modal-capture" class="hidden fixed inset-0 z-[750] bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div id="capture-modal-card" class="w-full max-w-xs bg-tactical border border-red-500/40 rounded-3xl p-5 text-center shadow-2xl">
            <div class="text-xs font-bold uppercase tracking-wider text-red-400 mb-1">Confirmer la capture</div>
            <p class="text-[11px] text-slate-400 mb-3">Entre le code à 4 chiffres du fugitif.</p>
            <div id="demo-pin-hints" class="hidden text-[10px] font-mono text-amber-300 bg-amber-500/10 border border-amber-500/25 rounded-lg px-2 py-1 mb-2.5"></div>
            <div id="capture-pin-input" class="h-14 flex items-center justify-center text-3xl font-mono font-extrabold tracking-[0.35em] text-white bg-obsidian border border-white/15 rounded-2xl mb-3">----</div>
            <div class="grid grid-cols-3 gap-2 mb-3">
                <button onclick="keypadPress('1')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">1</button>
                <button onclick="keypadPress('2')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">2</button>
                <button onclick="keypadPress('3')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">3</button>
                <button onclick="keypadPress('4')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">4</button>
                <button onclick="keypadPress('5')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">5</button>
                <button onclick="keypadPress('6')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">6</button>
                <button onclick="keypadPress('7')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">7</button>
                <button onclick="keypadPress('8')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">8</button>
                <button onclick="keypadPress('9')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">9</button>
                <button onclick="keypadClear()" class="py-3 rounded-xl bg-obsidian border border-white/10 font-bold text-xs text-slate-400">CLR</button>
                <button onclick="keypadPress('0')" class="py-3 rounded-xl bg-panel hover:bg-slate-700 font-mono font-bold text-lg">0</button>
                <button onclick="keypadBackspace()" class="py-3 rounded-xl bg-obsidian border border-white/10 font-bold text-xs text-slate-300">⌫</button>
            </div>
            <div class="flex gap-2">
                <button onclick="closeCaptureModal()" class="flex-1 py-2.5 rounded-xl bg-panel border border-white/15 text-xs font-bold text-slate-300">Annuler</button>
                <button onclick="submitCapturePin()" class="flex-1 py-2.5 rounded-xl bg-red-600 hover:bg-red-500 text-xs font-extrabold text-white">Valider</button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: CONFIRM LEAVE ==================== -->
    <div id="modal-leave" class="hidden fixed inset-0 z-[760] bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="w-full max-w-xs bg-tactical border border-white/15 rounded-3xl p-5 text-center shadow-2xl">
            <div class="text-sm font-extrabold text-white mb-2">Quitter la partie ?</div>
            <p class="text-xs text-slate-400 mb-4">Tu retourneras à l'écran d'accueil.</p>
            <div class="flex gap-2">
                <button onclick="closeLeaveModal()" class="flex-1 py-2.5 rounded-xl bg-panel border border-white/15 text-xs font-bold text-slate-300">Annuler</button>
                <button onclick="confirmLeaveGame()" class="flex-1 py-2.5 rounded-xl bg-red-600 text-xs font-extrabold text-white">Quitter</button>
            </div>
        </div>
    </div>

    <script>
        // ==================== GLOBAL STATE ====================
        window.state = {
            lang: localStorage.getItem('manhunt_lang') || 'fr',
            userId: 'u_' + Math.random().toString(36).slice(2, 9),
            pseudo: '',
            role: 'chasseur',
            roomCode: '',
            isHost: true,
            isDemoMode: false,
            myCapturePin: String(Math.floor(1000 + Math.random() * 9000)),
            keypadBuffer: '',
            allowBikes: false,
            allowVehicles: false,
            zoneMode: 'circle',
            zoneCenter: [45.534, -73.208],
            zoneRadius: 800,
            zonePolygon: null,
            zoneCityName: '',
            myCoords: [45.534, -73.208],
            mapTheme: 'dark',
            shrinkEnabled: false,
            shrinkDelaySec: 600,
            shrinkIntervalSec: 120,
            shrinkCountdownSec: 600,
            shrinkActive: false,
            shrinkMinRadius: 150,
            radarCountdownSec: 180,
            pingActiveSec: 0,
            currentSpeedKmh: 0,
            lastGpsFix: null,
            overspeedStartTs: null,
            speedPenaltyUntil: 0,
            players: {},
            messages: { chasseur: [], fugitif: [] },
            map: null,
            tileLayer: null,
            zoneCircle: null,
            zonePolygonLayer: null,
            markers: {},
            gpsWatchId: null,
            radarInterval: null,
            demoBotInterval: null,
            broadcastChannel: null,
        };

        // ==================== TRANSLATIONS ====================
        const I18N = {
            fr: {
                subtitle: "Chasse à l'homme GPS tactique en temps réel",
                pseudoLabel: "Ton Pseudo",
                roleLabel: "Choisis ton rôle",
                hunter: "Chasseur",
                hunterDesc: "Traque & capture",
                runner: "Fugitif",
                runnerDesc: "Fuis & survis",
                create: "Créer une partie",
                join: "Rejoindre",
                demo: "Mode Démo (Tester à l'intérieur)",
                lobbyCode: "Code du Lobby",
                back: "Retour",
                zoneConfig: "Zone de jeu",
                start: "Lancer la partie",
            },
            en: {
                subtitle: "Real-time tactical GPS manhunt game",
                pseudoLabel: "Your Nickname",
                roleLabel: "Choose your role",
                hunter: "Hunter",
                hunterDesc: "Track & capture",
                runner: "Runner",
                runnerDesc: "Run & survive",
                create: "Create Game",
                join: "Join",
                demo: "Demo Mode (Test indoors)",
                lobbyCode: "Lobby Code",
                back: "Back",
                zoneConfig: "Play Zone",
                start: "Start Game",
            }
        };

        function applyLanguage() {
            const t = I18N[window.state.lang] || I18N.fr;
            const set = (id, txt) => { const el = document.getElementById(id); if (el) el.textContent = txt; };
            set('lang-toggle-label', window.state.lang.toUpperCase());
            set('t-home-subtitle', t.subtitle);
            set('t-pseudo-label', t.pseudoLabel);
            set('t-role-label', t.roleLabel);
            set('t-role-hunter', t.hunter);
            set('t-role-hunter-desc', t.hunterDesc);
            set('t-role-runner', t.runner);
            set('t-role-runner-desc', t.runnerDesc);
            set('t-btn-create', t.create);
            set('t-btn-join', t.join);
            set('t-btn-demo', t.demo);
            set('t-lobby-code-lbl', t.lobbyCode);
            set('t-btn-back', t.back);
            set('t-zone-config', t.zoneConfig);
            set('t-btn-start', t.start);
        }

        function toggleLanguage() {
            window.state.lang = window.state.lang === 'fr' ? 'en' : 'fr';
            localStorage.setItem('manhunt_lang', window.state.lang);
            applyLanguage();
        }

        // ==================== UTILITIES ====================
        function showToast(msg, color = 'slate') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const styles = {
                red: 'bg-red-600/95 border-red-400 text-white',
                green: 'bg-emerald-600/95 border-emerald-400 text-white',
                amber: 'bg-amber-600/95 border-amber-300 text-white',
                slate: 'bg-panel/95 border-white/20 text-slate-100',
            };
            const el = document.createElement('div');
            el.className = `px-4 py-2.5 rounded-2xl border text-xs font-bold shadow-xl backdrop-blur-md text-center transition-all duration-300 ${styles[color] || styles.slate}`;
            el.textContent = msg;
            container.appendChild(el);
            setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 300); }, 3200);
        }

        function playBeep(freq = 880, duration = 0.14) {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = 'sine';
                osc.frequency.value = freq;
                gain.gain.value = 0.12;
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start();
                osc.stop(ctx.currentTime + duration);
            } catch (e) {}
        }

        function playErrorBeepSound() { playBeep(240, 0.25); }

        function normalizeText(str) {
            return (str || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim();
        }

        function generateRoomCode() {
            const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
            let code = '';
            for (let i = 0; i < 4; i++) code += chars[Math.floor(Math.random() * chars.length)];
            return code;
        }

        function broadcastLocalEvent(payload) {
            if (window.state.broadcastChannel) {
                window.state.broadcastChannel.postMessage({ ...payload, roomCode: window.state.roomCode });
            }
        }

        function initBroadcastChannel() {
            try {
                window.state.broadcastChannel = new BroadcastChannel('manhunt_ops_channel');
                window.state.broadcastChannel.onmessage = (ev) => {
                    const data = ev.data;
                    if (!data || data.roomCode !== window.state.roomCode) return;
                    if (data.type === 'chat') {
                        window.state.messages[data.team].push({ pseudo: data.pseudo, text: data.text, ts: data.ts });
                        renderChatMessages();
                    } else if (data.type === 'capture_confirmed') {
                        applyCaptureEvent(data.runnerId, data.runnerPseudo, data.hunterPseudo);
                    } else if (data.type === 'speed_alert') {
                        showToast(`⚠️ ${data.pseudo} a dépassé la limite (${data.speed} km/h) !`, 'amber');
                        if (data.runnerId && window.state.players[data.runnerId]) {
                            window.state.players[data.runnerId].speedExposedUntil = Date.now() + 60000;
                            updateMapMarkers();
                        }
                    } else if (data.type === 'game_restart') {
                        performGameRestart(false);
                    }
                };
            } catch (e) {}
        }

        // ==================== HOME / LOBBY ====================
        function selectRole(role) {
            window.state.role = role;
            const hBtn = document.getElementById('role-btn-chasseur');
            const rBtn = document.getElementById('role-btn-fugitif');
            if (role === 'chasseur') {
                hBtn.className = 'p-3 rounded-2xl border-2 border-red-500 bg-red-500/15 text-left transition';
                rBtn.className = 'p-3 rounded-2xl border-2 border-white/10 bg-obsidian/60 text-left hover:border-emerald-500/50 transition';
            } else {
                rBtn.className = 'p-3 rounded-2xl border-2 border-emerald-500 bg-emerald-500/15 text-left transition';
                hBtn.className = 'p-3 rounded-2xl border-2 border-white/10 bg-obsidian/60 text-left hover:border-red-500/50 transition';
            }
        }

        function readPseudoOrFallback() {
            const val = document.getElementById('input-pseudo').value.trim();
            window.state.pseudo = val || (window.state.lang === 'en' ? 'Player' : 'Joueur');
        }

        function createLobby() {
            readPseudoOrFallback();
            window.state.isDemoMode = false;
            window.state.isHost = true;
            window.state.roomCode = generateRoomCode();
            showLobbyScreen();
        }

        function joinLobbyByCode() {
            const code = document.getElementById('input-join-code').value.trim().toUpperCase();
            if (code.length < 4) {
                showToast('Entre un code à 4 caractères.', 'amber');
                return;
            }
            readPseudoOrFallback();
            window.state.isDemoMode = false;
            window.state.isHost = false;
            window.state.roomCode = code;
            showLobbyScreen();
        }

        function startDemoGame() {
            readPseudoOrFallback();
            window.state.isDemoMode = true;
            window.state.isHost = true;
            window.state.roomCode = 'DEMO';
            window.state.players = {
                [window.state.userId]: { pseudo: window.state.pseudo, role: window.state.role, lat: 45.534, lng: -73.208, pin: window.state.myCapturePin },
                'bot_ghost': { pseudo: 'Ghost', role: 'fugitif', lat: 45.5365, lng: -73.204, isBot: true, pin: '4829' },
                'bot_nova': { pseudo: 'Nova', role: 'fugitif', lat: 45.531, lng: -73.212, isBot: true, pin: '7314' },
            };
            enterGameScreen();
            showToast('Mode Démo activé ! Codes démo : Ghost (4829), Nova (7314)', 'amber');
        }

        function showLobbyScreen() {
            document.getElementById('screen-home').classList.add('hidden');
            document.getElementById('screen-game').classList.add('hidden');
            document.getElementById('screen-lobby').classList.remove('hidden');
            document.getElementById('lobby-room-code').textContent = window.state.roomCode;

            const qrEl = document.getElementById('lobby-qrcode');
            qrEl.innerHTML = '';
            try {
                const url = `${window.location.origin}${window.location.pathname}?room=${window.state.roomCode}`;
                new QRCode(qrEl, { text: url, width: 132, height: 132 });
            } catch (e) {}
            updateTransportUI();
            if (window.lucide) lucide.createIcons();
        }

        function leaveToHome() {
            document.getElementById('screen-lobby').classList.add('hidden');
            document.getElementById('screen-game').classList.add('hidden');
            document.getElementById('screen-home').classList.remove('hidden');
        }

        // ==================== TRANSPORT RULES ====================
        function toggleTransport(type) {
            if (type === 'bikes') window.state.allowBikes = !window.state.allowBikes;
            if (type === 'vehicles') window.state.allowVehicles = !window.state.allowVehicles;
            updateTransportUI();
        }

        function updateTransportUI() {
            const setTxt = (id, allowed) => {
                const el = document.getElementById(id);
                if (!el) return;
                el.textContent = allowed ? 'OUI' : 'NON';
                el.className = allowed ? 'text-emerald-400 font-bold' : 'text-red-400 font-bold';
            };
            setTxt('lobby-bikes-status', window.state.allowBikes);
            setTxt('lobby-vehicles-status', window.state.allowVehicles);
            setTxt('map-bikes-status', window.state.allowBikes);
            setTxt('map-vehicles-status', window.state.allowVehicles);

            const bikeBadge = document.getElementById('hud-bikes-badge');
            const vehBadge = document.getElementById('hud-vehicles-badge');
            if (bikeBadge) bikeBadge.className = window.state.allowBikes ? 'text-emerald-400' : 'text-slate-600 line-through';
            if (vehBadge) vehBadge.className = window.state.allowVehicles ? 'text-emerald-400' : 'text-slate-600 line-through';
        }

        // ==================== SHRINKING ZONE ====================
        function toggleShrinkZone() {
            window.state.shrinkEnabled = !window.state.shrinkEnabled;
            updateShrinkUI();
        }

        function updateShrinkSettings() {
            const delayEl = document.getElementById('lobby-shrink-delay');
            if (delayEl) {
                window.state.shrinkDelaySec = parseInt(delayEl.value, 10) || 600;
                window.state.shrinkCountdownSec = window.state.shrinkDelaySec;
            }
            updateShrinkUI();
        }

        function updateShrinkUI() {
            const statusEl = document.getElementById('lobby-shrink-status');
            const optsEl = document.getElementById('lobby-shrink-options');
            const hudBox = document.getElementById('hud-shrink-box');
            if (statusEl) {
                statusEl.textContent = window.state.shrinkEnabled ? 'OUI' : 'NON';
                statusEl.className = window.state.shrinkEnabled ? 'text-emerald-400 font-bold' : 'text-red-400 font-bold';
            }
            if (optsEl) optsEl.classList.toggle('hidden', !window.state.shrinkEnabled);
            if (hudBox) hudBox.classList.toggle('hidden', !window.state.shrinkEnabled);
        }

        function triggerZoneShrinkStep() {
            // If currently in city polygon mode, switch to a shrinking circle centered on the zone
            if (window.state.zoneMode === 'city') {
                window.state.zoneMode = 'circle';
                window.state.zonePolygon = null;
                if (!window.state.zoneRadius || window.state.zoneRadius < 1000) {
                    window.state.zoneRadius = 2000;
                }
            }
            const nextRadius = Math.max(window.state.shrinkMinRadius, Math.round(window.state.zoneRadius * 0.8));
            if (nextRadius < window.state.zoneRadius) {
                window.state.zoneRadius = nextRadius;
                const lobbySlider = document.getElementById('lobby-radius-slider');
                const mapSlider = document.getElementById('map-radius-slider');
                const lobbyLbl = document.getElementById('lobby-radius-label');
                const mapLbl = document.getElementById('map-radius-label');
                if (lobbySlider) lobbySlider.value = nextRadius;
                if (mapSlider) mapSlider.value = nextRadius;
                if (lobbyLbl) lobbyLbl.textContent = `${nextRadius} m`;
                if (mapLbl) mapLbl.textContent = `${nextRadius} m`;
                drawActiveZone(false);
                checkPlayerZoneStatus();
                playBeep(520, 0.22);
                showToast(`📉 La zone rétrécit ! Nouveau rayon : ${nextRadius} m`, 'amber');
            }
        }

        // ==================== ZONE & CITY AUTOCOMPLETE ====================
        function setZoneMode(mode) {
            window.state.zoneMode = mode;
            const isCircle = mode === 'circle';
            document.getElementById('lobby-circle-controls').classList.toggle('hidden', !isCircle);
            document.getElementById('lobby-city-controls').classList.toggle('hidden', isCircle);
            document.getElementById('map-circle-controls').classList.toggle('hidden', !isCircle);
            document.getElementById('map-city-controls').classList.toggle('hidden', isCircle);
            drawActiveZone(false);
        }

        function updateCircleRadius(val) {
            window.state.zoneRadius = parseInt(val, 10);
            document.getElementById('lobby-radius-label').textContent = `${window.state.zoneRadius} m`;
            document.getElementById('map-radius-label').textContent = `${window.state.zoneRadius} m`;
            document.getElementById('lobby-radius-slider').value = window.state.zoneRadius;
            document.getElementById('map-radius-slider').value = window.state.zoneRadius;
            drawActiveZone(false);
        }

        let autocompleteTimer = null;
        function handleCityAutocomplete(query, source) {
            const box = document.getElementById(`${source}-city-suggestions`);
            if (!box) return;
            clearTimeout(autocompleteTimer);
            const cleanQ = normalizeText(query);
            if (cleanQ.length < 2) { box.classList.add('hidden'); return; }

            autocompleteTimer = setTimeout(async () => {
                try {
                    const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&limit=5&addressdetails=1&q=${encodeURIComponent(query)}`);
                    const data = await res.json();
                    box.innerHTML = '';
                    if (!data.length) { box.classList.add('hidden'); return; }
                    data.forEach(item => {
                        const btn = document.createElement('button');
                        btn.className = 'w-full text-left px-3 py-2 text-xs text-slate-200 hover:bg-white/10 border-b border-white/5 last:border-0 truncate';
                        btn.textContent = item.display_name;
                        btn.onclick = () => {
                            document.getElementById(`${source}-city-input`).value = item.name || item.display_name.split(',')[0];
                            box.classList.add('hidden');
                            searchCityBoundary(source, item.name || item.display_name.split(',')[0]);
                        };
                        box.appendChild(btn);
                    });
                    box.classList.remove('hidden');
                } catch (e) { box.classList.add('hidden'); }
            }, 300);
        }

        async function searchCityBoundary(source, overrideName) {
            const input = document.getElementById(`${source}-city-input`);
            const query = (overrideName || (input ? input.value : '')).trim();
            if (!query) return;
            showToast(`Recherche de ${query}...`, 'slate');
            try {
                const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&polygon_geojson=1&limit=5&q=${encodeURIComponent(query)}`);
                const results = await res.json();
                if (!results || !results.length) {
                    showToast('Ville introuvable.', 'amber');
                    return;
                }
                const withPoly = results.find(r => r.geojson && (r.geojson.type === 'Polygon' || r.geojson.type === 'MultiPolygon'));
                const chosen = withPoly || results[0];
                window.state.zoneCenter = [parseFloat(chosen.lat), parseFloat(chosen.lon)];
                window.state.zoneCityName = chosen.name || query;
                if (withPoly) {
                    window.state.zonePolygon = chosen.geojson;
                    window.state.zoneMode = 'city';
                } else {
                    window.state.zonePolygon = null;
                    window.state.zoneMode = 'circle';
                    window.state.zoneRadius = 2000;
                }
                drawActiveZone(true);
                showToast(`Zone réglée : ${window.state.zoneCityName}`, 'green');
            } catch (e) {
                showToast('Erreur de recherche de ville.', 'red');
            }
        }

        function setZoneAroundCurrentLocation(mode) {
            if (!navigator.geolocation || window.state.isDemoMode) {
                const [lat, lng] = window.state.myCoords;
                applyCurrentLocationZone(lat, lng, mode);
                return;
            }
            showToast('Localisation GPS en cours...', 'slate');
            navigator.geolocation.getCurrentPosition(
                (pos) => {
                    const { latitude, longitude } = pos.coords;
                    window.state.myCoords = [latitude, longitude];
                    if (window.state.players[window.state.userId]) {
                        window.state.players[window.state.userId].lat = latitude;
                        window.state.players[window.state.userId].lng = longitude;
                    }
                    applyCurrentLocationZone(latitude, longitude, mode);
                },
                () => {
                    showToast('GPS indisponible, position actuelle utilisée.', 'amber');
                    const [lat, lng] = window.state.myCoords;
                    applyCurrentLocationZone(lat, lng, mode);
                },
                { enableHighAccuracy: true, timeout: 8000, maximumAge: 5000 }
            );
        }

        async function applyCurrentLocationZone(lat, lng, mode) {
            if (mode === 'circle') {
                window.state.zoneCenter = [lat, lng];
                window.state.zonePolygon = null;
                setZoneMode('circle');
                drawActiveZone(true);
                showToast(`Cercle centré sur ta position (${window.state.zoneRadius} m) !`, 'green');
                return;
            }

            // Reverse geocode to detect the user's current city
            showToast('Détection de ta ville...', 'slate');
            try {
                const res = await fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}&zoom=10&addressdetails=1`);
                const data = await res.json();
                const addr = data.address || {};
                const cityName = addr.city || addr.town || addr.village || addr.municipality || addr.suburb || addr.county;
                if (!cityName) {
                    showToast('Ville introuvable, cercle utilisé.', 'amber');
                    applyCurrentLocationZone(lat, lng, 'circle');
                    return;
                }
                const lobbyInput = document.getElementById('lobby-city-input');
                const mapInput = document.getElementById('map-city-input');
                if (lobbyInput) lobbyInput.value = cityName;
                if (mapInput) mapInput.value = cityName;
                setZoneMode('city');
                await searchCityBoundary('map', cityName);
            } catch (e) {
                showToast('Erreur de détection de la ville.', 'red');
            }
        }

        // ==================== MAP & GAME SCREEN ====================
        function enterGameScreen() {
            document.getElementById('screen-home').classList.add('hidden');
            document.getElementById('screen-lobby').classList.add('hidden');
            document.getElementById('screen-game').classList.remove('hidden');

            if (!window.state.players[window.state.userId]) {
                window.state.players[window.state.userId] = {
                    pseudo: window.state.pseudo,
                    role: window.state.role,
                    lat: window.state.myCoords[0],
                    lng: window.state.myCoords[1],
                    pin: window.state.myCapturePin
                };
            }

            initMap();
            updateRoleUI();
            updateTransportUI();
            updateShrinkUI();
            window.state.shrinkCountdownSec = window.state.shrinkDelaySec;
            window.state.shrinkActive = false;
            document.getElementById('hud-room-code').textContent = window.state.roomCode;
            document.getElementById('btn-owner-restart').classList.toggle('hidden', !window.state.isHost);
            document.getElementById('demo-tools-box').classList.toggle('hidden', !window.state.isDemoMode);

            startRadarTimerLoop();
            if (window.state.isDemoMode) {
                startDemoBotMovement();
            } else {
                startGPSTracking();
            }
            if (window.lucide) lucide.createIcons();
        }

        function initMap() {
            if (window.state.map) {
                setTimeout(() => window.state.map.invalidateSize(), 150);
                drawActiveZone(true);
                updateMapMarkers();
                return;
            }
            window.state.map = L.map('map', { zoomControl: false }).setView(window.state.zoneCenter, 14);
            setMapLayer('dark');
            window.state.map.on('click', (e) => {
                if (window.state.zoneMode === 'circle') {
                    window.state.zoneCenter = [e.latlng.lat, e.latlng.lng];
                    drawActiveZone(false);
                }
            });
            drawActiveZone(true);
            updateMapMarkers();
        }

        function setMapLayer(theme) {
            window.state.mapTheme = theme;
            const mapEl = document.getElementById('map');
            if (window.state.tileLayer) window.state.map.removeLayer(window.state.tileLayer);
            if (theme === 'satellite') {
                mapEl.classList.remove('map-dark-filter');
                window.state.tileLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', { maxZoom: 19 }).addTo(window.state.map);
            } else {
                if (theme === 'dark') mapEl.classList.add('map-dark-filter');
                else mapEl.classList.remove('map-dark-filter');
                window.state.tileLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19 }).addTo(window.state.map);
            }
            ['dark', 'light', 'satellite'].forEach(k => {
                const b = document.getElementById(`layer-btn-${k}`);
                if (!b) return;
                b.className = k === theme
                    ? 'py-1.5 rounded-lg text-[10px] font-bold bg-amber-500/20 border border-amber-400 text-amber-300'
                    : 'py-1.5 rounded-lg text-[10px] font-bold bg-panel border border-white/10 text-slate-300';
            });
        }

        function drawActiveZone(fit = false) {
            if (!window.state.map) return;
            if (window.state.zoneCircle) window.state.map.removeLayer(window.state.zoneCircle);
            if (window.state.zonePolygonLayer) window.state.map.removeLayer(window.state.zonePolygonLayer);

            const statusEl = document.getElementById('hud-zone-status');
            if (window.state.zoneMode === 'city' && window.state.zonePolygon) {
                window.state.zonePolygonLayer = L.geoJSON(window.state.zonePolygon, {
                    style: { color: '#f59e0b', weight: 2.5, fillColor: '#f59e0b', fillOpacity: 0.08 }
                }).addTo(window.state.map);
                if (statusEl) statusEl.textContent = window.state.zoneCityName || 'Ville';
                if (fit) window.state.map.fitBounds(window.state.zonePolygonLayer.getBounds(), { padding: [24, 24] });
            } else {
                window.state.zoneCircle = L.circle(window.state.zoneCenter, {
                    radius: window.state.zoneRadius,
                    color: '#f59e0b',
                    weight: 2.5,
                    fillColor: '#f59e0b',
                    fillOpacity: 0.08
                }).addTo(window.state.map);
                if (statusEl) statusEl.textContent = `${window.state.zoneRadius} m`;
                if (fit) window.state.map.fitBounds(window.state.zoneCircle.getBounds(), { padding: [24, 24] });
            }
        }

        function toggleZonePanel() {
            document.getElementById('zone-settings-panel').classList.toggle('hidden');
        }

        function centerOnMe() {
            if (window.state.map) window.state.map.setView(window.state.myCoords, 15);
        }

        function updateRoleUI() {
            const isHunter = window.state.role === 'chasseur';
            const badge = document.getElementById('hud-role-badge');
            const roleTxt = document.getElementById('hud-role-text');
            if (badge) badge.className = `px-3 py-1.5 rounded-xl border backdrop-blur-md shadow-lg text-xs font-extrabold uppercase tracking-wider text-white flex items-center gap-1.5 ${isHunter ? 'bg-red-600/90 border-red-400/50' : 'bg-emerald-600/90 border-emerald-400/50'}`;
            if (roleTxt) roleTxt.textContent = isHunter ? 'CHASSEUR' : 'FUGITIF';

            document.getElementById('btn-action-capture').classList.toggle('hidden', !isHunter);
            document.getElementById('btn-action-mycode').classList.toggle('hidden', isHunter);

            const dot = document.getElementById('chat-team-dot');
            const title = document.getElementById('chat-team-title');
            if (dot) dot.className = `w-2.5 h-2.5 rounded-full ${isHunter ? 'bg-red-500' : 'bg-emerald-500'}`;
            if (title) title.textContent = isHunter ? 'Canal Chasseurs' : 'Canal Fugitifs';
            renderChatMessages();
        }

        function updateMapMarkers() {
            if (!window.state.map) return;
            const pingActive = window.state.pingActiveSec > 0;
            const now = Date.now();
            const existing = new Set(Object.keys(window.state.markers));

            Object.entries(window.state.players).forEach(([id, p]) => {
                existing.delete(id);
                const isMe = id === window.state.userId;
                const sameTeam = p.role === window.state.role;
                const speedExposed = (p.speedExposedUntil && p.speedExposedUntil > now) || (isMe && window.state.speedPenaltyUntil > now);
                const shouldShow = isMe || sameTeam || (window.state.role === 'chasseur' && p.role === 'fugitif' && (pingActive || speedExposed));

                if (!shouldShow) {
                    if (window.state.markers[id]) { window.state.map.removeLayer(window.state.markers[id]); delete window.state.markers[id]; }
                    return;
                }

                const color = p.role === 'chasseur' ? '#ef4444' : '#22c55e';
                const ringHtml = (p.role === 'fugitif' && (pingActive || speedExposed)) ? '<div class="radar-ping-ring"></div>' : '';
                const icon = L.divIcon({
                    className: 'custom-player-marker',
                    html: `<div style="position:relative;width:14px;height:14px;">${ringHtml}<div style="width:14px;height:14px;border-radius:9999px;background:${color};border:2.5px solid #fff;box-shadow:0 0 10px ${color};"></div><div style="position:absolute;top:16px;left:50%;transform:translateX(-50%);background:rgba(11,15,23,0.9);color:#fff;font-size:10px;font-weight:700;padding:1px 6px;border-radius:6px;white-space:nowrap;border:1px solid rgba(255,255,255,0.2);">${p.pseudo}</div></div>`,
                    iconSize: [14, 14],
                    iconAnchor: [7, 7],
                });

                if (window.state.markers[id]) {
                    window.state.markers[id].setLatLng([p.lat, p.lng]).setIcon(icon);
                } else {
                    window.state.markers[id] = L.marker([p.lat, p.lng], { icon }).addTo(window.state.map);
                }
            });

            existing.forEach(id => {
                window.state.map.removeLayer(window.state.markers[id]);
                delete window.state.markers[id];
            });
        }

        // ==================== ANTI-CHEAT SPEED ====================
        function haversineDistanceMeters(lat1, lon1, lat2, lon2) {
            const R = 6371000;
            const toRad = (deg) => (deg * Math.PI) / 180;
            const dLat = toRad(lat2 - lat1);
            const dLon = toRad(lon2 - lon1);
            const a = Math.sin(dLat / 2) ** 2 + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
            return R * (2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a)));
        }

        function getActiveSpeedLimitKmh() {
            if (window.state.allowVehicles) return Infinity;
            if (window.state.allowBikes) return 38;
            return 22;
        }

        function evaluateSpeedAntiCheat(lat, lng, rawSpeedMs) {
            try {
                const now = Date.now();
                let speedKmh = 0;
                if (typeof rawSpeedMs === 'number' && !isNaN(rawSpeedMs) && rawSpeedMs >= 0) {
                    speedKmh = rawSpeedMs * 3.6;
                } else if (window.state.lastGpsFix) {
                    const dtSec = (now - window.state.lastGpsFix.ts) / 1000;
                    if (dtSec >= 1) {
                        const distM = haversineDistanceMeters(window.state.lastGpsFix.lat, window.state.lastGpsFix.lng, lat, lng);
                        speedKmh = (distM / dtSec) * 3.6;
                    }
                }
                const roundedSpeed = Math.round(Math.min(180, Math.max(0, speedKmh)));
                window.state.currentSpeedKmh = roundedSpeed;
                window.state.lastGpsFix = { lat, lng, ts: now };

                const speedValEl = document.getElementById('hud-speed-value');
                const speedBoxEl = document.getElementById('hud-speed-box');
                const warnBanner = document.getElementById('speed-warning-banner');
                const warnText = document.getElementById('speed-warning-text');

                const limit = getActiveSpeedLimitKmh();
                const isOver = limit !== Infinity && roundedSpeed > limit;

                if (speedValEl) {
                    speedValEl.textContent = `${roundedSpeed} km/h`;
                    speedValEl.className = isOver ? 'text-xs font-mono font-extrabold text-red-400' : 'text-xs font-mono font-bold text-slate-200';
                }
                if (speedBoxEl) {
                    speedBoxEl.className = isOver
                        ? 'px-2.5 py-1 rounded-xl bg-red-600/30 border border-red-400 backdrop-blur-md shadow-lg text-right animate-pulse'
                        : 'px-2.5 py-1 rounded-xl bg-obsidian/90 border border-white/15 backdrop-blur-md shadow-lg text-right';
                }

                if (isOver) {
                    if (!window.state.overspeedStartTs) window.state.overspeedStartTs = now;
                    const elapsedSec = (now - window.state.overspeedStartTs) / 1000;
                    if (warnBanner && warnText) {
                        warnText.textContent = `VITESSE SUSPECTE : ${roundedSpeed} km/h (max ${limit}) !`;
                        warnBanner.classList.remove('hidden');
                    }
                    if (elapsedSec >= 6 && now > (window.state.speedPenaltyUntil || 0)) {
                        window.state.speedPenaltyUntil = now + 60000;
                        playErrorBeepSound();
                        if (window.state.players[window.state.userId]) {
                            window.state.players[window.state.userId].speedExposedUntil = window.state.speedPenaltyUntil;
                        }
                        broadcastLocalEvent({ type: 'speed_alert', runnerId: window.state.userId, pseudo: window.state.pseudo, speed: roundedSpeed });
                        showToast(`⚠️ Infraction vitesse (${roundedSpeed} km/h) ! Position révélée 60s.`, 'red');
                        updateMapMarkers();
                    }
                } else {
                    window.state.overspeedStartTs = null;
                    if (warnBanner) warnBanner.classList.add('hidden');
                }
            } catch (err) {
                console.warn('Anti-cheat speed check error:', err);
            }
        }

        function checkPlayerZoneStatus() {
            const dist = haversineDistanceMeters(window.state.myCoords[0], window.state.myCoords[1], window.state.zoneCenter[0], window.state.zoneCenter[1]);
            const out = window.state.zoneMode === 'circle' && dist > window.state.zoneRadius;
            document.getElementById('out-of-zone-banner')?.classList.toggle('hidden', !out);
        }

        function startGPSTracking() {
            if (!navigator.geolocation || window.state.isDemoMode) return;
            window.state.gpsWatchId = navigator.geolocation.watchPosition(
                (pos) => {
                    const { latitude, longitude, speed } = pos.coords;
                    evaluateSpeedAntiCheat(latitude, longitude, speed);
                    window.state.myCoords = [latitude, longitude];
                    if (window.state.players[window.state.userId]) {
                        window.state.players[window.state.userId].lat = latitude;
                        window.state.players[window.state.userId].lng = longitude;
                    }
                    updateMapMarkers();
                    checkPlayerZoneStatus();
                },
                (err) => console.warn('GPS error:', err),
                { enableHighAccuracy: true, maximumAge: 5000 }
            );
        }

        // ==================== DEMO BOTS & RADAR TIMER ====================
        function simulateGpsStep() {
            const dLat = (Math.random() - 0.5) * 0.0012;
            const dLng = (Math.random() - 0.5) * 0.0012;
            window.state.myCoords = [window.state.myCoords[0] + dLat, window.state.myCoords[1] + dLng];
            if (window.state.players[window.state.userId]) {
                window.state.players[window.state.userId].lat = window.state.myCoords[0];
                window.state.players[window.state.userId].lng = window.state.myCoords[1];
            }
            evaluateSpeedAntiCheat(window.state.myCoords[0], window.state.myCoords[1], 3.2);
            updateMapMarkers();
            checkPlayerZoneStatus();
        }

        function startDemoBotMovement() {
            clearInterval(window.state.demoBotInterval);
            window.state.demoBotInterval = setInterval(() => {
                Object.values(window.state.players).forEach(p => {
                    if (!p.isBot) return;
                    p.lat += (Math.random() - 0.5) * 0.00045;
                    p.lng += (Math.random() - 0.5) * 0.00045;
                });
                updateMapMarkers();
            }, 3000);
        }

        function startRadarTimerLoop() {
            clearInterval(window.state.radarInterval);
            window.state.radarInterval = setInterval(() => {
                if (window.state.pingActiveSec > 0) {
                    window.state.pingActiveSec--;
                    if (window.state.pingActiveSec === 0) {
                        document.getElementById('ping-alert-banner')?.classList.add('hidden');
                        updateMapMarkers();
                    }
                } else {
                    window.state.radarCountdownSec--;
                    if (window.state.radarCountdownSec <= 0) {
                        triggerRadarPing();
                    }
                }
                const mm = String(Math.floor(window.state.radarCountdownSec / 60)).padStart(2, '0');
                const ss = String(window.state.radarCountdownSec % 60).padStart(2, '0');
                const timerEl = document.getElementById('hud-radar-timer');
                if (timerEl) timerEl.textContent = window.state.pingActiveSec > 0 ? `PING ${window.state.pingActiveSec}s` : `${mm}:${ss}`;

                // Shrinking Zone Countdown
                if (window.state.shrinkEnabled) {
                    window.state.shrinkCountdownSec--;
                    if (window.state.shrinkCountdownSec <= 0) {
                        window.state.shrinkActive = true;
                        triggerZoneShrinkStep();
                        window.state.shrinkCountdownSec = window.state.shrinkIntervalSec;
                    }
                    const smm = String(Math.floor(Math.max(0, window.state.shrinkCountdownSec) / 60)).padStart(2, '0');
                    const sss = String(Math.max(0, window.state.shrinkCountdownSec) % 60).padStart(2, '0');
                    const shrinkTimerEl = document.getElementById('hud-shrink-timer');
                    if (shrinkTimerEl) shrinkTimerEl.textContent = `${smm}:${sss}`;
                }
            }, 1000);
        }

        function triggerRadarPing() {
            window.state.pingActiveSec = 15;
            window.state.radarCountdownSec = 180;
            playBeep(920, 0.18);
            document.getElementById('ping-alert-banner')?.classList.remove('hidden');
            updateMapMarkers();
        }

        // ==================== CAPTURE PIN ANTI-CHEAT ====================
        function openMyCodeModal() {
            document.getElementById('my-capture-pin-display').textContent = window.state.myCapturePin;
            document.getElementById('modal-mycode').classList.remove('hidden');
        }
        function closeMyCodeModal() { document.getElementById('modal-mycode').classList.add('hidden'); }
        function regenerateCapturePin() {
            window.state.myCapturePin = String(Math.floor(1000 + Math.random() * 9000));
            document.getElementById('my-capture-pin-display').textContent = window.state.myCapturePin;
            if (window.state.players[window.state.userId]) window.state.players[window.state.userId].pin = window.state.myCapturePin;
            showToast('Nouveau code généré !', 'green');
        }

        function openCaptureModal() {
            window.state.keypadBuffer = '';
            document.getElementById('capture-pin-input').textContent = '----';
            const hints = document.getElementById('demo-pin-hints');
            if (window.state.isDemoMode) {
                const list = Object.values(window.state.players).filter(p => p.isBot && p.role === 'fugitif').map(p => `${p.pseudo}: ${p.pin}`);
                hints.textContent = list.length ? `Codes démo → ${list.join(' | ')}` : 'Tous les fugitifs sont capturés !';
                hints.classList.remove('hidden');
            } else {
                hints.classList.add('hidden');
            }
            document.getElementById('modal-capture').classList.remove('hidden');
        }
        function closeCaptureModal() { document.getElementById('modal-capture').classList.add('hidden'); }
        function keypadPress(digit) {
            if (window.state.keypadBuffer.length >= 4) return;
            window.state.keypadBuffer += digit;
            document.getElementById('capture-pin-input').textContent = window.state.keypadBuffer.padEnd(4, '-');
        }
        function keypadClear() { window.state.keypadBuffer = ''; document.getElementById('capture-pin-input').textContent = '----'; }
        function keypadBackspace() { window.state.keypadBuffer = window.state.keypadBuffer.slice(0, -1); document.getElementById('capture-pin-input').textContent = window.state.keypadBuffer.padEnd(4, '-'); }

        function submitCapturePin() {
            const code = window.state.keypadBuffer;
            const matchEntry = Object.entries(window.state.players).find(([id, p]) => p.role === 'fugitif' && p.pin === code);
            if (!matchEntry) {
                playErrorBeepSound();
                const card = document.getElementById('capture-modal-card');
                card.classList.remove('animate-shake');
                void card.offsetWidth;
                card.classList.add('animate-shake');
                showToast('Code invalide !', 'red');
                return;
            }
            const [runnerId, runner] = matchEntry;
            applyCaptureEvent(runnerId, runner.pseudo, window.state.pseudo);
            broadcastLocalEvent({ type: 'capture_confirmed', runnerId, runnerPseudo: runner.pseudo, hunterPseudo: window.state.pseudo });
            closeCaptureModal();
        }

        function applyCaptureEvent(runnerId, runnerPseudo, hunterPseudo) {
            if (window.state.players[runnerId]) window.state.players[runnerId].role = 'chasseur';
            if (runnerId === window.state.userId) {
                window.state.role = 'chasseur';
                updateRoleUI();
            }
            const flash = document.getElementById('capture-flash');
            flash.classList.remove('hidden');
            setTimeout(() => flash.classList.add('hidden'), 350);
            playBeep(660, 0.25);
            showToast(`⚡ ${runnerPseudo} a été capturé par ${hunterPseudo} !`, 'red');
            updateMapMarkers();
        }

        // ==================== TEAM CHAT ====================
        function toggleChatPanel() {
            document.getElementById('chat-panel').classList.toggle('hidden');
            renderChatMessages();
        }
        function renderChatMessages() {
            const box = document.getElementById('chat-messages');
            if (!box) return;
            const msgs = window.state.messages[window.state.role] || [];
            if (!msgs.length) {
                box.innerHTML = `<div class="text-[11px] text-slate-500 text-center py-4">Aucun message dans le canal ${window.state.role === 'chasseur' ? 'Chasseurs' : 'Fugitifs'}.</div>`;
                return;
            }
            box.innerHTML = msgs.map(m => `<div class="bg-obsidian/80 border border-white/10 rounded-xl px-2.5 py-1.5"><span class="text-[10px] font-bold ${window.state.role === 'chasseur' ? 'text-red-400' : 'text-emerald-400'}">${m.pseudo}</span><div class="text-xs text-slate-200">${m.text}</div></div>`).join('');
            box.scrollTop = box.scrollHeight;
        }
        function handleChatSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if (!text) return;
            input.value = '';
            sendQuickMessage(text);
        }
        function sendQuickMessage(text) {
            const msg = { type: 'chat', team: window.state.role, pseudo: window.state.pseudo, text, ts: Date.now() };
            window.state.messages[window.state.role].push({ pseudo: msg.pseudo, text: msg.text, ts: msg.ts });
            renderChatMessages();
            broadcastLocalEvent(msg);
        }

        // ==================== LEAVE & RESTART ====================
        function openLeaveModal() { document.getElementById('modal-leave').classList.remove('hidden'); }
        function closeLeaveModal() { document.getElementById('modal-leave').classList.add('hidden'); }
        function confirmLeaveGame() {
            closeLeaveModal();
            clearInterval(window.state.radarInterval);
            clearInterval(window.state.demoBotInterval);
            if (window.state.gpsWatchId !== null && navigator.geolocation) {
                navigator.geolocation.clearWatch(window.state.gpsWatchId);
                window.state.gpsWatchId = null;
            }
            document.getElementById('ping-alert-banner')?.classList.add('hidden');
            document.getElementById('out-of-zone-banner')?.classList.add('hidden');
            document.getElementById('speed-warning-banner')?.classList.add('hidden');
            document.getElementById('zone-settings-panel')?.classList.add('hidden');
            leaveToHome();
        }

        function performGameRestart(broadcast = false) {
            window.state.radarCountdownSec = 180;
            window.state.pingActiveSec = 0;
            window.state.shrinkCountdownSec = window.state.shrinkDelaySec;
            window.state.shrinkActive = false;
            window.state.speedPenaltyUntil = 0;
            window.state.overspeedStartTs = null;
            window.state.myCapturePin = String(Math.floor(1000 + Math.random() * 9000));
                        Object.values(window.state.players).forEach(p => {
                p.speedExposedUntil = 0;
                if (p.isBot) p.role = 'fugitif';
            });
            document.getElementById('ping-alert-banner')?.classList.add('hidden');
            document.getElementById('speed-warning-banner')?.classList.add('hidden');
            updateMapMarkers();
            if (broadcast) broadcastLocalEvent({ type: 'game_restart' });
            showToast('Partie redémarrée !', 'amber');
        }

        // ==================== INIT ====================
        window.addEventListener('DOMContentLoaded', () => {
            applyLanguage();
            initBroadcastChannel();
            const params = new URLSearchParams(window.location.search);
            const roomParam = params.get('room');
            if (roomParam) document.getElementById('input-join-code').value = roomParam.toUpperCase();
            if (window.lucide) lucide.createIcons();
        });
    </script>
</body>
</html>
