<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Super Mario Kart - SNES Mode 7 Edition</title>
  <!-- Tailwind CSS para estructura responsiva e interfaz HUD -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tipografías retro arcade y geométrica limpia -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;700;900&family=Press+Start+2P&display=swap" rel="stylesheet">

  <style>
    /* Estilos personalizados para estética SNES y fidelidad visual de la portada */
    :root {
      --snes-gold: #ffd426;
      --snes-red: #e61e25;
      --snes-blue: #0068c8;
      --snes-sky: #6ac5fe;
      --snes-green: #5ac828;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #0b0f19;
      font-family: 'Inter', sans-serif;
    }

    .font-arcade {
      font-family: 'Press Start 2P', monospace;
    }

    /* Logotipo cromado 3D inspirado directamente en la portada de Super Mario Kart */
    .smk-logo-wrapper {
      display: flex;
      flex-direction: column;
      align-items: center;
      filter: drop-shadow(0 6px 0 #111827) drop-shadow(0 12px 20px rgba(0, 0, 0, 0.55));
      animation: logoFloat 3.2s ease-in-out infinite;
    }

    @keyframes logoFloat {
      0%, 100% { transform: translateY(0px) scale(1); }
      50% { transform: translateY(-5px) scale(1.015); }
    }

    .smk-chrome-text {
      font-family: 'Inter', sans-serif;
      font-weight: 900;
      letter-spacing: -0.03em;
      text-transform: uppercase;
      line-height: 0.92;
      background: linear-gradient(
        180deg,
        #fff8d6 0%,
        #f7d97e 18%,
        #8a6a32 46%,
        #2d2318 51%,
        #d8e6f7 55%,
        #ffffff 78%,
        #8fa7c4 100%
      );
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      -webkit-text-stroke: 2px #1c1917;
      position: relative;
    }

    /* Botones estilo arcade SNES con relieve y brillo */
    .snes-btn {
      position: relative;
      border: 3px solid #18181b;
      border-radius: 14px;
      box-shadow: 0 5px 0 #18181b, inset 0 2px 0 rgba(255, 255, 255, 0.45);
      transition: transform 0.08s ease, box-shadow 0.08s ease, filter 0.15s ease;
      cursor: pointer;
    }

    .snes-btn:hover {
      filter: brightness(1.06);
      transform: translateY(-1px);
    }

    .snes-btn:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #18181b, inset 0 1px 0 rgba(255, 255, 255, 0.3);
    }

    .snes-panel {
      background: rgba(15, 23, 42, 0.88);
      border: 3px solid #f8fafc;
      border-radius: 18px;
      box-shadow: 0 8px 0 rgba(0, 0, 0, 0.65), inset 0 0 0 2px #1e293b;
      backdrop-filter: blur(8px);
    }

    .pixel-canvas {
      image-rendering: pixelated;
      image-rendering: crisp-edges;
    }

    /* Animación de ruleta de ítem */
    @keyframes roulettePulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.08); }
    }
    .roulette-active {
      animation: roulettePulse 0.22s infinite;
    }

    /* Controles táctiles translúcidos */
    .touch-pad-btn {
      background: rgba(15, 23, 42, 0.68);
      border: 2px solid rgba(255, 255, 255, 0.55);
      border-radius: 16px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.45);
      color: #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.05s, background-color 0.05s;
    }
    .touch-pad-btn:active, .touch-pad-btn.pressed {
      background: rgba(250, 204, 21, 0.85);
      color: #0f172a;
      transform: scale(0.94);
    }
  </style>
