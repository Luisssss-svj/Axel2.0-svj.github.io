# Axel2.0-svj.github.io
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>One Piece: Aventura Épica en el Nuevo Mundo</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Pirata One, Cinzel y Poppins -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800;900&family=Pirata+One&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        pirate: ['"Pirata One"', 'cursive'],
                        cinzel: ['"Cinzel"', 'serif'],
                        sans: ['"Poppins"', 'sans-serif'],
                    },
                    colors: {
                        ocean: {
                            950: '#041322',
                            900: '#071e36',
                            800: '#0d3257',
                            700: '#154c79',
                        },
                        parchment: {
                            100: '#fbf5e6',
                            200: '#f4e6c8',
                            300: '#e6cfa3',
                            400: '#d1b075',
                            800: '#4a3520',
                            900: '#2d1e10',
                        },
                        luffyRed: '#d62828',
                        strawGold: '#f7b538',
                    }
                }
            }
        }
    </script>

    <style>
        /* Texturas personalizadas y estilos piratas */
        body {
            background-color: #041322;
            background-image: 
                radial-gradient(circle at 20% 20%, rgba(21, 76, 121, 0.35) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(214, 40, 40, 0.15) 0%, transparent 50%),
                repeating-linear-gradient(45deg, rgba(255,255,255,0.015) 0px, rgba(255,255,255,0.015) 2px, transparent 2px, transparent 8px);
            color: #fbf5e6;
            overflow-x: hidden;
        }

        /* Textura de Pergamino Antiguo */
        .parchment-card {
            background-color: #f4e6c8;
            background-image: 
                radial-gradient(ellipse at center, rgba(251, 245, 230, 0.85) 0%, rgba(218, 189, 138, 0.96) 100%),
                repeating-linear-gradient(0deg, rgba(74, 53, 32, 0.03) 0px, rgba(74, 53, 32, 0.03) 1px, transparent 1px, transparent 4px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.65), inset 0 0 25px rgba(138, 96, 48, 0.45);
            border: 3px solid #5c3d1e;
            color: #2d1e10;
            position: relative;
            transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275), box-shadow 0.3s ease;
        }

        .parchment-card:hover {
            transform: translateY(-6px) rotate(0.8deg);
            box-shadow: 0 18px 35px rgba(247, 181, 56, 0.3), inset 0 0 25px rgba(138, 96, 48, 0.5);
        }

        /* Textura de Madera del Thousand Sunny */
        .wood-panel {
            background: linear-gradient(180deg, #5e3819 0%, #3e230d 100%);
            border: 3px solid #8c5828;
            box-shadow: 0 8px 20px rgba(0,0,0,0.6), inset 0 2px 4px rgba(255,255,255,0.15);
        }

        @keyframes floatBoat {
            0%, 100% { transform: translateY(0px) rotate(-1.5deg); }
            50% { transform: translateY(-10px) rotate(1.5deg); }
        }
        .animate-float {
            animation: floatBoat 4s ease-in-out infinite;
        }

        @keyframes pulseGold {
            0%, 100% { box-shadow: 0 0 10px rgba(247, 181, 56, 0.4); }
            50% { box-shadow: 0 0 25px rgba(247, 181, 56, 0.85); }
        }
        .glow-gold {
            animation: pulseGold 2.5s infinite;
        }

        /* Contenedor amplio y responsivo para Canvas de Juegos */
        .game-canvas-wrapper {
            position: relative;
            width: 100%;
            height: 520px;
            border-radius: 0.75rem;
            overflow: hidden;
            border: 4px solid #8c5828;
            box-shadow: inset 0 0 30px rgba(0,0,0,0.85);
            touch-action: none;
            user-select: none;
            background: #020813;
        }

        @media (max-width: 640px) {
            .game-canvas-wrapper {
                height: 440px;
            }
        }

        .game-canvas-wrapper:fullscreen {
            height: 100vh !important;
            width: 100vw !important;
            border-radius: 0;
            border: none;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* Botones táctiles arcade */
        .arcade-btn {
            box-shadow: 0 4px 0 rgba(0,0,0,0.6), inset 0 2px 3px rgba(255,255,255,0.25);
            transition: transform 0.08s ease, box-shadow 0.08s ease;
        }
        .arcade-btn:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 rgba(0,0,0,0.6);
        }

        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #041322;
        }
        ::-webkit-scrollbar-thumb {
            background: #8c5828;
            border-radius: 5px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #f7b538;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-luffyRed selection:text-white">

    <!-- ==================== BARRA DE NAVEGACIÓN SUPERIOR ==================== -->
    <header class="sticky top-0 z-40 wood-panel border-b-4 border-strawGold/60 backdrop-blur-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-wrap items-center justify-between py-3 gap-2">
                <!-- Logo Jolly Roger + Título -->
                <a href="#inicio" class="flex items-center gap-3 group">
                    <div class="w-11 h-11 rounded-full bg-ocean-950 border-2 border-strawGold flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform">
                        <svg viewBox="0 0 100 100" class="w-8 h-8">
                            <line x1="18" y1="22" x2="82" y2="78" stroke="#fbf5e6" stroke-width="8" stroke-linecap="round"/>
                            <line x1="82" y1="22" x2="18" y2="78" stroke="#fbf5e6" stroke-width="8" stroke-linecap="round"/>
                            <circle cx="50" cy="48" r="22" fill="#fbf5e6"/>
                            <rect x="39" y="63" width="22" height="14" rx="4" fill="#fbf5e6"/>
                            <circle cx="42" cy="48" r="5.5" fill="#041322"/>
                            <circle cx="58" cy="48" r="5.5" fill="#041322"/>
                            <line x1="45" y1="64" x2="45" y2="77" stroke="#041322" stroke-width="2"/>
                            <line x1="50" y1="64" x2="50" y2="77" stroke="#041322" stroke-width="2"/>
                            <line x1="55" y1="64" x2="55" y2="77" stroke="#041322" stroke-width="2"/>
                            <path d="M 28 36 Q 50 12 72 36 Z" fill="#f7b538" stroke="#2d1e10" stroke-width="2"/>
                            <rect x="29" y="31" width="42" height="5" fill="#d62828"/>
                            <ellipse cx="50" cy="36" rx="34" ry="5" fill="#f7b538" stroke="#2d1e10" stroke-width="2"/>
                        </svg>
                    </div>
                    <div>
                        <span class="font-pirate text-2xl sm:text-3xl tracking-wider text-strawGold drop-shadow">ONE PIECE</span>
                        <span class="hidden sm:block text-xs text-parchment-200 tracking-widest uppercase">Nuevo Mundo Arcade</span>
                    </div>
                </a>

                <!-- Enlaces de Navegación -->
                <nav class="flex items-center gap-2 sm:gap-5 text-xs sm:text-base font-semibold">
                    <a href="#inicio" class="text-parchment-100 hover:text-strawGold transition-colors px-2 py-1">Inicio</a>
                    <a href="#juegos" class="text-parchment-100 hover:text-strawGold transition-colors px-2 py-1">Juegos Épicos</a>
                    <a href="#tripulacion" class="text-parchment-100 hover:text-strawGold transition-colors px-2 py-1">Tripulación</a>
                    <a href="#mi-cartel" class="text-parchment-100 hover:text-strawGold transition-colors px-2 py-1">Mi Cartel</a>
                </nav>

                <!-- Controles de Audio y Contador de Berries Global -->
                <div class="flex items-center gap-2.5">
                    <button onclick="SoundEngine.toggleMute()" id="mute-btn" title="Activar/Silenciar Sonido" class="w-10 h-10 rounded-full bg-ocean-950 border-2 border-parchment-400/50 hover:border-strawGold flex items-center justify-center text-lg transition">
                        🔊
                    </button>

                    <a href="#mi-cartel" title="Tu Recompensa Total Guardada" class="flex items-center gap-2 bg-ocean-950/90 border-2 border-strawGold px-3.5 py-1.5 rounded-full shadow-inner hover:bg-ocean-900 transition">
                        <span class="text-strawGold font-cinzel font-black text-lg">฿</span>
                        <span id="nav-berries" class="font-cinzel font-bold text-white text-sm sm:text-base tracking-wide">0</span>
                        <span class="hidden md:inline text-xs text-parchment-300 uppercase">Berries</span>
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- ==================== SECCIÓN HERO / INICIO ==================== -->
    <section id="inicio" class="relative py-12 sm:py-16 px-4 overflow-hidden border-b-4 border-parchment-800">
        <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-center relative z-10">
            <div class="lg:col-span-7 text-center lg:text-left space-y-5">
                <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-luffyRed/20 border border-luffyRed text-strawGold text-xs sm:text-sm font-bold uppercase tracking-widest">
                    <span>🏴‍☠️</span> Edición Especial • Jefes Finales, Combos y Haki
                </div>
                
                <h1 class="font-pirate text-5xl sm:text-7xl lg:text-8xl text-parchment-100 leading-none drop-shadow-[0_5px_5px_rgba(0,0,0,0.9)]">
                    ¡CONQUISTA EL <span class="text-strawGold">NUEVO MUNDO</span>!
                </h1>
                
                <p class="text-parchment-200 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                    Enfréntate a <strong>Kaido en Onigashima</strong> con el Gear 5 de Luffy, domina el <strong>Parry Santoryu</strong> de Zoro, defiende el <strong>Thousand Sunny</strong> con Franky y Usopp, o cocina a toda velocidad en el <strong>Baratie</strong> con Sanji y Chopper.
                </p>

                <div class="flex flex-wrap justify-center lg:justify-start gap-4 pt-2">
                    <a href="#juegos" class="px-7 py-3.5 rounded-xl bg-gradient-to-r from-luffyRed to-red-700 hover:from-red-600 hover:to-luffyRed text-white font-bold text-lg shadow-lg shadow-red-950/60 border-2 border-strawGold/70 transform hover:scale-105 transition flex items-center gap-2">
                        <span>⚔️</span> ¡Entrar a la Arena!
                    </a>
                    <a href="#tripulacion" class="px-7 py-3.5 rounded-xl wood-panel hover:border-strawGold text-parchment-100 font-bold text-lg transform hover:scale-105 transition flex items-center gap-2">
                        <span>📜</span> Carteles Wanted
                    </a>
                </div>
            </div>

            <!-- Ilustración SVG Hero -->
            <div class="lg:col-span-5 flex justify-center">
                <div class="relative w-64 h-64 sm:w-80 sm:h-80 flex items-center justify-center animate-float">
                    <div class="absolute inset-0 rounded-full border-4 border-dashed border-strawGold/30 animate-[spin_40s_linear_infinite]"></div>
                    <div class="absolute inset-5 rounded-full bg-gradient-to-b from-ocean-700/60 to-ocean-950/90 border-4 border-strawGold shadow-2xl flex items-center justify-center overflow-hidden">
                        <div class="w-40 h-40 rounded-full bg-gradient-to-t from-luffyRed via-orange-500 to-strawGold opacity-80 blur-sm -translate-y-5"></div>
                        <svg viewBox="0 0 240 180" class="w-60 sm:w-72 relative z-10 drop-shadow-[0_15px_15px_rgba(0,0,0,0.85)]">
                            <ellipse cx="120" cy="115" rx="108" ry="28" fill="#c98a1e" stroke="#4a3520" stroke-width="3"/>
                            <path d="M 55 112 C 55 38, 185 38, 185 112 Z" fill="#f7b538" stroke="#4a3520" stroke-width="3"/>
                            <path d="M 75 72 Q 120 62 165 72" fill="none" stroke="#d9941c" stroke-width="2.5" stroke-dasharray="6,4"/>
                            <path d="M 65 90 Q 120 80 175 90" fill="none" stroke="#d9941c" stroke-width="2.5" stroke-dasharray="8,4"/>
                            <path d="M 95 55 L 105 70 M 92 61 L 101 57 M 98 67 L 107 63" stroke="#5c3d1e" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M 54 102 Q 120 116 186 102 L 188 115 Q 120 129 52 115 Z" fill="#d62828" stroke="#4a3520" stroke-width="2"/>
                            <path d="M 12 115 Q 120 148 228 115 Q 120 135 12 115 Z" fill="#f7b538" stroke="#4a3520" stroke-width="2"/>
                        </svg>
                        <svg viewBox="0 0 400 80" class="absolute bottom-0 left-0 w-full">
                            <path d="M0,35 Q50,15 100,35 T200,35 T300,35 T400,35 L400,80 L0,80 Z" fill="#0d3257"/>
                            <path d="M0,50 Q60,30 120,50 T240,50 T360,50 T400,50 L400,80 L0,80 Z" fill="#041322"/>
                        </svg>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SECCIÓN 2: ZONA DE 4 JUEGOS ELABORADOS ==================== -->
    <section id="juegos" class="py-14 px-3 sm:px-6 bg-ocean-900/60 border-b-4 border-parchment-800">
        <div class="max-w-7xl mx-auto">
            <div class="text-center max-w-3xl mx-auto mb-8 space-y-2">
                <span class="text-strawGold font-cinzel font-bold tracking-widest uppercase text-xs sm:text-sm">Cuatro Desafíos del Nuevo Mundo</span>
                <h2 class="font-pirate text-4xl sm:text-6xl text-parchment-100 drop-shadow">ARENA DE LOS SOMBRERO DE PAJA</h2>
                <p class="text-parchment-200 text-xs sm:text-base">
                    Cada juego guarda tu récord automáticamente y recompensa tu desempeño con millones de <strong class="text-strawGold">Berries</strong>. Usa pantalla completa para una experiencia inmersiva.
                </p>
            </div>

            <!-- Pestañas Selector de los 4 Juegos -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 mb-6" id="game-tabs">
                <button onclick="switchGame('luffy')" id="tab-luffy" class="game-tab-btn p-3.5 rounded-xl font-bold text-left border-2 transition-all flex items-center justify-between bg-luffyRed border-strawGold text-white shadow-lg">
                    <div class="flex items-center gap-3">
                        <span class="text-3xl">👒</span>
                        <div>
                            <div class="font-pirate text-xl tracking-wide leading-tight">Batalla en Onigashima</div>
                            <div class="text-xs opacity-90">Luffy vs Kaido (Boss)</div>
                        </div>
                    </div>
                    <span class="text-[11px] bg-black/40 px-2 py-0.5 rounded font-cinzel" id="rec-luffy">Récord: 0</span>
                </button>

                <button onclick="switchGame('zoro')" id="tab-zoro" class="game-tab-btn p-3.5 rounded-xl font-bold text-left border-2 transition-all flex items-center justify-between wood-panel border-parchment-400/30 text-parchment-200 hover:border-strawGold">
                    <div class="flex items-center gap-3">
                        <span class="text-3xl">⚔️</span>
                        <div>
                            <div class="font-pirate text-xl tracking-wide leading-tight">Duelo Santoryu</div>
                            <div class="text-xs opacity-90">Zoro Parry & Enma</div>
                        </div>
                    </div>
                    <span class="text-[11px] bg-black/40 px-2 py-0.5 rounded font-cinzel" id="rec-zoro">Récord: 0</span>
                </button>

                <button onclick="switchGame('sunny')" id="tab-sunny" class="game-tab-btn p-3.5 rounded-xl font-bold text-left border-2 transition-all flex items-center justify-between wood-panel border-parchment-400/30 text-parchment-200 hover:border-strawGold">
                    <div class="flex items-center gap-3">
                        <span class="text-3xl">🚢</span>
                        <div>
                            <div class="font-pirate text-xl tracking-wide leading-tight">Defensa del Sunny</div>
                            <div class="text-xs opacity-90">Franky & Usopp Artillería</div>
                        </div>
                    </div>
                    <span class="text-[11px] bg-black/40 px-2 py-0.5 rounded font-cinzel" id="rec-sunny">Oleada 1</span>
                </button>

                <button onclick="switchGame('kitchen')" id="tab-kitchen" class="game-tab-btn p-3.5 rounded-xl font-bold text-left border-2 transition-all flex items-center justify-between wood-panel border-parchment-400/30 text-parchment-200 hover:border-strawGold">
                    <div class="flex items-center gap-3">
                        <span class="text-3xl">🍖</span>
                        <div>
                            <div class="font-pirate text-xl tracking-wide leading-tight">Cocina del Baratie</div>
                            <div class="text-xs opacity-90">Sanji & Chopper Rush</div>
                        </div>
                    </div>
                    <span class="text-[11px] bg-black/40 px-2 py-0.5 rounded font-cinzel" id="rec-kitchen">Récord: 0</span>
                </button>
            </div>

            <!-- Contenedor Principal del Juego Activo -->
            <div class="wood-panel rounded-2xl p-3 sm:p-5 shadow-2xl">
                
                <!-- =========================================================================
                     JUEGO 1: LUFFY - ¡BATALLA EN ONIGASHIMA! (BEAT 'EM UP / BOSS RUSH)
                     ========================================================================= -->
                <div id="container-luffy" class="game-panel space-y-3">
                    <!-- Barra Superior de Estado -->
                    <div class="flex flex-wrap items-center justify-between gap-3 bg-ocean-950/90 p-3 rounded-xl border border-strawGold/40">
                        <div class="flex items-center gap-3">
                            <span class="text-2xl">🔥</span>
                            <div>
                                <h3 class="font-pirate text-2xl text-strawGold leading-none">Luffy: ¡Batalla en Onigashima!</h3>
                                <p class="text-[11px] sm:text-xs text-parchment-200">
                                    <strong>PC:</strong> WASD/Flechas mover • <kbd class="bg-ocean-800 px-1 rounded">J/Z</kbd> Pistol • <kbd class="bg-ocean-800 px-1 rounded">K/X</kbd> Gatling • <kbd class="bg-ocean-800 px-1 rounded">L/C</kbd> Red Hawk • <kbd class="bg-ocean-800 px-1 rounded">Shift</kbd> Soru Dash • <kbd class="bg-ocean-800 px-1 rounded">Espacio</kbd> Gear 5
                                </p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <button onclick="toggleFullscreen('luffy-wrapper')" class="px-3 py-1.5 rounded-lg bg-ocean-800 hover:bg-ocean-700 border border-strawGold/50 text-xs font-bold text-strawGold">
                                ⛶ Pantalla Completa
                            </button>
                        </div>
                    </div>

                    <!-- Contenedor Canvas Luffy -->
                    <div class="game-canvas-wrapper" id="luffy-wrapper">
                        <canvas id="canvas-luffy"></canvas>

                        <!-- Controles Táctiles On-Screen (Móvil / Tablet) -->
                        <div id="luffy-touch-controls" class="lg:hidden absolute inset-x-3 bottom-3 flex justify-between items-end pointer-events-none z-20">
                            <!-- Cruceta Izquierda -->
                            <div class="grid grid-cols-3 gap-1 w-32 h-32 pointer-events-auto opacity-85">
                                <div></div>
                                <button ontouchstart="LuffyGame.setKey('up', true)" ontouchend="LuffyGame.setKey('up', false)" class="arcade-btn bg-ocean-900/90 border border-strawGold/60 rounded-lg flex items-center justify-center text-white font-bold">▲</button>
                                <div></div>
                                <button ontouchstart="LuffyGame.setKey('left', true)" ontouchend="LuffyGame.setKey('left', false)" class="arcade-btn bg-ocean-900/90 border border-strawGold/60 rounded-lg flex items-center justify-center text-white font-bold">◀</button>
                                <button ontouchstart="LuffyGame.triggerDash()" class="arcade-btn bg-sky-700/90 border border-white/60 rounded-lg flex items-center justify-center text-[10px] font-bold">SORU</button>
                                <button ontouchstart="LuffyGame.setKey('right', true)" ontouchend="LuffyGame.setKey('right', false)" class="arcade-btn bg-ocean-900/90 border border-strawGold/60 rounded-lg flex items-center justify-center text-white font-bold">▶</button>
                                <div></div>
                                <button ontouchstart="LuffyGame.setKey('down', true)" ontouchend="LuffyGame.setKey('down', false)" class="arcade-btn bg-ocean-900/90 border border-strawGold/60 rounded-lg flex items-center justify-center text-white font-bold">▼</button>
                                <div></div>
                            </div>
                            <!-- Botones de Ataque Derecha -->
                            <div class="flex flex-col items-end gap-2 pointer-events-auto opacity-90">
                                <button ontouchstart="LuffyGame.activateGear5()" class="arcade-btn px-3 py-1.5 rounded-full bg-white text-purple-950 font-black text-xs border-2 border-purple-400 shadow-lg">
                                    ⚡ GEAR 5 / BAJRANG
                                </button>
                                <div class="flex gap-2">
                                    <button ontouchstart="LuffyGame.attack('hawk')" class="arcade-btn w-12 h-12 rounded-full bg-orange-600 border-2 border-strawGold text-white font-bold text-[10px] flex flex-col items-center justify-center">
                                        <span>🔥</span>HAWK
                                    </button>
                                    <button ontouchstart="LuffyGame.attack('gatling')" class="arcade-btn w-12 h-12 rounded-full bg-amber-600 border-2 border-strawGold text-white font-bold text-[10px] flex flex-col items-center justify-center">
                                        <span>👊</span>GATLING
                                    </button>
                                    <button ontouchstart="LuffyGame.attack('pistol')" class="arcade-btn w-14 h-14 rounded-full bg-luffyRed border-2 border-strawGold text-white font-bold text-xs flex flex-col items-center justify-center">
                                        <span>💥</span>PISTOL
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Overlay Inicio / Victoria / Derrota -->
                        <div id="overlay-luffy" class="absolute inset-0 bg-ocean-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-30">
                            <div class="text-5xl sm:text-6xl mb-2">🐉⚡</div>
                            <h4 class="font-pirate text-4xl sm:text-5xl text-strawGold mb-2" id="luffy-overlay-title">¡Azotea de Onigashima!</h4>
                            <p class="text-parchment-200 text-xs sm:text-sm max-w-lg mb-5 leading-relaxed" id="luffy-overlay-desc">
                                Derrota a las divisiones de los Piratas Bestias y enfréntate al Emperador <strong>Kaido</strong>. Llena tu medidor de Haki golpeando enemigos para despertar el <strong>GEAR 5 (Nika)</strong> y desatar el devastador <em>Bajrang Gun</em>.
                            </p>
                            <button onclick="LuffyGame.start()" class="px-8 py-3.5 rounded-xl bg-luffyRed hover:bg-red-600 text-white font-bold text-lg border-2 border-strawGold shadow-xl transform hover:scale-105 transition">
                                ¡Subir a la Azotea!
                            </button>
                        </div>
                    </div>
                </div>

                <!-- =========================================================================
                     JUEGO 2: ZORO - DUELO DE ESPADAS Y ONDAS SANTORYU
                     ========================================================================= -->
                <div id="container-zoro" class="game-panel hidden space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-3 bg-ocean-950/90 p-3 rounded-xl border border-strawGold/40">
                        <div class="flex items-center gap-3">
                            <span class="text-2xl">⚔️</span>
                            <div>
                                <h3 class="font-pirate text-2xl text-emerald-400 leading-none">Zoro: Duelo Santoryu & Enma</h3>
                                <p class="text-[11px] sm:text-xs text-parchment-200">
                                    <strong>PC:</strong> <kbd class="bg-ocean-800 px-1 rounded">A/◀</kbd> y <kbd class="bg-ocean-800 px-1 rounded">D/▶</kbd> Oni Giri (Dash) • <kbd class="bg-ocean-800 px-1 rounded">W/▲</kbd> Parry Perfecto • <kbd class="bg-ocean-800 px-1 rounded">S/▼</kbd> 1080 Pound Phoenix • <kbd class="bg-ocean-800 px-1 rounded">Espacio</kbd> Rey del Infierno
                                </p>
                            </div>
                        </div>
                        <button onclick="toggleFullscreen('zoro-wrapper')" class="px-3 py-1.5 rounded-lg bg-ocean-800 hover:bg-ocean-700 border border-strawGold/50 text-xs font-bold text-strawGold">
                            ⛶ Pantalla Completa
                        </button>
                    </div>

                    <div class="game-canvas-wrapper" id="zoro-wrapper">
                        <canvas id="canvas-zoro"></canvas>

                        <!-- Controles Táctiles Zoro -->
                        <div class="lg:hidden absolute inset-x-3 bottom-3 flex justify-between items-end pointer-events-none z-20">
                            <div class="flex gap-2 pointer-events-auto">
                                <button ontouchstart="ZoroGame.slashDirection(-1)" class="arcade-btn w-16 h-16 rounded-xl bg-emerald-900/90 border-2 border-emerald-400 text-white font-bold text-xs flex flex-col items-center justify-center">
                                    <span>◀⚔️</span>IZQ
                                </button>
                                <button ontouchstart="ZoroGame.slashDirection(1)" class="arcade-btn w-16 h-16 rounded-xl bg-emerald-900/90 border-2 border-emerald-400 text-white font-bold text-xs flex flex-col items-center justify-center">
                                    <span>⚔️▶</span>DER
                                </button>
                            </div>
                            <div class="flex flex-col items-end gap-2 pointer-events-auto">
                                <button ontouchstart="ZoroGame.unleashEnma()" class="arcade-btn px-3.5 py-1.5 rounded-full bg-purple-700 border-2 border-emerald-300 text-white font-black text-xs shadow-lg">
                                    🐉 ENMA: REY DEL INFIERNO
                                </button>
                                <div class="flex gap-2">
                                    <button ontouchstart="ZoroGame.rangedWave()" class="arcade-btn w-14 h-14 rounded-full bg-teal-700 border-2 border-strawGold text-white font-bold text-[10px] flex flex-col items-center justify-center">
                                        <span>🌪️</span>ONDA
                                    </button>
                                    <button ontouchstart="ZoroGame.triggerParry()" class="arcade-btn w-16 h-16 rounded-full bg-amber-600 border-2 border-white text-white font-black text-xs flex flex-col items-center justify-center">
                                        <span>🛡️</span>PARRY
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Overlay Zoro -->
                        <div id="overlay-zoro" class="absolute inset-0 bg-ocean-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-30">
                            <div class="text-5xl sm:text-6xl mb-2">🌙⚔️</div>
                            <h4 class="font-pirate text-4xl sm:text-5xl text-emerald-400 mb-2" id="zoro-overlay-title">Noche de Cerezo en Wano</h4>
                            <p class="text-parchment-200 text-xs sm:text-sm max-w-lg mb-5 leading-relaxed" id="zoro-overlay-desc">
                                Ninjas Oniwabanshu, cañonazos y espadachines te rodean por ambos flancos. Usa <strong>Oni Giri</strong> (Izquierda/Derecha) para atravesarlos, haz <strong>Parry</strong> justo antes del impacto para devolver proyectiles con Haki de Armadura y libera el poder de <strong>Enma</strong>.
                            </p>
                            <button onclick="ZoroGame.start()" class="px-8 py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-lg border-2 border-strawGold shadow-xl transform hover:scale-105 transition">
                                ¡Desenvainar Wado Ichimonji!
                            </button>
                        </div>
                    </div>
                </div>

                <!-- =========================================================================
                     JUEGO 3: FRANKY & USOPP - DEFENSA DEL THOUSAND SUNNY
                     ========================================================================= -->
                <div id="container-sunny" class="game-panel hidden space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-3 bg-ocean-950/90 p-3 rounded-xl border border-strawGold/40">
                        <div class="flex items-center gap-3">
                            <span class="text-2xl">🦁</span>
                            <div>
                                <h3 class="font-pirate text-2xl text-cyan-400 leading-none">Franky & Usopp: Defensa del Thousand Sunny</h3>
                                <p class="text-[11px] sm:text-xs text-parchment-200">
                                    Apunta con el <strong>ratón o dedo</strong> y haz clic/toca para disparar. Teclas <kbd class="bg-ocean-800 px-1 rounded">1</kbd> Cañón • <kbd class="bg-ocean-800 px-1 rounded">2</kbd> Pop Green • <kbd class="bg-ocean-800 px-1 rounded">3</kbd> Radical Beam • <kbd class="bg-ocean-800 px-1 rounded">R</kbd> Escudo Franky
                                </p>
                            </div>
                        </div>
                        <button onclick="toggleFullscreen('sunny-wrapper')" class="px-3 py-1.5 rounded-lg bg-ocean-800 hover:bg-ocean-700 border border-strawGold/50 text-xs font-bold text-strawGold">
                            ⛶ Pantalla Completa
                        </button>
                    </div>

                    <!-- Selector de Munición y Mejoras Rápidas -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                        <button onclick="SunnyGame.selectWeapon('cannon')" id="wpn-cannon" class="p-2 rounded-lg bg-cyan-800 border-2 border-strawGold text-white text-xs font-bold flex items-center justify-between">
                            <span>💣 1. Cañón Gaon</span>
                            <span class="text-strawGold">∞</span>
                        </button>
                        <button onclick="SunnyGame.selectWeapon('popgreen')" id="wpn-popgreen" class="p-2 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-parchment-200 text-xs font-bold flex items-center justify-between">
                            <span>🌿 2. Pop Green</span>
                            <span id="ammo-popgreen" class="text-emerald-400">Listo</span>
                        </button>
                        <button onclick="SunnyGame.selectWeapon('laser')" id="wpn-laser" class="p-2 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-parchment-200 text-xs font-bold flex items-center justify-between">
                            <span>⚡ 3. Radical Beam</span>
                            <span id="ammo-laser" class="text-cyan-300">0%</span>
                        </button>
                        <button onclick="SunnyGame.activateShield()" id="btn-franky-shield" class="p-2 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-parchment-200 text-xs font-bold flex items-center justify-between">
                            <span>🛡️ EscudoCola</span>
                            <span id="shield-status" class="text-amber-400">Listo</span>
                        </button>
                    </div>

                    <div class="game-canvas-wrapper" id="sunny-wrapper">
                        <canvas id="canvas-sunny"></canvas>

                        <!-- Modal de Mejoras entre Oleadas -->
                        <div id="sunny-upgrade-modal" class="hidden absolute inset-0 bg-ocean-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-5 text-center z-20">
                            <h4 class="font-pirate text-3xl sm:text-4xl text-strawGold mb-1">¡Oleada Naval Superada!</h4>
                            <p class="text-xs sm:text-sm text-parchment-200 mb-4">Franky y Usopp están listos para mejorar el Thousand Sunny antes del siguiente ataque:</p>
                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 max-w-2xl w-full">
                                <button onclick="SunnyGame.applyUpgrade('reload')" class="wood-panel hover:border-strawGold p-4 rounded-xl text-left transition transform hover:scale-105">
                                    <div class="text-2xl mb-1">⚙️</div>
                                    <div class="font-bold text-strawGold text-sm">Recarga Súper Cola</div>
                                    <div class="text-xs text-parchment-200 mt-1">+25% velocidad de disparo y recarga láser más rápida.</div>
                                </button>
                                <button onclick="SunnyGame.applyUpgrade('damage')" class="wood-panel hover:border-strawGold p-4 rounded-xl text-left transition transform hover:scale-105">
                                    <div class="text-2xl mb-1">💥</div>
                                    <div class="font-bold text-luffyRed text-sm">Pólvora de Kabuto</div>
                                    <div class="text-xs text-parchment-200 mt-1">+35% de daño explosivo y mayor radio en Pop Green.</div>
                                </button>
                                <button onclick="SunnyGame.applyUpgrade('repair')" class="wood-panel hover:border-strawGold p-4 rounded-xl text-left transition transform hover:scale-105">
                                    <div class="text-2xl mb-1">🔨</div>
                                    <div class="font-bold text-emerald-400 text-sm">Madera Árbol Adam</div>
                                    <div class="text-xs text-parchment-200 mt-1">Repara +50% del casco del Sunny y aumenta la resistencia máxima.</div>
                                </button>
                            </div>
                        </div>

                        <!-- Overlay Inicio Sunny -->
                        <div id="overlay-sunny" class="absolute inset-0 bg-ocean-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-30">
                            <div class="text-5xl sm:text-6xl mb-2">🚢⚡</div>
                            <h4 class="font-pirate text-4xl sm:text-5xl text-cyan-400 mb-2" id="sunny-overlay-title">¡Buster Call en el Horizonte!</h4>
                            <p class="text-parchment-200 text-xs sm:text-sm max-w-lg mb-5 leading-relaxed" id="sunny-overlay-desc">
                                La Marina ha rodeado el <strong>Thousand Sunny</strong> con fragatas, Pacifistas aéreos y un Acorazado de Vicealmirante. Calcula el viento, dispara los barriles de Cola flotantes para recargar energía y desata el <strong>¡SUUUUPER Radical Beam!</strong>
                            </p>
                            <button onclick="SunnyGame.start()" class="px-8 py-3.5 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white font-bold text-lg border-2 border-strawGold shadow-xl transform hover:scale-105 transition">
                                ¡A los Puestos de Batalla!
                            </button>
                        </div>
                    </div>
                </div>

                <!-- =========================================================================
                     JUEGO 4: SANJI & CHOPPER - COCINA DEL BARATIE & CURACIÓN
                     ========================================================================= -->
                <div id="container-kitchen" class="game-panel hidden space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-3 bg-ocean-950/90 p-3 rounded-xl border border-strawGold/40">
                        <div class="flex items-center gap-3">
                            <span class="text-2xl">🍳</span>
                            <div>
                                <h3 class="font-pirate text-2xl text-amber-400 leading-none">Sanji & Chopper: Cocina del Baratie</h3>
                                <p class="text-[11px] sm:text-xs text-parchment-200">
                                    Haz <strong>clic o toca</strong> las estaciones de cocina para preparar ingredientes, cocinar en la parrilla sin quemarlos y servir a la tripulación antes de que pierdan la paciencia.
                                </p>
                            </div>
                        </div>
                        <button onclick="toggleFullscreen('kitchen-wrapper')" class="px-3 py-1.5 rounded-lg bg-ocean-800 hover:bg-ocean-700 border border-strawGold/50 text-xs font-bold text-strawGold">
                            ⛶ Pantalla Completa
                        </button>
                    </div>

                    <div class="game-canvas-wrapper" id="kitchen-wrapper">
                        <canvas id="canvas-kitchen"></canvas>

                        <!-- Overlay Inicio Cocina -->
                        <div id="overlay-kitchen" class="absolute inset-0 bg-ocean-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-30">
                            <div class="text-5xl sm:text-6xl mb-2">🍖🩺</div>
                            <h4 class="font-pirate text-4xl sm:text-5xl text-amber-400 mb-2" id="kitchen-overlay-title">¡Hora Punta en el Baratie!</h4>
                            <p class="text-parchment-200 text-xs sm:text-sm max-w-lg mb-5 leading-relaxed" id="kitchen-overlay-desc">
                                Prepara <strong>Carne Asada</strong> para Luffy, <strong>Onigiri y Sake</strong> para Zoro, <strong>Tarta de Mandarina</strong> para Nami y <strong>Algodón de Azúcar</strong> para Chopper. Encadena entregas rápidas para encender el <strong>Diable Jambe</strong> (cocción instantánea y puntos x2) y activar las curas de paciencia de Chopper.
                            </p>
                            <button onclick="KitchenGame.start()" class="px-8 py-3.5 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-bold text-lg border-2 border-strawGold shadow-xl transform hover:scale-105 transition">
                                ¡Encender los Fogones!
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ==================== SECCIÓN 3: TRIPULACIÓN (CARTELES WANTED) ==================== -->
    <section id="tripulacion" class="py-16 px-4 max-w-7xl mx-auto">
        <div class="text-center max-w-3xl mx-auto mb-12 space-y-3">
            <span class="text-strawGold font-cinzel font-bold tracking-widest uppercase text-sm">Cuartel General de la Marina</span>
            <h2 class="font-pirate text-4xl sm:text-6xl text-parchment-100 drop-shadow">CARTELES DE RECOMPENSA</h2>
            <p class="text-parchment-200 text-sm sm:text-base">
                Haz clic en cualquier cartel <span class="text-strawGold font-semibold">WANTED</span> para inspeccionar las habilidades, Frutas del Diablo y curiosidades de los 10 integrantes de la banda.
            </p>
        </div>

        <div id="wanted-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
            <!-- Renderizado desde JS -->
        </div>
    </section>

    <!-- ==================== SECCIÓN 4: TU PROPIO CARTEL WANTED PERSONALIZADO ==================== -->
    <section id="mi-cartel" class="py-16 px-4 max-w-6xl mx-auto border-t-4 border-parchment-800">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
            <div class="lg:col-span-6 space-y-6">
                <div class="inline-block px-3.5 py-1 rounded-full bg-strawGold/20 border border-strawGold text-strawGold text-xs font-bold uppercase tracking-widest">
                    Progreso Guardado Automáticamente
                </div>
                <h2 class="font-pirate text-4xl sm:text-6xl text-parchment-100 leading-none">
                    TU CARTEL <span class="text-luffyRed">WANTED</span> OFICIAL
                </h2>
                <p class="text-parchment-200 text-sm sm:text-base leading-relaxed">
                    Tus victorias contra Kaido, tus parries con Zoro, las oleadas defendidas en el Sunny y los banquetes servidos aumentan tu recompensa en <strong>Berries</strong>. Personaliza tu cartel y alcanza el título de <strong>Rey de los Piratas</strong>.
                </p>

                <div class="wood-panel p-5 rounded-xl space-y-4">
                    <div>
                        <label for="pirate-name-input" class="block text-xs uppercase tracking-wider text-strawGold font-bold mb-1.5">Tu Nombre Pirata:</label>
                        <input type="text" id="pirate-name-input" maxlength="22" placeholder="Ej: Portgas D. Alex" value="MONKEY D. TÚ"
                            class="w-full px-4 py-2.5 rounded-lg bg-ocean-950 border-2 border-parchment-400/50 focus:border-strawGold text-white font-cinzel font-bold outline-none transition">
                    </div>

                    <div>
                        <label class="block text-xs uppercase tracking-wider text-strawGold font-bold mb-1.5">Elige tu Emblema Pirata:</label>
                        <div class="flex flex-wrap gap-2.5" id="avatar-selector">
                            <button onclick="selectPirateAvatar('🏴‍☠️')" class="avatar-opt w-11 h-11 rounded-lg bg-ocean-950 border-2 border-strawGold text-2xl flex items-center justify-center hover:scale-110 transition">🏴‍☠️</button>
                            <button onclick="selectPirateAvatar('👒')" class="avatar-opt w-11 h-11 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-2xl flex items-center justify-center hover:scale-110 transition">👒</button>
                            <button onclick="selectPirateAvatar('⚔️')" class="avatar-opt w-11 h-11 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-2xl flex items-center justify-center hover:scale-110 transition">⚔️</button>
                            <button onclick="selectPirateAvatar('🔥')" class="avatar-opt w-11 h-11 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-2xl flex items-center justify-center hover:scale-110 transition">🔥</button>
                            <button onclick="selectPirateAvatar('⚡')" class="avatar-opt w-11 h-11 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-2xl flex items-center justify-center hover:scale-110 transition">⚡</button>
                            <button onclick="selectPirateAvatar('👑')" class="avatar-opt w-11 h-11 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-2xl flex items-center justify-center hover:scale-110 transition">👑</button>
                        </div>
                    </div>

                    <div class="pt-2 border-t border-parchment-400/20">
                        <div class="flex justify-between text-xs font-bold mb-1">
                            <span class="text-parchment-200">Rango Actual: <span id="user-rank-name" class="text-strawGold">Pirata Novato</span></span>
                            <span id="next-rank-label" class="text-parchment-300">Siguiente: Supernova (฿ 100M)</span>
                        </div>
                        <div class="w-full h-3 bg-ocean-950 rounded-full overflow-hidden border border-parchment-400/30">
                            <div id="rank-progress-bar" class="h-full bg-gradient-to-r from-strawGold to-luffyRed transition-all duration-500" style="width: 5%"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Cartel Wanted Renderizado en Vivo -->
            <div class="lg:col-span-6 flex justify-center">
                <div class="parchment-card w-full max-w-sm p-5 rounded-sm select-none glow-gold">
                    <div class="border-2 border-parchment-900 p-3 flex flex-col items-center text-center">
                        <h3 class="font-cinzel font-black text-4xl sm:text-5xl tracking-[0.18em] text-parchment-900 leading-none">WANTED</h3>
                        <p class="font-cinzel font-bold text-xs tracking-[0.28em] text-parchment-900 mt-1 mb-2">DEAD OR ALIVE</p>
                        
                        <div class="w-full h-52 bg-gradient-to-b from-sky-800 via-ocean-800 to-ocean-950 border-2 border-parchment-900 flex flex-col items-center justify-center relative overflow-hidden mb-3">
                            <div class="absolute inset-0 opacity-20 bg-[radial-gradient(#f7b538_1px,transparent_1px)] [background-size:12px_12px]"></div>
                            <span id="poster-avatar-display" class="text-7xl drop-shadow-[0_6px_6px_rgba(0,0,0,0.8)] transform hover:scale-110 transition">🏴‍☠️</span>
                            <span id="poster-rank-badge" class="mt-3 px-3 py-0.5 bg-luffyRed text-white font-cinzel font-bold text-xs tracking-widest uppercase rounded border border-strawGold">
                                PIRATA NOVATO
                            </span>
                        </div>

                        <div id="poster-name-display" class="font-cinzel font-black text-2xl sm:text-3xl tracking-wider text-parchment-900 uppercase truncate w-full">
                            MONKEY D. TÚ
                        </div>

                        <div class="w-full flex items-center justify-center gap-1.5 my-2 py-1 border-y border-parchment-800/40">
                            <span class="font-cinzel font-black text-2xl text-parchment-900">฿</span>
                            <span id="poster-berries-display" class="font-cinzel font-black text-2xl sm:text-3xl tracking-tight text-parchment-900">0</span>
                            <span class="font-cinzel font-bold text-lg text-parchment-900">-</span>
                        </div>

                        <div class="w-full flex justify-between items-end text-[9px] font-cinzel font-bold text-parchment-800 mt-1">
                            <span>KONO SAKUHIN HA FICTION DETHUNODE</span>
                            <span class="text-sm font-black tracking-widest">MARINE</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== PIE DE PÁGINA ==================== -->
    <footer class="wood-panel border-t-4 border-strawGold/50 py-8 px-4 text-center text-parchment-200 text-sm">
        <div class="max-w-4xl mx-auto space-y-2">
            <p class="font-pirate text-2xl text-strawGold tracking-wider">PIRATAS DEL SOMBRERO DE PAJA • THOUSAND SUNNY</p>
            <p class="text-xs text-parchment-300">
                Proyecto interactivo de One Piece con motor de audio sintetizado y gráficos vectoriales en tiempo real.
            </p>
        </div>
    </footer>

    <!-- ==================== MODAL DE DETALLES DE PERSONAJE ==================== -->
    <div id="character-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm" onclick="closeCharacterModal(event)">
        <div class="parchment-card max-w-lg w-full p-6 rounded-lg shadow-2xl relative" onclick="event.stopPropagation()">
            <button onclick="closeCharacterModal()" class="absolute top-3 right-3 w-9 h-9 rounded-full bg-parchment-900 text-parchment-100 font-bold flex items-center justify-center hover:bg-luffyRed transition">
                ✕
            </button>
            <div id="modal-body" class="space-y-4"></div>
        </div>
    </div>

    <!-- ==================== NOTIFICACIÓN FLOTANTE (TOAST) ==================== -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== LÓGICA JAVASCRIPT COMPLETA ==================== -->
    <script>
        /* =========================================================================
           0. MOTOR DE AUDIO SINTETIZADO (WEB AUDIO API - SIN ARCHIVOS EXTERNOS)
           ========================================================================= */
        const SoundEngine = (() => {
            let ctx = null;
            let muted = false;

            function init() {
                if (!ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) ctx = new AudioCtx();
                }
                if (ctx && ctx.state === 'suspended') {
                    ctx.resume();
                }
            }

            function toggleMute() {
                muted = !muted;
                document.getElementById('mute-btn').textContent = muted ? '🔇' : '🔊';
                if (!muted) {
                    init();
                    playCoin();
                }
            }

            function playTone(freq, type, duration, vol = 0.15, slideFreq = null) {
                if (muted) return;
                init();
                if (!ctx) return;

                const now = ctx.currentTime;
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = type;
                osc.frequency.setValueAtTime(freq, now);
                if (slideFreq) {
                    osc.frequency.exponentialRampToValueAtTime(slideFreq, now + duration);
                }

                gain.gain.setValueAtTime(vol, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start(now);
                osc.stop(now + duration);
            }

            function playNoise(duration, vol = 0.2, filterFreq = 800) {
                if (muted) return;
                init();
                if (!ctx) return;

                const bufferSize = ctx.sampleRate * duration;
                const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    data[i] = Math.random() * 2 - 1;
                }

                const noise = ctx.createBufferSource();
                noise.buffer = buffer;

                const filter = ctx.createBiquadFilter();
                filter.type = 'lowpass';
                filter.frequency.value = filterFreq;

                const gain = ctx.createGain();
                const now = ctx.currentTime;
                gain.gain.setValueAtTime(vol, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

                noise.connect(filter);
                filter.connect(gain);
                gain.connect(ctx.destination);
                noise.start(now);
            }

            return {
                toggleMute,
                playPunch() {
                    playTone(150, 'triangle', 0.14, 0.22, 45);
                    playNoise(0.08, 0.14, 1200);
                },
                playFire() {
                    playNoise(0.35, 0.25, 650);
                    playTone(220, 'sawtooth', 0.25, 0.15, 70);
                },
                playSlash() {
                    playTone(750, 'sawtooth', 0.12, 0.15, 180);
                    playNoise(0.1, 0.15, 2500);
                },
                playParry() {
                    playTone(1350, 'sine', 0.28, 0.25, 2200);
                    playTone(1950, 'triangle', 0.22, 0.18, 2800);
                },
                playCannon() {
                    playNoise(0.4, 0.3, 350);
                    playTone(110, 'sine', 0.35, 0.28, 32);
                },
                playLaser() {
                    playTone(980, 'sawtooth', 0.45, 0.22, 160);
                    playTone(490, 'square', 0.45, 0.15, 80);
                },
                playCoin() {
                    playTone(987, 'sine', 0.09, 0.15);
                    setTimeout(() => playTone(1318, 'sine', 0.22, 0.15), 75);
                },
                playPowerUp() {
                    const notes = [330, 440, 554, 659, 880];
                    notes.forEach((n, idx) => {
                        setTimeout(() => playTone(n, 'triangle', 0.18, 0.16), idx * 55);
                    });
                },
                playHit() {
                    playTone(120, 'sawtooth', 0.22, 0.24, 40);
                },
                playSuccess() {
                    playTone(523, 'triangle', 0.12, 0.18);
                    setTimeout(() => playTone(659, 'triangle', 0.12, 0.18), 90);
                    setTimeout(() => playTone(784, 'triangle', 0.25, 0.2), 180);
                }
            };
        })();

        /* =========================================================================
           1. DATOS DE LA TRIPULACIÓN Y GUARDADO EN LOCALSTORAGE
           ========================================================================= */
        const strawHatCrew = [
            {
                name: "MONKEY D. LUFFY",
                epithet: "Sombrero de Paja",
                role: "Capitán",
                bounty: "3,000,000,000",
                emoji: "👒",
                bgGradient: "from-red-700 via-red-900 to-stone-900",
                devilFruit: "Hito Hito no Mi, Modelo: Nika (Gomu Gomu)",
                haki: "Conquistador, Armadura y Observación Avanzados",
                description: "Fundador y capitán de los Piratas del Sombrero de Paja. Su cuerpo tiene las propiedades de la goma y su sueño es encontrar el One Piece para convertirse en el Rey de los Piratas.",
                curiosity: "Su comida favorita es absolutamente cualquier tipo de carne y puede recuperarse de heridas graves simplemente comiendo y durmiendo."
            },
            {
                name: "RORONOA ZORO",
                epithet: "Cazador de Piratas",
                role: "Espadachín",
                bounty: "1,111,000,000",
                emoji: "⚔️",
                bgGradient: "from-emerald-700 via-emerald-950 to-stone-900",
                devilFruit: "Ninguna (Maestro del Santoryu)",
                haki: "Conquistador, Armadura y Observación",
                description: "Primer miembro en unirse a Luffy. Utiliza el estilo de tres espadas (Santoryu) y busca derrotar a Dracule Mihawk para ser el mejor espadachín del mundo.",
                curiosity: "Tiene el peor sentido de la orientación de todo el Grand Line; puede perderse incluso caminando en línea recta."
            },
            {
                name: "NAMI",
                epithet: "Gata Ladrona",
                role: "Navegante",
                bounty: "366,000,000",
                emoji: "🍊",
                bgGradient: "from-orange-500 via-amber-800 to-stone-900",
                devilFruit: "Ninguna (Sorcery Clima-Tact con Zeus)",
                haki: "Observación (intuición climática)",
                description: "La brillante navegante capaz de predecir cualquier fenómeno climático del Nuevo Mundo. Su sueño es dibujar un mapa completo de todo el mundo.",
                curiosity: "Adora el dinero y las mandarinas de Bell-mère que cultiva en la cubierta del Thousand Sunny."
            },
            {
                name: "GOD USOPP",
                epithet: "Rey de los Francotiradores",
                role: "Francotirador",
                bounty: "500,000,000",
                emoji: "🎯",
                bgGradient: "from-yellow-600 via-amber-900 to-stone-900",
                devilFruit: "Ninguna (Munición Pop Green)",
                haki: "Observación",
                description: "Un tirador con puntería sobrehumana capaz de acertar objetivos a kilómetros de distancia. Aspira a convertirse en un valiente guerrero del mar.",
                curiosity: "Muchas de las historias ficticias que inventaba en su aldea natal terminaron haciéndose realidad en el Grand Line."
            },
            {
                name: "VINSMOKE SANJI",
                epithet: "Pierna Negra",
                role: "Cocinero",
                bounty: "1,032,000,000",
                emoji: "🔥",
                bgGradient: "from-amber-500 via-yellow-900 to-stone-900",
                devilFruit: "Ninguna (Estilo Pierna Negra / Ifrit Jambe)",
                haki: "Observación y Armadura",
                description: "El chef maestro de la tripulación que jamás usa sus manos para pelear para no dañarlas. Busca el legendario mar All Blue.",
                curiosity: "Su código de caballerosidad le impide golpear jamás a una mujer, sin importar el peligro."
            },
            {
                name: "TONY TONY CHOPPER",
                epithet: "Amante del Algodón de Azúcar",
                role: "Médico",
                bounty: "1,000",
                emoji: "🩺",
                bgGradient: "from-pink-500 via-rose-900 to-stone-900",
                devilFruit: "Hito Hito no Mi (Zoan Humano)",
                haki: "No confirmado",
                description: "Un reno de nariz azul que comió la Fruta Humano-Humano. Gracias a sus Rumble Balls puede acceder a múltiples transformaciones de combate y curación.",
                curiosity: "La Marina cree erróneamente que es simplemente la mascota de la tripulación, razón por la cual su recompensa es tan baja."
            },
            {
                name: "NICO ROBIN",
                epithet: "Niña Demonio",
                role: "Arqueóloga",
                bounty: "930,000,000",
                emoji: "📜",
                bgGradient: "from-purple-700 via-indigo-950 to-stone-900",
                devilFruit: "Hana Hana no Mi (Paramecia)",
                haki: "Armadura (Demonio Fleur)",
                description: "La única superviviente de Ohara capaz de leer los antiguos Poneglyphs para revelar la historia del Siglo Vacío.",
                curiosity: "Suele hacer comentarios muy oscuros y macabros con una sonrisa totalmente serena."
            },
            {
                name: "FRANKY",
                epithet: "Cyborg",
                role: "Carpintero Naval",
                bounty: "394,000,000",
                emoji: "🥤",
                bgGradient: "from-cyan-600 via-blue-950 to-stone-900",
                devilFruit: "Ninguna (Cyborg impulsado por refresco de cola)",
                haki: "No confirmado",
                description: "El constructor del Thousand Sunny con madera del árbol de Adam. Su cuerpo está repleto de armamento pesado y láseres.",
                curiosity: "Su personalidad cambia ligeramente dependiendo del tipo de bebida que cargue en su refrigerador interno."
            },
            {
                name: "BROOK",
                epithet: "Soul King",
                role: "Músico / Espadachín",
                bounty: "383,000,000",
                emoji: "🎻",
                bgGradient: "from-slate-600 via-zinc-900 to-black",
                devilFruit: "Yomi Yomi no Mi (Paramecia Resurrección)",
                haki: "No confirmado",
                description: "Un esqueleto viviente con cabello afro que revivió gracias a su Fruta del Diablo. Utiliza música y esgrima helada del inframundo.",
                curiosity: "A pesar de no tener ojos, estómago ni piel, hace chistes constantes sobre ello: '¡Yohohoho!'"
            },
            {
                name: "JINBE",
                epithet: "Caballero del Mar",
                role: "Timonel",
                bounty: "1,100,000,000",
                emoji: "🌊",
                bgGradient: "from-blue-600 via-ocean-900 to-stone-950",
                devilFruit: "Ninguna (Maestro del Karate Gyojin)",
                haki: "Armadura y Observación",
                description: "Un Gyojin tiburón ballena ex-Shichibukai y timonel experto capaz de manipular las corrientes marinas.",
                curiosity: "Es el miembro más sensato y experimentado de la banda, actuando a menudo como la voz de la razón."
            }
        ];

        const STORAGE_KEY = 'onepiece_grandline_save_v2';
        let playerData = {
            berries: 0,
            pirateName: 'MONKEY D. TÚ',
            avatar: '🏴‍☠️',
            records: {
                luffy: 0,
                zoro: 0,
                sunny: 1,
                kitchen: 0
            }
        };

        function loadSaveData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    playerData = { ...playerData, ...parsed, records: { ...playerData.records, ...(parsed.records || {}) } };
                }
            } catch (e) {}
            document.getElementById('pirate-name-input').value = playerData.pirateName;
            document.getElementById('poster-name-display').textContent = playerData.pirateName;
            selectPirateAvatar(playerData.avatar, false);
            updateBountyUI();
            updateRecordBadges();
        }

        function saveProgress() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(playerData));
            } catch (e) {}
            updateRecordBadges();
        }

        function updateRecordBadges() {
            document.getElementById('rec-luffy').textContent = `Récord: ${playerData.records.luffy}`;
            document.getElementById('rec-zoro').textContent = `Récord: ${playerData.records.zoro}`;
            document.getElementById('rec-sunny').textContent = `Oleada ${playerData.records.sunny}`;
            document.getElementById('rec-kitchen').textContent = `Récord: ${playerData.records.kitchen}`;
        }

        function renderWantedPosters() {
            const grid = document.getElementById('wanted-grid');
            grid.innerHTML = strawHatCrew.map((member, index) => `
                <div onclick="openCharacterModal(${index})" class="parchment-card p-3 rounded-sm cursor-pointer flex flex-col justify-between group">
                    <div class="border-2 border-parchment-900 p-2 flex flex-col items-center text-center h-full">
                        <div class="font-cinzel font-black text-2xl tracking-[0.15em] text-parchment-900 leading-none">WANTED</div>
                        <div class="font-cinzel font-bold text-[9px] tracking-[0.22em] text-parchment-900 mt-0.5 mb-2">DEAD OR ALIVE</div>
                        
                        <div class="w-full h-36 bg-gradient-to-b ${member.bgGradient} border-2 border-parchment-900 flex flex-col items-center justify-center relative overflow-hidden mb-2">
                            <span class="text-5xl group-hover:scale-125 transition-transform duration-300 drop-shadow-md">${member.emoji}</span>
                            <span class="absolute bottom-1 right-1 bg-black/75 text-strawGold text-[10px] px-1.5 py-0.5 rounded font-semibold">
                                ${member.role}
                            </span>
                        </div>

                        <div class="font-cinzel font-black text-base tracking-wide text-parchment-900 uppercase leading-tight line-clamp-1">
                            ${member.name}
                        </div>
                        <div class="text-[11px] font-semibold text-parchment-800 italic mb-1">
                            "${member.epithet}"
                        </div>

                        <div class="w-full flex items-center justify-center gap-1 mt-auto pt-1 border-t border-parchment-800/40">
                            <span class="font-cinzel font-black text-sm text-parchment-900">฿</span>
                            <span class="font-cinzel font-black text-sm tracking-tight text-parchment-900">${member.bounty}</span>
                            <span class="font-cinzel font-bold text-xs text-parchment-900">-</span>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCharacterModal(index) {
            const m = strawHatCrew[index];
            const modal = document.getElementById('character-modal');
            const body = document.getElementById('modal-body');

            body.innerHTML = `
                <div class="flex flex-col sm:flex-row items-center gap-4 border-b-2 border-parchment-800/30 pb-4">
                    <div class="w-24 h-24 rounded-lg bg-gradient-to-b ${m.bgGradient} border-2 border-parchment-900 flex items-center justify-center text-5xl shrink-0 shadow-md">
                        ${m.emoji}
                    </div>
                    <div class="text-center sm:text-left">
                        <span class="px-2.5 py-0.5 bg-luffyRed text-white text-xs font-bold uppercase rounded tracking-wider">${m.role}</span>
                        <h3 class="font-cinzel font-black text-2xl sm:text-3xl text-parchment-900 mt-1">${m.name}</h3>
                        <p class="font-cinzel font-bold text-sm text-parchment-800">Apodo: "${m.epithet}"</p>
                        <p class="font-cinzel font-black text-lg text-luffyRed mt-1">Recompensa: ฿ ${m.bounty}</p>
                    </div>
                </div>
                <div class="space-y-2.5 text-sm text-parchment-900">
                    <p><strong>🍎 Fruta del Diablo / Estilo:</strong> ${m.devilFruit}</p>
                    <p><strong>⚡ Haki:</strong> ${m.haki}</p>
                    <p class="leading-relaxed bg-parchment-100/70 p-3 rounded border border-parchment-400">${m.description}</p>
                    <p class="text-xs italic bg-amber-900/10 p-2.5 rounded border-l-4 border-luffyRed">
                        <strong>💡 Dato Curioso:</strong> ${m.curiosity}
                    </p>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeCharacterModal(e) {
            if (!e || e.target.id === 'character-modal') {
                const modal = document.getElementById('character-modal');
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        /* =========================================================================
           2. SISTEMA DE RECOMPENSA DEL USUARIO (BERRIES Y RANGOS)
           ========================================================================= */
        const pirateRanks = [
            { min: 0, title: "Pirata Novato", next: 50000000 },
            { min: 50000000, title: "Capitán Promesa", next: 100000000 },
            { min: 100000000, title: "Supernova", next: 500000000 },
            { min: 500000000, title: "Comandante de Flota", next: 1500000000 },
            { min: 1500000000, title: "Emperador del Mar (Yonkou)", next: 5564800000 },
            { min: 5564800000, title: "REY DE LOS PIRATAS", next: null }
        ];

        function addBerries(amount, reason = "") {
            if (amount <= 0) return;
            playerData.berries += Math.floor(amount);
            saveProgress();
            updateBountyUI();
            SoundEngine.playCoin();
            showToast(`+฿ ${Math.floor(amount).toLocaleString('es-MX')} Berries ${reason ? '(' + reason + ')' : ''}`);
        }

        function updateBountyUI() {
            const formatted = playerData.berries.toLocaleString('es-MX');
            document.getElementById('nav-berries').textContent = formatted;
            document.getElementById('poster-berries-display').textContent = formatted;

            let currentRank = pirateRanks[0];
            for (let r of pirateRanks) {
                if (playerData.berries >= r.min) currentRank = r;
            }

            document.getElementById('user-rank-name').textContent = currentRank.title;
            document.getElementById('poster-rank-badge').textContent = currentRank.title;

            if (currentRank.next) {
                const progress = Math.min(100, Math.max(4, ((playerData.berries - currentRank.min) / (currentRank.next - currentRank.min)) * 100));
                document.getElementById('rank-progress-bar').style.width = `${progress}%`;
                document.getElementById('next-rank-label').textContent = `Siguiente meta: ฿ ${currentRank.next.toLocaleString('es-MX')}`;
            } else {
                document.getElementById('rank-progress-bar').style.width = `100%`;
                document.getElementById('next-rank-label').textContent = `¡Has superado a Gol D. Roger!`;
            }
        }

        document.getElementById('pirate-name-input').addEventListener('input', (e) => {
            const val = e.target.value.trim().toUpperCase() || "PIRATA SIN NOMBRE";
            playerData.pirateName = val;
            document.getElementById('poster-name-display').textContent = val;
            saveProgress();
        });

        function selectPirateAvatar(emoji, persist = true) {
            playerData.avatar = emoji;
            document.getElementById('poster-avatar-display').textContent = emoji;
            document.querySelectorAll('.avatar-opt').forEach(btn => {
                btn.classList.remove('border-strawGold');
                btn.classList.add('border-parchment-400/30');
                if (btn.textContent.trim() === emoji) {
                    btn.classList.remove('border-parchment-400/30');
                    btn.classList.add('border-strawGold');
                }
            });
            if (persist) saveProgress();
        }

        function showToast(message) {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            toast.className = "bg-ocean-950 border-2 border-strawGold text-strawGold font-cinzel font-bold px-4 py-2.5 rounded-xl shadow-2xl flex items-center gap-2 text-xs sm:text-sm transform transition-all duration-300 translate-y-2 opacity-0";
            toast.innerHTML = `<span>💰</span> <span>${message}</span>`;
            container.appendChild(toast);

            requestAnimationFrame(() => toast.classList.remove('translate-y-2', 'opacity-0'));
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }

        /* =========================================================================
           3. NAVEGACIÓN DE JUEGOS Y PANTALLA COMPLETA
           ========================================================================= */
        let activeGameTab = 'luffy';

        function switchGame(tab) {
            activeGameTab = tab;
            LuffyGame.stop();
            ZoroGame.stop();
            SunnyGame.stop();
            KitchenGame.stop();

            document.querySelectorAll('.game-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById(`container-${tab}`).classList.remove('hidden');

            document.querySelectorAll('.game-tab-btn').forEach(btn => {
                btn.className = "game-tab-btn p-3.5 rounded-xl font-bold text-left border-2 transition-all flex items-center justify-between wood-panel border-parchment-400/30 text-parchment-200 hover:border-strawGold";
            });

            const activeColors = {
                luffy: "bg-luffyRed border-strawGold text-white shadow-lg",
                zoro: "bg-emerald-700 border-strawGold text-white shadow-lg",
                sunny: "bg-cyan-700 border-strawGold text-white shadow-lg",
                kitchen: "bg-amber-600 border-strawGold text-white shadow-lg"
            };

            const activeBtn = document.getElementById(`tab-${tab}`);
            activeBtn.className = `game-tab-btn p-3.5 rounded-xl font-bold text-left border-2 transition-all flex items-center justify-between ${activeColors[tab]}`;

            resizeAllCanvases();
        }

        function toggleFullscreen(wrapperId) {
            const el = document.getElementById(wrapperId);
            if (!document.fullscreenElement) {
                if (el.requestFullscreen) el.requestFullscreen();
            } else {
                if (document.exitFullscreen) document.exitFullscreen();
            }
            setTimeout(resizeAllCanvases, 150);
        }

        function resizeCanvasToWrapper(canvas, wrapperId) {
            const wrapper = document.getElementById(wrapperId);
            if (!wrapper || !canvas) return;
            const rect = wrapper.getBoundingClientRect();
            if (rect.width > 0 && rect.height > 0) {
                canvas.width = rect.width;
                canvas.height = rect.height;
            }
        }

        function resizeAllCanvases() {
            resizeCanvasToWrapper(document.getElementById('canvas-luffy'), 'luffy-wrapper');
            resizeCanvasToWrapper(document.getElementById('canvas-zoro'), 'zoro-wrapper');
            resizeCanvasToWrapper(document.getElementById('canvas-sunny'), 'sunny-wrapper');
            resizeCanvasToWrapper(document.getElementById('canvas-kitchen'), 'kitchen-wrapper');
        }
        window.addEventListener('resize', resizeAllCanvases);
        document.addEventListener('fullscreenchange', () => setTimeout(resizeAllCanvases, 100));

        /* =========================================================================
           JUEGO 1: LUFFY - ¡BATALLA EN ONIGASHIMA! (BEAT 'EM UP / BOSS RUSH)
           ========================================================================= */
        const LuffyGame = (() => {
            const canvas = document.getElementById('canvas-luffy');
            const ctx = canvas.getContext('2d');
            let animId = null;

            const keys = { up: false, down: false, left: false, right: false };
            let state = { running: false };

            window.addEventListener('keydown', (e) => {
                if (activeGameTab !== 'luffy' || !state.running) return;
                const k = e.key.toLowerCase();
                if (k === 'w' || e.key === 'ArrowUp') keys.up = true;
                if (k === 's' || e.key === 'ArrowDown') keys.down = true;
                if (k === 'a' || e.key === 'ArrowLeft') keys.left = true;
                if (k === 'd' || e.key === 'ArrowRight') keys.right = true;
                if (k === 'j' || k === 'z') attack('pistol');
                if (k === 'k' || k === 'x') attack('gatling');
                if (k === 'l' || k === 'c') attack('hawk');
                if (e.key === 'Shift') triggerDash();
                if (e.key === ' ') { e.preventDefault(); activateGear5(); }
            });

            window.addEventListener('keyup', (e) => {
                const k = e.key.toLowerCase();
                if (k === 'w' || e.key === 'ArrowUp') keys.up = false;
                if (k === 's' || e.key === 'ArrowDown') keys.down = false;
                if (k === 'a' || e.key === 'ArrowLeft') keys.left = false;
                if (k === 'd' || e.key === 'ArrowRight') keys.right = false;
            });

            function setKey(dir, val) { keys[dir] = val; }

            function start() {
                resizeCanvasToWrapper(canvas, 'luffy-wrapper');
                document.getElementById('overlay-luffy').classList.add('hidden');
                state = {
                    running: true,
                    score: 0,
                    wave: 1,
                    luffy: {
                        x: 130,
                        y: canvas.height * 0.68,
                        hp: 100,
                        maxHp: 100,
                        facing: 1,
                        haki: 30,
                        gear5: false,
                        gear5Timer: 0,
                        dashTimer: 0,
                        invuln: 0,
                        attackAnim: null
                    },
                    enemies: [],
                    boss: null,
                    projectiles: [],
                    particles: [],
                    floatingTexts: [],
                    shake: 0,
                    spawnTimer: 0,
                    killsInWave: 0
                };
                spawnWaveEnemies();
                if (animId) cancelAnimationFrame(animId);
                loop();
            }

            function stop() {
                state.running = false;
                if (animId) cancelAnimationFrame(animId);
            }

            function triggerDash() {
                if (!state.running || state.luffy.dashTimer > 0) return;
                state.luffy.dashTimer = 14;
                state.luffy.invuln = 16;
                SoundEngine.playSlash();
                spawnParticles(state.luffy.x, state.luffy.y, '#38bdf8', 10);
            }

            function activateGear5() {
                if (!state.running) return;
                const L = state.luffy;
                if (L.gear5) {
                    // En Gear 5, volver a pulsar lanza BAJRANG GUN
                    if (!L.attackAnim) {
                        L.attackAnim = { type: 'bajrang', timer: 32, maxTimer: 32 };
                        state.shake = 22;
                        SoundEngine.playFire();
                        // Daño masivo en pantalla
                        state.enemies.forEach(en => damageEnemy(en, 160, '#f7b538'));
                        if (state.boss) damageBoss(140, '#f7b538');
                        addFloatText(L.x + 80, L.y - 90, "¡BAJRANG GUN!", "#ffffff");
                    }
                    return;
                }
                if (L.haki >= 100) {
                    L.gear5 = true;
                    L.gear5Timer = 480; // 8 segundos
                    L.hp = Math.min(L.maxHp, L.hp + 30);
                    state.shake = 20;
                    SoundEngine.playPowerUp();
                    spawnParticles(L.x, L.y, '#ffffff', 35);
                    addFloatText(L.x, L.y - 60, "¡GEAR 5: DESPERTAR NIKA!", "#ffffff");
                }
            }

            function attack(type) {
                if (!state.running) return;
                const L = state.luffy;
                if (L.attackAnim && L.attackAnim.timer > 6) return;

                if (type === 'pistol') {
                    L.attackAnim = { type: 'pistol', timer: 16, maxTimer: 16 };
                    SoundEngine.playPunch();
                    checkMeleeHit(190, 55, L.gear5 ? 45 : 26, '#f7b538');
                } else if (type === 'gatling') {
                    L.attackAnim = { type: 'gatling', timer: 24, maxTimer: 24 };
                    SoundEngine.playPunch();
                    setTimeout(() => SoundEngine.playPunch(), 80);
                    checkMeleeHit(170, 75, L.gear5 ? 65 : 38, '#ef4444');
                } else if (type === 'hawk') {
                    L.attackAnim = { type: 'hawk', timer: 22, maxTimer: 22 };
                    state.shake = 10;
                    SoundEngine.playFire();
                    checkMeleeHit(230, 70, L.gear5 ? 95 : 58, '#f97316');
                }
            }

            function checkMeleeHit(range, heightTol, dmg, color) {
                const L = state.luffy;
                const minX = L.facing === 1 ? L.x - 10 : L.x - range;
                const maxX = L.facing === 1 ? L.x + range : L.x + 10;

                for (let i = state.enemies.length - 1; i >= 0; i--) {
                    const en = state.enemies[i];
                    if (en.x >= minX && en.x <= maxX && Math.abs(en.y - L.y) <= heightTol) {
                        damageEnemy(en, dmg, color);
                        en.x += L.facing * 24;
                    }
                }
                if (state.boss) {
                    const B = state.boss;
                    if (B.x >= minX - 40 && B.x <= maxX + 40 && Math.abs(B.y - L.y) <= heightTol + 30) {
                        damageBoss(dmg, color);
                    }
                }
            }

            function damageEnemy(en, dmg, color) {
                en.hp -= dmg;
                en.flash = 6;
                spawnParticles(en.x, en.y - 20, color, 10);
                addFloatText(en.x, en.y - 45, `-${dmg}`, color);
                if (!state.luffy.gear5) {
                    state.luffy.haki = Math.min(100, state.luffy.haki + 8);
                }
                if (en.hp <= 0) {
                    state.score += en.points;
                    state.killsInWave++;
                    const idx = state.enemies.indexOf(en);
                    if (idx > -1) state.enemies.splice(idx, 1);
                }
            }

            function damageBoss(dmg, color) {
                const B = state.boss;
                if (!B) return;
                B.hp -= dmg;
                B.flash = 6;
                spawnParticles(B.x, B.y - 40, color, 14);
                addFloatText(B.x, B.y - 80, `-${dmg}`, color);
                if (!state.luffy.gear5) {
                    state.luffy.haki = Math.min(100, state.luffy.haki + 6);
                }
                if (B.hp <= 0) {
                    state.score += 1500;
                    state.shake = 25;
                    SoundEngine.playSuccess();
                    spawnParticles(B.x, B.y - 40, '#f7b538', 50);
                    state.boss = null;
                    endGame(true);
                }
            }

            function spawnWaveEnemies() {
                const W = canvas.width;
                const H = canvas.height;
                const floorMin = H * 0.52;
                const floorMax = H * 0.88;

                if (state.wave === 3 && !state.boss) {
                    // Jefe Final: KAIDO REY BESTIA
                    state.boss = {
                        name: "KAIDO - REY DE LAS BESTIAS",
                        x: W - 140,
                        y: H * 0.68,
                        hp: 750,
                        maxHp: 750,
                        attackTimer: 90,
                        telegraph: null,
                        flash: 0
                    };
                    addFloatText(W / 2, H * 0.35, "¡EL EMPERADOR KAIDO HA APARECIDO!", "#ef4444");
                    return;
                }

                const count = 2 + state.wave;
                for (let i = 0; i < count; i++) {
                    const isBrute = Math.random() < 0.35;
                    state.enemies.push({
                        x: W + 40 + i * 70,
                        y: floorMin + Math.random() * (floorMax - floorMin),
                        hp: isBrute ? 95 : 50,
                        maxHp: isBrute ? 95 : 50,
                        speed: isBrute ? 1.3 : 2.1,
                        type: isBrute ? 'brute' : 'pirate',
                        points: isBrute ? 200 : 100,
                        cooldown: 60 + Math.random() * 40,
                        flash: 0
                    });
                }
            }

            function spawnParticles(x, y, color, count = 10) {
                for (let i = 0; i < count; i++) {
                    state.particles.push({
                        x, y,
                        vx: (Math.random() - 0.5) * 9,
                        vy: (Math.random() - 0.5) * 9,
                        life: 1,
                        color
                    });
                }
            }

            function addFloatText(x, y, text, color) {
                state.floatingTexts.push({ x, y, text, color, life: 1 });
            }

            function endGame(victory) {
                state.running = false;
                if (state.score > playerData.records.luffy) {
                    playerData.records.luffy = state.score;
                }
                const earned = state.score * 45000 + (victory ? 50000000 : 0);
                addBerries(earned, victory ? "Victoria vs Kaido" : "Batalla Onigashima");

                document.getElementById('luffy-overlay-title').textContent = victory ? "¡KAIDO DERROTADO!" : "¡Has caído en combate!";
                document.getElementById('luffy-overlay-desc').innerHTML = `
                    Puntuación Final: <strong>${state.score} pts</strong><br>
                    Recompensa obtenida: <strong class="text-strawGold">฿ ${earned.toLocaleString('es-MX')} Berries</strong>
                `;
                document.getElementById('overlay-luffy').classList.remove('hidden');
            }

            function loop() {
                if (!state.running) return;
                const W = canvas.width;
                const H = canvas.height;
                const L = state.luffy;
                const floorMin = H * 0.50;
                const floorMax = H * 0.90;

                // Movimiento Luffy
                const spd = L.dashTimer > 0 ? 12 : (L.gear5 ? 6 : 4.5);
                if (keys.left) { L.x -= spd; L.facing = -1; }
                if (keys.right) { L.x += spd; L.facing = 1; }
                if (keys.up) L.y -= spd * 0.75;
                if (keys.down) L.y += spd * 0.75;

                L.x = Math.max(40, Math.min(W - 40, L.x));
                L.y = Math.max(floorMin, Math.min(floorMax, L.y));

                if (L.dashTimer > 0) L.dashTimer--;
                if (L.invuln > 0) L.invuln--;
                if (L.attackAnim) {
                    L.attackAnim.timer--;
                    if (L.attackAnim.timer <= 0) L.attackAnim = null;
                }
                if (L.gear5) {
                    L.gear5Timer--;
                    L.haki = (L.gear5Timer / 480) * 100;
                    if (L.gear5Timer <= 0) {
                        L.gear5 = false;
                        L.haki = 0;
                    }
                }

                // Progresión de oleadas
                if (state.enemies.length === 0 && !state.boss) {
                    state.wave++;
                    spawnWaveEnemies();
                }

                // Actualizar enemigos
                for (let en of state.enemies) {
                    if (en.flash > 0) en.flash--;
                    const dx = L.x - en.x;
                    const dy = L.y - en.y;
                    const dist = Math.hypot(dx, dy);
                    if (dist > 52) {
                        en.x += (dx / dist) * en.speed;
                        en.y += (dy / dist) * en.speed * 0.7;
                    } else {
                        en.cooldown--;
                        if (en.cooldown <= 0) {
                            en.cooldown = 75;
                            if (L.invuln <= 0) {
                                L.hp -= en.type === 'brute' ? 14 : 8;
                                L.invuln = 25;
                                state.shake = 8;
                                SoundEngine.playHit();
                                spawnParticles(L.x, L.y - 20, '#ef4444', 8);
                            }
                        }
                    }
                }

                // Lógica del Jefe KAIDO
                if (state.boss) {
                    const B = state.boss;
                    if (B.flash > 0) B.flash--;
                    const dx = L.x - B.x;
                    const dy = L.y - B.y;
                    const dist = Math.hypot(dx, dy);

                    if (!B.telegraph) {
                        if (dist > 110) {
                            B.x += (dx / dist) * 1.6;
                            B.y += (dy / dist) * 1.1;
                        }
                        B.attackTimer--;
                        if (B.attackTimer <= 0) {
                            const atkType = Math.random() < 0.5 ? 'bolo' : 'bagua';
                            B.telegraph = { type: atkType, timer: 50, targetX: L.x, targetY: L.y };
                            B.attackTimer = 110;
                        }
                    } else {
                        B.telegraph.timer--;
                        if (B.telegraph.timer <= 0) {
                            if (B.telegraph.type === 'bolo') {
                                // Aliento de Fuego Bolo Breath
                                SoundEngine.playFire();
                                state.projectiles.push({
                                    x: B.x - 40, y: B.y - 35,
                                    vx: -8.5, vy: (L.y - B.y) * 0.03,
                                    radius: 26, color: '#f97316', dmg: 18
                                });
                            } else {
                                // Thunder Bagua (Embestida eléctrica)
                                SoundEngine.playCannon();
                                state.shake = 16;
                                B.x = Math.max(90, Math.min(W - 90, B.telegraph.targetX + 40));
                                B.y = B.telegraph.targetY;
                                if (Math.hypot(L.x - B.x, L.y - B.y) < 95 && L.invuln <= 0) {
                                    L.hp -= 22;
                                    L.invuln = 35;
                                    spawnParticles(L.x, L.y - 20, '#a855f7', 20);
                                }
                            }
                            B.telegraph = null;
                        }
                    }
                }

                // Proyectiles enemigos
                for (let i = state.projectiles.length - 1; i >= 0; i--) {
                    const p = state.projectiles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    if (Math.hypot(p.x - L.x, p.y - (L.y - 20)) < p.radius + 20 && L.invuln <= 0) {
                        L.hp -= p.dmg;
                        L.invuln = 30;
                        state.shake = 12;
                        SoundEngine.playHit();
                        spawnParticles(L.x, L.y - 20, p.color, 16);
                        state.projectiles.splice(i, 1);
                        continue;
                    }
                    if (p.x < -50 || p.x > W + 50) state.projectiles.splice(i, 1);
                }

                // ==================== RENDERIZADO CANVAS ONIGASHIMA ====================
                ctx.save();
                if (state.shake > 0) {
                    ctx.translate((Math.random() - 0.5) * 10, (Math.random() - 0.5) * 10);
                    state.shake--;
                }

                // Cielo nocturno tormentoso con luna llena
                const sky = ctx.createLinearGradient(0, 0, 0, floorMin);
                sky.addColorStop(0, L.gear5 ? '#1e1b4b' : '#090d16');
                sky.addColorStop(1, L.gear5 ? '#581c87' : '#31102f');
                ctx.fillStyle = sky;
                ctx.fillRect(0, 0, W, floorMin);

                // Luna llena gigante
                ctx.fillStyle = L.gear5 ? '#fef08a' : '#fde047';
                ctx.beginPath();
                ctx.arc(W * 0.78, H * 0.22, 46, 0, Math.PI * 2);
                ctx.fill();

                // Nubes de batalla
                ctx.fillStyle = 'rgba(255,255,255,0.06)';
                ctx.beginPath();
                ctx.arc(W * 0.25, H * 0.2, 60, 0, Math.PI * 2);
                ctx.arc(W * 0.33, H * 0.22, 45, 0, Math.PI * 2);
                ctx.fill();

                // Suelo de roca de la azotea de Onigashima
                const ground = ctx.createLinearGradient(0, floorMin, 0, H);
                ground.addColorStop(0, '#292524');
                ground.addColorStop(1, '#1c1917');
                ctx.fillStyle = ground;
                ctx.fillRect(0, floorMin, W, H - floorMin);
                ctx.strokeStyle = '#78716c';
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.moveTo(0, floorMin);
                ctx.lineTo(W, floorMin);
                ctx.stroke();

                // Dibujar Enemigos
                for (let en of state.enemies) {
                    ctx.save();
                    ctx.translate(en.x, en.y);
                    // Sombra
                    ctx.fillStyle = 'rgba(0,0,0,0.45)';
                    ctx.beginPath();
                    ctx.ellipse(0, 0, 22, 8, 0, 0, Math.PI * 2);
                    ctx.fill();

                    // Cuerpo Pirata Bestia
                    ctx.fillStyle = en.flash > 0 ? '#ffffff' : (en.type === 'brute' ? '#7e22ce' : '#475569');
                    const scale = en.type === 'brute' ? 1.3 : 1;
                    ctx.fillRect(-16 * scale, -44 * scale, 32 * scale, 38 * scale);
                    // Cuernos
                    ctx.fillStyle = '#fde68a';
                    ctx.beginPath();
                    ctx.moveTo(-12 * scale, -44 * scale);
                    ctx.lineTo(-20 * scale, -58 * scale);
                    ctx.lineTo(-6 * scale, -44 * scale);
                    ctx.moveTo(12 * scale, -44 * scale);
                    ctx.lineTo(20 * scale, -58 * scale);
                    ctx.lineTo(6 * scale, -44 * scale);
                    ctx.fill();

                    // Mini barra de vida
                    ctx.fillStyle = '#000';
                    ctx.fillRect(-20, -66 * scale, 40, 5);
                    ctx.fillStyle = '#ef4444';
                    ctx.fillRect(-20, -66 * scale, 40 * (en.hp / en.maxHp), 5);
                    ctx.restore();
                }

                // Dibujar Jefe KAIDO
                if (state.boss) {
                    const B = state.boss;
                    ctx.save();
                    ctx.translate(B.x, B.y);
                    // Aura morada de Emperador
                    ctx.beginPath();
                    ctx.arc(0, -45, 68, 0, Math.PI * 2);
                    ctx.fillStyle = 'rgba(168, 85, 247, 0.22)';
                    ctx.fill();

                    // Cuerpo Masivo de Kaido
                    ctx.fillStyle = B.flash > 0 ? '#ffffff' : '#3b0764';
                    ctx.beginPath();
                    ctx.roundRect(-38, -92, 76, 86, 14);
                    ctx.fill();
                    // Capa de plumas
                    ctx.strokeStyle = '#a855f7';
                    ctx.lineWidth = 5;
                    ctx.stroke();
                    // Cuernos gigantes
                    ctx.fillStyle = '#fef3c7';
                    ctx.beginPath();
                    ctx.moveTo(-26, -90); ctx.lineTo(-48, -122); ctx.lineTo(-14, -90);
                    ctx.moveTo(26, -90); ctx.lineTo(48, -122); ctx.lineTo(14, -90);
                    ctx.fill();
                    // Mazo Kanabo con rayos
                    ctx.fillStyle = '#1e293b';
                    ctx.fillRect(-58, -75, 14, 65);

                    // Telegrafía de ataque del Jefe
                    if (B.telegraph) {
                        ctx.strokeStyle = B.telegraph.type === 'bolo' ? '#f97316' : '#c084fc';
                        ctx.lineWidth = 3;
                        ctx.setLineDash([6, 4]);
                        ctx.beginPath();
                        ctx.arc(0, -45, 78, 0, Math.PI * 2);
                        ctx.stroke();
                        ctx.setLineDash([]);
                    }
                    ctx.restore();
                }

                // Dibujar a LUFFY y sus ataques elásticos
                ctx.save();
                ctx.translate(L.x, L.y);
                if (L.invuln > 0 && Math.floor(L.invuln / 3) % 2 === 0) ctx.globalAlpha = 0.55;

                // Sombra
                ctx.fillStyle = 'rgba(0,0,0,0.5)';
                ctx.beginPath();
                ctx.ellipse(0, 0, 22, 8, 0, 0, Math.PI * 2);
                ctx.fill();

                // Aura Gear 5
                if (L.gear5) {
                    ctx.beginPath();
                    ctx.arc(0, -28, 45 + Math.sin(Date.now() * 0.02) * 5, 0, Math.PI * 2);
                    ctx.fillStyle = 'rgba(255, 255, 255, 0.28)';
                    ctx.fill();
                }

                // Ataques elásticos Gomu Gomu
                if (L.attackAnim) {
                    const prog = 1 - (L.attackAnim.timer / L.attackAnim.maxTimer);
                    const ext = Math.sin(prog * Math.PI) * 165 * L.facing;

                    if (L.attackAnim.type === 'pistol' || L.attackAnim.type === 'hawk') {
                        ctx.strokeStyle = L.attackAnim.type === 'hawk' ? '#f97316' : (L.gear5 ? '#ffffff' : '#fed7aa');
                        ctx.lineWidth = 10;
                        ctx.beginPath();
                        ctx.moveTo(0, -26);
                        ctx.lineTo(ext, -26);
                        ctx.stroke();

                        ctx.fillStyle = L.attackAnim.type === 'hawk' ? '#ef4444' : '#f7b538';
                        ctx.beginPath();
                        ctx.arc(ext, -26, L.attackAnim.type === 'hawk' ? 18 : 13, 0, Math.PI * 2);
                        ctx.fill();
                    } else if (L.attackAnim.type === 'gatling') {
                        for (let g = -2; g <= 2; g++) {
                            const gx = (80 + Math.random() * 80) * L.facing;
                            const gy = -26 + g * 11;
                            ctx.strokeStyle = L.gear5 ? '#ffffff' : '#fed7aa';
                            ctx.lineWidth = 6;
                            ctx.beginPath();
                            ctx.moveTo(0, -26);
                            ctx.lineTo(gx, gy);
                            ctx.stroke();
                            ctx.fillStyle = '#f7b538';
                            ctx.beginPath();
                            ctx.arc(gx, gy, 9, 0, Math.PI * 2);
                            ctx.fill();
                        }
                    } else if (L.attackAnim.type === 'bajrang') {
                        // Puño gigante Bajrang Gun desde el cielo
                        ctx.fillStyle = '#1e1b4b';
                        ctx.strokeStyle = '#f7b538';
                        ctx.lineWidth = 5;
                        ctx.beginPath();
                        ctx.arc(110 * L.facing, -60, 75, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.stroke();
                    }
                }

                // Cuerpo de Luffy
                ctx.fillStyle = L.gear5 ? '#ffffff' : '#d62828';
                ctx.fillRect(-14, -40, 28, 24);
                // Pantalón azul
                ctx.fillStyle = L.gear5 ? '#f8fafc' : '#1d4ed8';
                ctx.fillRect(-13, -16, 26, 14);
                // Cabeza
                ctx.fillStyle = '#fed7aa';
                ctx.beginPath();
                ctx.arc(0, -50, 13, 0, Math.PI * 2);
                ctx.fill();
                // Sombrero de paja / Cabello blanco Gear 5
                if (L.gear5) {
                    ctx.fillStyle = '#ffffff';
                    ctx.beginPath();
                    ctx.arc(0, -54, 17, 0, Math.PI * 2);
                    ctx.fill();
                } else {
                    ctx.fillStyle = '#f7b538';
                    ctx.beginPath();
                    ctx.ellipse(0, -58, 22, 5, 0, 0, Math.PI * 2);
                    ctx.fill();
                }
                ctx.restore();

                // Proyectiles enemigos
                for (let p of state.projectiles) {
                    ctx.fillStyle = p.color;
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                    ctx.fill();
                }

                // Partículas y textos flotantes
                for (let i = state.particles.length - 1; i >= 0; i--) {
                    const pt = state.particles[i];
                    pt.x += pt.vx; pt.y += pt.vy; pt.life -= 0.04;
                    ctx.globalAlpha = Math.max(0, pt.life);
                    ctx.fillStyle = pt.color;
                    ctx.beginPath();
                    ctx.arc(pt.x, pt.y, 4, 0, Math.PI * 2);
                    ctx.fill();
                    if (pt.life <= 0) state.particles.splice(i, 1);
                }
                ctx.globalAlpha = 1;

                for (let i = state.floatingTexts.length - 1; i >= 0; i--) {
                    const ft = state.floatingTexts[i];
                    ft.y -= 1.2; ft.life -= 0.025;
                    ctx.globalAlpha = Math.max(0, ft.life);
                    ctx.font = "bold 16px Poppins";
                    ctx.fillStyle = ft.color;
                    ctx.textAlign = "center";
                    ctx.fillText(ft.text, ft.x, ft.y);
                    if (ft.life <= 0) state.floatingTexts.splice(i, 1);
                }
                ctx.globalAlpha = 1;

                // ==================== HUD EN CANVAS ====================
                // Vida Luffy
                ctx.fillStyle = 'rgba(4,19,34,0.85)';
                ctx.fillRect(14, 14, 210, 56);
                ctx.strokeStyle = '#f7b538';
                ctx.lineWidth = 2;
                ctx.strokeRect(14, 14, 210, 56);

                ctx.fillStyle = '#fbf5e6';
                ctx.font = 'bold 12px Cinzel';
                ctx.textAlign = 'left';
                ctx.fillText(`LUFFY • OLEADA ${state.wave}/3`, 22, 30);

                // Barra HP
                ctx.fillStyle = '#334155';
                ctx.fillRect(22, 36, 190, 10);
                ctx.fillStyle = L.hp > 35 ? '#22c55e' : '#ef4444';
                ctx.fillRect(22, 36, 190 * Math.max(0, L.hp / L.maxHp), 10);

                // Barra Haki / Gear 5
                ctx.fillStyle = '#334155';
                ctx.fillRect(22, 51, 190, 9);
                ctx.fillStyle = L.gear5 ? '#ffffff' : '#a855f7';
                ctx.fillRect(22, 51, 190 * (L.haki / 100), 9);

                // Puntos
                ctx.fillStyle = '#f7b538';
                ctx.font = 'bold 15px Cinzel';
                ctx.textAlign = 'right';
                ctx.fillText(`PUNTOS: ${state.score}`, W - 18, 32);

                // Barra de Vida del Jefe Kaido
                if (state.boss) {
                    const bw = Math.min(420, W - 40);
                    const bx = (W - bw) / 2;
                    ctx.fillStyle = 'rgba(0,0,0,0.8)';
                    ctx.fillRect(bx, 82, bw, 26);
                    ctx.fillStyle = '#9333ea';
                    ctx.fillRect(bx + 2, 84, (bw - 4) * Math.max(0, state.boss.hp / state.boss.maxHp), 22);
                    ctx.strokeStyle = '#f7b538';
                    ctx.strokeRect(bx, 82, bw, 26);
                    ctx.fillStyle = '#fff';
                    ctx.font = 'bold 12px Cinzel';
                    ctx.textAlign = 'center';
                    ctx.fillText(state.boss.name, W / 2, 99);
                }

                ctx.restore();

                if (L.hp <= 0) {
                    SoundEngine.playHit();
                    endGame(false);
                    return;
                }

                animId = requestAnimationFrame(loop);
            }

            return { start, stop, setKey, attack, triggerDash, activateGear5 };
        })();

        /* =========================================================================
           JUEGO 2: ZORO - DUELO DE ESPADAS Y ONDAS SANTORYU
           ========================================================================= */
        const ZoroGame = (() => {
            const canvas = document.getElementById('canvas-zoro');
            const ctx = canvas.getContext('2d');
            let animId = null;
            let state = { running: false };

            window.addEventListener('keydown', (e) => {
                if (activeGameTab !== 'zoro' || !state.running) return;
                const k = e.key.toLowerCase();
                if (k === 'a' || e.key === 'ArrowLeft') slashDirection(-1);
                if (k === 'd' || e.key === 'ArrowRight') slashDirection(1);
                if (k === 'w' || e.key === 'ArrowUp') triggerParry();
                if (k === 's' || e.key === 'ArrowDown') rangedWave();
                if (e.key === ' ') { e.preventDefault(); unleashEnma(); }
            });

            function start() {
                resizeCanvasToWrapper(canvas, 'zoro-wrapper');
                document.getElementById('overlay-zoro').classList.add('hidden');
                state = {
                    running: true,
                    score: 0,
                    combo: 0,
                    maxCombo: 0,
                    hp: 100,
                    enmaEnergy: 25,
                    zoro: {
                        x: canvas.width / 2,
                        facing: 1,
                        parryTimer: 0,
                        slashTimer: 0,
                        enmaAnim: 0
                    },
                    threats: [],
                    waves: [],
                    petals: Array.from({ length: 28 }, () => ({
                        x: Math.random() * canvas.width,
                        y: Math.random() * canvas.height,
                        vx: -0.8 - Math.random(),
                        vy: 0.8 + Math.random()
                    })),
                    particles: [],
                    spawnTimer: 0,
                    shake: 0
                };
                if (animId) cancelAnimationFrame(animId);
                loop();
            }

            function stop() {
                state.running = false;
                if (animId) cancelAnimationFrame(animId);
            }

            function slashDirection(dir) {
                if (!state.running) return;
                const Z = state.zoro;
                Z.facing = dir;
                Z.slashTimer = 14;
                SoundEngine.playSlash();

                const center = canvas.width / 2;
                Z.x = center + dir * 75;

                let hitAny = false;
                for (let i = state.threats.length - 1; i >= 0; i--) {
                    const t = state.threats[i];
                    if (t.side === dir && Math.abs(t.x - Z.x) < 125) {
                        if (t.type === 'armored') {
                            // Enemigo blindado requiere Parry o Enma
                            addParticles(t.x, canvas.height * 0.72, '#f59e0b', 8);
                            t.x += dir * 65; // Rebota
                            SoundEngine.playParry();
                        } else {
                            hitAny = true;
                            state.combo++;
                            state.maxCombo = Math.max(state.maxCombo, state.combo);
                            state.score += 100 * (1 + Math.floor(state.combo / 5));
                            state.enmaEnergy = Math.min(100, state.enmaEnergy + 10);
                            addParticles(t.x, canvas.height * 0.72, '#34d399', 14);
                            state.threats.splice(i, 1);
                        }
                    }
                }
                if (!hitAny) {
                    // Pequeño retroceso
                }
            }

            function triggerParry() {
                if (!state.running || state.zoro.parryTimer > 0) return;
                state.zoro.parryTimer = 18;
                SoundEngine.playParry();

                // Si hay amenaza muy cerca, Parry Perfecto!
                const Z = state.zoro;
                for (let i = state.threats.length - 1; i >= 0; i--) {
                    const t = state.threats[i];
                    if (Math.abs(t.x - Z.x) < 115) {
                        state.combo += 2;
                        state.maxCombo = Math.max(state.maxCombo, state.combo);
                        state.score += 250;
                        state.enmaEnergy = Math.min(100, state.enmaEnergy + 20);
                        state.shake = 10;
                        addParticles(t.x, canvas.height * 0.72, '#f7b538', 22);
                        state.threats.splice(i, 1);
                    }
                }
            }

            function rangedWave() {
                if (!state.running) return;
                const Z = state.zoro;
                Z.slashTimer = 12;
                SoundEngine.playSlash();
                state.waves.push({
                    x: Z.x + Z.facing * 30,
                    vx: Z.facing * 11,
                    dir: Z.facing
                });
            }

            function unleashEnma() {
                if (!state.running || state.enmaEnergy < 100) return;
                state.enmaEnergy = 0;
                state.zoro.enmaAnim = 36;
                state.shake = 24;
                SoundEngine.playPowerUp();

                // Destruye todas las amenazas en pantalla
                const cleared = state.threats.length;
                state.score += cleared * 300 + 500;
                state.combo += cleared;
                state.threats.forEach(t => addParticles(t.x, canvas.height * 0.72, '#a855f7', 18));
                state.threats = [];
            }

            function addParticles(x, y, color, count) {
                for (let i = 0; i < count; i++) {
                    state.particles.push({
                        x, y,
                        vx: (Math.random() - 0.5) * 10,
                        vy: (Math.random() - 0.5) * 10,
                        life: 1,
                        color
                    });
                }
            }

            function endGame() {
                state.running = false;
                if (state.score > playerData.records.zoro) {
                    playerData.records.zoro = state.score;
                }
                const earned = state.score * 35000;
                addBerries(earned, "Duelo Santoryu");

                const rank = state.maxCombo >= 20 ? 'S (Rey del Infierno)' : state.maxCombo >= 12 ? 'A (Maestro Espadachín)' : 'B (Cazador de Piratas)';
                document.getElementById('zoro-overlay-title').textContent = `Rango Obtenido: ${rank}`;
                document.getElementById('zoro-overlay-desc').innerHTML = `
                    Puntos: <strong>${state.score}</strong> • Combo Máximo: <strong>${state.maxCombo}x</strong><br>
                    Recompensa: <strong class="text-strawGold">฿ ${earned.toLocaleString('es-MX')} Berries</strong>
                `;
                document.getElementById('overlay-zoro').classList.remove('hidden');
            }

            function loop() {
                if (!state.running) return;
                const W = canvas.width;
                const H = canvas.height;
                const floorY = H * 0.78;
                const Z = state.zoro;

                // Retorno suave al centro
                Z.x += (W / 2 - Z.x) * 0.14;
                if (Z.parryTimer > 0) Z.parryTimer--;
                if (Z.slashTimer > 0) Z.slashTimer--;
                if (Z.enmaAnim > 0) Z.enmaAnim--;

                // Spawn de amenazas desde ambos lados
                state.spawnTimer++;
                const rate = Math.max(28, 62 - Math.floor(state.score / 400));
                if (state.spawnTimer >= rate) {
                    state.spawnTimer = 0;
                    const side = Math.random() < 0.5 ? -1 : 1;
                    const r = Math.random();
                    let type = 'ninja';
                    if (r < 0.28) type = 'cannonball';
                    else if (r < 0.48) type = 'armored'; // Requiere Parry o Onda

                    state.threats.push({
                        x: side === -1 ? -30 : W + 30,
                        side,
                        vx: -side * (3.2 + Math.random() * 2 + state.score / 3000),
                        type
                    });
                }

                // Actualizar ondas 1080 Pound Phoenix
                for (let i = state.waves.length - 1; i >= 0; i--) {
                    const wv = state.waves[i];
                    wv.x += wv.vx;
                    for (let j = state.threats.length - 1; j >= 0; j--) {
                        const t = state.threats[j];
                        if (Math.abs(t.x - wv.x) < 35) {
                            state.score += 120;
                            state.combo++;
                            addParticles(t.x, floorY - 25, '#2dd4bf', 12);
                            state.threats.splice(j, 1);
                        }
                    }
                    if (wv.x < -50 || wv.x > W + 50) state.waves.splice(i, 1);
                }

                // Actualizar amenazas
                for (let i = state.threats.length - 1; i >= 0; i--) {
                    const t = state.threats[i];
                    t.x += t.vx;

                    if (Math.abs(t.x - Z.x) < 36) {
                        if (Z.parryTimer > 0) {
                            // Parry automático si está activo
                            state.score += 250;
                            state.combo += 2;
                            state.enmaEnergy = Math.min(100, state.enmaEnergy + 20);
                            SoundEngine.playParry();
                            addParticles(t.x, floorY - 25, '#f7b538', 18);
                            state.threats.splice(i, 1);
                        } else {
                            state.hp -= 18;
                            state.combo = 0;
                            state.shake = 14;
                            SoundEngine.playHit();
                            addParticles(Z.x, floorY - 25, '#ef4444', 16);
                            state.threats.splice(i, 1);
                        }
                    }
                }

                // ==================== RENDERIZADO WANO NOCTURNO ====================
                ctx.save();
                if (state.shake > 0) {
                    ctx.translate((Math.random() - 0.5) * 10, (Math.random() - 0.5) * 10);
                    state.shake--;
                }

                const bg = ctx.createLinearGradient(0, 0, 0, H);
                bg.addColorStop(0, '#020617');
                bg.addColorStop(0.7, '#064e3b');
                bg.addColorStop(1, '#022c22');
                ctx.fillStyle = bg;
                ctx.fillRect(0, 0, W, H);

                // Luna Plateada
                ctx.fillStyle = '#e2e8f0';
                ctx.beginPath();
                ctx.arc(W * 0.5, H * 0.24, 52, 0, Math.PI * 2);
                ctx.fill();

                // Pétalos de cerezo cayendo
                ctx.fillStyle = '#f472b6';
                for (let pt of state.petals) {
                    pt.x += pt.vx; pt.y += pt.vy;
                    if (pt.x < 0) pt.x = W;
                    if (pt.y > H) pt.y = 0;
                    ctx.beginPath();
                    ctx.ellipse(pt.x, pt.y, 4, 2, 0.5, 0, Math.PI * 2);
                    ctx.fill();
                }

                // Suelo de puente de madera
                ctx.fillStyle = '#1c1917';
                ctx.fillRect(0, floorY, W, H - floorY);
                ctx.strokeStyle = '#10b981';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.moveTo(0, floorY);
                ctx.lineTo(W, floorY);
                ctx.stroke();

                // Dibujar Amenazas
                for (let t of state.threats) {
                    ctx.save();
                    ctx.translate(t.x, floorY);
                    if (t.type === 'cannonball') {
                        ctx.fillStyle = '#1e293b';
                        ctx.beginPath();
                        ctx.arc(0, -24, 16, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.strokeStyle = '#ef4444';
                        ctx.lineWidth = 3;
                        ctx.stroke();
                    } else if (t.type === 'armored') {
                        // Samurái blindado (requiere Parry o Onda)
                        ctx.fillStyle = '#d97706';
                        ctx.fillRect(-18, -52, 36, 52);
                        ctx.fillStyle = '#fef3c7';
                        ctx.font = 'bold 11px Poppins';
                        ctx.textAlign = 'center';
                        ctx.fillText('PARRY!', 0, -60);
                    } else {
                        // Ninja Oniwabanshu
                        ctx.fillStyle = '#334155';
                        ctx.fillRect(-14, -46, 28, 46);
                        ctx.fillStyle = '#ef4444';
                        ctx.fillRect(-14, -40, 28, 6);
                    }
                    ctx.restore();
                }

                // Ondas de corte Phoenix
                for (let wv of state.waves) {
                    ctx.strokeStyle = '#2dd4bf';
                    ctx.lineWidth = 6;
                    ctx.beginPath();
                    ctx.arc(wv.x, floorY - 28, 28, wv.dir === 1 ? -1.1 : 2.0, wv.dir === 1 ? 1.1 : 4.2);
                    ctx.stroke();
                }

                // Dibujar a ZORO
                ctx.save();
                ctx.translate(Z.x, floorY);
                // Escudo de Parry Haki
                if (Z.parryTimer > 0) {
                    ctx.strokeStyle = '#f7b538';
                    ctx.lineWidth = 4;
                    ctx.beginPath();
                    ctx.arc(0, -28, 46, 0, Math.PI * 2);
                    ctx.stroke();
                }
                // Estela Santoryu
                if (Z.slashTimer > 0) {
                    ctx.strokeStyle = '#34d399';
                    ctx.lineWidth = 8;
                    ctx.beginPath();
                    ctx.moveTo(-40 * Z.facing, -45);
                    ctx.lineTo(75 * Z.facing, -15);
                    ctx.stroke();
                }
                // Capa verde oscura
                ctx.fillStyle = '#065f46';
                ctx.fillRect(-15, -44, 30, 44);
                // Cabeza y cabello verde
                ctx.fillStyle = '#fed7aa';
                ctx.beginPath();
                ctx.arc(0, -52, 12, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = '#10b981';
                ctx.beginPath();
                ctx.arc(0, -56, 13, Math.PI, 0);
                ctx.fill();
                ctx.restore();

                // Animación Enma Rey del Infierno
                if (Z.enmaAnim > 0) {
                    ctx.fillStyle = `rgba(168, 85, 247, ${Z.enmaAnim / 45})`;
                    ctx.fillRect(0, 0, W, H);
                    ctx.strokeStyle = '#34d399';
                    ctx.lineWidth = 10;
                    ctx.beginPath();
                    ctx.moveTo(0, H * 0.2); ctx.lineTo(W, H * 0.8);
                    ctx.moveTo(W, H * 0.2); ctx.lineTo(0, H * 0.8);
                    ctx.stroke();
                }

                // Partículas
                for (let i = state.particles.length - 1; i >= 0; i--) {
                    const pt = state.particles[i];
                    pt.x += pt.vx; pt.y += pt.vy; pt.life -= 0.04;
                    ctx.globalAlpha = Math.max(0, pt.life);
                    ctx.fillStyle = pt.color;
                    ctx.beginPath();
                    ctx.arc(pt.x, pt.y, 4, 0, Math.PI * 2);
                    ctx.fill();
                    if (pt.life <= 0) state.particles.splice(i, 1);
                }
                ctx.globalAlpha = 1;

                // HUD Zoro
                ctx.fillStyle = 'rgba(4,19,34,0.85)';
                ctx.fillRect(14, 14, 220, 56);
                ctx.strokeStyle = '#34d399';
                ctx.strokeRect(14, 14, 220, 56);

                ctx.fillStyle = '#fff';
                ctx.font = 'bold 12px Cinzel';
                ctx.textAlign = 'left';
                ctx.fillText(`ZORO • COMBO ${state.combo}x`, 22, 30);

                ctx.fillStyle = '#334155';
                ctx.fillRect(22, 36, 200, 10);
                ctx.fillStyle = state.hp > 35 ? '#10b981' : '#ef4444';
                ctx.fillRect(22, 36, 200 * Math.max(0, state.hp / 100), 10);

                ctx.fillStyle = '#334155';
                ctx.fillRect(22, 51, 200, 9);
                ctx.fillStyle = state.enmaEnergy >= 100 ? '#f7b538' : '#a855f7';
                ctx.fillRect(22, 51, 200 * (state.enmaEnergy / 100), 9);

                ctx.fillStyle = '#f7b538';
                ctx.font = 'bold 15px Cinzel';
                ctx.textAlign = 'right';
                ctx.fillText(`PUNTOS: ${state.score}`, W - 18, 32);

                ctx.restore();

                if (state.hp <= 0) {
                    SoundEngine.playHit();
                    endGame();
                    return;
                }

                animId = requestAnimationFrame(loop);
            }

            return { start, stop, slashDirection, triggerParry, rangedWave, unleashEnma };
        })();

        /* =========================================================================
           JUEGO 3: FRANKY & USOPP - DEFENSA DEL THOUSAND SUNNY
           ========================================================================= */
        const SunnyGame = (() => {
            const canvas = document.getElementById('canvas-sunny');
            const ctx = canvas.getContext('2d');
            let animId = null;
            let state = { running: false };

            window.addEventListener('keydown', (e) => {
                if (activeGameTab !== 'sunny' || !state.running) return;
                if (e.key === '1') selectWeapon('cannon');
                if (e.key === '2') selectWeapon('popgreen');
                if (e.key === '3') selectWeapon('laser');
                if (e.key.toLowerCase() === 'r') activateShield();
            });

            function getCanvasCoords(clientX, clientY) {
                const rect = canvas.getBoundingClientRect();
                return {
                    x: clientX - rect.left,
                    y: clientY - rect.top
                };
            }

            canvas.addEventListener('mousemove', (e) => {
                if (!state.running) return;
                const pos = getCanvasCoords(e.clientX, e.clientY);
                state.aimX = pos.x;
                state.aimY = pos.y;
            });

            canvas.addEventListener('mousedown', (e) => {
                if (!state.running) return;
                const pos = getCanvasCoords(e.clientX, e.clientY);
                state.aimX = pos.x;
                state.aimY = pos.y;
                fireWeapon();
            });

            canvas.addEventListener('touchstart', (e) => {
                if (!state.running) return;
                e.preventDefault();
                const pos = getCanvasCoords(e.touches[0].clientX, e.touches[0].clientY);
                state.aimX = pos.x;
                state.aimY = pos.y;
                fireWeapon();
            }, { passive: false });

            function selectWeapon(wpn) {
                if (!state.running) return;
                state.weapon = wpn;
                ['cannon', 'popgreen', 'laser'].forEach(w => {
                    const el = document.getElementById(`wpn-${w}`);
                    if (w === wpn) {
                        el.className = "p-2 rounded-lg bg-cyan-800 border-2 border-strawGold text-white text-xs font-bold flex items-center justify-between";
                    } else {
                        el.className = "p-2 rounded-lg bg-ocean-950 border-2 border-parchment-400/30 text-parchment-200 text-xs font-bold flex items-center justify-between";
                    }
                });
            }

            function activateShield() {
                if (!state.running || state.shieldCooldown > 0) return;
                state.shieldTimer = 240; // 4 segundos
                state.shieldCooldown = 600;
                SoundEngine.playPowerUp();
            }

            function start() {
                resizeCanvasToWrapper(canvas, 'sunny-wrapper');
                document.getElementById('overlay-sunny').classList.add('hidden');
                document.getElementById('sunny-upgrade-modal').classList.add('hidden');

                state = {
                    running: true,
                    paused: false,
                    score: 0,
                    wave: 1,
                    hp: 100,
                    maxHp: 100,
                    weapon: 'cannon',
                    aimX: canvas.width * 0.6,
                    aimY: canvas.height * 0.5,
                    reloadTimer: 0,
                    reloadSpeed: 18,
                    dmgMult: 1,
                    popGreenCd: 0,
                    laserCharge: 40,
                    shieldTimer: 0,
                    shieldCooldown: 0,
                    wind: 0.04,
                    shells: [],
                    enemies: [],
                    barrels: [],
                    particles: [],
                    laserBeamTimer: 0,
                    waveKills: 0,
                    waveTarget: 6,
                    spawnTimer: 0
                };
                selectWeapon('cannon');
                if (animId) cancelAnimationFrame(animId);
                loop();
            }

            function stop() {
                state.running = false;
                if (animId) cancelAnimationFrame(animId);
            }

            function fireWeapon() {
                if (!state.running || state.paused) return;
                const originX = 115;
                const originY = canvas.height * 0.66;
                const angle = Math.atan2(state.aimY - originY, state.aimX - originX);

                if (state.weapon === 'cannon') {
                    if (state.reloadTimer > 0) return;
                    state.reloadTimer = state.reloadSpeed;
                    SoundEngine.playCannon();
                    state.shells.push({
                        x: originX, y: originY,
                        vx: Math.cos(angle) * 11,
                        vy: Math.sin(angle) * 11,
                        type: 'cannon',
                        dmg: 35 * state.dmgMult
                    });
                } else if (state.weapon === 'popgreen') {
                    if (state.popGreenCd > 0) return;
                    state.popGreenCd = 110;
                    SoundEngine.playSlash();
                    state.shells.push({
                        x: originX, y: originY,
                        vx: Math.cos(angle) * 9.5,
                        vy: Math.sin(angle) * 9.5,
                        type: 'popgreen',
                        dmg: 45 * state.dmgMult
                    });
                } else if (state.weapon === 'laser') {
                    if (state.laserCharge < 100) return;
                    state.laserCharge = 0;
                    state.laserBeamTimer = 25;
                    SoundEngine.playLaser();

                    // Daño en línea recta del Radical Beam
                    for (let i = state.enemies.length - 1; i >= 0; i--) {
                        const en = state.enemies[i];
                        const distToLine = Math.abs((state.aimY - originY) * en.x - (state.aimX - originX) * en.y + state.aimX * originY - state.aimY * originX) / Math.hypot(state.aimY - originY, state.aimX - originX);
                        if (distToLine < 55) {
                            damageNavalEnemy(en, 180 * state.dmgMult, '#38bdf8');
                        }
                    }
                }
            }

            function damageNavalEnemy(en, dmg, color) {
                en.hp -= dmg;
                spawnParticles(en.x, en.y, color, 12);
                if (en.hp <= 0) {
                    state.score += en.points;
                    state.waveKills++;
                    state.laserCharge = Math.min(100, state.laserCharge + 15);
                    const idx = state.enemies.indexOf(en);
                    if (idx > -1) state.enemies.splice(idx, 1);
                }
            }

            function applyUpgrade(type) {
                if (type === 'reload') {
                    state.reloadSpeed = Math.max(8, state.reloadSpeed - 3);
                    state.laserCharge = Math.min(100, state.laserCharge + 40);
                } else if (type === 'damage') {
                    state.dmgMult += 0.35;
                } else if (type === 'repair') {
                    state.maxHp += 25;
                    state.hp = Math.min(state.maxHp, state.hp + 50);
                }
                state.wave++;
                state.waveKills = 0;
                state.waveTarget = 5 + state.wave * 2;
                state.wind = (Math.random() - 0.5) * 0.14;
                state.paused = false;
                document.getElementById('sunny-upgrade-modal').classList.add('hidden');
                SoundEngine.playSuccess();
            }

            function spawnParticles(x, y, color, count) {
                for (let i = 0; i < count; i++) {
                    state.particles.push({
                        x, y,
                        vx: (Math.random() - 0.5) * 8,
                        vy: (Math.random() - 0.5) * 8,
                        life: 1,
                        color
                    });
                }
            }

            function endGame() {
                state.running = false;
                if (state.wave > playerData.records.sunny) {
                    playerData.records.sunny = state.wave;
                }
                const earned = state.score * 40000;
                addBerries(earned, `Defensa Sunny Oleada ${state.wave}`);

                document.getElementById('sunny-overlay-title').textContent = "¡El Thousand Sunny necesita reparaciones!";
                document.getElementById('sunny-overlay-desc').innerHTML = `
                    Oleada Alcanzada: <strong>${state.wave}</strong> • Puntos: <strong>${state.score}</strong><br>
                    Recompensa: <strong class="text-strawGold">฿ ${earned.toLocaleString('es-MX')} Berries</strong>
                `;
                document.getElementById('overlay-sunny').classList.remove('hidden');
            }

            function loop() {
                if (!state.running) return;
                const W = canvas.width;
                const H = canvas.height;
                const seaY = H * 0.68;

                if (!state.paused) {
                    if (state.reloadTimer > 0) state.reloadTimer--;
                    if (state.popGreenCd > 0) state.popGreenCd--;
                    if (state.laserBeamTimer > 0) state.laserBeamTimer--;
                    if (state.shieldTimer > 0) state.shieldTimer--;
                    if (state.shieldCooldown > 0) state.shieldCooldown--;
                    state.laserCharge = Math.min(100, state.laserCharge + 0.08);

                    // Actualizar etiquetas UI de armas
                    document.getElementById('ammo-popgreen').textContent = state.popGreenCd > 0 ? `${Math.ceil(state.popGreenCd / 60)}s` : 'Listo';
                    document.getElementById('ammo-laser').textContent = `${Math.floor(state.laserCharge)}%`;
                    document.getElementById('shield-status').textContent = state.shieldCooldown > 0 ? `${Math.ceil(state.shieldCooldown / 60)}s` : 'Listo';

                    // Comprobar fin de oleada
                    if (state.waveKills >= state.waveTarget && state.enemies.length === 0) {
                        state.paused = true;
                        document.getElementById('sunny-upgrade-modal').classList.remove('hidden');
                    }

                    // Generar barcos y Pacifistas
                    state.spawnTimer++;
                    if (state.spawnTimer >= Math.max(45, 95 - state.wave * 8) && (state.waveKills + state.enemies.length) < state.waveTarget) {
                        state.spawnTimer = 0;
                        const r = Math.random();
                        const isAir = r < 0.35;
                        const isHeavy = !isAir && r < 0.6;
                        state.enemies.push({
                            x: W + 50,
                            y: isAir ? H * (0.22 + Math.random() * 0.25) : seaY,
                            vx: -(isHeavy ? 1.1 : isAir ? 2.2 : 1.7) - state.wave * 0.15,
                            hp: isHeavy ? 120 : 55,
                            maxHp: isHeavy ? 120 : 55,
                            type: isAir ? 'pacifista' : isHeavy ? 'battleship' : 'frigate',
                            points: isHeavy ? 300 : 150,
                            slowTimer: 0
                        });
                    }

                    // Barriles de Cola flotantes (curan y dan energía láser)
                    if (Math.random() < 0.008 && state.barrels.length < 2) {
                        state.barrels.push({
                            x: W * (0.35 + Math.random() * 0.55),
                            y: seaY + 8,
                            bob: Math.random() * 6
                        });
                    }

                    // Actualizar proyectiles
                    for (let i = state.shells.length - 1; i >= 0; i--) {
                        const s = state.shells[i];
                        s.x += s.vx;
                        s.y += s.vy;
                        s.vy += 0.14 + state.wind * 0.2; // Gravedad + viento

                        // Impacto en barriles de Cola
                        for (let b = state.barrels.length - 1; b >= 0; b--) {
                            const bar = state.barrels[b];
                            if (Math.hypot(s.x - bar.x, s.y - bar.y) < 28) {
                                state.hp = Math.min(state.maxHp, state.hp + 15);
                                state.laserCharge = Math.min(100, state.laserCharge + 35);
                                SoundEngine.playPowerUp();
                                spawnParticles(bar.x, bar.y, '#38bdf8', 16);
                                state.barrels.splice(b, 1);
                            }
                        }

                        // Impacto en enemigos
                        let hit = false;
                        for (let j = state.enemies.length - 1; j >= 0; j--) {
                            const en = state.enemies[j];
                            if (Math.hypot(s.x - en.x, s.y - (en.y - 15)) < 36) {
                                hit = true;
                                if (s.type === 'popgreen') {
                                    // Área y ralentización
                                    SoundEngine.playFire();
                                    state.enemies.forEach(other => {
                                        if (Math.hypot(other.x - s.x, other.y - s.y) < 110 * state.dmgMult) {
                                            other.slowTimer = 180;
                                            damageNavalEnemy(other, s.dmg, '#22c55e');
                                        }
                                    });
                                } else {
                                    SoundEngine.playCannon();
                                    damageNavalEnemy(en, s.dmg, '#f97316');
                                }
                                break;
                            }
                        }
                        if (hit || s.x > W + 40 || s.y > H + 40) {
                            state.shells.splice(i, 1);
                        }
                    }

                    // Actualizar enemigos
                    for (let i = state.enemies.length - 1; i >= 0; i--) {
                        const en = state.enemies[i];
                        if (en.slowTimer > 0) en.slowTimer--;
                        en.x += en.slowTimer > 0 ? en.vx * 0.35 : en.vx;

                        if (en.x <= 155) {
                            if (state.shieldTimer <= 0) {
                                state.hp -= en.type === 'battleship' ? 28 : 16;
                                SoundEngine.playHit();
                            } else {
                                SoundEngine.playParry();
                            }
                            spawnParticles(155, en.y, '#ef4444', 18);
                            state.enemies.splice(i, 1);
                        }
                    }
                }

                // ==================== RENDERIZADO MAR DEL NUEVO MUNDO ====================
                const sky = ctx.createLinearGradient(0, 0, 0, seaY);
                sky.addColorStop(0, '#0284c7');
                sky.addColorStop(1, '#bae6fd');
                ctx.fillStyle = sky;
                ctx.fillRect(0, 0, W, seaY);

                // Mar profundo
                const sea = ctx.createLinearGradient(0, seaY, 0, H);
                sea.addColorStop(0, '#0369a1');
                sea.addColorStop(1, '#082f49');
                ctx.fillStyle = sea;
                ctx.fillRect(0, seaY, W, H - seaY);

                // Barriles de Cola
                for (let bar of state.barrels) {
                    bar.bob += 0.08;
                    const by = bar.y + Math.sin(bar.bob) * 4;
                    ctx.fillStyle = '#0284c7';
                    ctx.fillRect(bar.x - 12, by - 14, 24, 28);
                    ctx.strokeStyle = '#f7b538';
                    ctx.lineWidth = 2;
                    ctx.strokeRect(bar.x - 12, by - 14, 24, 28);
                    ctx.fillStyle = '#fff';
                    ctx.font = 'bold 9px Poppins';
                    ctx.textAlign = 'center';
                    ctx.fillText('COLA', bar.x, by + 3);
                }

                // Dibujar THOUSAND SUNNY (Izquierda)
                ctx.save();
                ctx.translate(95, seaY);
                // Casco de madera
                ctx.fillStyle = '#9a3412';
                ctx.beginPath();
                ctx.arc(0, -15, 48, 0, Math.PI);
                ctx.fill();
                // Velas blancas
                ctx.fillStyle = '#fefce8';
                ctx.fillRect(-18, -95, 36, 55);
                // Mascarón de León Sol
                ctx.fillStyle = '#f7b538';
                ctx.beginPath();
                ctx.arc(44, -22, 18, 0, Math.PI * 2);
                ctx.fill();
                // Escudo de Franky activo
                if (state.shieldTimer > 0) {
                    ctx.strokeStyle = '#38bdf8';
                    ctx.lineWidth = 5;
                    ctx.beginPath();
                    ctx.arc(10, -35, 78, -Math.PI / 2, Math.PI / 2);
                    ctx.stroke();
                }
                ctx.restore();

                // Rayo Radical Beam
                if (state.laserBeamTimer > 0) {
                    ctx.strokeStyle = '#38bdf8';
                    ctx.lineWidth = 24;
                    ctx.beginPath();
                    ctx.moveTo(135, seaY - 22);
                    ctx.lineTo(state.aimX, state.aimY);
                    ctx.stroke();
                    ctx.strokeStyle = '#ffffff';
                    ctx.lineWidth = 8;
                    ctx.stroke();
                }

                // Enemigos Navales y Aéreos
                for (let en of state.enemies) {
                    ctx.save();
                    ctx.translate(en.x, en.y);
                    if (en.type === 'pacifista') {
                        ctx.fillStyle = '#dc2626';
                        ctx.beginPath();
                        ctx.arc(0, -15, 20, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.fillStyle = '#fff';
                        ctx.font = 'bold 10px Poppins';
                        ctx.textAlign = 'center';
                        ctx.fillText('PX-0', 0, -12);
                    } else {
                        const bw = en.type === 'battleship' ? 76 : 52;
                        ctx.fillStyle = '#334155';
                        ctx.fillRect(-bw / 2, -26, bw, 26);
                        ctx.fillStyle = '#f8fafc';
                        ctx.fillRect(-12, -55, 24, 28);
                        ctx.fillStyle = '#0284c7';
                        ctx.font = 'bold 9px Cinzel';
                        ctx.textAlign = 'center';
                        ctx.fillText('MARINE', 0, -38);
                    }
                    if (en.slowTimer > 0) {
                        ctx.strokeStyle = '#22c55e';
                        ctx.lineWidth = 3;
                        ctx.strokeRect(-26, -32, 52, 34);
                    }
                    // Barra vida
                    ctx.fillStyle = '#000';
                    ctx.fillRect(-24, -66, 48, 5);
                    ctx.fillStyle = '#ef4444';
                    ctx.fillRect(-24, -66, 48 * (en.hp / en.maxHp), 5);
                    ctx.restore();
                }

                // Proyectiles
                for (let s of state.shells) {
                    ctx.fillStyle = s.type === 'popgreen' ? '#22c55e' : '#1e293b';
                    ctx.beginPath();
                    ctx.arc(s.x, s.y, s.type === 'popgreen' ? 10 : 7, 0, Math.PI * 2);
                    ctx.fill();
                }

                // Mira de apuntado de Usopp
                ctx.strokeStyle = '#d62828';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(state.aimX, state.aimY, 16, 0, Math.PI * 2);
                ctx.moveTo(state.aimX - 22, state.aimY); ctx.lineTo(state.aimX + 22, state.aimY);
                ctx.moveTo(state.aimX, state.aimY - 22); ctx.lineTo(state.aimX, state.aimY + 22);
                ctx.stroke();

                // Partículas
                for (let i = state.particles.length - 1; i >= 0; i--) {
                    const pt = state.particles[i];
                    pt.x += pt.vx; pt.y += pt.vy; pt.life -= 0.04;
                    ctx.globalAlpha = Math.max(0, pt.life);
                    ctx.fillStyle = pt.color;
                    ctx.beginPath();
                    ctx.arc(pt.x, pt.y, 4, 0, Math.PI * 2);
                    ctx.fill();
                    if (pt.life <= 0) state.particles.splice(i, 1);
                }
                ctx.globalAlpha = 1;

                // HUD Sunny
                ctx.fillStyle = 'rgba(4,19,34,0.85)';
                ctx.fillRect(14, 14, 230, 48);
                ctx.strokeStyle = '#38bdf8';
                ctx.strokeRect(14, 14, 230, 48);

                ctx.fillStyle = '#fff';
                ctx.font = 'bold 12px Cinzel';
                ctx.textAlign = 'left';
                ctx.fillText(`SUNNY • OLEADA ${state.wave} (${state.waveKills}/${state.waveTarget})`, 22, 30);

                ctx.fillStyle = '#334155';
                ctx.fillRect(22, 37, 210, 14);
                ctx.fillStyle = state.hp > 35 ? '#22c55e' : '#ef4444';
                ctx.fillRect(22, 37, 210 * Math.max(0, state.hp / state.maxHp), 14);

                ctx.fillStyle = '#041322';
                ctx.font = 'bold 15px Cinzel';
                ctx.textAlign = 'right';
                ctx.fillText(`PUNTOS: ${state.score}`, W - 18, 32);

                if (state.hp <= 0) {
                    SoundEngine.playHit();
                    endGame();
                    return;
                }

                animId = requestAnimationFrame(loop);
            }

            return { start, stop, selectWeapon, activateShield, applyUpgrade };
        })();

        /* =========================================================================
           JUEGO 4: SANJI & CHOPPER - COCINA DEL BARATIE & CURACIÓN
           ========================================================================= */
        const KitchenGame = (() => {
            const canvas = document.getElementById('canvas-kitchen');
            const ctx = canvas.getContext('2d');
            let animId = null;
            let state = { running: false };

            const RECIPES = [
                { id: 'meat', name: 'Carne Asada', client: 'Luffy 👒', station: 'grill', icon: '🍖', rawIcon: '🥩', points: 250 },
                { id: 'onigiri', name: 'Onigiri & Sake', client: 'Zoro ⚔️', station: 'prep', icon: '🍙', rawIcon: '🍚', points: 200 },
                { id: 'tangerine', name: 'Tarta Mandarina', client: 'Nami 🍊', station: 'dessert', icon: '🥧', rawIcon: '🍊', points: 220 },
                { id: 'cotton', name: 'Algodón Azúcar', client: 'Chopper 🩺', station: 'dessert', icon: '🍭', rawIcon: '🍬', points: 180 }
            ];

            function handleClick(clientX, clientY) {
                if (!state.running) return;
                const rect = canvas.getBoundingClientRect();
                const x = clientX - rect.left;
                const y = clientY - rect.top;

                // 1. Verificar clic en Pedidos de Clientes (Parte Superior)
                for (let i = 0; i < state.orders.length; i++) {
                    const ord = state.orders[i];
                    if (x >= ord.boxX && x <= ord.boxX + ord.boxW && y >= ord.boxY && y <= ord.boxY + ord.boxH) {
                        if (state.hand === ord.recipe.id) {
                            // ¡Entrega Exitosa!
                            state.hand = null;
                            state.streak++;
                            const mult = state.diableJambe > 0 ? 2 : 1;
                            state.score += ord.recipe.points * mult;
                            SoundEngine.playSuccess();
                            if (state.streak >= 3) {
                                state.diableJambe = 360; // 6 segundos de fuego Diable Jambe
                                SoundEngine.playFire();
                            }
                            // Chopper cura paciencia de otros clientes
                            state.orders.forEach(o => o.patience = Math.min(o.maxPatience, o.patience + 120));
                            state.orders.splice(i, 1);
                            return;
                        }
                    }
                }

                // 2. Verificar clic en Estaciones de Cocina (Parte Inferior)
                for (let st of state.stations) {
                    if (x >= st.x && x <= st.x + st.w && y >= st.y && y <= st.y + st.h) {
                        interactStation(st);
                        return;
                    }
                }
            }

            canvas.addEventListener('mousedown', (e) => handleClick(e.clientX, e.clientY));
            canvas.addEventListener('touchstart', (e) => {
                e.preventDefault();
                handleClick(e.touches[0].clientX, e.touches[0].clientY);
            }, { passive: false });

            function interactStation(st) {
                if (st.type === 'trash') {
                    if (state.hand) {
                        state.hand = null;
                        SoundEngine.playSlash();
                    }
                    return;
                }

                // Si la estación está quemada, limpiarla
                if (st.state === 'burnt') {
                    st.state = 'empty';
                    st.progress = 0;
                    SoundEngine.playSlash();
                    return;
                }

                // Si el plato está listo, recogerlo
                if (st.state === 'ready' && !state.hand) {
                    state.hand = st.recipeId;
                    st.state = 'empty';
                    st.progress = 0;
                    SoundEngine.playCoin();
                    return;
                }

                // Si está vacía, empezar a cocinar su receta asignada
                if (st.state === 'empty') {
                    st.state = 'cooking';
                    st.progress = 0;
                    SoundEngine.playFire();
                }
            }

            function start() {
                resizeCanvasToWrapper(canvas, 'kitchen-wrapper');
                document.getElementById('overlay-kitchen').classList.add('hidden');

                state = {
                    running: true,
                    score: 0,
                    timeLeft: 75,
                    streak: 0,
                    diableJambe: 0,
                    hand: null,
                    orders: [],
                    stations: [],
                    spawnTimer: 20,
                    lastSecond: Date.now()
                };
                layoutStations();
                spawnOrder();
                if (animId) cancelAnimationFrame(animId);
                loop();
            }

            function layoutStations() {
                const W = canvas.width;
                const H = canvas.height;
                const margin = 14;
                const cols = 5;
                const sw = (W - margin * (cols + 1)) / cols;
                const sh = 135;
                const sy = H - sh - 18;

                const defs = [
                    { id: 'st-meat', label: 'PARRILLA CARNE', recipeId: 'meat', icon: '🍖', type: 'cook', color: '#dc2626' },
                    { id: 'st-onigiri', label: 'MESA ONIGIRI', recipeId: 'onigiri', icon: '🍙', type: 'cook', color: '#059669' },
                    { id: 'st-tangerine', label: 'HORNO TARTA', recipeId: 'tangerine', icon: '🥧', type: 'cook', color: '#d97706' },
                    { id: 'st-cotton', label: 'DULCES CHOPPER', recipeId: 'cotton', icon: '🍭', type: 'cook', color: '#db2777' },
                    { id: 'st-trash', label: 'BASURERO', recipeId: null, icon: '🗑️', type: 'trash', color: '#475569' }
                ];

                state.stations = defs.map((d, idx) => ({
                    ...d,
                    x: margin + idx * (sw + margin),
                    y: sy,
                    w: sw,
                    h: sh,
                    state: 'empty',
                    progress: 0
                }));
            }

            function spawnOrder() {
                if (state.orders.length >= 4) return;
                const recipe = RECIPES[Math.floor(Math.random() * RECIPES.length)];
                state.orders.push({
                    recipe,
                    patience: 950,
                    maxPatience: 950,
                    boxX: 0, boxY: 0, boxW: 0, boxH: 0
                });
            }

            function stop() {
                state.running = false;
                if (animId) cancelAnimationFrame(animId);
            }

            function endGame() {
                state.running = false;
                if (state.score > playerData.records.kitchen) {
                    playerData.records.kitchen = state.score;
                }
                const earned = state.score * 32000;
                addBerries(earned, "Servicio en el Baratie");

                document.getElementById('kitchen-overlay-title').textContent = "¡Turno Terminado en el Baratie!";
                document.getElementById('kitchen-overlay-desc').innerHTML = `
                    Puntuación Culinaria: <strong>${state.score} pts</strong><br>
                    Recompensa: <strong class="text-strawGold">฿ ${earned.toLocaleString('es-MX')} Berries</strong>
                `;
                document.getElementById('overlay-kitchen').classList.remove('hidden');
            }

            function loop() {
                if (!state.running) return;
                const W = canvas.width;
                const H = canvas.height;
                layoutStations();

                // Temporizador de 75s
                if (Date.now() - state.lastSecond >= 1000) {
                    state.lastSecond = Date.now();
                    state.timeLeft--;
                    if (state.timeLeft <= 0) {
                        endGame();
                        return;
                    }
                }

                if (state.diableJambe > 0) state.diableJambe--;

                // Generar pedidos
                state.spawnTimer--;
                if (state.spawnTimer <= 0) {
                    spawnOrder();
                    state.spawnTimer = Math.max(150, 260 - Math.floor(state.score / 25));
                }

                // Actualizar cocción de estaciones
                const cookSpeed = state.diableJambe > 0 ? 1.8 : 0.9;
                for (let st of state.stations) {
                    if (st.state === 'cooking') {
                        st.progress += cookSpeed;
                        if (st.progress >= 100) {
                            st.state = 'ready';
                            st.progress = 100;
                            SoundEngine.playCoin();
                        }
                    } else if (st.state === 'ready') {
                        // Si se deja mucho tiempo en el fuego, se quema
                        st.progress += 0.25;
                        if (st.progress >= 195) {
                            st.state = 'burnt';
                            SoundEngine.playHit();
                        }
                    }
                }

                // Actualizar paciencia de pedidos
                for (let i = state.orders.length - 1; i >= 0; i--) {
                    const ord = state.orders[i];
                    ord.patience--;
                    if (ord.patience <= 0) {
                        state.streak = 0;
                        state.score = Math.max(0, state.score - 100);
                        SoundEngine.playHit();
                        state.orders.splice(i, 1);
                    }
                }

                // ==================== RENDERIZADO COCINA BARATIE ====================
                const bg = ctx.createLinearGradient(0, 0, 0, H);
                bg.addColorStop(0, '#451a03');
                bg.addColorStop(0.55, '#78350f');
                bg.addColorStop(1, '#1c1917');
                ctx.fillStyle = bg;
                ctx.fillRect(0, 0, W, H);

                // Aura de fuego Diable Jambe
                if (state.diableJambe > 0) {
                    ctx.strokeStyle = '#f97316';
                    ctx.lineWidth = 8;
                    ctx.strokeRect(4, 4, W - 8, H - 8);
                }

                // Barra Superior HUD
                ctx.fillStyle = 'rgba(4,19,34,0.9)';
                ctx.fillRect(14, 12, W - 28, 42);
                ctx.strokeStyle = '#f7b538';
                ctx.strokeRect(14, 12, W - 28, 42);

                ctx.fillStyle = '#f7b538';
                ctx.font = 'bold 14px Cinzel';
                ctx.textAlign = 'left';
                ctx.fillText(`TIEMPO: ${state.timeLeft}s  |  RACHA: ${state.streak}x ${state.diableJambe > 0 ? '🔥 DIABLE JAMBE x2!' : ''}`, 24, 38);

                ctx.textAlign = 'right';
                ctx.fillText(`PUNTOS: ${state.score}`, W - 24, 38);

                // Dibujar Comandas de la Tripulación
                const ordW = Math.min(210, (W - 60) / 4);
                state.orders.forEach((ord, idx) => {
                    const ox = 16 + idx * (ordW + 12);
                    const oy = 68;
                    const oh = 135;
                    ord.boxX = ox; ord.boxY = oy; ord.boxW = ordW; ord.boxH = oh;

                    const isMatch = state.hand === ord.recipe.id;
                    ctx.fillStyle = isMatch ? '#fef08a' : '#f4e6c8';
                    ctx.fillRect(ox, oy, ordW, oh);
                    ctx.strokeStyle = isMatch ? '#22c55e' : '#5c3d1e';
                    ctx.lineWidth = isMatch ? 4 : 2;
                    ctx.strokeRect(ox, oy, ordW, oh);

                    ctx.fillStyle = '#2d1e10';
                    ctx.font = 'bold 12px Poppins';
                    ctx.textAlign = 'center';
                    ctx.fillText(ord.recipe.client, ox + ordW / 2, oy + 20);

                    ctx.font = '38px Arial';
                    ctx.fillText(ord.recipe.icon, ox + ordW / 2, oy + 66);

                    ctx.font = 'bold 11px Poppins';
                    ctx.fillText(ord.recipe.name, ox + ordW / 2, oy + 92);

                    if (isMatch) {
                        ctx.fillStyle = '#15803d';
                        ctx.fillText('¡TOCA PARA SERVIR!', ox + ordW / 2, oy + 110);
                    }

                    // Barra paciencia
                    const pct = ord.patience / ord.maxPatience;
                    ctx.fillStyle = '#cbd5e1';
                    ctx.fillRect(ox + 10, oy + 118, ordW - 20, 8);
                    ctx.fillStyle = pct > 0.4 ? '#22c55e' : '#ef4444';
                    ctx.fillRect(ox + 10, oy + 118, (ordW - 20) * pct, 8);
                });

                // Indicador de plato en manos de Sanji
                const handRecipe = RECIPES.find(r => r.id === state.hand);
                ctx.fillStyle = 'rgba(0,0,0,0.65)';
                ctx.fillRect(W / 2 - 140, H * 0.46, 280, 44);
                ctx.strokeStyle = '#f7b538';
                ctx.strokeRect(W / 2 - 140, H * 0.46, 280, 44);
                ctx.fillStyle = '#fff';
                ctx.font = 'bold 13px Poppins';
                ctx.textAlign = 'center';
                ctx.fillText(handRecipe ? `🍽️ EN MANO: ${handRecipe.icon} ${handRecipe.name} (Toca el pedido)` : '👨‍🍳 Toca una estación para cocinar', W / 2, H * 0.46 + 27);

                // Dibujar Estaciones de Cocina
                for (let st of state.stations) {
                    ctx.fillStyle = st.state === 'burnt' ? '#18181b' : st.state === 'ready' ? '#14532d' : '#292524';
                    ctx.fillRect(st.x, st.y, st.w, st.h);
                    ctx.strokeStyle = st.state === 'ready' ? '#4ade80' : st.color;
                    ctx.lineWidth = 3;
                    ctx.strokeRect(st.x, st.y, st.w, st.h);

                    ctx.font = '34px Arial';
                    ctx.textAlign = 'center';
                    const dispIcon = st.state === 'burnt' ? '💨' : st.icon;
                    ctx.fillText(dispIcon, st.x + st.w / 2, st.y + 48);

                    ctx.fillStyle = '#fbf5e6';
                    ctx.font = 'bold 10px Poppins';
                    ctx.fillText(st.label, st.x + st.w / 2, st.y + 72);

                    const statusTxt = st.state === 'empty' ? 'TOCAR' : st.state === 'cooking' ? 'COCINANDO...' : st.state === 'ready' ? '¡LISTO! RECOGER' : '¡QUEMADO! LIMPIAR';
                    ctx.fillStyle = st.state === 'ready' ? '#4ade80' : st.state === 'burnt' ? '#f87171' : '#f7b538';
                    ctx.fillText(statusTxt, st.x + st.w / 2, st.y + 92);

                    if (st.state === 'cooking' || st.state === 'ready') {
                        ctx.fillStyle = '#0f172a';
                        ctx.fillRect(st.x + 10, st.y + 104, st.w - 20, 10);
                        ctx.fillStyle = st.state === 'ready' ? '#22c55e' : '#f97316';
                        ctx.fillRect(st.x + 10, st.y + 104, (st.w - 20) * Math.min(1, st.progress / 100), 10);
                    }
                }

                animId = requestAnimationFrame(loop);
            }

            return { start, stop };
        })();

        /* =========================================================================
           INICIALIZACIÓN GENERAL
           ========================================================================= */
        window.onload = function() {
            renderWantedPosters();
            loadSaveData();
            resizeAllCanvases();
        };
    </script>
</body>
</html>