</head>
<body class="w-full h-full flex items-center justify-center bg-slate-950 text-white">

  <!-- CONTENEDOR PRINCIPAL DE LA APLICACIÓN -->
  <div id="app-container" class="relative w-full h-full max-w-[1280px] max-h-[900px] overflow-hidden bg-sky-500 shadow-2xl sm:rounded-2xl sm:border-4 sm:border-slate-800">

    <!-- CANVAS PRINCIPAL DEL MOTOR MODE 7 + MINIMAPA TÁCTICO -->
    <canvas id="gameCanvas" class="w-full h-full block"></canvas>

    <!-- BOTÓN FLOTANTE DE AUDIO Y PAUSA SIEMPRE ACCESIBLE -->
    <div class="absolute top-3 right-3 z-40 flex items-center gap-2">
      <button id="btnToggleTouch" title="Mostrar/Ocultar Controles Táctiles" class="snes-btn bg-slate-800/90 text-white px-2.5 py-2 text-xs font-bold flex items-center gap-1">
        <span>🎮</span><span class="hidden sm:inline">Táctil</span>
      </button>
      <button id="btnToggleMute" title="Silenciar / Activar Audio (M)" class="snes-btn bg-amber-400 text-slate-950 px-3 py-2 text-xs font-black">
        🔊
      </button>
      <button id="btnPause" title="Pausar Carrera (P / ESC)" class="hidden snes-btn bg-rose-600 text-white px-3 py-2 text-xs font-black">
        ⏸
      </button>
    </div>

    <!-- ========================================================= -->
    <!-- PANTALLA 1: PANTALLA DE TÍTULO (ESTÉTICA DE PORTADA)      -->
    <!-- ========================================================= -->
    <div id="screen-title" class="absolute inset-0 z-30 flex flex-col items-center justify-between p-4 sm:p-8 pointer-events-auto bg-gradient-to-b from-[#0068C8]/55 via-transparent to-black/60">
      <!-- Logotipo Cromado 3D Super Mario Kart -->
      <div class="mt-4 sm:mt-6 text-center select-none">
        <div class="smk-logo-wrapper">
          <div class="smk-chrome-text text-4xl sm:text-6xl md:text-7xl tracking-tight">SUPER</div>
          <div class="smk-chrome-text text-5xl sm:text-7xl md:text-8xl -mt-1 sm:-mt-2">MARIO KART</div>
        </div>
        <div class="mt-2 inline-block bg-slate-950/80 border-2 border-amber-400 px-3 py-1 rounded-full">
          <span class="font-arcade text-[10px] sm:text-xs text-amber-300 tracking-wider">SNES MODE 7 WEB EDITION</span>
        </div>
      </div>

      <!-- Panel Central de Selección de Modo y Cilindrada -->
      <div class="snes-panel w-full max-w-md p-4 sm:p-6 flex flex-col gap-4 my-auto">
        <div>
          <p class="font-arcade text-[10px] text-amber-300 text-center mb-2">MODO DE JUEGO</p>
          <div class="grid grid-cols-2 gap-3">
            <button id="btnModeGP" class="snes-btn bg-gradient-to-b from-red-500 to-red-700 text-white py-3 px-2 font-arcade text-[10px] sm:text-xs text-center ring-4 ring-amber-300">
              🏆 MARIO KART GP
            </button>
            <button id="btnModeTT" class="snes-btn bg-gradient-to-b from-blue-500 to-blue-700 text-white py-3 px-2 font-arcade text-[10px] sm:text-xs text-center opacity-85">
              ⏱️ TIME TRIAL
            </button>
          </div>
        </div>

        <div>
          <p class="font-arcade text-[10px] text-sky-300 text-center mb-2">CILINDRADA (VELOCIDAD)</p>
          <div class="grid grid-cols-3 gap-2">
            <button data-cc="50" class="cc-btn snes-btn bg-emerald-600 text-white py-2.5 font-arcade text-[10px] sm:text-xs opacity-80">50cc</button>
            <button data-cc="100" class="cc-btn snes-btn bg-amber-500 text-slate-950 py-2.5 font-arcade text-[10px] sm:text-xs ring-4 ring-white">100cc</button>
            <button data-cc="150" class="cc-btn snes-btn bg-rose-600 text-white py-2.5 font-arcade text-[10px] sm:text-xs opacity-80">150cc</button>
          </div>
        </div>

        <button id="btnStartSelect" class="snes-btn bg-gradient-to-b from-yellow-300 via-amber-400 to-amber-500 text-slate-950 py-4 px-6 font-arcade text-xs sm:text-sm tracking-wide mt-1">
          ▶ ELEGIR PILOTO
        </button>

        <div class="flex items-center justify-between text-[11px] text-slate-300 pt-1 border-t border-slate-700">
          <button id="btnShowControls" class="hover:text-amber-300 underline font-semibold">📖 Controles y Reglas</button>
          <button id="btnShowRecords" class="hover:text-amber-300 underline font-semibold">🏅 Récords Locales</button>
        </div>
      </div>

      <!-- Pie de portada -->
      <div class="text-center text-white/90 text-[10px] sm:text-xs font-semibold drop-shadow">
        Usa Flechas / WASD para conducir · Espacio para Saltar/Derrapar · Z / Enter para Ítem
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- PANTALLA 2: SELECCIÓN DE PILOTO (8 CORREDORES CLÁSICOS)   -->
    <!-- ========================================================= -->
    <div id="screen-drivers" class="hidden absolute inset-0 z-30 flex flex-col justify-between p-3 sm:p-6 bg-slate-950/90 backdrop-blur-md">
      <div class="flex items-center justify-between">
        <button id="btnBackToTitle" class="snes-btn bg-slate-700 text-white px-3 py-2 font-arcade text-[10px]">◀ VOLVER</button>
        <h2 class="font-arcade text-xs sm:text-lg text-amber-300 text-center">SELECCIONA TU PILOTO</h2>
        <div class="w-20"></div>
      </div>

      <!-- Cuadrícula de los 8 Pilotos -->
      <div id="driver-grid" class="grid grid-cols-4 gap-2 sm:gap-3 max-w-3xl w-full mx-auto my-2">
        <!-- Generado dinámicamente por JS con retratos procedurales -->
      </div>

      <!-- Tarjeta de Estadísticas del Piloto Seleccionado -->
      <div class="snes-panel max-w-3xl w-full mx-auto p-3 sm:p-4 flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-3 w-full sm:w-auto">
          <canvas id="selectedDriverPreview" width="80" height="80" class="w-16 h-16 sm:w-20 sm:h-20 rounded-xl bg-sky-900/70 border-2 border-amber-400 pixel-canvas"></canvas>
          <div>
            <div id="driverName" class="font-arcade text-sm sm:text-base text-amber-300">MARIO</div>
            <div id="driverClass" class="text-xs text-sky-300 font-bold mt-1">Tipo: Equilibrado</div>
            <div id="driverDesc" class="text-[11px] text-slate-300 mt-0.5">Gran balance entre velocidad punta y manejo en curva.</div>
          </div>
        </div>

        <!-- Barras de Atributos -->
        <div class="grid grid-cols-2 gap-x-4 gap-y-1.5 w-full sm:w-64 text-[10px] font-bold">
          <div>
            <div class="flex justify-between text-slate-300"><span>VELOCIDAD</span><span id="statSpeedVal">8/10</span></div>
            <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden"><div id="statSpeedBar" class="h-full bg-red-500" style="width: 80%"></div></div>
          </div>
          <div>
            <div class="flex justify-between text-slate-300"><span>ACELERACIÓN</span><span id="statAccelVal">8/10</span></div>
            <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden"><div id="statAccelBar" class="h-full bg-emerald-400" style="width: 80%"></div></div>
          </div>
          <div>
            <div class="flex justify-between text-slate-300"><span>MANEJO</span><span id="statHandVal">8/10</span></div>
            <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden"><div id="statHandBar" class="h-full bg-amber-400" style="width: 80%"></div></div>
          </div>
          <div>
            <div class="flex justify-between text-slate-300"><span>PESO</span><span id="statWeightVal">7/10</span></div>
            <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden"><div id="statWeightBar" class="h-full bg-sky-400" style="width: 70%"></div></div>
          </div>
        </div>

        <button id="btnGoTracks" class="snes-btn bg-gradient-to-b from-emerald-400 to-emerald-600 text-slate-950 font-arcade text-xs px-5 py-3.5 w-full sm:w-auto">
          SIGUIENTE ▶
        </button>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- PANTALLA 3: SELECCIÓN DE CIRCUITO (4 CIRCUITOS ÚNICOS)    -->
    <!-- ========================================================= -->
    <div id="screen-tracks" class="hidden absolute inset-0 z-30 flex flex-col justify-between p-3 sm:p-6 bg-slate-950/90 backdrop-blur-md">
      <div class="flex items-center justify-between">
        <button id="btnBackToDrivers" class="snes-btn bg-slate-700 text-white px-3 py-2 font-arcade text-[10px]">◀ PILOTOS</button>
        <h2 class="font-arcade text-xs sm:text-lg text-amber-300 text-center">ELIGE EL CIRCUITO</h2>
        <div class="w-20"></div>
      </div>

      <div id="track-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3 max-w-4xl w-full mx-auto my-auto overflow-y-auto max-h-[72vh] p-1">
        <!-- Generado dinámicamente con vistas previas del minimapa -->
      </div>

      <div class="text-center">
        <button id="btnStartRace" class="snes-btn bg-gradient-to-b from-yellow-300 via-amber-400 to-amber-500 text-slate-950 font-arcade text-xs sm:text-sm px-8 py-4">
          🏁 ¡ARRANCAR CARRERA!
        </button>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- OVERLAY DE PAUSA                                          -->
    <!-- ========================================================= -->
    <div id="modal-pause" class="hidden absolute inset-0 z-40 flex items-center justify-center bg-black/75 backdrop-blur-sm p-4">
      <div class="snes-panel max-w-sm w-full p-6 text-center flex flex-col gap-3">
        <h3 class="font-arcade text-lg text-amber-300 mb-2">PAUSA</h3>
        <button id="btnResume" class="snes-btn bg-emerald-500 text-slate-950 font-arcade text-xs py-3">▶ CONTINUAR</button>
        <button id="btnRestartRace" class="snes-btn bg-amber-400 text-slate-950 font-arcade text-xs py-3">🔄 REINICIAR PISTA</button>
        <button id="btnQuitToMenu" class="snes-btn bg-rose-600 text-white font-arcade text-xs py-3">🏠 MENÚ PRINCIPAL</button>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- PANTALLA DE PODIO Y RESULTADOS                            -->
    <!-- ========================================================= -->
    <div id="screen-results" class="hidden absolute inset-0 z-30 flex items-center justify-center bg-slate-950/88 backdrop-blur-md p-3 sm:p-6">
      <div class="snes-panel max-w-xl w-full p-4 sm:p-6 flex flex-col gap-3">
        <div class="text-center">
          <div id="resultsBadge" class="inline-block bg-amber-400 text-slate-950 font-arcade text-[10px] px-3 py-1 rounded-full mb-1">CARRERA FINALIZADA</div>
          <h2 id="resultsTitle" class="font-arcade text-base sm:text-xl text-white">¡1ER LUGAR - PODIO!</h2>
          <p id="resultsSubtitle" class="text-xs text-sky-300 mt-1">Mario Circuit 1 · 100cc · Tiempo: 01'18"42</p>
        </div>

        <div id="standingsList" class="bg-slate-900/90 rounded-xl border border-slate-700 p-2 sm:p-3 flex flex-col gap-1.5 max-h-64 overflow-y-auto">
          <!-- Tabla de posiciones finales -->
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 gap-2 mt-1">
          <button id="btnRaceAgain" class="snes-btn bg-amber-400 text-slate-950 font-arcade text-[10px] py-3">🔄 REPETIR</button>
          <button id="btnNextTrack" class="snes-btn bg-emerald-500 text-slate-950 font-arcade text-[10px] py-3">SIGUIENTE ▶</button>
          <button id="btnResultsMenu" class="snes-btn bg-slate-700 text-white font-arcade text-[10px] py-3 col-span-2 sm:col-span-1">🏠 INICIO</button>
        </div>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL INFORMATIVO (CONTROLES / RÉCORDS)                   -->
    <!-- ========================================================= -->
    <div id="modal-info" class="hidden absolute inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm p-4">
      <div class="snes-panel max-w-lg w-full p-5 flex flex-col gap-3">
        <div class="flex items-center justify-between border-b border-slate-700 pb-2">
          <h3 id="modalInfoTitle" class="font-arcade text-xs sm:text-sm text-amber-300">CONTROLES Y MECÁNICAS</h3>
          <button id="btnCloseInfo" class="snes-btn bg-rose-600 text-white px-2.5 py-1 text-xs font-bold">✕</button>
        </div>
        <div id="modalInfoBody" class="text-xs text-slate-200 space-y-2 max-h-72 overflow-y-auto leading-relaxed"></div>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- CONTROLES TÁCTILES EN PANTALLA (MÓVIL / TABLET)           -->
    <!-- ========================================================= -->
    <div id="touch-controls" class="hidden absolute inset-x-0 bottom-3 z-30 px-4 flex items-end justify-between pointer-events-none">
      <!-- Dirección Izquierda / Derecha -->
      <div class="flex gap-3 pointer-events-auto">
        <button id="tBtnLeft" class="touch-pad-btn w-16 h-16 sm:w-20 sm:h-20 text-2xl font-black">◀</button>
        <button id="tBtnRight" class="touch-pad-btn w-16 h-16 sm:w-20 sm:h-20 text-2xl font-black">▶</button>
      </div>

      <!-- Acciones: Ítem, Salto/Derrape, Freno, Acelerador -->
      <div class="flex items-end gap-2.5 pointer-events-auto">
        <div class="flex flex-col gap-2">
          <button id="tBtnItem" class="touch-pad-btn w-14 h-12 text-xs font-arcade bg-amber-500/80 text-slate-950">ÍTEM</button>
          <button id="tBtnBrake" class="touch-pad-btn w-14 h-12 text-xs font-arcade bg-rose-600/80">FRENO</button>
        </div>
        <button id="tBtnHop" class="touch-pad-btn w-16 h-16 text-xs font-arcade bg-sky-500/80">SALTO</button>
        <button id="tBtnGas" class="touch-pad-btn w-18 h-20 px-4 text-xs font-arcade bg-emerald-500/85 text-slate-950 font-black">GAS</button>
      </div>
    </div>

  </div>

  <!-- ===================================================================== -->
  <!-- MOTOR COMPLETO DE SUPER MARIO KART (MODE 7 + FÍSICAS + IA + SÍNTESIS) -->
  <!-- ===================================================================== -->
  <script>
    (() => {
      'use strict';

      /* =====================================================================
       * 1. CONFIGURACIÓN GLOBAL Y DATOS DE LOS 8 CORREDORES DE LA PORTADA
       * ===================================================================== */
      const DRIVERS = [
        {
          id: 'mario',
          name: 'MARIO',
          classType: 'Equilibrado',
          desc: 'Héroe del Reino Champiñón. Excelente balance en todo terreno.',
          stats: { speed: 8, accel: 8, handling: 8, weight: 7 },
          maxSpeed: 232,
          accelRate: 145,
          turnRate: 2.35,
          weight: 1.0,
          colors: { kart: '#E61E25', cap: '#E61E25', shirt: '#E61E25', overalls: '#1D4ED8', skin: '#FDBA74', hair: '#451A03', emblem: 'M' }
        },
        {
          id: 'luigi',
          name: 'LUIGI',
          classType: 'Equilibrado',
          desc: 'Ágil y constante. Kart tubular azul con aceleración muy fiable.',
          stats: { speed: 8, accel: 8, handling: 8, weight: 7 },
          maxSpeed: 231,
          accelRate: 148,
          turnRate: 2.38,
          weight: 1.0,
          colors: { kart: '#0284C7', cap: '#16A34A', shirt: '#16A34A', overalls: '#1E3A8A', skin: '#FDBA74', hair: '#451A03', emblem: 'L' }
        },
        {
          id: 'peach',
          name: 'PEACH',
          classType: 'Aceleración',
          desc: 'Princesa veloz en salida y curvas cerradas con gran precisión.',
          stats: { speed: 7, accel: 10, handling: 9, weight: 5 },
          maxSpeed: 224,
          accelRate: 175,
          turnRate: 2.55,
          weight: 0.82,
          colors: { kart: '#EC4899', cap: '#FACC15', shirt: '#F472B6', overalls: '#DB2777', skin: '#FED7AA', hair: '#F59E0B', crown: true }
        },
        {
          id: 'bowser',
          name: 'BOWSER',
          classType: 'Pesado / Punta',
          desc: 'El más pesado y con mayor velocidad punta. Empuja a los rivales.',
          stats: { speed: 10, accel: 5, handling: 6, weight: 10 },
          maxSpeed: 245,
          accelRate: 118,
          turnRate: 2.05,
          weight: 1.35,
          colors: { kart: '#334155', cap: '#DC2626', shirt: '#F97316', overalls: '#15803D', skin: '#FB923C', hair: '#DC2626', bowser: true }
        },
        {
          id: 'toad',
          name: 'TOAD',
          classType: 'Manejo / Ágil',
          desc: 'Recuperación ultrarrápida tras impactos y giro cerradísimo.',
          stats: { speed: 6, accel: 10, handling: 10, weight: 4 },
          maxSpeed: 221,
          accelRate: 185,
          turnRate: 2.72,
          weight: 0.75,
          colors: { kart: '#38BDF8', cap: '#FFFFFF', shirt: '#2563EB', overalls: '#FFFFFF', skin: '#FED7AA', hair: '#FFFFFF', toad: true }
        },
        {
          id: 'yoshi',
          name: 'YOSHI',
          classType: 'Aceleración',
          desc: 'Excelente arranque y estabilidad en derrapes prolongados.',
          stats: { speed: 7, accel: 9, handling: 9, weight: 5 },
          maxSpeed: 225,
          accelRate: 172,
          turnRate: 2.58,
          weight: 0.84,
          colors: { kart: '#22C55E', cap: '#22C55E', shirt: '#22C55E', overalls: '#FFFFFF', skin: '#4ADE80', hair: '#EF4444', yoshi: true }
        },
        {
          id: 'koopa',
          name: 'KOOPA',
          classType: 'Manejo / Ágil',
          desc: 'Maestro de las curvas técnicas y el control sobre terrenos difíciles.',
          stats: { speed: 6, accel: 9, handling: 10, weight: 4 },
          maxSpeed: 222,
          accelRate: 180,
          turnRate: 2.70,
          weight: 0.76,
          colors: { kart: '#EAB308', cap: '#16A34A', shirt: '#FACC15', overalls: '#16A34A', skin: '#FDE047', hair: '#FACC15', koopa: true }
        },
        {
          id: 'dkjr',
          name: 'DK JR.',
          classType: 'Pesado / Punta',
          desc: 'Potencia bruta en rectas largas y gran resistencia a choques.',
          stats: { speed: 10, accel: 6, handling: 6, weight: 9 },
          maxSpeed: 243,
          accelRate: 124,
          turnRate: 2.10,
          weight: 1.28,
          colors: { kart: '#991B1B', cap: '#78350F', shirt: '#FFFFFF', overalls: '#78350F', skin: '#FDBA74', hair: '#451A03', dk: true }
        }
      ];

      /* =====================================================================
       * 2. DEFINICIÓN DE LOS 4 CIRCUITOS (1024x1024 MODE 7 TEXTURES)
       * ===================================================================== */
      // Tipos de superficie lógica en la cuadrícula de colisión:
      // 0 = Fuera de pista (césped/tierra), 1 = Asfalto/Pista, 2 = Borde/Piano,
      // 3 = Turbo Pad (Zipper), 4 = Abismo / Agua profunda (Lakitu rescue), 5 = Muro sólido
      const TRACKS = [
        {
          id: 'mario_circuit',
          name: 'Mario Circuit 1',
          cup: 'Copa Champiñón',
          theme: 'grass',
          roadWidth: 74,
          skyTop: '#0068C8',
          skyBottom: '#6AC5FE',
          hillColor: '#5AC828',
          hillDark: '#3CA018',
          roadColor: '#7A8290',
          offroadColor: '#4EB825',
          curbA: '#E61E25',
          curbB: '#FFFFFF',
          waypoints: [
            { x: 840, y: 650 }, { x: 840, y: 460 }, { x: 840, y: 260 },
            { x: 740, y: 150 }, { x: 540, y: 150 }, { x: 340, y: 160 },
            { x: 200, y: 250 }, { x: 200, y: 410 }, { x: 340, y: 480 },
            { x: 520, y: 490 }, { x: 590, y: 590 }, { x: 480, y: 690 },
            { x: 270, y: 700 }, { x: 180, y: 800 }, { x: 280, y: 890 },
            { x: 560, y: 890 }, { x: 780, y: 870 }, { x: 840, y: 770 }
          ],
          itemRows: [
            { wpIndex: 2, count: 4 },
            { wpIndex: 8, count: 4 },
            { wpIndex: 14, count: 4 }
          ],
          coinStrips: [
            { fromWp: 0, toWp: 1, count: 4 },
            { fromWp: 4, toWp: 5, count: 4 },
            { fromWp: 11, toWp: 12, count: 4 },
            { fromWp: 15, toWp: 16, count: 4 }
          ],
          zippers: [
            { x: 540, y: 150, angle: Math.PI },
            { x: 560, y: 890, angle: 0 }
          ],
          pillars: [
            { x: 690, y: 340, type: 'pipe' },
            { x: 390, y: 330, type: 'pipe' },
            { x: 420, y: 800, type: 'pipe' },
            { x: 710, y: 750, type: 'pipe' }
          ]
        },
        {
          id: 'donut_plains',
          name: 'Donut Plains 1',
          cup: 'Copa Champiñón',
          theme: 'lake',
          roadWidth: 72,
          skyTop: '#0284C7',
          skyBottom: '#BAE6FD',
          hillColor: '#65A30D',
          hillDark: '#4D7C0F',
          roadColor: '#C29B61',
          offroadColor: '#65A30D',
          curbA: '#FACC15',
          curbB: '#B45309',
          waypoints: [
            { x: 850, y: 640 }, { x: 850, y: 420 }, { x: 820, y: 220 },
            { x: 660, y: 150 }, { x: 450, y: 180 }, { x: 250, y: 170 },
            { x: 160, y: 290 }, { x: 190, y: 480 }, { x: 350, y: 540 },
            { x: 360, y: 680 }, { x: 200, y: 760 }, { x: 220, y: 880 },
            { x: 460, y: 890 }, { x: 680, y: 860 }, { x: 830, y: 790 }
          ],
          itemRows: [
            { wpIndex: 1, count: 4 },
            { wpIndex: 7, count: 4 },
            { wpIndex: 12, count: 4 }
          ],
          coinStrips: [
            { fromWp: 3, toWp: 4, count: 4 },
            { fromWp: 8, toWp: 9, count: 3 },
            { fromWp: 12, toWp: 13, count: 4 }
          ],
          zippers: [
            { x: 460, y: 890, angle: 0 }
          ],
          pillars: [
            { x: 560, y: 480, type: 'lake' },
            { x: 640, y: 550, type: 'lake' },
            { x: 520, y: 620, type: 'lake' }
          ]
        },
        {
          id: 'ghost_valley',
          name: 'Ghost Valley 1',
          cup: 'Copa Flor',
          theme: 'ghost',
          roadWidth: 68,
          skyTop: '#090D16',
          skyBottom: '#1E1B4B',
          hillColor: '#1E1B4B',
          hillDark: '#0F172A',
          roadColor: '#92400E',
          offroadColor: '#06080F',
          curbA: '#F59E0B',
          curbB: '#451A03',
          abyssOutside: true,
          waypoints: [
            { x: 840, y: 660 }, { x: 840, y: 440 }, { x: 840, y: 210 },
            { x: 640, y: 180 }, { x: 540, y: 310 }, { x: 400, y: 310 },
            { x: 330, y: 180 }, { x: 180, y: 190 }, { x: 180, y: 450 },
            { x: 360, y: 520 }, { x: 360, y: 670 }, { x: 190, y: 720 },
            { x: 200, y: 880 }, { x: 520, y: 880 }, { x: 820, y: 860 }
          ],
          itemRows: [
            { wpIndex: 2, count: 4 },
            { wpIndex: 8, count: 4 },
            { wpIndex: 13, count: 4 }
          ],
          coinStrips: [
            { fromWp: 0, toWp: 1, count: 4 },
            { fromWp: 4, toWp: 5, count: 3 },
            { fromWp: 12, toWp: 13, count: 4 }
          ],
          zippers: [
            { x: 180, y: 320, angle: Math.PI / 2 },
            { x: 520, y: 880, angle: 0 }
          ],
          pillars: [
            { x: 680, y: 520, type: 'boo' },
            { x: 470, y: 160, type: 'boo' },
            { x: 540, y: 740, type: 'boo' }
          ]
        },
        {
          id: 'rainbow_road',
          name: 'Rainbow Road',
          cup: 'Copa Especial',
          theme: 'rainbow',
          roadWidth: 66,
          skyTop: '#020617',
          skyBottom: '#1E1B4B',
          hillColor: '#312E81',
          hillDark: '#1E1B4B',
          roadColor: '#EC4899',
          offroadColor: '#030712',
          curbA: '#FACC15',
          curbB: '#38BDF8',
          abyssOutside: true,
          waypoints: [
            { x: 850, y: 650 }, { x: 850, y: 380 }, { x: 780, y: 170 },
            { x: 550, y: 160 }, { x: 460, y: 330 }, { x: 320, y: 330 },
            { x: 240, y: 170 }, { x: 150, y: 280 }, { x: 170, y: 540 },
            { x: 390, y: 560 }, { x: 430, y: 710 }, { x: 210, y: 750 },
            { x: 230, y: 890 }, { x: 580, y: 890 }, { x: 830, y: 850 }
          ],
          itemRows: [
            { wpIndex: 1, count: 4 },
            { wpIndex: 7, count: 4 },
            { wpIndex: 13, count: 4 }
          ],
          coinStrips: [
            { fromWp: 0, toWp: 1, count: 4 },
            { fromWp: 8, toWp: 9, count: 4 },
            { fromWp: 12, toWp: 13, count: 5 }
          ],
          zippers: [
            { x: 850, y: 480, angle: -Math.PI / 2 },
            { x: 580, y: 890, angle: 0 },
            { x: 280, y: 550, angle: 0 }
          ],
          pillars: [
            { x: 640, y: 450, type: 'star' },
            { x: 380, y: 160, type: 'star' },
            { x: 620, y: 730, type: 'star' }
          ]
        }
      ];

      /* =====================================================================
       * 3. MOTOR DE AUDIO PROCEDURAL (WEB AUDIO API - ESTILO SNES)
       * ===================================================================== */
      class RetroSoundEngine {
        constructor() {
          this.ctx = null;
          this.muted = false;
          this.engineOsc = null;
          this.engineGain = null;
          this.musicTimer = null;
          this.musicStep = 0;
          this.isRacingAudio = false;
        }

        init() {
          if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) {
              this.ctx = new AudioCtx();
            }
          }
          if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume();
          }
        }

        toggleMute() {
          this.muted = !this.muted;
          if (this.engineGain && this.ctx) {
            this.engineGain.gain.setTargetAtTime(this.muted ? 0 : 0.045, this.ctx.currentTime, 0.05);
          }
          return this.muted;
        }

        startEngine() {
          this.init();
          if (!this.ctx || this.engineOsc) return;
          try {
            this.engineOsc = this.ctx.createOscillator();
            const filter = this.ctx.createBiquadFilter();
            this.engineGain = this.ctx.createGain();

            this.engineOsc.type = 'sawtooth';
            this.engineOsc.frequency.value = 58;
            filter.type = 'lowpass';
            filter.frequency.value = 260;
            this.engineGain.gain.value = this.muted ? 0 : 0.04;

            this.engineOsc.connect(filter);
            filter.connect(this.engineGain);
            this.engineGain.connect(this.ctx.destination);
            this.engineOsc.start();
            this.isRacingAudio = true;
          } catch (e) {
            // Ignorar si el navegador bloquea antes de interacción
          }
        }

        updateEngine(speedRatio, isDrifting, isStar) {
          if (!this.ctx || !this.engineOsc || !this.engineGain) return;
          if (this.muted || !this.isRacingAudio) {
            this.engineGain.gain.setTargetAtTime(0, this.ctx.currentTime, 0.04);
            return;
          }
          const baseFreq = 52 + Math.abs(speedRatio) * 115 + (isDrifting ? 18 : 0) + (isStar ? 25 : 0);
          this.engineOsc.frequency.setTargetAtTime(baseFreq, this.ctx.currentTime, 0.05);
          this.engineGain.gain.setTargetAtTime(0.032 + Math.abs(speedRatio) * 0.025, this.ctx.currentTime, 0.05);
        }

        stopEngine() {
          this.isRacingAudio = false;
          if (this.engineOsc) {
            try {
              this.engineOsc.stop();
              this.engineOsc.disconnect();
            } catch (e) {}
            this.engineOsc = null;
            this.engineGain = null;
          }
          this.stopMusic();
        }

        startMusic() {
          this.init();
          if (this.musicTimer) return;
          // Línea de bajo / melodía alegre estilo Mario Circuit SNES
          const notes = [
            261.63, 329.63, 392.00, 523.25, 392.00, 329.63, 293.66, 349.23,
            440.00, 587.33, 440.00, 349.23, 392.00, 493.88, 587.33, 523.25
          ];
          this.musicStep = 0;
          this.musicTimer = setInterval(() => {
            if (this.muted || !this.isRacingAudio || !this.ctx) return;
            const freq = notes[this.musicStep % notes.length];
            this.playTone(freq, 'triangle', 0.11, 0.03);
            this.musicStep++;
          }, 185);
        }

        stopMusic() {
          if (this.musicTimer) {
            clearInterval(this.musicTimer);
            this.musicTimer = null;
          }
        }

        playTone(freq, type = 'square', duration = 0.12, volume = 0.08, slideTo = null) {
          if (this.muted) return;
          this.init();
          if (!this.ctx) return;
          try {
            const now = this.ctx.currentTime;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, now);
            if (slideTo) {
              osc.frequency.exponentialRampToValueAtTime(Math.max(20, slideTo), now + duration);
            }
            gain.gain.setValueAtTime(volume, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(now);
            osc.stop(now + duration);
          } catch (e) {}
        }

        playCoin() {
          this.playTone(987.77, 'square', 0.08, 0.08);
          setTimeout(() => this.playTone(1318.51, 'square', 0.18, 0.08), 65);
        }

        playHop() {
          this.playTone(220, 'sine', 0.12, 0.09, 460);
        }

        playBoost() {
          this.playTone(260, 'sawtooth', 0.35, 0.11, 780);
        }

        playShellThrow() {
          this.playTone(540, 'square', 0.14, 0.09, 190);
        }

        playSpinout() {
          this.playTone(420, 'sawtooth', 0.38, 0.11, 95);
        }

        playRouletteTick() {
          this.playTone(680 + Math.random() * 240, 'square', 0.04, 0.05);
        }

        playItemReady() {
          this.playTone(523.25, 'square', 0.07, 0.09);
          setTimeout(() => this.playTone(659.25, 'square', 0.07, 0.09), 65);
          setTimeout(() => this.playTone(783.99, 'square', 0.16, 0.09), 130);
        }

        playCountdown(isGo = false) {
          if (isGo) {
            this.playTone(880, 'square', 0.35, 0.12);
          } else {
            this.playTone(440, 'square', 0.16, 0.1);
          }
        }

        playLap(isFinal = false) {
          const seq = isFinal ? [523, 659, 784, 1046] : [440, 554, 659];
          seq.forEach((f, idx) => {
            setTimeout(() => this.playTone(f, 'square', 0.14, 0.09), idx * 80);
          });
        }
      }

      const sound = new RetroSoundEngine();

      /* =====================================================================
       * 4. GENERADOR DE TEXTURAS Y MAPAS LÓGICOS DE PISTA (1024x1024)
       * ===================================================================== */
      const MAP_SIZE = 1024;
      const trackTextureCanvas = document.createElement('canvas');
      trackTextureCanvas.width = MAP_SIZE;
      trackTextureCanvas.height = MAP_SIZE;
      const trackTexCtx = trackTextureCanvas.getContext('2d');

      let trackPixelData = null; // Uint32Array para Mode 7 scanlines ultrarrápidos
      let surfaceGrid = new Uint8Array(MAP_SIZE * MAP_SIZE); // 0=offroad, 1=road, 3=turbo, 4=abyss

      function buildTrackAssets(track) {
        const ctx = trackTexCtx;
        const wps = track.waypoints;

        // 1. Fondo base fuera de pista
        ctx.fillStyle = track.offroadColor;
        ctx.fillRect(0, 0, MAP_SIZE, MAP_SIZE);

        // Detalles decorativos del terreno
        if (track.theme === 'grass') {
          // Textura moteada de césped Reino Champiñón
          for (let i = 0; i < 1800; i++) {
            const rx = (i * 197) % MAP_SIZE;
            const ry = (i * 353) % MAP_SIZE;
            ctx.fillStyle = i % 2 === 0 ? '#5AC828' : '#3CA018';
            ctx.fillRect(rx, ry, 6, 4);
          }
        } else if (track.theme === 'lake') {
          // Laguna central en Donut Plains
          ctx.fillStyle = '#0284C7';
          ctx.beginPath();
          ctx.ellipse(580, 560, 140, 110, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = '#BAE6FD';
          ctx.lineWidth = 6;
          ctx.stroke();
        } else if (track.theme === 'ghost' || track.theme === 'rainbow') {
          // Estrellas / destellos en el abismo oscuro
          for (let i = 0; i < 650; i++) {
            const rx = (i * 271) % MAP_SIZE;
            const ry = (i * 419) % MAP_SIZE;
            ctx.fillStyle = i % 3 === 0 ? '#FDE047' : (i % 3 === 1 ? '#38BDF8' : '#FFFFFF');
            ctx.fillRect(rx, ry, 2, 2);
          }
        }

        // Helper para trazar el camino cerrado suavizado
        function traceTrackPath(c) {
          c.beginPath();
          c.moveTo(wps[0].x, wps[0].y);
          for (let i = 1; i < wps.length; i++) {
            c.lineTo(wps[i].x, wps[i].y);
          }
          c.closePath();
          c.lineJoin = 'round';
          c.lineCap = 'round';
        }

        // 2. Borde exterior / Piano rojo-blanco (o dorado-azul)
        traceTrackPath(ctx);
        ctx.strokeStyle = track.curbA;
        ctx.lineWidth = track.roadWidth + 16;
        ctx.setLineDash([18, 18]);
        ctx.stroke();

        ctx.lineDashOffset = 18;
        ctx.strokeStyle = track.curbB;
        ctx.stroke();
        ctx.setLineDash([]);
        ctx.lineDashOffset = 0;

        // 3. Superficie principal de la pista
        if (track.theme === 'rainbow') {
          const rainbowCols = ['#EF4444', '#F97316', '#FACC15', '#22C55E', '#38BDF8', '#A855F7'];
          for (let b = 0; b < rainbowCols.length; b++) {
            traceTrackPath(ctx);
            ctx.strokeStyle = rainbowCols[b];
            ctx.lineWidth = track.roadWidth - b * 10;
            ctx.stroke();
          }
        } else {
          traceTrackPath(ctx);
          ctx.strokeStyle = track.roadColor;
          ctx.lineWidth = track.roadWidth;
          ctx.stroke();

          // Línea central discontinua sutil en asfalto
          if (track.theme === 'grass') {
            traceTrackPath(ctx);
            ctx.strokeStyle = 'rgba(255,255,255,0.22)';
            ctx.lineWidth = 3;
            ctx.setLineDash([14, 18]);
            ctx.stroke();
            ctx.setLineDash([]);
          } else if (track.theme === 'ghost') {
            // Tablones de madera transversales
            traceTrackPath(ctx);
            ctx.strokeStyle = '#451A03';
            ctx.lineWidth = track.roadWidth - 4;
            ctx.setLineDash([4, 14]);
            ctx.stroke();
            ctx.setLineDash([]);
          }
        }

        // 4. Línea de meta ajedrezada en blanco y negro (entre wp[0] y wp[1])
        const startX = wps[0].x;
        const startY = wps[0].y;
        const segAngle = Math.atan2(wps[1].y - wps[0].y, wps[1].x - wps[0].x);
        ctx.save();
        ctx.translate(startX, startY);
        ctx.rotate(segAngle + Math.PI / 2);
        const halfW = track.roadWidth * 0.5;
        const cols = 10;
        const rows = 3;
        const cellW = (track.roadWidth) / cols;
        const cellH = 6;
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            ctx.fillStyle = (r + c) % 2 === 0 ? '#FFFFFF' : '#111827';
            ctx.fillRect(-halfW + c * cellW, -rows * cellH * 0.5 + r * cellH, cellW, cellH);
          }
        }
        ctx.restore();

        // 5. Paneles Turbo (Zippers) en pista
        track.zippers.forEach(z => {
          ctx.save();
          ctx.translate(z.x, z.y);
          ctx.rotate(z.angle);
          ctx.fillStyle = '#FACC15';
          ctx.fillRect(-16, -12, 32, 24);
          ctx.fillStyle = '#EF4444';
          ctx.beginPath();
          ctx.moveTo(-6, -9);
          ctx.lineTo(10, 0);
          ctx.lineTo(-6, 9);
          ctx.closePath();
          ctx.fill();
          ctx.restore();
        });

        // 6. Construir mapa lógico de colisiones (surfaceGrid)
        const maskCanvas = document.createElement('canvas');
        maskCanvas.width = MAP_SIZE;
        maskCanvas.height = MAP_SIZE;
        const mCtx = maskCanvas.getContext('2d');

        // Fondo: 0 (offroad) o 4 (abismo en Ghost Valley / Rainbow Road)
        mCtx.fillStyle = track.abyssOutside ? '#0000FF' : '#000000';
        mCtx.fillRect(0, 0, MAP_SIZE, MAP_SIZE);

        // Si Donut Plains, marcar la laguna central como abismo de agua
        if (track.theme === 'lake') {
          mCtx.fillStyle = '#0000FF';
          mCtx.beginPath();
          mCtx.ellipse(580, 560, 132, 102, 0, 0, Math.PI * 2);
          mCtx.fill();
        }

        // Zona de pista válida (incluyendo pianos)
        traceTrackPath(mCtx);
        mCtx.strokeStyle = '#00FF00';
        mCtx.lineWidth = track.roadWidth + 14;
        mCtx.stroke();

        // Zona de paneles turbo
        track.zippers.forEach(z => {
          mCtx.save();
          mCtx.translate(z.x, z.y);
          mCtx.rotate(z.angle);
          mCtx.fillStyle = '#FF0000';
          mCtx.fillRect(-18, -14, 36, 28);
          mCtx.restore();
        });

        const maskData = mCtx.getImageData(0, 0, MAP_SIZE, MAP_SIZE).data;
        for (let i = 0; i < MAP_SIZE * MAP_SIZE; i++) {
          const r = maskData[i * 4];
          const g = maskData[i * 4 + 1];
          const b = maskData[i * 4 + 2];
          if (r > 200) surfaceGrid[i] = 3;      // Turbo Zipper
          else if (g > 200) surfaceGrid[i] = 1; // Road
          else if (b > 200) surfaceGrid[i] = 4; // Abyss / Water
          else surfaceGrid[i] = 0;              // Offroad grass/dirt
        }

        // Guardar píxeles RGBA como Uint32Array para el motor Mode 7
        const imgData = ctx.getImageData(0, 0, MAP_SIZE, MAP_SIZE);
        trackPixelData = new Uint32Array(imgData.data.buffer);
      }

      function getSurfaceAt(x, y) {
        const ix = Math.floor(x);
        const iy = Math.floor(y);
        if (ix < 0 || ix >= MAP_SIZE || iy < 0 || iy >= MAP_SIZE) {
          return currentTrack.abyssOutside ? 4 : 0;
        }
        return surfaceGrid[iy * MAP_SIZE + ix];
      }

      /* =====================================================================
       * 5. RENDERIZADO DE SPRITES PROCEDURALES (KARTS, PILOTOS E ÍTEMS)
       * ===================================================================== */
      function drawKartSprite(ctx, driver, sx, sy, scale, viewAngleDiff, steerInput, spinTimer, starTimer, shrinkTimer, hopZ) {
        // viewAngleDiff: 0 = visto directamente desde atrás, PI = visto de frente
        const s = scale * (shrinkTimer > 0 ? 0.58 : 1.0);
        if (s < 0.08) return;

        ctx.save();
        ctx.translate(sx, sy - hopZ * scale);
        ctx.scale(s, s);

        // Sombra ovalada bajo el kart
        ctx.fillStyle = 'rgba(0, 0, 0, 0.36)';
        ctx.beginPath();
        ctx.ellipse(0, 2 + hopZ, 26, 9, 0, 0, Math.PI * 2);
        ctx.fill();

        // Rotación visual si está haciendo trompo por plátano/caparazón
        let effectiveAngle = viewAngleDiff;
        if (spinTimer > 0) {
          effectiveAngle += spinTimer * 14;
        }

        // Normalizar ángulo relativo [-PI, PI]
        while (effectiveAngle > Math.PI) effectiveAngle -= Math.PI * 2;
        while (effectiveAngle < -Math.PI) effectiveAngle += Math.PI * 2;

        const facingFront = Math.abs(effectiveAngle) > Math.PI * 0.55;
        const sideFactor = Math.sin(effectiveAngle); // -1 izq, +1 der
        const wheelTurn = steerInput * 3.5 + sideFactor * 6;

        // Destello arcoíris si tiene Super Estrella
        if (starTimer > 0) {
          const rainbow = ['#EF4444', '#FACC15', '#22C55E', '#38BDF8', '#E879F9'];
          const glowCol = rainbow[Math.floor(performance.now() / 65) % rainbow.length];
          ctx.shadowColor = glowCol;
          ctx.shadowBlur = 16;
        }

        const c = driver.colors;

        // 1. Ruedas traseras / laterales
        ctx.fillStyle = '#18181B';
        ctx.strokeStyle = '#09090B';
        ctx.lineWidth = 2;

        // Rueda izquierda
        ctx.beginPath();
        ctx.roundRect(-25 + wheelTurn * 0.3, -14, 10, 15, 3);
        ctx.fill();
        ctx.stroke();
        ctx.fillStyle = '#71717A';
        ctx.fillRect(-22 + wheelTurn * 0.3, -10, 4, 7);

        // Rueda derecha
        ctx.fillStyle = '#18181B';
        ctx.beginPath();
        ctx.roundRect(15 + wheelTurn * 0.3, -14, 10, 15, 3);
        ctx.fill();
        ctx.stroke();
        ctx.fillStyle = '#71717A';
        ctx.fillRect(18 + wheelTurn * 0.3, -10, 4, 7);

        // 2. Chasis tubular del kart
        ctx.fillStyle = c.kart;
        ctx.strokeStyle = '#111827';
        ctx.lineWidth = 2.2;
        ctx.beginPath();
        ctx.roundRect(-18, -15, 36, 13, 5);
        ctx.fill();
        ctx.stroke();

        // Parachoques frontal/trasero metálico
        ctx.fillStyle = '#CBD5E1';
        ctx.fillRect(-15, -7, 30, 4);

        // Tubos de escape traseros (si se ve desde atrás)
        if (!facingFront) {
          ctx.fillStyle = '#475569';
          ctx.fillRect(-13, -21, 5, 8);
          ctx.fillRect(8, -21, 5, 8);
          ctx.fillStyle = '#0F172A';
          ctx.beginPath();
          ctx.arc(-10.5, -21, 2.2, 0, Math.PI * 2);
          ctx.arc(10.5, -21, 2.2, 0, Math.PI * 2);
          ctx.fill();
        }

        // 3. Cuerpo del piloto
        const leanX = steerInput * 2.5 + sideFactor * 3;
        ctx.fillStyle = c.shirt;
        ctx.beginPath();
        ctx.roundRect(-11 + leanX * 0.5, -28, 22, 15, 6);
        ctx.fill();
        ctx.stroke();

        // Caparazón en espalda para Bowser, Yoshi o Koopa
        if (!facingFront && (c.bowser || c.yoshi || c.koopa)) {
          ctx.fillStyle = c.yoshi ? '#EF4444' : '#16A34A';
          ctx.beginPath();
          ctx.ellipse(leanX * 0.4, -22, 10, 8, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          if (c.bowser) {
            ctx.fillStyle = '#FFFFFF';
            ctx.beginPath();
            ctx.arc(-4, -23, 2, 0, Math.PI * 2);
            ctx.arc(4, -23, 2, 0, Math.PI * 2);
            ctx.fill();
          }
        }

        // 4. Cabeza y rasgos icónicos del piloto
        const headY = -36;
        ctx.fillStyle = c.skin;
        ctx.beginPath();
        ctx.arc(leanX, headY, 10.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        // Cabello / Gorra / Corona / Champiñón según personaje
        if (c.toad) {
          // Champiñón blanco con puntos rojos
          ctx.fillStyle = '#FFFFFF';
          ctx.beginPath();
          ctx.ellipse(leanX, headY - 4, 13, 10, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          ctx.fillStyle = '#EF4444';
          ctx.beginPath();
          ctx.arc(leanX, headY - 6, 3.8, 0, Math.PI * 2);
          ctx.arc(leanX - 7, headY - 3, 2.8, 0, Math.PI * 2);
          ctx.arc(leanX + 7, headY - 3, 2.8, 0, Math.PI * 2);
          ctx.fill();
        } else if (c.crown) {
          // Peach: melena dorada + corona
          ctx.fillStyle = '#F59E0B';
          ctx.beginPath();
          ctx.ellipse(leanX, headY + 2, 12, 11, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          ctx.fillStyle = '#FACC15';
          ctx.beginPath();
          ctx.moveTo(leanX - 5, headY - 8);
          ctx.lineTo(leanX - 3, headY - 14);
          ctx.lineTo(leanX, headY - 10);
          ctx.lineTo(leanX + 3, headY - 14);
          ctx.lineTo(leanX + 5, headY - 8);
          ctx.closePath();
          ctx.fill();
        } else if (c.bowser) {
          // Bowser: melena roja y cuernos blancos
          ctx.fillStyle = '#DC2626';
          ctx.beginPath();
          ctx.arc(leanX, headY - 7, 6, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#FFFFFF';
          ctx.beginPath();
          ctx.moveTo(leanX - 8, headY - 4);
          ctx.lineTo(leanX - 13, headY - 11);
          ctx.lineTo(leanX - 5, headY - 8);
          ctx.moveTo(leanX + 8, headY - 4);
          ctx.lineTo(leanX + 13, headY - 11);
          ctx.lineTo(leanX + 5, headY - 8);
          ctx.fill();
        } else if (c.yoshi || c.koopa) {
          // Cresta / cabeza reptil
          ctx.fillStyle = c.yoshi ? '#EF4444' : '#FACC15';
          ctx.beginPath();
          ctx.arc(leanX, headY - 7, 4, 0, Math.PI * 2);
          ctx.fill();
        } else if (c.dk) {
          // DK Jr: mechón marrón
          ctx.fillStyle = '#451A03';
          ctx.beginPath();
          ctx.arc(leanX, headY - 3, 11, Math.PI, Math.PI * 2);
          ctx.fill();
        } else {
          // Mario y Luigi: Gorra icónica
          ctx.fillStyle = c.cap;
          ctx.beginPath();
          ctx.arc(leanX, headY - 3, 11, Math.PI * 0.9, Math.PI * 2.1);
          ctx.fill();
          ctx.stroke();
          if (facingFront && c.emblem) {
            ctx.fillStyle = '#FFFFFF';
            ctx.beginPath();
            ctx.arc(leanX, headY - 6, 4.2, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = c.cap;
            ctx.font = 'bold 6px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(c.emblem, leanX, headY - 4);
          }
        }

        // Si mira hacia adelante, dibujar ojos y bigote/pico
        if (facingFront) {
          ctx.fillStyle = '#111827';
          ctx.beginPath();
          ctx.arc(leanX - 3.5, headY - 1, 1.6, 0, Math.PI * 2);
          ctx.arc(leanX + 3.5, headY - 1, 1.6, 0, Math.PI * 2);
          ctx.fill();
          if (c.emblem) {
            // Bigote de Mario/Luigi
            ctx.fillStyle = '#271300';
            ctx.fillRect(leanX - 5, headY + 2, 10, 2.5);
          }
        }

        // 5. Estrellas de aturdimiento si está en trompo (igual que en la portada!)
        if (spinTimer > 0) {
          const t = performance.now() * 0.01;
          for (let st = 0; st < 4; st++) {
            const a = t + (st * Math.PI) / 2;
            const starX = Math.cos(a) * 16;
            const starY = headY - 14 + Math.sin(a) * 5;
            drawMiniStar(ctx, starX, starY, 4.5, '#FACC15');
          }
        }

        ctx.restore();
      }

      function drawMiniStar(ctx, x, y, r, color) {
        ctx.save();
        ctx.translate(x, y);
        ctx.fillStyle = color;
        ctx.strokeStyle = '#18181B';
        ctx.lineWidth = 1;
        ctx.beginPath();
        for (let i = 0; i < 5; i++) {
          const a1 = (i * 2 * Math.PI) / 5 - Math.PI / 2;
          const a2 = a1 + Math.PI / 5;
          ctx.lineTo(Math.cos(a1) * r, Math.sin(a1) * r);
          ctx.lineTo(Math.cos(a2) * (r * 0.45), Math.sin(a2) * (r * 0.45));
        }
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
        ctx.restore();
      }

      function drawWorldObjectSprite(ctx, obj, sx, sy, scale, timeSec) {
        if (scale < 0.06) return;
        ctx.save();
        ctx.translate(sx, sy);
        ctx.scale(scale, scale);

        if (obj.type === 'coin') {
          // Moneda dorada giratoria con ranura vertical
          const spinW = Math.max(0.22, Math.abs(Math.cos(timeSec * 5 + obj.phase)));
          const bob = Math.sin(timeSec * 4 + obj.phase) * 3;
          ctx.fillStyle = 'rgba(0,0,0,0.28)';
          ctx.beginPath();
          ctx.ellipse(0, 0, 7, 3, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.translate(0, -14 + bob);
          ctx.scale(spinW, 1);
          ctx.fillStyle = '#FACC15';
          ctx.strokeStyle = '#18181B';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.ellipse(0, 0, 9, 12, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          ctx.strokeStyle = '#B45309';
          ctx.lineWidth = 2;
          ctx.strokeRect(-2, -5, 4, 10);
        } else if (obj.type === 'item_box') {
          // Panel amarillo [?] flotante/rasante como en la portada
          if (!obj.active) {
            ctx.restore();
            return;
          }
          const pulse = 1 + Math.sin(timeSec * 7 + obj.phase) * 0.08;
          ctx.scale(pulse, pulse);
          ctx.fillStyle = '#FACC15';
          ctx.strokeStyle = '#111827';
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.roundRect(-12, -16, 24, 16, 4);
          ctx.fill();
          ctx.stroke();
          ctx.fillStyle = '#111827';
          ctx.font = '900 12px sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText('?', 0, -4);
        } else if (obj.type === 'banana') {
          // Cáscara de plátano amarilla con expresión de la portada
          ctx.fillStyle = 'rgba(0,0,0,0.3)';
          ctx.beginPath();
          ctx.ellipse(0, 0, 10, 4, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = '#FACC15';
          ctx.strokeStyle = '#18181B';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(0, -18);
          ctx.quadraticCurveTo(-14, -4, -12, -2);
          ctx.quadraticCurveTo(-4, -6, 0, -4);
          ctx.quadraticCurveTo(4, -6, 12, -2);
          ctx.quadraticCurveTo(14, -4, 0, -18);
          ctx.fill();
          ctx.stroke();
          // Ojitos clásicos
          ctx.fillStyle = '#18181B';
          ctx.fillRect(-2.5, -12, 1.8, 3);
          ctx.fillRect(1, -12, 1.8, 3);
        } else if (obj.type === 'green_shell' || obj.type === 'red_shell') {
          // Caparazón verde o rojo girando
          const isRed = obj.type === 'red_shell';
          ctx.fillStyle = 'rgba(0,0,0,0.35)';
          ctx.beginPath();
          ctx.ellipse(0, 0, 12, 4, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = isRed ? '#DC2626' : '#16A34A';
          ctx.strokeStyle = '#111827';
          ctx.lineWidth = 2.2;
          ctx.beginPath();
          ctx.ellipse(0, -9, 12, 9, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();

          // Reborde blanco inferior
          ctx.fillStyle = '#F8FAFC';
          ctx.fillRect(-11, -7, 22, 4);
          ctx.strokeRect(-11, -7, 22, 4);
        } else if (obj.type === 'pipe') {
          // Tubería verde clásica de Mario Circuit
          ctx.fillStyle = '#16A34A';
          ctx.strokeStyle = '#052E16';
          ctx.lineWidth = 2.5;
          ctx.fillRect(-16, -34, 32, 34);
          ctx.strokeRect(-16, -34, 32, 34);
          ctx.fillStyle = '#22C55E';
          ctx.fillRect(-19, -44, 38, 12);
          ctx.strokeRect(-19, -44, 38, 12);
          // Brillo vertical
          ctx.fillStyle = '#86EFAC';
          ctx.fillRect(-11, -42, 5, 40);
        } else if (obj.type === 'boo') {
          // Fantasma Boo flotante en Ghost Valley
          const bob = Math.sin(timeSec * 3.5 + obj.phase) * 6;
          ctx.translate(0, -24 + bob);
          ctx.fillStyle = 'rgba(255,255,255,0.92)';
          ctx.strokeStyle = '#1E1B4B';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(0, 0, 15, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          ctx.fillStyle = '#111827';
          ctx.beginPath();
          ctx.arc(-5, -3, 2.2, 0, Math.PI * 2);
          ctx.arc(5, -3, 2.2, 0, Math.PI * 2);
          ctx.fill();
        } else if (obj.type === 'star') {
          // Estrella luminosa en Rainbow Road
          const bob = Math.sin(timeSec * 4 + obj.phase) * 5;
          drawMiniStar(ctx, 0, -26 + bob, 16, '#FACC15');
        }

        ctx.restore();
      }

      /* =====================================================================
       * 6. ESTADO PRINCIPAL DEL JUEGO Y LÓGICA DE CARRERA
       * ===================================================================== */
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');

      // Búfer Mode 7 de alta velocidad (360 x 156 px)
      const M7_W = 360;
      const M7_H = 156;
      const m7Canvas = document.createElement('canvas');
      m7Canvas.width = M7_W;
      m7Canvas.height = M7_H;
      const m7Ctx = m7Canvas.getContext('2d');
      const m7ImageData = m7Ctx.createImageData(M7_W, M7_H);
      const m7Pixels = new Uint32Array(m7ImageData.data.buffer);

      // Estado de la aplicación
      let gameState = 'TITLE'; // TITLE, RACING, PAUSED, RESULTS
      let gameMode = 'GP';     // GP, TT
      let engineCC = 100;      // 50, 100, 150
      let selectedDriverIdx = 0;
      let selectedTrackIdx = 0;
      let currentTrack = TRACKS[0];

      // Entidades de carrera
      let racers = [];
      let worldObjects = [];   // monedas, cajas de ítems, plátanos, obstáculos
      let projectiles = [];    // caparazones verdes y rojos activos
      let particles = [];      // chispas de derrape, humo, destellos

      // Cronómetro y fases de carrera
      let raceTime = 0;
      let countdownTimer = 3.6;
      let countdownState = 3; // 3, 2, 1, 0 (GO!), -1 (racing)
      let bannerText = '';
      let bannerTimer = 0;
      let lightningFlash = 0;

      // Ruleta de ítems del jugador
      const ITEM_POOL = [
        { id: 'mushroom', name: 'CHAMPIÑÓN', icon: '🍄' },
        { id: 'green_shell', name: 'CAP. VERDE', icon: '🟢' },
        { id: 'red_shell', name: 'CAP. ROJO', icon: '🔴' },
        { id: 'banana', name: 'PLÁTANO', icon: '🍌' },
        { id: 'star', name: 'ESTRELLA', icon: '⭐' },
        { id: 'coin', name: '+2 MONEDAS', icon: '🪙' },
        { id: 'lightning', name: 'RAYO', icon: '⚡' }
      ];
      let playerItem = null;
      let rouletteTimer = 0;
      let rouletteIndex = 0;

      // Controles de entrada
      const keys = {
        up: false,
        down: false,
        left: false,
        right: false,
        hop: false,
        item: false
      };
      let hopJustPressed = false;
      let itemJustPressed = false;

      // Cámara Mode 7 suavizada
      const camera = {
        x: 840,
        y: 720,
        angle: -Math.PI / 2,
        height: 28,
        focal: 165
      };

      /* =====================================================================
       * 7. INICIALIZACIÓN DE CARRERA Y ENTIDADES
       * ===================================================================== */
      function getCCMultiplier() {
        if (engineCC === 50) return 0.84;
        if (engineCC === 150) return 1.15;
        return 1.0;
      }

      function setupRace(trackIdx, isDemo = false) {
        currentTrack = TRACKS[trackIdx];
        buildTrackAssets(currentTrack);

        racers = [];
        worldObjects = [];
        projectiles = [];
        particles = [];

        const wps = currentTrack.waypoints;
        const startDir = Math.atan2(wps[1].y - wps[0].y, wps[1].x - wps[0].x);
        const rightDir = startDir + Math.PI / 2;

        // Ordenar parrilla de salida: jugador en 8vo puesto (clásico Super Mario Kart!)
        const order = [];
        for (let i = 0; i < DRIVERS.length; i++) {
          if (i !== selectedDriverIdx) order.push(i);
        }
        order.push(selectedDriverIdx);

        const numRacers = (gameMode === 'TT' && !isDemo) ? 1 : 8;
        const startList = numRacers === 1 ? [selectedDriverIdx] : order;

        startList.forEach((dIdx, gridPos) => {
          const drv = DRIVERS[dIdx];
          const isPlayer = !isDemo && dIdx === selectedDriverIdx;
          const row = Math.floor(gridPos / 2);
          const col = gridPos % 2 === 0 ? -1 : 1;

          const backDist = 26 + row * 24;
          const sideDist = col * 14;

          const spawnX = wps[0].x - Math.cos(startDir) * backDist + Math.cos(rightDir) * sideDist;
          const spawnY = wps[0].y - Math.sin(startDir) * backDist + Math.sin(rightDir) * sideDist;

          racers.push({
            driver: drv,
            isPlayer,
            x: spawnX,
            y: spawnY,
            z: 0,
            vz: 0,
            angle: startDir,
            speed: 0,
            steer: 0,
            drifting: 0, // -1 izq, 0 no, +1 der
            driftCharge: 0,
            coins: 0,
            lap: 1,
            nextWp: 1,
            lapProgress: 0,
            finished: false,
            finishTime: 0,
            rank: gridPos + 1,
            // Estados temporales
            boostTimer: 0,
            starTimer: 0,
            spinTimer: 0,
            shrinkTimer: 0,
            offroadFlash: 0,
            // IA
            aiLaneOffset: (Math.random() - 0.5) * 26,
            aiItemCooldown: 5 + Math.random() * 8
          });
        });

        // Poblar paneles de ítems [?]
        currentTrack.itemRows.forEach((row, rIdx) => {
          const wpA = wps[row.wpIndex % wps.length];
          const wpB = wps[(row.wpIndex + 1) % wps.length];
          const segA = Math.atan2(wpB.y - wpA.y, wpB.x - wpA.x);
          const perp = segA + Math.PI / 2;
          for (let c = 0; c < row.count; c++) {
            const offset = (c - (row.count - 1) / 2) * 15;
            worldObjects.push({
              type: 'item_box',
              x: wpA.x + Math.cos(perp) * offset,
              y: wpA.y + Math.sin(perp) * offset,
              active: true,
              respawnTimer: 0,
              phase: rIdx + c
            });
          }
        });

        // Poblar monedas doradas
        currentTrack.coinStrips.forEach((strip, sIdx) => {
          const wpA = wps[strip.fromWp % wps.length];
          const wpB = wps[strip.toWp % wps.length];
          for (let c = 1; c <= strip.count; c++) {
            const t = c / (strip.count + 1);
            worldObjects.push({
              type: 'coin',
              x: wpA.x + (wpB.x - wpA.x) * t,
              y: wpA.y + (wpB.y - wpA.y) * t,
              active: true,
              phase: sIdx * 1.3 + c * 0.6
            });
          }
        });

        // Poblar obstáculos decorativos/sólidos fuera de pista
        currentTrack.pillars.forEach((p, idx) => {
          worldObjects.push({
            type: p.type,
            x: p.x,
            y: p.y,
            solid: p.type === 'pipe',
            phase: idx * 0.9
          });
        });

        // Reiniciar estados de carrera
        raceTime = 0;
        playerItem = null;
        rouletteTimer = 0;
        lightningFlash = 0;

        if (isDemo) {
          countdownState = -1;
          bannerText = '';
          bannerTimer = 0;
        } else {
          countdownTimer = 3.4;
          countdownState = 3;
          bannerText = '';
          bannerTimer = 0;
        }

        const focusRacer = racers.find(r => r.isPlayer) || racers[0];
        camera.x = focusRacer.x - Math.cos(focusRacer.angle) * 44;
        camera.y = focusRacer.y - Math.sin(focusRacer.angle) * 44;
        camera.angle = focusRacer.angle;
      }

      /* =====================================================================
       * 8. ACTUALIZACIÓN DE FÍSICAS, IA, ÍTEMS Y PROYECTILES
       * ===================================================================== */
      function triggerBanner(text, duration = 1.8) {
        bannerText = text;
        bannerTimer = duration;
      }

      function usePlayerItem() {
        const player = racers.find(r => r.isPlayer);
        if (!player || player.finished) return;

        // Si la ruleta sigue girando, detenerla de inmediato
        if (rouletteTimer > 0) {
          rouletteTimer = 0.01;
          return;
        }

        if (!playerItem) return;
        const item = playerItem;
        playerItem = null;

        activateItemForRacer(player, item.id);
      }

      function activateItemForRacer(racer, itemId) {
        if (itemId === 'mushroom') {
          racer.boostTimer = 1.65;
          racer.speed = Math.max(racer.speed, racer.driver.maxSpeed * getCCMultiplier() * 1.32);
          if (racer.isPlayer) sound.playBoost();
        } else if (itemId === 'coin') {
          racer.coins = Math.min(10, racer.coins + 2);
          if (racer.isPlayer) sound.playCoin();
        } else if (itemId === 'star') {
          racer.starTimer = 7.5;
          racer.shrinkTimer = 0;
          if (racer.isPlayer) sound.playBoost();
        } else if (itemId === 'banana') {
          // Soltar plátano detrás del kart
          const bx = racer.x - Math.cos(racer.angle) * 24;
          const by = racer.y - Math.sin(racer.angle) * 24;
          worldObjects.push({
            type: 'banana',
            x: bx,
            y: by,
            active: true,
            graceTimer: 0.45,
            phase: Math.random() * 5
          });
          if (racer.isPlayer) sound.playHop();
        } else if (itemId === 'green_shell' || itemId === 'red_shell') {
          const sx = racer.x + Math.cos(racer.angle) * 24;
          const sy = racer.y + Math.sin(racer.angle) * 24;
          projectiles.push({
            type: itemId,
            owner: racer,
            x: sx,
            y: sy,
            angle: racer.angle,
            speed: 360 * getCCMultiplier(),
            life: 6.5,
            bounces: 0,
            targetWp: racer.nextWp
          });
          if (racer.isPlayer) sound.playShellThrow();
        } else if (itemId === 'lightning') {
          lightningFlash = 0.45;
          if (racer.isPlayer) sound.playSpinout();
          racers.forEach(other => {
            if (other !== racer && other.starTimer <= 0) {
              other.shrinkTimer = 6.0;
              other.spinTimer = 0.75;
              other.speed *= 0.45;
            }
          });
        }
      }

      function hitRacer(racer) {
        if (racer.starTimer > 0 || racer.spinTimer > 0) return;
        racer.spinTimer = 1.15;
        racer.drifting = 0;
        racer.speed *= 0.25;
        if (racer.coins > 0) {
          const lost = Math.min(2, racer.coins);
          racer.coins -= lost;
        } else {
          racer.speed = 0;
        }
        if (racer.isPlayer) {
          sound.playSpinout();
        }
      }

      function rescueRacerToTrack(racer) {
        const wps = currentTrack.waypoints;
        const prevIdx = (racer.nextWp - 1 + wps.length) % wps.length;
        const nextIdx = racer.nextWp % wps.length;
        const wpA = wps[prevIdx];
        const wpB = wps[nextIdx];
        racer.x = wpA.x;
        racer.y = wpA.y;
        racer.angle = Math.atan2(wpB.y - wpA.y, wpB.x - wpA.x);
        racer.speed = 0;
        racer.z = 14;
        racer.vz = 0;
        racer.drifting = 0;
        if (racer.isPlayer) {
          triggerBanner('¡RESCATE DE LAKITU!', 1.2);
          sound.playHop();
        }
      }

      function updateSimulation(dt) {
        // Actualizar destello de rayo
        if (lightningFlash > 0) lightningFlash = Math.max(0, lightningFlash - dt);
        if (bannerTimer > 0) bannerTimer = Math.max(0, bannerTimer - dt);

        // Semáforo de Lakitu al inicio de la carrera
        if (gameState === 'RACING' && countdownState >= 0) {
          countdownTimer -= dt;
          const newCount = Math.ceil(countdownTimer);
          if (newCount !== countdownState) {
            countdownState = newCount;
            if (countdownState === 2 || countdownState === 1) {
              sound.playCountdown(false);
            } else if (countdownState === 0) {
              sound.playCountdown(true);
              triggerBanner('¡GO!', 1.0);
            }
          }
          if (countdownTimer <= -0.3) {
            countdownState = -1;
          }
        }

        const canMove = (gameState === 'TITLE') || (gameState === 'RACING' && countdownState <= 0);
        if (canMove && gameState === 'RACING') {
          raceTime += dt;
        }

        // Actualizar ruleta de ítems del jugador
        if (rouletteTimer > 0) {
          rouletteTimer -= dt;
          const prevIdx = rouletteIndex;
          rouletteIndex = Math.floor(performance.now() / 75) % ITEM_POOL.length;
          if (rouletteIndex !== prevIdx) {
            sound.playRouletteTick();
          }
          if (rouletteTimer <= 0) {
            rouletteTimer = 0;
            playerItem = ITEM_POOL[rouletteIndex];
            sound.playItemReady();
          }
        }

        // Respawn de paneles de ítems [?]
        worldObjects.forEach(obj => {
          if (obj.type === 'item_box' && !obj.active) {
            obj.respawnTimer -= dt;
            if (obj.respawnTimer <= 0) obj.active = true;
          }
          if (obj.type === 'banana' && obj.graceTimer > 0) {
            obj.graceTimer -= dt;
          }
        });

        const ccMult = getCCMultiplier();
        const wps = currentTrack.waypoints;
        const TOTAL_LAPS = 3;

        // Actualizar cada corredor
        racers.forEach(racer => {
          if (racer.boostTimer > 0) racer.boostTimer = Math.max(0, racer.boostTimer - dt);
          if (racer.starTimer > 0) racer.starTimer = Math.max(0, racer.starTimer - dt);
          if (racer.spinTimer > 0) racer.spinTimer = Math.max(0, racer.spinTimer - dt);
          if (racer.shrinkTimer > 0) racer.shrinkTimer = Math.max(0, racer.shrinkTimer - dt);

          // Física vertical (Salto / Hop)
          if (racer.z > 0 || racer.vz !== 0) {
            racer.z += racer.vz * dt;
            racer.vz -= 190 * dt;
            if (racer.z <= 0) {
              racer.z = 0;
              racer.vz = 0;
              // Si aterrizó girando, activar derrape (Power Slide)
              if (racer.isPlayer && keys.hop && Math.abs(racer.steer) > 0.2 && racer.speed > 90) {
                racer.drifting = racer.steer > 0 ? 1 : -1;
              }
            }
          }

          if (!canMove) return;

          const surface = getSurfaceAt(racer.x, racer.y);
          if (surface === 4) {
            // Cayó al agua o al abismo
            rescueRacerToTrack(racer);
            return;
          }

          // Velocidad máxima efectiva según piloto, cilindrada, monedas y estado
          let topSpd = racer.driver.maxSpeed * ccMult * (1 + racer.coins * 0.014);
          if (racer.boostTimer > 0) topSpd *= 1.34;
          if (racer.starTimer > 0) topSpd *= 1.24;
          if (racer.shrinkTimer > 0) topSpd *= 0.72;
          if (surface === 0 && racer.starTimer <= 0 && racer.boostTimer <= 0) {
            topSpd *= 0.56; // Frenado en césped / barro
          }
          if (surface === 3) {
            racer.boostTimer = Math.max(racer.boostTimer, 0.75); // Panel Turbo
          }

          if (racer.isPlayer && !racer.finished) {
            // --- CONTROL DEL JUGADOR ---
            const accelInput = keys.up ? 1 : (keys.down ? -0.65 : 0);
            const steerRaw = (keys.right ? 1 : 0) - (keys.left ? 1 : 0);
            racer.steer += (steerRaw - racer.steer) * Math.min(1, dt * 14);

            // Salto (Hop)
            if (hopJustPressed && racer.z === 0 && racer.spinTimer <= 0) {
              racer.vz = 48;
              sound.playHop();
            }

            // Soltar derrape -> Mini-Turbo si cargó suficiente
            if (!keys.hop && racer.drifting !== 0) {
              if (racer.driftCharge > 0.65) {
                racer.boostTimer = Math.max(racer.boostTimer, 0.55);
                sound.playBoost();
              }
              racer.drifting = 0;
              racer.driftCharge = 0;
            }

            if (racer.spinTimer <= 0) {
              if (accelInput > 0) {
                racer.speed += racer.driver.accelRate * ccMult * accelInput * dt;
              } else if (accelInput < 0) {
                racer.speed += racer.driver.accelRate * 1.4 * accelInput * dt;
              } else {
                racer.speed *= Math.pow(0.28, dt);
              }
            }

            // Limitar velocidad
            if (racer.speed > topSpd) {
              racer.speed += (topSpd - racer.speed) * Math.min(1, dt * 5);
            }
            if (racer.speed < -70) racer.speed = -70;

            // Giro y derrape
            const speedFactor = Math.min(1, Math.abs(racer.speed) / 80);
            const reverseSign = racer.speed >= -2 ? 1 : -1;
            if (racer.drifting !== 0) {
              racer.driftCharge += dt;
              const driftTurn = (racer.drifting * 0.75 + racer.steer * 0.55) * racer.driver.turnRate * 1.18;
              racer.angle += driftTurn * speedFactor * dt;

              // Partículas de chispas en derrape
              if (Math.random() < 0.75) {
                particles.push({
                  x: racer.x - Math.cos(racer.angle) * 14 + (Math.random() - 0.5) * 14,
                  y: racer.y - Math.sin(racer.angle) * 14 + (Math.random() - 0.5) * 14,
                  z: 3,
                  life: 0.25,
                  color: racer.driftCharge > 0.65 ? '#EF4444' : '#FACC15'
                });
              }
            } else {
              racer.angle += racer.steer * racer.driver.turnRate * speedFactor * reverseSign * dt;
            }

            // Polvo/césped fuera de pista
            if (surface === 0 && Math.abs(racer.speed) > 60 && Math.random() < 0.5) {
              particles.push({
                x: racer.x - Math.cos(racer.angle) * 12,
                y: racer.y - Math.sin(racer.angle) * 12,
                z: 4,
                life: 0.22,
                color: currentTrack.theme === 'lake' ? '#A16207' : '#86EFAC'
              });
            }

            sound.updateEngine(racer.speed / (240 * ccMult), racer.drifting !== 0, racer.starTimer > 0);
          } else {
            // --- INTELIGENCIA ARTIFICIAL (RIVALES Y DEMO DE PORTADA) ---
            const targetWp = wps[racer.nextWp % wps.length];
            const perp = racer.angle + Math.PI / 2;
            const tx = targetWp.x + Math.cos(perp) * racer.aiLaneOffset * 0.35;
            const ty = targetWp.y + Math.sin(perp) * racer.aiLaneOffset * 0.35;

            const desiredAngle = Math.atan2(ty - racer.y, tx - racer.x);
            let diff = desiredAngle - racer.angle;
            while (diff > Math.PI) diff -= Math.PI * 2;
            while (diff < -Math.PI) diff += Math.PI * 2;

            racer.steer = Math.max(-1, Math.min(1, diff * 2.2));
            if (racer.spinTimer <= 0) {
              racer.angle += Math.sign(diff) * Math.min(Math.abs(diff), racer.driver.turnRate * 1.15 * dt);

              // Rubber-banding moderado respecto al jugador
              let aiSpeedCap = topSpd * 0.94;
              const player = racers.find(p => p.isPlayer);
              if (player && gameState === 'RACING') {
                const progressDiff = player.lapProgress - racer.lapProgress;
                if (progressDiff > 2.5) aiSpeedCap *= 1.08;
                else if (progressDiff < -3.0) aiSpeedCap *= 0.90;
              }
              racer.speed += (aiSpeedCap - racer.speed) * Math.min(1, dt * 2.2);
            }

            // Uso ocasional de ítems por parte de la IA
            if (gameState === 'RACING' && !racer.finished) {
              racer.aiItemCooldown -= dt;
              if (racer.aiItemCooldown <= 0) {
                racer.aiItemCooldown = 9 + Math.random() * 10;
                const aiChoice = Math.random() < 0.55 ? 'banana' : 'green_shell';
                activateItemForRacer(racer, aiChoice);
              }
            }
          }

          // Integrar posición
          racer.x += Math.cos(racer.angle) * racer.speed * dt;
          racer.y += Math.sin(racer.angle) * racer.speed * dt;

          // Colisión contra pilares/tuberías sólidas
          worldObjects.forEach(obj => {
            if (!obj.solid) return;
            const dx = racer.x - obj.x;
            const dy = racer.y - obj.y;
            const dist = Math.hypot(dx, dy);
            const minD = 22;
            if (dist < minD && dist > 0.01) {
              racer.x = obj.x + (dx / dist) * minD;
              racer.y = obj.y + (dy / dist) * minD;
              racer.speed *= 0.5;
            }
          });

          // Interacción con monedas, paneles de ítems y plátanos
          for (let i = worldObjects.length - 1; i >= 0; i--) {
            const obj = worldObjects[i];
            if (obj.active === false) continue;
            const dist = Math.hypot(racer.x - obj.x, racer.y - obj.y);
            if (dist < 19) {
              if (obj.type === 'coin') {
                obj.active = false;
                racer.coins = Math.min(10, racer.coins + 1);
                if (racer.isPlayer) sound.playCoin();
              } else if (obj.type === 'item_box') {
                obj.active = false;
                obj.respawnTimer = 4.0;
                if (racer.isPlayer && !playerItem && rouletteTimer <= 0) {
                  rouletteTimer = 1.6;
                }
              } else if (obj.type === 'banana' && (!obj.graceTimer || obj.graceTimer <= 0)) {
                worldObjects.splice(i, 1);
                hitRacer(racer);
              }
            }
          }

          // Avance secuencial de checkpoints y conteo de vueltas
          const targetWp = wps[racer.nextWp % wps.length];
          const distToWp = Math.hypot(targetWp.x - racer.x, targetWp.y - racer.y);
          if (distToWp < 82) {
            racer.nextWp++;
            if (racer.nextWp >= wps.length) {
              racer.nextWp = 0;
            }
            // Cruce de meta al completar el ciclo (volver a wp 1 desde wp 0)
            if (racer.nextWp === 1) {
              racer.lap++;
              if (racer.isPlayer && gameState === 'RACING' && !racer.finished) {
                if (racer.lap === TOTAL_LAPS) {
                  triggerBanner('¡ÚLTIMA VUELTA!', 2.0);
                  sound.playLap(true);
                } else if (racer.lap < TOTAL_LAPS) {
                  triggerBanner(`VUELTA ${racer.lap} / ${TOTAL_LAPS}`, 1.5);
                  sound.playLap(false);
                } else if (racer.lap > TOTAL_LAPS) {
                  racer.finished = true;
                  racer.finishTime = raceTime;
                  sound.playLap(true);
                  setTimeout(() => showResultsScreen(), 900);
                }
              } else if (!racer.isPlayer && racer.lap > TOTAL_LAPS && !racer.finished) {
                racer.finished = true;
                racer.finishTime = raceTime;
              }
            }
          }

          // Calcular progreso continuo para clasificación en tiempo real
          const completedWps = (racer.nextWp === 0) ? wps.length : racer.nextWp;
          const frac = Math.max(0, Math.min(0.99, 1 - distToWp / 240));
          racer.lapProgress = (racer.lap - 1) * wps.length + completedWps + frac;
        });

        // Colisiones Kart-a-Kart (con transferencia de empuje por peso y pérdida de moneda)
        for (let i = 0; i < racers.length; i++) {
          for (let j = i + 1; j < racers.length; j++) {
            const a = racers[i];
            const b = racers[j];
            const dx = b.x - a.x;
            const dy = b.y - a.y;
            const dist = Math.hypot(dx, dy);
            const minDist = 20;
            if (dist < minDist && dist > 0.01) {
              const nx = dx / dist;
              const ny = dy / dist;
              const overlap = minDist - dist;
              const totalW = a.driver.weight + b.driver.weight;
              a.x -= nx * overlap * (b.driver.weight / totalW);
              a.y -= ny * overlap * (b.driver.weight / totalW);
              b.x += nx * overlap * (a.driver.weight / totalW);
              b.y += ny * overlap * (a.driver.weight / totalW);

              // Estrella derriba al rival instantáneamente
              if (a.starTimer > 0 && b.starTimer <= 0) hitRacer(b);
              else if (b.starTimer > 0 && a.starTimer <= 0) hitRacer(a);
            }
          }
        }

        // Actualizar proyectiles (Caparazones Verdes y Rojos)
        for (let i = projectiles.length - 1; i >= 0; i--) {
          const p = projectiles[i];
          p.life -= dt;
          if (p.life <= 0) {
            projectiles.splice(i, 1);
            continue;
          }

          if (p.type === 'red_shell') {
            // Teledirigido: busca al corredor más cercano por delante
            let target = null;
            let bestScore = Infinity;
            racers.forEach(r => {
              if (r === p.owner || r.finished) return;
              const d = Math.hypot(r.x - p.x, r.y - p.y);
              if (d < 260 && d < bestScore) {
                bestScore = d;
                target = r;
              }
            });
            if (target) {
              const desired = Math.atan2(target.y - p.y, target.x - p.x);
              let diff = desired - p.angle;
              while (diff > Math.PI) diff -= Math.PI * 2;
              while (diff < -Math.PI) diff += Math.PI * 2;
              p.angle += Math.sign(diff) * Math.min(Math.abs(diff), 4.6 * dt);
            }
          }

          const nextX = p.x + Math.cos(p.angle) * p.speed * dt;
          const nextY = p.y + Math.sin(p.angle) * p.speed * dt;
          const surf = getSurfaceAt(nextX, nextY);

          if (surf === 4) {
            projectiles.splice(i, 1);
            continue;
          }
          if (surf === 0 && p.type === 'green_shell') {
            // Rebote en borde de pista
            p.angle += Math.PI * 0.65;
            p.bounces++;
            if (p.bounces > 5) {
              projectiles.splice(i, 1);
              continue;
            }
          } else {
            p.x = nextX;
            p.y = nextY;
          }

          // Impacto contra corredores
          let hit = false;
          for (const r of racers) {
            if (r === p.owner && p.life > 6.1) continue;
            if (Math.hypot(r.x - p.x, r.y - p.y) < 18) {
              hitRacer(r);
              hit = true;
              break;
            }
          }
          if (hit) projectiles.splice(i, 1);
        }

        // Actualizar partículas visuales
        for (let i = particles.length - 1; i >= 0; i--) {
          particles[i].life -= dt;
          particles[i].z += 12 * dt;
          if (particles[i].life <= 0) particles.splice(i, 1);
        }

        // Ordenar clasificación del 1º al 8º
        const sorted = [...racers].sort((a, b) => {
          if (a.finished && b.finished) return a.finishTime - b.finishTime;
          if (a.finished) return -1;
          if (b.finished) return 1;
          return b.lapProgress - a.lapProgress;
        });
        sorted.forEach((r, idx) => { r.rank = idx + 1; });

        // Suavizar cámara detrás del corredor enfocado
        const focus = racers.find(r => r.isPlayer) || racers[0];
        const camDist = 42;
        const targetCamX = focus.x - Math.cos(focus.angle) * camDist;
        const targetCamY = focus.y - Math.sin(focus.angle) * camDist;
        camera.x += (targetCamX - camera.x) * Math.min(1, dt * 16);
        camera.y += (targetCamY - camera.y) * Math.min(1, dt * 16);

        let angDiff = focus.angle - camera.angle;
        while (angDiff > Math.PI) angDiff -= Math.PI * 2;
        while (angDiff < -Math.PI) angDiff += Math.PI * 2;
        camera.angle += angDiff * Math.min(1, dt * 10);

        hopJustPressed = false;
        itemJustPressed = false;
      }

      /* =====================================================================
       * 9. RENDERIZADO MODE 7 (SCANLINE PERSPECTIVE + SPRITES + HUD + MAPA)
       * ===================================================================== */
      function renderMode7Viewport(viewW, viewH) {
        const horizonY = Math.floor(M7_H * 0.34);
        const halfW = M7_W * 0.5;
        const forwardX = Math.cos(camera.angle);
        const forwardY = Math.sin(camera.angle);
        const rightX = -forwardY;
        const rightY = forwardX;

        // Precalcular colores RGBA Uint32 para cielo y horizonte fuera de mapa
        // En little-endian: ABGR
        const skyTopU32 = 0xFFC86800;    // #0068C8
        const skyBotU32 = 0xFFFEC56A;    // #6AC5FE
        const voidU32 = currentTrack.theme === 'grass' ? 0xFF25B84E :
                        currentTrack.theme === 'lake' ? 0xFF0D7C4D : 0xFF0F0806;

        // 1. Llenar cielo y suelo mediante proyección afín por líneas de escaneo
        for (let y = 0; y < M7_H; y++) {
          const rowOffset = y * M7_W;
          if (y < horizonY) {
            const col = currentTrack.theme === 'ghost' || currentTrack.theme === 'rainbow'
              ? 0xFF1E0D09
              : (y < horizonY * 0.5 ? skyTopU32 : skyBotU32);
            m7Pixels.fill(col, rowOffset, rowOffset + M7_W);
          } else {
            const dy = (y - horizonY) + 1;
            const dist = (camera.height * camera.focal) / dy;
            const scale = dist / camera.focal;

            const stepX = rightX * scale;
            const stepY = rightY * scale;

            let wx = camera.x + forwardX * dist - stepX * halfW;
            let wy = camera.y + forwardY * dist - stepY * halfW;

            for (let x = 0; x < M7_W; x++) {
              const tx = wx | 0;
              const ty = wy | 0;
              if (tx >= 0 && tx < MAP_SIZE && ty >= 0 && ty < MAP_SIZE) {
                m7Pixels[rowOffset + x] = trackPixelData[(ty << 10) + tx];
              } else {
                m7Pixels[rowOffset + x] = voidU32;
              }
              wx += stepX;
              wy += stepY;
            }
          }
        }

        m7Ctx.putImageData(m7ImageData, 0, 0);

        // Volcar búfer Mode 7 al canvas principal
        ctx.imageSmoothingEnabled = false;
        ctx.drawImage(m7Canvas, 0, 0, viewW, viewH);

        // 2. Dibujar Cielo Degradado, Nubes y Colinas del Reino Champiñón con Parallax
        const scaleX = viewW / M7_W;
        const scaleY = viewH / M7_H;
        const screenHorizon = horizonY * scaleY;

        const skyGrad = ctx.createLinearGradient(0, 0, 0, screenHorizon);
        skyGrad.addColorStop(0, currentTrack.skyTop);
        skyGrad.addColorStop(1, currentTrack.skyBottom);
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, viewW, screenHorizon + 2);

        // Parallax horizontal según ángulo de cámara
        const parallax = ((-camera.angle / (Math.PI * 2)) * viewW * 2) % viewW;

        if (currentTrack.theme === 'ghost' || currentTrack.theme === 'rainbow') {
          // Estrellas nocturnas
          ctx.fillStyle = '#FFFFFF';
          for (let s = 0; s < 45; s++) {
            const sx = ((s * 97 + parallax * 0.5) % viewW + viewW) % viewW;
            const sy = (s * 43) % (screenHorizon * 0.85);
            ctx.fillRect(sx, sy, 2.5, 2.5);
          }
        } else {
          // Nubes esponjosas estilo portada Super Mario Kart
          for (let c = -1; c < 4; c++) {
            const cx = ((c * (viewW / 3) + parallax * 0.45) % (viewW + 200)) - 60;
            const cy = screenHorizon * 0.38 + (c % 2) * 14;
            drawFluffyCloud(ctx, cx, cy, 42);
          }
        }

        // Colinas verdes icónicas con montículos moteados
        for (let h = -1; h < 5; h++) {
          const hillW = viewW / 3.2;
          const hx = ((h * hillW + parallax) % (viewW + hillW)) - hillW * 0.5;
          const hh = 24 + (Math.abs(h) % 2) * 12;

          ctx.fillStyle = currentTrack.hillDark;
          ctx.beginPath();
          ctx.arc(hx + hillW * 0.5, screenHorizon + 4, hillW * 0.45, Math.PI, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = currentTrack.hillColor;
          ctx.beginPath();
          ctx.arc(hx + hillW * 0.25, screenHorizon + 4, hillW * 0.35, Math.PI, Math.PI * 2);
          ctx.fill();
        }

        // 3. Proyección inversa de todos los Sprites 3D (Z-Sorting / Painter's Algorithm)
        const renderList = [];

        function projectToScreen(wx, wy, wz = 0) {
          const rx = wx - camera.x;
          const ry = wy - camera.y;
          const depth = rx * forwardX + ry * forwardY;
          if (depth <= 4 || depth > 520) return null;
          const lateral = rx * rightX + ry * rightY;
          const persp = camera.focal / depth;
          const m7x = halfW + lateral * persp;
          const m7y = horizonY + (camera.height - wz) * persp;
          return {
            sx: m7x * scaleX,
            sy: m7y * scaleY,
            scale: persp * scaleY * 0.42,
            depth
          };
        }

        // Añadir objetos del mundo
        worldObjects.forEach(obj => {
          if (obj.active === false) return;
          const p = projectToScreen(obj.x, obj.y, 0);
          if (p) {
            renderList.push({ kind: 'obj', obj, ...p });
          }
        });

        // Añadir proyectiles
        projectiles.forEach(proj => {
          const p = projectToScreen(proj.x, proj.y, 0);
          if (p) {
            renderList.push({ kind: 'proj', proj, ...p });
          }
        });

        // Añadir corredores
        racers.forEach(r => {
          const p = projectToScreen(r.x, r.y, 0);
          if (p) {
            renderList.push({ kind: 'racer', racer: r, ...p });
          }
        });

        // Añadir partículas
        particles.forEach(pt => {
          const p = projectToScreen(pt.x, pt.y, pt.z);
          if (p) {
            renderList.push({ kind: 'particle', pt, ...p });
          }
        });

        // Ordenar de más lejano a más cercano (Painter's algorithm)
        renderList.sort((a, b) => b.depth - a.depth);

        const nowSec = performance.now() * 0.001;
        renderList.forEach(item => {
          if (item.kind === 'obj') {
            drawWorldObjectSprite(ctx, item.obj, item.sx, item.sy, item.scale, nowSec);
          } else if (item.kind === 'proj') {
            drawWorldObjectSprite(ctx, { type: item.proj.type }, item.sx, item.sy, item.scale, nowSec);
          } else if (item.kind === 'racer') {
            const r = item.racer;
            const angleDiff = r.angle - camera.angle;
            drawKartSprite(
              ctx, r.driver, item.sx, item.sy, item.scale,
              angleDiff, r.steer, r.spinTimer, r.starTimer, r.shrinkTimer, r.z
            );
          } else if (item.kind === 'particle') {
            ctx.fillStyle = item.pt.color;
            const sz = Math.max(2, item.scale * 6);
            ctx.fillRect(item.sx - sz * 0.5, item.sy - sz * 0.5, sz, sz);
          }
        });

        // 4. Semáforo de Lakitu al inicio o Banners centrales
        if (gameState === 'RACING' && countdownState > 0) {
          drawLakituTrafficLight(ctx, viewW * 0.5, viewH * 0.28, countdownState);
        }
        if (bannerTimer > 0 && bannerText) {
          ctx.save();
          ctx.font = `900 ${Math.max(18, Math.floor(viewW * 0.036))}px "Press Start 2P", monospace`;
          ctx.textAlign = 'center';
          ctx.fillStyle = '#111827';
          ctx.fillText(bannerText, viewW * 0.5 + 4, viewH * 0.44 + 4);
          ctx.fillStyle = '#FACC15';
          ctx.fillText(bannerText, viewW * 0.5, viewH * 0.44);
          ctx.restore();
        }

        // Destello blanco si alguien usó Rayo
        if (lightningFlash > 0) {
          ctx.fillStyle = `rgba(255, 255, 255, ${lightningFlash * 1.6})`;
          ctx.fillRect(0, 0, viewW, viewH);
        }
      }

      function drawFluffyCloud(ctx, x, y, r) {
        ctx.fillStyle = '#FFFFFF';
        ctx.beginPath();
        ctx.arc(x, y, r * 0.55, 0, Math.PI * 2);
        ctx.arc(x + r * 0.45, y - r * 0.15, r * 0.65, 0, Math.PI * 2);
        ctx.arc(x + r * 0.95, y, r * 0.5, 0, Math.PI * 2);
        ctx.fill();
      }

      function drawLakituTrafficLight(ctx, cx, cy, count) {
        ctx.save();
        // Caña de pescar de Lakitu
        ctx.strokeStyle = '#F8FAFC';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(cx + 90, 0);
        ctx.quadraticCurveTo(cx + 35, cy - 55, cx, cy - 38);
        ctx.stroke();

        // Carcasa negra del semáforo
        ctx.fillStyle = '#18181B';
        ctx.strokeStyle = '#FACC15';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.roundRect(cx - 22, cy - 38, 44, 92, 12);
        ctx.fill();
        ctx.stroke();

        // 3 luces: Rojo (3), Amarillo/Rojo (2), Verde (1)
        const lights = [
          { y: cy - 18, active: count <= 3, color: '#EF4444' },
          { y: cy + 8, active: count <= 2, color: '#F59E0B' },
          { y: cy + 34, active: count <= 1, color: '#22C55E' }
        ];
        lights.forEach(l => {
          ctx.fillStyle = l.active ? l.color : '#334155';
          ctx.beginPath();
          ctx.arc(cx, l.y, 10, 0, Math.PI * 2);
          ctx.fill();
        });
        ctx.restore();
      }

      /* =====================================================================
       * 10. HUD SUPERIOR SNES + PANTALLA INFERIOR TÁCTICA (MINIMAPA Y TABLA)
       * ===================================================================== */
      function formatTime(sec) {
        const mins = Math.floor(sec / 60);
        const secs = Math.floor(sec % 60);
        const ms = Math.floor((sec % 1) * 100);
        return `${String(mins).padStart(2, '0')}'${String(secs).padStart(2, '0')}"${String(ms).padStart(2, '0')}`;
      }

      function getOrdinalSuffix(rank) {
        if (rank === 1) return '1ST';
        if (rank === 2) return '2ND';
        if (rank === 3) return '3RD';
        return `${rank}TH`;
      }

      function renderRaceHUDAndBottomMap(W, H) {
        const splitY = Math.floor(H * 0.64);
        const topH = splitY;
        const botH = H - splitY;

        // 1. Renderizar vista 3D Mode 7 en el 64% superior
        renderMode7Viewport(W, topH);

        const player = racers.find(r => r.isPlayer) || racers[0];

        // 2. HUD Superior SNES (Posición, Vuelta, Monedas, Tiempo y Caja de Ítem)
        ctx.save();
        // Caja de Ítem Central Superior
        const boxSize = Math.min(64, Math.max(48, W * 0.065));
        const boxX = W * 0.5 - boxSize * 0.5;
        const boxY = 12;

        ctx.fillStyle = 'rgba(15, 23, 42, 0.85)';
        ctx.strokeStyle = '#FACC15';
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.roundRect(boxX, boxY, boxSize, boxSize, 12);
        ctx.fill();
        ctx.stroke();

        // Mostrar ítem actual o ruleta girando
        ctx.font = `${Math.floor(boxSize * 0.58)}px sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        if (rouletteTimer > 0) {
          ctx.fillText(ITEM_POOL[rouletteIndex].icon, boxX + boxSize * 0.5, boxY + boxSize * 0.52);
        } else if (playerItem) {
          ctx.fillText(playerItem.icon, boxX + boxSize * 0.5, boxY + boxSize * 0.52);
          ctx.font = 'bold 9px "Press Start 2P", monospace';
          ctx.fillStyle = '#FACC15';
          ctx.fillText(playerItem.name, boxX + boxSize * 0.5, boxY + boxSize + 11);
        }

        // Indicador Izquierdo: Vuelta y Monedas
        const fontSize = Math.max(10, Math.min(14, Math.floor(W * 0.015)));
        ctx.font = `bold ${fontSize}px "Press Start 2P", monospace`;
        ctx.textAlign = 'left';
        ctx.textBaseline = 'top';

        const drawShadowText = (txt, x, y, col) => {
          ctx.fillStyle = '#090D16';
          ctx.fillText(txt, x + 2, y + 2);
          ctx.fillStyle = col;
          ctx.fillText(txt, x, y);
        };

        drawShadowText(`LAP ${Math.min(3, player.lap)}/3`, 16, 16, '#FFFFFF');
        drawShadowText(`🪙 x${String(player.coins).padStart(2, '0')}`, 16, 18 + fontSize * 1.45, '#FACC15');
        drawShadowText(formatTime(raceTime), 16, 20 + fontSize * 2.9, '#7DD3FC');

        // Indicador de Posición (Esquina inferior derecha de la vista 3D)
        const rankFont = Math.max(20, Math.min(34, Math.floor(W * 0.036)));
        ctx.font = `900 ${rankFont}px "Press Start 2P", monospace`;
        ctx.textAlign = 'right';
        const rankColor = player.rank === 1 ? '#FACC15' : (player.rank === 2 ? '#E2E8F0' : (player.rank === 3 ? '#FB923C' : '#FFFFFF'));
        drawShadowText(getOrdinalSuffix(player.rank), W - 18, topH - rankFont - 14, rankColor);
        ctx.restore();

        // 3. Barra divisoria estilo pantalla dividida SNES
        ctx.fillStyle = '#090D16';
        ctx.fillRect(0, splitY - 3, W, 6);
        ctx.fillStyle = '#FACC15';
        ctx.fillRect(0, splitY - 1, W, 2);

        // 4. Panel Táctico Inferior (Minimapa en tiempo real + Clasificación)
        ctx.fillStyle = '#0F172A';
        ctx.fillRect(0, splitY + 3, W, botH - 3);

        // Área del Minimapa cuadrado a la izquierda
        const mapAreaSize = Math.min(botH - 18, W * 0.44);
        const mapX = Math.max(14, W * 0.04);
        const mapY = splitY + (botH - mapAreaSize) * 0.5;

        ctx.save();
        ctx.strokeStyle = '#38BDF8';
        ctx.lineWidth = 3;
        ctx.strokeRect(mapX - 2, mapY - 2, mapAreaSize + 4, mapAreaSize + 4);
        ctx.drawImage(trackTextureCanvas, mapX, mapY, mapAreaSize, mapAreaSize);

        // Dibujar puntos de los 8 corredores en el minimapa
        const mapScale = mapAreaSize / MAP_SIZE;
        racers.forEach(r => {
          const mx = mapX + r.x * mapScale;
          const my = mapY + r.y * mapScale;
          ctx.fillStyle = r.driver.colors.kart;
          ctx.strokeStyle = r.isPlayer ? '#FACC15' : '#FFFFFF';
          ctx.lineWidth = r.isPlayer ? 2.5 : 1.5;
          ctx.beginPath();
          ctx.arc(mx, my, r.isPlayer ? 5.5 : 4, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        });
        ctx.restore();

        // Panel Derecho: Tabla de Posiciones en Vivo + Velocímetro
        const panelX = mapX + mapAreaSize + 18;
        const panelW = W - panelX - 16;
        if (panelW > 110) {
          ctx.save();
          ctx.fillStyle = 'rgba(30, 41, 59, 0.85)';
          ctx.beginPath();
          ctx.roundRect(panelX, mapY, panelW, mapAreaSize, 12);
          ctx.fill();

          // Barra de Velocidad y Derrape
          const speedKmh = Math.max(0, Math.round(player.speed * 0.45));
          ctx.font = 'bold 10px "Press Start 2P", monospace';
          ctx.fillStyle = '#FACC15';
          ctx.textAlign = 'left';
          ctx.fillText(`${currentTrack.name.toUpperCase()} (${engineCC}cc)`, panelX + 12, mapY + 18);

          ctx.fillStyle = '#38BDF8';
          ctx.fillText(`VEL: ${speedKmh} KM/H`, panelX + 12, mapY + 36);

          // Barra visual de velocidad
          const barW = Math.min(160, panelW - 24);
          ctx.fillStyle = '#0F172A';
          ctx.fillRect(panelX + 12, mapY + 42, barW, 8);
          const pct = Math.min(1, Math.max(0, player.speed / (260 * getCCMultiplier())));
          ctx.fillStyle = player.boostTimer > 0 ? '#EF4444' : '#22C55E';
          ctx.fillRect(panelX + 12, mapY + 42, barW * pct, 8);

          // Lista ordenada de corredores en vivo
          const sorted = [...racers].sort((a, b) => a.rank - b.rank);
          const cols = panelW > 320 ? 2 : 1;
          const maxShow = cols === 2 ? 8 : 4;
          ctx.font = 'bold 10px Inter, sans-serif';

          for (let i = 0; i < Math.min(maxShow, sorted.length); i++) {
            const r = sorted[i];
            const colIdx = cols === 2 ? Math.floor(i / 4) : 0;
            const rowIdx = cols === 2 ? (i % 4) : i;
            const rx = panelX + 12 + colIdx * (panelW * 0.48);
            const ry = mapY + 66 + rowIdx * 20;
            if (ry > mapY + mapAreaSize - 6) break;

            ctx.fillStyle = r.isPlayer ? '#FACC15' : '#E2E8F0';
            ctx.fillText(`${r.rank}. ${r.driver.name} (V${Math.min(3, r.lap)})`, rx, ry);
          }
          ctx.restore();
        }
      }

      /* =====================================================================
       * 11. GESTIÓN DE PANTALLAS Y UI INTERACTIVA
       * ===================================================================== */
      const screenTitle = document.getElementById('screen-title');
      const screenDrivers = document.getElementById('screen-drivers');
      const screenTracks = document.getElementById('screen-tracks');
      const screenResults = document.getElementById('screen-results');
      const modalPause = document.getElementById('modal-pause');
      const modalInfo = document.getElementById('modal-info');
      const btnPause = document.getElementById('btnPause');

      function showOnlyScreen(target) {
        [screenTitle, screenDrivers, screenTracks, screenResults, modalPause].forEach(el => {
          el.classList.add('hidden');
        });
        if (target) target.classList.remove('hidden');
        btnPause.classList.toggle('hidden', gameState !== 'RACING');
      }

      // Renderizar cuadrícula de 8 pilotos
      function buildDriverSelectionUI() {
        const grid = document.getElementById('driver-grid');
        grid.innerHTML = '';

        DRIVERS.forEach((drv, idx) => {
          const btn = document.createElement('button');
          btn.className = `snes-btn p-2 flex flex-col items-center justify-center bg-slate-800/90 ${idx === selectedDriverIdx ? 'ring-4 ring-amber-400 bg-sky-900' : ''}`;

          const miniCanvas = document.createElement('canvas');
          miniCanvas.width = 64;
          miniCanvas.height = 64;
          miniCanvas.className = 'w-12 h-12 sm:w-14 sm:h-14 pixel-canvas';
          const mCtx = miniCanvas.getContext('2d');
          drawKartSprite(mCtx, drv, 32, 54, 1.05, Math.PI, 0, 0, 0, 0, 0);

          const label = document.createElement('span');
          label.className = 'font-arcade text-[8px] sm:text-[10px] text-white mt-1';
          label.textContent = drv.name;

          btn.appendChild(miniCanvas);
          btn.appendChild(label);

          btn.addEventListener('click', () => {
            selectedDriverIdx = idx;
            sound.playRouletteTick();
            buildDriverSelectionUI();
            updateDriverPreview();
          });

          grid.appendChild(btn);
        });
      }

      function updateDriverPreview() {
        const drv = DRIVERS[selectedDriverIdx];
        document.getElementById('driverName').textContent = drv.name;
        document.getElementById('driverClass').textContent = `Tipo: ${drv.classType}`;
        document.getElementById('driverDesc').textContent = drv.desc;

        document.getElementById('statSpeedVal').textContent = `${drv.stats.speed}/10`;
        document.getElementById('statSpeedBar').style.width = `${drv.stats.speed * 10}%`;

        document.getElementById('statAccelVal').textContent = `${drv.stats.accel}/10`;
        document.getElementById('statAccelBar').style.width = `${drv.stats.accel * 10}%`;

        document.getElementById('statHandVal').textContent = `${drv.stats.handling}/10`;
        document.getElementById('statHandBar').style.width = `${drv.stats.handling * 10}%`;

        document.getElementById('statWeightVal').textContent = `${drv.stats.weight}/10`;
        document.getElementById('statWeightBar').style.width = `${drv.stats.weight * 10}%`;

        const prev = document.getElementById('selectedDriverPreview');
        const pCtx = prev.getContext('2d');
        pCtx.clearRect(0, 0, 80, 80);
        drawKartSprite(pCtx, drv, 40, 68, 1.35, Math.PI, 0, 0, 0, 0, 0);
      }

      function buildTrackSelectionUI() {
        const grid = document.getElementById('track-grid');
        grid.innerHTML = '';

        TRACKS.forEach((trk, idx) => {
          buildTrackAssets(trk);
          const card = document.createElement('button');
          card.className = `snes-btn p-3 flex items-center gap-3 text-left bg-slate-800/95 ${idx === selectedTrackIdx ? 'ring-4 ring-amber-400 bg-sky-950' : ''}`;

          const thumb = document.createElement('canvas');
          thumb.width = 96;
          thumb.height = 96;
          thumb.className = 'w-16 h-16 sm:w-20 sm:h-20 rounded-lg border-2 border-slate-500 shrink-0';
          thumb.getContext('2d').drawImage(trackTextureCanvas, 0, 0, 96, 96);

          const info = document.createElement('div');
          const best = getBestRecord(trk.id);
          info.innerHTML = `
            <div class="text-[10px] font-bold text-amber-300 uppercase">${trk.cup}</div>
            <div class="font-arcade text-xs sm:text-sm text-white mt-0.5">${trk.name}</div>
            <div class="text-[11px] text-sky-300 mt-1">Récord: ${best ? formatTime(best) : '--\'--" --'}</div>
          `;

          card.appendChild(thumb);
          card.appendChild(info);

          card.addEventListener('click', () => {
            selectedTrackIdx = idx;
            sound.playRouletteTick();
            buildTrackSelectionUI();
          });

          grid.appendChild(card);
        });
      }

      // Persistencia en localStorage
      function getBestRecord(trackId) {
        try {
          const raw = localStorage.getItem(`smk_record_${trackId}_${engineCC}`);
          return raw ? parseFloat(raw) : null;
        } catch (e) {
          return null;
        }
      }

      function saveBestRecord(trackId, timeSec) {
        try {
          const prev = getBestRecord(trackId);
          if (!prev || timeSec < prev) {
            localStorage.setItem(`smk_record_${trackId}_${engineCC}`, String(timeSec));
            return true;
          }
        } catch (e) {}
        return false;
      }

      function showResultsScreen() {
        gameState = 'RESULTS';
        sound.stopEngine();
        showOnlyScreen(screenResults);

        const sorted = [...racers].sort((a, b) => a.rank - b.rank);
        const player = racers.find(r => r.isPlayer) || sorted[0];
        const isRecord = saveBestRecord(currentTrack.id, player.finishTime);

        document.getElementById('resultsBadge').textContent = isRecord ? '🏆 ¡NUEVO RÉCORD DE PISTA!' : 'CARRERA FINALIZADA';
        document.getElementById('resultsTitle').textContent = player.rank <= 3
          ? `¡${getOrdinalSuffix(player.rank)} LUGAR - PODIO!`
          : `POSICIÓN FINAL: ${getOrdinalSuffix(player.rank)}`;
        document.getElementById('resultsSubtitle').textContent =
          `${currentTrack.name} · ${engineCC}cc · Tiempo: ${formatTime(player.finishTime)}`;

        const list = document.getElementById('standingsList');
        list.innerHTML = '';
        const pointsTable = [9, 6, 3, 1, 0, 0, 0, 0];

        sorted.forEach((r, idx) => {
          const estTime = r.finished ? r.finishTime : (player.finishTime + (idx + 1) * 1.35);
          const row = document.createElement('div');
          row.className = `flex items-center justify-between px-3 py-1.5 rounded-lg text-xs font-bold ${r.isPlayer ? 'bg-amber-400/20 border border-amber-400 text-amber-300' : 'bg-slate-800/80 text-slate-200'}`;
          row.innerHTML = `
            <div class="flex items-center gap-2">
              <span class="font-arcade text-[10px] w-8">${getOrdinalSuffix(idx + 1)}</span>
              <span>${r.driver.name}</span>
            </div>
            <div class="flex items-center gap-3">
              <span class="text-sky-300">${formatTime(estTime)}</span>
              <span class="text-emerald-400">+${pointsTable[idx] || 0} PTS</span>
            </div>
          `;
          list.appendChild(row);
        });
      }

      /* =====================================================================
       * 12. EVENTOS DE BOTONES, TECLADO Y CONTROLES TÁCTILES
       * ===================================================================== */
      document.getElementById('btnModeGP').addEventListener('click', () => {
        gameMode = 'GP';
        document.getElementById('btnModeGP').classList.add('ring-4', 'ring-amber-300');
        document.getElementById('btnModeGP').classList.remove('opacity-85');
        document.getElementById('btnModeTT').classList.remove('ring-4', 'ring-amber-300');
        document.getElementById('btnModeTT').classList.add('opacity-85');
        sound.playRouletteTick();
      });

      document.getElementById('btnModeTT').addEventListener('click', () => {
        gameMode = 'TT';
        document.getElementById('btnModeTT').classList.add('ring-4', 'ring-amber-300');
        document.getElementById('btnModeTT').classList.remove('opacity-85');
        document.getElementById('btnModeGP').classList.remove('ring-4', 'ring-amber-300');
        document.getElementById('btnModeGP').classList.add('opacity-85');
        sound.playRouletteTick();
      });

      document.querySelectorAll('.cc-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          engineCC = parseInt(btn.dataset.cc, 10);
          document.querySelectorAll('.cc-btn').forEach(b => {
            b.classList.remove('ring-4', 'ring-white');
            b.classList.add('opacity-80');
          });
          btn.classList.add('ring-4', 'ring-white');
          btn.classList.remove('opacity-80');
          sound.playRouletteTick();
        });
      });

      document.getElementById('btnStartSelect').addEventListener('click', () => {
        sound.playItemReady();
        buildDriverSelectionUI();
        updateDriverPreview();
        showOnlyScreen(screenDrivers);
      });

      document.getElementById('btnBackToTitle').addEventListener('click', () => {
        gameState = 'TITLE';
        setupRace(0, true);
        showOnlyScreen(screenTitle);
      });

      document.getElementById('btnGoTracks').addEventListener('click', () => {
        sound.playItemReady();
        buildTrackSelectionUI();
        showOnlyScreen(screenTracks);
      });

      document.getElementById('btnBackToDrivers').addEventListener('click', () => {
        showOnlyScreen(screenDrivers);
      });

      document.getElementById('btnStartRace').addEventListener('click', () => {
        gameState = 'RACING';
        setupRace(selectedTrackIdx, false);
        showOnlyScreen(null);
        sound.startEngine();
        sound.startMusic();
      });

      // Pausa y Resultados
      function togglePause() {
        if (gameState === 'RACING') {
          gameState = 'PAUSED';
          sound.stopEngine();
          modalPause.classList.remove('hidden');
        } else if (gameState === 'PAUSED') {
          gameState = 'RACING';
          modalPause.classList.add('hidden');
          sound.startEngine();
          sound.startMusic();
        }
      }

      btnPause.addEventListener('click', togglePause);
      document.getElementById('btnResume').addEventListener('click', togglePause);

      document.getElementById('btnRestartRace').addEventListener('click', () => {
        gameState = 'RACING';
        setupRace(selectedTrackIdx, false);
        showOnlyScreen(null);
        sound.startEngine();
        sound.startMusic();
      });

      document.getElementById('btnQuitToMenu').addEventListener('click', () => {
        gameState = 'TITLE';
        sound.stopEngine();
        setupRace(0, true);
        showOnlyScreen(screenTitle);
      });

      document.getElementById('btnRaceAgain').addEventListener('click', () => {
        gameState = 'RACING';
        setupRace(selectedTrackIdx, false);
        showOnlyScreen(null);
        sound.startEngine();
        sound.startMusic();
      });

      document.getElementById('btnNextTrack').addEventListener('click', () => {
        selectedTrackIdx = (selectedTrackIdx + 1) % TRACKS.length;
        gameState = 'RACING';
        setupRace(selectedTrackIdx, false);
        showOnlyScreen(null);
        sound.startEngine();
        sound.startMusic();
      });

      document.getElementById('btnResultsMenu').addEventListener('click', () => {
        gameState = 'TITLE';
        setupRace(0, true);
        showOnlyScreen(screenTitle);
      });

      // Audio y Modales informativos
      document.getElementById('btnToggleMute').addEventListener('click', (e) => {
        const isMuted = sound.toggleMute();
        e.currentTarget.textContent = isMuted ? '🔇' : '🔊';
      });

      document.getElementById('btnShowControls').addEventListener('click', () => {
        document.getElementById('modalInfoTitle').textContent = 'CONTROLES Y REGLAS SNES';
        document.getElementById('modalInfoBody').innerHTML = `
          <p><strong class="text-amber-300">Acelerar / Frenar:</strong> Flecha Arriba / W y Flecha Abajo / S.</p>
          <p><strong class="text-amber-300">Dirección:</strong> Flechas Izquierda / Derecha o teclas A / D.</p>
          <p><strong class="text-amber-300">Salto y Derrape (Power Slide):</strong> Mantén <b>Espacio</b> o <b>Shift</b> al girar en curvas cerradas. Al soltar tras sacar chispas rojas obtienes un Mini-Turbo.</p>
          <p><strong class="text-amber-300">Usar Ítem:</strong> Tecla <b>Z</b>, <b>X</b> o <b>Enter</b> (también detiene antes la ruleta de ítems).</p>
          <p><strong class="text-amber-300">Sistema de Monedas:</strong> Junta hasta 10 monedas para aumentar tu velocidad máxima. Si chocas con 0 monedas darás un trompo.</p>
        `;
        modalInfo.classList.remove('hidden');
      });

      document.getElementById('btnShowRecords').addEventListener('click', () => {
        document.getElementById('modalInfoTitle').textContent = `MEJORES TIEMPOS (${engineCC}cc)`;
        let html = '';
        TRACKS.forEach(t => {
          const rec = getBestRecord(t.id);
          html += `<div class="flex justify-between bg-slate-800 p-2 rounded-lg">
            <span class="font-bold text-white">${t.name}</span>
            <span class="font-arcade text-[10px] text-amber-300">${rec ? formatTime(rec) : 'SIN RÉCORD'}</span>
          </div>`;
        });
        document.getElementById('modalInfoBody').innerHTML = html;
        modalInfo.classList.remove('hidden');
      });

      document.getElementById('btnCloseInfo').addEventListener('click', () => {
        modalInfo.classList.add('hidden');
      });

      // Teclado
      window.addEventListener('keydown', (e) => {
        if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Space'].includes(e.code)) {
          e.preventDefault();
        }
        if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.up = true;
        if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = true;
        if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
        if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
        if (e.code === 'Space' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
          if (!keys.hop) hopJustPressed = true;
          keys.hop = true;
        }
        if (e.code === 'KeyZ' || e.code === 'KeyX' || e.code === 'Enter') {
          if (!keys.item && gameState === 'RACING') {
            usePlayerItem();
          }
          keys.item = true;
        }
        if (e.code === 'KeyP' || e.code === 'Escape') {
          if (gameState === 'RACING' || gameState === 'PAUSED') togglePause();
        }
        if (e.code === 'KeyM') {
          const isMuted = sound.toggleMute();
          document.getElementById('btnToggleMute').textContent = isMuted ? '🔇' : '🔊';
        }
      });

      window.addEventListener('keyup', (e) => {
        if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.up = false;
        if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = false;
        if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
        if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
        if (e.code === 'Space' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') keys.hop = false;
        if (e.code === 'KeyZ' || e.code === 'KeyX' || e.code === 'Enter') keys.item = false;
      });

      // Controles Táctiles Responsivos
      const touchControls = document.getElementById('touch-controls');
      if ('ontouchstart' in window || navigator.maxTouchPoints > 0) {
        touchControls.classList.remove('hidden');
      }
      document.getElementById('btnToggleTouch').addEventListener('click', () => {
        touchControls.classList.toggle('hidden');
      });

      function bindTouchButton(elId, keyName, onPressCallback = null) {
        const el = document.getElementById(elId);
        const start = (e) => {
          e.preventDefault();
          el.classList.add('pressed');
          if (keyName) {
            if (keyName === 'hop' && !keys.hop) hopJustPressed = true;
            keys[keyName] = true;
          }
          if (onPressCallback) onPressCallback();
        };
        const end = (e) => {
          e.preventDefault();
          el.classList.remove('pressed');
          if (keyName) keys[keyName] = false;
        };
        el.addEventListener('touchstart', start, { passive: false });
        el.addEventListener('touchend', end, { passive: false });
        el.addEventListener('mousedown', start);
        el.addEventListener('mouseup', end);
        el.addEventListener('mouseleave', end);
      }

      bindTouchButton('tBtnLeft', 'left');
      bindTouchButton('tBtnRight', 'right');
      bindTouchButton('tBtnGas', 'up');
      bindTouchButton('tBtnBrake', 'down');
      bindTouchButton('tBtnHop', 'hop');
      bindTouchButton('tBtnItem', null, () => {
        if (gameState === 'RACING') usePlayerItem();
      });

      /* =====================================================================
       * 13. REDIMENSIONADO RESPONSIVO Y BUCLE PRINCIPAL A 60 FPS
       * ===================================================================== */
      function resizeCanvas() {
        const container = document.getElementById('app-container');
        const rect = container.getBoundingClientRect();
        canvas.width = Math.max(320, Math.floor(rect.width));
        canvas.height = Math.max(240, Math.floor(rect.height));
      }

      window.addEventListener('resize', resizeCanvas);

      let lastTime = 0;
      function gameLoop(timestamp) {
        if (!lastTime) lastTime = timestamp;
        const dt = Math.min(0.05, (timestamp - lastTime) / 1000);
        lastTime = timestamp;

        if (gameState !== 'PAUSED') {
          updateSimulation(dt);
        }

        const W = canvas.width;
        const H = canvas.height;
        ctx.clearRect(0, 0, W, H);

        if (gameState === 'TITLE') {
          // Fondo animado en perspectiva Mode 7 para la pantalla de título
          renderMode7Viewport(W, H);
        } else {
          renderRaceHUDAndBottomMap(W, H);
        }

        requestAnimationFrame(gameLoop);
      }

      window.onload = () => {
        resizeCanvas();
        setupRace(0, true); // Demo en vivo en Mario Circuit 1 en portada
        requestAnimationFrame(gameLoop);
      };
    })();
  </script>
</body>
</html>
